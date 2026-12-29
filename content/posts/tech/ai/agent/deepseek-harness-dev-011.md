---
title: "AI Agent-deepseek-harness插件开发011 原理篇①：项目结构与目录职责地图"
date: 2026-10-20T09:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/AI/Agent"]
tags: ["AI", "Agent", "DeepSeek Harness", "插件开发", "dsh", "Cordis", "架构"]
---

## 概述

写插件写到第二周，很多人卡的不是 `defineTool` 怎么写，而是**不知道自己在哪一层动手**：想加一个能力，应该放到框架包、组合包，还是自己建一个包？改了已安装包里的 `lib/index.js` 为什么升级后又不见了？`$DSH_HOME/profiles/<name>/cordis.patch.yml` 和仓库里的 `cordis.patch.yml` 到底谁说话算数？

本篇把 DSH 的三套目录拆开：**源码仓库树、安装发行树、用户态 profile 树**。三者名字相似、职责不同，混淆会产生两类典型误判：把“安装包里能看到”当成“源码仓库就是这样”，或把“可以改文件”当成“运行时会按 Node 默认规则解析文件”。

> **版本基线**：以本机 `@deepseek-ai/dsh@0.4.0-rc.2` 安装包核对，日期 **2026-12-29**。本机安装位置为 `…/resources/app.asar/dsh/node_modules/@deepseek-ai/`；下表计数来自对这个安装树的只读清单，不等于上游源码仓库的完整统计。

## 一、别混淆：三套目录，三种真相

```
① 源码仓库（未在本机提供完整 checkout）
   packages/*  apps/*  vendor/*  docs/*
   → TypeScript 源码；修改后需要构建；当前研究以安装源码/文档为准

② 安装发行树（…/resources/app.asar/dsh/node_modules/@deepseek-ai/）
   <package>/{package.json, src/, lib/*.js, lib/types/*.js,
              README.zh.md, locale/*.json}
   → 当前机器的运行依赖；只读核对，不手改

③ 用户态 profile 树（$DSH_HOME/profiles/<name>/）
   package.json（dsh.profile）  cordis.patch.yml  node_modules/
   compatibility.json          .plugin-manager/
   → 你的组合、依赖与配置；插件最终装在这一层
```

| 你的动作 | 落在哪一层 | 是否持久 |
|----------|-----------|----------|
| 写插件源码 | 你自己的仓库 | 是 |
| 开发期让插件生效 | profile 的 patch、`--patch` overlay，或把本地包装进 profile | 是（overlay 随那次启动的 argv 走） |
| 分发插件 | 打成 bundle，再由 `dsh plugin` / Plugin Manager 安装进 profile | 是 |
| 改安装树的 `lib/*.js` | 安装发行树 | **否**：不属于 profile，升级会还原；不要把它当发布流程 |

## 二、安装发行树里的包地图

本机 `…/dsh/node_modules/@deepseek-ai/` 有 **394 个包目录**：其中 **384 个**与 CLI 同为 `0.4.0-rc.2`，其余是 vendor 依赖和系统/办公组件（Cordis 4.3.0、cosmokit 1.11.0、Schemastery 3.21.0、Loader/Group/Include 1.3.0、Timer 1.4.0、LibreOffice Kit 0.2.5/0.2.4、系统 addon 0.1.2）。

按各包 `package.json#repository.directory` 的前两段聚合，可以看到安装依赖图覆盖的能力域。**数字是本机快照，不是源码仓库稳定性承诺**：

| `repository.directory` 分组 | 安装包数 | 代表包与职责 |
|---|---:|---|
| `packages/core` | 11 | `dsh-tools`（注册表/流水线）、`dsh-tool-registry-native`、`dsh-tool-registry-ptc`、`dsh-agent`、`dsh-agent-loop`、`dsh-system-prompt`、`dsh-scope` |
| `packages/boot` | 7 | `dsh-app-boot`（profile/patch/兼容性/启动）、`dsh-plugin-manager`、`dsh-hmr`、`dsh-cmdline`、`dsh-config-editor` |
| `packages/bundle` | 7 | `dsh-base`、`dsh-web-app`、`dsh-headless`、`dsh-acp-app`、`dsh-sdk-app`、`dsh-sdk-minimal` 等组合层 |
| `packages/client` | 81 | 浏览器侧模块、Remote 连接、React/CSS、布局、会话、工具渲染器与会话面板 |
| `packages/session` | 25 | `dsh-session-data-persisted`、`dsh-session-store`、投影/缓存、标题、压缩检查点等 |
| `packages/llm` | 10 | `dsh-llm` 接口、DeepSeek/pi-ai 适配器、辅助模型、重试与 token 计量 |
| `packages/api` | 9 | `dsh-api-gateway`、`-session-controller`、`-job-controller`、`-remote-access` 等 Host/Client Remote 面 |
| `packages/host` | 12 | webserver、frontend-static、目录选择后端、插件清单、设备/认证相关宿主服务 |
| `packages/context` | 10 | 工作目录、指令文件、时间、会话/文件引用等运行时上下文 |
| `packages/shell` / `packages/subprocess` | 10 / 3 | bash/pwsh 的 local 与 sandbox 执行器、前台/持久工具、本地子进程 |
| `packages/sandbox` / `packages/fs` | 4 / 9 | 共享沙箱策略、平台后端、`ctx.fs` 接口、local/sandbox 后端与文件工具 |
| `packages/jobs` | 3 | `dsh-jobs`（抽象 seam）、`dsh-jobs-local`、`dsh-tool-jobs`（控制器与三工具） |
| `packages/mcp` / `packages/skill` / `packages/storage` | 4 / 5 / 3 | MCP 客户端与管理、技能目录与 Office 技能、统一存储域 |
| `packages/guard` / `packages/interaction` | 2 / 6 | 重复调用/超时策略、权限预设、审批/问答、命令与任务卡片 |
| `packages/preset` / `packages/plan` / `packages/goal` | 3 / 1 / 4 | Agent preset、计划模式、持久 goal 与轮次驱动 |
| `packages/ptc-runtime` | 2 | 程序化工具调用运行时接口与 Node 提供方 |
| `packages/spill` / `packages/terminal` / `packages/team` | 3 / 2 / 2 | 大结果落盘与提示、持久终端、Agent 团队任务板 |
| `packages/util` | 26 | `dsh-package-manifest`、品牌值、原子写、值快照、错误/超时等基础库 |
| `packages/experimental` | 52 | 未定型能力：实验 UI、浏览器/电脑操作、远端执行主机、worktree、IM 等 |
| `packages/extensions` | 6 | `dsh-cordis-host-runner`、`dsh-cordis-client-runner`、`dsh-tool-cordis` 等动态包/检查面 |
| 其余分组 | 74 | `account`、`attachment`、`compaction`、`credentials`、`document`、`feedback`、`sdk`、`web`、`workspace` 等更小能力域，以及 `apps/cli`、`apps/web` |

读法建议：

- 先读 `core` 的 **契约**、`boot` 的 **装载**，再按目标读 `client`/`session`/`llm`/`sandbox`；
- `bundle` 是组合层，不是另一套运行时；
- `experimental` 可以作为设计参考，但不要把它当成稳定插件 API 承诺；
- 安装树中的包数是依赖快照。旧版系列里“源码仓库共有 49 个领域、295 个包”的说法无法从本机安装树复现，本篇不再把它当事实。

### 2.1 为什么 `vendor/` 要 fork

本机安装的 `@deepseek-ai/cordis` 是 4.3.0，其 manifest 的 `repository.directory` 指向 `vendor/cordis`。它已经带有 Harness 需要的语义：

- Cordis 的 `Fiber`、`ReflectService`、`RegistryService` 以及 `dsh-scope` 的 scope/intercept/scopeTarget；插件 ABI 不只由上游 `cordis` 版本号定义；
- Loader 的模块表、条目更新、热替换和 namespace 身份；`dsh-hmr` 依赖这些内部面；
- Schemastery 3.21.0 的 Standard Schema 校验路径，`resolveConfig()` 用 `Config['~standard'].validate(config)`。

所以 `@deepseek-ai/cordis` 与 npm 上名为 `cordis` 的任意版本不能只凭版本号混用。写 DSH 插件时按本机安装包的导出与 `package.json` 的 peer 范围取依赖。

## 三、一个安装包到底有什么

以 `dsh-tools` 为例：

```
dsh-tools/
├── package.json          # exports 指向 lib/index.js、lib/pipeline.js、lib/types/*.d.ts
├── src/                  # TypeScript 源码，本机安装树实际存在
│   ├── index.ts
│   ├── pipeline.ts
│   ├── contracts.ts
│   └── events.ts
├── lib/
│   ├── index.js          # 可执行构建产物
│   ├── pipeline.js
│   └── types/*.js        # 运行时类型模块镜像；本机抽查未发现 .d.ts
├── locale/{en,zh}.json
├── README.zh.md          # package-reference 文档
└── README.md
```

本机核对得到两个与旧文不同的结论：

1. **安装树并非“没有 src/”**：394 个 `@deepseek-ai/*` 目录中，391 个带 `src/`；本次读到的 `dsh-tools`、`dsh-jobs`、`dsh-tool-jobs`、`dsh-agent-loop`、`dsh-client-modules` 等都能直接读 TypeScript 源码。
2. **本机 app.asar 的 `lib/types` 没有 `.d.ts`**：在 85 个带 `lib/types` 的包中，递归清点到 590 个 `.js`、0 个 `.d.ts`。因此声明文件的 `exports.types` 路径在当前安装树可能落空；不要把“桌面包带了源码”推断成“桌面包带了完整类型声明”。需要 TypeScript 声明时，以同版本发布 tarball 或自行从 `src` 编译为准，并另做核对。

核对 API 的顺序建议：

1. 先读目标包的 `README.zh.md`（使用本包、已知限制）；
2. 再读 `src/*.ts` 和 `src/types.ts` 看精确签名、事件名、默认值；
3. 用 `lib/*.js` 验证打包后的运行代码是否与源码一致；
4. 最后查 `package.json` 的 `exports`、peer 范围与版本。

> 版本号必须写当前安装值。旧体的 `0.2.1-rc.2`、Cordis 4.0.5、cosmokit 1.8.6、Schemastery 3.18.5 只对应旧快照；当前是 `0.4.0-rc.2`、Cordis 4.3.0、cosmokit 1.11.0、Schemastery 3.21.0。

## 四、用户态 profile 树：插件真正的落地处

```
$DSH_HOME/
├── cordis.patch.yml              # 机器本地偏好，所有 profile 共享（较高优先级的 home 层）
└── profiles/
    └── demo/                     # dsh --profile demo
        ├── package.json          # {"dsh":{"profile":{"bundles":[...]}}}
        ├── cordis.patch.yml      # 本 profile 的覆盖层
        ├── compatibility.json    # 精确版本豁免（默认可能不存在）
        ├── node_modules/         # 树外安装的 bundle
        └── .plugin-manager/      # 包管理运行记录与日志
```

四条要点：

1. **profile 名即目录名**。`dsh --profile demo` 查 `$DSH_HOME/profiles/demo`；`dsh plugin` 可初始化一个以 base 为起点的 profile。`desktop` 是 Electron 持有的保留 profile，普通 CLI 不能管理它。
2. **模块解析不是简单的“从 profile 向上找”**。启动器会从安装依赖图与有序 bundle 计算一张不可变的 runtime resolution，并安装到 Node ESM/CJS resolver：
   - bundle 本身先按 DSH 安装提供与 profile 依赖解析；
   - 某 bundle 在 `dependencies` / `optionalDependencies` 中声明的插件包，绑定到该 bundle 的目录解析；
   - 只放在 `peerDependencies` / `devDependencies` 或完全未声明的包，不绑定到 bundle，先找 profile 的 `node_modules`，再找 DSH 自带包；
   - patch 中 `./`、`../` 相对路径按**该 patch 文件所在目录**转成 file URL，绝对路径/文件 URL 直接使用。
3. **patch 是按 `id` 定位的行覆盖**：命中行的字段被替换，`config` 整块替换，不能把新 patch 当成对旧 `config` 的深合并。未改动的其他行字段可以由 Loader 保留；若 `name` 为非空值，它是在断言该行仍是该模块。
4. **profile 升级不等于安装目录升级**：升级 DSH 会换掉自带包；profile 的依赖、patch、豁免和数据仍在，但 `compatibility.json` 里的授权不继承，某个已加载包也可能解析到不同目录，导致需要重启。

## 五、一个能力该写在哪：目录决策表

| 你想做的事 | 该放哪 | 不该放哪 |
|-----------|--------|----------|
| 给模型加一个工具 | 独立插件包（`defineTool` + `ctx.tools.register`） | 改 `dsh-tools` 源码或注册表包 |
| 换掉某个能力的实现（如检索） | 同服务的第二个 Provider 包，挂在正确 scope | 改已安装的 `dsh-kb-lite` 内部 |
| 在 Web UI 加一个面板/卡片 | 双面包（`dsh.client` + 构建好的 `lib/client.js`） | 往宿主端塞 DOM 字符串 |
| 改默认模型 / 权限 | profile 的 `cordis.patch.yml` | 改 `dsh-base/cordis.patch.yml`（升级会还原） |
| 加一条启动参数 | bundle 里的命令行提供方插件；其他行等待它并注入启动配置 | 改 `dsh-cmdline` |
| 给团队做一套预置 | 自己的 profile 模板或可安装 bundle | 硬编码在插件里，或改别人的 profile |

## 六、常见误解（按 0.4.0-rc.2 校正）

- **“我在 `node_modules` 里改一行就行了”**：不要改安装包。Profile 中的已加载文件在 profile 重组时可能被 HMR 替换；安装/升级也会覆盖。试错请使用本地 bundle/link 或 overlay 指向你的源码。
- **“`$DSH_HOME` 就是仓库根”**：不是。仓库是构建来源，`$DSH_HOME` 是运行时状态（profile、会话、凭据、缓存），二者可以不重叠。
- **“`dsh-base` 是个运行库”**：它是配置组合层，主体是 `cordis.patch.yml` 与组合包 manifest；改它不会把改动变成用户 profile 的长期配置。
- **“`dsh-session` 就是会话插件”**：当前提供 `ctx.sessions` 的插件是 `dsh-session-store`；`dsh-session` 主要是会话类型、接口与校验逻辑。把 `@deepseek-ai/dsh-session` 作为插件行会因没有插件入口而失败。
- **“`dsh-tools` 会自己执行工具”**：它需要挂载一个根注册表（`dsh-tool-registry-native` 或 PTC）并完成注入；只挂 `dsh-tools` 不等于模型已经能看到工具。
- **“`dsh-client-ui-*` 是宿主 UI 库”**：它们主要产出浏览器模块，不能当普通宿主 Node 包 import；双面包要靠 manifest 声明和 `exports['./client']`。

## 小结

- 三套目录三种职责：源码仓库是开发来源，安装发行树是当前机器的构建产物与源码快照，profile 是持久组合与配置；
- 本机快照有 394 个 `@deepseek-ai` 包，绝大多数带 `src/`；`lib/types` 在本机 app.asar 没有 `.d.ts`，核对 API 优先读 README + `src`；
- DSH 的 runtime resolution 会按安装图与 bundle 依赖绑定模块，不能用裸 Node 解析直觉替代；
- profile 目录 = 组合层工作目录，`config` 覆盖是整块替换，兼容豁免是精确版本且不继承；
- 写能力前先选正确的作用域：模型工具在宿主注册表，Web 卡片在客户端模块，默认值在 profile；详见 [012 设计哲学](/posts/tech/ai/agent/deepseek-harness-dev-012/) 与 [014 插件加载](/posts/tech/ai/agent/deepseek-harness-dev-014/)。

---

**系列导航**：[001 系列导读](/posts/tech/ai/agent/deepseek-harness-dev-001/) · [上一篇：010 打包发布](/posts/tech/ai/agent/deepseek-harness-dev-010/) · [下一篇：012 设计哲学与核心抽象](/posts/tech/ai/agent/deepseek-harness-dev-012/)
