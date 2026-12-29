---
title: "AI Agent-deepseek-harness插件开发009 安全策略钩子与后台任务"
date: 2026-10-19T13:30:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/AI/Agent"]
tags: ["AI", "Agent", "DeepSeek Harness", "插件开发", "dsh", "安全", "策略钩子", "后台任务"]
---

## 概述

插件拿到的是与 Harness 同级的运行时能力：能注册工具、读文件、发请求。安全因此不是可选项，而是插件设计的默认组成。本篇分两部分：**策略钩子**（把权限与脱敏做成策略而不是焊死在工具里）和**后台任务**（长工作的正确生命周期）。对标社区 `secret-guard`、`safety-net`、`PerryLink/dsh-defend` 等安全插件的核心思路。

> **版本基线**：以本机 `@deepseek-ai/dsh@0.4.0-rc.2` 安装文档与源码核对，日期 **2026-12-29**。安装根为 `…/resources/app.asar/dsh/node_modules/@deepseek-ai/`。本篇代码按该版本公开接口编写；本次只读核对，未在独立插件工程中编译或运行。

## 一、安全模型：策略与工具分离

社区安全插件的共识做法：**权限和沙箱做成策略，不写进工具本体**。框架在工具执行流水线上提供一排扩展点：

| 扩展点 | 职责 | 典型用途 |
|--------|------|----------|
| `pre-execute` | 可扩展的允许/拒绝/取消/询问策略 | 命令白名单、路径保护 |
| 审批 | `pre-execute` 返回 `ask` 后，由 `ctx.approval` 取得一次性决定 | 人工或受控机器应答 |
| `guard` | 审批后的**单调拒绝**，后续监听器无法撤销 | 红线兜底（如禁止 `rm -rf /`） |
| `execute` 包装器 | 给分发加截止时间、重试或指标采集 | 超时治理 |
| `post-execute` | 替换展示内容**或**规范值、拦截结果、附加模型可见上下文 | 脱敏、结果改写 |
| `projectContent` / `finalizeContent` | 工具自身准备/收尾展示内容 | 图文投影、最终展示约束 |
| `result` | 只读观测归一化后的不可变结果 | 审计日志 |

注意两个语义细节：

- **内容替换不影响程序侧取值**（PTC 程序拿到的还是原值）；
- **保密策略要屏蔽或替换值本身**，而不是只改展示。

### 1.1 精确接线：谁在哪一步、能不能翻案

`dsh-tools@0.4.0-rc.2` 的调用流水线是**固定顺序**的，选错位置就等于写错语义：

```
tools/pre-execute  （waterfall，可重排）→ 允许/拒绝/取消/询问
      ↓  若为 ask，先经 ctx.approval → allowed-once / 拒绝 / 取消 / unavailable
      ↓
已注册 guard       （ctx.tools.guard(fn)，同步、单调）→ 只能拒绝，后续监听器无法翻案
      ↓
tools/execute      （环绕包装）→ 超时/重试/指标；可替换 signal，但执行器会与调用方 signal 融合
      ↓
定义自己的 projectContent → 预览/准备展示内容
      ↓
tools/post-execute → 检查、替换 content 或 value（二选一）、阻止、附加有序上下文
      ↓
定义自己的 finalizeContent → 工具持有的最后一步内容处理
      ↓
tools/result       （emit，只读）→ 观测冻结后的最终结果
```

三个直接影响写法的约束：

- **`tools/pre-execute` 不能改写 `exec.arguments`**（有意设计，避免日志与实际运行内容脱节）。需要改写模型输入时应在步骤准入/投影层完成，而不是劫持已经快照并准备执行的参数。
- **guard 是"单调"的**：同步函数，只能返回拒绝或留空；它没有 `allow` 结果。管线的实际顺序是 `pre-execute →（ask 的）approval → guard`，所以需要异步询问用户的规则放在 `pre-execute` 返回 `ask`，硬红线放 `guard`。
- **结果码要区分来源**：`ABORTED_BEFORE_DISPATCH`、`ABORTED`、`TOOL_TIMEOUT` 有明确语义；未知工具是 `UNKNOWN_TOOL`。工具自己抛出的 `HarnessError` 保留其 `code`，普通 `Error` 会变成失败结果但未必带结构化 `info.code`。审计读取 `result.error?.info`，不要只解析展示文本。

### 1.1 三个彼此独立的权限轴

0.4.0 的安装包把“文件能不能改”“这一次操作要不要批准”“UI 上一次选哪个组合预设”分开：

| 机制 | 当前实现/行为 | 边界 |
|------|---------------|------|
| 文件沙箱策略 | `ctx.sandboxPolicy`，有效模式优先取显式授权、外层提权、Session 的 `sandbox/mode` 事件，最后回退部署默认值 | 只约束文件操作，不覆盖网络、进程等策略 |
| 强制围栏 | `dsh-fs-sandbox` 围栏 `writeText/writeBytes/editText/patchText/deleteFile/moveFile`；沙箱 shell 执行器消费同一策略 | 读取/列出不因 `read-only` 被拒；`danger-full-access` 不加围栏 |
| 一次性审批 | `ctx.approval.request()`；策略 `ask` 交给组合的应答者，`never` 在分发前确定性拒绝 | 没有应答者或应答者失败时 fail-closed；只有 `allowed-once`，不保存长期规则；要求处于尚未结束的轮次 |
| 用户预设 | `ctx.permissionPresets` 把沙箱模式与审批策略捆绑，供 `/permission` 或设置页选择 | 预设本身不执行权限；实际值仍由沙箱与审批服务维护 |

本机 `dsh-base/cordis.patch.yml` 给出的部署默认是：`DSH_PERMISSION_MODE ?? 'workspace-write'`；非 `danger-full-access` 时审批默认 `ask`，`danger-full-access` 对应 `never`。这不是 `dsh-sandbox-policy` 单包默认值（它单独加载时默认 `read-only`），引用时必须说清“哪个组合的默认”。

此外，`dsh-user-approval` 的请求只携带 agent、工具名、原因、可选调用 id 等，**不携带工具参数正文**。需要让审批人看到命令时，应通过 `displayReason` 或上层 UI 投影提供必要的摘要，同时避免把密钥写进提示；不要把“审批”当成完整的内容审计。

> 本节依据：`dsh-tools/README.zh.md` 与 `src/pipeline.ts`、`src/contracts.ts`、`src/events.ts`、`src/index.ts`；`dsh-sandbox-policy/README.zh.md`；`dsh-fs-sandbox/README.zh.md`；`dsh-user-approval/README.zh.md`；`dsh-permission-presets/README.zh.md`；`dsh-base/cordis.patch.yml`。

## 二、稳定落点一：审计日志（tools/result）

官方事件文档确认 `tools/result` 是 Cordis 事件，载荷为 `(exec, result)`。审计插件只用这一个事件就能覆盖全部工具调用：

```ts
// src/index.ts
import { appendFile, mkdir } from 'node:fs/promises'
import { homedir } from 'node:os'
import { dirname, join } from 'node:path'
import type { Context } from '@deepseek-ai/cordis'
import z from '@deepseek-ai/schemastery'
import { defineTool } from '@deepseek-ai/dsh-tools'
import type {} from '@deepseek-ai/dsh-fs'

export interface Config {
  auditLog: string
  redact: boolean
  patterns: string[]
}

export const Config: z<Config> = z.object({
  auditLog: z.string().default('~/.dsh/audit-lite/audit.jsonl').description('审计日志文件'),
  redact: z.boolean().default(true).description('记录前脱敏'),
  patterns: z.array(z.string()).default([
    'sk-[A-Za-z0-9]{20,}',              // API Key 形态
    'AKIA[0-9A-Z]{16}',                 // AWS AccessKey
    '-----BEGIN [A-Z ]*PRIVATE KEY-----',// PEM 私钥
  ]).description('脱敏正则列表'),
})

export const name = 'audit-lite'
// fs 用于扫描工具，让路径解析/读取留在 Harness 的文件服务内。
export const inject = ['tools', 'fs']

export function apply(ctx: Context, config: Config) {
  const logFile = expandHome(config.auditLog)
  const redactRegexes = config.patterns.map((p) => new RegExp(p, 'g'))
  const scanRegexes = config.patterns.map((p) => new RegExp(p))

  // 串行写入；插件卸载时由 effect 的 disposer 等待尚未完成的写入。
  let pending: Promise<void> = mkdir(dirname(logFile), { recursive: true }).catch((error: unknown) => {
    ctx.logger.warn(`audit-lite: cannot create log directory: ${String(error)}`)
  })

  function redact(text: string): string {
    return redactRegexes.reduce((acc, re) => acc.replace(re, '[REDACTED]'), text)
  }

  function safetyText(text: string): string {
    return config.redact ? redact(text) : text
  }

  function persist(line: string): void {
    pending = pending
      .then(() => appendFile(logFile, `${line}\n`, 'utf8'))
      .catch((error: unknown) => {
        // 审计失败不应反向中断工具调用，但必须出现在宿主日志里。
        ctx.logger.warn(`audit-lite: append failed: ${String(error)}`)
      })
  }

  ctx.effect(() => () => pending, 'audit-lite log flush')

  // 1) 审计：每次工具结果落一条 JSONL。不写 result.value，避免在日志里复制规范值。
  ctx.on('tools/result', (exec, result) => {
    const text = result.content
      .map((block) => (block.type === 'text' ? block.text : `[${block.type}]`))
      .join('')
    const args = JSON.stringify(exec.arguments) ?? ''
    const meta = result.meta === undefined ? undefined : JSON.stringify(result.meta)
    const record = {
      ts: new Date().toISOString(),
      callId: exec.callId,
      tool: exec.name,
      args: safetyText(args),
      isError: result.isError,
      ...(result.isError
        ? {
            error: {
              message: safetyText(result.error.message),
              ...(result.error.info === undefined
                ? {}
                : {
                    info: {
                      name: result.error.info.name,
                      code: result.error.info.code,
                      ...(result.error.info.reason === undefined
                        ? {}
                        : { reason: safetyText(result.error.info.reason) }),
                    },
                  }),
            },
          }
        : {}),
      content: safetyText(text.slice(0, 2000)),
      ...(meta === undefined ? {} : { meta: safetyText(meta.slice(0, 2000)) }),
    }
    persist(JSON.stringify(record))
  })

  // 2) 工具化：让模型自己也能扫敏感信息
  ctx.tools.register(
    defineTool({
      name: 'secret_scan',
      description:
        '扫描文本中的敏感信息（API Key、私钥、令牌等），返回命中位置与类型，不返回明文。'
        + '适用：提交前自查、日志检查。',
      parameters: {
        path: { type: 'string', required: true, description: '要扫描的本地文件路径' },
      },
      output: {
        schema: {
          type: 'object',
          properties: {
            scanned: { type: 'string' },
            findings: { type: 'array' },
          },
        },
        render: (_args, value) => [
          {
            type: 'text',
            text: value.findings.length
              ? value.findings.map((f: any) => `第 ${f.line} 行命中「${f.kind}」`).join('\n')
              : '未发现敏感信息。',
          },
        ],
      },
      async execute(args, exec) {
        const target = await ctx.fs.resolve(args.path, { signal: exec.signal })
        const text = await ctx.fs.readText(target, exec.signal)
        const findings: { line: number; kind: string }[] = []
        const kinds = ['api-key', 'aws-access-key', 'private-key']
        text.split('\n').forEach((line, i) => {
          scanRegexes.forEach((re, pi) => {
            if (re.test(line)) findings.push({ line: i + 1, kind: kinds[pi] ?? `pattern-${pi}` })
          })
        })
        return { scanned: args.path, findings }
      },
    }),
  )
}

function expandHome(p: string): string {
  if (p === '~') return homedir()
  return p.startsWith('~/') || p.startsWith('~\\') ? join(homedir(), p.slice(2)) : p
}
```

### 2.1 设计要点

- **审计与工具解耦**：审计走事件（观测一切调用），扫描走工具（模型主动用）；
- **脱敏在记录侧**：日志文件不落明文——审计日志本身就是高价值目标；
- **findings 不含明文**：只报行号与类型，模型不需要看到密钥内容；
- **patterns 进 Config**：不同团队有不同红线，yaml 可改。
- **不要记录 `result.value`**：它是程序侧规范值，可能在 `content` 已脱敏后仍带原文；需要审计值时先定义字段级白名单。
- **写入是可观测的异步行为**：`tools/result` 监听器不等待磁盘；示例把写入串成队列，并在卸载 effect 中等待队列结束。进程被强杀时仍可能丢尾部，合规要求“先审计后执行”时需要在执行前持久化意图，而不是依赖结果事件。
- **扫描也走 `ctx.fs`**：`resolve → readText` 让路径身份、取消和未来的远程执行主机统一；不要把模型可控路径直接交给裸 `node:fs`。审计日志是宿主固定的运维落点，才由插件直接写本地。

## 三、稳定落点二：把「红线」做成可执行策略

先把命令判定写成纯函数，便于表驱动单测；再接两层：`pre-execute` 负责可询问的规则，`guard` 负责不可翻案的硬红线。下面代码按 0.4.0-rc.2 的 `PreToolDecision` 与 `ToolGuard` 签名编写，未实际编译。

```ts
export interface Verdict { action: 'allow' | 'ask' | 'block'; reason?: string }

const HARD_BLOCKS = [
  { re: /\brm\s+(-\w+\s+)*-\w*[rf]/, why: '递归/强制删除' },
  { re: /\bgit\s+push\b[^\n]*\s--force(?:\s|$)/, why: '强制推送' },
  { re: /\bgit\s+reset\s+--hard/, why: '硬重置丢弃改动' },
  { re: /\bdd\s+if=/, why: '原始磁盘写入' },
  { re: />\s*\/dev\/sd[a-z]/, why: '直接写块设备' },
]

const CONFIRM = [
  { re: /\bgit\s+clean\b/, why: '清理未跟踪文件' },
  { re: /\bchmod\s+-R\b/, why: '递归修改权限' },
]

export function judge(command: string, allowlist: string[] = []): Verdict {
  const normalized = command.trim()
  // 硬红线优先于白名单，避免一条 "rm" 白名单把 "rm -rf /" 放过去。
  for (const d of HARD_BLOCKS) {
    if (d.re.test(command)) return { action: 'block', reason: d.why }
  }
  if (allowlist.some((prefix) => normalized === prefix || normalized.startsWith(`${prefix} `))) {
    return { action: 'allow' }
  }
  for (const d of CONFIRM) {
    if (d.re.test(command)) return { action: 'ask', reason: d.why }
  }
  return { action: 'allow' }
}
```

接线时必须区分“询问”和“硬拒绝”：

```ts
import type { Context } from '@deepseek-ai/cordis'
import type { ToolExecution } from '@deepseek-ai/dsh-tools'

const SHELL_TOOLS = new Set(['bash', 'pwsh'])

function commandOf(exec: Readonly<ToolExecution>): string | undefined {
  const args = exec.arguments
  if (typeof args !== 'object' || args === null) return undefined
  const command = (args as { command?: unknown }).command
  return typeof command === 'string' ? command : undefined
}

export function apply(ctx: Context, allowlist: string[] = []) {
  // 允许=next()；硬拒绝=直接返回 deny；需要人确认=返回 ask，由审批服务 fail-closed 处理。
  ctx.on('tools/pre-execute', async (exec, next) => {
    if (!SHELL_TOOLS.has(exec.name)) return next()
    const command = commandOf(exec)
    if (command === undefined) {
      return { kind: 'deny', reason: 'shell call is missing a string command' }
    }
    const verdict = judge(command, allowlist)
    if (verdict.action === 'block') {
      return { kind: 'deny', reason: `blocked by command policy: ${verdict.reason}` }
    }
    if (verdict.action === 'ask') {
      return {
        kind: 'ask',
        reason: `confirm ${verdict.reason}`,
        displayReason: { en: 'Allow this shell command?', zh: '允许执行这条命令吗？' },
      }
    }
    return next()
  }, { prepend: true })

  // guard 只返回拒绝或 undefined；同一判定在这里再跑一次，确保后续放宽 pre-execute
  // 或直接进入分发的路径仍绕不过硬红线。
  ctx.tools.guard((exec) => {
    if (!SHELL_TOOLS.has(exec.name)) return undefined
    const command = commandOf(exec)
    if (command === undefined) {
      return { reason: 'shell call is missing a string command', info: { name: 'PolicyError', code: 'COMMAND_INVALID' } }
    }
    const verdict = judge(command, allowlist)
    return verdict.action === 'block'
      ? { reason: `blocked by command policy: ${verdict.reason}`, info: { name: 'PolicyError', code: 'COMMAND_BLOCKED' } }
      : undefined
  })
}
```

三个容易写错的边界：

1. **不要在 guard 里做异步审批**。`ToolGuard` 的签名为 `(exec) => string | ToolGuardDenial | undefined`；异步策略只能在前面的 `pre-execute` 返回 `ask`。
2. **`pre-execute` 可被同一 waterfall 中的其他监听器包围/重排**，所以不能把“绝不放过某条命令”只押在它上面；硬红线必须在 guard 再检查一次。
3. **不要只匹配未归一化的字符串**。示例只处理标准空格；生产规则要覆盖换行、shell 引用、`sh -c`、PowerShell 别名/编码命令等，并采用允许优先或解析器级判定。正则示例用于教学，不足以构成真正的命令安全解析器。

如果只做非侵入式验证，也可以注册 `command_check` 工具让模型主动预检；但它只是建议，不能替代真正的执行门禁。

## 四、后台任务：长工作的正确生命周期

会跑很久的工具（全量重建索引、长视频转写）不该阻塞一次工具调用。DSH 里的真实分层是这样的：

| 角色 | 包 | 说明 |
|------|-----|------|
| 抽象注册表 seam | `@deepseek-ai/dsh-jobs` | 声明 `ctx.jobs`；包含抽象类 `JobRegistry`，直接把它作为插件行加载会抛错 |
| 进程内实现 | `@deepseek-ai/dsh-jobs-local` | 真正提供 `ctx.jobs`；任务和输出环都在本进程内存中，进程退出即消失 |
| 控制器 + 模型工具 | `@deepseek-ai/dsh-tool-jobs` | 注册 `job_output / job_list / job_kill`，调用 `ctx.jobs.attachController()`，并负责完成通知 |
| 可选 UI 观察 | `@deepseek-ai/dsh-api-job-controller` + `dsh-client-ui-jobs` | 经 Remote 流观察保留输出；使用非消耗的 `readAt`，不抢模型游标 |

关键边界：**组合里没有挂载一个服务于该所有者的控制器时，`start()` 会在生产方 `run()` 之前失败**，错误码 `JOB_CONTROLLER_UNAVAILABLE`；`dsh-tool-jobs` 在 `apply` 中附加这个控制器。所以“有 `ctx.jobs` 却 start 不了”不是 bug，是缺控制器或控制器不在该所有者的 scope 链上。

`JobSpec` 与 `start()` 的真实形状（核对自 `dsh-jobs/src/types.ts`、`src/index.ts`、`src/view.ts`）：

```ts
interface JobSpec {
  kind: string                    // id 前缀：<kind>-<16 位小写十六进制 uuid>
  label: string                   // 模型可见的一行标签，非空
  description?: string            // UI 标题；缺省回退 label
  owner?: SessionId               // 省略 = 无主任务，任何调用方都可读写和控制
  toolCall?: { callId: string; rootCallId: string }
  attached?: boolean              // true = 前台附着任务，promote 时再 detach 到后台名册
  outputLimitBytes?: number       // 单次模型侧读取/通知的字节上限，正整数
  output?: JobOutputSource[]      // 拉取源 { channel?, read(fromByte) }；由注册表按泵送间隔读取
  run(job: JobHandle): JobHooks   // 预检通过后同步调用一次；返回值必须是 hooks
}

interface JobHandle {
  readonly id: JobId
  append(text: string, options?: { channel?: 'stdout' | 'stderr' | 'log'; gapBefore?: true }): void
  updateProgress(line: string): void
}

interface JobHooks {
  cancel(reason?: string): void   // 必须同步、幂等，最终让 done 结算
  done: Promise<JobOutcome>       // 不得 reject；resolve 时 status 为 completed/killed/failed
}

// 关键：同步返回 JobId，不是 Promise，也不是 Job 对象。
const id: JobId = ctx.jobs.start(spec)
```

`JobRegistry` 的操作现在是 `list / get / read / readAt / kill / wait / detach / remove`，以及 `events.subscribe(filter, listener)`；`detach` 和 `detached` 事件是 0.4.0-rc.2 的现有接口。`JobOutcome` 是 `{ status: 'completed' | 'killed' | 'failed', detail?, exitCode?, result? }`，其中 `result` 只由结算后的第一次模型 `read()` 交付。

预检或启动拒绝不会留下 job id 或执行资源：没有控制器是 `JOB_CONTROLLER_UNAVAILABLE`；所有者 Agent 不在线是 `JOB_OWNER_NOT_LIVE`；超过每所有者上限是 `JOB_LIMIT_REACHED`；`kind`/`label` 空串或 `outputLimitBytes` 非正整数是普通配置错误。`dsh-jobs-local` 默认每个所有者最多 10 个 `running + stopping` 任务，输出环运行期 256 KiB、结算后 16 KiB；这些是保留量，不是模型侧读取上限。

### 4.1 取消信号的语义（高频出错点）

```
start() 成功发布任务后：
  工具调用的 exec.signal  →  代表「这次调用/这次等待是否还继续等」，不自动终止已发布工作
  ctx.jobs.kill(id, caller, reason)  →  真正请求任务取消；任务在 done 结算后才算停止
  ctx.jobs.wait(id, timeoutMs, caller, signal)  →  超时或传入 signal 中止只结束等待，不取消任务
```

`dsh-tool-jobs` 的 `job_output(wait: true)` 会在结算、超时或当前步骤有用户输入排队时返回；后两者让任务保持运行。若调用方中止了自己的等待，之后再用 `job_output` 仍可读后续输出。不要把“取消等待”写成“取消工作”。

结构化 id 必须从 `start()` 返回值写入工具规范值（例如 `jobId`），不能解析“started background job bash-1”这类文案。

### 4.2 设计稿：给 kb-lite 加一个「目录全量入库」后台任务

kb-lite 目前只有单文档入库。下面新增一个“把整个目录递归入库”的工具，并保留 `walkFiles` / `rebuildOne` 两个领域函数作为待接入实现：

```ts
import type { Context } from '@deepseek-ai/cordis'
import { defineTool, ToolContextUnavailableError } from '@deepseek-ai/dsh-tools'
import type { JobOutcome } from '@deepseek-ai/dsh-jobs'

declare module '@deepseek-ai/dsh-jobs/view' {
  interface JobKindMap {
    'kb-rebuild': 'kb-rebuild'
  }
}

export const inject = ['tools', 'jobs']

export function apply(ctx: Context, config: { backgroundRebuild: boolean }) {
  ctx.tools.register(defineTool({
    name: 'kb_rebuild',
    description: '在后台重建整个目录的知识库索引。只接受目录；用于大量文档的完整重建。',
    parameters: {
      dir: { type: 'string', required: true, description: '要重建的目录' },
    },
    output: {
      schema: {
        type: 'object',
        additionalProperties: false,
        properties: {
          kind: { type: 'string', required: true },
          jobId: { type: 'string', required: true },
        },
      },
      render: (_args, value) => [{
        type: 'text',
        text: `已启动后台重建任务 ${value.jobId}；用 job_output 查看进度，用 job_kill 停止。`,
      }],
    },
    async execute(args, exec) {
      if (!config.backgroundRebuild) {
        throw new ToolContextUnavailableError('kb_rebuild is disabled by backgroundRebuild=false')
      }
      const owner = exec.agent?.id
      if (owner === undefined) {
        throw new ToolContextUnavailableError('kb_rebuild requires an owning Agent/Session')
      }

      const id = ctx.jobs.start({
        kind: 'kb-rebuild',
        label: `rebuild ${args.dir}`,
        description: 'Knowledge-base directory rebuild',
        owner,
        toolCall: { callId: exec.callId, rootCallId: exec.rootCallId },
        outputLimitBytes: 64 * 1024,
        run(job) {
          const controller = new AbortController()
          let cancelReason: string | undefined
          let rebuilt = 0
          let total = 0

          // run 本身同步返回；把长工作放进 Promise，且让 done 永不 reject。
          const done = (async (): Promise<JobOutcome> => {
            try {
              const files = await walkFiles(args.dir)
              total = files.length
              job.updateProgress(`0/${total}`)
              for (const file of files) {
                if (controller.signal.aborted) {
                  return { status: 'killed', detail: cancelReason }
                }
                await rebuildOne(file, controller.signal)
                rebuilt += 1
                job.updateProgress(`${rebuilt}/${total}`)
                job.append(`rebuilt ${file}\n`, { channel: 'stdout' })
              }
              return { status: 'completed', result: `rebuilt ${rebuilt} of ${total} files` }
            } catch (error) {
              if (controller.signal.aborted) {
                return { status: 'killed', detail: cancelReason }
              }
              return {
                status: 'failed',
                detail: error instanceof Error ? error.message : String(error),
              }
            }
          })()

          return {
            cancel(reason) {
              if (controller.signal.aborted) return
              cancelReason = reason
              controller.abort(reason)
            },
            done,
          }
        },
      })

      return { kind: 'background' as const, jobId: id }
    },
  }))
}
```

要点：

- **是否允许后台由配置决定**；该插件在 `inject` 里硬依赖 `jobs`，没有 `jobs-local` 时不会激活。
- **`run` 同步返回 hooks**，不是 `async run(signal)`；取消信号由生产方自己的 `AbortController` 提供，并必须被 `rebuildOne` 实际观察。
- **`cancel` 同步且幂等**，最终通过 `done` 的 `killed` 结算；`done` 只能 resolve，异常在内部转成 `{ status: 'failed' }`。
- **返回结构化 `jobId`**，而不是让模型从提示文案抠字符串。
- `job_output`、`job_list`、`job_kill` 在默认基座已经由 `dsh-tool-jobs` 提供；不需要重复注册同名工具。

### 4.3 没有 jobs 时的降级方案

如果组合里没有 `ctx.jobs`，不要假装后台任务仍能 `start()`：会得到依赖等待或 `JOB_CONTROLLER_UNAVAILABLE`。这时提供另一条前景工具，用“分段 + 游标”模拟：`kb_rebuild_chunk(dir, cursor?)` 每次处理 N 个文件并返回 `nextCursor`，模型多轮调用推进。不调用下一轮就停，但**正在处理的一批只有在工具观察 `exec.signal` 时才能真正尽快停下**。这条路径更适合不装 jobs 的部署，也更便于逐步测试。

## 五、审计与合规注意事项

1. **日志脱敏**：审计日志本身可能含密钥，记录侧脱敏（见第二节）；
2. **最小采集**：工具自己如实声明采集边界，别把整个文件系统状态倒进日志；
3. **可回放性**：工具用 `output.presentationMeta` 生成稳定、可 JSON 化的展示元数据，最终落到 `result.meta`；不要把 Token、临时绝对路径或未脱敏原文塞进可持久化投影；
4. **审批门**：需要确认的操作在 `pre-execute` 返回 `ask`，由审批服务连接应答者；无应答者、拒绝、取消或 `never` 都按拒绝处理（fail-closed）；
5. **密钥来源**：从环境变量或凭据库读，绝不写进 patch 文件提交 git。

## 六、与社区安全插件对照

下表是设计模式对照，不是本机安装状态清单；这些社区项目未在本机安装树中核对，不能从表里推断它们支持 0.4.0-rc.2。

| 插件 | 核心思路 | 本篇对应 |
|------|----------|----------|
| `safety-net` | 破坏性命令解析 + 执行前确认 | 第三节 `judge()` 判定器 |
| `secret-guard` | 阻止读写敏感文件 + 掩码泄露 + 审计日志 | 第二节 audit-lite |
| `PerryLink/dsh-defend` | 提示注入/越狱/密钥泄露检测，三道缝拦截 | pre-execute 策略模式 |
| `PerryLink/dsh-mask` | PII 脱敏中间件，展示层还原 | 替换级脱敏（非展示级） |
| `moon09300731/dsh-approval-gate` | Flash 预判不可回补性，自动/人工分流 | 判定器 + 审批门 |

## 七、练习

1. 给 audit-lite 加 `session/event` 监听（**签名 `(session, event)`**），记录用户消息（`event.type === 'user/message'`）中的「记住：」捕获次数，输出日签到审计日志；
2. 为 `judge()` 写表驱动单测，至少覆盖：白名单不绕过硬红线、`git push --force-with-lease` 不被误判、`sh -c`/PowerShell 包装、空命令与非字符串参数；
3. 把 kb-lite 的 `kb_add` 目录批量入库改造成 4.3 节的「分段 + 游标」模式，并处理 `maxDocChars` 边界；
4. （进阶）把 `judge()` 以 `pre-execute` 接线，再写一条 `ctx.tools.guard()` 的红线规则，验证"guard 拒绝不可被放宽"。

## 小结

- 策略与工具分离：判定器是纯函数，接线按流水线位置选：`pre-execute`（可否决/可询问）→ `approval`（仅 `ask`）→ `guard`（单调拒绝）→ `execute`（包装）→ `post-execute`（替换 content 或 value）→ `finalizeContent` → `result`（只读审计）；
- 两个稳定落点：`tools/result` 审计 + 工具化扫描，记录侧脱敏；
- 后台任务分层：`dsh-jobs`（抽象 `ctx.jobs`）+ `dsh-jobs-local`（实现）+ `dsh-tool-jobs`（控制器与三工具）；**没有控制器就 start 不了**；
- 后台任务三原则：配置开关、生产方自建 `AbortController` 并把 `cancel` 映射到它、返回结构化 `jobId`；
- 取消语义：`start()` 同步返回 `JobId`；等待的信号只结束等待，`kill` 才请求停止工作；`done` 必须 resolve，失败/取消看结构化结果码，别解析文案；
- 安全默认值：fail-safe 拒绝、最小采集、密钥不进 patch；
- 下一篇收官：打包发布、测试策略与最佳实践清单。

---

**系列导航**：[001 系列导读](/posts/tech/ai/agent/deepseek-harness-dev-001/) · [上一篇：008 事件与服务](/posts/tech/ai/agent/deepseek-harness-dev-008/) · [下一篇：010 打包发布](/posts/tech/ai/agent/deepseek-harness-dev-010/) · [原理篇参考：013 主循环与工具链路](/posts/tech/ai/agent/deepseek-harness-dev-013/)
