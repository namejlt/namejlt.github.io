---
title: "AI Agent-deepseek-harness插件开发004 生命周期、effect与Fiber状态机"
date: 2026-10-19T10:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/AI/Agent"]
tags: ["AI", "Agent", "DeepSeek Harness", "插件开发", "dsh", "生命周期", "Fiber", "HMR"]
---

## 概述

插件化框架的胜负手是**卸载是否干净**：热替换、服务消失、配置变更都会触发卸载，残留一个定时器、一条监听器，就可能在几小时后的深夜变成离奇 bug。本篇讲透 Harness 的生命周期模型：Fiber 状态机、依赖驱动加载、自动清理、手动 `ctx.effect`、子 Fiber 与 dispose 语义。读完你能写出「卸载无残留」的插件，并建立自查清单。

> **基线（以本机 0.4.0-rc.2 安装文档核对，日期 2026-12-29）**：`@deepseek-ai/dsh 0.4.0-rc.2`、`@deepseek-ai/cordis 4.3.0`。本篇的枚举、调度与处置器语义直接取自 `cordis/src/fiber.ts`（`FiberState`、`effect()`、`_setEpoch`、`_reload`、`_unload`、`update`）、`cordis/src/registry.ts`（`ctx.plugin` / `ctx.inject`）与 `docs/cordis-api/fiber.zh.md`；心跳/刷新骨架与练习**本次未运行**，HEADS-UP 里的结论均可在上述源码行核对。

## 一、Fiber 状态机

每个被加载的插件拥有一个 Fiber 作用域：

```
PENDING ──▶ LOADING ──▶ ACTIVE
   │            │
   │            ▼
   │         FAILED          （apply 抛异常）
   ▼
ACTIVE ──▶ UNLOADING ──▶ DISPOSED
```

| 状态 | 含义 | 你要做什么 |
|------|------|------------|
| PENDING | 已声明，依赖未就绪 | 什么都别做，等着 |
| LOADING | 依赖就绪，正在执行 `apply` | 同步初始化放这里 |
| ACTIVE | 运行中 | 正常服务 |
| FAILED | `apply` 抛异常 | 看日志修 bug；框架**不会自动重试**，依赖恢复也不重试，只能经 `update()`/`restart()`/行或组合重组（见 7.1） |
| UNLOADING | 正在卸载、释放资源 | effect 处置器在这里跑 |
| DISPOSED | 完全卸载 | 终态 |

> 枚举真实取值（`cordis/src/fiber.ts:182-189` 的 `const enum FiberState`）：`PENDING=0, LOADING=1, ACTIVE=2, FAILED=3, DISPOSED=4, UNLOADING=5`。编号**没有**语义，别拿它做大小比较或"进度"判断。每次状态变化会 `emit('internal/status', fiber, oldState)`；只有 ACTIVE ↔ 非 ACTIVE 的边界会通知服务依赖方。

状态转换的两个驱动源：

1. **依赖**：`inject` 的服务就绪 → 加载；服务消失 → 卸载，恢复后重载；
2. **配置**：`cordis.yml` 改动（HMR）→ 卸载旧实例、加载新实例（volatile 字段例外，见第 003 篇）；
3. **显式控制**：`fiber.update(config)`、`fiber.restart()`、`fiber.dispose()` 由你的代码或 Loader 触发。注意第 3 条也是 FAILED 后唯一的恢复通道（见 §七）。

## 二、依赖驱动加载

```ts
export const inject = ['tools', 'llm']

export function apply(ctx: Context) {
  // 框架保证 ctx.tools 与 ctx.llm 在此就绪
}
```

- 依赖未就绪：插件停在 PENDING，**静默等待，不报错**；
- 依赖消失（提供方被替换）：插件自动 dispose，服务恢复后自动重新加载；
- 这条兜底意味着：**你不需要写「服务是否还存在」的防御代码**，但要保证 `apply` 里拿到的引用在插件存活期内有效。

可选依赖用 `ctx.get('name')` 在使用点查询，服务不存在时得到 `undefined`，自行降级。

## 三、自动清理：什么被框架追踪

通过 `ctx` 做的注册，卸载时自动撤销：

| 注册 | 写法 | 卸载时 |
|------|------|--------|
| 事件监听 | `ctx.on('event', handler)` | 监听器移除 |
| 工具 | `ctx.tools.register(tool)` | 工具注销 |
| LLM 适配器 | `ctx.llm.registerAdapter(names, adapter)` | 适配器注销 |
| 自定义资源 | `ctx.effect(() => cleanup)` | cleanup 执行 |

**注册即清理**，不需要手动 `removeListener` / `clearInterval`。这是 Harness 插件可以「随便热替换」的根基。

### 3.1 反模式警示

```ts
// ❌ 裸 setInterval：卸载后仍在跑，HMR 后变成双份
export function apply(ctx: Context) {
  setInterval(() => console.log('heartbeat'), 5000)
}
```

## 四、ctx.effect：手动清理的通道

框架追踪不到的资源（文件句柄、网络连接、子进程、watcher），用 `ctx.effect()` 声明清理方式。`execute` 会**立即执行**，它产生的清理函数被收集，并在“调用返回的清理函数”或“fiber 卸载”先发生时**按逆序**串行执行（异步的会被 `await`）；重复调用清理函数是空操作；fiber 已 dispose 或处于 UNLOADING 时再调 `ctx.effect` 会抛 `CordisError('INACTIVE_EFFECT')`；`execute` 返回的形状不合法则抛 `TypeError`（`docs/cordis-api/fiber.zh.md`、`cordis/src/fiber.ts:482-600`）。

```ts
import type { Context } from '@deepseek-ai/cordis'

export function apply(ctx: Context) {
  ctx.effect(() => {
    const timer = setInterval(() => {
      console.log('heartbeat')
    }, 5000)

    // 返回的函数在插件卸载时执行
    return () => clearInterval(timer)
  })
}
```

`ctx.effect()` 还返回一个可等待的清理函数（`Disposable<Promise<void>>`），可以手动提前回收；`execute` 也可以返回“清理函数的 Promise”，或者用**生成器**逐个产出资源，`yield` 出来的每个 disposer 会在产出时就被登记（`Effect` 类型见 `fiber.zh.md`）：

```ts
export function apply(ctx: Context) {
  ctx.effect(function* () {
    const bus = openBus()
    yield () => bus.close()
    const timer = setInterval(flush, 1000)
    yield () => clearInterval(timer)
  }, 'my-plugin:resources')
}
// 还原顺序：先清 timer，再关 bus。推荐给 effect 起 label：
// 出问题时 ctx.fiber.getEffects() 能按 label 打印出活跃的 effect 树。
```

典型用途：

- 打开的文件/数据库连接；
- `child_process` 启动的子进程（`kill` 掉）；
- 向外部服务注册的 webhook（注销）；
- 写入的临时目录（删除）。

### 4.1 异步清理

effect 处置器可以返回 Promise，框架会等待：

```ts
ctx.effect(async () => {
  const db = await openDatabase()
  return async () => {
    await db.flush()
    await db.close()
  }
})
```

但要注意下面的顺序语义。

## 五、子 Fiber 与 dispose 语义

`ctx.plugin()` 创建子 Fiber：继承父上下文，生命周期挂在父 fiber 下，随父卸载；它返回的 `Fiber` 是可 thenable 的（`await fiber` 等到加载结束）。**第二个参数就是插件 config 本身**（会按子插件的 `Config` schema 校验），不是 `{ config: … }` 包装（`cordis/src/registry.ts:316-338`）：

```ts
export function apply(ctx: Context) {
  ctx.plugin(childPlugin)   // 子插件随本插件一起卸载
  ctx.plugin(otherPlugin, { ... })      // ✅ 第二个参数直接是 config
}
```

手动提前终止：

```ts
const fiber = ctx.plugin(myPlugin)
await fiber.dispose()
```

`dispose` 保证：

1. 该插件拥有的所有注册被移除；
2. 子插件被**递归**卸载；
3. 返回的 Promise 在所有异步清理完成后兑现。

`ctx.inject(deps, callback)` 是 `ctx.plugin({ inject, apply: callback, name: callback.name })` 的简写，返回同样的 `Fiber`：回调在依赖就绪时才跑、依赖变化时卸载重跑。它适合“同一个插件里，这段能力只依赖 tools，那段只依赖 llm”的局部等待（第 008 篇会给事件监听示例）。

### 5.1 顺序语义（重要）

**跨 effect** 的处置器**并发执行**：`_unload()` 里是 `await Promise.all(this._disposables.clear().map(async dispose => { await runDisposable(dispose) }))`（`cordis/src/fiber.ts:788-799`），不保证逐个完成；**同一 effect** 里收集的多个 disposer 则按**逆序**串行 `await`（`effect()` 内的 `dispose` 用 `for (const disposable of disposables.splice(0).reverse())` 逐个挂链，`fiber.ts:492-505`）。精确语义见 7.2。

另外，在真正跑这些处置器之前，`_unload()` 还会：abort 该 fiber 的 `signal`（开始卸载时）；等所有已提供服务的依赖方先卸载完（它们在清理期间仍可访问本服务的 `committed` 实现）；`await Promise.allSettled(execution.tasks)` 等通过 `fiber.task(callback)` 注册的活跃任务结算。所以：长任务用 `fiber.task()` 托管能延迟清理；协作式取消用 `fiber.signal`（或工具的 `exec.signal`）。

```ts
// ❌ 有顺序依赖的清理拆成两个 effect：并发执行，可能撞车
ctx.effect(() => { db = open(); return () => db.close() })
ctx.effect(() => { db.query('...'); return () => db.rollback() })

// ✅ 有顺序依赖的清理放进同一个 effect，由处置器串行等待
ctx.effect(async () => {
  const conn = await connect()
  return async () => {
    await conn.rollback()   // 先回滚
    await conn.close()      // 后关闭
  }
})
```

规则：**有顺序依赖的清理步骤必须放进同一个 `ctx.effect()` 返回的处置器**。

## 六、实战：带定时任务与缓存的插件骨架

把本篇知识组装成一个「每天刷新远程配置」的骨架，第 006/007 篇的实战插件会用到同样的组织方式：

```ts
import type { Context } from '@deepseek-ai/cordis'

export const name = 'refresher'
export const inject = ['tools']

interface Cache { value: unknown; expiresAt: number }

export function apply(ctx: Context, config: Config) {
  let cache: Cache | null = null

  // 缓存查询：同步、无副作用
  function get(key: string) { /* ... */ }

  // 1) 事件监听：自动清理
  ctx.on('tools/result', (exec, result) => {
    console.log(`[refresher] observed ${exec.name}`)
  })

  // 2) 定时刷新：effect 手动清理（异步回调里的错误要自己处理，别让它变成 unhandled rejection）
  ctx.effect(() => {
    const timer = setInterval(async () => {
      try {
        cache = await fetchRemote()
      } catch (error) {
        ctx.logger.warn(error)
      }
    }, config.refreshMs)
    return () => clearInterval(timer)
  })

  // 3) 注册工具：自动注销（占位示意；真实 defineTool 必须给全 name/description/parameters/execute/output，
  //    output.schema 的对象节点还必须显式写 additionalProperties，见 005）
  ctx.tools.register(defineTool({ /* ... */ }))
}

> 本骨架假定 `Config` 类型与不抛错、可被 signal 取消的 `fetchRemote`。`defineTool` 的完整合法形状在 005；`tools/result` 是 emit 事件，回调 `(exec, result)` 在工具冻结结果上只读。
```

自查这个骨架：卸载后定时器停了吗？（停了，effect）监听器撤了吗？（撤了，ctx.on）工具没了吗？（没了，register）——全部可逆。

## 七、排错：FAILED 与泄漏检查

### 7.1 FAILED 态排查

`apply` 抛异常 → FAILED，插件不服务。常见原因：

| 原因 | 排查 |
|------|------|
| 同步初始化抛错 | 把可能失败的逻辑移到 effect 或工具 execute 内；`apply` 里只做轻量同步初始化 |
| 访问了未 inject 的服务 | 检查 `ctx.xxx` 是否有对应 `inject`（报错原文是 `cannot get property "xxx" without inject`） |
| Config 校验失败 | 见第 003 篇（`ValidationError`，`invalid config:` 开头） |
| 模块加载错误（语法/导入） | 看启动日志堆栈；此时根本没进 `apply` |

**"不会自动重试"在 0.4.0 要说精确**：`apply`（或配置解析/校验）抛错后，`_error` 被记下、epoch 置为 INACTIVE，Fiber 报 FAILED 并打日志。此后即使注入的服务重新提供、依赖 epoch 变化，`_setEpoch` 也会因为 `if (this._error) return` 直接返回——**依赖恢复不会救活一个失败过的 fiber**（`cordis/src/fiber.ts:676-700`，源码注释：“a failed fiber only recovers through update(), which clears _error”）。旧稿“依赖 epoch 变化就会重试”的说法在 Cordis `4.3.0` 上不成立，已修正。真正能让它重新走 `LOADING` 的路径是：

1. **`fiber.update(config)`**：先清 `_error`，再让 `internal/update` waterfall 决定重启与否（`fiber.ts:845-888`）；Loader 的 `Entry.update`（行配置变化、上下文变化、或 profile 重组）会走到它；
2. **`fiber.restart()`**：按文档语义“dispose 后用当前配置立即重载”；
3. **profile 重组/重启进程**：`dsh-app-boot` 在应用新一代组合时，会启动“更新后没有运行中 fiber 的 `running` 条目和导入失败的条目”（`dsh-app-boot/README.zh.md`）；这走的是组合层重建，不是依赖通知。

所以"我修好了代码却还在 FAILED"的三种真实原因：

- 改的是源码，但 HMR 没监听源码（`root: []`）——根本没有新重组；
- 改的是配置，但改动没到这一行（改的是别的行、id 不匹配，或者行没有变化被 `Entry.update` 判为无变化）；
- 通了依赖恢复：某个服务重新提供了，你以为会重试，但 `_error` 仍在。

还有两类“看起来像 FAILED”的情况要分清：

- **模块导入/语法错误**：发生在 Loader 导入阶段，可能根本没有 fiber 进 `apply`；按启动日志里的模块堆栈修。修好模块后同样需要一次重组或重启才会重新导入；
- **`ctx.inject(deps, cb)` 的局部段抛错**：那是子 fiber 的失败，父插件不一定整体 FAILED；看日志里的 fiber 名与 `internal/status` 定位。

设计准则：**`apply` 保持「薄」**——同步、轻量、不抛。重活放 effect / execute；必须异步初始化的资源放 `ctx.effect(async () => …)`，让失败与清理有明确归属。

### 7.2 处置器的精确语义

两句容易记混的话，这里说清楚：

- **不同 effect 之间：并发**。卸载时框架对所有顶层 effect 的处置器做一次 `Promise.all`，不保证先后；
- **同一个 effect 内返回/产出的多个 disposer：串行 `await`，且按逆序**（最后登记的最先清理）。异步的会等前一个 Promise 结算后再跑下一个。

因此"有顺序依赖的清理"要么放进**同一个**处置器的函数体里（`await a(); await b()`），要么放进同一个 effect 返回的处置器数组。拆到两个 effect 里就是并发，撞车概率随负载上升。

### 7.3 泄漏检查清单

- [ ] 所有 `setInterval` / `setTimeout` 长任务都在 `ctx.effect` 里（`@deepseek-ai/cordis-plugin-timer` 也可用，但不是必须）；
- [ ] 所有 `process.on`（如 `SIGINT`）都已移除或包在 effect；
- [ ] 所有子进程在卸载时 kill；
- [ ] 可能长时间运行的异步工作已用 `fiber.task()` 托管并观察 `fiber.signal` / 工具 `exec.signal`，卸载能等它们停稳而不是留下悬挂 Promise；
- [ ] 没有在模块顶层（`apply` 外）持有可变单例状态——热替换会得到新模块，旧模块的状态成幽灵；
- [ ] HMR 连续改 5 次文件，观察日志中卸载/加载是否严格配对。

### 7.4 调试片段：看状态与 effect 树

```ts
// 在 apply 内可用（仅示意，未随本篇联调运行）
import { FiberState } from '@deepseek-ai/cordis'
ctx.logger.info('state=%s', ctx.fiber.state)
ctx.logger.info('effects=%j', ctx.fiber.getEffects())   // 每个带 label 的活跃 effect 树
ctx.on('internal/status', (fiber, oldState) => {
  ctx.logger.debug('%s: %s -> %s', fiber.name, oldState, fiber.state)
})
```

`ctx.fiber.state` 是当前状态；`getEffects()` 返回带 label 的活跃 effect 树（标签在 `ctx.effect(..., 'label')` 里给）；`internal/status` 在每次状态转换时同步发出。若需要自检“卸载是否配对”，可以在一个仅用于调试的插件里监听它并计数，而不是在生产插件里依赖内部事件名做业务逻辑。

## 八、练习

1. 写一个插件：`apply` 里注册一个每秒打印的定时器（用 effect），HMR 触发三次，确认每秒只有一行日志；
2. 同一个插件里再 `ctx.plugin()` 挂一个子插件，`dispose()` 父 Fiber，验证子插件也被卸载；
3. 在 `apply` 里 `throw new Error('x')`，观察 FAILED 与启动日志；再试一次把 throw 移进 `ctx.effect` 返回的**清理器**里（卸载时的清理错误会被记录而不让进程崩），对比“启动失败”与“清理失败”两条路径的日志归属。

## 小结

- Fiber 六态：PENDING → LOADING → ACTIVE → UNLOADING → DISPOSED，异常落 FAILED（编号无语义；`cordis/src/fiber.ts:182-189`）；
- `inject` 依赖驱动：未就绪等待（静默），消失自卸载、恢复自重载；
- FAILED **不自动重试**，依赖 epoch 变化也不会重试（`_setEpoch` 对 `_error` 直接返回）；恢复只经 `fiber.update()`（清 `_error`）、`fiber.restart()`、行/profile 重组或重启；
- ctx 注册全部自动清理：`ctx.on`、`ctx.tools.register`、`ctx.llm.registerAdapter`、`ctx.effect`；
- `ctx.plugin(plugin, config)` 第二参直接是 config；`ctx.inject(deps, cb)` 是局部的 `{ inject, apply }` 子插件；
- 处置器：跨 effect 并发（`Promise.all`）、同 effect 内**逆序串行** `await`——有顺序依赖的清理放同一个 effect 的一个处置器里（`await a(); await b()`）；卸载前还会等依赖方先卸、等 `fiber.task()` 任务结算；
- `apply` 保持薄；重活外移；用清单防泄漏；
- 下一篇深入工具：模型真正能调用的能力长什么样。

---

**系列导航**：[001 系列导读](/posts/tech/ai/agent/deepseek-harness-dev-001/) · [上一篇：003 插件配置](/posts/tech/ai/agent/deepseek-harness-dev-003/) · [下一篇：005 工具契约](/posts/tech/ai/agent/deepseek-harness-dev-005/) · [原理篇参考：012 设计哲学](/posts/tech/ai/agent/deepseek-harness-dev-012/)
