---
title: "AI Agent-deepseek-harness插件开发005 模型工具开发：defineTool五层契约"
date: 2026-10-19T10:30:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/AI/Agent"]
tags: ["AI", "Agent", "DeepSeek Harness", "插件开发", "dsh", "defineTool", "工具开发", "Function Calling"]
---

## 概述

工具（Tool）是模型接触世界的唯一通道，也是插件最核心的能力形态。官方教程用 20 行代码演示了最小工具；本篇把工具**当作一份合同**来拆解：模型看到什么、参数怎么校验、执行受什么约束、返回值是什么结构、界面怎么渲染——五层契约逐层讲透，外加 PTC（程序化调用）模式下的设计准则。学完后你写的工具，模型一用就顺。

> **基线（以本机 0.4.0-rc.2 安装文档核对，日期 2026-12-29）**：`@deepseek-ai/dsh 0.4.0-rc.2`、`@deepseek-ai/cordis 4.3.0`。工具契约来自安装树：`dsh-tools/README.zh.md`、`dsh-tools/src/schema.ts`（`DefineToolOptions`/`defineTool`/DSL 编译）、`dsh-tools/src/contracts.ts`（`ToolDefinition`/`ToolOutputDefinition`/`ToolResult`/`ToolRunContext`/`ToolExecutionResult`）、`dsh-tools/src/presentation.ts`（`ToolCallView`/`ToolResultView`）、`dsh-tools/src/events.ts`、`dsh-tools/src/index.ts`（`ToolsService`、`mode: z.never()`）、`dsh-base/cordis.patch.yml`（`tool-registry-native` 启用、`tool-registry-ptc` 禁用）、`upgrade-guide/v0.3.0-rc.4/tool-registry-selector/guide.zh.md`。**本篇示例与迁移片段本次未实际运行**（工作区没有安装这套开发依赖、也没有改任何 profile）；凡签名均逐行对照上述文件。

## 一、工具的五层契约

```ts
import { defineTool } from '@deepseek-ai/dsh-tools'

ctx.tools.register(defineTool({
  // 第 1 层：身份 —— 模型据此决定是否调用
  name: 'greet',
  description: 'Greet someone by name.',

  // 第 2 层：入参契约 —— 模型据此填参，框架据此校验
  parameters: {
    name: { type: 'string', required: true, description: 'The name to greet' },
  },

  // 第 3 层：执行体 —— 领域行为，args 已校验
  async execute(args) {
    return `Hello, ${args.name}!`
  },

  // 第 4 层：输出契约 —— 程序化规范值
  output: {
    schema: { type: 'string' },
    // 第 5 层：渲染 —— 面向模型的内容块
    render: (_args, value) => [{ type: 'text', text: value }],
  },
}))
```

| 层 | 字段 | 消费者 | 设计责任 |
|----|------|--------|----------|
| 1 | `name` / `description` | 模型（决策） | description 是模型唯一能读到的说明书 |
| 2 | `parameters` | 模型（填参）+ 框架（校验） | 类型、必填、说明 |
| 3 | `execute` | 你的代码 | 领域行为、遵守 signal |
| 4 | `output.schema` | 程序（PTC 程序、调用方） | 唯一规范 JSON 值 |
| 5 | `output.render` | 模型（读取结果） | 规范值 → 内容块 |

此外还有一组可选件，都是 `DefineToolOptions` 的正式字段（`schema.ts:483-556`）：`presentCall` / `presentResult`（Host 本地消费方的卡片意图；注意 `presentResult` 第二参是 `ToolResult`，不是规范值）、`output.presentationMeta`（把规范值派生为可持久化的 `meta`）、`timeoutMs`（仅声明）、`deferLoading: true`、`host`（`'bound' | 'explicit' | 'independent'`）、`isConcurrencySafe(args)`（并行调度分类器）、`guidance`（只给既有工具用的提示段，新工具不鼓励）、`projectContent` / `finalizeContent`（执行期内容投影与最后一道内容处理）。核心三件 `parameters`、`execute`、`output.schema` 都是**必填**。

## 二、第 1、2 层：把工具「写说明书」写到极致

### 2.1 description 是模型的眼睛

模型选工具时只看 `name` + `description`。写法准则：

- 说清**做什么**，不说**怎么做**；
- 给出适用场景与不适用场景（模型据此排除误用）；
- 涉及单位/格式时写明（`timeoutMs` 而非 `timeout`）。

```ts
// ❌ 模型不知道该何时用
description: 'Search documents.'

// ✅ 场景、输入、行为、边界都清楚
description: '在本地知识库中做全文检索。适用：查找团队文档、会议纪要、API 手册中的段落。'
  + '输入自然语言查询，返回带出处（文档名+片段）的结果列表。不做实时网页搜索。'
```

### 2.2 parameters：扁平化是最佳实践

官方 DSL 支持标量字段（`type: 'string' | 'number' | 'boolean'`，加 `required` 与 `description`）。**生产建议：优先扁平标量参数**：

```ts
parameters: {
  query:  { type: 'string', required: true, description: '检索查询，自然语言' },
  topK:   { type: 'number', description: '返回条数，默认 5' },
  source: { type: 'string', description: '限定文档名，可选' },
}
```

需要传结构化数据时，**单个 JSON 字符串参数**比深层嵌套 schema 更稳（解析失败可以给出清晰的错误信息，模型也更容易写对）：

```ts
parameters: {
  filters: {
    type: 'string',
    description: '过滤条件 JSON 字符串，如 {"tag":"api","after":"2026-01-01"}',
  },
},
async execute(args) {
  let filters: Record<string, unknown> = {}
  if (args.filters) {
    try { filters = JSON.parse(args.filters) } catch { /* 领域错误，见 3.5 */ }
  }
  // ...
}
```

> **DSL 的完整类型集**（`dsh-tools/README.zh.md` 与 `src/schema.ts`）：`string`、`number`、`integer`、`boolean`、`null`、`array`、`object`、仅供作者使用的 `json`（编译为无约束 JSON 节点）、以及必须给出至少两个分支的 `oneOf`。标量可带 `enum` / `const`；数组可带 `items`；对象属性可带 `required: true`。`InferValue` 在 16 层容器内保留精确类型，之后加宽为 `JsonValue`；原始 JSON Schema（`JsonSchemaNode`）是与 MCP 等共享的协议级类型。
>
> **0.4.0 的两条硬规则（旧稿示例不满足，已全部改写）**：
> 1. `parameters` 本身是一个隐式的开放对象根，**必填**（无参数工具写 `parameters: {}`），其中每个属性可以用 `required: true` 标注必填；
> 2. 任何显式的 `type: 'object'` 节点——无论嵌套在参数里还是作为 `output.schema` 的根——**必须显式写 `additionalProperties: true` 或 `false`**。不写会在 `defineTool()` 里直接报 `authorError`：`<路径>.additionalProperties must be explicitly true or false`（`schema.ts:367-369`）。嵌套对象的属性同样用 `required: true` 标注必填。
>
> 所以嵌套对象、数组、可空字段都能直接表达，**不需要**"扁平标量 + JSON 字符串"这种绕法——本系列示例仍保留一处 JSON 字符串写法，只是为了演示领域错误处理（见 3.5）。

### 2.3 校验边界：框架管格式，你管语义

`defineTool` 在执行前校验：类型、必填、字面量约束。**DSL 表达不了的仍要自己查**：非空字符串、正数、跨字段规则（如 `end > start`）、JSON.parse 的结果。

```ts
async execute(args) {
  if (!args.query.trim()) throw new Error('query 不能为空白')
  if (args.topK !== undefined && args.topK <= 0) throw new Error('topK 必须为正数')
  // ...
}
```

## 三、第 3 层：execute 的契约

工具执行函数有以下硬约束（前 8 条对应旧稿依据的 cookbook 规则，第 9 条是 0.4.0 `DefineToolOptions` 里新增的高级声明；逐条对照 `dsh-tools/src/contracts.ts` 与 `README.zh.md`）：

1. **参数已替你校验**：`args` 类型安全；DSL 之外的语义约束自己补；
2. **注册借用的是只读定义**：注册后不要改 schema、不要替换回调；想热替换工具，正确做法是释放它所属的 effect 再注册新工具；
3. **执行身份受保护**：调用 id、工具名、参数、令牌全程不可变，`args` 按只读输入对待；
4. **声明并返回唯一的规范 JSON 值**：`output.schema` 的根可以是对象、数组、标量或 `null`（显式 `type: 'object'` 节点必须带 `additionalProperties`）；执行器对成功的规范值做校验，违规抛 `ToolOutputError`，错误码 `INVALID_TOOL_OUTPUT`（`contracts.ts:443-449`）。成功结果的 `value` 只在执行期存在，**不写进持久事件**；持久化的是渲染后的 `content`、失败状态与可选 `meta`。**不要从函数体直接返回内容块**，更不要逼调用方从自然语言里抠 id；
5. **异常与非法输出都变成失败结果**：基础设施故障才抛异常；模型参数由 `defineTool` 在执行前校验，违规输入在进入 `execute` 之前就变成普通错误结果（`ToolArgsError`），不需要你在 `execute` 里重复校验类型；**业务上「不理想但成功」的结果要写进规范值**（如进程非零退出码），由渲染层解释状态；
6. **遵守 `exec.signal`**：它是调用方拥有的协作式取消信号；调用主体前的取消归 `ABORTED_BEFORE_DISPATCH`，主体开始后取消只能把成功改写成 `ABORTED`（或抛出带 `AbortError` name 的错误）。取消不硬杀同进程代码，`execute` 必须自己观测信号并在结束后让所拥有的工作停稳。`fetch`、`fs` 读写等 Node API 都传下去；
7. **`output.presentationMeta(args, value)` 派生可回放的展示数据**：它只接受同步纯函数（不能抛），返回值经校验冻结后成为结果的 `meta`，持久化在 `tool/result` 或 `tool/ptc-dispatch` 上；`presentResult(args, result)` 从 `result.meta` 读它，回放时无需保留规范值；
8. **给本轮追加模型可见内容有两条受控路**：需要“下次请求可见、但不是唤醒”时用 `exec.agent.inject(userMessage)`——空闲 agent 不会被吵醒，运行中的 driver 在最近的后续 step 边界领取（`dsh-agent/src/runtime-types.ts:299-314`）；若上下文只属于本次工具结果，直接 `exec.deferContext(userMessage)`，loop 会在这次 `tool/result` 之后追加（`ToolRunContext.deferContext`）。两条都要防备目标已销毁；想让本次成功结果终止当前回合，用 `exec.concludeTurn()`，它不是发送消息的通道；
9. **可选的高级声明**：`isConcurrencySafe(args)` 只对返回 `true` 的调用开放与兄弟调用重叠执行（必须无父级共享状态写、或共享状态可并发）；`host: 'bound' | 'explicit' | 'independent'` 声明工具与执行主机的关系，缺省只在本地主机运行，定向到其它主机的调用会在策略前以 `HOST_UNSUPPORTED` 失败。

### 3.1 signal 传导示例

```ts
async execute(args, exec) {
  const resp = await fetch(args.url, { signal: exec.signal })
  const text = await resp.text()
  // 读大文件同理：readFile(path, { signal: exec.signal })
  return { status: resp.status, body: text.slice(0, 20000) }
}
```

用户点「取消」→ signal 触发 → 你的 fetch 中断 → 工具以取消结束。不接 signal 的后果：调用栈挂着，UI 转圈，会话卡死。

### 3.2 规范值 vs 自然语言（最容易犯的错）

```ts
// ❌ 把 id 藏进人类文案，调用方只能正则解析
async execute() { return '已启动后台任务 bash-1，用 job_kill bash-1 停止' }

// ✅ 结构化句柄，人类文案交给 render
async execute() { return { kind: 'background', jobId: 'bash-1' } }
```

在选中 **PTC 根注册表**（`dsh-tool-registry-ptc`）的表层里，模型写的是 `const r = await tools.start_job(...)` 这样的程序，拿到的必须是 `r.jobId`。**输出 schema 按程序化接口设计**，人类解释全部留给 render。注意：这里说的是宿主的根注册表选择，**不是工具定义里的 `mode` 字段**——0.4.0 已没有那个字段（见 3.4）。

### 3.3 错误处理的三层分类

| 类别 | 例子 | 处理 |
|------|------|------|
| 基础设施故障 | 网络断了、文件不存在、DB 连不上 | 抛异常 → `isError` |
| 领域结果（不理想但成功） | 退出码 1、检索无结果、下载 404 | 写进规范值（`{ ok: false, reason: 'no_results' }`） |
| 参数语义错误 | query 空白、topK ≤ 0 | 抛异常（带清晰 message） |

错误信息是写给模型看的：`throw new Error('topK 必须为正整数，收到 -3')` 比 `throw new Error('bad input')` 的自我修复率高一个量级。

### 3.4 容易被误以为“配了就生效”的字段，以及已移除的 `mode`

最容易让人以为"我配了它就会工作"的是下面两个；第三个是旧稿的过时点：

| 字段 | 真实语义（0.4.0） | 你要做什么 |
|------|----------|------------|
| `timeoutMs` | **仅作协作式超时预算声明**，注册表从不强制截止时间；`defineTool` 只校验它是正有限数。要强制执行，必须挂 `@deepseek-ai/dsh-tool-call-timeout-policy`（一个 `tools/execute` 包装层） | 长任务自己实现超时，并接 `exec.signal`；声明了 `timeoutMs` 就默认承诺你的实现会观测 signal 并在取消后停稳 |
| `deferLoading: true` | 请求**延迟加载工具定义**；`defineTool`、注册表模式投影与系统提示组装都会保留这个标记，它**不**意味着存在 `tool-addition` 记录（提供方执行语义另有已知限制，见 `dsh-tools/README.zh.md` 与 `dsh-llm/README.zh.md`） | 工具很多、提示词吃不消时才用 |
| ~~`mode: 'ptc'`~~（工具字段） | **0.4.0 已移除**：`ToolsService` 的 Config 把 `mode` 声明成 `z.never()`（`Removed. Mount a native or PTC root tool registry instead.`），升级指南明确“该服务拒绝 `mode` 字段”。原生还是程序化由**宿主/预设挂载的根注册表**决定：`dsh-base` 默认启用 `dsh-tool-registry-native`，把 `dsh-tool-registry-ptc` 置为 `disabled: true`。同一个作用域只允许一个根注册表 | 不要在任何 `defineTool({...})` 或 `dsh-tools` 行配置里写 `mode`。要整体切到 PTC：在预设/宿主里启用 `tool-registry-ptc`、禁用 `tool-registry-native`（两者不要同时作为同一作用域的根）；PTC 根需要 `ptcRuntime`（agent 运行程序还需要 `workingDirectory`）。只让某个工具在程序里可调用会由 PTC 根自动生成 SDK，无需改工具 |

关于 PTC 根，还有三条来自 `dsh-tools/README.zh.md` 的边界：`ctx.tools.get()` / `getAll()` 按查看方作用域返回选中根的条目——原生根下是每个可见工具，**PTC 根下只有 `run_code`**；`getRegistration(name, scope?)` 不受此限，可读到 PTC 程序绑定里的注册定义，是替换工具执行逻辑的插件该用的方法；`ctx.tools.execute()` 只跑模型直接调用，命名一个只在程序内绑定的工具会在策略前以 `UNKNOWN_TOOL` 失败。根选择/卸载会发出 `tools/change`。

调用失败时的结构化错误码也值得记住（它们让"调用失败但轮次继续"成为可能；见 `dsh-tools/src/error-codes.ts`、`contracts.ts`、`README.zh.md`）：

| 错误码 | 触发 |
|--------|------|
| `UNKNOWN_TOOL` | 工具名不存在、该步骤未向此 Agent 提供该工具，或调用时注册表已不再提供准备阶段捕获的定义；未知工具与工具主体抛出的普通异常都归一成结构化错误，因此调用失败而轮次继续 |
| `ABORTED_BEFORE_DISPATCH` | 工具主体开始前被取消 |
| `ABORTED` | 主体开始后取消；只能把成功结果改写成取消，不会把已产生的失败改写成取消 |
| `TOOL_TIMEOUT` | 包装层超时（拒绝、其它包装层失败、工具失败、后置策略失败等各有更具体的结果码，超时只在结果是超时的时候归到这里） |
| `INVALID_TOOL_OUTPUT` | 成功返回值（或 post-execute 替换后的值）不满足 `output.schema` |
| `INVALID_TOOL_COMPOSITION` | 同一作用域以同一名称提供两个不同定义、引入的注册表带来冲突，或根注册表反向读取 `ctx.tools` 造成循环 |
| `TOOL_REGISTRY_UNAVAILABLE` | 作用域没有可用的根注册表（或根已卸载尚未替换）；`get/getAll/execute` 抛这个 |
| `HOST_UNSUPPORTED` | 调用被定向到非本地主机，但工具没有声明 `host: 'bound'`；在策略运行前失败，不回退本地 |

## 四、第 4、5 层：输出契约与渲染

`execute` 返回规范值 → 注册表校验/冻结 → `render(args, value)` 转成模型可读的内容块：

```ts
output: {
  schema: {
    type: 'object',
    additionalProperties: false,      // 0.4.0：对象节点必须显式声明
    properties: {
      hits: {
        type: 'array',
        required: true,
        items: {
          type: 'object',
          additionalProperties: false,
          properties: {
            title: { type: 'string', required: true },
            titleNote: { type: 'string' },
            snippet: { type: 'string', required: true },
            score: { type: 'number', required: true },
          },
        },
      },
      total: { type: 'number', required: true },
      truncated: { type: 'boolean', required: true },
    },
  },
  render: (_args, value) => [{
    type: 'text',
    text: value.hits.map(h => `[${h.score.toFixed(2)}] ${h.title}: ${h.snippet}`).join('\n'),
  }],
}
```

要点：

- **schema 的根**可以是对象/数组/标量/null；显式对象节点要带 `additionalProperties`，对象属性用 `required: true` 表达必填，类型由 `InferValue` 推导给 `render` 的 `value`（上面这段里 `h.score` 是 `number`，旧稿不写 `items` schema 时只是 `any`/`JsonValue`）；
- 执行器对成功规范值（以及 post-execute 替换后的值）按 schema 校验，不合法以 `INVALID_TOOL_OUTPUT` 失败；校验/快照/冻结之后才交给 `render`；
- render 是**纯函数**：同样的 `(args, value)` 永远产出同样内容块（回放依赖这一点），且不能依赖 `this`、`exec` 或外部可变状态；
- 人类可读性与机器可读性分离：模型看 render 的文本，程序看 schema 的值。`render` 也不应把 UI 专用格式（终端代码块、相对化路径）混进模型结果。

## 五、UI 呈现：presentCall / presentResult 与 Web 卡片的真相

工具可用两个纯展示方法声明呈现意图，**给 Host 本地消费方**映射成视图。签名以 0.4.0 的 `DefineToolOptions`（`schema.ts`）与 `presentation.ts` 类型为准：

- `presentCall?(args): ToolCallView | undefined` — 待执行状态（参数预览）；`ToolCallView = GenericCallView | TerminalCallView | DiffCallView`。检索类工具**没有独立的“search 调用视图”**，应返回 `card: 'generic'` 加 `kind: 'search'`。
- `presentResult?(args, result: ToolResult): ToolResultView | undefined` — 完成状态；`result = { content, isError, meta? }`，其中 `meta` 是 `output.presentationMeta` 产出的持久化载荷。`ToolResultView = GenericResultView | TerminalResultView | DiffResultView | SearchResultView | ReadResultView | WebResultView`。

卡片类型与可用阶段（旧稿把 `search` 写成待执行/已完成两态，已修正）：

| 卡片 | 可用于 | 形态 | 典型使用者 |
|------|------|------|------------|
| `generic` | 待执行 & 已完成 | 默认卡片：`title`、可选 `kind` 图标、`rawInput`、`content`、`locations`（文件跳转） | 大多数工具 |
| `terminal` | 待执行 & 已完成 | shell 命令 + 捕获输出、退出码、信号 | bash / pwsh 类 |
| `diff` | 待执行 & 已完成 | 文件创建/修改的行内 diff | write/edit 类 |
| `read` | 仅已完成 | 带行号、语法高亮的代码窗口 | 读文件类 |
| `search` | 仅已完成 | `shape: 'matches'`（按文件分组的匹配行，`files`）或 `shape: 'paths'`（路径列表），带 `truncated`/`total` 等字段 | grep / glob 类 |
| `web` | 仅已完成 | 网页搜索/抓取结果 | web_search / web_fetch 类 |

三条硬规则：

1. **纯函数**：实时流与会话回放都会运行——不做 IO、不读会话状态、不碰时钟随机数；diff 一律从参数派生；
2. **UI 格式隔离**：终端代码块、相对化路径等 UI 专用格式不许混进模型结果；
3. **软校验兜底**：`defineTool` 的文档说明“Replay-only presenters validate softly and fall back to generic rendering for obsolete logged arguments”——历史日志里的旧参数损坏时回退通用卡片，**展示不能弄崩回放**；新代码仍应把 `presentCall`/`presentResult` 写对，别依赖回退。

另外，两个 presenter 的“软校验”说的是回放兼容，`output.presentationMeta` 不是同样的宽松路径：它也是同步纯函数，返回的 JSON 会被校验、快照、冻结后持久化，做危险计算或抛错会破坏这次结果的投影。把它当“从规范值到卡片数据的纯映射”，不要做 IO。

### 5.1 必须纠正的一个误解：Web UI 不消费 `present*`

`dsh-tools` README 的原话是：

> 工具可以为 **Host 本地消费方**保留纯函数 `presentCall()` 与 `presentResult()` 方法。**内置 Web Client 不消费这些值**，而是通过 `tool.call.toolview` 选择 renderer，并从**原始调用参数、结果内容、失败状态与持久 metadata** 派生 card props。

所以三端各看各的：

| 消费方 | 拿什么渲染 | 你要做什么 |
|--------|-----------|------------|
| 内置 Web 客户端 | 客户端 renderer（`tool.call.toolview`）+ 原始参数 + 内容 + 失败状态 + **持久 metadata** | 写 client 侧 renderer（第 015 篇）；**想让卡片拿到额外字段，用 `output.presentationMeta` 派生 metadata** |
| 桌面壳 / CLI / 第三方宿主 | `presentCall` / `presentResult` 的 `card` 意图 | 写这两个纯函数 |
| 模型 | `render()` 产出的内容块 | 写 `render`（第 4 层） |

也就是说：**`presentResult` 写错不会让 Web UI 变丑，因为它根本不看**。反过来，`output.presentationMeta` 的结果会被快照进结果事件的 metadata，这才是"给 Web 卡片喂数据"的正道。

```ts
// 0.4.0 合法形状：presentCall 返回通用调用视图（检索没有专属的 call view），
// presentResult 第二参是 ToolResult，额外数据从 result.meta 读。
presentCall: (args) => ({
  card: 'generic',
  title: `检索：${args.query}`,
  kind: 'search',
  rawInput: args.query,
}),
presentResult: (_args, result) => {
  const meta = result.meta as { total: number; truncated: boolean; titles: string[] } | undefined
  if (!meta) return undefined
  return {
    card: 'generic',
    title: `检索到 ${meta.total} 条${meta.truncated ? '（已截断）' : ''}`,
    content: [{ type: 'text', text: meta.titles.join('\n') }],
  }
},

output: {
  schema: {
    type: 'object',
    additionalProperties: false,
    properties: {
      titles: { type: 'array', required: true, items: { type: 'string' } },
      total: { type: 'number', required: true },
      truncated: { type: 'boolean', required: true },
    },
  },
  render: (_args, value) => [{ type: 'text', text: value.titles.join('\n') }],
  // ← 把结果期事实变成可持久化 meta：presentResult 从 result.meta 读它，Web renderer 也拿它派生 props
  presentationMeta: (_args, value) => ({ total: value.total, truncated: value.truncated, titles: value.titles }),
}
```

如果确实想用 `search` 结果卡，返回的形状是 `{ card: 'search', shape: 'matches' | 'paths', files | paths, truncated, total, title? }`（`presentation.ts:201-267`），不是 `{card:'search', query, hits}`——旧稿那个形状在 0.4.0 的 `ToolResultView` 里不存在，TypeScript 会直接报错。

## 六、PTC（Programmatic Tool Calling）：由根注册表选择，不是工具开关

0.3 起工具级 `mode` 被移除，0.4.0 的 `ToolsService` 明确拒绝 `mode`。程序化调用与原生调用是**宿主/预设为作用域选择一个根注册表**的结果（`upgrade-guide/v0.3.0-rc.4/tool-registry-selector/guide.zh.md`）：

- `dsh-base` 默认挂载 `@deepseek-ai/dsh-tools` + `@deepseek-ai/dsh-tool-registry-native`（启用）+ `@deepseek-ai/dsh-tool-registry-ptc`（`disabled: true`）；
- 切到 PTC：把 `tool-registry-ptc` 行的 `disabled` 改为 `false`，把 `tool-registry-native` 关掉（同一作用域只允许一个根；不要再插入第二个根注册表）。PTC 根向模型提供的原生入口只有 `run_code`，并把该作用域可见的工具绑定为生成 SDK 里的 `tools.<工具名>`，因此工具仍按 005 的同一份 `ToolDefinition` 注册，不需要任何额外集成；
- PTC 根需要 `ptcRuntime`（agent 运行程序还需要 `workingDirectory`）；基础组合包通过 `dsh-ptc-runtime-node` 与 `dsh-working-directory` 提供。0.4.0 的 Node PTC 运行时始终使用严格模式 `scoped-repl` 求值器（`retainsState: true`），`executionMode`、`scriptPersistence`、`replScoped` 这些配置键已移除；跨调用状态保留取决于 `PtcRunRequest` 是否传入 `stateOwner`（`run_code` 的常规策略调用会传 Agent）——详见 `upgrade-guide/v0.4.0-alpha.2/ptc-remove-execution-mode/guide.zh.md`。

```ts
// 模型在 PTC 程序里写的代码
const results = await tools.kb_search({ query: '发布流程', topK: 3 })
const titles = results.hits.map(h => h.title)
```

- 参数与返回类型由同一组 schema 派生（SDK 生成器读取 `ToolDefinition` 的名称、描述、`parameters` 与 `output.schema`）——所以把输出写成精确的对象/数组类型，在 PTC 里就是给程序的类型提示；
- 程序内调用重新进入正常执行流水线：成功 = 策略处理后的最终规范值；失败会在程序里以错误暴露。`dsh-tools/README.zh.md` 记录的模型可见形态是：程序只返回打印行与呈现后的返回值，失败时为 `Error: code run failed (<kind>): <message>`（再附已捕获输出）；内部结构化错误详情只留在日志。旧稿提到的 `ToolArgsMap` / `ToolOutputMap` 与“程序只能看到名称与可读消息”的精确类型名本次没有在 0.4.0 源码中核对，按**未核实**处理，写插件时以 `defineTool` 的 schema 为准。

三条设计推论：

1. 输出 schema 按程序化接口设计（字段稳定、类型精确）；
2. 直接返回句柄与字段，别让程序解析文本；
3. 中间值只在执行期存在，工具自己要如实声明采集边界。

## 七、完整示例：生产级 read_document 风格工具

把五层契约组装成一个读文档工具（对标社区 `taxueseek/dsh-files` 的 `read_document` 与 `beancookie/dsh-plugin-anydoc` 的核心行为，此处仅演示本地纯文本读取）：

```ts
import { readFile } from 'node:fs/promises'
import { defineTool } from '@deepseek-ai/dsh-tools'

export const name = 'tool-read-document'
export const inject = ['tools']

const MAX_CHARS = 20000

export function apply(ctx: Context) {
  ctx.tools.register(defineTool({
    name: 'read_document',
    description:
      '读取本地文本文件（.md/.txt/.json/.csv 等），返回带行号的内容。'
      + '适用：查看文档、配置、日志。二进制文件请先用转换工具。',
    parameters: {
      path: { type: 'string', required: true, description: '文件路径（绝对或相对工作区）' },
      offset: { type: 'number', description: '起始行号，从 1 开始，默认 1' },
      limit: { type: 'number', description: '最多读取行数，默认 500' },
    },
    output: {
      schema: {
        type: 'object',
        additionalProperties: false,
        properties: {
          path: { type: 'string', required: true },
          totalLines: { type: 'number', required: true },
          truncated: { type: 'boolean', required: true },
          content: { type: 'string', required: true },
        },
      },
      render: (_args, value) => [{
        type: 'text',
        text: `${value.path}（共 ${value.totalLines} 行${value.truncated ? '，已截断' : ''}）\n${value.content}`,
      }],
    },
    async execute(args, exec) {
      if (args.limit !== undefined && (!Number.isInteger(args.limit) || args.limit <= 0)) {
        throw new Error(`limit 必须是正整数，收到 ${args.limit}`)
      }
      if (args.offset !== undefined && (!Number.isInteger(args.offset) || args.offset < 1)) {
        throw new Error(`offset 必须是从 1 开始的正整数，收到 ${args.offset}`)
      }
      const raw = await readFile(args.path, { encoding: 'utf8', signal: exec.signal })
      const lines = raw.split('\n')
      const offset = Math.max(1, args.offset ?? 1)
      const limit = args.limit ?? 500
      const slice = lines.slice(offset - 1, offset - 1 + limit)
      let content = slice
        .map((line, i) => `${String(offset + i).padStart(5)}│ ${line}`)
        .join('\n')
      const truncated = content.length > MAX_CHARS
      if (truncated) content = content.slice(0, MAX_CHARS)
      return { path: args.path, totalLines: lines.length, truncated, content }
    },
  }))
}
```

对照检查：description 有场景与边界 ✅；参数扁平 ✅；signal 传导 ✅；规范值是对象（程序友好）✅；render 纯文本可回放 ✅；截断信息进 schema 而不只是文案 ✅。

## 八、常见坑速查

| 坑 | 后果 | 对策 |
|----|------|------|
| execute 直接返回内容块数组 | 破坏 schema 契约，PTC 模式拿不到结构化值 | 返回规范值，render 转内容块 |
| 不接 `exec.signal` | 取消无效、会话卡死 | 所有 IO 传 signal |
| 领域错误也抛异常 | 模型把「正常但空」当成故障 | 领域结果进规范值 |
| description 写实现细节 | 模型误用/不用 | 写场景与边界 |
| 注册后改 schema | 行为不确定 | 释放 effect 后重新注册 |
| render 里读时钟/随机数 | 回放不一致 | 纯函数；会变的数据走 presentationMeta |
| 指望 `timeoutMs` 生效 | 工具永不超时 | 它是声明；挂 timeout-policy 包装层 |
| 以为 `presentResult` 能改 Web 卡片 | UI 没变化 | Web 走 client renderer + `output.presentationMeta` |
| 把 `mode: 'ptc'` 当工具开关随手开 | 0.4.0 的 `dsh-tools` Config 拒绝 `mode`（`z.never()`），`defineTool` 也没有该字段 | 改由宿主/预设切换 `tool-registry-native` / `tool-registry-ptc` 根注册表，PTC 根要有 `ptcRuntime` |
| `output.schema` 的对象不写 `additionalProperties` | `defineTool` 直接抛 `additionalProperties must be explicitly true or false` | 每个显式对象节点补 `additionalProperties: true/false`；必填属性写 `required: true` |
| `presentResult(args, value)` 继续用规范值 | 拿不到 `value.hits`（第二参是 `ToolResult`） | 签名改 `(args, result)`，从 `result.meta` 读 `presentationMeta` 的产物；`result.content`、`result.isError` 也可用 |
| 只 `inject: ['tools']` 却不在组合里保留根注册表 | 注册成功但模型看不到工具；`get/getAll/execute` 抛 `TOOL_REGISTRY_UNAVAILABLE` | 保留 `dsh-tools` + 一个启用的根注册表（base 默认是 `dsh-tool-registry-native`） |
| 在 `tools/pre-execute` 里改 `exec.arguments` | 参数已被快照冻结，且设计上不允许改写（日志/呈现要与实际运行一致） | 用权限门禁（allow/deny/ask/cancel）；要改输入应在注册定义或调用前完成 |

## 九、练习

1. 把 `greet` 改造成生产级：加 `language` 参数（用 `enum` 限定 en/zh），返回对象用 `additionalProperties: false` 的 `output.schema`；领域错误（空名字）走规范值 `{ ok: false, reason }`，并加一个 `card: 'generic'` 的 `presentCall`/`presentResult`；
2. 给第 002 篇的定时器插件注册一个 `heartbeat_status` 工具，返回 `{ alive: boolean, lastBeatAt: string | null }`（schema 用 `oneOf: [{type:'string'}, {type:'null'}]` 或 `json`）——思考 `lastBeatAt` 是「结果期事实」时该直接进 schema 还是交给 `presentationMeta`（提示：`presentationMeta` 的产物只进 `meta`，不会进规范值）；
3. 在宿主或预设里启用 `tool-registry-ptc`、禁用 `tool-registry-native`，确认模型工具表只剩 `run_code`，再在程序里调用自己的工具并验证返回的规范值类型；随后改回，确认 `ctx.tools.get()` 又能列出各工具。**本练习会改组合配置，请只在测试 profile 里做**；
4. 故意删掉 `output.render` 或一个对象节点的 `additionalProperties`，观察 `register` 抛出的错误（应分别为 `must declare output { schema, render, presentationMeta? }` 与 `additionalProperties must be explicitly true or false`）；
5. 故意注册两个同名但不同定义的 `greet`，观察 `INVALID_TOOL_COMPOSITION`，并想清楚它与“PTC 根里只有 `run_code` 可见”这一现象的关系。

## 小结

- 五层契约：身份 → 参数 → 执行 → 规范值 → 渲染，另有 presentCall/presentResult（Host 本地消费方）与客户端 renderer（Web）两条呈现路径；
- description 是模型的说明书；参数优先扁平；语义校验自己补；DSL 支持 `integer/null/array/object/json/oneOf` 等完整集合；**`parameters` 必填，显式对象节点必须写 `additionalProperties`**，嵌套属性用 `required: true`；
- execute 契约核心：只读定义、规范值、领域结果进规范值、遵守 signal；0.4.0 额外有 `isConcurrencySafe`、`host`、`projectContent`/`finalizeContent` 与 `exec.deferContext`/`exec.concludeTurn`；
- `timeoutMs` 只声明不执行（靠 `dsh-tool-call-timeout-policy` 包装层），`deferLoading` 不等于 tool-addition；
- 工具没有 `mode` 字段：`dsh-tools` 拒绝它；原生/PTC 由宿主或预设选择 `dsh-tool-registry-native` / `dsh-tool-registry-ptc` 根注册表决定；
- **Web UI 不消费 `presentCall`/`presentResult`**；给卡片喂数据用 `output.presentationMeta`（结果落到 `result.meta`），卡片本身由 client 侧 renderer 决定；`presentResult` 的第二参是 `ToolResult` 而不是规范值；
- PTC 根下程序化接口由可见工具自动生成：输出 schema 就是调用契约；
- 下一篇进入实战一：用全部契约写一个真正可用的本地知识库插件。

---

**系列导航**：[001 系列导读](/posts/tech/ai/agent/deepseek-harness-dev-001/) · [上一篇：004 生命周期](/posts/tech/ai/agent/deepseek-harness-dev-004/) · [下一篇：006 实战知识库插件](/posts/tech/ai/agent/deepseek-harness-dev-006/) · [原理篇参考：013 工具调用链路](/posts/tech/ai/agent/deepseek-harness-dev-013/)
