---
title: "AI Agent-deepseek-harness插件开发002 环境搭建与第一个插件"
date: 2026-10-19T09:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/AI/Agent"]
tags: ["AI", "Agent", "DeepSeek Harness", "插件开发", "dsh", "Cordis", "入门"]
---

## 概述

本篇把开发环境跑起来，写出第一个插件，并建立「改代码 → 看到效果」的开发循环。目标：30 分钟内让终端打印出你自己插件的加载日志，并理解 overlay 机制。文末附常见坑速查表。

> **基线（以本机 0.4.0-rc.2 安装文档核对，日期 2026-12-29）**：`@deepseek-ai/dsh 0.4.0-rc.2`，`@deepseek-ai/cordis 4.3.0`，`@deepseek-ai/schemastery 3.21.0`。证据为 `<安装>/README.zh.md`、`<安装>/src/args.ts`、`<安装>/src/dump-config.ts`、`<安装>/docs` 及 `dsh-base`、`dsh-web-app`、`dsh-hmr`、`dsh-app-boot` 的 `README.zh.md` / `cordis.patch.yml`。命令给出了可复制形态，但**本次没有启动 GUI、没有安装依赖、没有修改 profile**；凡“预期现象”均来自文档与源码，不是本机实测输出。

## 一、两种开发起点

| 起点 | 适合谁 | 命令形态 |
|------|--------|----------|
| A. 源码 checkout | 想读框架源码、给 Harness 本身做贡献 | `pnpm dsh web --patch ...` |
| B. 已安装 dsh CLI | 只开发插件，不碰框架源码 | `dsh web --patch ...` / `dsh --profile ...` |

两条路径的插件代码完全一致，差别只在启动命令。本教程以已安装发行版的 `dsh web --patch …` 为主；源码 checkout 的等价写法是 `pnpm dsh web --patch …`（仓库根脚本把参数转发给 TypeScript 入口；旧稿记为 `node --import tsx/esm apps/cli/src/bin.ts`，本次未复核源码树）。注意本机正在运行的是 Electron 管理的 `desktop` profile（`DSH_PROFILE=desktop`），启动器在 `rejectElectronProfile` 里明确拒绝对它执行 CLI 启动/配置 dump/插件管理；开发请用 `web` 或自定义 profile，**不要拿 `--patch` 往 desktop 上挂**。

前置条件：

- Node.js：发行版 `@deepseek-ai/dsh@0.4.0-rc.2` 的 `engines.node` 为 `^24.22.3 || >=26.13.1`（本机运行时 Node `v24.22.3`）。源码 checkout 另按其根 `package.json` 的 `engines` / `packageManager` 为准（旧稿记的 Node `^22.19.0 || >=24`、pnpm `11.28.5` 来自 0.2.x 源码树，本次没有源码树可复核，已不作为基线）；
- pnpm：只有在源码 checkout 里运行 `pnpm dsh …` 时才必需；已安装的发行版用 `dsh` 启动器即可（本机为桌面版内置运行时，CLI 入口在 `<安装>/lib/bin.js`）；
- 一个 DeepSeek API Key（用于后续让模型调用你的工具，[platform.deepseek.com](https://platform.deepseek.com) 申请）。

## 二、创建 scratch-plugin 项目

在 Harness 仓库根目录执行：

```sh
mkdir -p scratch-plugin/src
```

创建 `scratch-plugin/src/my-plugin.ts`——这是整个系列的第一个插件：

```ts
import type { Context } from '@deepseek-ai/cordis'

export const name = 'hello-plugin'

export function apply(ctx: Context) {
  // 依赖就绪后才会执行到这里
  console.log('[hello-plugin] plugin loaded!')
}
```

三个要点：

1. **`name` 是插件的唯一标识**，日志、排错、卸载都按它索引；
2. **`apply` 是框架的加载入口**，框架传入 `ctx`，你在 `ctx` 上注册一切能力；
3. **`import type` 只引入类型**，编译后不留运行时依赖。

### 2.1 插件的三种形态对比

同一个插件可以写成三种形态，语义等价：

```ts
// 形态一：函数式（推荐默认）
export const name = 'my-plugin'
export function apply(ctx: Context) {}

// 形态二：对象式
export default {
  name: 'my-plugin',
  apply(ctx: Context) {},
}

// 形态三：类式（需要向其他插件提供服务时使用）
import { Service, type Context } from '@deepseek-ai/cordis'
export default class MyService extends Service {
  constructor(ctx: Context) {
    super(ctx, 'myService')
  }
}
```

判断标准：**除非你的插件要向别人提供服务，否则一律函数式**。类式的正确用法在第 008 篇展开。补充：在 Cordis 4.3.0 里模块命名空间带 `apply` 会被按“对象插件”解析，函数形态与 `export default { apply }` 在加载语义上等价；插件的 `name`、`inject`、`Config` 作为静态元数据挂在这三种形态上。

## 三、用 overlay 把插件挂进 Web UI

在仓库根目录执行 `pwd` 拿到绝对路径，创建 `scratch-plugin/cordis.yml`：

```yaml
- insert:
    - id: hello
      name: '/absolute/path/to/deepseek-harness/scratch-plugin/src/my-plugin.ts'
```

启动 Web UI：

```sh
pnpm dsh web --patch ./scratch-plugin/cordis.yml
```

打开 http://127.0.0.1:3080 （`web` 模板默认 `127.0.0.1:3080`，源码在 `dsh-web-app/cordis.patch.yml` 的 `webserver` 行；本次运行中的 `11974` 是 desktop 的地址，不是这个默认值），启动日志里应出现：

> 命令说明：**安装版**直接用 `dsh web --patch …`；启动器把第一个不认识 token 之后的参数原样转交给应用（`<安装>/src/args.ts`）。`dsh web --help` 打印的是 web 应用自己的参数（`dsh-web-app/src/startup.ts`）：`--host <host>`（必须是某个具体本机接口地址，通配地址被拒绝）、`--no-open`（不自动开浏览器）、`--port <port>`（`0` 表示让操作系统挑空闲端口）、`--public-url <url>`、`--trusted-host <authority...>`、`--tls-cert/--tls-key`。`dsh --profile web --help` **不提供 `webStartup`，不会绑定端口**（`dsh-web-app/cordis.patch.yml` 头注释）。首次启动会在 `$DSH_HOME/profiles/web` 按模板初始化 profile。

```
[hello-plugin] plugin loaded!
```

看到这行，说明：模块解析成功 → Fiber 创建成功 → `apply` 执行成功。整条链路通了。

### 3.1 overlay 机制详解

```
--patch ./scratch-plugin/cordis.yml
        │
        ▼
┌─────────────────────────────────────────┐
│ 层 4：--patch overlay（argv 顺序）        │  ← 你的开发层，最高优先级
│ 层 3：$DSH_HOME/cordis.patch.yml         │  ← 机器本地偏好
│ 层 2：profile 的 cordis.patch.yml        │  ← 用户配置
│ 层 1：bundles 的 patch（base 先行）        │  ← 官方默认
└─────────────────────────────────────────┘
```

- **路径三种写法，基准各不相同**：绝对路径永远安全；patch 里 `insert`（含嵌套分组）的 `./`、`../` 按**该 patch 文件所在目录**解析并转成 file URL（不是按 profile 目录，也不是按 cwd）；`--patch <file>` 本身按**调用目录**解析（`resolve(file)`）；包名则先从 dsh 安装目录解析、再从 profile 自己的 `node_modules` 解析。开发期推荐绝对路径，生产 patch 推荐包名；
- overlay 只贡献配置，**不改动磁盘上的 profile**，随时可弃，是开发期的安全沙盒；
- 多个 `--patch` 按 argv 顺序应用，后面的胜出；但**胜出的判据是"同 id 的最后一次写入"，不是行序**——行序没有加载语义（激活由服务可用性驱动）；
- 带 `id` 的 patch 覆盖的是**字段**：写到的字段替换、没写的字段保留；其中 `config` 是整块替换，绝不深合并。`name` 在覆盖 patch 里是断言已有插件名，不能用来改名。匹配不到行的 patch 会警告并跳过。
- overlay 文件**不能为空、也不能只有注释**：那会让启动直接失败（`dsh-app-boot/README.zh.md`）。要表达"什么都不加"写 `[]`。

## 四、声明依赖：inject

如果插件要使用 `tools`、`llm` 等服务，必须声明 `inject`：

```ts
import type { Context } from '@deepseek-ai/cordis'

export const name = 'my-tool-plugin'
export const inject = ['tools']

export function apply(ctx: Context) {
  // 框架保证：ctx.tools 在这里一定就绪
  ctx.tools.register(/* ... */)
}
```

- **没 inject 就读服务会抛错，不是 `undefined`**：`ctx.tools` 这种未声明的属性读取会抛 `cannot get property "tools" without inject`（Cordis `4.3.0` `src/reflect.ts` 原文）。这类错误常在 `apply` 第一行就炸，栈很短，很好认；
- 服务未就绪时插件停在 PENDING，不会执行 `apply`，也不会报错；
- 服务消失（提供方被卸载/替换）时，依赖它的插件会自动卸载，服务恢复后自动重载（epoch 重算）——**这是框架的兜底，你不需要写防御代码**。但注意（0.4.0 精确语义）：**`apply` 抛过异常进入 FAILED 的 fiber，不会因为依赖集合再次变化而重试**。Cordis `4.3.0` `src/fiber.ts:676-700` 的 `_setEpoch` 对 `_error` 直接返回，注释写明 “a failed fiber only recovers through update(), which clears _error”；恢复要走 `fiber.update(config)` / `fiber.restart()`，或由 Loader 的行更新（`Entry.update` → `fiber.update`）与组合重载驱动。第 004 篇 §七有排错表。

可选依赖用 `ctx.get()` 按需查询（它不做 inject 检查，未提供时返回 `undefined`）：

```ts
export function apply(ctx: Context) {
  const metrics = ctx.get('metrics')   // 默认 strict=true：只返回"提供方已 ACTIVE"的实现
  metrics?.record('plugin_loaded', 1)  // 没有 metrics 服务就静默跳过
}
```

> `ctx.get(name, false)` 关掉默认的 `strict=true`，会返回尚未 ACTIVE 的提供实现（包括还在 LOADING 的）——只有在你明确要拿半初始化对象时才这么用（`cordis-api/context.zh.md`）。

## 五、开发循环与调试

### 5.1 标准开发循环

```
改 src/my-plugin.ts → 保存 →（等 2 秒：HMR 稳定窗口）→ HMR 重载 或 重启 → 终端看日志 → Web UI 验证
```

关于 HMR，必须纠正一个常见误解：**"加载了 `@deepseek-ai/dsh-hmr` 就会热重载你的源码"是错的**。base 组合里这一行本来就在（0.4.0-rc.2 `dsh-base/cordis.patch.yml:28-32` 仍是这三行），但它的配置是 `root: []`：

```yaml
# dsh-base/cordis.patch.yml（原样）
- id: hmr
  name: '@deepseek-ai/dsh-hmr'
  disabled: !!js "!ctx.get('profileContext')"
  config:
    root: []          # ← 只监听 profile 配置，不监听源码模块
```

也就是说：**默认只热重载"配置"，不热重载"你的 .ts 源文件"**。HMR 在 profileContext 存在时监听 profile manifest、profile 的 `cordis.patch.yml`、home 级 `cordis.patch.yml` 与每个 `--patch` overlay 文件；模块监听才是 `root` 控制的（`dsh-hmr/README.zh.md`、`dsh-app-boot/README.zh.md`）。要改源码即时生效，得像覆盖任何一行那样覆盖它：

```yaml
# 你的 overlay
- id: hmr
  disabled: false
  config:
    root: ["."]        # 模块监听目录；dsh-hmr 自带默认值是 ["."]，base 把它覆盖成 []；也可写你的插件源码目录
    # ignored 默认 ["**/node_modules", "**/.*", "cache", "data"]
    # debounce 默认 100；配置文件监听默认 awaitWriteFinish: true（Chokidar 约 2 秒稳定窗口）
```

热替换成功时的动作为「卸载旧插件（结算所有 effect）→ 重新加载 → 执行新 `apply`」，因为注册都是自动清理的 effect，不会残留旧实例。**替换失败时不恢复旧代码**：加载失败的插件停在 `failed`，文件修好后要等下一次重组（再次保存、修改配置行或触发 profile 重新组合）才会重新导入。细节见 014。

### 5.2 四件排错武器

| 武器 | 用法 | 能回答什么 |
|------|------|------------|
| `--dump-config` | `dsh --profile demo --dump-config`（可叠加 `--patch a.yml --patch b.yml`） | 我的 patch 层到底生效了吗？按层打印组合后的 YAML，注释标出每个源文件与层 |
| `--dump-default-config` | `dsh --profile demo --dump-default-config` | 只看 bundles 层，不带 profile 用户层、home 层与 overlay；用户 patch 写坏时用它做恢复诊断 |
| `--dump-config-schema` | `dsh --profile demo --dump-config-schema` | 不看取值，而是输出一份描述 entry 列表与 patch overlay 的 JSON Schema（2020-12）；**会导入组合树里的插件模块以读取 schema**（只对可信插件用），但不挂载插件、不求值 `!!js`；收集不完整时退出码 1 |
| 启动日志 | 看终端输出 | 插件加载/卸载/异常（fail-loud 会带行标签） |
| Web UI 会话 | 直接和模型对话 | 工具是否可被调用、返回是否符合预期 |

`--dump-config` 会以注释标出每一层（组合包按包名、profile/home 按文件路径、overlay 按绝对路径），是排查「配置没生效」的第一工具。它走的是 Include 插件同一套 patch 组合算法，不求值 `!!js`，输出是可加载的 YAML 文档；旧稿把它当“按层打印最终配置”不够准确——`!!js` 表达式在 dump 里是**原样输出**的。典型输出（示意，包名以实际组合为准）：

```
# == @deepseek-ai/dsh-base
- insert:
    - id: hello
      ...
# == dsh-hello-plugin
- insert:
    - id: hello
      config:
        greeting: 'Hi there'
```

### 5.3 常见坑速查表（13 个）

| # | 坑 | 症状 | 解法 |
|---|----|------|------|
| 1 | 相对路径的基准猜错 | 模块解析失败 | `insert` 里的相对路径按 **patch 文件所在目录** 解析；`--patch` 路径按调用目录解析；生产用包名，开发用绝对路径 |
| 2 | 用了 `ctx.tools` 但没 `inject` | `cannot get property "tools" without inject` | 加 `export const inject = ['tools']` |
| 3 | 覆盖别人的行时在 `config` 里只写改动的键 | 配置「丢了」其他字段（`config` 整块替换、不深合并） | 按 id 覆盖时写出的行字段会替换、没写的行字段保留；但 `config` 要重述全部需要的键。`name` 是断言，不是改名 |
| 4 | 以为加载了 dsh-hmr 就监听源码 | 改文件行为没变 | 覆盖 `hmr` 行并配 `root: ["."]`（默认 `root: []`） |
| 5 | `Config` 导出普通对象 | 校验时因缺 `~standard` 抛 TypeError / 加载失败 | 导出 Schemastery schema（或任何同步 Standard Schema v1）；详见第 003 篇 |
| 6 | 端口 3080 被占用 | Web UI 打不开 | `dsh web --port 8080`；或 `--port 0` 让系统分配；`--no-open` 阻止自动开浏览器 |
| 7 | 多个 overlay 顺序搞反 | 覆盖关系颠倒 | `--patch` 按 argv 顺序；**同 id 最后一次写入胜出** |
| 8 | 从 git 安装的 TS 包加载失败 | 找不到入口 | 包需要 `prepare` 构建脚本 + 用户授权（第 010 篇） |
| 9 | overlay 文件写成空的/只有注释 | 启动直接失败 | 写 `[]` 表示"不加任何行" |
| 10 | 改完文件立刻判断"没生效" | 误判 | HMR 有 `debounce` 100ms + 配置文件 `awaitWriteFinish` ≈ 2s |
| 11 | 给工具插件只写了 `inject: ['tools']` 就以为模型能看到工具 | 工具注册成功但不出现在模型工具表 | 0.4.0 需要作用域选中根注册表；base 默认启用 `dsh-tool-registry-native`，自定义 profile 若禁用/删除了它，`ctx.tools.get/getAll/execute` 会抛 `TOOL_REGISTRY_UNAVAILABLE` |
| 12 | 工具里沿用旧写法 `output.schema` 对象不带 `additionalProperties` | `defineTool` 校验失败：`additionalProperties must be explicitly true or false` | 对象节点显式写 `additionalProperties: false`（或 `true`），见 005 |
| 13 | 沿用 `ctx.on(name, fn, true)` | 监听器不再前置（类型检查报错） | 改 `{ prepend: true }`；详见 008 与 `upgrade-guide/v0.4.0-alpha.1/cordis-event-options/guide.zh.md` |

## 六、从 overlay 到本地 npm 包

overlay 适合开发期，但迟早要变成可安装的包。先搭好骨架，后续每章都在它上面长：

```
scratch-plugin/
├── package.json          # 私有开发包，后续加 dsh.bundle
├── tsconfig.json
├── src/
│   └── my-plugin.ts
└── cordis.yml            # overlay 保持不变，继续指向 src
```

`package.json` 初始形态：

```json
{
  "name": "dsh-hello-plugin",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "main": "src/my-plugin.ts",
  "engines": {
    "dsh": "^0.4.0-rc.2"
  },
  "scripts": {
    "dev": "dsh web --patch ./cordis.yml"
  }
}
```

在任意可执行 `pnpm` 的终端（本机 `pnpm` 是否在 PATH 上本次未验证；把 `pnpm add` 换成 `npm install` 也能得到同样的开发依赖）：

```sh
cd scratch-plugin
pnpm add -D @deepseek-ai/cordis@4.3.0 @deepseek-ai/dsh-tools@0.4.0-rc.2 @deepseek-ai/schemastery@3.21.0 typescript
```

> `@deepseek-ai/cordis` 提供 `Context` 等类型；`@deepseek-ai/dsh-tools` 提供 `defineTool`；`@deepseek-ai/schemastery` 提供 `Schema`。本次只用 `npm view` 确认了 `@deepseek-ai/cordis@4.3.0`、`@deepseek-ai/dsh-tools@0.4.0-rc.2`、`@deepseek-ai/schemastery@3.21.0`、`@deepseek-ai/dsh-session@0.4.0-rc.2`、`@deepseek-ai/dsh-agent@0.4.0-rc.2`、`@deepseek-ai/dsh-llm@0.4.0-rc.2` 在 npm registry 上可解析；没有实际安装。需要与宿主共享实例的 dsh 包，要同时声明在 `peerDependencies` 与 `devDependencies`（第 010 篇详述）。
>
> **`engines.dsh` 才是发行版的准入声明**：0.4.0 的安装与 profile 启动按 `engines.dsh` 的 SemVer 范围检查（未声明时退而检查 DSH peer 范围）；以运行版本为下界并保留 prerelease 后缀，例如本机写 `"^0.4.0-rc.2"` 可接受 `0.4.0-rc.2` 与 `0.4.x`，写 `"^0.4.0"` 反而会把当前 rc 拒之门外（`dsh-doc/references/dsh-version.md`）。有 `engines.dsh` 时它单独决定，DSH peer 范围不再参与。

这样编辑器补全、类型检查全部就位，开发体验与正式包一致。

## 七、验证清单

完成本章后，逐条确认：

- [ ] `dsh web --patch ./scratch-plugin/cordis.yml`（源码树为 `pnpm dsh …`）能启动，浏览器打开 127.0.0.1:3080；本机 desktop 的 11974 不是它
- [ ] 终端出现 `[hello-plugin] plugin loaded!`
- [ ] 改 `name` 重启后日志随之变化（证明加载的是你的文件）
- [ ] `dsh --profile <你的profile> --dump-config` 能看到你的 patch 层
- [ ] 故意写一个不存在的服务名进 `inject`，观察插件停在哪（答案：静默 PENDING，不报错；若服务名拼错但 `ctx` 里没有该属性访问，则永远不会加载，也没有日志）
- [ ] 故意让 `apply` 抛一次错进入 FAILED，恢复依赖提供方，确认它**不会**自动重载；再改一次该行配置触发 `Entry.update` → `fiber.update()`，确认恢复
- [ ] `dsh --profile web --dump-config --patch ./scratch-plugin/cordis.yml` 能看到 overlay 层以绝对路径标签出现

## 八、练习

1. 把 hello 插件改成对象式和类式各一份，用 overlay 同时加载三个，观察日志顺序与 Fiber 行为；
2. 给插件加一个 5 秒定时器（先不用 `ctx.effect`，直接 `setInterval`），然后卸载插件，观察定时器是否还在跑——体会第 004 篇「自动清理」要解决的问题；
3. 在 `cordis.yml` 再加一行 `--patch`，验证层覆盖顺序。

## 小结

- 插件 = 导出 `name` + `apply(ctx)` 的 TypeScript 模块，三种形态语义等价；
- overlay（`--patch`）是开发期最高优先级的配置层：绝对路径最稳，相对路径按 patch 文件目录解析，生产用包名；
- `inject` 声明依赖：没 inject 读服务会抛 `cannot get property … without inject`；服务消失自动卸载，恢复自动重载（失败的重试只在依赖集合变化时发生）；
- 排错四件套：`--dump-config`（按层组合后的 YAML，不求值 `!!js`）、`--dump-config-schema`（entry/patch 的 JSON Schema；会导入插件模块）、启动日志、Web UI 会话；`--dump-default-config` 用于用户 patch 损坏时只看 bundles 层；
- HMR 默认只重载配置（`root: []`），源码热替换要显式配 `root`；
- FAILED 的 fiber 在 Cordis 4.3.0 不会因依赖变化自动重试；恢复靠 `fiber.update()` / `restart()` / 行更新；
- 下一篇给插件加配置，深入 Schemastery 与四层覆盖语义。

---

**系列导航**：[001 系列导读](/posts/tech/ai/agent/deepseek-harness-dev-001/) · [下一篇：003 插件配置](/posts/tech/ai/agent/deepseek-harness-dev-003/) · [原理篇参考：014 插件加载与热更新](/posts/tech/ai/agent/deepseek-harness-dev-014/)
