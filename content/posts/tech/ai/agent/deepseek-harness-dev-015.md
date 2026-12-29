---
title: "AI Agent-deepseek-harness插件开发015 原理篇⑤：双端插件——server、client 与动态包"
date: 2026-10-20T10:35:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/AI/Agent"]
tags: ["AI", "Agent", "DeepSeek Harness", "插件开发", "dsh", "客户端插件", "HMR", "架构"]
---

## 概述

前十篇讲的都是**宿主侧（server/Host）插件**：跑在 Node 进程里，能注册工具、服务、事件。但只要你想让 Web UI 里有东西——一个面板、一张卡片、一条侧栏——就进入另一个世界：**浏览器侧（client）插件**。它有独立的 manifest、独立的加载器、独立的 HMR、独立的 release 身份，而且宿主侧不能像导入普通 Node 库那样 import 它。

本篇按 0.4.0-rc.2 讲清三件事：两端插件的关系、client 插件从声明到渲染的完整链路，以及动态双半包的当前边界。最后一部分特意降级：动态包仍存在，但它是实验性、进程内、需要页面/批准的能力，不是交付正式插件的默认方式。

> **版本基线**：以本机 `@deepseek-ai/dsh@0.4.0-rc.2` 安装文档与源码核对，日期 **2026-12-29**。主要依据：`dsh-client-modules/README.zh.md`、`dsh-client-hmr/README.zh.md`、`dsh-client-ui-slots/src/client/index.ts`、`dsh-client-ui-renderer/README.zh.md`、`dsh-client-ui-tool/README.zh.md`、`dsh-cordis-host-runner/README.zh.md`、`dsh-cordis-client-runner/README.zh.md`，以及 dsh-doc 的 UI 模板。

## 一、为什么必须分成两端

```
Host 进程（Node）
  dsh-base：llm / session / tools / registry / agent-loop / jobs / shell / fs
  dsh-web-app：
    webserver → web-runtime → modules(Host half) → client-connection → ...
                       │
                       ├─ 扫描已启用 Loader entry 的 dsh.client
                       ├─ 归一化启动图 window.__DSH_BOOT__
                       └─ 提供 /plugins/... 下的浏览器产物

浏览器页面
  壳 kernel → 冻结的共享模块表（platform modules）
  modules(Client half) → 按需惰性加载插件 bundle
  ui-layout / ui-conversation / ui-tool / ui-slots / ... 渲染
```

分端的理由：

- **运行环境不同**：Host 有 `fs`、子进程、PTY、网络凭据；浏览器有 DOM、事件、React 和受限 fetch。
- **模块图必须由 Host 组合**：浏览器不能自行扫描 `node_modules` 决定加载哪些 UI 插件；Host 用 Loader 与 `dsh.client` 生成启动图。
- **页面注入是信任边界**：`window.__DSH_BOOT__` 会被写进 HTML，模块系统的字符串注入要转义 `<`，否则插件可控字符串会变成脚本边界问题。

硬约束：**宿主侧 bundle 的 Host 半边不能直接 import Client 产物或 Client 专用包**。双面包应有两个入口，用 `exports` 分流；当前 `dsh-web-app` 的 patch 也明确把 `client-hmr` 作为独立行，而不是塞进 `web-runtime` 的子节点。

## 二、client 插件的声明：`dsh.client`

一个最小双面包的 `package.json` 可以是：

```json
{
  "name": "@local/dsh-my-panel",
  "version": "0.1.0",
  "type": "module",
  "private": true,
  "exports": {
    ".": "./lib/index.js",
    "./client": "./lib/client.js",
    "./package.json": "./package.json"
  },
  "files": ["lib", "cordis.patch.yml"],
  "dsh": {
    "manifestVersion": 1,
    "bundle": { "patch": "./cordis.patch.yml" },
    "client": {
      "platform": "web",
      "inject": ["@deepseek-ai/dsh-client-ui-conversation"]
    }
  },
  "engines": { "dsh": "^0.4.0-rc.2" },
  "peerDependencies": { "@deepseek-ai/cordis": "~4.3.0" }
}
```

关键字段的准确含义：

| 字段 | 含义 | 易错点 |
|---|---|---|
| `platform: 'web'` | 声明浏览器侧平台 | 缺少时 Host 不会把该行编进 Web 启动图 |
| `exports['./client']` | 浏览器 bundle 的入口，必须是**构建产物** | 指向 `.ts` 不能直接执行；缺失产物会导致激活失败 |
| `dsh.client.inject` | 声明相关的包 row；**只做模块激活排序，不是 Cordis 服务 inject** | 不要在这里写 `tools` 或 `slots` 这种服务名；服务注入写在浏览器模块返回插件的 `inject` 中 |
| `dsh.client.external` | 明确声明**隐式共享基座之外**的精确模块请求（包括 `<pkg>/client` 子路径） | 已由基座/immediate row 提供的模块不要重复写；畸形请求、缺失提供方、自请求与同步环会被组合阶段拒绝 |
| `immediately?: boolean` | 该客户端入口是否进入启动第一阶段，供共享模块提供方使用 | 普通业务 UI 通常省略；不是加速一切的开关 |

当前共享基座不只包含平台 seed，还包括 `ui-react` 提供的 React/ReactDOM/TanStack Virtual，以及 `ui-slots`、`ui-primitives`、`ui-dockkit` 的 immediate row（具体以 `dsh-client-modules` 与 Web 组合当前代码为准）。纯类型 import 会被擦除，不会变成 runtime 请求。不要为了“保险”把已有的基座模块写进 `external`。

Host 半边至少是一个导出的插件入口，通常是空 `apply`：

```js
// lib/index.js（Host half）：本示例不需要宿主服务
export function apply() {}
```

浏览器半边的构建产物依照当前模块 loader 契约注册一个 lazy factory。下面是不使用构建器时也能读懂的最小手写形态（正常工程应由 Client 构建预设产出）：

```js
// lib/client.js（浏览器产物示意）
window.__ModuleLoader__.load({
  id: '@local/dsh-my-panel',
  factory(require) {
    const React = require('react')

    function Badge() {
      return React.createElement('span', null, 'my panel')
    }

    return {
      inject: ['slots'],
      apply(ctx) {
        ctx.slots.inject('conversation.composer.dock', () =>
          ctx.slots.register({
            name: 'conversation.composer.dock',
            id: 'my-panel',
            order: 10,
          }, Badge),
        )
      },
    }
  },
})
```

`conversation.composer.dock` 当前是 `list` 槽位，所以注册项应填 `id`/`order`，不是 keyed 槽位的 `key`。具体可注册槽位、props 与顺序应以当前页面 Inspect / 对应客户端的 README 为准；不能把旧文章里的槽位形状直接照搬。

## 三、从声明到页面：加载链

```
① Host 的 dsh-client-modules 扫描已启用的 Loader entry
   → 读其 package.json 的 dsh.client → 做 manifest/依赖校验
② 归一化为启动图，序列化成 window.__DSH_BOOT__（字符串转义后注入）
③ 页面先建立 Platform Modules 冻结表
④ 客户端模块系统按需加载 application combo / 单资源 URL
   → 执行 bundle 只注册 factory；import/物化时才执行模块体与样式
⑤ 插件返回的 Cordis 插件经 Loader 激活，注册槽位/视图/命令
⑥ 首次渲染或数据到达时，按 slot key 分派组件
```

惰性 CJS 模型有两个实践边界：

- **没有用到的插件 bundle 不会执行模块体副作用**。不要依赖模块顶层直接向全局注册；把注册、CSS、定时器和监听器放到插件 `apply` / `ctx.effect`。
- **同步 require 环会失败**。工厂形式不能返回尚未执行完的部分导出；跨包依赖放到明确的可选加载/组合边界。

## 四、槽位与工具卡片：业务插件真正注册什么

### 4.1 slot 不只有 `{ name, key, store }`

`dsh-client-ui-slots` 支持 `single`、`list`、`keyed`、`chain`、`hoc` 五种槽位，注册选项随槽位种类变化：

- `single`：一个占位者；冲突由优先级/重复注册规则处理；
- `list`：`id`（必需）、`order?`、`label?`、`priority?`；
- `keyed`：`key`（必需）、`priority?`；
- `chain`：`select`（必需，纯函数按优先级选择）、`priority?`；
- `hoc`：`id`（必需）、可选 `key`、`order?`、`priority?`；
- 所有种类都可带 `store`、`inject`、`locale`、`children` 等声明；`children` 同时是子槽位声明和渲染授权，声明了却未消费 `renderSlot` 会在类型层被拒绝。

`ctx.slots.inject(slotKey, callback)` 等槽位被声明后执行回调，返回幂等 disposer；槽位被撤回时其贡献也卸载。`ctx.slots.register(...)` 也返回 disposer。不要再把源码里的 `ctx.slots.renderSlot` 当成业务注册 API：那是 owner/渲染器使用的出口；业务插件通常只注册，由 owner 渲染。

### 4.2 `ctx.uiRenderer` 只负责根挂载

`ctx.uiRenderer.mount(container)` 是 Web 外壳在模块名册稳定、启动审计通过后调用的；它 hydrate 启动 DOM、渲染应用、返回卸载 disposer。一个 renderer 实例只允许一个活动挂载，第二次 mount 被拒绝。业务插件不直接调 `mount`，也不应通过直接操作 `document.body` 或复制另一插件的 DOM 来“补位置”。

### 4.3 Web 工具卡片来自客户端 renderer

当前结论仍然成立，但 `meta` 的位置更明确：

- **Web Client 不消费工具定义里的 `presentCall()` / `presentResult()`**。它通过 keyed slot `tool.call.toolview` 选择业务 renderer，从原始调用参数、结果内容、失败状态和持久 `result.meta` 派生 card props。
- 工具要控制 Web 卡片时，注册客户端 renderer（通常 key 为 wire 工具名）；要从工具自定义 metadata 驱动卡片时，在工具定义写 `output.presentationMeta`，让结果持久 `meta`，客户端 renderer 读取对应类型。
- `presentCall` / `presentResult` 是给 Host 本地呈现消费方（桌面壳、CLI、第三方宿主）的纯函数；它和 Web renderer 不能互相替代。
- `ToolCallOwnerProps` 的当前形态包含 `callId`、`toolName`、`phase`（`preparing` / `start` / `result` 及对应 `block`）、可选 `cwd` / `home`、`loadImage`、`openFile` / `inspect` 等；它不把 React 节点或任意宿主服务塞给注册项。详细函数签名看 `dsh-client-ui-tool/README.zh.md` 和 `src/client/contract/slots.ts`。

一个按工具名定制的示例（`BusinessToolRow` 由业务包实现）：

```ts
ctx.slots.inject('tool.call.toolview', () =>
  ctx.slots.register({
    name: 'tool.call.toolview',
    key: 'kb_search',       // wire 工具名，不是包名
  }, BusinessToolRow),
)
```

## 五、构建、HMR 与 release 身份

### 5.1 没有 `lib/client.js` 就没有页面插件

- Host 提供的是**已构建**客户端产物；`exports['./client']` 指向缺失文件会导致激活失败并报告包/路径。
- 源码启动可以把 Host 的 TS import 映射到源码，但客户端仍消费构建产物；
- `pnpm run build` 或等同的 Client 构建是产物生成步骤；没有 watcher 时改源码不会自动出现新 bundle；
- 当前 `dsh-client-hmr` 的 bundle watcher 可以来自 `pnpm run dev:web`（同时启动宿主与重建）、`--no-serve`（把 watcher 接到别的宿主）或使用共享 preset 的 watch 进程。仅有 Host HMR 不等于 Client bundle 会重建。

### 5.2 release：为什么不能把两个 Host 版本的模块混在一页

每个启动图里有 `release = { version, commit }`。Client 模块系统只应用与页面启动 release 完全相等的图和 rebuilt 帧；两个字段都要相等。

Host 换到另一个 release 时：

- 页面不应用它的任何图/代码，当前插件继续跑；
- `ctx.modules.entries.releaseChange` 发布页面启动 release、Host 前一 release、当前 release；
- 只有刷新页面才会加载另一个 release；
- 在插件页点“重试失败的插件”也不会跨 release 加载，远程没有旧 release 产物时会以下载失败结束。

这是为了防协议/类型错配。Host HMR 能重载的是“同 release 的新 bundle revision”，不是“换 DSH 版本”。

### 5.3 HMR 失败的粗粒度边界

Client 重建替换会重新执行 bundle，用**全新组件状态**挂载插件；React 状态会丢失，但 Session/Workspace/连接数据保留。旧 fiber 已卸载后，新 bundle 导入或激活失败不会恢复旧 bundle，错误显示在插件页并提供页面级重试；后续重建或修复文件可再次触发。依赖被重载插件的插件也会级联重载。

## 六、动态双半包：仍然存在，但不是正式交付捷径

DSH 还有 `@deepseek-ai/dsh-cordis-host-runner` / `@deepseek-ai/dsh-cordis-client-runner` / `@deepseek-ai/dsh-client-ui-cordis` 组成的动态 Cordis 包机制。0.4.0-rc.2 的边界与旧文不同：

| 维度 | 当前规则 |
|---|---|
| 入口与持久性 | Host runner 管理动态**定义**；定义按会话隔离且只在进程内存在，重启清空，历史日志不恢复 |
| 谁可以创建 | 程序调用方/运行时服务可以通过 `define/run/stop/undefine` 操作；当前模型工具 `dsh-tool-cordis` 是只读检查，**没有模型工具创建动态定义**；内置 Creator 流程使用 Plugin Manager 安装的持久 bundle |
| Host 半边 | 运行在 `node:vm` 中；隐藏 Node 全局并给受限 facade；`vmTimeoutMs` 只约束同步求值，async 函数不逃出该时限 |
| Client 半边 | 纯 JavaScript，作为 `async` 函数体求值；无 JSX、无 TypeScript、不能 import 模块 |
| Client 符号面 | 固定参数 `React`、`console`、`styles`、`host`；`fetch`、`setTimeout` 等浏览器全局不暴露 |
| 插件能力 | 只能返回使用生命周期动词与自己在 `inject` 中声明服务的插件；`host.call(method, args)` 到自己的 Host 半，参数经 Remote codec，省略入参按 `null` 过线 |
| 生命周期 | 同一定义同 revision 重复装载是幂等；新 revision 替换；retract 后可重装。页面刷新清空 Client 侧；Host 定义仍在但页面不会自动恢复运行 |
| 授权 | 带 Client 半的包需要审批或用户显式手势；Host 半先运行，成功后再取/执行 Client 半；等待可能一直持续到轮次被取消 |
| 信任边界 | 不是安全沙箱。`node:vm` 隐藏全局并不隔离资源，声明可用的 service façade 仍可触达存活运行时；应像对待有权使用 shell 的插件一样信任它 |

失败与调试边界：

- `node:vm` 的 `vmTimeoutMs`（默认 5000）只能中止同步求值；异步 Host 半不会受同步超时硬杀，必须靠 `AbortSignal`/服务协作清理；
- 只有 Host 半的动态包可在无页面 Host 中运行；带 Client 半时在 headless/ACP 或断开的页面中会等待批准/连接，可能一直挂起；
- React 渲染回归发生在加载成功之后：Client runner 把槽位/entry 崩溃上报 Host（给模型一条 steering）并写入 `renderFailures`（给页面），所以“run 成功”不代表卡片已经渲染；
- 动态工具通过 `harness.defineTool` 定义时拒绝 `guidance` 和 `host`，只在本机运行；其错误以 `PluginToolError` 或保留的 HarnessError 呈现；
- 动态定义不是持久化交付路径。要跨重启活着、能在别的 profile 用，继续走 `dsh.bundle` + `dsh.client` 的静态双面包。

## 七、决策表：这个功能该放哪

| 需求 | 放哪 | 理由 |
|---|---|---|
| 给模型加工具 | Host 插件 + 根注册表 | 模型可见工具由 Host `ctx.tools` 投影 |
| 读文件/起进程/连数据库 | Host 插件 | 浏览器没有这些 Host 能力 |
| 改系统提示词、加 Host 服务 | Host 插件 | 浏览器没有 `ctx.tools`/`ctx.llm` 等宿主服务 |
| 加面板/卡片/侧栏/命令 | Client 插件 | 只有浏览器有槽位、DOM 和 UI 生命周期 |
| 工具调用的可视化 | Client renderer（`tool.call.toolview`） | Web 不消费 `presentCall`/`presentResult` |
| 桌面壳/CLI 的呈现摘要 | Host `presentCall`/`presentResult` | Host 本地消费方在宿主侧 |
| 一次性的运行时动态包 | 动态 Cordis 机制 | 需要审批、页面（若有 Client 半）、且进程内不持久 |
| 让用户体验一次“写个 UI 小工具” | 评估后使用动态包；正式交付用静态双面包 | Creator 当前也走 Plugin Manager 安装持久 bundle |

## 小结

- Host 与 Client 分离由运行环境、模块图组合和页面信任边界共同决定；一个包里两个 exports，Host 不 import Client 产物；
- `dsh.client` 的 `platform`/`inject`/`immediately`/`external` 各司其职；`inject` 是模块 row 排序，不是服务注入；`external` 只列非基座的精确请求；
- 页面 bundle 是构建产物，宿主源码启动不编译 Client；HMR 需要 `dev:web`/共享 watcher，重建会丢插件 React 状态但不丢 Session 数据；
- slot 有五种 kind，选项随 kind 变化；工具卡片必须用 Client keyed renderer，`present*` 只服务 Host 消费方；
- release 身份按 version+commit 隔离，跨 release 只能刷新；
- 动态双半包仍可运行，但 Host 是进程内 vm、Client 是受限纯 JS，且定义不跨重启；没有模型工具创建动态定义，正式交付仍用静态 bundle；
- 下一篇把这套知识压成一条可执行流程：从零写一个插件到发布。

---

**系列导航**：[001 系列导读](/posts/tech/ai/agent/deepseek-harness-dev-001/) · [上一篇：014 插件加载与热更新](/posts/tech/ai/agent/deepseek-harness-dev-014/) · [下一篇：016 开发全流程](/posts/tech/ai/agent/deepseek-harness-dev-016/)
