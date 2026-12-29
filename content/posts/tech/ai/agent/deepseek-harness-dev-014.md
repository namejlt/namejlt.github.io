---
title: "AI Agent-deepseek-harness插件开发014 原理篇④：插件加载、组合与热更新"
date: 2026-10-20T10:30:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/AI/Agent"]
tags: ["AI", "Agent", "DeepSeek Harness", "插件开发", "dsh", "Cordis", "HMR", "Loader"]
---

## 概述

001/002/003 讲了配置层，010 讲了打包。但中间那段——**从敲下 `dsh --profile <name>` 到一个插件真的跑起来**——一直是黑箱。本篇拆开它：环境层、profile 解析、patch 组合、版本/平台门禁、runtime resolution、Loader entry、模块导入、Fiber 生成、依赖门控与 `apply`。然后讲热更新的几种粒度，以及为什么“源码改了没反应”往往不是插件代码本身的问题。

> **版本基线**：以本机 `@deepseek-ai/dsh@0.4.0-rc.2` 安装文档与源码核对，日期 **2026-12-29**。主要依据：`dsh-app-boot/README.zh.md` 与 `src/index.ts`、`dsh-hmr/README.zh.md`、`dsh-plugin-manager/README.zh.md`、`dsh/README.zh.md`、`dsh-base/cordis.patch.yml`。配置命令没有在本机 profile 上执行。

## 一、启动链路：从 CLI 到 ACTIVE

```
① 启动器解析 argv 与 profile
   ├─ dsh --profile <name> 或 dsh <name>
   ├─ 启动器只解析自己的 flag；第一个未知 token 之后才是应用参数
   └─ 产品应用由 profile 组合提供；SDK / ACP 也是 profile

② 环境层与 profile 准备
   ├─ .env 只读一次：调用目录 + $DSH_HOME（调用目录覆盖 home；不搜父目录）
   ├─ 读 profile 的 package.json、dsh.profile.bundles
   ├─ 逐个读 bundle 的 manifest 与 dsh.bundle.patch（文件或有序文件列表）
   ├─ 按层叠加 bundle、profile、home、--patch overlay
   └─ 空/仅注释 patch 被视为错误；禁用该层要写 []

③ 兼容性与平台门禁
   ├─ 比对运行时版本：优先 engines.dsh；没有才看 DSH peer 范围
   ├─ 预发布版本参与 SemVer 匹配；空/非法范围视为不兼容
   ├─ dsh.bundle.platforms 检查 Node Host 平台（可写 wsl）
   └─ 拒绝普通行 → 变成游离 disabled 行；拒绝 bundle → skippedBundles

④ runtime resolution
   ├─ 启动器从安装依赖图与有序 bundle 计算不可变映射
   ├─ 安装到进程内 ESM/CJS resolver；Node 解析 exports/conditions/subpath
   └─ profile 的 node_modules 不是唯一查找入口，见 011

⑤ Loader 根 Include 与 entry 建树
   ├─ 每个 entry：id / name / config / disabled / inject / group / isolate / intercept
   ├─ disabled 表达式在每次挂载决策时求值
   └─ config 中的 !!js 在某行注入的服务激活后、针对该插件 ctx 求值

⑥ 模块导入与 Fiber
   ├─ import 失败：该 entry 失败；可选行警告，required 行启动失败
   ├─ 依赖门控：所需服务齐全 → LOADING → apply；缺服务 → PENDING
   └─ Config 经 Standard Schema 校验后才进入插件回调

⑦ 启动审计与就绪
   ├─ required 启动条目必须激活，否则拆卸应用并非零退出
   ├─ 非 required 失败通常记录诊断，不阻止兄弟插件
   └─ 应用成功后，HMR 才开始处理等待中的文件/配置事件
```

两个经常被误说的点：

- **`.env` 不向上搜索，也不会在切换工作区后重新发现文件**。调用目录覆盖 `$DSH_HOME`，继承的进程环境高于文件值；代理相关变量与 DeepSeek 端点变量只从 `$DSH_HOME` 的 `.env` 接受，不从可能随 clone 进来的调用目录接受。
- **required 审计只针对启动时已启用的 required 行**。本机常量 `requiredStartupEntryIds` 是：`agent-loop`、`credentials`、`tool-registry-native`、`tool-registry-ptc`、`webserver`、`web-runtime`、`modules`、`connection`、`headless-runner`、`acp`、`sdk-jsonrpc-server`。profile 中不存在的 id 或被禁用的 required 行不影响启动；启动后配置 HMR 不再重新跑整轮 required 启动审计，也不会因一个新失败自动拆掉整个应用。

## 二、patch 组合：四层，配置整块替换

```
层 1  bundle 层     dsh.profile.bundles 的顺序；每个 bundle 的 dsh.bundle.patch
                    文件或有序文件列表，同一 bundle 层内按列表顺序拼接
层 2  profile 层    $DSH_HOME/profiles/<name>/cordis.patch.yml
层 3  home 层       $DSH_HOME/cordis.patch.yml
层 4  overlay 层    每个 --patch <path>，按 argv 顺序
```

优先级是后层高。当前语义不是“整行替换所有字段”，而是：

- patch 按 `id` 定位已有行；
- 提供的字段替换同名字段；`config` 是**整块替换**，绝不做深合并，所以必须重述需要保留的 config 键；
- 如果提供非空 `name`，它是在断言目标行仍是这个模块，不是把行改名；
- `insert` 插入新行；带 `id` 的 insert 指向已有 `group: true` 行时，子行追加到该 group 的 `config` 列表；
- 未匹配的普通非 insert patch 会有警告并跳过；行顺序本身没有加载语义，激活由服务可用性驱动；同一 id 多次覆盖取最终结果。

### 2.1 行语法与表达式

```yaml
- insert:
    - id: kb-lite
      name: dsh-kb-lite
      inject: [tools]                  # 该行额外的必需服务
      disabled: false                  # boolean | null | !!js 表达式
      isolate: { shell: true }         # true = 新隔离域；字符串 = 命名共享标签
      intercept:
        shell: { timeoutMs: 5000 }
      config:                          # 整块替换的语义单位
        storageDir: '~/.dsh/kb-lite'

    - id: crew
      name: cordis:group               # 当前 Loader builtin
      group: true
      config:
        - id: inner
          name: ./inner.js             # 相对当前 patch 文件解析
          config: {}
```

`isolate` / `intercept` 是 Loader entry 的选项，在 patch 上下文阶段安装。程序内对应 `ctx.isolate(name, label?)` / `ctx.intercept(name, config)`；程序化 `isolate` 的 label 是 symbol，YAML 的字符串标签由 Loader 映射成共享 label。

`!!js` 的求值位置要分清：

- `disabled: !!js "..."`、`disabled` 值本身在每次挂载决策时求值，失败按相应启动/重载规则处理；
- `config` 中的 `!!js` 在某行声明的 `inject` 服务激活后，针对该插件的 `ctx` 求值，所以可以写 `!!js dshHomePath('sessions')` 或 `!!js ctx.webStartup.port ?? 8080`；
- 不要依赖副作用或求值次数；不要在应用参数还没被插件发布时读取它。应用参数属于启动器之后的 inner argv，通常由一个先启动的 provider 解析、再由其他行通过 `inject` 消费。

例子（当前 base 中 `hmr` 行的等价写法）：

```yaml
- id: hmr
  disabled: !!js "!ctx.get('profileContext')"
  config:
    root: []
```

### 2.2 空 patch 文件与坏文件

只含注释或完全为空的 patch 文件会让启动失败；要明确表示“禁用这一层”，写 `[]`。语法错误、空映射、无 id 的普通覆盖、以及非法的 `!!js` 结果并不等价于“没配置”。`--dump-config` 能看到最终组合，但未匹配的 patch 会带诊断输出；它不是运行成功证明。

## 三、manifest、兼容性与平台门禁

| 字段 | 读取方 | 当前语义与易错点 |
|---|---|---|
| `dsh.manifestVersion` | manifest 类型/工具 | 当前作者格式标识为 `1`，与 npm 版本、Session 格式版本无关；声明形状和真正校验由各读取方负责 |
| `dsh.bundle.patch` | app-boot / plugin-manager | 一个路径或有序列表，相对包根；同一层内按顺序应用 |
| `dsh.bundle.platforms` | app-boot / plugin-manager | 非空 Node Host 平台名列表（含 `wsl` 特殊值）；省略 = 所有平台；`macos` 不是合法 Node 平台名 |
| `dsh.bundle.listedByDefault` | Plugin Manager 目录 | 默认是否在 GUI 列表显示；不是安全/启用权限 |
| `dsh.profile.bundles` | app-boot | 本地 profile 的有序启动层；`dsh plugin` / 页面会修改它 |
| `dsh.client` | client-modules | `platform`、`inject`、`immediately?`、`external?`；详见 015 |
| `engines.dsh` | app-boot / plugin-manager | SemVer 范围；声明后 DSH peer 范围不再决定兼容性；空/非法/`workspace:` = 不兼容 |

版本门禁的完整口径：

1. 有 `engines.dsh`：只看它；空串、非法 SemVer 或 `workspace:` 不兼容；非字符串会被判为 manifest malformed。
2. 没有 `engines.dsh`：`@deepseek-ai/dsh` 与所有 `@deepseek-ai/dsh-*` 的 peer 范围都必须匹配运行时；源码工作区的 `workspace:^`、`workspace:~`、`workspace:*` 可映射到同一运行时。
3. 预发布参与范围匹配；写当前版本时 `^0.4.0-rc.2` 可以接受 `0.4.0-rc.2` 这一线，`^0.4.0` 不会自动接受预发布下界。
4. 两者都未声明：不施加版本约束；但 DSH 自己的启动器/manifest 读取仍可能把坏 JSON 或非对象 `engines` 判为格式错误。

这些检查只防版本错配，不是代码安全沙箱。被拒绝的 bundle 进入 `skippedBundles`，每次启动/重组报告一次；被拒绝的普通行变成不激活的 disabled 行，不会导入模块。

需要强行运行不兼容包时使用精确版本豁免：

```sh
dsh plugin --profile web version-exemptions
dsh plugin --profile web allow-version pkg@1.2.3 --dsh-version 0.4.0-rc.2 --accept-risk
dsh plugin --profile web revoke-version pkg@1.2.3 --dsh-version 0.4.0-rc.2
```

豁免在 profile 的 `compatibility.json` 中按“精确包版本 + 精确运行时版本”保存，升级不继承，也不授权依赖构建脚本。plugin-manager 对 registry/本地目录会在 pnpm 前预检；git/tarball 则在拉取后才能读清单并可能回滚。

## 四、Fiber 的三种“重来”

理解下面三者差别，可以省掉大量“为什么没重载/为什么又重载”的困惑：

| 触发 | 发生什么 | 代码感知 |
|---|---|---|
| epoch 变化（依赖重新提供/消失、配置更新、HMR 重组） | 重算依赖集合，从 PENDING → LOADING → ACTIVE | 旧 effect 结算，`apply` 再次执行 |
| volatile config 变化 | 只有配置中声明 volatile 的字段变化时，Loader 就地提交并通知 `loader/volatile-update` | `apply` 不重新执行；必须在消费值时读当前引用 |
| profile 重组（bundle 列表/patch 变化） | 预检新组合；停止受影响 entry，导入/启动新版本，等待清理 | 受影响插件重载；未变化的 entry 不重复导入 |

注意：

- `maxParallelToolCalls` 是当前 AgentLoop 的 volatile 字段，下一批次读取新值；**你自己普通 Config 字段默认不是 volatile**。如果字段在 `apply` 里只读一次并被闭包捕获，就不能期待Config热更新改变行为。
- **volatile 不是任意对象的深度可变魔法**。Client 面只同步 Config 顶层的 volatile 字段，Host 的普通字段和 secret 不下发；Client 侧必须通过 `SyncedConfigRef` 当前值读取。
- profile 重组会等待被移除/被替换插件的异步清理结束；配置更新的 `reconcileProfilePatches()` 还会判定激活结果。单独调用 Loader `Entry.update()` 不推出整个应用已成功重组。

## 五、HMR：配置、模块、客户端各一条链

`dsh-hmr` 把模块替换、Include 刷新、profile 配置变更放进同一个协调队列 `runExclusive`；包安装/删除由 Plugin Manager 在队列之外跑 pnpm，profile manifest 有单独写锁。`dsh-hmr` 监听 profile manifest、profile/home patch 和每个 `--patch` overlay；路径不同但指向同一文件的写法只监听一次。

### 5.1 `root` 与 profile 重组不是一回事

`dsh-hmr` 的配置字段有 `base`、`root`（默认 `["."]`）、`ignored`、`debounce`（默认 100ms）等，Chokidar 选项（包括 `awaitWriteFinish`，配置监听默认开启，约 2 秒稳定窗口）也生效。

但**base 组合包把 `hmr` 行配置成了 `root: []`**：它只保留显式配置监听，不自动监听任意源码目录。因此：

- 源码自动热替换要在 profile patch 或 overlay 中把 `root` 指到你的源码目录；
- 即使 `root: []`，profile 配置监听和 Plugin Manager 触发的 profile 重组仍会检查相关已加载文件。`dsh-hmr` 会比较 profile 目录与已链接包目标的文件，在应用就绪时记录 inode/大小/修改时间；文件在下次此类重组时变化，会停止并替换相关插件。因此“改了源码但没搞磁盘变化”和“没触发重组/没配 root”要分开查；
- 插件在 `node_modules` 下的已加载文件也可能被 profile 重组替换，但这不意味着你可以手改安装树；安装/升级会覆盖它，而且重组成败不能保证。
- 等 2 秒是配置/文件事件稳定窗口，不是保证；直接由 Plugin Manager 发起的重组不用等文件事件。

源码热更新示例：

```yaml
- id: hmr
  disabled: false
  config:
    root: ["."]        # 对相对 base URL 的源码目录监听；按需使用绝对路径
    # ignored 默认 ["**/node_modules", "**/.*", "cache", "data"]
    # debounce 默认 100ms
```

### 5.2 替换的传播和失败语义

- ESM 依赖与 CommonJS `children` 链会传播失效；不是所有依赖都能自动替换。宿主依赖图、独立 Worker、TSX loader 线程各自有缓存边界，部分变化只能报告 `restart-required`。
- 在导入/激活新版本**之前**的预检失败，会保留当前仍在运行的插件；一旦旧插件已停止、模块被逐出，替换版本导入或启动失败不会恢复旧代码，新版本会保持失败状态直到文件/依赖修复或再次重组。
- 这不是 Plugin Manager 版本更新的回滚承诺：后者在失败时可能重新安装旧 tarball/版本并报告 `restore`；两者是不同事务，别混说。
- 需要重启的通用原因是 `restartReason`：`no-hmr`（profile 没有 HMR，如未重新启用的 headless/sdk/acp 配置）、`package-moved`（解析目录变了或 runtime resolution 拒绝发布），以及 HMR 的待处理模块原因。

### 5.3 客户端 bundle

浏览器侧不是 `dsh-hmr` 直接重跑：`dsh-client-hmr` 监听重建产物，通过已认证的 `pluginEvents/follow` Remote 流发图/重建帧。开发时用 `pnpm run dev:web`（它同时启动宿主与 watcher；`--no-serve` 只接 watcher 到已有宿主）或共享 tsdown 预设的 watch 流程。没有 watcher 时，改 `lib/client.js` 需要你手动重建并让客户端拿到新 revision。客户端 HMR 替换 React 状态、保留 Session/Workspace/连接数据；详情见 015。

## 六、`dsh plugin` 与 HMR 的边界

| 操作 | 有 HMR | 没有 HMR |
|---|---|---|
| 安装新包 | pnpm 成功并选入后，把新组合交给 HMR 重组；在线立即应用，等待结果 | 可保存配置，但要重启才激活 |
| 删除包 | 先取消选择并卸载运行时贡献，再跑 pnpm remove，再发布新组合 | 已取消选择但仍启动的 bundle 会保留运行表，报告 `restart-required`，重启后生效 |
| 更新版本 | 先卸旧版再装目标；失败可能重新安装旧版并报告 `restore` | 已运行版本不能原地安全替换，报告 `restart-required` |

实践边界：

1. **不要手动在 profile 目录跑 `pnpm add` 绕过管理器**。这样不经过兼容性、bundle 校验、事务锁和恢复流程；HMR 只会在后续 profile 重组中根据解析变化处理，问题更晚才暴露。
2. 改 bundle 后先 `dsh --profile <name> --dump-config` 检查最终 patch；dump 显示配置出树，不等于插件一定激活。
3. `restart-required` 不是“操作失败但没关系”的同义词：它表示**保存已成功、当前进程未应用**。查看 `restartReason`、`nextStep` 和诊断，再决定重启或修正。
4. 手动编辑 profile manifest/patch 后，只有 dsh-hmr 在运行且监听有效才会自动重组；仅改依赖字段不触发完整 profile 重组。

## 七、失败语义与排错入口

| 现象 | 优先怀疑 | 先查 |
|---|---|---|
| 启动立即失败，带 `invalid config:` 与 issues | Config schema 失败 | 看对应 patch 的 config、`Config` 校验路径和错误 issue |
| 非 required 插件没启动，其他仍正常 | import 失败、apply 抛错、缺服务 PENDING | 启动诊断中的 entry id/phase、`--dump-config`、HMR 日志 |
| required 条目失败，整个应用退出 | required 启动审计 | `requiredStartupEntryIds`、启动扫描、具体异常栈；见上面列表 |
| `skippedBundles` | bundle manifest/patch 读失败、版本不兼容、平台不符 | bundle manifest、`platforms`、`engines.dsh`；必要时看豁免 |
| 改源码后行为不变 | base 的 `root: []`、未触发 profile 重组、监听窗口、只改了缓存/构建产物 | HMR 配置、`dev:web` watcher、磁盘 mtime/大小与加载路径 |
| `restart-required` | 无 HMR、runtime resolution 移动到别的目录、宿主依赖变化 | `restartReason`、插件目录、是否需要重装/重启 |
| HMR 新代码启动失败且仍报旧错误 | 旧版本已被停止且不回滚 | 看最新导入/激活诊断；修复后再次触发重组 |
| plugin add 没有生效 | pnpm 成功但激活失败/重启未有 HMR | 结果里的 `application`、`warnings`、`nextStep`，别只看退出码 |

## 小结

- 启动顺序：环境/profile → 四层 patch → 兼容性/平台门禁 → runtime resolution → Loader → 模块/Fiber/依赖 → 启动审计；
- 四层 patch 的最终 result 由有序层叠加；按 id 覆盖字段，**`config` 整块替换**；空 patch 是错误；
- `engines.dsh` 一票决定版本，预发布参与匹配；精确豁免保存在 profile 的 `compatibility.json` 且不继承，平台白名单是另一道门；
- epoch、volatile、profile 重组是三种不同的“重来”；普通插件 Config 字段默认不是 volatile；
- base 的 HMR 用 `root: []` 只做配置监听；源码自动热替换要显式配置 root，profile 重组还会替换已变化的已加载文件；
- 预检失败可保留旧运行时，但旧插件已停止之后的导入/激活失败不会自动恢复旧代码；Plugin Manager 的版本重装回滚是另一层事务；
- `restart-required` 要看 `restartReason`，别把“已保存”当“已生效”；
- 下一篇进入另一半世界：浏览器侧插件、`dsh.client`、slot 与动态双半包。

---

**系列导航**：[001 系列导读](/posts/tech/ai/agent/deepseek-harness-dev-001/) · [上一篇：013 运行原理](/posts/tech/ai/agent/deepseek-harness-dev-013/) · [下一篇：015 双端插件](/posts/tech/ai/agent/deepseek-harness-dev-015/)
