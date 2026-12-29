---
title: "AI Agent-deepseek-harness插件开发013 原理篇③：主循环与工具调用链路"
date: 2026-10-20T10:20:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/AI/Agent"]
tags: ["AI", "Agent", "DeepSeek Harness", "插件开发", "dsh", "Agent Loop", "工具调用"]
---

## 概述

你在 005 篇学会了写工具，但不知道工具是被谁、在什么上下文里调起来的；你在 008 篇学会了监听事件，但不知道某个时刻“下一句该发什么”是谁决定的。这一篇把时间轴补上：**从一次用户输入，到模型选择、流式输出、工具结果落进会话日志**，中间每一步落在哪个包、哪个事件、哪个插件可介入的点。

本篇以 0.4.0-rc.2 为准，旧的“`agent/request` 补 provider/model”“`agent/request-error` 处理重试”“`ctx.tools.schemas()` 读工具投影”都已经漂移。下面给出当前主循环和失败边界。

> **版本基线**：以本机 `@deepseek-ai/dsh@0.4.0-rc.2` 安装文档与源码核对，日期 **2026-12-29**。主要依据：`dsh-agent-loop/README.zh.md`、`dsh-agent/src/runtime-types.ts`、`dsh-tools/src/{pipeline,batch,index,events}.ts`、`dsh-session-store/README.zh.md`、`dsh-session-data-persisted/README.zh.md`、`dsh-base/cordis.patch.yml`。示例代码为读取源码后的说明代码，未在运行中的 Agent 上执行。

## 一、全景：一次输入的时间线

```
传输层 / API controller
  │  Agent.followup() / steer() / inject() 等公开方法（不是直接调模型）
  ▼
Agent.inbox（持久化的 next-turn / next-step 队列）
  │  session 事实：agent/inbox/spliced
  │  实时通知：agent/inbox/inserted / claimed / discarded
  ▼
turn 边界
  │   atomic claim：一条排队 prompt + 可领取的 next-step 输入
  │   turn/start、step/start 等由 Session Store 落日志
  ▼
捕获本步骤工具集 ToolStep、组装系统提示词、构建运行时上下文
  │  agent/pre-step（可 reject，或替换本步 messages，保留其他字段）
  ▼
步骤准入：首个 attempt
  │  step/start →（弃用的 agent/request waterfall）→ ctx.llm.prepareCall()
  │  之后提交 systemUpdates 与接纳的 user/message 批次
  ▼
请求头/上下文 + 派生消息 + 工具 schema
  │  流式请求：request/header →（模型尝试）
  │  agent/assistant-stream：start → chunk* → end
  │  失败尝试先落 assistant/attempt；成功尝试等待监听器返回
  ▼
agent/request-finish（失败/成功都可观察；返回 retry 可重发）
  │  接受成功尝试时才落 assistant/message
  ▼
若 assistant 提出工具调用：
  │  按 ToolStep 声明解析工具 → 策略管线 → 并行/独占调度
  │  tool/call、tool/result 逐条落库（结果内容、metadata、错误）
  ▼
回到步骤边界（有下一批工具调用/steering/context）
  ▼
agent/turn-stopping → turn/end（或取消/失败收尾）
```

请记住：**循环是“模型调用 + 工具执行 + 重复”，不是插件能随便插入的一段 while 循环**。扩展点只允许在明确的决策位置改写数据或拒绝活动。

## 二、输入站：inbox 是持久队列

Web、ACP、SDK 与插件最终都把输入送进 `Agent` 的 inbox。公开方法有三类：

- `agent.followup(message)`：排队一条普通后续轮次并唤醒驱动器；
- `agent.steer(message)`：把输入送到最近的步骤边界，运行中的 Agent 在下一边界消费；空闲时会开启一轮；
- `agent.inject(message)`：只排队模型上下文，不主动唤醒；适合运行时提醒/可信插件上下文。

inbox 每次变更都通过规范化的 `agent/inbox/spliced` 写入 Session；实时通知是：

- `agent/inbox/inserted { agent, message }`：有新消息；
- `agent/inbox/claimed { agent, message, turn }`：消息在已开启轮次内被领取；
- `agent/inbox/discarded { agent, message }`：消息被取消/丢弃。

需要“消息已离开队列”的观察者应监听 `claimed` / `discarded`，不要只看 splice 前投影，也不要假设 `whenIdle()` 等价于“某条 followup 已完成”。读取会话当前队列用 inbox 投影；历史日志是真相，投影是同步折叠结果。

## 三、步骤站：先捕获工具，再组装提示词

在步骤开始前，AgentLoop 做以下动作：

1. 以当前 Session 的派生历史构造请求；
2. 调用 `ctx.tools.getAll(agent)` 捕获本步骤可见的 `ToolStep`；
3. 用该 ToolStep 与捕获的模型选择组装系统提示词；
4. 运行 `agent/pre-step` waterfall，默认 `next()` 保留当前输入；最终决定可能是 `{ kind: 'reject' }` 或携带完整 `messages` 的 `{ kind: 'enter' }`。

`agent/pre-step` 的当前 payload 不是两个位置参数，而是：

```ts
{
  agent,
  messages,          // 已经领取、待准入的 UserMessage 批次
  turn,
  step,
  signal,
  modelSelection,    // 该步骤冻结的 provider/model/reasoningEffort
}
```

因此改写时应该展开原 decision，保留未修改的字段：

```ts
ctx.on('agent/pre-step', async (payload, next) => {
  const decision = await next()
  if (decision.kind !== 'enter') return decision
  // makePluginReminder 由插件提供，返回带 id/content/source 的合法 UserMessage。
  const reminder = makePluginReminder(payload)
  return { ...decision, messages: [...decision.messages, ...reminder] }
})
```

上面的 `makePluginReminder` 是待实现的领域辅助函数；生产代码要通过有类型的消息构造器生成内容，并确认它符合本次注入场景。若只是添加可信上下文，优先用 `agent.inject(message)` 或 `ctx.systemPrompt.section()`，不要在每个 `pre-step` 都手工改系统提示词。

几条边界：

- `agent/pre-step` 被拒绝或首批输入为空时，**不会开启步骤**，也不会提交本次被拒的用户消息到模型历史。
- 组装后、准入前还有异步阶段；在 `agent/request` 或 `prepareCall()` 期间取消，不会提交已组装系统提示词和用户批次。
- `ctx.tools.getAll(agent)` 在有模型步骤时应带 scope；不能用旧式的 `ctx.tools.schemas(scope)`，当前服务没有这个方法。需要面向模型的条目投影时，用 `projectToolSchema(definition, false)`。
- 步骤声明的是**确切定义**；模型响应期间新增、替换或撤下的工具，要到下一个步骤才反映。若模型调用了本步未声明或当前已撤销的名称，会在分发前/分发时以 `UNKNOWN_TOOL` 失败。

### 3.1 按 Agent 裁剪工具

`ctx.tools.restrict({ allow?, deny? })` 只能用于有 scope 的上下文（典型是 `agent.ctx`）：

- 同一 scope 链上的限制取交集；`deny` 可以提前写一个尚未提供的名字；
- 限制只作用于继承来的工具，同一层自己拥有/引入的工具仍可见；
- `allow` 必须能匹配已知的继承工具名，`deny` 与 `allow` 都不能点名保留的 `run_code`；
- disposer 执行或所属 Agent 销毁时限制解除。

注册/注销/限制变化还会影响模型可见工具集合，从而影响 provider 的前缀缓存；不要在每一步无故抖动 schema 顺序。

## 四、模型选择与请求站

### 4.1 选择发生在步骤准备前

0.4.0 把选择拆出来，避免监听器在请求边界“事后改路由”造成日志与请求不一致：

- `agent.model.current()`：读取下一次准备步骤将采用的完整选择（没有 provider+model 时为 `undefined`）；
- `agent.model.select({ provider, model, reasoningEffort? })`：替换“下一次尚未开始准备的步骤”的完整选择；省略 effort 表示使用适配器默认值，不继承旧 effort；
- `agent.options.maxTokens`：输出上限；
- `agent.model.select()` 的记录是 Session 事件 `model/selection`，属于持久日志；记录相同选择不会重复追加。

例如由 UI/宿主逻辑在回合开始前选路由：

```ts
// 说明代码：provider/model 必须来自实际可用路由；此处用基座默认路由作示例。
handle.agent.model.select({
  provider: 'deepseek-official',
  model: 'deepseek-flash',
})
```

当前 `agent/request` 事件仍然存在，但已标记 deprecated：

- 它只保留给旧监听器调整不属于 provider/model/reasoning 选择的调用控制参数；
- 监听器必须保留原 `provider`、`model` 与是否显式设置 `reasoningEffort`；
- 修改这些选择会在提交前拒绝该步骤；
- 新插件不要通过它改模型，更不能通过它修改请求消息。

### 4.2 `prepareCall` 与 request header

步骤被接纳后，循环在第一次尝试时：

1. 记录 `step/start`；
2. 运行 `agent/request` waterfall；
3. 调用 `ctx.llm.prepareCall()`，在活跃轮次 signal 下校验适配器字段并解析默认的 reasoning effort / 输出 token 上限；
4. 之后提交系统提示词更新与已接纳的 user 消息，写入 `request/header`（以及需要时的 `request/context`）；`request/header` 不包含提示词文本；
5. 用同一个绑定适配器发流式请求，重试与普通后续步骤可继承不变的 header。

系统提示词是 surface 事件而非 header：初始系统节点和后续系统增量分开记录，压缩后下一次模型尝试再归并到新的头节点。请求派生消息来自 Session 的 surface 投影；`request/header` 只描述调用配置和工具 envelope。

### 4.3 失败与重试：监听 `agent/request-finish`

`agent/request-error` 已在 0.3.0 系列被 `agent/request-finish` 替换。后者在**每次尝试结束后**运行，成功和失败都会到；`payload.reason` 是标准化结束原因（`error`、`aborted` 或正常完成值），`payload.attemptId`、`turn`、`step`、`signal`、`startTime`、`endTime` 可用于诊断。

- 想重试：返回 `{ kind: 'retry' }` 且**不要调用 `next()`**；
- 想委托/接受：调用并返回 `next()`；
- 失败态下 `undefined` 是终态，该步骤/轮次会按失败收尾；
- 成功态默认把本次尝试变成 `assistant/message`；若计划重试一个成功但需要重写的尝试，需要理解日志会保留 discarded attempt，并可用 `beforeResend` 在重发前执行依赖的 Session 变更（例如压缩）。

一个只做一次额外重试的最小接线示意（生产要加自己的错误分类、退避与取消策略）：

```ts
import type { Agent } from '@deepseek-ai/dsh-agent'

const retries = new WeakMap<Agent, Map<string, number>>()

ctx.on('agent/request-finish', async (payload, next) => {
  const decided = await next()
  if (decided !== undefined) return decided
  if (payload.reason !== 'error') return undefined

  const key = `${payload.turn}:${payload.step}`
  let perAgent = retries.get(payload.agent)
  if (perAgent === undefined) {
    perAgent = new Map()
    retries.set(payload.agent, perAgent)
  }
  const used = perAgent.get(key) ?? 0
  if (used >= 1) return undefined
  perAgent.set(key, used + 1)
  return { kind: 'retry' }
})
```

取消信号被处理后不应再自动重试；吞掉失败而没有重试预算会把错误拖到更晚，反过来无上限返回 retry 会形成请求风暴。

## 五、工具站：五段管线与并行调度

### 5.1 固定顺序

0.4.0-rc.2 的共享管线是：

```
tools/pre-execute（waterfall，可扩展）
  → 如果有 ask：ctx.approval.request()，未获 allowed-once 即拒绝/取消
  → ctx.tools.guard() 注册的同步守卫（只能拒绝）
  → tools/execute（环绕包装）
  → 工具自己的 projectContent()
  → tools/post-execute（content 或 value 二选一替换、block、附加上下文）
  → 工具自己的 finalizeContent()
  → 生成冻结的最终结果 → tools/result（只读观测）
```

几个结论：

- **`tools/pre-execute` 不能改写 `exec.arguments`**。参数在进入策略前已经做成无损 JSON 快照并深冻结，模型发出的参数与日志保持一致。
- `tools/pre-execute` 可返回 `allow` / `deny` / `cancel` / `ask`；`guard` 只返回拒绝理由或 `undefined`。`ask` 的 UI 文字可用 `displayReason`，审计理由用 `reason`；没有审批通道或没有 Agent 时会以结构化 `ApprovalError` 拒绝。
- **只有 `tools/execute` 视图可以换 `signal`**，而且执行器会把它与调用方原始 signal 融合；包装层仍必须在 `finally` 还原并把取消传播给下游。调用方取消后，主体前取消是 `ABORTED_BEFORE_DISPATCH`，主体开始后取消把成功覆盖成 `ABORTED`。
- `tools/post-execute` 的 `accept` 只能替换 **content** 或 **value** 之一；替换值会重走 schema 校验与 render。只改 content 不影响程序侧 value。
- `finalizeContent` 是工具持有的最后一步内容处理；即使管线失败绕过 `tools/post-execute`，只要进入最终物化也会有机会运行，因此应写成总函数、不可抛。
- `TOOL_TIMEOUT` 由 `dsh-tool-call-timeout-policy` 的 `tools/execute` 包装产生，不是注册表凭 `timeoutMs` 自动强制；忽略取消的工具会拖住结果。

`tools/result` 收到的是深冻结的最终结果。未知工具是 `UNKNOWN_TOOL`；工具抛出的 `HarnessError` 保留自己的 `name/code`，普通 Error 变成失败结果但可能没有 `error.info.code`。这些失败会作为工具结果继续进入模型，通常**结束这个调用而不是整个循环**；模型/循环级的配置或请求错误才可能终止轮次。

### 5.2 并行安全是“明确 opt-in”

- 定义 `isConcurrencySafe(args) => boolean`，只有返回 `true` 才会被放进并行池；缺省、异常、非 `true` 都按独占处理。启用的工具必须先满足参数校验，且并行执行不得修改父级/共享可变状态。
- `agent-loop` 的 volatile 配置 `maxParallelToolCalls` 默认 10，`1` 为严格串行；它作用于 `ctx.tools.execute()` 的批次，优先级高于根注册表上限。
- 调度按模型顺序处理准备、策略和结果；**只有 dispatch/tool body 可以重叠**。独占调用是屏障，前后的并行组不能越过它。模型顺序的结果与上下文在提交时保持原顺序。
- PTC 模式还有独立的嵌套调用并发上限。当前它是 `@deepseek-ai/dsh-tool-registry-ptc` 的配置 `maxParallelSubCalls`（默认 10），不再是 `agent-loop` 的旧字段；另有 `maxSubCallsPerMinute` 默认 1024 的调用额度。
- `projectContent` 与嵌套工具的上下文要等到外层结果结算才进入模型；不要在并行工具内部把“已经执行”当“结果已经提交”。

### 5.3 取消、失败与恢复

- 每个工具主体都能看到调用方拥有的 `exec.signal`，异步工作必须把它传给 IO/子进程。取消是协作式的；插件不能硬杀同进程函数。
- 取消后未分发的工具调用会收到配对的 `tool/call` 与 `ABORTED_BEFORE_DISPATCH` 结果，保持历史中的调用/结果配对。
- 进程恢复时，如果 assistant 已经提出工具调用但没有启动记录，会补 `TOOL_NOT_STARTED`；已有启动记录却没有结果，会补 `TOOL_OUTCOME_UNKNOWN`。后者只允许对只读/幂等操作自动重试，有副作用的操作必须先核实外部状态。
- 因此有副作用的工具应幂等、带幂等键，或在规范值里明确“结果未知”的证据；不要假设“日志没写结果=没执行”。

## 六、轮次收尾、取消与压缩

- 当模型不再欠响应、没有活跃工具调用且 inbox 中没有 fresh steering 时，循环在关闭边界前运行 `agent/turn-stopping`。监听器可以通过 `agent.steer(...)` 让同一轮继续；这是安全地在收尾前追加工作的公开方式。
- `agent.cancel(cause, options?)` 中止当前活动。未设置 `keepInbox: true` 时会清除待处理输入与 steering；设置后只中止当前轮次并保留队列。已经流式交付给用户的文本会作为 interrupted assistant 消息保留。
- `turn/end` 记录标准化的 `TurnEndCancelCause`；日志保留调用方 kind 与 hook 的 reason 文本，不复制 Node `fetch` 等可能附加的 stack。
- 压缩不是删除日志：它通过 surface 替换把长历史折叠成摘要。原始事件仍可回放，模型看到的是被替换后的投影。
- 缓存边界比旧文复杂：系统提示段通常以追加更新保留前缀，但适配器如何序列化系统字段由适配器决定；工具 schema 的变化可能从第一个变化的 token 起失效。**不要每一步重排工具或重建系统提示词**；稳定工具集合，变更集中到步骤边界，动态上下文优先用独立 user 上下文。

## 七、插件介入点速查

| 想做的事 | 当前介入点 | 数据能力 |
|---|---|---|
| 拒绝/改写本步输入 | `agent/pre-step` | reject 或替换 `messages`；保留 `startsRequestSeries` 等字段 |
| 为本会话选择模型/推理强度 | `agent.model.select()`（在步骤准备前） | 完整赋值，下一尚未准备的步骤生效 |
| 观察请求结束/决定重试 | `agent/request-finish` | `{ kind: 'retry' }` 不调用 next；否则调用 next |
| 在每个模型请求前改控制配置 | `agent/request`（已弃用） | 只能调整非选择控制参数，必须保留 provider/model/effort |
| 工具调用前允许/拒绝/询问 | `tools/pre-execute` | `allow/deny/cancel/ask`，不可改参数 |
| 不可翻案的硬红线 | `ctx.tools.guard()` | 同步返回拒绝理由或 undefined |
| 给分发加超时/重试 | `tools/execute` | 包住 dispatch；可替换并恢复 signal |
| 脱敏/改结果 | `tools/post-execute` | 替换 content 或 value（二选一）、block、附加上下文 |
| 审计最终工具结果 | `tools/result` | 只读观测冻结结果；处理自己的写入失败 |
| 追加或观察轮次/步/工具事实 | `session/event` 或 Session projection | 持久只读/纯投影；写入走公开 Agent/Session API |
| 在轮次即将关闭时追加工作 | `agent/turn-stopping` | 调 `agent.steer()`，不要让监听器自己开循环 |
| 等进程落盘/持久化检查点 | `ctx.sessions.flush(session)` / `session/flush` | 等待持久化监听器；不能把“内存有事件”当已持久化 |

## 小结

- 一条输入的路径是：inbox → 打开轮次、领取输入、捕获 ToolStep → 组装提示词与 `agent/pre-step` → `prepareCall`/请求 → 流式 assistant 与 `agent/request-finish` → 工具批次 → 下一边界；取消/失败都有自己的收尾路径；
- 当前模型选择在步骤准备前由 `agent.model.current()/select()` 固定，`agent/request` 已弃用，重试走 `agent/request-finish`；
- 工具管线是 `pre-execute → approval(if ask) → guard → execute → projectContent → post-execute → finalizeContent → result`；
- 只有显式 `isConcurrencySafe: true` 才并行；独占是屏障；模型顺序以提交顺序为准；
- 工具调用前的参数快照不可改，取消是协作式，普通工具失败通常成为结构化结果而不是结束循环；
- Session 是唯一真相；surface 替换、恢复对账与压缩都必须从日志角度理解；
- 稳定工具/提示词前缀是缓存友好的前提，动态上下文用公开的 inbox/系统提示词路径；
- 下一篇看这套循环如何被 profile、Loader、Cordis Fiber 与 HMR 装配起来。

---

**系列导航**：[001 系列导读](/posts/tech/ai/agent/deepseek-harness-dev-001/) · [上一篇：012 设计哲学](/posts/tech/ai/agent/deepseek-harness-dev-012/) · [下一篇：014 插件加载与热更新](/posts/tech/ai/agent/deepseek-harness-dev-014/)
