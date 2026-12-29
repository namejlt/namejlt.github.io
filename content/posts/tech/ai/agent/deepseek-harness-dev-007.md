---
title: "AI Agent-deepseek-harness插件开发007 实战二：跨会话记忆插件memory-lite"
date: 2026-10-19T11:30:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/AI/Agent"]
tags: ["AI", "Agent", "DeepSeek Harness", "插件开发", "dsh", "记忆", "事件系统", "实战"]
---

## 概述

第二个实战：`memory-lite`——跨会话记忆插件。对标社区热门插件 `flymysql/dsh-memory`（remember/recall/forget + 每轮提示注入）、`ICCuse/dsh-file-memory`（文件型工作记忆）、`Phant0Meow/dsh-memory-meow`（项目级记忆）。核心能力：

> **基线（以本机 0.4.0-rc.2 安装文档核对，日期 2026-12-29）**：本插件是教程的**自写示例**，不是 DSH 随附包（安装树的 `@deepseek-ai/*` 全树检索 `memory-lite`、`memory_remember`、`memory_recall` 为 0 命中）。宿主 API 已按 `@deepseek-ai/dsh 0.4.0-rc.2` / `@deepseek-ai/cordis 4.3.0` 校正：`defineTool` 的对象 schema 需写 `additionalProperties`、`presentResult(args, result)` 第二参是 `ToolResult`；被动捕获依赖的 `session/event` 签名是 `(session, event)`（`dsh-session/src/index.ts` 的事件声明，实际发布方是 `dsh-session-store`），`user/message` 的 `event.data` 是 `UserMessage`（`dsh-session/src/types.ts:311`）；每轮注入改为已核实的 `ctx.systemPrompt.section()`（见 §五）。代码**本次未实际运行**，没有安装到任何 profile；社区插件对照信息沿用前稿，本次未联网复核。

- **三个工具**：`memory_remember` / `memory_recall` / `memory_forget`，模型可主动存取；
- **被动捕获**：监听会话事件，用户消息里出现「记住：xxx」时自动存档——即使模型忘了调用工具，记忆也不丢；
- **人类可读镜像**：记忆同时写入 `MEMORY.md`，可直接手工编辑。

应用场景：跨会话记住「部署必须走 canary 流程」「这个项目的测试命令是 pnpm test」这类事实，不用每次重述。

## 一、需求与设计

### 1.1 与 kb-lite 的差异

| 维度 | kb-lite（006） | memory-lite（本篇） |
|------|----------------|---------------------|
| 数据来源 | 用户主动入库文档 | 对话中沉淀的事实 |
| 写入方 | 模型调 kb_add | 模型调工具 **+ 事件被动捕获** |
| 条目粒度 | 文档块（几百字） | 单条事实（一两句） |
| 读取方 | 模型检索 | 模型检索（+ 可选注入，第六节） |
| 用到的 API | 工具、配置、存储 | 工具、配置、存储、**事件系统** |

### 1.2 架构

```
┌──────────────────────────────────────────────────┐
│ memory-lite                                       │
│                                                  │
│  ctx.on('session/event') ──▶ 被动捕获（记住：…）    │
│         │                            │           │
│         ▼                            ▼           │
│  defineTool × 3 ◀────────── MemoryStore           │
│  remember / recall / forget      │               │
│                          ┌───────┴────────┐      │
│                          ▼                ▼      │
│                    memories.json      MEMORY.md   │
│                    （权威）          （人类镜像）   │
└──────────────────────────────────────────────────┘
```

设计决策：

- **JSON 为权威存储**，`MEMORY.md` 每次写入时全量重建——避免双写不一致；
- 召回打分用**词重叠 + 新近度加权**，不引入 BM25（记忆库条目少，简单可解释更重要）；
- 被动捕获用**防御式解析**（详见第五节），因为事件载荷结构以当前版本为准。

## 二、存储层

```ts
// src/index.ts
import { readFile, writeFile, rename, mkdir } from 'node:fs/promises'
import { homedir } from 'node:os'
import { dirname, join } from 'node:path'
import type { Context } from '@deepseek-ai/cordis'
import Schema from '@deepseek-ai/schemastery'
import { defineTool } from '@deepseek-ai/dsh-tools'

export interface Config {
  dataDir: string
  maxItems: number
  captureEnabled: boolean
  topK: number
  /** 每轮提示注入（默认关）：开启后把最近若干条记忆作为系统提示段注入 */
  injectPrompt: boolean
  injectLimit: number
}

export const Config: Schema<Config> = Schema.object({
  dataDir: Schema.string().default('~/.dsh/memory-lite').description('存储目录'),
  maxItems: Schema.number().default(500).description('记忆条目上限，超出淘汰最旧'),
  captureEnabled: Schema.boolean().default(true).description('是否启用「记住：」被动捕获'),
  topK: Schema.number().default(5).description('recall 默认返回条数'),
  injectPrompt: Schema.boolean().default(false).description('是否通过 systemPrompt.section 注入最近记忆'),
  injectLimit: Schema.number().default(20).description('注入时最多带多少条记忆'),
})

interface Memory {
  id: string
  content: string
  category: string
  tags: string[]
  createdAt: string
  origin: 'agent' | 'passive'
}

interface MemData {
  version: 1
  items: Memory[]
}

function expandHome(p: string): string {
  return p === '~' || p.startsWith('~/') ? join(homedir(), p.slice(2)) : p
}

const STOPWORDS = new Set(['的', '了', '是', '我', '你', '他', '她', '它', '们', '在', '和', '有', '就', '不', '都', '一下', '什么', '怎么', 'the', 'a', 'an', 'is', 'are', 'to', 'of', 'and', 'it'])

export class MemoryStore {
  constructor(private data: MemData, private file: string) {}

  static async open(file: string): Promise<MemoryStore> {
    let data: MemData = { version: 1, items: [] }
    try {
      data = JSON.parse(await readFile(file, 'utf8')) as MemData
      if (data.version !== 1 || !Array.isArray(data.items)) {
        throw new Error(`记忆库格式不正确（version=${String((data as { version?: unknown }).version)}）`)
      }
    } catch (error) {
      // 只有文件不存在才是首次使用；损坏的 JSON 若被当成空库，下一次 flush 会覆盖掉全部记忆。
      if ((error as NodeJS.ErrnoException).code !== 'ENOENT') throw error
    }
    return new MemoryStore(data, file)
  }

  add(content: string, category: string, tags: string[], origin: Memory['origin'], maxItems: number): Memory {
    const item: Memory = {
      id: `mem_${Date.now().toString(36)}${Math.random().toString(36).slice(2, 6)}`,
      content: content.trim(),
      category: category || 'general',
      tags,
      createdAt: new Date().toISOString(),
      origin,
    }
    // 去重：内容完全相同则刷新而非新增
    const dup = this.data.items.find((m) => m.content === item.content)
    if (dup) {
      dup.createdAt = item.createdAt
    } else {
      this.data.items.push(item)
    }
    // 超上限淘汰最旧
    if (this.data.items.length > maxItems) {
      this.data.items = this.data.items.slice(-maxItems)
    }
    return dup ?? item
  }

  remove(id: string): boolean {
    const before = this.data.items.length
    this.data.items = this.data.items.filter((m) => m.id !== id)
    return this.data.items.length < before
  }

  search(query: string, topK: number) {
    const q = terms(query)
    const now = Date.now()
    const scored = this.data.items
      .map((m) => {
        const t = terms(m.content)
        const overlap = q.filter((x) => t.includes(x)).length
        if (overlap === 0) return null
        const coverage = overlap / Math.max(1, q.length)
        // 新近度加权：30 天半衰期
        const ageDays = (now - new Date(m.createdAt).getTime()) / 86400000
        const recency = Math.pow(0.5, ageDays / 30)
        return { memory: m, score: Number((coverage * 0.7 + recency * 0.3).toFixed(4)) }
      })
      .filter((x): x is { memory: Memory; score: number } => x !== null)
      .sort((a, b) => b.score - a.score)
      .slice(0, Math.max(1, topK))
    return scored
  }

  list() {
    return this.data.items.map((m) => ({ ...m }))
  }

  stats() {
    return { items: this.data.items.length, categories: new Set(this.data.items.map((m) => m.category)).size }
  }

  /** 序列化为人类可读的 Markdown 镜像 */
  toMarkdown(): string {
    const lines = ['# MEMORY', '']
    const byCat = new Map<string, Memory[]>()
    for (const m of this.data.items) {
      if (!byCat.has(m.category)) byCat.set(m.category, [])
      byCat.get(m.category)!.push(m)
    }
    for (const [cat, items] of byCat) {
      lines.push(`## ${cat}`, '')
      for (const m of items) {
        const tags = m.tags.length ? ` \`${m.tags.join('` `')}\`` : ''
        lines.push(`- [${m.id}]${tags} ${m.content}`)
      }
      lines.push('')
    }
    return lines.join('\n')
  }

  async flush(): Promise<void> {
    await mkdir(dirname(this.file), { recursive: true })
    const md = join(dirname(this.file), 'MEMORY.md')
    const suffix = `${process.pid}.${Math.random().toString(36).slice(2, 8)}`
    const tmpJ = `${this.file}.${suffix}.tmp`
    await writeFile(tmpJ, JSON.stringify(this.data), 'utf8')
    await rename(tmpJ, this.file)
    const tmpM = `${md}.${suffix}.tmp`
    await writeFile(tmpM, this.toMarkdown(), 'utf8')
    await rename(tmpM, md)
  }
}

/** 轻量词项提取：拉丁词 + 中文二元组，去停用词 */
function terms(text: string): string[] {
  const out: string[] = []
  const lower = text.toLowerCase()
  for (const m of lower.matchAll(/[a-z0-9][a-z0-9_.+-]*/g)) out.push(m[0])
  let run = ''
  const flush = () => {
    if (!run) return
    if (run.length === 1) out.push(run)
    else for (let i = 0; i + 1 < run.length; i++) out.push(run.slice(i, i + 2))
    run = ''
  }
  for (const ch of lower) {
    if (/[\u3400-\u4dbf\u4e00-\u9fff\uf900-\ufaff]/.test(ch)) run += ch
    else flush()
  }
  flush()
  return out.filter((t) => !STOPWORDS.has(t) && t.length > 1)
}
```

## 三、三个工具

```ts
export const name = 'memory-lite'
export const inject = ['tools', 'systemPrompt', 'sessions']

export function apply(ctx: Context, config: Config) {
  const jsonFile = join(expandHome(config.dataDir), 'memories.json')
  let store: MemoryStore | null = null
  let loading: Promise<MemoryStore> | null = null

  async function ready(): Promise<MemoryStore> {
    if (store) return store
    if (!loading) {
      loading = MemoryStore.open(jsonFile).then((s) => {
        store = s
        return s
      }).catch((error) => {
        loading = null            // 记忆库损坏时允许修复后重试，别缓存永久失败
        throw error
      })
    }
    return loading
  }

  // 写队列：把每次 flush 串行化，避免 agent 工具与被动捕获并发双写时竞态
  let writing: Promise<void> = Promise.resolve()
  function persist(s: MemoryStore): Promise<void> {
    const task = writing.then(() => s.flush())
    writing = task.catch(() => {})
    return task
  }

  // 可选的每轮/每次组装注入（默认关）。ctx.systemPrompt.section 的注册随当前插件 fiber 自动释放：
  // 装配时若文本变化，会把增量系统消息写入 Session；卸载后该段退役。见 §五。
  if (config.injectPrompt) {
    ctx.systemPrompt.section({
      name: 'memory-lite:memories',
      // 升序拼接：0 是 DEPLOYMENT_PERSONA_PREFIX，100 是 BEHAVIOR_PROGRESS_UPDATES；
      // 放在 50 表示在部署 persona 前缀之后、行为指引之前（数值来自 system-prompt 的 SECTION_ORDERS）。
      order: 50,
      interpolate: false,       // 记忆是用户原文，别让 {{...}} 被提示词变量插值
      replacement: '长期记忆（memory-lite）条目有更新，以下文本取代此前的同名段。',
      text: () => {
        if (!store) return ''   // 尚未加载（或首次组装早于首次工具调用）：本轮不注入；加载后下一轮再比较/写入
        const items = store.list().slice(-Math.max(1, config.injectLimit))
        if (!items.length) return ''
        return ['# 长期记忆（memory-lite）', ...items.map((m) => `- (${m.category}) ${m.content}`)].join('\n')
      },
    })
  }

  /* ---------- memory_remember ---------- */
  ctx.tools.register(
    defineTool({
      name: 'memory_remember',
      description:
        '把一条事实存入跨会话记忆。适用：用户明确要求记住的偏好、约定、项目事实'
        + '（如「记住：发布必须走 canary」）。一条记忆只说一件事。',
      parameters: {
        content: { type: 'string', required: true, description: '要记住的内容，一句话' },
        category: { type: 'string', description: '分类，如 project / preference / ops，默认 general' },
        tags: { type: 'string', description: '标签，逗号分隔，可选' },
      },
      output: {
        schema: {
          type: 'object',
          additionalProperties: false,
          properties: {
            saved: { type: 'boolean', required: true },
            id: { type: 'string', required: true },
            deduped: { type: 'boolean', required: true },
          },
        },
        render: (_args, value) => [
          { type: 'text', text: value.saved ? `已记住（${value.id}${value.deduped ? '，刷新了重复项' : ''}）` : '未保存' },
        ],
      },
      async execute(args) {
        const s = await ready()
        // 先查重再入库：若靠长度比较，淘汰旧条目时长度不变会误判为去重
        const deduped = s.list().some((m) => m.content === args.content.trim())
        const item = s.add(args.content, args.category ?? 'general', splitTags(args.tags), 'agent', config.maxItems)
        await persist(s)
        return { saved: true, id: item.id, deduped }
      },
    }),
  )

  /* ---------- memory_recall ---------- */
  ctx.tools.register(
    defineTool({
      name: 'memory_recall',
      description:
        '按查询召回相关记忆，按相关度（词重叠 + 新近度）排序返回。'
        + '适用：回答涉及项目约定、用户偏好、历史决策前先查一遍。',
      parameters: {
        query: { type: 'string', required: true, description: '检索查询，自然语言或关键词' },
        topK: { type: 'number', description: `返回条数，默认 ${config.topK}` },
      },
      output: {
        schema: {
          type: 'object',
          additionalProperties: false,
          properties: {
            hits: {
              type: 'array',
              required: true,
              items: {
                type: 'object',
                additionalProperties: false,
                properties: {
                  memory: {
                    type: 'object',
                    required: true,
                    additionalProperties: false,
                    properties: {
                      id: { type: 'string', required: true },
                      content: { type: 'string', required: true },
                      category: { type: 'string', required: true },
                      tags: { type: 'array', required: true, items: { type: 'string' } },
                      createdAt: { type: 'string', required: true },
                      origin: { type: 'string', required: true, enum: ['agent', 'passive'] },
                    },
                  },
                  score: { type: 'number', required: true },
                },
              },
            },
            total: { type: 'number', required: true },
          },
        },
        render: (_args, value) => [
          {
            type: 'text',
            text: value.hits.length
              ? value.hits.map((h) => `[${h.score}] (${h.memory.category}) ${h.memory.content}`).join('\n')
              : '没有相关记忆。',
          },
        ],
        presentationMeta: (_args, value) => ({
          hits: value.hits.map((h) => ({ score: h.score, category: h.memory.category, content: h.memory.content })),
        }),
      },
      // 0.4.0：第二参是 ToolResult，额外数据从 result.meta（presentationMeta 的产物）取
      presentResult: (_args, result) => {
        const meta = result.meta as { hits: { score: number; category: string; content: string }[] } | undefined
        if (!meta) return undefined
        return {
          card: 'generic',
          title: `召回 ${meta.hits.length} 条记忆`,
          content: [{ type: 'text', text: meta.hits.map((h) => `[${h.score}] (${h.category}) ${h.content}`).join('\n') }],
        }
      },
      async execute(args) {
        const s = await ready()
        const hits = s.search(args.query, args.topK ?? config.topK)
        return { hits, total: hits.length }
      },
    }),
  )

  /* ---------- memory_forget ---------- */
  ctx.tools.register(
    defineTool({
      name: 'memory_forget',
      description: '按 id 删除一条记忆。id 来自 memory_recall 的结果（字段 id）。',
      parameters: {
        id: { type: 'string', required: true, description: '记忆 id，如 mem_abc123' },
      },
      output: {
        schema: {
          type: 'object',
          additionalProperties: false,
          properties: {
            removed: { type: 'boolean', required: true },
          },
        },
        render: (_args, value) => [
          { type: 'text', text: value.removed ? `已删除 ${_args.id}` : `没有找到 ${_args.id}` },
        ],
      },
      async execute(args) {
        const s = await ready()
        const removed = s.remove(args.id)
        if (removed) await persist(s)
        return { removed }
      },
    }),
  )
}

function splitTags(tags?: string): string[] {
  if (!tags) return []
  return tags
    .split(/[,，]/)
    .map((t) => t.trim())
    .filter(Boolean)
}
```

要点：

- `memory_forget` 的入参 id **来自 recall 的结构化字段**，不是从自然语言里解析——这正是第 005 篇「规范值」契约的落地；
- 去重逻辑：相同内容刷新时间而非重复入库；
- 每次写操作后经 `persist()` 串行调用 `flush()`，双写 JSON + MEMORY.md（JSON 是权威，MD 每轮回写重建）；两个文件各用带随机后缀的临时文件再 `rename`。
- 三个工具的 `output.schema` 根对象都写了 `additionalProperties: false` 与 `required: true`；`hits` 的元素对象写全了 `memory`（含 `origin` 枚举）/`score`，`render` 不再用 `any`。`memory_recall.presentResult` 改为 `(args, result)`，数据来自 `output.presentationMeta` 的 `result.meta`。

## 四、被动捕获：监听 session/event

被动捕获是记忆插件区别于普通存储工具的关键：**用户在对话里说「记住：xxx」，即使模型没有调用工具，也自动存档**。

先纠正两个会导致"监听不到 / 读到错东西"的事实（均按 0.4.0-rc.2 源码核对）：

1. **`session/event` 的回调签名是 `(session, event)`**——第一个参数是 `Session` 对象，第二个才是事件。写成 `(event) => …` 会把 Session 当事件用，`event.type` 永远是 `undefined`。声明原文见 `dsh-session/src/index.ts`：`'session/event'(this: Scoped<Session>, session: Session, event: SessionEvent): void`；运行时由 `dsh-session-store`（`session` 行）发布。同组还有 `session/created`、`session/disposed`、`session/flush(session)`。
2. **用户消息的会话事件类型是 `user/message`**（surface 事件家族：`system/message`、`developer/message`、`user/message`、`assistant/message`、`tool/result`）。0.4.0 里 surface 事件在类型化事件与追加输入中都必须带 `surfaceOp`（追加或替换），`event.data` 仍是消息本身；读取方可以用 `isAppendSurfaceEvent(event)` 先判“追加式 surface 事件”。`turn/*`、`step/*`、`tool/call` 是**持久化会话事件类型，不是同名 Cordis 事件**——只能从 `session/event` 里按 `type` 过滤。

```ts
import { isAppendSurfaceEvent } from '@deepseek-ai/dsh-session'

// 在 apply() 内追加
if (config.captureEnabled) {
  ctx.on('session/event', (session, event: any) => {
    if (!isAppendSurfaceEvent(event)) return   // ← 0.4.0：先排除替换式 surface 事件与非 surface 事件
    if (!isUserMessage(event)) return          // ← 再按 type 收窄到 user/message，别解析所有事件
    const text = extractText(event)
    if (!text) return
    const m = text.match(/(?:记住|remember)[:：]\s*(.{2,200})/i)
    if (!m) return
    void (async () => {
      try {
        const s = await ready()
        s.add(m[1].trim(), 'captured', [], 'passive', config.maxItems)
        await persist(s)                      // 走与工具相同的写队列
        ctx.logger.info('[memory-lite] captured: %s', m[1].slice(0, 40))
      } catch (error) {
        ctx.logger.warn(error)               // 被动捕获失败不能变成 unhandled rejection，也不能弄崩会话
      }
    })()
  })
}

/** 只认 user/message（事件类型是封闭联合，没有下划线变体） */
function isUserMessage(event: any): boolean {
  return event?.type === 'user/message'
}

/**
 * user/message 的 `event.data` 是 UserMessage（dsh-session/src/types.ts:311 把 'user/message' 映射到 UserMessage）：
 *   { id: MessageId, role: 'user', content: readonly ContentBlock[], source: MessageSource }
 * MessageBase 含 id/content/source，UserMessage 固定 role:'user'（dsh-llm/src/message.ts:164-189）。
 * ContentBlockMap 是可声明合并扩展的联合：text / reasoning / image / file / tool-call / tool-addition / tool-removal；
 * 文本块形如 { type: 'text', text: string }。
 */
function extractText(event: any): string | null {
  const content = event?.data?.content
  if (typeof content === 'string') return content          // 兼容早期 v0 会话
  if (!Array.isArray(content)) return null
  return content
    .filter((b: any) => b?.type === 'text')
    .map((b: any) => b.text as string)
    .join('')
}
```

> 工程建议：第一次接入某个事件时，**先只打印不处理**——`ctx.on('session/event', (session, e) => console.dir(e, { depth: 4 }))`，跑一轮真实会话看清结构。注意打印的**第一个参数是 Session**，别把 `session` 当成载荷的一部分。

还有两组相关事件值得知道：`session/flush(session)`（持久化排空时机，返回 `Promise<void> | void`，声明见 `dsh-session/src/index.ts`）；`agent/inbox/inserted` / `agent/inbox/claimed` / `agent/inbox/discarded`（载荷 `{ agent, message, ... }`，`claimed` 还带 `turn`，声明见 `dsh-agent/src/runtime-types.ts:383-402`）。它们与业务数据的关系是：后者是进程内通知，对应到持久化日志里的是 `agent/inbox/spliced` 这类会话事件，别混为一谈。

## 五、注入扩展点：先打印，后处理

社区插件有两种让记忆「主动可见」的思路：

| 思路 | 代表插件 | 机制 |
|------|----------|------|
| 每轮注入系统提示 | `futongxu9-maker/dsh-shared-memory` | MEMORY.md + USER.md 注入每个会话的 system prompt |
| 工具驱动 + 面板浏览 | `flymysql/dsh-memory` | recall 工具 + 设置页条目浏览，模型按需查 |

0.4.0 有两条**已验证**的注入路径。memory-lite 选择前者，由 `config.injectPrompt` 控制（默认 `false`）：

### 5.1 系统提示段：`ctx.systemPrompt.section()`（本插件已实现）

`@deepseek-ai/dsh-system-prompt` 提供 `ctx.systemPrompt` 注册表，`section(section)` 接收（`system-prompt/src/index.ts:64-105`）：

- `name`：逻辑来源名，同名段以最近作用域为准、同作用域最后一个活跃注册胜出；
- `order: number`：升序拼接，相同 order 再按名称的码元序。内置命名位置在 `SECTION_ORDERS`（`system-prompt/src/index.ts:192-228`：`HARNESS_IDENTITY: -1000`、`DEPLOYMENT_PERSONA_PREFIX: 0`、`BEHAVIOR_PROGRESS_UPDATES: 100`、工具段 1000–5000、部署 persona 后缀 10200 等）；本插件用 `order: 50`，即 persona 前缀之后、行为指引之前；
- `text: string | ((context: AssembleContext) => string)`：静态文本或每次组装时调用的提供者（本插件用闭包读 `store`）；还可选 `interpolate`（默认 true，本插件设 `false` 防止记忆原文里的 `{{…}}` 被当作变量插值）、`replacement`（文本变化时的前置通知）、`retirement`（退役通知）、`complete`（独占整段系统提示，本插件不用）；
- 注册归当前调用方插件 fiber 所有，随 memory-lite 卸载而释放；系统提示插件在每个拟议步骤之前组装，把变更作为增量 `system/message` 准入 Session（`dsh-system-prompt/README.zh.md`）。文本没变不会重复发送；卸载后若该 Session 见过此段，会收到退役通知。

实际注册代码就是 §三开头 `apply()` 里的 `if (config.injectPrompt) { ctx.systemPrompt.section({...}) }`。三个失败边界要注意：

1. `text` 提供者必须轻量、不能抛错（它会在每次组装时运行）；本插件在 `store` 尚未加载时返回空串；
2. **懒加载与首次组装的时序**：`store` 只有首次工具调用/被动捕获时才加载。如果第一次组装早于加载，首轮不会有记忆注入；加载完成后的下一次组装文本变化，才会写入系统段。要求首轮就有记忆，可在 `apply` 里先 `await ready()` 再注册（代价：插件激活要等读盘，且损坏的索引会让激活失败，与 `apply` 保持薄的准则相权衡）；
3. `injectPrompt: true` 时插件还依赖 `systemPrompt` 服务（`inject` 已声明它）；headless/acp/sdk 只要挂了 `dsh-system-prompt` 行（`dsh-base` 默认挂了）就满足。若把本插件放进没有该行的极小组合，插件会静默停在 PENDING，而不是报错。

### 5.2 步前改写消息：`agent/pre-step` waterfall（备选，未在本插件默认启用）

`agent/pre-step` 的 0.4.0 签名是（`dsh-agent/src/runtime-types.ts:416`）：`payload: { agent, messages: UserMessage[], turn, step, signal, modelSelection }`，`next: () => Promise<PreStepDecision>`；`PreStepDecision = { kind: 'reject' } | { kind: 'enter', messages: UserMessage[], startsRequestSeries?: true }`。所以“注入一条记忆上下文”可以这样写（示意，**本次未运行**）：

```ts
import { createUserMessage } from '@deepseek-ai/dsh-llm'

ctx.on('agent/pre-step', async (payload, next) => {
  const decision = await next()
  if (decision.kind !== 'enter') return decision
  const s = await ready()
  const items = s.list().slice(-20)
  if (!items.length) return decision
  const note = createUserMessage({
    content: [{ type: 'text', text: `[memory-lite]\n${items.map((m) => `- (${m.category}) ${m.content}`).join('\n')}` }],
    source: { kind: 'user' },   // 也可按 dsh-llm 的可合并 MessageSourceMap 声明自己的 kind
  })
  return { ...decision, messages: [note, ...decision.messages] }
})
```

与 5.1 的区别：这是把一条 `UserMessage` 放进**进入这一步的消息批次**，随该步写入 Session（可被后续历史、压缩看到），不是系统提示段；`next()` 必须调用（`agent/pre-step` 是 waterfall），并且要用返回的 `decision` 而不是忽略它。`agent.inject(userMessage)` 则是另一条路：把上下文排到**下一次** pre-step，空闲 agent 不会被唤醒（`dsh-agent/src/runtime-types.ts:299-314`）——在本步监听器里调用它通常赶不上本步。

memory-lite 默认**不注入**：三个工具 + 被动捕获已经可用；需要主动注入时开 `injectPrompt`，走 5.1 的受控路径。旧稿那段 `ctx.on('agent/pre-step', async (payload: any, next: any) => { ... return next() })` 伪代码既丢了 `next()` 的返回值（`PreStepDecision`），也没有真正注入任何东西，已替换为上面两节可核对的写法。

## 六、运行验证剧本

```yaml
- insert:
    - id: memory-lite
      name: '/absolute/path/to/memory-lite/src/index.ts'
      config:
        dataDir: '~/.dsh/memory-lite'
        maxItems: 500
        captureEnabled: true
        injectPrompt: false      # 想每轮带最近记忆时改为 true（走 systemPrompt.section，见 §五）
        injectLimit: 20
```

**第一幕：主动记忆**

> 记住：这个项目的测试命令是 pnpm test，发布前必须全绿

预期：`memory_remember(content="...", category="project")`，返回 id；`~/.dsh/memory-lite/MEMORY.md` 出现对应行。

**第二幕：新会话召回**（刷新页面开新会话）

> 这个项目跑测试用什么命令？

预期：模型先 `memory_recall(query="测试命令")`，基于召回结果回答「pnpm test」。

**第三幕：被动捕获**

新会话里直接输入：

> 记住：值班表每周一更新

预期：即使模型没有调用工具，终端出现 `[memory-lite] captured: 值班表每周一更新`，且 MEMORY.md 中多出 `(captured)` 条目。

**第四幕：遗忘**

> 把刚才那条值班表的记忆删掉

预期：`memory_recall` 找到 id → `memory_forget(id)` → MEMORY.md 同步移除。

## 七、测试

```ts
// test/memory.test.ts
import { test } from 'node:test'
import assert from 'node:assert'
import { writeFile } from 'node:fs/promises'
import { tmpdir } from 'node:os'
import { join } from 'node:path'
import { MemoryStore } from '../src/index.ts'

async function makeStore() {
  return MemoryStore.open(join(tmpdir(), `mem-test-${Date.now()}.json`))
}

test('remember 后能 recall', async () => {
  const s = await makeStore()
  s.add('测试命令是 pnpm test', 'project', [], 'agent', 100)
  const hits = s.search('测试命令', 5)
  assert.ok(hits.length > 0)
  assert.match(hits[0].memory.content, /pnpm test/)
})

test('重复内容去重', async () => {
  const s = await makeStore()
  s.add('同一条内容', 'general', [], 'agent', 100)
  s.add('同一条内容', 'general', [], 'agent', 100)
  assert.strictEqual(s.list().length, 1)
})

test('超出上限淘汰最旧', async () => {
  const s = await makeStore()
  for (let i = 0; i < 10; i++) s.add(`内容${i}`, 'general', [], 'agent', 5)
  assert.strictEqual(s.list().length, 5)
  assert.ok(!s.list().some((m) => m.content === '内容0'))
})

test('forget 按 id 删除', async () => {
  const s = await makeStore()
  const item = s.add('待删除', 'general', [], 'agent', 100)
  assert.strictEqual(s.remove(item.id), true)
  assert.strictEqual(s.remove('不存在的id'), false)
})

test('flush 双写且 Markdown 可读', async () => {
  const s = await makeStore()
  s.add('发布走 canary', 'ops', ['deploy'], 'agent', 100)
  await s.flush()
  const md = s.toMarkdown()
  assert.match(md, /# MEMORY/)
  assert.match(md, /发布走 canary/)
  assert.match(md, /`deploy`/)
})

test('损坏的 JSON 抛错而不是当作空库', async () => {
  const file = join(tmpdir(), `mem-bad-${Date.now()}.json`)
  await writeFile(file, '{ not json', 'utf8')
  await assert.rejects(() => MemoryStore.open(file))
})
```

**运行注意**：与 006 相同，纯 Node 类型剥离不重写模块说明符，所以测试从 `.ts` 源导入要写 `'../src/index.ts'`；可用 `node --test test/memory.test.ts` 在 Node v24.22.3 上试跑（**本次未实际执行**）。`src/index.ts` 顶层会解析 `@deepseek-ai/cordis`、`@deepseek-ai/schemastery`、`@deepseek-ai/dsh-tools` 的导入，跑单测前要把这些开发依赖装好。`makeStore()` 用 `Date.now()` 生成文件名，同一毫秒内并行创建的两个测试会撞文件名；要并发跑就再加一个随机后缀。**没有测试覆盖的部分**：`ctx.systemPrompt.section` 的注册/退役、`session/event` 的被动捕获、以及工具注册本身的 schema 校验——它们需要真实 DSH 运行时或 testkit，本次未联调，别把单测通过当作端到端可用。

### 7.1 0.4.0 迁移核对清单（memory-lite）

- [x] `output.schema` 三个根对象补 `additionalProperties: false` 与 `required: true`；`hits` 元素写全嵌套 `memory`/`score`。
- [x] `presentResult` 改 `(args, result)`，从 `result.meta` 取 `presentationMeta` 的产物；不再返回不存在的 `{card:'search', query, hits}` 形状。
- [x] `MemoryStore.open` 只在 `ENOENT` 时用空库；损坏 JSON 抛错，并新增回归测试。`flush()` 两个临时文件带随机后缀。
- [x] 并发写入经 `persist()` 串行；被动捕获的异步块用 `try/catch` 兜底，失败只记日志。
- [x] 调用 `ctx.on('session/event', (session, event) => …)` 前先用 `isAppendSurfaceEvent(event)` 再判 `user/message`；`inject` 声明加入 `sessions`（`ctx.sessions` 由 `dsh-session-store` 提供）。
- [x] 去除“注入方式待定”的占位：实现 `ctx.systemPrompt.section()` 注入（`config.injectPrompt` 默认关），并给出 `agent/pre-step` 的已验证备选形状。
- [ ] 未做：真实会话里验证“模型没有调用工具也能捕获”、`injectPrompt` 文本变化触发的系统消息增量、卸载后的退役通知——这些依赖运行中的 DSH，本次只核对了类型与文档。

## 八、与社区插件的对照

| 插件（前稿社区信息，本次未联网复核） | 机制 | memory-lite 的取舍 |
|------|------|--------------------|
| `flymysql/dsh-memory` | 三工具 + 每轮注入 + 设置页 | 工具一致；注入留作扩展点（默认关） |
| `ICCuse/dsh-file-memory` | 会话笔记文件，抗上下文压缩 | 可扩展：recall 结果写入会话笔记 |
| `futongxu9-maker/dsh-shared-memory` | MEMORY.md 注入系统提示 | memory-lite 已实现 `systemPrompt.section` 注入（默认关），形状见 §五 |
| `modusensus/dsh-mneme` | SQLite + Markdown 镜像 + 后台巩固 | 存储可换 SQLite；巩固可作后台任务（第 009 篇） |
| `Phant0Meow/dsh-memory-meow` | PROJECT.md 快照注入首条消息 | 按项目分文件即可：dataDir 指向项目目录 |

## 九、扩展方向

1. **项目隔离**：`dataDir` 设为 `<workspace>/.memory/`，每个项目独立记忆（对标 dsh-memory-meow）；
2. **后台巩固**：把「去重/合并/冲突裁决」做成后台任务（第 009 篇的 `ctx.jobs` 模式）；
3. **引用式记忆**：召回结果带 `(sessionId, eventRange)` 引用，可展开回原始日志（对标 `Jesse-njx/dsh-memory`）；
4. **压缩抗丢**：把关键记忆同步进会话笔记文件，无损挺过上下文压缩（对标 ICCuse/dsh-file-memory）；
5. **安全加固**：记忆可能含敏感信息，读写过策略钩子脱敏（第 009 篇）。

## 十、练习

1. 给 `memory_recall` 增加 `category` 过滤参数，并更新测试；
2. 实现 `memory_list(category?)` 工具，返回全部条目（带分页参数 `offset/limit`）；
3. 把被动捕获的 `isUserMessage` / `extractText` 收窄成不依赖 `any` 的实现：给 `ctx.on('session/event', (session, event) => …)` 的回调标注 `SessionEvent`（从 `@deepseek-ai/dsh-session/types` 导入），先用 `isAppendSurfaceEvent` 与 `event.type === 'user/message'` 收窄，再读 `event.data.content`；写一个纯函数测试拿构造的事件验证 `extractText`；
4. （进阶）实现启动时若 `memories.json` 缺失但 `MEMORY.md` 存在，则从 Markdown 重建索引（`- [id] \`tag\` content` 行的解析）。

## 小结

- 记忆插件 = 三工具（结构化契约）+ 被动捕获（事件系统）+ 双写存储（JSON 权威 + MD 镜像）；
- **`ctx.on('session/event', (session, event) => …)`：第一个参数是 Session**，写成单参数会把 Session 当事件；
- 用户消息的会话事件类型是 `user/message`（`event.data` 是 `UserMessage`，surface 事件 0.4.0 带 `surfaceOp`，用 `isAppendSurfaceEvent` 先筛追加式）；`turn/*`、`step/*`、`tool/call` 是会话事件类型，不是 Cordis 事件；
- 事件集成第一课：**先打印后处理**，再收窄为精确判断；被动捕获的异步块要自己兜错，失败记日志而不是丢成 unhandled rejection；
- 注入不再“待定”：`ctx.systemPrompt.section({name, order, text})` 是已核实的系统提示段路径（本插件用 `config.injectPrompt` 默认关）；`agent/pre-step` waterfall 可通过 `{kind:'enter', messages}` 改写进入步骤的消息，`agent.inject()` 只保证下一次 pre-step 可见而不唤醒空闲 agent；
- 召回打分保持简单可解释：词重叠 + 新近度半衰期；
- 下一篇从单个插件走向架构：事件系统深水区、服务提供与三层能力拆分。

---

**系列导航**：[001 系列导读](/posts/tech/ai/agent/deepseek-harness-dev-001/) · [上一篇：006 实战知识库插件](/posts/tech/ai/agent/deepseek-harness-dev-006/) · [下一篇：008 事件与服务](/posts/tech/ai/agent/deepseek-harness-dev-008/) · [原理篇参考：013 主循环与工具链路](/posts/tech/ai/agent/deepseek-harness-dev-013/)
