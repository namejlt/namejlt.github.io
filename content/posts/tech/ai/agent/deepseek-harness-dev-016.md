---
title: "AI Agent-deepseek-harness插件开发016 原理篇⑥：插件开发全流程实战手册"
date: 2026-10-20T10:38:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/AI/Agent"]
tags: ["AI", "Agent", "DeepSeek Harness", "插件开发", "dsh", "调试", "测试", "发布"]
---

## 概述

前面十五篇把原理讲完了，这一篇只讲**动作**：从空目录到能被别人 `dsh plugin add` 的包，中间每一步该敲什么、该看什么、失败时先查什么。它把 002（环境）、010（打包）、013（主循环）与 014/015（加载/双端）合成一条可执行清单。

目标不是背命令，而是：**任何一段代码，你都能说清它失败时会以什么形态出现，以及怎么用当前安装版去核实。**

> **版本基线**：以本机 `@deepseek-ai/dsh@0.4.0-rc.2` 安装文档与源码核对，日期 **2026-12-29**。本机没有运行这些安装、构建或测试命令；示例按 0.4.0-rc.2 接口编写，代码类示例仍需在独立插件工程中编译验证。`@deepseek-ai/dsh-agent-loop-testkit`、`@deepseek-ai/dsh-tool-testkit`、Client test runtime 不在本机安装树中，不能假设它们的当前 API。

## 一、先做决策：你要写哪一种插件

```
要影响模型行为？ ──是──▶ Host 工具插件（defineTool + ctx.tools.register + 根注册表）
      │否
      ├─ 要响应/拦截某类事件？ ──▶ Host 事件插件（ctx.on / pre-execute / guard）
      ├─ 要给别的插件提供能力？ ──▶ Host 服务插件（Service 子类 + isolate/provide）
      ├─ 要在 Web UI 里出现？ ──▶ 双面包（dsh.client + lib/client.js + Host half）
      └─ 只是改默认值/开关？ ──▶ 不写插件，写 profile patch
```

最后一行最重要：**能靠 profile patch 解决的，不要为了改一个默认值写插件**。patch 可被用户覆盖、可以热重载，也不引入新的 Host 代码。只有需要新行为、新工具、新 UI、新服务时才写代码。

先决定“模型看得到什么、用户在哪里用、状态由谁持久化”。不要把模型工具、Web 卡片和宿主服务都塞进一个无边界模块。

## 二、脚手架：最小可用 Host 包

### 2.1 目录

```
dsh-kb-lite/
├── package.json
├── tsconfig.json
├── cordis.patch.yml        # bundle 贡献的层，安装后被 profile 引用
├── src/
│   ├── index.ts            # Host 入口：apply + tools
│   └── client.js           # 仅双面包需要；通常由 Client 构建链生成到 lib
├── test/
│   └── judge.test.mjs      # 纯函数测试示例
└── lib/                    # 构建产物（发布包包含）
```

只做 Host 且用原生 ESM 的包可以不构建，`exports['.']` 直接指向 `index.js`；这比为了“看起来工程化”引入一整套构建工具简单。用 TypeScript 的包则必须让 `exports`/`main` 指向构建后的 JS，不能把运行入口指向 `.ts`。

### 2.2 package.json（TypeScript Host 包示例）

```json
{
  "name": "dsh-kb-lite",
  "version": "0.1.0",
  "type": "module",
  "exports": {
    ".": { "types": "./lib/types/index.d.ts", "default": "./lib/index.js" },
    "./package.json": "./package.json"
  },
  "main": "lib/index.js",
  "types": "lib/types/index.d.ts",
  "files": ["lib", "cordis.patch.yml"],
  "scripts": {
    "build": "你的构建命令，例如 tsdown/esbuild/tsc 输出 lib/index.js",
    "prepublishOnly": "pnpm build"
  },
  "peerDependencies": {
    "@deepseek-ai/cordis": "~4.3.0",
    "@deepseek-ai/dsh-tools": "0.4.0-rc.2",
    "@deepseek-ai/schemastery": "~3.21.0"
  },
  "devDependencies": {
    "@deepseek-ai/cordis": "~4.3.0",
    "@deepseek-ai/dsh-tools": "0.4.0-rc.2",
    "@deepseek-ai/schemastery": "~3.21.0"
  },
  "engines": { "dsh": "^0.4.0-rc.2" },
  "dsh": {
    "manifestVersion": 1,
    "bundle": { "patch": "./cordis.patch.yml" }
  }
}
```

关键取舍：

1. **运行时宿主提供的包放 `peerDependencies` + `devDependencies`**：`@deepseek-ai/cordis`、`@deepseek-ai/dsh-tools` 等不要让每个插件再装一份独立 Cordis；peer 是契约，dev 是本地开发/类型检查。注意当前 DSH 版本的 peer 范围不是唯一门禁：有 `engines.dsh` 时只由它决定 DSH 兼容性。
2. **`engines.dsh` 用真实下界**：当前安装是 `0.4.0-rc.2`，写 `^0.4.0-rc.2`；旧示例的 `>=0.2.0 <0.3.0` 或 `workspace:` 都会在当前运行时被拒绝。
3. **`files` 只收运行所需内容**：`lib`、patch；若用 Client，还要包含编译后的 `client.js` 及其 chunk/资源；README、LICENSE、locale/icon 按发布/展示需要列出。
4. **没有提供测试套件的依赖**：不要照抄旧文章的 `@deepseek-ai/dsh-client-test-runtime` 或某个固定 testkit 版本；本机没有这些包，`package.json` 的类型/版本需要在目标 registry 另行核对。
5. `@deepseek-ai/schemastery` 是本机版本 `3.21.0`；若代码只用普通对象 Config 而不 import Schema，可不列。导入 `z` 时放 peer + dev。

### 2.3 patch：安装后才找得到包

```yaml
- insert:
    - id: kb-lite
      name: dsh-kb-lite
      config:
        storageDir: '~/.dsh/kb-lite'
        chunkSize: 500
```

`name` 用包名而不是源码路径，才能让安装后的 profile 通过 runtime resolution 找到入口；开发 overlay 才适合临时指向源码。按 `id` 覆盖已有行时，`config` 是整块替换，必须重述需要保留的键。

## 三、开发循环：三条路径，各有适用面

| 路径 | 命令/配置 | 适用 | 关键前提 |
|---|---|---|---|
| A. overlay 直指源码 | `dsh --profile dev --patch ./dev.yml`，`name` 指向 `.ts` 或绝对路径 | 快速迭代、尚未打包 | 运行环境能加载该 TS 入口；不是所有发行版都直接加载 `.ts` |
| B. 本地 link 进 profile | `dsh plugin --profile dev add ./dsh-kb-lite` | 验证用户安装后的形态 | 先构建；改动的是 profile 依赖/解析表 |
| C. registry / git | `dsh plugin --profile dev add dsh-kb-lite@0.1.0` 或 Git spec | 发布前最终验收 | 走包管理器、兼容性检查、可能的构建授权 |

推荐节奏：**A 写逻辑 → B 验真实安装态 → C 验发布态**。不要在同一轮同时改源码、更新安装包、改 profile patch 和改运行时配置，否则很难判断是哪层造成的结果。

### 3.1 HMR：配置监听不等于源码监听

当前 base 组合的 `hmr` 行是：

```yaml
- id: hmr
  disabled: !!js "!ctx.get('profileContext')"
  config:
    root: []          # 默认只保留显式配置监听
```

开发期在 profile patch 或 overlay 中覆盖：

```yaml
- id: hmr
  disabled: false
  config:
    root: ["/ABS/PATH/dsh-kb-lite/src"]
```

注意：

- `root` 写**它要监听的模块目录**，不要误以为是 profile 路径；可用绝对路径避开相对 base 的歧义。
- 监听选项默认 `debounce: 100ms`；配置文件事件默认 `awaitWriteFinish: true`（Chokidar 约 2 秒稳定窗口）。保存后等一下，但不要把这当万能延迟药；
- 即使 `root: []`，profile 配置监听/Plugin Manager 触发的重组仍会重载磁盘上已变化的已加载 profile 文件或 linked 目标；因此“没配 root 但改完某次操作后又生效”并不矛盾；
- Host 插件源码由 `dsh-hmr` 处理；Web Client 产物由 `dsh-client-hmr` 处理，需要 `pnpm run dev:web`、`--no-serve` 或共享构建预设的 rebuild watcher。没有 Client watcher 时，改 `src/client.ts` 不会自动生成新的 `lib/client.js`；
- 被替换的新 Host 或 Client 插件在旧实例停止后激活失败不会自动恢复旧代码；修好后要再触发重组/重建。源码监听失败也不等于整个 DSH 版本升级。

### 3.2 `--patch` 里路径的基准

- **绝对路径**：直接使用；
- **`./`、`../`**：按**该 patch 文件所在目录**解析成 file URL；
- **包名**：由启动器的 runtime resolution/profile 解析表处理，首先必须已经被 `dsh plugin add` 或组合包正确声明；
- **行内相对路径**：只在插入/名称等该 patch 层的路径解析规则下处理，不要依赖 cwd。

开发 overlay 用绝对路径能减少歧义；正式分发包用包名并确保它在 `files`/依赖里。

## 四、调试：先看配置树，再看生命周期

| 动作 | 命令/写法 | 回答什么 |
|---|---|---|
| 看最终配置 | `dsh --profile dev --dump-config` | 我的 patch 有没有进树？谁覆盖了谁？ |
| 看配置 Schema | `dsh --profile dev --dump-config-schema` | 当前 entry/patch 的 JSON Schema、字段类型；注意会导入插件模块，只对可信 profile 执行 |
| 看 profile 应用帮助 | `dsh --profile dev --help` | 该 profile 的 app plugin 暴露了哪些 inner flag？ |
| 看启动日志/诊断 | 终端 stderr/stdout、插件页的同步错误 | 是 import、Config、apply、required 还是 wait service？ |
| 看真实 Session 事件 | `ctx.on('session/event', (session, event) => console.dir({ session: session.id, event }, { depth: 5 }))` | 持久事件的真实载荷与顺序（参数是 `(session, event)`） |
| 看单工具执行 | 真实模型调用或受控 fixture，观察 `tools/result` | 参数快照、规范化值、`error.info`、`meta` 与 render 是否符合 |
| 看工具投影 | `ctx.tools.getAll(agent)`，按需 `projectToolSchema(def, false)` | 当前 scope 下到底有哪些定义（没有 `ctx.tools.schemas()`） |
| 查资源泄漏 | HMR 连改 5 次，观察日志/定时器/端口与 disposer | effect 是否接管了资源？ |

`--dump-config` 的输出是可加载 YAML，带源文件注释和 `!!js` 原样表达式；但字节稳定性没有承诺，不宜用脚本做跨版本自动断言。`--dump-config-schema` 也不是“安全静态扫描”：app-boot 会导入组合树里的插件来读取 Config，故只对信任的 profile 运行。

### 4.1 三种“改了没反应”

| 症状 | 第一检查 | 第二检查 |
|---|---|---|
| 插件不跑，也没有明显报错 | 所需服务是否都提供（PENDING） | 行是否被 `disabled`/不兼容/更高层 patch 覆盖 |
| 改了源码无变化 | 改的到底是入口/源码还是构建产物？ | Host `hmr.root`、Profile 重组是否触发、Client watcher 是否在跑；2 秒稳定窗口是否已过 |
| 改了 Config 行为不变 | 字段是否 volatile，消费方是否每次读当前值 | 是否 profiler/config 整块替换把字段冲掉；是否读的是构建前/另一副本 |

### 4.2 错误的第一现场

- `ValidationError` 的 `invalid config:` 是 Cordis/Standard Schema 校验问题，通常是 patch 值/类型错，不是工具运行时错误；
- `PENDING` 不是失败：它是在等 `inject` 的服务。只看到“没输出”时先查缺失提供方，不要靠 `await` 硬猜完成；
- required 启动失败会拆应用并非零退出；普通 optional 条目失败可能只警告并保留其他插件；
- `await ctx.plugin(plugin, config)` 的 Promise 在配置/启动失败时 reject，可能但依赖长期缺失时会一直处于等待；所以它不能替代“确认依赖齐全”的测试前置条件；
- `tools/result` 的 `result.error?.info?.code` 才是路由器能识别的结构化错误；自然语言里写 `FAILED` 不会产生这个字段。

## 五、测试：纯逻辑先测，真 profile 再验

### 5.1 单元测试：不启动 DSH

把规则写成纯函数，例如把 `judge()` 放在不会在测试导入时注册插件的模块中；构建后导入 JS：

```ts
// 示例文件：test/judge.test.mjs（需先构建出 lib/index.js 并导出 judge）
import test from 'node:test'
import assert from 'node:assert/strict'
import { judge } from '../lib/index.js'

test('硬红线不能被白名单绕过', () => {
  assert.equal(judge('rm -rf /tmp/example', ['rm']).action, 'block')
})

test('带 lease 的 force-with-lease 不按 --force 处理', () => {
  assert.notEqual(judge('git push --force-with-lease').action, 'block')
})

test('正常只读命令允许', () => {
  assert.equal(judge('git status').action, 'allow')
})
```

命令：

```sh
pnpm build
node --test test/*.test.mjs
```

如果直接用 TypeScript，必须另外准备类型剥离/转译工具；不要把“换一个 Node 版本或加一个 flag”当作无需验证的万能替代。

### 5.2 组装测试：真实依赖或明确替身

组装层验证：

- `Config` 的合法/非法值是否在正确阶段失败；
- `apply` 注册的工具、服务、事件是否可查；
- `inject` 是否完整，缺失依赖是否保持等待而不是误启动；
- `tools/result` / `post-execute` 的契约是否按预期变化。

当前 `ctx.plugin()` 返回 `Fiber & PromiseLike<Fiber>`，`await` 等激活/失败；但若插件声明 `inject: ['tools']`，单独 `new Context()` 没有工具服务时会 PENDING。必须提供真实的 `dsh-tools` + 根注册表 + `systemPrompt`，或者为它们提供明确的测试替身。本机没有随包提供 `dsh-agent-loop-testkit`，因此这里不写未经核对的 testkit API；引入时另读 registry 版本与包内 README。

不要以“`ctx.plugin()` 返回了对象”作为成功；至少检查：

```ts
const definitions = ctx.tools.getAll(agent) // Agent scope
const byName = new Map(definitions.map((d) => [d.name, d]))
// 断言 byName.has('kb_search')、projectToolSchema(byName.get('kb_search'), false) 的形状
```

这段是装配断言示意，仍需要先挂载完整工具链。`ctx.tools.getAll()` 返回的是注册表定义；没有根注册表或 scope 不匹配时会抛 `TOOL_REGISTRY_UNAVAILABLE` 或查不到。

### 5.3 冒烟安装：真实 profile 的最后一道

```sh
export DSH_HOME="$(mktemp -d)"
dsh plugin --profile smoke add ./dsh-kb-lite-0.1.0.tgz
dsh --profile smoke --dump-config > smoke.dump.yml
dsh --profile smoke --help
# 然后用该 profile 的真实交互入口调一次 kb_search / kb_rebuild
```

这是 bash 风格的流程骨架，最后一步要按目标 profile 提供 Web/headless 入口；`--dump-config` 成功只证明组合可解析，不证明工具已激活。检查实际结果里的 `application`/`warnings`，再从新会话验证工具可见与调用结果。若无法调用真实模型，至少建立一个受控 harness 调 `ctx.tools.execute()` 并检查规范化结果与日志；不能把未执行的命令写成“已验证”。

## 六、打包与发布清单

```yaml
# cordis.patch.yml：以包名引用自己
- insert:
    - id: kb-lite
      name: dsh-kb-lite
      config:
        storageDir: '~/.dsh/kb-lite'
```

发布前逐条打勾：

- [ ] `package.json` 的 `dsh.bundle.patch` 指向 `files` 包含的 patch；
- [ ] `exports`/`main` 指向构建后的 `lib`；`pnpm build` 实际生成入口与声明；
- [ ] `engines.dsh` 是有效范围且下界匹配当前预发布版本（例如 `^0.4.0-rc.2`），不是 `workspace:`；
- [ ] Host 依赖用 peer + dev 双写；不要把 DSH 自带包打进重复实例；
- [ ] 双面包额外确认：`dsh.client.platform='web'`、`exports['./client']` 指向真实 `lib/client.js`、按需声明 `external`（仅基座外精确请求）、按需设置 `immediately`（只给共享提供方）；
- [ ] `files` 包含 Client chunk（如有）、locale、icon、detail；产物没有丢文件；
- [ ] 工具 `description` 写适用/不适用场景；参数 schema 与 `output.schema` 匹配；
- [ ] 所有 `setInterval`、watcher、子进程、监听器都在 `ctx.effect`/`ctx.on` 使用期之内；
- [ ] 密钥不进 patch、README 示例或日志；审计日志的模型可读内容单独脱敏；
- [ ] `dsh.bundle.platforms` 只在确实依赖平台时设置；不要把浏览器平台误填为 Node Host；
- [ ] git 分发锁 commit，并理解构建授权脚本在宿主环境运行；registry/tarball 更可控。

### 6.1 三条分发路径与兼容门禁

| 路径 | 用户命令 | 当前行为/代价 |
|---|---|---|
| npm registry | `dsh plugin --profile web add dsh-kb-lite` | 管理器先 inspect/版本门禁，使用当前 profile 的 registry 配置；发布入口需构建产物 |
| 本地目录 / tarball | `dsh plugin --profile web add ./dsh-kb-lite-0.1.0.tgz` | 本地验证；目录安装保存为 `link:`；目录编辑后构建不会自动变成发布包 |
| git | `dsh plugin --profile web add github:you/dsh-kb-lite#<full-sha>` | 需要可运行的 `prepare`/构建流程与 pnpm 构建批准；GitHub 探测默认 5s，自托管 HTTP(S) 探测默认 5s；已批准的脚本可能保留副作用 |

兼容性失败时看 `incompatible-version`：CLI 会给精确的 `allow-version <pkg@ver> --dsh-version <runtime> --accept-risk` 命令。豁免存在 profile 的 `compatibility.json`，只匹配精确包版本+运行时版本，升级不继承；授权只在下次组合生效。不要用修改安装目录或 `node_modules` 的做法绕过门禁。

## 七、坑表（按出现频率排）

| # | 坑 | 症状 | 解法/当前依据 |
|---|---|---|---|
| 1 | 以为 patch 会深合并 config | 其他配置“神秘消失” | `config` 整块替换，重述要保留的键 |
| 2 | 用了 `ctx.tools` 没 `inject` | `cannot get property "tools" without inject` | `export const inject = ['tools']`，还需挂载根注册表 |
| 3 | `session/event` 参数写成一个 | 把 Session 当 event | 签名 `(session, event)` |
| 4 | 以为 `presentResult` 能出 Web 卡片 | Web 无变化 | Web 走 `tool.call.toolview` 客户端 renderer |
| 5 | 改源码没生效 | 行为不变 | base HMR 是 `root: []`；配 root、触发重组或 Client watcher |
| 6 | 以为改 Config 一定重跑 apply | 有时生效有时不 | 只有 volatile 字段就地提交；普通字段重载/重置 |
| 7 | Config 导出普通对象 | Standard Schema 校验报错 | 导出 Schemastery `Config`；值错误会是 `ValidationError` |
| 8 | 空 patch 文件 | 启动失败 | 写 `[]` |
| 9 | 相对路径基准搞错 | 模块找不到 | 相对 patch 文件；开发用绝对路径，发布用包名 |
| 10 | 把 `timeoutMs` 当强制超时 | 工具不超时/仍挂住 | 只声明；靠 `dsh-tool-call-timeout-policy`，且工具要观察 signal |
| 11 | 领域错误直接 throw | 模型当成工具坏了 | 业务结果进规范值；基础设施故障才错误结果/抛 |
| 12 | 注册后修改 schema 或工具定义 | 行为不确定 | 释放 disposer 后重新注册；模型步骤会固定 ToolStep |
| 13 | `apply` 里做重活/长 await | 启动慢、易 FAILED、重载阻塞 | 移到 `execute`、投影或 `ctx.fiber.task()`/受管后台 |
| 14 | 模块顶层可变状态 | HMR/Agent 替换后幽灵实例 | 状态放 apply 闭包、Fiber 或 Agent scope/projection |
| 15 | 裸定时器/watcher | 卸载后仍跑 | `ctx.effect`/`ctx.on` 管所有权，异步清理要等待 |
| 16 | `pre-execute` 改 `exec.arguments` | 不生效或日志不一致 | 参数已冻结；改输入在步骤/投影层 |
| 17 | 在 guard 里 `await` 询问用户 | 类型/运行不通 | 异步审批在 `pre-execute` 返回 `ask`；guard 只同步拒绝 |
| 18 | Client 包没 build | 激活失败，报缺失 bundle | 构建 `lib/client.js`；开发时跑 watcher |
| 19 | `external` 写了基座已有模块 | 组合阶段拒绝 | 只列基座之外的精确请求；服务依赖别混进 manifest |
| 20 | `engines.dsh` 写 `workspace:^` 或旧版本线 | 当前版本被拒绝 | 写真实 SemVer，例如 `^0.4.0-rc.2` |
| 21 | 手动在 profile 目录 `pnpm add` | 绕开检查/锁/恢复，问题延后 | 用 `dsh plugin` 或插件页 |
| 22 | 继续用 `agent/request` 改模型 provider/model | 步骤被拒绝/无效 | 在步骤准备前用 `agent.model.select()`；重试监听 `agent/request-finish` |
| 23 | 调不存在的 `ctx.tools.schemas()` | 方法未定义 | `ctx.tools.getAll(scope)` + `projectToolSchema()` |
| 24 | 把 `dsh-session` 当会话插件 | 行加载失败/服务不出现 | 用 `dsh-session-store` 提供 `ctx.sessions` |
| 25 | `ctx.jobs.start()` 当 Promise/job 对象用 | `job.id` 或 `await` 不符合预期 | `start()` 同步返回 `JobId`；`run(job)` 同步返回 hooks |

## 八、验收清单（交付前最后一遍）

- [ ] `dsh --profile <p> --dump-config` 能看到你的层，目标行和 config 值正确；
- [ ] `--dump-config-schema` 在可信 profile 上能通过，Config 字段名/类型/默认值符合预期；
- [ ] 冷启动无意外警告：没有 `skippedBundles`、required 失败、`invalid config:`、新 `failed`；
- [ ] 插件没有未来自缺失 `inject` 的 PENDING；等待项已解释为预期；
- [ ] 真实调用一次工具，`tools/result` 中的错误 `info.code`、value/meta/render 与契约一致；
- [ ] HMR 连改 5 次/重载 5 次，apply/清理配对，无重复副作用；
- [ ] 卸载后（`fiber.dispose()`、禁用行或删除 bundle）无残留定时器/watcher/子进程/端口；
- [ ] Client 包在清空 `lib/client.js` 后启动会给出明确缺产物诊断；重建后页面能恢复且不混用 release；
- [ ] 新 profile 走一遍 `dsh plugin add`，从空白状态可用；
- [ ] 运行中的源码改动与最终发布产物一致，且没有手改安装树或 profile 绕过门禁。

## 小结

- 先选形态：能靠 patch 就不写插件；新工具走 Host，新 UI 走双面包；
- 包清单核心是入口、`dsh.bundle.patch`、正确版本下界和依赖边界；当前基线为 `^0.4.0-rc.2`；
- 开发用 overlay → 本地安装 → 发布安装三段迁移，每段只改一类变量；
- 调试先看 dump、帮助/启动诊断，再看 Session 事件与工具结果；`await ctx.plugin` 不是服务齐全的证明；
- 测试先纯函数，再真实依赖/明确替身，最后新 profile 冒烟；
- 25 个坑里，版本漂移、作用域/所有权、整块 config 替换和 HMR/Client watcher 是最高频来源；
- 最终判断以当前安装的 README、`src`、实际运行结果为准；不把旧文章里的 0.2.1 签名、历史包名和未核实 testkit 当作 0.4.0-rc.2 事实。

---

**系列导航**：[001 系列导读](/posts/tech/ai/agent/deepseek-harness-dev-001/) · [上一篇：015 双端插件](/posts/tech/ai/agent/deepseek-harness-dev-015/) · 本篇为原理篇完结
