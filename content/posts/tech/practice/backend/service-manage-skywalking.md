---
title: "服务治理相关实践-skywalking"
date: 2025-07-01T09:25:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/实践/后端"]
tags: ["服务治理", "skywalking"]
---

## SkyWalking 全景解析：探针、采样、存储与生产落地

Apache SkyWalking 是面向微服务、云原生和容器环境的可观测性平台，核心能力包括分布式追踪、指标聚合、拓扑、告警、日志关联和性能剖析。本文把“它如何工作”与“生产如何配置、升级和验证”放在一起讲，并区分三类容易混淆的机制：Agent 端采样、OAP 入库采样、存储层尾部采样。

**截至 2026-12 核对**：Apache SkyWalking APM 最新版本为 **11.1.0（2026-11-06）**；当前 Java Agent 文档版本为 **9.8.0**，支持 JDK 8–25。SkyWalking 10.2.0 已永久移除 H2 存储，11.1.0 将 OTLP 追踪默认原生存储（`otlpTraceStorage: otlp`），OAP 与 BanyanDB 存在版本兼容约束。升级前必须以目标版本的 Release Notes、下载页和兼容表复核，本文的具体参数不能跨大版本照搬。

### 一、总体架构：四个组件，三个边界

| 组件 | 职责 | 生产关注点 |
| :--- | :--- | :--- |
| 探针/Agent/SDK | 在应用、网关、浏览器或 OpenTelemetry SDK 中生成遥测并上报 | 语言与框架覆盖、字节码增强开销、版本匹配、采样率、PII |
| OAP（Observability Analysis Platform） | 接收、分析、聚合、关联、告警、提供查询接口 | gRPC/HTTP 端口、JVM、集群协调、存储连接、自身监控 |
| Storage | 保存 traces、logs、metrics、metadata、records | 选型、容量、副本、TTL、索引与查询性能、备份 |
| UI | 拓扑、Trace、指标、日志、告警展示与查询 | 访问控制、版本与 OAP 匹配、不能裸露公网 |

**截至 2026-12**，11.x 的 Java Agent 仍以自动字节码增强为特色，但“无侵入”只适用于已有插件覆盖的框架和调用方式；跨线程、自定义 RPC、异步消息、虚拟线程、业务语义标注常需手动埋点或扩展插件。Python、Node.js、Go 等语言的接入方式不同；也可以直接用 OpenTelemetry SDK/Collector 走 OTLP，不必强行安装 SkyWalking 语言 Agent。11.1.0 的发布说明指出，OTLP 追踪设置 `service.layer=OTLP_GENERAL` 后，OAP 可以通过 Trace Analysis Language（TAL）从 span 生成服务、实例、端点指标和拓扑；这属于 11.x 的新能力，旧版本不能照抄该结论。

11.x 原生 UI 之外还出现了 Horizon UI。部署时以目标发行包实际包含的 UI 为准，不把某个旧 Docker Compose 文件名当作版本契约。

### 二、数据如何流动

#### 1. 接入协议与端口

当前 OAP 默认常用端口：

| 端口 | 协议 | 用途 |
| :--- | :--- | :--- |
| `11800` | gRPC | Agent、OTLP/gRPC 上报 traces/metrics/logs，以及集群通信的一部分 |
| `12800` | HTTP/HTTPS | 查询 API、OTLP/HTTP（`/v1/traces`、`/v1/metrics`、`/v1/logs`）等 |
| `8080` 等部署映射端口 | HTTP | UI 或网关映射，具体取决于安装方式，以实际部署为准 |

默认端口可以通过配置或容器映射改变，因此排障时先确认真实 service/pod 与端口，再检查网络策略、mTLS 和认证，不把 `11800/12800` 写死在所有环境。

#### 2. Traces：Segment、Span 与 Trace

Trace 是一次分布式请求的完整调用树，由多个服务中的 Segment 组成。一个 `SegmentObject` 通常承载一个线程内的若干 Span；Segment 有全局 `traceId`、自身 `traceSegmentId`，Span 在 Segment 内按 `spanId` 和父子引用关联。跨服务时通过 `sw8` 或兼容的 W3C Trace Context 传递上下文；异步 MQ、线程池、批量消费需要额外的引用或上下文传播，才能避免链路断裂。

OAP 收到 Segment 后提取服务、实例、端点、状态、延迟和依赖，交给指标聚合与查询存储。**Trace 数据用于保留明细，聚合指标用于看趋势和告警，两者不能互相替代：**采到少量 Trace 仍可聚合指标，但没有 Span 的请求不会自动出现在调用链明细中。

#### 3. Logs：结构化与关联

OAP 可接收 Agent 上报的日志、文件采集日志、OTLP 日志等。要在 UI 中从 Span 跳到日志，关键是保留对 `traceId`、`traceSegmentId`、`spanId` 的关联：

- Java Agent 通过日志框架插件把上下文放进日志事件或 MDC；
- Agent 的 gRPC log reporter 会在日志事件中携带 trace/segment/span，无需再从纯文本中猜；
- 文件日志或第三方日志由采集器发送到 OAP 时，需要正确的服务名、时间戳、trace 字段；LAL 可解析并抽取字段，但解析规则依赖具体日志格式；
- OTLP 日志可携带原生 `TraceId`/`SpanId`，比在文本里正则抽取可靠。

##### 日志与 Span 的 MDC 关联示例

Java Agent 的 Logback 插件使用小写 `tid`。只有在引入与 Agent 匹配的 `apm-toolkit-logback-1.x` 并配置 MDC Layout 后，`%X{tid}` 才能稳定输出：

```xml
<encoder class="ch.qos.logback.core.encoder.LayoutWrappingEncoder">
    <layout class="org.apache.skywalking.apm.toolkit.log.logback.v1.x.mdc.TraceIdMDCPatternLogbackLayout">
        <Pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%X{tid}] [%thread] %-5level %logger{36} - %msg%n</Pattern>
    </layout>
</encoder>
```

旧版插件曾依赖全局 Converter 注册，顺序相关；9.8.0 起 Logback Layout 在各自 logging context 注册转换词。若使用 Logback 1.6.x，工具包也需 9.8.0 及以上；Logback 1.5.13 存在上游回归，官方建议升级到 1.5.14+，或在普通 encoder 中显式声明 `conversionRule`。这些是日志关联能否生效的前置条件，不是“加了 `%X{TID}` 就一定出现”的配置细节。

**隐私边界**：日志正文、Span tag、HTTP 参数都可能被 OAP 存储并被有权限的人查看。生产必须限制日志中的密码、token、 Cookie、身份证、银行卡、支付指令原文；在 Agent/Collector 侧做脱敏和丢弃，不把治理平台当成敏感数据仓库。

### 三、采样：三种机制解决三个不同问题

采样是容量治理的核心，但“采样”一词在 SkyWalking 里至少有三个位置。混在一起会导致看似只保存 10% Trace，实际仍产生 100% 分析或相反的错误结论。

#### 1. Agent 端限流采样

Java Agent 当前参数是 `agent.sample_n_per_3_secs`（环境变量 `SW_AGENT_SAMPLE`），不是旧资料里常见的 `sampler.percentage`。官方语义是“每 3 秒最多采样 N 个 TraceSegment”；默认值为负，负值或 0 表示该限流器关闭，**此时所有 TraceSegment 都会上报，而不是停止采集**。例如：

```properties
# 每个应用实例每 3 秒最多采样 20 个 TraceSegment；不是 20%。
agent.sample_n_per_3_secs=20
```

它按 Agent 实例计数，不是全局比例，也不保证按业务维度均匀。入口 Agent 决定的采样标志会通过上下文传播，所以后续服务通常跟随入口决定；跨线程或入口多 Segment 的场景需要关注传播是否完整。降低该值能减少序列化和网络开销，但基于 Trace 计算的 QPS、错误率、P99 也只是“被采样样本”的统计，流量有偏时会失真，不能直接当作真实业务 SLO 的全量口径。需要全量指标时，应使用独立的 Metrics（JVM/业务计数器、OTel metrics 或网关指标），而不是过度依赖低比例 Trace。

#### 2. OAP 入库采样（服务端采样）

OAP 的 `agent-analyzer` 模块通过 `traceSamplingPolicySettingsFile` 指向采样策略，典型内容如下：

```yaml
default:
  rate: 10000        # 精度 1/10000；10000 = 100%
  duration: -1       # 毫秒；-1 表示不按慢请求额外保留
# services:
#   - name: checkout-service
#     rate: 1000     # 10%
#     duration: 10000
```

`forceSampleErrorSegment` 默认 `true`，错误 Segment 忽略采样率保留；`duration` 达到阈值也会保留慢 Segment。官方文档强调：**服务端采样在分析之后只影响明细存储，服务/实例/端点/拓扑指标仍保持原有统计精度**；但所有 OAP 实例应使用相同策略，否则同一条 Trace 的不同 Segment 可能落到不同实例，导致链路断开。错误/慢请求很多时，实际保留率会明显高于 `rate`，容量规划要把这部分算进去。

#### 3. BanyanDB 尾部采样

BanyanDB 提供 trace tail sampling，可在 trace 写盘后的压缩阶段基于整条 Trace 决策是否保留，从而回收已写存储。它与 OAP 服务端采样是两道独立闸门，同时开启会让保留率相乘。尾部采样适合“先看完整 trace 再决定保留哪些”的场景，但存储峰值仍会先发生；是否启用、配置规则及支持版本以目标版本 BanyanDB 文档为准。

#### 4. 强制采样/按需追踪：正确做法与旧说法

旧稿中的 `sw8-force-sampling: 1` 不是官方协议头，照抄不会触发强制采样。官方的 `sw8` 头包含 sample 标志（0/1）及 traceId、parentSegmentId、parentSpanId、服务、实例、端点、目标地址等；`sw8-x` 的第一个字段表示 tracing mode（1 表示 `skipAnalysis=true`，是跳过分析，不是强制采样）。官方 Agent 自监控中 `created_by=propagated` 指下游收到带 sample=1 的合法 `sw8` 后创建了上下文，这才是“上游强制采样”的含义。

落地时有两条路径：

1. **在受控的入口内部触发**：由已接入 SkyWalking 的内部服务通过 Toolkit 创建带采样标志 1 的入口上下文，或由上游 Agent 重放一次带合法 `sw8` 的请求。请求上下文必须由可信调用链生成，不能让外部用户随意构造。
2. **不要把“某个业务请求”当成私有调试开关**：强制采样只决定是否保留追踪和相应日志关联，不会自动把该请求的 INFO 日志全量送到 OAP。日志是否采集、是否与 Trace 关联，取决于 logback appender、日志级别、LAL、采集量和存储策略。

如果测试/调试链路需要完整 Trace，优先在测试环境 100% 采样，或使用 OpenTelemetry Collector 的尾部采样/过滤策略；生产不要给公网入口开放任意 `sw8` 注入。SkyWalking 安全公告明确：来自不可信网络的 `sw8`、`sw8-x`、`sw8-correlation` 必须校验或在网关剥离，否则调用者可以污染追踪、伪造依赖、放大数据或把恶意字符串带入 UI。确需保留外部客户端追踪的，只在受控边界按白名单格式验证。

#### 5. 采样配置检查表

- Agent 先确认是否设置了 `agent.sample_n_per_3_secs`，以及所有 Pod 环境变量是否一致；
- 服务端策略是否由所有 OAP 实例加载同一份动态配置；
- 错误/慢请求保留与容量告警是否联动；
- BanyanDB 尾部采样与 OAP 采样不要无意叠加；
- 监控 Agent 自身的 dropping/sampling 指标和 OAP 接收速率；
- 使用业务侧的 Metrics/日志总量验证采样估算是否仍然可信。

### 四、存储模型：索引、行、TTL 与容量

#### 1. 可插拔存储与当前选择

当前官方文档列出的生产存储包括 BanyanDB、Elasticsearch/OpenSearch、MySQL/PostgreSQL 及其兼容数据库。BanyanDB 是 SkyWalking 原生存储，默认配置以 BanyanDB 为参考；Elasticsearch/OpenSearch 适合大规模、已具备运维体系的场景，但内存、分片和副本成本高；MySQL/PostgreSQL 适合中等规模、低采样率、已有关系型数据库运维能力的团队。**H2 从 10.2.0 起永久移除**，不能再把单机 H2 当作生产或容器化部署的基线，也不应引用旧的 `startup.sh` 内置库方案作为生产方案。

#### 2. Elasticsearch/OpenSearch 索引

截至 11.1.0，文档给出的默认索引命名如下；弹性查询时用索引模板/别名，不把日期写死：

| 索引模式 | 内容 |
| :--- | :--- |
| `sw_management` | UI、仪表盘、菜单、剖析策略等管理数据 |
| `sw_metrics-all-${day-format}` | OAL/MAL 聚合指标及服务、实例、端点元数据 |
| `sw_segment-${day-format}` | SkyWalking 原生 Trace Segment |
| `sw_log-${day-format}` | 服务端采集的日志（不含浏览器日志） |
| `sw_browser_error_log-${day-format}` | 浏览器错误日志 |
| `sw_zipkin_span-${day-format}` | Zipkin 格式 Trace |
| `sw_records-all-${day-format}` | 慢 SQL、Agent 剖析、eBPF 剖析等采样记录 |

Segment 文档保存 `traceId`、`segmentId`、服务/实例/端点标识、起止时间以及编码后的 segment 数据；日志文档保存日志体、时间、服务上下文和关联 ids。Trace 与日志的关联依赖 `traceId` 及 Segment/Span 字段，索引按天滚动，跨天查询要覆盖目标日期范围。旧稿里的 `sw_service_resp_time_day` 等以单独索引存某类指标的命名，不能当成当前 11.x 的默认结构。

#### 3. BanyanDB 数据模型

BanyanDB 把数据组织在 group 中，group 的 catalog 决定资源类型：`MEASURE` 保存指标数据点，`STREAM` 保存日志/记录类数据，`TRACE` 保存追踪，`PROPERTY` 保存元数据。标签（tag）是可索引的键值，field 保存值；索引规则决定哪些 tag 可被高效过滤。旧稿把模型简化为“TimeSeries + KeyValue、Stream/Measure 对应 Trace/Log”，与当前官方定义不一致。

OAP 10.2+ 的 BanyanDB 连接配置位于独立的 `bydb.yaml`（环境变量以 `SW_STORAGE_BANYANDB_*` 为主）：单机填数据节点地址，集群填 liaison 节点地址，默认端口 `17912`；OAP 与 BanyanDB 的 API 版本不兼容时 OAP 启动会失败，11.1.0 的兼容 API 线为 `0.11`。BanyanDB 的 TTL 使用 group 的 segment interval、TTL、warm/cold stage 配置，**不会使用**通用 OAP 配置里的 `recordDataTTL`/`metricsDataTTL`；因此换了存储后不要只修改旧参数就以为保留期生效。

#### 4. TTL 与容量估算

通用 OAP 的 `recordDataTTL` 默认 3 天、`metricsDataTTL` 默认 7 天；BanyanDB 需在其 `storage.banyandb`/group 配置中设置对应保留期。它们只是默认值，不是法律或业务要求。按信号分层通常更省钱：

| 数据 | 起点建议 | 说明 |
| :--- | :--- | :--- |
| Trace 明细 | 3–7 天，按流量和排障需求调整 | 可按错误/慢请求额外保留或入冷存储 |
| 日志 | 7–14 天，或更短 | 与日志平台去重，避免 OAP 和日志平台重复存一份 |
| 指标（聚合） | 30–90 天或更长 | 体积相对小，支持趋势和容量规划 |
| 审计/剖析记录 | 按合规与需求 | 与日志保留策略分开 |

容量粗算：`日原始增量 ≈ 每秒保留的 Segment 数 × 平均编码后 Segment 大小 × 86400 × (1 + 索引/副本开销)`。例如每秒 1,000 个 Segment、每个编码后 4KB，仅原始负载约 346GB/天，再乘副本和索引后可能达到 TB 级；如果这个量只看 QPS 而忽略 trace 的 span 数、tag 大小和日志，就会严重低估。生产中应按“采样后的实际保留率”压测，监控 OAP bulk 拒绝、存储写入延迟、磁盘水位和查询 P99。

### 五、部署与接入：当前版本的最小正确步骤

#### 1. 选择拓扑

- **体验/功能验证**：按官方 Quick Start 脚本或 Docker 文档启动 OAP + BanyanDB/Elasticsearch + UI，数据不承载生产流量。
- **中小规模**：OAP 多副本、共享一个生产级存储；UI 置于内网网关后；根据现有运维能力选 BanyanDB 或兼容的 SQL/ES 存储，不把 H2 作为回退。
- **大规模**：独立 OAP 集群和存储集群，按信号拆分接收/查询负载时先核对官方版本支持与通道；使用 Kubernetes/Helm、负载均衡、集群协调后端（Kubernetes、Consul、ZooKeeper 等受支持方式）和独立监控。

官方当前 Docker 文档提供了一个带存储选择的 one-liner 脚本（BanyanDB 或 Elasticsearch），并给出直接运行 `apache/skywalking-oap-server` 的方式。脚本包含下载和执行，执行前应审阅内容并把版本固定在组织批准的镜像/制品上，不跟随 `latest` 漂移。

#### 2. Java 应用接入

将 Agent 目录放在容器镜像中固定路径；`-javaagent` 在 `-jar` 之前。用系统属性或环境变量覆盖名称与后端，不直接修改发行包里的默认配置：

```bash
java \
  -javaagent:/opt/skywalking-agent/skywalking-agent.jar \
  -Dskywalking.agent.service_name=checkout-service \
  -Dskywalking.collector.backend_service=oap.skywalking.svc:11800 \
  -jar app.jar
```

`agent.service_name` 是同一服务的所有实例共享的逻辑名，而不是每个 Pod 的唯一名字；实例由 agent 自动识别。命名规范应体现业务域和环境，例如 `prod-payment-api`，改动名称会被 OAP 视为新服务，历史仪表盘会断裂。后端地址应使用集群内 DNS 和多个副本的负载均衡，不要把单个 `127.0.0.1` 带进容器。

Agent 版本要与 OAP 兼容，并锁定在镜像构建中；升级 Agent 或 OAP 前先在预发验证插件对新框架、JDK、虚拟线程、Netty、gRPC、Kafka/数据库驱动的增强行为。启用 Agent 后关注 CPU、GC、元空间、启动时间、日志异常、发送队列丢弃和重试，不要把“接入后变慢”归结为玄学，用前后对照压测给出结论。

#### 3. 认证、TLS 与网络

Agent 到 OAP 的 gRPC、UI 到 OAP 的查询、OTLP HTTP 都应按网络信任级别做 TLS 和认证。`agent.authentication` 与后端接收端配置要成对启用；token 是匹配式认证，不能代替 TLS 和网络隔离。安全公告特别要求：

- OAP、UI、Agent 默认只应对运维网络可达；不要把 `11800/12800` 直接暴露公网；
- 11.x 的 admin-server 默认监听 **17128（HTTP）** 和 **17129（admin gRPC）**，用于运行时规则热更新、DSL 调试等，**默认没有内置认证**；这两个端口不能暴露到公网或普通 Agent 网络，应该通过受控跳板机/网关访问，或不需要时关闭；
- OAP 对遥测字段默认信任。所有日志正文、Span tag、endpoint 名、指标标签在进入 OAP 前要做长度、类型、字符和业务白名单校验；防 XSS/RCE 与高基数，靠入口网关/Collector/sidecar，而不是假设 OAP 自动清洗；
- 浏览器、移动端等公网客户端上报端点默认接受无认证请求，必须单独限流、鉴权和隔离，不与内部 OAP 接收端口混用。

### 六、告警、自监控与故障定位

#### 1. 先监控可观测性平台自身

把 OAP 的 JVM 堆、GC、线程、gRPC/HTTP 接收速率、丢弃数、bulk 失败、查询延迟、存储连接、告警投递延迟接入独立监控；存储侧监控磁盘、写入拒绝、分片/节点、段合并和 TTL 删除。OAP 自己不可用时，告警可能也发不出去，因此要有独立的存活检查和合成监控。

#### 2. 告警规则要有“可行动性”

告警规则（如 `alarm-settings.yml` 及对应动态配置）应围绕用户/业务信号设计：入口错误率、端点 P95/P99、服务 SLA、实例持续离线、消息消费延迟、数据库慢查询等。每条规则要有阈值持续时间、适用服务、严重级别、责任人和处理链接；避免对瞬时抖动按秒级触发。阈值是起点，应结合流量周期、重试风暴和采样方式调整。

#### 3. 排障路径

1. 从服务拓扑/入口指标确认影响范围和开始时间；
2. 用同一 traceId 对齐入口、下游、DB/MQ 和日志，不把时间相近的 Trace 误当同一次请求；
3. 看错误 Span 的标签、异常事件、peer.service、DB 语句摘要和 MQ 上下文；
4. 若 Trace 未采样，使用服务指标、网关日志或其他系统补齐证据；不要因 UI 没有一条明细就断言请求未发生；
5. 修复后验证错误率恢复、慢调用消失、消费者 lag 回落，并保留复盘所需证据（注意脱敏）。

### 七、升级、兼容与迁移

#### 1. 版本协同

SkyWalking 的 OAP、UI、Java Agent、BanyanDB 是独立发布物，不能只升级一个组件就假定全部兼容。升级前至少核对：

| 项目 | 核对内容 |
| :--- | :--- |
| OAP ↔ Storage | BanyanDB API 兼容版本；ES/OpenSearch、MySQL/PostgreSQL 驱动和 schema 初始化兼容性 |
| OAP ↔ UI | 图表模板、菜单、查询协议与发行包是否匹配 |
| Agent ↔ OAP | 语言 Agent 版本、协议兼容表；多语言 Agent 分别核对 |
| 数据 | 旧数据是否可读、索引模板是否需要迁移、TTL 与留存策略是否改变 |
| 运行时 | JDK、Kubernetes、Ingress、服务网格、OTLP/Collector 版本 |

#### 2. 10.x → 11.x 的关键变化

- **H2 已在 10.2.0 移除**：从旧版本迁移时，先建立生产存储并验证 schema，再迁移 OAP；没有 H2 自动回退。
- **11.1.0 默认原生保存 OTLP traces**（`otlpTraceStorage: otlp`）；保留旧行为可显式设 `zipkin`，但这影响 TraceQL/OTLP 查询路径与升级后的告警/看板，需要回归。
- **OAP 与 BanyanDB 的版本兼容是硬约束**：11.1 兼容 API 0.11；版本不匹配时 OAP 启动失败，不要只改版本号绕过。
- **安全面扩大**：11.x 的 admin API 能动态注册规则和读取调试载荷，默认无内置认证；升级时同步收紧网络策略、审计和权限。

#### 3. 升级流程

1. 在预发复现生产版本矩阵和采样配置，备份元数据、规则、仪表盘配置和存储快照（不同存储的备份方式不同）；
2. 先升级存储/兼容组件（按官方顺序），再滚动升级 OAP；一次只变更一类组件，观察错误率、数据延迟和查询；
3. 升级 Agent 时按服务灰度，比较前后吞吐、CPU、GC、Trace 连贯性和日志关联；
4. 准备回滚：保留旧镜像与存储快照，明确回滚时 schema 是否向后兼容；不要假设新版本写入后旧 OAP 一定能读；
5. 升级完成后检查 UI 新模板、历史查询、告警通道、OTLP/TraceQL 查询和存储 TTL，确认旧数据未被意外清理。

### 八、替代与组合：不要只问“用不用 SkyWalking”

| 方案 | 强项 | 代价/边界 |
| :--- | :--- | :--- |
| SkyWalking 原生 Agent + OAP + BanyanDB/ES | 自动探针覆盖广，拓扑/指标/Trace/日志关联一体化，开箱即用的 APM 体验 | 需要运维 OAP/存储与 Agent 插件兼容，自定义语义需埋点 |
| OpenTelemetry SDK + Collector，后端用 SkyWalking OAP | 厂商中立的埋点与处理管线，OTLP 统一 traces/metrics/logs，可同时导出多个后端 | 各语言自动埋点成熟度不同，Collector 处理链和资源属性需治理；11.1 的 OTLP 指标/拓扑能力需设置 `service.layer=OTLP_GENERAL` 并核对版本 |
| Prometheus/Grafana + Tempo/Jaeger + Loki | 指标、Trace、日志各自生态强，查询与团队已有体系易融合 | 多系统关联、权限和成本治理复杂，需统一 traceId/资源属性与仪表盘 |
| 只做 Metrics（Prometheus/OTel） | 成本低、告警稳定、适合 SLO 与容量管理 | 缺分布式调用细节，难以定位单次请求在哪个 span 失败 |

**选择建议**：已有成熟 Prometheus/Grafana 和日志平台的团队，可以用 OpenTelemetry 作为统一埋点层，把 traces 送到 SkyWalking OAP 或独立 trace 后端，避免重复采集；没有专门可观测团队的中小团队，直接采用 SkyWalking 官方发行包能更快获得端到端视图。无论选哪条路，采样、TTL、PII 脱敏、访问控制和升级演练都是自己的责任，不由某个开源组件自动接管。

### 九、生产上线清单

- [ ] 目标版本、Agent 版本、存储版本和 JDK/框架矩阵已锁定并记录兼容依据；
- [ ] H2 不进入任何生产或预发配置；BanyanDB/ES/SQL 的 schema、账号、TLS、备份和容量已验证；
- [ ] OAP `11800/12800` 只在内网可达；`17128/17129` admin 端口关闭或置于受控管理网；
- [ ] Agent service_name 遵循命名规范，后端地址使用多副本服务发现，探针镜像版本可追溯；
- [ ] 明确 Agent 采样、OAP 入库采样、BanyanDB 尾部采样的组合；错误/慢请求保留和容量告警联动；
- [ ] 日志关联使用正确的插件/Layout 与 `tid` 字段，日志正文、Tag、endpoint、HTTP 参数完成脱敏；
- [ ] Trace、日志、指标三层 TTL 与容量预算已确认，磁盘水位、bulk 拒绝和查询延迟有告警；
- [ ] OAP 自身可观测性、告警通道和值班责任明确；
- [ ] 升级/回滚演练覆盖存储兼容、schema、旧数据、UI 模板和 Agent 灰度；
- [ ] 用模拟请求验证：未采样请求是否仍有指标、错误是否保留、强制采样是否符合预期、外部伪造跟踪头是否在网关被拦截。

### 十、常见故障定位矩阵

可观测平台“没有数据”通常不是单一组件故障。按照“应用是否产生 -> Agent 是否接收/发送 -> OAP 是否接收/分析 -> 存储是否写入 -> 查询是否读到”的顺序排查，避免一上来重装 Agent。

| 现象 | 优先检查 | 常见根因与验证 |
| :--- | :--- | :--- |
| 应用列表没有服务 | `-javaagent` 是否在 `-jar` 前、Agent 日志是否启动、service_name 是否为空、OAP 地址与端口 | 启动参数被脚本覆盖；容器内 `127.0.0.1` 指向自身；旧 Agent 与 JDK/框架不兼容。先在单实例开启调试日志验证握手，再扩到全部 |
| UI 有指标、查不到 Trace | Agent/服务端采样、Trace TTL、目标 OTLP 存储模式、查询时间范围 | 服务端采样率过低，或错误保留外的正常 Trace 已被丢弃；升级 11.1 后仍按旧 Zipkin 查询/索引假设验证；检查存储中实际索引或 BanyanDB group 是否有新数据 |
| Trace 断在网关或异步线程 | 网关/代理是否透传并识别 `sw8`/W3C 头、线程池/CompletableFuture/响应式上下文传播、MQ 生产者消费者引用 | 上游服务名归并错误、W3C 与 SkyWalking 头混用、边缘剥离追踪头；对同一请求核对各段的 traceId 与 parent 引用 |
| 日志存在但 Span 中没有关联 | 日志插件版本与 Layout、`%X{tid}` 大小写、gRPC reporter、LAL 规则、日志时间和 service 名 | 仍用 `%X{TID}` 或未引入 toolkit；文件日志没有正确抽取/上报 traceId；时间戳时区或精度偏差过大。用一条固定 traceId 的测试日志验证完整链路 |
| OAP 日志正常但启动不就绪 | BanyanDB API 版本、targets、TLS/凭据、ES 集群健康、schema 初始化 | 典型是 BanyanDB 版本与 OAP 不兼容（11.1 对应 API 0.11），或网络仅通端口但凭据错误；查看启动早期 ERROR，不只看下一条“started” |
| 指标突然缺失或断崖 | Agent 采样变更、错误/慢请求激增、OAP 接收限流、bulk 写入失败、存储磁盘水位 | 服务端采样只在分析后影响明细，不会减少正常聚合；若指标缺失，重点查接收与写入链路。ES 的 `_bulk` 可能 HTTP 200 但 item 被拒，需看 OAP 错误日志和集群写拒绝指标 |
| OAP CPU/内存升高、查询变慢 | 高基数 endpoint/tag（用户 ID、订单号、URL 全路径）、大时间跨度查询、Trace 查询无过滤、并发导出 | 配置端点分组/参数化，禁止把身份证、令牌、完整路径当标签；限制查询时间窗与返回量，扩容前先找基数来源 |
| 告警未发送或延迟 | 告警规则文件是否加载、通道鉴权、出口网络、规则状态、webhook 超时 | 规则阈值长时间不满足、服务名/标签不匹配、通道被限流；11.1 对 HTTP 告警 hook 有整体超时并暴露投递指标，可用其确认失败原因。独立合成探针验证告警链路 |
| 升级后历史看板或 OTLP 查询异常 | OAP/UI 版本、索引模板、11.1 原生 OTLP 存储开关、TraceQL/TAL 规则 | 旧查询假设与 native/zipkin 存储不一致；schema 或 API 不兼容；回滚方案未验证。先在预发按升级手册重放查询 |

### 十一、上线前的最小验证步骤

1. **静态配置检查**：确认镜像/Agent 版本固定、`collector.backend_service` 是集群内可解析地址、`agent.authentication` 与 OAP 配置一致、没有把 admin 端口映射到公网；检查 H2 不在任何环境配置中出现。
2. **单实例金丝雀**：选一个低风险实例，部署 Agent 后观察 15 分钟 CPU、GC、启动时间、Agent 日志中的连接/丢弃错误，并验证服务名、实例名、版本、进程属性在 UI 中正确。
3. **一条已知 Trace 的端到端核对**：发起带唯一业务标识的测试请求，先查入口 Span，再核对下游 Span、错误状态、日志关联和同一 `traceId`；异步链路另做一次跨线程/MQ 测试。
4. **采样语义验证**：临时在预发关闭 Agent 采样（负值或 0），确认服务端采样生效时指标不降、正常 Trace 按策略保存、错误和慢 Trace 按规则保留；恢复配置后再检查实际入库量与预算一致。
5. **故障注入**：断开 Agent 到 OAP 的连接，确认应用继续工作、Agent 队列有界且不会无限占内存；断开 OAP 到存储，确认 OAP 行为和恢复策略符合预期；恢复后校验补发数据没有重复计费式副作用（观测数据允许重复，指标聚合需按官方语义处理）。
6. **权限与内容审计**：从未认证网络尝试访问 OAP、UI、admin 端口，应被网络策略拒绝；在测试日志中故意放入 token 样式字符串，确认脱敏生效且 UI 不显示敏感内容。
7. **容量与升级演练**：用生产等价的 trace/log 样本压测采样后实际写入量，观察存储磁盘、OAP bulk 失败与查询 P99；按“存储 -> OAP -> Agent”顺序演练一次滚动升级和回滚，记录各阶段检查点。

这些步骤不需要部署复杂压测平台，但必须保留每一步的请求标识、时间窗口、截图/查询结果和配置版本；只有 UI 能看到拓扑还不够，能够证明某条请求、某类错误、某次采样和某次升级前后行为一致，才算把 SkyWalking 真正接入生产。

### 参考资料

- [Apache SkyWalking Downloads（含版本与日期）](https://skywalking.apache.org/downloads/)
- [Release Apache SkyWalking APM 11.1.0（2026-11-06）](https://skywalking.apache.org/events/release-apache-skywalking-apm-11.1.0/)
- [SkyWalking Java Agent：Setup（9.8.0 文档）](https://skywalking.apache.org/docs/skywalking-java/latest/en/setup/service-agent/java-agent/readme/)
- [SkyWalking Java Agent：Configuration Properties](https://skywalking.apache.org/docs/skywalking-java/latest/en/setup/service-agent/java-agent/configurations/)
- [SkyWalking：Trace Sampling at server side](https://skywalking.apache.org/docs/main/v11.1.0/en/setup/backend/trace-sampling/)
- [SkyWalking：Security Notice（OTLP/headers/admin ports）](https://skywalking.apache.org/docs/main/v11.1.0/en/security/readme/)
- [SkyWalking：BanyanDB Storage](https://skywalking.apache.org/docs/main/v11.1.0/en/setup/backend/storages/banyandb/)
- [SkyWalking：Elasticsearch and OpenSearch Storage](https://skywalking.apache.org/docs/main/v11.1.0/en/setup/backend/storages/elasticsearch/)
- [SkyWalking：TTL](https://skywalking.apache.org/docs/main/v11.1.0/en/setup/backend/ttl/)
- [SkyWalking：Cross Process Propagation Headers Protocol](https://skywalking.apache.org/docs/main/v11.1.0/en/api/x-process-propagation-headers-v3/)
- [SkyWalking：Docker Images 与 Quick Start](https://skywalking.apache.org/docs/main/v11.1.0/en/setup/backend/backend-docker/)
- [SkyWalking Java Agent：Logback 插件](https://skywalking.apache.org/docs/skywalking-java/latest/en/setup/service-agent/java-agent/application-toolkit-logback-1.x/)
- [BanyanDB：Data Model](https://skywalking.apache.org/docs/skywalking-banyandb/v0.11.2/concept/data-model/)

相关阅读：[SSO 与 OIDC 的身份边界](/posts/tech/practice/backend/sso-system/)
