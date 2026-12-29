---
title: "AI Agent-deepseek-harness插件开发012 原理篇②：设计哲学与六个核心抽象"
date: 2026-10-20T09:40:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/AI/Agent"]
tags: ["AI", "Agent", "DeepSeek Harness", "插件开发", "dsh", "Cordis", "架构", "设计哲学"]
---

## 概述

读完 001–010 你能写出能跑的插件，但写不出**该这么写**的插件。差别在抽象：知道 `ctx.tools.register` 是“调用一个方法”，和知道“你正在往一个可撤销的作用域里登记一条契约”，会导出完全不同的代码。

本篇讲设计与边界，语言控制在 0.4.0-rc.2 的真实接口上。六个抽象：**Context、Fiber、Service、Event、Session、ToolDefinition**。每个都回答：它解决什么、边界在哪、越界的典型症状是什么。

> **版本基线**：以本机 `@deepseek-ai/dsh@0.4.0-rc.2` 安装文档与源码核对，日期 **2026-12-29**。核对包包括 `@deepseek-ai/cordis@4.3.0`、`dsh-tools`、`dsh-agent`、`dsh-agent-loop`、`dsh-session`、`dsh-session-store`。

## 一、总纲：插件化内核

Cordis 内核提供的是一组服务，而不是一整套业务能力。当前 `Context` 的主要成员是：

```ts
export interface Context {
  events: EventsService       // ctx.on / ctx.emit / ctx.parallel / ctx.serial / ctx.bail / ctx.waterfall
  logger: LoggerService       // ctx.logger(name)
  reflect: ReflectService     // ctx.get / ctx.provide / ctx.set 等反射能力
  registry: RegistryService   // ctx.plugin / ctx.inject
  std: Namespace<this, 'std'> // std:* 命名空间服务
  fiber: Fiber                // 当前上下文所属的生命周期实例
  baseUrl?: string            // 解析相对模块说明符的基准
}
```

根上下文用 `ctx[Context.root]` 取得，不是旧版文章里的 `ctx.root` 普通属性。除此之外，模型接入、文件系统、shell、会话、工具注册表、Agent 主循环都是插件：

- `dsh-tools` 提供注册表和共享执行管线；还要挂载 `dsh-tool-registry-native` 或 `dsh-tool-registry-ptc` 根注册表；
- `dsh-session-store` 提供 `ctx.sessions`，`dsh-session-data-persisted` 提供 `ctx.sessionData`，持久化后端再单独挂；
- `dsh-agent` 提供 `ctx.agents` 与 Agent 接口，`dsh-agent-loop` 是具体驱动器；
- `dsh-fs-local` / `dsh-fs-sandbox` 提供 `ctx.fs`，`dsh-sandbox-local` 提供执行约束。

这条设计带来三个必须认账的后果：

1. **不能假设任何服务存在**。`ctx.tools` 要挂载工具服务与根注册表；`ctx.agents` 要挂载 `dsh-agent`，再配合 `dsh-agent-loop` 才能运行模型请求。跨包依赖一律通过 `inject` 声明，可选依赖用 `ctx.get('service')` 查询。
2. **没有绕过公开契约的特权 API**。工具调用要遵守 `dsh-tools` 的管线事件，Agent 生命周期要遵守 `agent/*` 事件，提示词贡献走系统提示词服务。
3. **同一份代码可以出现在不同表层**。`web`、`headless`、`acp`、`sdk`、`sdk-minimal` 是不同 profile/bundle 组合；插件应只依赖自己声明的服务，不感知宿主是哪一种入口。

## 二、Context：作用域，而不是全局对象

`Context` 是一个 Proxy。属性读取优先走服务解析，写入走 `provide`/accessor 检查。它的核心不是“容器”，而是**当前插件能看见的世界**：

```ts
ctx.extend(meta)              // 派生上下文：原型继承 + 覆盖元数据
ctx.isolate(name, label?)     // 为某个服务名派生独立解析作用域
ctx.intercept(name, config)   // 为下层插件注入该服务的拦截元数据
```

边界条件：

- **`isolate` 按服务名隔离，不是按插件隔离**。程序化 API 的 `label` 是 `symbol`（默认新建唯一符号）；同一个 label 可把多个 `isolate()` 子树接到同一服务域。YAML 的字符串标签由 Loader 映射到对应作用域。隔离后，在提供方出现前读取该服务会报错，不会回退到父作用域。
- **`intercept` 影响服务的拦截元数据，不替换服务实例**。当前实现由服务的 `[Service.mergeIntercept](...values)` 合并元数据，读取时走 `[Service.resolveIntercept]()`；默认合并是浅 `Object.assign`。需要字段级合并时由服务自己覆写 `mergeIntercept`。
- **代理读取未注入的服务会抛错**。`ctx.get('name')` 是“可能没有”的查询，默认只返回 active 提供方；`ctx.name` 是“我通过 inject 声明过”的读取。二者混用会造成两类不同故障：`ctx.get` 返回 `undefined` 后空引用，或未声明 inject 时得到 `cannot get property ... without inject`。
- **`agent.ctx` 作用域是插件最常用的隔离单元**。在 `agent.ctx` 上注册的工具、提示词、监听器随 Agent 销毁而撤销；如果同时从外层插件保存 disposer，要注意“两个所有者”都可能在各自生命周期结束它。

## 三、Fiber：一次装载的生命周期实例

一个插件被加载一次，就产生一个 Fiber。它持有配置、依赖、状态、effect 树与取消信号。

```
PENDING ──(依赖就绪)──▶ LOADING ──(apply 返回)──▶ ACTIVE
   ▲                        │
   │                        ├──(配置/启动异常)──▶ FAILED
   │                        │
   │                        └──(disable/unload)──▶ UNLOADING ──(effect 结算)──▶ DISPOSED
   │
   └──(依赖/配置变化，重算 epoch)──┘
```

`FiberState` 枚举顺序为 `PENDING=0, LOADING=1, ACTIVE=2, FAILED=3, DISPOSED=4, UNLOADING=5`；顺序不是可比较的业务优先级。

三条容易误解的语义：

1. **注册的可逆性靠所有权**。`ctx.on()`、`ctx.tools.register()`、`ctx.provide()`、`ctx.plugin()` 都登记为当前 Fiber 的 effect；卸载时按逆序结算，异步 disposer 会被等待。自己 `new` 的定时器、连接、子进程不在 effect 树里，必须用 `ctx.effect()` 接管。
2. **失败不是自动重试**。`apply` 或配置抛出后进入 `FAILED`；只有依赖集合变化、配置更新或 HMR/重组触发新的 epoch 才会重新尝试。可选条目失败通常只产生警告；required 条目启动失败会终止启动。`await ctx.plugin()` 的 Promise 语义是这次激活/失败的结果，不是“以后永远成功”的保证。
3. **子插件是父 effect**。`ctx.plugin(child)` 的 Fiber disposer 登记在父 Fiber 上；父卸载会先停止并等待子插件的清理。`ctx.fiber.signal` 会在 Fiber 开始卸载时 abort，长任务应观察它或自己管理的 `AbortSignal`。

## 四、Service：能力的命名挂载

服务 = “在某个隔离作用域里，用一个名字暴露一个对象”。它同时是**依赖注入键**、**能力替换的接缝**和**配置/元数据拦截的锚点**。

```ts
import { Service, type Context } from '@deepseek-ai/cordis'

export class Metrics extends Service {
  static inject = ['tools']

  constructor(ctx: Context) {
    super(ctx, 'metrics') // 立即注册，随所在 Fiber 卸载而撤销
  }

  record(name: string, value: number): void {
    // ...
  }
}
```

设计要点与当前限制：

- **服务名就是 API 版本**。`ctx.tools`、`ctx.fs`、`ctx.agents` 的方法与数据形状是跨包契约，新增方法比改语义更安全。
- **同一隔离作用域内同名服务只能有一个提供者**；`ReflectService.provide()` 在重名时抛错。`dsh-sandbox-policy` 与 `dsh-fs-sandbox` 是协作关系，但 `dsh-fs-local` 与 `dsh-fs-sandbox` 都会提供 `ctx.fs`，不能在同一作用域同时挂。
- **替换实现要用隔离/分层，不是覆盖 `provide`**。对一个子树用 `ctx.isolate('fs')`，或在 profile 里替换提供该服务的行。
- **抽象 seam 不应被当作实现加载**。例如 `dsh-jobs` 的 `JobRegistry` 直接构造会抛错，必须加载 `dsh-jobs-local`；只声明抽象服务可以让缺失配置在装载时暴露，而不是把错误拖到首次调用。

## 五、Event：五种调度模式，五种契约

事件不是“通知”，而是**扩展点的形状**。Cordis 4.3.0 的调度语义：

| 模式 | 调用 | 语义 | 适合 |
|------|------|------|------|
| `emit` | `ctx.emit(name, ...args)` | 同步调用所有监听器，不等待返回的 Promise；监听器的同步抛错在全部运行后合成一个 `AggregateError` 抛出；异步拒绝写入 logger | 观测、状态通知 |
| `parallel` | `await ctx.parallel(name, ...args)` | 并发等待全部监听器；任一失败会聚合抛出 | 并行副作用 |
| `bail` | `ctx.bail(name, ...args)` | 同步顺序运行，遇首个非 `null/false/undefined` 返回值短路 | 同步短路查询 |
| `serial` | `await ctx.serial(name, ...args)` | 顺序 await，遇首个 bail 值短路 | 串行异步否决/审批查询 |
| `waterfall` | `await ctx.waterfall(name, ...args, next)` | 洋葱模型，监听器决定调用一次 `next()` 还是改写/阻断 | 可改写/可拦截管道 |

边界条件：

- **`waterfall` 不调用 `next()` 是合法否决，不是 bug**；调用两次 `next()` 会抛 `next() called multiple times`。不拥有决策的观察者要 `return next()`；改写决定时展开原对象，保留 `startsRequestSeries` 等字段。
- **`emit` 不是“所有错误都静默吞掉”**。当前 Cordis 会先让所有监听器运行，再同步抛出 `AggregateError`；`tools/result` 这类 DSH 管线为了不反向中断工具调用，在 `dsh-tools/src/pipeline.ts` 里逐个捕获并用 logger 记录，这属于调用方的隔离策略，不是 `emit` 的全局保证。
- **监听器也属于注册**：`ctx.on()` / `ctx.once()` 自动成为当前 Fiber effect；`{ prepend: true }`、`{ global: true }` 分别影响顺序和作用域过滤。是否接收某个事件看监听器注册的上下文和事件声明的 scope filter。
- **区分实时 Cordis 事件与持久 Session 事件**。`tools/*`、`agent/pre-step`、`agent/request-finish`、`agent/turn-stopping`、`agent/inbox/*` 是实时扩展点；`turn/start`、`step/start`、`user/message`、`assistant/message`、`tool/call`、`tool/result`、`turn/end` 等是 Session 日志事件，持久消费走 `session/event` 或投影，不能去订阅同名 Cordis 事件。
- **0.4.0 的请求扩展点已换代**：`agent/request` 被保留为兼容旧监听器的 deprecated hook，负责的是分发前的调用控制参数；不应再新增用它改 provider/model/reasoning 的逻辑。模型选择用 `agent.model`，完成后的重试用 `agent/request-finish`。

## 六、Session：唯一事实来源

当前 Session 栈分工明确：

| 包 | 职责 |
|---|---|
| `@deepseek-ai/dsh-session` | 事件类型、`Session` 接口、日志格式/校验、fork 语义等类型与纯逻辑 |
| `@deepseek-ai/dsh-session-store` | 提供 `ctx.sessions` 的插件，管理实时 Session 生命周期 |
| `@deepseek-ai/dsh-session-data-persisted` | 提供 `ctx.sessionData`，在有后端时创建/打开/ fork 内存 Session 数据 |
| `dsh-session-persistence-jsonl` / `-sqlite` | 可插拔持久化后端 |

`dsh-session` 本身不导出可用插件；`dsh-base` 中提供 Session 服务的行是 `dsh-session-store`。这是旧体常见的版本漂移点。

设计一句话：**会话是仅追加（append-only）的类型化事件日志；模型消息历史、大纲、统计、标题、UI 展示都是从日志派生的投影。**

```
SessionEvent 日志（唯一真相）
   ├─ surface 投影       → 送给模型的 system/developer/user/assistant/tool 消息
   ├─ turnOutline        → 轮次大纲
   ├─ sessionStats/title → 统计与标题
   ├─ 持久化后端          → 崩溃恢复/重开
   └─ 遥测（授权后）      → 仅按许可上传
```

插件作者应遵守：

1. **模型可见 = 已落库**。任何进入模型请求的内容都必须能从 committed Session 事件重建；临时拼接一段提示词直接发给模型，会破坏 replay、fork 与压缩后的一致性。优先使用 `agent.inject()`、`agent.followup()`、`agent.steer()` 或系统提示词/projection 的公开写入路径。
2. **Session 事件只在合法位置追加**。不要用 `session.append('任意类型', ...)` 造新事件：未知事件只有在携带 `ignorable: true` 时才能被旧读取方保留，实时 `append()` 不能自行设置该标记，写错会让会话无法重开。运行时私有数据优先用投影/存储域；`appendPluginRecord()` 仅供实验包写入 `plugin:` 记录，不是第三方通用接口。
3. **派生状态优先用 `ctx.sessionProjections`**。纯同步 `apply(state, event)`、返回未变化时的同一对象，并通过 `stateOf()` 读取；不要把“监听 `session/event` 后全量扫描并改全局变量”当默认模式。
4. **`surfaceOp` 是替换语义的基础**。无 `surfaceOp` 的日志事实不会自动变成模型消息；压缩/摘要替换保留原事件，但通过 surface 替换遮蔽旧节点。按 `SessionSeq` 定位，不能把序号当成数组下标随手动 splice 改。

## 七、ToolDefinition：模型面、程序面、渲染面、策略面

一个工具同时面对多类消费者：

| 面 | 谁看 | 看什么 |
|----|------|--------|
| 模型面 | 模型 | `name`、`description`、`parameters` schema、可选 `guidance` 条件段 |
| 程序面 | `ctx.tools.execute` / PTC / 组合工具 | 通过 `output.schema` 校验的规范 JSON 值 |
| 渲染面 | Session/UI/Host 呈现器 | `output.render()` 产生的 ContentBlock、`output.presentationMeta` 产生并持久化的 `meta` |
| 策略面 | 策略与审计插件 | `tools/pre-execute` → 审批 → guard → `tools/execute` → `post-execute` → `finalizeContent` → `tools/result` |

关键判断：

- `execute` 返回规范值，`render` 转成模型内容；`output.schema` 不符会被判为 `INVALID_TOOL_OUTPUT`，不会把坏值当成成功。
- `tools/post-execute` 可以在“替换 content”或“替换 value”之间二选一；同时给出会被拒绝。替换 value 只允许发生在成功结果上，且会重新按 `output.schema` 校验并重新 render。**只替换 content 不会改变程序侧 `value`；要阻止程序读到秘密，必须阻止执行或替换 value。**
- `tools/result` 的 `result` 是本次执行的最终模型可见结果；Session 持久层的 `tool/result` 记录渲染内容、错误信息与 metadata，不保留规范值。不要把“审计结果值”与“审计持久日志”混为一谈。
- `timeoutMs` 仍是声明，强制执行要靠 `dsh-tool-call-timeout-policy` 的 `tools/execute` 包装层；且它是协作式取消，不会硬杀不响应信号的工具。
- 工具执行已支持执行主机：`ToolDefinition.host` 缺省为只在本机运行；`host: 'bound'` 才能跟随 `exec.host` 在远端主机执行。在当前版本写“忽略 `host` 的工具一定在所有主机可用”是不成立的。

## 八、失败哲学：分档音量

| 场景 | 音量 | 机制 |
|------|------|------|
| 配置非法、required 条目启动失败 | 最大声：拒绝启动，非零退出 | Cordis `ValidationError`；app-boot required-startup audit |
| 非 required 插件启动失败 | 中：警告/诊断，其余继续 | optional 插件失败不会把已启动的兄弟拆掉 |
| 事件监听器抛错 | 视调度：`emit` 聚合抛错；DSH 的 `tools/result` 由管线逐个隔离并记日志 | 不要依赖“所有 emit 都静默” |
| 工具业务上可解释的不成功 | 零噪音：返回 `{ ok: false }` 等规范值 | 模型可以继续推理，而不是把工具标坏 |
| 工具基础设施错误 | 结果错误：`isError: true`、`error.info` 可路由 | 通过错误信息让模型修正或重试 |
| 取消 | 协作式：观察 `exec.signal` | `ABORTED` / `ABORTED_BEFORE_DISPATCH`；不硬杀同进程代码 |

判断口径：**这是程序/运行时故障，还是业务结果？** 前者抛出（或在契约中明确返回错误结果），后者放进规范值。不要为了“看起来稳定”把基础设施故障伪装成成功，也不要把普通业务分支都写成异常。

## 九、越界的典型症状

1. **模块顶层存会话/Agent 状态**：HMR、Agent 替换或热重载后出现“幽灵实例”。状态应挂在 Fiber/Agent 作用域内，或从 Session 投影派生。
2. **`apply()` 里做长网络请求或长 `await`**：启动时间不可控，配置更新被阻塞，失败会拖住 Fiber。把重活放入工具 `execute`、`ctx.fiber.task()` 或带清理的受管后台任务。
3. **自己 `new` 资源但不 `ctx.effect()`**：卸载后仍有定时器、watcher、端口或子进程。
4. **用裸 `node:fs` 写模型可控路径**：绕过 `ctx.fs`/沙箱 seam，远程执行主机和策略都失效。扫描、读写等模型驱动路径应使用 `ctx.fs`；只有固定宿主基础设施日志才考虑直接写宿主文件。
5. **在插件里追加自定义 Session 事件类型**：当前日志无法自行把实时新类型标为 ignorable，后续版本重开时可能拒绝；改用已有事件、投影或批准过的持久域。
6. **把 `agent/request` 当模型选择接口**：0.4.0 下它是 deprecated，覆盖 provider/model/reasoning 会在提交前被拒绝；用 `agent.model.select()` 在步骤准备前选择，重试用 `agent/request-finish`。

## 小结

- 内核是 Cordis 服务与作用域，一切能力都是插件；依赖必须 `inject`，可选服务用 `ctx.get`；
- `Context` 是作用域代理：`extend` / `isolate` / `intercept`，隔离按服务名，程序化 isolate 的 label 是 symbol；
- `Fiber` 是生命周期与 effect 树；注册靠所有权清理，失败不会自动重试；
- `Service` 是命名能力：同域唯一、按作用域隔离、可拦截元数据；抽象 seam 和具体实现要分清；
- `Event` 五种模式各有契约；`emit` 的错误行为和 `tools/result` 的单独隔离不是一回事；
- `Session` 是仅追加日志，当前插件提供方是 `dsh-session-store`；派生状态优先用投影，不造未知实时事件；
- `ToolDefinition` 强制分离模型、程序、渲染与策略面；`post-execute` 不能同时替换 content 和 value；
- 失败分档，业务结果进值、基础设施故障显式暴露；
- 下一篇把这些抽象放进时间轴：一次用户输入到底走了哪些步。

---

**系列导航**：[001 系列导读](/posts/tech/ai/agent/deepseek-harness-dev-001/) · [上一篇：011 项目结构](/posts/tech/ai/agent/deepseek-harness-dev-011/) · [下一篇：013 运行原理](/posts/tech/ai/agent/deepseek-harness-dev-013/)
