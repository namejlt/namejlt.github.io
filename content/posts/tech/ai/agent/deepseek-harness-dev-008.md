---
title: "AI Agent-deepseek-harness插件开发008 事件系统、服务与三层能力拆分"
date: 2026-10-19T12:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/AI/Agent"]
tags: ["AI", "Agent", "DeepSeek Harness", "插件开发", "dsh", "事件系统", "服务", "架构"]
---

## 概述

前两篇的实战插件是「自给自足」形态：自己存储、自己检索。但插件生态真正的威力在**协作**：你的插件可以监听别人的事件、消费别人的服务、也可以把自己的能力提供给别人。本篇讲透三件事：事件系统四种调度模式、服务的提供与消费、以及官方推荐的「三层能力拆分」架构。学完后你的插件可以从「孤岛」变成「生态位」。

> **基线（以本机 0.4.0-rc.2 安装文档核对，日期 2026-12-29）**：`@deepseek-ai/dsh 0.4.0-rc.2`、`@deepseek-ai/cordis 4.3.0`。事件分发语义来自 `docs/cordis-api/events.zh.md` 与 `cordis/src/events.ts`；`EventOptions` 的破坏性变更见 `docs/upgrade-guide/v0.4.0-alpha.1/cordis-event-options/guide.zh.md`；服务基类与拦截元数据见 `cordis/src/service.ts`、`docs/cordis-api/service.zh.md`；工具事件见 `dsh-tools/src/events.ts`；Agent 事件见 `dsh-agent/src/runtime-types.ts`；会话事件见 `dsh-session/README.zh.md` 与 `dsh-session/src/index.ts`；服务提供方见各包 `src` 的 `super(ctx, '<name>')` 与 `dsh-base/cordis.patch.yml`。示例与组合片段**本次未实际启动运行**。

## 一、事件系统：四种调度模式

事件是 Cordis 插件间通信的核心机制，Harness 大量使用事件实现松耦合扩展点。

### 1.1 基本 API

```ts
ctx.on('event-name', handler)   // 监听（随插件卸载自动移除）
ctx.emit('event-name', payload) // 广播
```

监听器选项与几个容易漏掉的细节（0.4.0 起第三参**只接受 `EventOptions` 对象**）：

```ts
const dispose = ctx.on('event-name', handler)          // 返回注销函数：() => boolean
ctx.on('event-name', handler, { prepend: true })       // 插到监听器队首（EventOptions.prepend）
ctx.on('event-name', handler, { global: true })        // 穿透上下文过滤，也能收到子上下文的（EventOptions.global）
ctx.once('event-name', handler)                        // 首次调用后自动注销
ctx.inject(['tools', 'llm'], (ctx) => {                // 依赖就绪后再执行这段；返回 Fiber（可 await）
  // 这里 ctx.tools / ctx.llm 一定就绪
})

// ❌ 0.2.x 旧稿写法：在 0.4.0 里不再等于 prepend
ctx.on('event-name', handler, true)
```

**[迁移] 第三参布尔简写已移除**：升级指南 `cordis-event-options` 写明，vendored Cordis 现包含 cordiverse/cordis#460，运行时不再把布尔值转换为 `{ prepend: options }`，这类监听器按普通顺序注册，TypeScript 类型也直接拒绝布尔值。旧代码里的 `true` 改 `{ prepend: true }`，`false` 直接删掉第三参。

`ctx.inject(deps, cb)` 是 `ctx.plugin({ inject, apply: callback, name: callback.name })` 的简写，返回 `Fiber & PromiseLike<Fiber>`：同一个 `apply` 里可以为不同能力声明不同依赖，让"工具相关部分"和"事件相关部分"分别等待各自的服务，而不是整包一起 PENDING；服务变化时该回调会被卸载重跑，父 fiber 卸载时子 fiber 一起清理。

### 1.2 五种模式

`DispatchMode` 的完整取值就是下面五种（**没有第六种**）：

| 模式 | 调用 | 执行方式 | 返回值语义 |
|------|------|----------|------------|
| emit | `ctx.emit(name, payload)` | 所有监听器**同步**执行，不等 async | 忽略返回值；某个监听器同步抛错时其余监听器**仍会执行**，同步错误在最后合并成一个 `AggregateError` 抛给 `emit` 调用方；监听器返回的 rejected promise 记到该监听器自己的 logger |
| parallel | `await ctx.parallel(name, payload)` | 所有监听器**并发**执行并等待全部 | 无短路，收集不到"否决" |
| bail | `ctx.bail(name, input)` | 按序执行 | 第一个非 `null/false/undefined` 的返回值成为最终结果（短路） |
| serial | `await ctx.serial(name, input)` | 按注册序**依次 await** | 同上（异步版 bail） |
| waterfall | `await ctx.waterfall(name, input, initial)` | 流水线 | 每个监听器包装下游返回值，**必须调 `next()`** |

`emit` 与 `parallel` 的区别只有一条但很关键：**`emit` 同步分发、不等异步、不收集结果**（审计/日志用它）；**`parallel` 并发运行并等全部监听器 settle**（清理、并行上报用它）。两条 0.4.0 的边界：其一，`emit` 的“继续执行”不等于“吞掉错误”——同步错误最后会以 `AggregateError` 抛回调用方，所以别在不需要异常传播的观察事件上裸调 `emit` 而不想清楚；内置 `tools/result` 这类观察事件的发布方会自行隔离。其二，用 `emit` 去等异步副作用，是"日志打出但事情没做完"的经典原因。

```ts
// bail：拦截式决策
const verdict = ctx.bail('tool-check', { command: 'rm -rf /' })
ctx.on('tool-check', (input) => {
  if (isDangerous(input.command)) return 'blocked'   // 短路，后续监听器不再执行
  return null                                        // 继续下一个
})

// serial：异步顺序执行
await ctx.serial('setup-phase', context)

// waterfall：管道变换
const output = await ctx.waterfall('my-plugin/transform', input, async () => input)
ctx.on('my-plugin/transform', async (_input, next) => {
  const downstream = await next()      // 必须调用！
  return downstream.trim()
})
```

> waterfall 的头号坑：**不调用 `next()` 会短路整条流水线**。这是故意设计（用于拦截/网关），但忘了写就是线上故障。所有 waterfall 监听器先写 `const downstream = await next()` 再写逻辑，能规避 99% 的事故。

### 1.3 类型安全的事件

用声明合并给自定义事件加类型：

```ts
import '@deepseek-ai/cordis'

declare module '@deepseek-ai/cordis' {
  interface Events {
    'my-plugin/ready': (payload: { id: string }) => void
    'my-plugin/check': (input: string) => boolean | undefined
    'my-plugin/transform': (input: string, next: () => Promise<string>) => Promise<string>
  }
}
```

之后 `ctx.on('my-plugin/ready', ...)` 与 `ctx.emit('my-plugin/ready', ...)` 全部获得类型推导。

### 1.4 内置事件与「同名陷阱」

内置 Cordis 事件遵循 `namespace/action` 约定。插件作者最常碰的几组：

| 事件 | 模式 | 用途 | 能否改数据 |
|------|------|------|------------|
| `tools/pre-execute` | waterfall | 允许/拒绝/取消/询问门禁（可重排）；返回 `PreToolDecision` | 能否决或要求审批；**不能改 `exec.arguments`**（参数已快照冻结） |
| `tools/execute` | waterfall | 环绕分发（超时/重试/指标）；`exec.signal` 是唯一可替换的字段 | 只能替换 signal（且必须恢复；执行器会在主体前重新融合调用方信号），不能改调用身份/参数；返回 `ToolExecutionResult` |
| `tools/post-execute` | waterfall | 接受、替换内容**或**规范值、用反馈阻止、附加有序上下文；返回 `PostToolDecision` | 能（`{kind:'accept', content?}`、`{kind:'accept', value}` 或 `{kind:'block', feedback}`） |
| `tools/result` | emit | 观测**冻结**的最终结果；回调 `(exec, result)`，`result.value` 只在执行期存在 | 只读 |
| `tools/change` | emit | 工具注册/取消、注册表 include、作用域限制变化、根选择或卸载时通知 | 只读观测；由 `ctx.tools` 发出的通知若监听器同步抛错，会聚合为 `AggregateError` 并让这次贡献回滚 |
| `agent/pre-step` | waterfall | 载荷 `{agent, messages, turn, step, signal, modelSelection}`；返回 `PreStepDecision`：`{kind:'reject'}` 或 `{kind:'enter', messages, startsRequestSeries?}` | 能改进入本步的消息或拒绝本步；`await next()` 取默认决策后必须把决策返回 |
| `agent/request` | waterfall（**已弃用**） | 旧代码用来看/改冻结调用配置 | 仅保留给既有监听器，不要新增监听；模型与推理强度改用 `agent.model.select(...)`（步骤准备前），输出上限用 `AgentOptions.maxTokens`；其它 per-request 覆盖没有替代 API |
| `agent/request-finish` | waterfall | 一次模型请求尝试结束后决定后续：监听器不调 `next()` 返回 `{kind:'retry', beforeResend?}` → 丢弃该次尝试、重发本步请求；调 `next()` 委托默认 | 能（返回 `RequestFinishAction`，注意它会因任何 finish reason 触发） |
| `agent/assistant-stream` | emit | 进程内流式片段观测 | 只读；不是持久化日志（持久的是 `assistant/message` 或 `assistant/attempt`） |
| `agent/inbox/inserted` / `claimed` / `discarded` | emit | 收件箱消息进入/被领取/被丢弃 | 只读，载荷 `{agent, message, ...}`（`claimed` 还带 `turn`） |
| `session/event` | Session 作用域事件（由 `dsh-session-store` 的 `session` 行发布） | 观察持久化会话事件；回调 `(session, event)` | 只读；`event.data` 是事件载荷（`user/message` 的 `event.data` 是 `UserMessage`） |
| `session/flush` | 同上 | `(session) => Promise<void> | void`，持久化排空时机 | 观察（可异步） |
| `session/created` / `session/disposed` | 同上 | 会话创建/销毁 | 观察 |

**三个关键陷阱**：

1. **`turn/*`、`step/*`、`tool/call`、`tool/result`、`compaction/*` 是持久化的会话事件类型，不是同名 Cordis 事件**。要观察它们，监听 `session/event` 并检查 `event.type`（第 007 篇的被动捕获正是这么做的）。surface 事件（`system/message`、`developer/message`、`user/message`、`assistant/message`、`tool/result`）在 0.4.0 还带 `surfaceOp`，可用 `isAppendSurfaceEvent(event)` 筛出追加式事件。
2. **`session/event` 的回调签名是 `(session, event)`**，第一个参数是 `Session`（声明见 `dsh-session/src/index.ts`）。
3. **模型重试不再有 `agent/request-error` 这个 Cordis 事件**：0.4.0 的 `dsh-agent/src/runtime-types.ts` 里没有它的声明，旧稿的“返回 `{kind:'retry'}` 可重试”已迁移到 `agent/request-finish`（同样返回 `{ kind: 'retry', beforeResend? }`）；`agent/request` 虽然还在，但已标注 `@deprecated`，不要在新插件里依赖它选模型。

```ts
// ✅ 正确：观察会话内持久化事件（注意两个参数）
import { isAppendSurfaceEvent } from '@deepseek-ai/dsh-session'

ctx.on('session/event', (session, event) => {
  if (event.type === 'tool/result') { /* ... */ }       // 非 surface 事件直接按 type 过滤
  if (isAppendSurfaceEvent(event) && event.type === 'user/message') { /* 追加式用户消息 */ }
})

// ❌ 错误一：tool/result 不是 Cordis 事件
ctx.on('tool/result', handler)   // 永远不会触发

// ❌ 错误二：少写一个参数，event 收到的是 Session
ctx.on('session/event', (event) => { event.type })   // undefined
```

### 1.5 实战：一个日志插件（官方示例拆解）

```ts
import type { Context } from '@deepseek-ai/cordis'
import '@deepseek-ai/dsh-tools'

export const name = 'tool-logger'

export function apply(ctx: Context) {
  ctx.on('tools/result', (exec, result) => {
    const text = result.content
      .map((block) => (block.type === 'text' ? block.text : ''))
      .join('')
    console.log(`[tool] ${exec.name}(${JSON.stringify(exec.arguments)})`)
    console.log(`[tool result] ${text.slice(0, 100)}`)
  })
}
```

这个 15 行插件展示了事件模式的标准用法：监听 → 提取 → 输出。注意监听器随插件卸载自动移除，不需要手动清理。

## 二、服务：能力的命名挂载

### 2.1 什么是服务

`tools`、`llm`、`agents` 都是服务——挂载在 `ctx` 上的命名能力。**任何插件都可以提供服务给其他插件用**。

### 2.2 提供服务（Service 基类）

```ts
import { Service, type Context } from '@deepseek-ai/cordis'

export default class MetricsService extends Service {
  static inject = ['llm']        // 服务也可以依赖其他服务

  constructor(ctx: Context) {
    super(ctx, 'metrics')        // 'metrics' 即服务名
  }

  record(event: string, value: number) { /* ... */ }
}
```

`Service` 构造函数里 `super(ctx, name)` 会立刻 `ctx.reflect.provide(name, this, this[Service.check])` 把实例挂到当前 fiber 上，并随 fiber 卸载自动移除（`cordis/src/service.ts:48-73`）。同一作用域重复提供同名服务会抛 `service "<name>" has been registered at <<fiber 名>>`。不想继承 `Service` 时也可以直接 `ctx.provide('metrics', value)` 或 `ctx.set('metrics', value)`（`set` 只能覆盖已提供的服务，见 `cordis-api/context.zh.md`）；若服务还提供调用拦截元数据，合并规则见 `Service.mergeIntercept`（默认浅合并 `Object.assign`）与 `Service.resolveIntercept`——这与 `Config` schema 无关，详见第 003 篇 §1.1。

配套类型声明让 `ctx.metrics` 有正确类型：

```ts
declare module '@deepseek-ai/cordis' {
  interface Context {
    metrics: MetricsService
  }
}
```

### 2.3 消费服务

```ts
// 必需依赖：服务缺失时插件不加载
export const inject = ['metrics']
export function apply(ctx: Context) {
  ctx.metrics.record('plugin_loaded', 1)
}

// 可选依赖：使用点查询，缺失时降级
export function apply(ctx: Context) {
  ctx.get('metrics')?.record('plugin_loaded', 1)
}
```

### 2.4 服务消失的行为

提供方被卸载/替换时：依赖它的插件**自动 dispose**，服务恢复后**自动重新加载**。你不需要写「服务是否还存在」的防御代码——但这也意味着：**不要在闭包里长期缓存服务引用后跨「服务消失窗口期」使用**，需要用时从 `ctx` 现取。

## 三、三层能力拆分：Service Definition / Provider / Consumer

### 3.1 什么时候拆

当一项能力**需要支持可替换的提供方**时（Bash 执行、模型接入、存储后端……），官方建议拆成三个角色。判断标准：

- 会有多个实现吗？（本地 bash / 容器 bash / 远程 ssh）
- 实现方与调用方需要独立演进吗？
- 想不想让用户用一行 yaml 换实现？

三个「是」→ 拆；否则**不要预防性拆分**，一个包全包了更简单。

### 3.2 以 Bash 为范本

```
┌─────────────┐     ┌──────────────────┐     ┌──────────────┐
│  Definition │────▶│    Provider      │     │   Consumer   │
│  dsh-shell  │     │  dsh-bash-local  │     │ dsh-tool-bash│
└─────────────┘     └──────────────────┘     └──────────────┘
```

- Definition 拥有 Request/Result 类型；
- Provider 依赖 Definition（不依赖 Consumer）；
- Consumer 依赖 Definition（不依赖 Provider）；
- 用户在 `cordis.yml` 里选择 Provider，Definition 与工具不变。

0.4.0 安装树里的对应关系（`super(ctx, 'shell')` 在 `dsh-shell/src/index.ts:68`）：契约是 `@deepseek-ai/dsh-shell` 的 `ShellExecutor`；提供方有 `@deepseek-ai/dsh-bash-local`（`LocalBashExecutor extends ShellExecutor`）、`@deepseek-ai/dsh-pwsh-local`（`PwshLocalExecutor`）以及 `dsh-bash-sandbox`；消费模型的工具是 `@deepseek-ai/dsh-tool-bash` / `dsh-tool-pwsh`。三层拆分的角色是**包的分工**，不是 Cordis 强制要求的抽象——很多消费方直接 `inject: ['shell']`。

### 3.3 完整实战：网页抓取 seam

我们来拆一个「网页抓取」能力。**下面是教学示意（自写的 `example-fetch` 三包，不是 DSH 内置包）**，只用来演示 Definition / Provider / Consumer 的分工；实际项目里 DSH 已随附 `dsh-web-fetch-http`、`dsh-tool-web` 等实现，不要用这篇示例去覆盖它们。示例里的工具名刻意改成 `fetch_page_basic`，因为 `web_fetch` 是内置工具名（`dsh-tool-web`），同名注册会触发 `INVALID_TOOL_COMPOSITION`。

**第一步：Service Definition（示意包名 `example-fetch`）**

```ts
// packages/example-fetch/src/index.ts（示意）
import { Service, type Context } from '@deepseek-ai/cordis'

declare module '@deepseek-ai/cordis' {
  interface Context {
    fetch: FetchService
  }
}

export abstract class FetchService extends Service {
  constructor(ctx: Context) {
    super(ctx, 'fetch')
  }

  /** 抓取网页并抽取正文 */
  abstract fetch(request: FetchRequest): Promise<FetchResult>
}

export interface FetchRequest {
  url: string
  maxChars?: number
  /** 取消信号，由调用方（工具的 exec.signal）透传 */
  signal?: AbortSignal
}

export interface FetchResult {
  url: string
  status: number
  title?: string
  text: string
}
```

**第二步：Service Provider（`example-fetch-local`，node 原生实现）**

```ts
// packages/example-fetch-local/src/index.ts（示意）
import type { Context } from '@deepseek-ai/cordis'
import { FetchService, type FetchRequest, type FetchResult } from 'example-fetch'

class FetchLocal extends FetchService {
  async fetch(request: FetchRequest): Promise<FetchResult> {
    const resp = await fetch(request.url, { signal: request.signal })
    const html = await resp.text()
    return {
      url: request.url,
      status: resp.status,
      title: /<title[^>]*>([^<]*)<\/title>/i.exec(html)?.[1]?.trim(),
      text: htmlToText(html).slice(0, request.maxChars ?? 20000),
    }
  }
}

export const name = 'example-fetch-local'

export function apply(ctx: Context) {
  ctx.plugin(FetchLocal)
}

function htmlToText(html: string): string {
  return html
    .replace(/<script[\s\S]*?<\/script>/gi, '')
    .replace(/<style[\s\S]*?<\/style>/gi, '')
    .replace(/<[^>]+>/g, ' ')
    .replace(/\s+/g, ' ')
    .trim()
}
```

**第三步：Consumer（`example-tool-fetch`，暴露为模型工具）**

```ts
// packages/example-tool-fetch/src/index.ts（示意）
import type { Context } from '@deepseek-ai/cordis'
import { defineTool } from '@deepseek-ai/dsh-tools'

export const name = 'example-tool-fetch'
export const inject = ['tools', 'fetch']

export function apply(ctx: Context) {
  ctx.tools.register(
    defineTool({
      name: 'fetch_page_basic',
      description: '抓取一个网页的正文文本。适用：阅读文章、文档、公告。不适用：需要交互的页面。',
      parameters: {
        url: { type: 'string', required: true, description: '目标网址' },
        maxChars: { type: 'number', description: '最多返回字符数，默认 20000' },
      },
      output: {
        schema: {
          type: 'object',
          additionalProperties: false,       // 0.4.0：显式对象节点必须声明
          properties: {
            url: { type: 'string', required: true },
            status: { type: 'number', required: true },
            title: { type: 'string' },       // 可选：抓不到 <title> 时 fetch() 不返回该键
            text: { type: 'string', required: true },
          },
        },
        render: (_args, value) => [
          { type: 'text', text: `${value.title ?? value.url} (${value.status})\n${value.text}` },
        ],
      },
      async execute(args, exec) {
        return ctx.fetch.fetch({ url: args.url, maxChars: args.maxChars, signal: exec.signal })
      },
    }),
  )
}
```

**组合（cordis.yml）**

```yaml
- name: 'example-fetch-local'   # 换成 example-fetch-remote 即可切换实现
- name: 'example-tool-fetch'
```

### 3.4 设计要点

- **显式优于隐式**：默认值通过显式的 `resolve(request): Spec` 步骤处理，不要藏在 `run()` 里的 `?? default`；
- Definition 一旦被消费方依赖就**很少改动**（它是契约）；
- 换 Provider = 改一行 yaml，Definition 和工具零改动——这就是拆分红利。

## 四、服务隔离：同一个服务，多个实例

不同插件组可能需要同一服务的不同配置。用 group 隔离：

```yaml
- id: group-a
  name: '@deepseek-ai/cordis-plugin-group'
  group: true
  isolate:
    shell: true
  config:
    - name: '@deepseek-ai/dsh-bash-local'
      config:
        timeoutMs: 5000
    - name: './src/plugin-a.ts'

- id: group-b
  name: '@deepseek-ai/cordis-plugin-group'
  group: true
  isolate:
    shell: true
  config:
    - name: '@deepseek-ai/dsh-bash-local'
      config:
        timeoutMs: 60000
    - name: './src/plugin-b.ts'
```

`plugin-a` 与 `plugin-b` 各自看到自己组内的 Bash 实例，互不影响。**典型用途**：给「快速检查」和「长时间构建」配不同的 shell 超时。示例中的 `timeoutMs` 是 `dsh-bash-local` 的真实配置键（`src/index.ts:100-102`，默认 120000，`volatile()`）。

`isolate` 是 **Loader entry 的正式选项**，取值语义只有两种（`isolate?: Dict<true | string>`）：

| 写法 | 语义 |
|------|------|
| `isolate: { shell: true }` | 该 entry **独享**一个 shell 域（每个 entry 各自一份实现） |
| `isolate: { shell: 'fast' }` | 所有标了 `'fast'` 的 entry **共享**同一个 shell 域 |
| 不写 | 沿用父上下文的解析（默认看到同一个实例） |

同一个 entry 还能写 `intercept:`（给下层插件的服务注入配置），这两项都是 Loader 在 patch context 阶段应用的——所以它们只对 **patch 行**有意义，在插件的 `apply` 里要用 `ctx.isolate()` / `ctx.intercept()` 手动做。

补充三条 0.4.0 的实作细节：`@deepseek-ai/cordis-plugin-group` 仍是有效的 group 插件，`group: true` 时 `config` 是嵌套 entry 列表，嵌套条目的 id 用 `:` 分隔（如 `group-a:...`）；Loader 也内置了 `name: cordis:group` 的写法，效果等价。`intercept` 的值是给该服务合并的拦截元数据，服务侧决定怎么合并——`Service.mergeIntercept`（默认浅合并）与 `Service.resolveIntercept`（按可达作用域求值）。另外，Cordis 4.3 的**关联服务键名**改用 `:` 而非 `.`（如 `inject: ['remote', 'remote:goals']`，而属性访问仍是 `ctx.remote.goals`）；`isolate`/`intercept` 配置里写关联键时也要用 `:`，旧 `.` 键在 0.4.0 只是静默规范化兼容，后续破坏性版本会移除（`upgrade-guide/v0.4.0-alpha.1/cordis-associate-colon/guide.zh.md`）。

## 五、把实战插件接进事件/服务生态

前两篇的插件可以这样融入生态：

| 插件 | 融入方式 |
|------|----------|
| kb-lite | 提供 `kb` 服务（检索 API），让其他插件复用；消费 `llm` 服务做查询扩展 |
| memory-lite | 监听 `session/event` 已做；再把「记忆写入」暴露为服务，供工作流插件调用 |
| 两者都可 | 监听 `tools/result` 做审计（第 009 篇） |

## 六、常见坑

| 坑 | 后果 | 对策 |
|----|------|------|
| waterfall 不调 `next()` | 流水线静默中断 | 监听器第一行先 `await next()` |
| 监听 `tool/result` 期待触发 | 永远不触发 | 那是会话事件类型，监听 `session/event` 查 `event.type` |
| `session/event` 只写一个参数 | `event` 拿到的是 `Session` | 签名是 `(session, event)` |
| 用 `emit` 等异步副作用 | 日志打了但事情没做完 | 要等就用 `await ctx.parallel(...)` |
| 沿用 `ctx.on(name, fn, true)` 想 prepend | 0.4.0 不再把布尔当 prepend，监听顺序错误且类型报错 | 用 `{ prepend: true }`，`false` 直接删掉第三参 |
| 服务名冲突（同一作用域两个提供者） | 后者注册失败：`service "x" has been registered at <fiber>` | 用 `isolate` 分开，或只保留一个提供者 |
| 监听 `agent/request-error` 做重试 | 0.4.0 没有这个事件，永远不触发 | 改听 `agent/request-finish`，需要重试就返回 `{kind:'retry', beforeResend?}` 且不调 `next()` |
| 在新代码里监听 `agent/request` 改模型/推理 | 该事件已 `@deprecated` | 用 `agent.model.select(...)`（步骤准备前）与 `AgentOptions.maxTokens` |
| 以为 `tools/execute` 包装层能改参数或结果 | 它只能替换 `exec.signal` 并返回结果，身份与参数不可变 | 改内容/规范值去 `tools/post-execute`；参数校验在 `tools/pre-execute` 决定 allow/deny/ask/cancel |
| 自定义工具又叫 `web_fetch` | 与内置 `dsh-tool-web` 的名字在该作用域冲突：`INVALID_TOOL_COMPOSITION` | 起独有名字（如本例 `fetch_page_basic`），或用 `ctx.tools.restrict()` 在子作用域内收窄可见集合 |
| 缓存服务引用跨窗口期使用 | 调到已卸载服务 | 用时从 `ctx` 现取；依赖框架的自动重载 |
| 预防性拆分 | 三个包啃不动，契约还老变 | 先单包，出现第二个实现再拆 |
| 事件名不用命名空间 | 与内置事件撞车 | `my-plugin/action` 约定 |

## 七、练习

1. 给 memory-lite 的「记忆写入」抽一个 `MemoryWriter` 服务，并写一个消费方插件在会话结束时自动写入摘要；
2. 用 waterfall 实现一个「提示词美化」管道：三个插件依次给用户消息加前后缀，其中一个故意不调 `next()`，观察短路效果；
3. 把 kb-lite 改造成 Definition + Provider + Consumer 三层，并写第二个 Provider（从 SQLite FTS5 读取）；
4. 用 group 隔离给 kb-lite 配两套 storageDir，验证两个实例互不干扰（`isolate: { storage: true }` 两行各一份；改成同一个标签则共享）。

## 小结

- **五种**分发模式：emit / parallel / bail / serial / waterfall；waterfall 必须 `next()`，emit 同步分发不等异步，其同步异常在所有监听器跑完后聚合成 `AggregateError` 抛出；
- 监听器第三参只接受 `EventOptions`：`{ prepend: true }`（布尔简写已在 0.4.0 移除）、`{ global: true }`；还有 `ctx.once()` 与 `ctx.inject(deps, cb)`（局部依赖子插件，返回可 await 的 Fiber）；
- 自定义事件用 `declare module Events` 加类型；注意会话事件（`session/event`，签名 `(session, event)`）与 Cordis 事件的区别；
- 工具流水线：`pre-execute`（可 allow/deny/cancel/ask，不可改参数）→ 单调 `guard` → `execute`（环绕分发，只能替换 signal 并恢复）→ `post-execute`（可替换内容**或**规范值、可 block、可附加上下文）→ `result`（只读观测冻结结果）；另有 `tools/change` 通知；
- Agent 事件：`agent/pre-step` 是 waterfall（payload 含 `agent/messages/turn/step/signal/modelSelection`，返回 `PreStepDecision`，可拒绝或替换进入步骤的消息）；`agent/request` 已弃用；请求失败后的重试/后续处理统一听 `agent/request-finish`（返回 `{kind:'retry', beforeResend?}`）；`agent/assistant-stream` 与 `agent/inbox/*` 是进程内 emit 通知；
- 服务 = ctx 上的命名能力：`Service` 基类 `super(ctx,name)` 或 `ctx.provide()` 提供，`inject` 必需消费，`ctx.get(name, false)` 才看未 ACTIVE 的实现；同名唯一，隔离靠 `isolate`（true 独享 / 字符串标签共享），拦截元数据靠 `Service.mergeIntercept`/`resolveIntercept`；Cordis 4.3 关联服务键用 `:`；
- 三层拆分（Definition/Provider/Consumer）用于可替换能力，**不预防性拆分**；
- 下一篇讲安全：策略钩子、审计与后台任务。

---

**系列导航**：[001 系列导读](/posts/tech/ai/agent/deepseek-harness-dev-001/) · [上一篇：007 实战记忆插件](/posts/tech/ai/agent/deepseek-harness-dev-007/) · [下一篇：009 安全与后台任务](/posts/tech/ai/agent/deepseek-harness-dev-009/) · [原理篇参考：014 插件加载与热更新](/posts/tech/ai/agent/deepseek-harness-dev-014/)
