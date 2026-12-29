---
title: "AI Agent-deepseek-harness插件开发010 打包发布与工程实践"
date: 2026-10-19T14:30:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/AI/Agent"]
tags: ["AI", "Agent", "DeepSeek Harness", "插件开发", "dsh", "打包", "发布", "npm", "最佳实践"]
---

## 概述

收官篇。前九篇解决了「怎么写」，本篇解决「怎么交付」：把 overlay 里的源码打包成用户一行命令就能装的组合包（bundle），经三条分发路径发布，并用测试与 checklist 保证质量。最后给出全系列最佳实践清单。

> **版本基线**：以本机 `@deepseek-ai/dsh@0.4.0-rc.2` 安装文档与源码核对，日期 **2026-12-29**。本篇命令与清单按该版本核对；没有在本机执行发布、安装或构建，也未改动任何 profile。

## 一、两个概念，两种 Manifest

安装机制最常涉及两个角色，都由一份 `package.json` 描述，但 `dsh` 键下的声明用途不同：

| 概念 | manifest | 回答的问题 |
|------|----------|------------|
| 组合包（bundle） | `dsh.bundle` | 这个包贡献什么配置层？ |
| profile | `dsh.profile` | 这套可启动组合由哪些 bundle 按什么顺序组成？ |

bundle 是你编写并分发的东西；profile 是用户启动的本地组合。当前 `DshManifest` 类型允许一个包同时声明多个角色（`bundle` / `profile` / `client`），所以不要用“清单形状”硬推断二者绝对互斥；但实际发布时，应把可复用配置层做成 bundle，把机器本地依赖与选择留在 profile。

## 二、打包 Bundle

### 2.1 目录结构

```
kb-lite/
├── package.json       # 声明 dsh.bundle
├── cordis.patch.yml   # 安装后被 profile 列表引用时应用的层
├── lib/               # 构建产物（TS → JS）
│   └── index.js
└── src/
    └── index.ts       # 源码
```

### 2.2 package.json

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
    "build": "tsdown src/index.ts --format esm --dts",
    "prepublishOnly": "pnpm build"
  },
  "dependencies": {},
  "peerDependencies": {
    "@deepseek-ai/cordis": "~4.3.0",
    "@deepseek-ai/dsh-tools": "0.4.0-rc.2",
    "@deepseek-ai/schemastery": "~3.21.0"
  },
  "devDependencies": {
    "@deepseek-ai/cordis": "~4.3.0",
    "@deepseek-ai/dsh-tools": "0.4.0-rc.2",
    "@deepseek-ai/schemastery": "~3.21.0",
    "tsdown": "latest",
    "typescript": "latest"
  },
  "engines": {
    "dsh": "^0.4.0-rc.2"
  },
  "dsh": {
    "manifestVersion": 1,
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  }
}
```

三个关键点：

1. **`dsh.bundle.patch`** 指向本包贡献的 patch 文件（也可以是**有序列表**，同一层内按序应用）；
2. **`engines.dsh`** 用 SemVer 范围声明支持的 DSH 版本——**声明了它就忽略 peer 范围**；没有该字段时才检查 `@deepseek-ai/dsh` 与 `@deepseek-ai/dsh-*` 的 peer 范围。当前运行时是 `0.4.0-rc.2`，下界要原样带预发布后缀；写 `^0.4.0` 会拒绝当前预发布版。空串/非法范围、`workspace:` = 不兼容；
3. **共享实例的 DSH 包**（`@deepseek-ai/cordis`、`@deepseek-ai/dsh-tools` 等）同时放 `peerDependencies` 与 `devDependencies`：运行时由宿主解析，dev 供类型检查与独立测试。`dsh.bundle`、`dsh.client` 等声明只告诉宿主如何装载，不会自动把实现打进包里。

> 其余当前字段：`dsh.manifestVersion: 1`（格式标识，与 npm 版本、Session 格式版本互不相干）；`dsh.bundle.platforms`（Node Host 平台白名单，例如 `["darwin"]`，`wsl` 也可，非法值会被启动器拒绝）；`dsh.bundle.listedByDefault`（默认是否出现在 GUI 插件列表）；`dsh.profile.bundles`（本地 profile 的有序启动层）；`dsh.client`（`platform`、`inject`、`immediately?`、`external?`，见第 015 篇）。类型声明本身只描述形状，真正门禁读取方在 app-boot / plugin-manager。

### 2.3 cordis.patch.yml

patch 条目里，插件行**按包名**引用（而非源码路径），Node 模块解析才能找到已安装的代码：

```yaml
- insert:
    - id: kb-lite
      name: dsh-kb-lite
      config:
        storageDir: '~/.dsh/kb-lite'
        chunkSize: 500
```

patch 也接受有序文件列表（同一层按序应用）：

```json
"dsh": { "bundle": { "patch": ["./base.patch.yml", "./web.patch.yml"] } }
```

### 2.4 没有 dsh.bundle 的包

仍然可以安装，但只作为普通依赖：`dsh plugin` 会打印警告，不激活任何层。**供其他插件 import 的库**（如 Service Definition 包）就用这种格式。

### 2.5 版本不兼容时：显式豁免与"要不要重启"

被兼容性门禁拒绝时，你会看到带 `incompatible-version` 错误码的诊断（每条含 `name`、`version`、`runtimeVersion` 与未满足的 `requirements`，键为 `engines.dsh` 或某个 DSH peer 包名）。CLI 会直接打印可执行的豁免命令：

```sh
dsh plugin --profile demo version-exemptions                     # 看已授的豁免
dsh plugin --profile demo allow-version pkg@1.2.3 \
    --dsh-version 0.4.0-rc.2 --accept-risk                       # 授一条（会先打印风险警告）
dsh plugin --profile demo revoke-version pkg@1.2.3 --dsh-version 0.4.0-rc.2
```

豁免保存在 profile 的 `compatibility.json`，只对精确的“包版本 + DSH 运行时版本”生效，插件升级或 DSH 升级都不继承。授权在下一次组合时生效：在线 profile 立刻重组挂载（报告 `applied`）；仅启动型 profile 要重启（报告 `restart-required`）。对 registry/本地目录，兼容性检查在 pnpm 运行前完成；git/tarball 必须先拉取才能读清单，失败时回滚刚才写下的 `package.json` / lockfile，已批准的构建脚本副作用不保证撤销。

至于重启：`dsh plugin` 的每个结果都可能带 `restart-required` 与 `restartReason`，取值是下面三类之一——

| `restartReason` | 含义 |
|-----------------|------|
| `no-hmr` | 该 profile 没有 HMR（如 headless/sdk/acp），改动只能等重启 |
| `package-moved` | 已安装包解析到了别的目录，或运行时映射变化导致发布被拒 |
| HMR 待处理原因 | 有变化模块只能在重启时加载 |

这解释了一个常被误读的现象：**“没有 HMR 时，安装/删除可能报告 `restart-required`”通常不是安装失败，而是“已保存、待重启生效”**；若结果同时带 `failed` 或 pnpm 错误，则仍按失败处理。

## 三、安装进 Profile 与四层加载顺序复盘

```sh
dsh plugin --profile demo add ./kb-lite      # 安装本地 checkout
dsh --profile demo --dump-config             # 先验证层，不启动
dsh --profile demo                           # 启动
dsh plugin --profile demo remove dsh-kb-lite # 移除依赖与层
```

`desktop` 是 Electron 持有的保留 profile 名；普通 CLI 管理它会被拒绝。本机若用 Desktop，应使用内置管理界面或 Desktop 自带运行时，不要拿它做插件开发试验 profile。

首次安装会初始化 profile（`@deepseek-ai/dsh-base` 作为第一个 bundle），并把你的包追加进 `dsh.profile.bundles`：

```json
{
  "name": "dsh-profile-demo",
  "private": true,
  "dependencies": {
    "dsh-kb-lite": "link:/path/to/kb-lite"
  },
  "dsh": {
    "profile": {
      "bundles": ["@deepseek-ai/dsh-base", "dsh-kb-lite"]
    }
  }
}
```

四层顺序复盘（优先级从低到高；“替换”按 Loader 当前语义理解）：

```
1. bundles 的 patch（dsh-base 先行，其余按加入顺序）
2. profile 的 cordis.patch.yml
3. $DSH_HOME/cordis.patch.yml
4. --patch overlay（argv 顺序）
```

推论再强调一次：**按 `id` 命中的 patch 会替换该行提供的字段，而 `config` 是整块替换、绝不做深合并**；因此覆盖别人已经配置过的行时，要重述需要保留的全部 `config` 键。未提供的行字段（例如 `name`）可由 Loader 保留；若提供非空 `name`，它是在断言原行模块名，而不是把原行改名。用户也能在你之上覆盖，所以默认值要选“用户大概率保留”的值。

### 3.1 让 bundle 持有自己的命令行（进阶）

定义了可运行应用的 bundle 可挂一个提供方插件，经 commander 解析自有 flag，无需改启动器：

```yaml
- id: kb-startup
  name: 'dsh-kb-lite/startup'
```

```ts
export const inject = ['cmdlineArgs']
// 用自己的 commander program 调 parseCmdline，在 action 里提供服务
```

受这些参数配置的行可用 `!!js` 读服务并带回退：

```yaml
- id: kb-app
  name: '@example/kb-app'
  inject: [kbStartup]
  config:
    port: !!js ctx.kbStartup.port ?? 8080
```

日常插件用不到，知道有这条扩展路径即可。

## 四、三条分发路径

| 路径 | 命令 | 构建要求 | 适用 |
|------|------|----------|------|
| npm | `pnpm publish` 后 `dsh plugin add dsh-kb-lite` | 发布时构建好 `lib/` | 正式分发（推荐） |
| tarball | `pnpm pack` 后 `dsh plugin add ./dsh-kb-lite-0.1.0.tgz` | 同左 | 离线/内网分发 |
| git | `dsh plugin add github:you/kb-lite` | **需要 prepare 脚本 + 用户授权** | 快速分享源码 |

### 4.1 git 分发的两道坎

git 安装拉取的是源码，**没有任何环节运行你的 build 脚本**，TS 包到手没有 `lib/` 会直接加载失败。两边各做一件事：

**作者侧**：提供自包含的 `prepare` 脚本（pnpm 在 git 安装后运行），不能假设存在 monorepo checkout：

```json
"scripts": {
  "prepare": "tsdown src/index.ts --format esm --no-dts"
}
```

**用户侧**：pnpm ≥10 在显式允许前拒绝运行 git 依赖的 prepare 脚本。首次 add 会失败，dsh 会提示修法——把 pnpm 打印的确切包键复制进该 profile 的 `pnpm-workspace.yaml`：

```yaml
allowBuilds:
  dsh-kb-lite: true
```

然后重新 add。**安全认知**：这项授权 = 允许该包代码在安装时于你的机器执行，且不在 agent 沙箱之内。只授权源码可信的包，并锁定 commit：

```sh
dsh plugin add github:you/kb-lite#<sha>
```

让后续推送无法悄悄改变实际运行的内容。不想让用户做授权，就分发构建产物（npm 或 tarball）。

### 4.2 git 安装前还会做连通性检查

`dsh plugin` / Plugin Manager 在启动 pnpm 之前对 GitHub 仓库先做 `git ls-remote` 探测（用 profile 目录的 Git 与代理配置，禁用凭据助手与认证提示），超时由 `githubConnectionTimeoutMs` 控制（默认 **5000ms**，只限这次检查，不限下载/构建）。只有网络失败与超时会中止安装，其余失败（认证、仓库不存在等）交给 pnpm 处理。对其它 HTTP(S) 自托管 Git 主机还有单独的 HTTP/SSH 探测，由 `gitTransportTimeoutMs` 控制，同样默认 **5000ms**；带凭据或查询串的 URL、registry 包、本地路径和 tarball 跳过相应探测。

安装开始前检查的目标是“能否到达”；可达不保证后续下载、构建、组合包验证或启用成功。失败时先看 `failedAt`、`packageResult` 与 profile 锁文件是否被恢复，再决定重试或修认证。

## 五、测试策略

测试仍按“纯逻辑 → 装配 → 真 profile”分层。当前本机安装树没有带 `@deepseek-ai/dsh-agent-loop-testkit`、`@deepseek-ai/dsh-tool-testkit` 或客户端 test runtime，因此下文的装配/冒烟只能作为流程说明，不能宣称这些辅助包已经在本机可用。

### 5.1 单元测试（纯逻辑）

分词、切块、BM25、判定器、配置解析——全部纯函数化后表驱动测试。前两篇实战已给出范例（`node:test` 零依赖）：

```sh
node --test test/*.test.mjs
```

上面的命令适用于先转译成 ESM 的纯函数测试；如果直接用 TypeScript，需要单独准备可用的类型剥离/加载工具。对 `judge()` 这类策略，测试重点是好规则与反例、编码变体、误放行，不是只断言“没抛错”。

### 5.2 组装覆盖（插件装配）

验证「apply + inject + 注册」在真实 ctx 上跑通：工具数量、schema 形状、事件监听数。官方对面向模型/界面的改动要求按仓库测试策略补齐组装覆盖。

注意 `ctx.plugin()` 返回的 Fiber 同时是 PromiseLike；`await` 会等到依赖就绪并激活，缺少 `inject` 声明的服务时会停在等待态。因此装配测试必须先提供工具管线、系统提示词等真实服务或明确标注的替身，不能用“new Context 后直接 await 带 inject 的插件”冒充测试通过。当前 0.4.0-rc.2 的工具查询接口是 `ctx.tools.getAll(scope)`，投影 schema 用 `projectToolSchema()`；旧的 `ctx.tools.schemas()` 不在当前服务类上。

### 5.3 冒烟安装（交付前最后一道）

仿 `PerryLink/dsh-test-drive` 的思路：一次性 `DSH_HOME` profile 内安装 + 校验 + 启动，产出结构化通过/失败矩阵：

```sh
# 冒烟脚本骨架：安装 → 校验配置层 → 启动后用一次真实会话确认工具可见
export DSH_HOME="$(mktemp -d)"
dsh plugin --profile smoke add ./dsh-kb-lite-0.1.0.tgz
dsh --profile smoke --dump-config | grep -q 'dsh-kb-lite' && echo 'layer OK'
dsh --profile smoke     # 在交互会话里调一次 kb_search，确认注册与返回正常
```

这是操作骨架，不是可无人值守的自动化断言：第一，`--dump-config` 的输出没有跨版本字节稳定性，`grep` 只适合本地排错；第二，`--profile` 启动哪个界面由 profile 组合决定，裸 base profile 不保证有 Web/CLI 输入面；第三，真实模型调用会消耗凭据，若没有模型路由，应改为在受控测试 fixture 下验证工具注册与执行。

## 六、提交社区清单

想进 awesome 列表（`awesome-dsh-plugin` 等）？逐条自查：

- [ ] `package.json` 声明 `dsh.bundle`，`dsh plugin add <your-package>` 可装；
- [ ] `engines.dsh` 范围与当前 `0.4.0-rc.2` 兼容（示例 `^0.4.0-rc.2`）；
- [ ] 提供 README：功能、安装命令、配置项、截图/GIF；
- [ ] 单测通过，冒烟安装通过；
- [ ] 无硬编码密钥；配置项全部进 Config；
- [ ] 语义化版本，CHANGELOG 维护；
- [ ] LICENSE（MIT 为主流）；
- [ ] 仓库打 `dsh-plugin` 标签，按列表模板发 PR。

## 七、全系列最佳实践清单

**配置（003）**

1. 凡是部署可能改的参数，一律进 Config，检验标准：不改代码能改值；
2. 约束写进 schema，让无效配置在加载时响亮失败；
3. 默认值选用户大概率保留的。

**生命周期（004）**

4. `apply` 保持薄：同步、轻量、不抛；
5. 注册即清理；定时器/连接/子进程一律 `ctx.effect`；
6. 有顺序依赖的清理放同一个 effect；
7. 不持模块级可变单例。

**工具（005）**

8. description 写场景与边界，不写实现；
9. 参数优先扁平；需要结构化参数时用 DSL 的 `object`/`array`/`oneOf`，别退化成 JSON 字符串（只有演示领域错误处理时才用字符串 + 手动 `JSON.parse`）；
10. 返回规范值，人类文案归 render；
11. 领域结果进规范值，基础设施故障才抛异常；
12. IO 必传 `exec.signal`；
13. render 纯函数；会变的结果期数据用 `output.presentationMeta`；`presentCall`/`presentResult` 只服务 Host 本地消费方（Web 卡片走客户端 renderer）；
14. `timeoutMs` 只是声明，要真超时得挂 timeout-policy 包装层。

**实战（006/007）**

15. 懒加载 + 单飞初始化；写后即持久化；
16. 事件集成先用最小打印/日志确认真实载荷，再决定处理策略；观测失败要可诊断但不要反向中断业务，`session/event` 的签名是 `(session, event)`，用户消息类型是 `user/message`；
17. 本地存储用原子写（tmp + rename）。

**架构（008）**

18. waterfall 监听器先 `next()` 后逻辑；
19. 会话事件走 `session/event` 查 `type`，不监听同名 Cordis 事件；
20. 需要"等异步"就用 `parallel`，不要用 `emit`；
21. 不预防性拆分；出现第二个实现再拆三层。

**安全与交付（009/010）**

22. 策略与工具分离，判定器纯函数化；红线用 `ctx.tools.guard()`（单调拒绝），日志记录侧脱敏；
23. 后台任务：`start()` 同步返回 `JobId`，`run(job)` 同步返回 `{ cancel, done }`；生产方自建 `AbortController` 并把它接到 `cancel`，失败/取消看结构化结果；**没有 `dsh-tool-jobs` 控制器就 start 不了**；
24. 分发构建产物优先；git 分发锁定 commit，并理解 `prepare` 授权、GitHub/自托管 Git 的安装前可达性探测（默认各 5s 超时）与失败恢复边界；
25. 三层测试：单测 → 组装 → 冒烟安装。

**架构补课（011–016）**

26. 当前桌面安装树的 `@deepseek-ai/*` 包大多同时带 `src/`、`lib/` 与 `README.zh.md`；本次抽查的 `lib/types` 只有 `.js`、没有 `.d.ts`，所以读 `src/*.ts` + README 最直接，发布声明以包清单为准；
27. patch 按 `id` 定位，`config` 整块替换而字段级覆盖不是深合并；`isolate` 的 `true` 与字符串标签语义不同，`!!js` 的求值上下文要分清行元数据与插件 config；
28. base 组合的 `hmr` 行是 `root: []`（只配置监听）；源码自动替换要显式配置 `root`。Profile 重组时也会替换磁盘上已变化的已加载文件。普通配置字段默认不是 volatile；
29. 有 Web UI 需求就写成双面包（`dsh.client` + 构建好的 `lib/client.js`，按需声明 `immediately` 与非基座 `external`），否则宿主侧 import 不到它。

## 八、全系列代码索引

| 篇 | 产物 | 位置建议 |
|----|------|----------|
| 006 | `kb-lite`（知识库检索） | 独立仓库 `dsh-kb-lite`，src/index.ts + test/kb.test.ts |
| 007 | `memory-lite`（跨会话记忆） | 独立仓库 `dsh-memory-lite`，src/index.ts + test/memory.test.ts |
| 008 | `dsh-fetch` seam 三包 | monorepo：dsh-fetch / dsh-fetch-local / dsh-tool-fetch |
| 009 | `audit-lite`（审计 + 扫描） | 独立仓库 `dsh-audit-lite` |
| 010 | bundle 工程化配置 | 各仓库 package.json / cordis.patch.yml |
| 011–016 | 原理篇：结构地图 / 设计哲学 / 主循环 / 加载与 HMR / 双端插件 / 全流程手册 | 无需代码，建议与主线对照阅读 |

## 九、结语

回看学习路线：001 建立心智模型 → 011/012 补齐项目结构与设计哲学 → 002-004 跑通开发循环与生命周期 → 005 掌握工具契约 → 013 看清主循环与工具链路 → 006/007 两个完整插件 → 008-009 架构与安全 → 014/015 加载、HMR 与双端插件 → 010/016 交付上线。**包级 README 与源码是唯一权威**；遇到版本漂移时，用「先 dump / 先打印 / 读包内 README」三板斧校准，而不是照抄旧文。

接下来最好的练习：把 `kb-lite` 按本篇打包发布，再回读 016 的验收清单逐条过一遍——那一刻，你就是插件生态的贡献者了。

---

**系列导航**：[001 系列导读](/posts/tech/ai/agent/deepseek-harness-dev-001/) · [上一篇：009 安全与后台任务](/posts/tech/ai/agent/deepseek-harness-dev-009/) · [进阶：015 双端插件](/posts/tech/ai/agent/deepseek-harness-dev-015/) · [进阶：016 开发全流程手册](/posts/tech/ai/agent/deepseek-harness-dev-016/)
