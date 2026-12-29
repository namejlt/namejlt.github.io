---
title: "AI Agent-deepseek-harness插件开发003 插件配置：Schemastery与层叠机制"
date: 2026-10-19T09:30:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/AI/Agent"]
tags: ["AI", "Agent", "DeepSeek Harness", "插件开发", "dsh", "Schemastery", "配置"]
---

## 概述

好插件与坏插件的分水岭，往往不在代码而在配置设计。本篇讲透两件事：如何用 Schemastery 定义「加载时校验、带默认值、类型安全」的插件配置；以及 Harness 四层配置的覆盖语义。学完后你会得到一条可执行的检验标准：**任何部署相关的取值，都能在 cordis.yml 里改，而不动一行代码**。

> **基线（以本机 0.4.0-rc.2 安装文档核对，日期 2026-12-29）**：`@deepseek-ai/dsh 0.4.0-rc.2`、`@deepseek-ai/cordis 4.3.0`、`@deepseek-ai/schemastery 3.21.0`。证据：`cordis/src/fiber.ts`（`resolveConfig`、`ValidationError`）、`cordis/src/service.ts`（`Service.mergeIntercept` / `resolveIntercept`）、`schemastery/src/index.ts` 与 `package.json`、`cordis-plugin-loader/src/config/entry.ts`（`Entry.update` / `_commitVolatile`）、`dsh-web-app/cordis.patch.yml`、`dsh/src/dump-config.ts`、`dsh/src/dump-config-schema.ts`、`dsh-hmr/README.zh.md`、`dsh-app-boot/README.zh.md`。配置实验的命令与输出脚本**本次未执行**；其中 `webserver` 两行是安装树原文摘录。

## 一、Config 类型 + 同名 Schema

让插件接受用户在 `cordis.yml` 传入的配置：导出一个 `Config` 接口，再导出**同名**的 Schemastery schema。默认值直接写在 schema 里：

```ts
import type { Context } from '@deepseek-ai/cordis'
import Schema from '@deepseek-ai/schemastery'

export const name = 'my-plugin'

export interface Config {
  greeting: string
  maxRetries: number
  verbose?: boolean
}

export const Config: Schema<Config> = Schema.object({
  greeting: Schema.string().default('Hello'),
  maxRetries: Schema.number().default(3),
  verbose: Schema.boolean().default(false),
})

export function apply(ctx: Context, config: Config) {
  // config 已校验：用户没传的字段用 schema 默认值填充
  console.log(config.greeting, config.maxRetries)
}
```

用户侧 `cordis.yml`：

```yaml
- insert:
    - id: hello
      name: '/abs/path/to/scratch-plugin/src/my-plugin.ts'
      config:
        greeting: 'Hi there'
        maxRetries: 5
        # verbose 省略 → 用默认值 false
```

框架行为：加载时用导出的 schema 校验配置 → 填充默认值 → 把结果作为第二参传给 `apply`。**校验失败 = 插件加载失败并给出明确错误**，这就是「配置错误要响亮」。

> ⚠️ 不要导出普通对象作为 `Config`。Cordis 4.3.0 直接读取 `runtime.Config['~standard'].validate(config)`（`cordis/src/fiber.ts:80-93`），普通对象没有 `~standard`，会在校验阶段抛 `TypeError`，插件加载失败。

### 1.1 校验到底发生在哪一行代码

不是"框架特殊照顾插件"，而是 **Cordis 在解析 Fiber 的候选配置时调用了 Standard Schema 接口**。`cordis/src/fiber.ts` 的 `resolveConfig(runtime, config)` 原文（0.4.0-rc.2）：

```ts
export function resolveConfig(runtime: Plugin.Runtime, config: any) {
  if (!runtime.Config) return config          // 没导出 Config：原样透传，不做校验
  // TODO: async validation
  const result = runtime.Config['~standard'].validate(config)
  if ('then' in result) {
    throw new TypeError('Async config validation is not supported')
  }
  if (result.issues) {
    throw new ValidationError(result.issues)
  } else {
    return result.value                        // 校验器返回的值就是 apply 收到的 config
  }
}
```

而 `Fiber.resolveConfig(candidate)` 先跑 `internal/config` waterfall，再落到上面的运行时 schema。四条可操作的推论：

1. **`Config` 只要求"是一个同步的 Standard Schema v1"**，不强制是 Schemastery。任何提供同步 `~standard.validate(raw)`、返回 `{ value }` 或 `{ issues }` 的库都走得通；**异步校验器不受支持**（`'then' in result` 直接抛 `TypeError`）。旧稿记录的“cordis 4.0.5 + zod 4.4.3 实测可用”是上一基线的实验，本次没有重跑；按上述源码，只要 zod 版本提供同步 `~standard.validate`，路径成立。两个 Schemastery 专有物在别的库里没有：**`.volatile()` 元数据**（见第四节，Loader 靠它识别可就地提交的字段）；以及 `Config` 由 Schemastery 生成时的默认值填充与描述元数据。
2. **错误是 `ValidationError`（继承 `TypeError`），带逐条 issue**。它把 `issues` 聚合成带 `invalid config:` 开头的消息，每个 issue 一行；终端里看到多行 `- 原因 (at 路径)` 就按路径修值。
3. **默认值填充发生在校验里**，所以你拿到的 `config` 一定是"补全后"的 `result.value`；`apply` 里再写 `config.x ?? fallback` 属于重复兜底。
4. **拦截元数据不再由 `Config.merge` 处理**。旧稿说 Cordis 会调用 `Config.merge`，这在 4.3.0 的源码里已不存在（`cordis/src` 搜不到 `.merge(`）。服务拦截配置走的是 `Service` 上的两个**静态 symbol**：`Service.mergeIntercept` 与 `Service.resolveIntercept`。默认 `[Service.mergeIntercept](...values)` 是浅合并 `Object.assign({}, ...values)`；可被子类覆写以自定义合并。`[Service.resolveIntercept]()` 每次调用时解析当前调用方可见的元数据：先是接纳这次访问的 fiber 通过 `inject` 注入的值，再按“离根更近优先”的祖先上下文拦截值，按**优先级从低到高**的顺序交给 `mergeIntercept`（`cordis/src/service.ts:80-113`，文档见 `docs/cordis-api/service.zh.md` 的静态成员表）。所以自定义 schema 上那个同名 `merge` 方法既不会被 Cordis 调用，也不该拿来做拦截合并——要定制合并请覆写 `[Service.mergeIntercept]`。

## 二、Schemastery 速查

DSH 用的不是 npm 上社区名的 `schemastery`，而是 **vendor 进仓的 `@deepseek-ai/schemastery`；0.4.0-rc.2 安装树里是 `3.21.0`**（`schemastery/package.json` 的 `name`/`version`；npm registry 也能解析到 `@deepseek-ai/schemastery@3.21.0`，本次只做了 `npm view`）。它除了 Koishi 那套 API，还暴露 Standard Schema 的 `~standard` 属性（Cordis 正是靠这个做校验），并提供 Loader 判定 volatile 字段所需的元数据（`schemastery/src/index.ts:117,154,165,480` 有 `volatile?: boolean`、`'~standard'` 与 `Schema.prototype.volatile`）。常用原子与组合：

| 写法 | 含义 |
|------|------|
| `Schema.string()` | 字符串 |
| `Schema.number()` | 数字 |
| `Schema.boolean()` | 布尔 |
| `Schema.union(['a', 'b'])` | 字面量联合（等价枚举） |
| `Schema.array(Schema.string())` | 字符串数组 |
| `Schema.object({ k: Schema.string() })` | 对象 |
| `Schema.dict(Schema.number())` | 字典（值同类型） |
| `.default(v)` | 默认值 |
| `.required()` | 必填（无默认即必填的场景显式声明） |
| `.description('...')` | 说明（喂给配置界面/文档） |
| `.volatile()` | 声明该字段可就地热更新（见第四节；普通库没有这个元数据） |

严格校验示例：

```ts
export interface Config {
  apiKey: string
  timeout: number
  mode: 'fast' | 'accurate'
}

export const Config = Schema.object({
  apiKey: Schema.string().required(),
  timeout: Schema.number().default(30000),
  mode: Schema.union(['fast', 'accurate']).default('fast'),
})
```

设计原则：

1. **无硬编码可调参数**：不同部署可能取不同值的参数，一律进 Config；
2. **约束表达在 schema 自身**：能写进 schema 的约束（范围、枚举、默认值）就不要在 `apply` 里手写 if 判断；
3. **默认值即最佳实践**：用户大概率会保留的值给默认，其余交给 schema 校验；
4. **真正想支持“改完即生效、又不重跑 apply”的字段**才加 `.volatile()`，并且在动作发生时读 `config.x`，不要解构进闭包。

## 三、层叠机制：四层顺序、按 id 覆盖字段与 config 整块替换

复习第 001 篇的四层顺序，这里用实验加深理解。

### 3.1 实验：覆盖 base 的一行

真实例子。`dsh-web-app` 的 patch 里有这样两行（原样，删去注释）：

```yaml
- id: webserver
  name: '@deepseek-ai/dsh-host-webserver'
  inject: [webStartup]
  config:
    host: !!js ctx.webStartup.host ?? '127.0.0.1'
    port: !!js ctx.webStartup.port ?? 3080
    tls: !!js ctx.webStartup.tls
    compression: gzip
    compressionLevel: 1
    compressionThresholdBytes: 1024

- id: web-runtime
  name: '@deepseek-ai/dsh-web-app'
  inject: [webStartup]
  config:
    openBrowser: !!js ctx.webStartup.openBrowser
    printUrl: true
    publicUrl: !!js ctx.webStartup.publicUrl
    surfaceContext: true
```

你想把监听端口改成 8080。带 `id`、没有 `insert` 的 patch 是**按 id 定位已有行、覆盖它写出的字段**（没写的行字段保留；真值 `name` 是断言，不是改名）；其中 `config` 是整块替换、不深合并（`composition-reference.md` 原文：“Supplied fields replace the row's fields; `config` is replaced wholesale, never deep-merged”；`dsh-agent-preset/skills/dsh-doc/references/composition-reference.md`）。**错误写法**：

```yaml
- id: webserver
  config:
    port: 8080        # ← host / tls / compression* 全被丢弃，回落到 schema 默认值
```

因为 **`config` 被整块替换、不做深度合并**（行上的其他字段如 `name` 没有写就保留；写了 `name` 则是断言，不是改名）。注意两种情况不同：

- 被丢弃的键若 schema 里有默认值 → **静默回落**（最阴险，表现为"某个功能莫名其妙不工作"）；
- 被丢弃的键若 `.required()` 且无默认值 → 启动时报 `invalid config:`。

正确写法是重述全部键：

```yaml
- id: webserver
  config:
    host: '127.0.0.1'
    port: 8080
    compression: gzip
    compressionLevel: 1
    compressionThresholdBytes: 1024
```

推论有三条，都是干货：

1. **你的 patch 可以按 id 覆盖前面各层的行**，但 `config` 里必须重述该行每一个键（只想改一个值时，也可以只覆盖更"窄"的那一行，比如改 `openBrowser` 就只碰 `web-runtime`）；写错 id 或漏写 `id` 的非 insert patch 只会得到一条 stderr 警告然后被跳过，不会“部分生效”；
2. **用户可以在自己 profile 的 cordis.patch.yml 里覆盖你的行**，无需改你的包——所以优先给出用户大概率会保留的默认值；
3. **`!!js` 表达式可以出现在 config 里**，Loader 在该行声明的 `inject` 服务激活之后、以该插件自己的上下文求值（所以 `webserver` 行能看到 `ctx.webStartup`）；行上的 `disabled` 也接受 `!!js`，但 `isolate`、`intercept`、`name` 等其它行元数据保持字面量。因此"从命令行标志推导配置"不需要你写代码。

### 3.2 层的优先级实验

准备三个 patch 文件验证顺序（`--patch` 按 argv 顺序，后者胜出）：

```sh
dsh web --patch ./a.yml --patch ./b.yml --no-open
```

```yaml
# a.yml
- insert:
    - id: demo
      name: '/abs/path/plugin.ts'
      config:
        greeting: 'from-a'

# b.yml
- insert:
    - id: demo
      name: '/abs/path/plugin.ts'
      config:
        greeting: 'from-b'
```

启动后日志打印 `from-b`。`--dump-config` 会按层打印，一眼确认。

### 3.3 验证而不启动

改完配置不想启动？先 dump：

```sh
dsh --profile demo --dump-config          # 分层最终配置（可加载的 YAML）
dsh --profile demo --dump-config-schema   # 每个字段的类型/默认值/描述
```

`--dump-config` 里每个源文件/层以注释标出（组合包按包名、profile/home 按文件路径、overlay 按绝对路径），`!!js` 表达式**原样渲染（不求值）**，输出本身是可再加载的 YAML 文档；它只组合配置，不启动应用，也不运行应用的命令行 provider，因此 dump 看不到 `--port` 这类应用 flag 的求值结果。`--dump-config-schema` 在 0.4.0 的行为与旧稿不同：它**不打印字段默认值表**，而是**导入**组合树中各插件的模块、收集声明的 schema，输出一份 JSON Schema 2020-12（描述 entry 列表、`patchList` 与插件 Config 投影）；收集期间不挂载插件、不求值 `!!js`，失败或不完整时 `x-cordis.complete` 为假并以退出码 1 结束。因为它会执行受信模块的顶层代码，**只对可信插件**使用。两条使用纪律：

- 输出里注释的路径、顺序与缩进不承诺跨版本字节稳定，别把 dump 结果喂给脚本做自动断言；要验证层是否生效，读关键行即可；
- 它证明"层生效了"，**不证明"运行时好使"**——比如 `!!js` 表达式求值失败只有启动时才看得到。

空的或只有注释的 patch 文件会让启动**直接失败**；想表达"这层没有行"，写 `[]`。如果用户层自己的 `cordis.patch.yml` 写坏了，可用 `dsh --profile <name> --dump-default-config` 只打印 bundles 层来确认默认组合本身没问题（它同时拒绝 `--patch`）。

## 四、配置热更新：两种粒度

改配置后发生什么，取决于**改的是哪一层**和**改了什么字段**：

```
改 profile / home / overlay 的 patch（配置层）
   → HMR 重组：受影响 Fiber: ACTIVE → UNLOADING → DISPOSED
              → 新 Fiber: PENDING → LOADING → ACTIVE（带着新 config）

改的只是 schema 标记为 volatile 的字段
   → 就地提交：apply 不重跑，新值写进运行中的引用
   → 发 loader/volatile-update 给宿主的 Fiber

改的是插件源码文件
   → 默认不发生（base 的 hmr 行是 root: []），配了 root 才会模块热替换
```

第一行有个前提：**该 profile 里 HMR 是启用的**。`dsh-base` 用 `disabled: !!js "!ctx.get('profileContext')"` 只在 profile 里启用它；0.4.0-rc.2 中 `dsh-headless`、`dsh-acp-app`、`dsh-sdk-app` 三个 bundle 的 YAML 都写了 `- id: hmr` + `disabled: true`，而 `dsh-sdk-preset` 又把它改回 `disabled: !!js "!ctx.get('profileContext')"`。`dsh-sdk-minimal` 是独立配置树，没有 base 的 `hmr` 行。也就是说：`web` 与 `sdk-preset` 默认带配置热重载，`headless`/`acp`/`sdk` 要重启；想给它们开，可在自己的 profile patch 里按 id 覆盖 `hmr` 行（`disabled: false` 并重述 `config`）。

第三种"就地提交"值得单独理解，因为它是"改了配置但行为没变"投诉的最大来源：

- volatile 是**按字段**声明的元数据。`cordis-plugin-loader/src/config/entry.ts` 的 `Entry.update` 只有在这些条件同时成立时才把它当 volatile-only：fiber 已存在且处于 `ACTIVE`；行的上下文原型未变（没有重挂载）；除 `config` 外的行选项都没变；`equalExceptVolatile(旧值, 新值, schema)` 为真（普通字段全部相等，只有 volatile 字段变化）。此时 Loader 调 `fiber.resolveConfig(raw)` 求候选值、用 `updateVolatile(ref, source)` 把新值写进运行中的引用，`apply` **不重跑**；普通字段一旦有变化就退回正常更新/重启；
- 你的插件若在 `apply` 里缓存了配置值（`const { topK } = config`），**即使字段是 volatile，你也读不到新值**——volatile 的契约是"每次使用时取当前值（`ref.get()`）"；解构会把当时的值拷进闭包，和引用脱钩；
- 想让自己的配置可热调，正确写法是把 `config` 对象留着，在动作发生时读 `config.topK`，而不是解构到闭包里；
- volatile-only 提交失败（候选值校验失败）时 Loader 记警告并保留旧的运行引用，原始配置仍为下次激活保留；不要把它当“改了 YAML 就一定生效”。

至于"改配置文件为什么不重启"——那是 HMR 的 profile 配置监听（`root: []` 时依然生效），配的是 `awaitWriteFinish: true`，约 2 秒稳定窗口后才触发。**保存后等两秒再判断**。

## 五、配置设计实战：以知识库插件为例

第 006 篇要实现知识库插件，先在这里把配置设计好（**先设计配置，再写代码**）：

```ts
export interface Config {
  /** 索引存储目录 */
  storageDir: string
  /** 每个文档块的目标字符数 */
  chunkSize: number
  /** 相邻块的重叠字符数 */
  chunkOverlap: number
  /** 检索默认返回条数 */
  topK: number
  /** 单文档最大入库字符数（超出截断） */
  maxDocChars: number
}

export const Config = Schema.object({
  storageDir: Schema.string().default('~/.dsh/kb-lite'),
  chunkSize: Schema.number().default(500),
  chunkOverlap: Schema.number().default(80),
  topK: Schema.number().default(5).volatile(),
  maxDocChars: Schema.number().default(200000),
})
```

对照三条原则自查：

- 路径、体积、条数都是部署相关 → 全部进 Config ✅
- 约束（默认值、类型）全部在 schema 表达 ✅
- 用户想改行为只动 yaml ✅

为什么只给 `topK` 标 `.volatile()`：它只在每次 `kb_search` 执行时被读取，改写后下一次检索立即用新值，不需要重建插件实例；而 `chunkSize`/`chunkOverlap` 只在 `kb_add` 时生效、`storageDir` 还绑着索引文件路径，它们变化时重启实例重新读入更可控。注意 volatile 只影响“普通字段不变、仅该字段变”的热提交；它不会让 `apply` 重跑，也不会重建闭包里已经捕获的旧值。

### 5.1 不启动也能验证：拿 `~standard` 写配置单测

配置校验本身是纯函数，可以脱离 DSH 运行时用 `node:test` 直接测 `Config`（下面的运行方式在 Node 24 的类型剥离下可行；**本次未实际执行**，因为工作区没有安装这套开发依赖）：

```ts
// test/config.test.ts —— 与 src 里的 Config 导出对照
import { test } from 'node:test'
import assert from 'node:assert/strict'
import { Config } from '../src/index.ts'

test('空配置填充全部默认值', () => {
  const r = Config['~standard'].validate({})
  assert.equal('issues' in r, false)
  assert.equal((r as { value: { topK: number } }).value.topK, 5)
})

test('错误类型产生 issue 而不是抛异常', () => {
  const r = Config['~standard'].validate({ chunkSize: 'abc' })
  assert.ok('issues' in r)
})
```

`~standard.validate` 是 Cordis 实际调用的入口：它把错误作为 `issues` 返回，Cordis 的 `resolveConfig` 再把它变成 `ValidationError`。所以单测里断言 issue 路径，就能在启动前覆盖“用户传错值”的分支；启动阶段的 `invalid config:` 日志只是同一份 issue 的另一种呈现。

## 六、常见坑

| 坑 | 症状 | 解法 |
|----|------|------|
| `Config` 导出普通对象 | 校验时 `Config['~standard']` 为 undefined，抛 `TypeError` | 导出 Schemastery schema（或同步 Standard Schema v1） |
| 覆盖行只写改动键 | `config` 整块被替换，其他键「神秘消失」或**静默回落默认值** | 重述 `config` 全部键（行上其他字段不写则保留；或只覆盖更窄的那一行） |
| 接口与 schema 不同名 | 配置不生效/类型丢失 | `interface Config` 与 `const Config` 同名导出 |
| 把密钥写进 patch 提交到 git | 泄露 | 密钥走环境变量/凭据库，patch 里只放非敏感默认值 |
| 可选字段不给默认值 | `config.x` 为 undefined 引发运行时报错 | schema 里 `.default()` 兜底 |
| 空 patch 文件 | 启动失败 | 写 `[]` |
| 在 `apply` 里解构 config | 改配置后行为不变（即使字段标了 volatile） | volatile 契约是"用时取值"；保留 `config` 对象，在动作发生时读 `config.x` |
| 以为改配置一定重载 | 有时生效有时不 | 区分 volatile 就地提交 / 普通重载 / 源码热替换 |
| 在 headless/acp/sdk 里等 HMR | 改了不生效 | 这些 bundle 显式 `disabled: true` 关了 HMR，必须重启；`sdk-preset` 才重新启用 |
| 在覆盖 patch 里写 `name` 想改名 | 名字断言失败或跳过 | 行 `name` 在覆盖 patch 里只是断言已有插件名；要换实现请改 `insert` 或改 profile 的 bundles |

## 七、练习

1. 给 hello 插件加 `greeting`/`excited`（boolean）/`repeat`（number）三个配置，用 `--patch` 传值验证；
2. 故意传一个错误类型（如 `repeat: "abc"`），观察 `invalid config:` 的逐条 issue 格式，体会「响亮失败」；
3. 写两个 patch 文件覆盖同一行，用 `--dump-config` 确认后者胜出；
4. 覆盖 `webserver` 行但**故意漏掉 `compression`**，用 `--dump-config` 看组合后的这一行变成了什么、再对照 `dsh-host-webserver` 的 schema 默认值——体会“按 id 覆盖字段 + config 整块替换 + schema 默认值”组合起来的隐蔽性（`--dump-config-schema` 只给 JSON Schema，不代入这次的具体取值）。

## 小结

- Config = 同名接口 + 同名 Schemastery schema（本机 3.21.0），默认值写在 schema；校验走同步 Standard Schema v1（`~standard.validate`），异步校验被 Cordis 显式拒绝，失败是 `ValidationError` + 逐条 issue；没有 `Config` 时原样透传；
- 四层加载顺序：bundles → profile patch → home patch → `--patch` overlay，后者胜出；带 `id` 的 patch **覆盖字段**，其中 `config` **整块替换、不深合并**——覆盖必须重述 `config` 的全部键，漏掉的键会静默回落默认值；`name` 是断言不是改名；匹配不到行的 patch 警告并跳过；
- 服务拦截元数据归 `Service.mergeIntercept` / `Service.resolveIntercept`（默认浅合并 `Object.assign`）；`Config.merge` 在 Cordis 4.3.0 中不存在；
- 配置变更三种粒度：volatile 就地提交（仅 ACTIVE fiber、仅 volatile 字段变）/ 普通重载 / 源码热替换（默认关闭）；`web` 与 `sdk-preset` 带配置 HMR，headless/acp/sdk 显式关闭；
- `--dump-config-schema` 输出的是 entry/patch 的 JSON Schema（会导入插件模块），不是字段默认值表；
- 配置错误要响亮：能进 schema 的约束不进代码；
- 下一篇讲生命周期：插件加载、卸载、自动清理的完整语义。

---

**系列导航**：[001 系列导读](/posts/tech/ai/agent/deepseek-harness-dev-001/) · [上一篇：002 环境搭建](/posts/tech/ai/agent/deepseek-harness-dev-002/) · [下一篇：004 生命周期](/posts/tech/ai/agent/deepseek-harness-dev-004/) · [原理篇参考：014 插件加载与热更新](/posts/tech/ai/agent/deepseek-harness-dev-014/)
