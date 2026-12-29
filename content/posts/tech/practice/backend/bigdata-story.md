---
title: "大数据技术演进"
date: 2025-08-19T11:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
featured: false
categories: ["技术/实践/后端"]
tags: ["大数据"]
---

## 大数据技术演进：一条约束变化驱动的路线

把大数据史讲成“MapReduce 慢，所以 Spark 用内存；Spark 慢，所以 Flink 流处理”会掩盖真正的工程问题。每一种系统都在回答：数据有多少、允许延迟多大、是否需要更新和随机访问、故障如何恢复、资源与成本怎么约束、结果给谁消费。下面用“仓库、流水线和中央厨房”的比喻串起技术，再标出比喻不能替代的边界。截至 2026-12 核对，具体接口、默认值和版本支持以 [Hadoop](https://hadoop.apache.org/docs/stable/)、[Spark](https://spark.apache.org/docs/latest/)、[Flink](https://nightlies.apache.org/flink/flink-docs-stable/) 的稳定文档为准。

## 第一幕：数据大到一个工人干不完

### HDFS：切块、复制与元数据

大文件被切成块，分散到多台 DataNode；块大小是可配置值（常见默认 128 MB，不等于每个文件占满 128 MB），副本数也可配置（常见默认 3）。NameNode 保存命名空间、块到 DataNode 的映射等元数据，并协调复制和恢复；DataNode 保存实际块。某台机器故障后有副本可读，NameNode 检测并调度副本补足，但复制不是“立刻完成”，需要时间、带宽和源副本可用。大量小文件会压低单块有效利用率并压垮 NameNode 元数据与 RPC，不等于“总容量够就没事”。

它适合一次写入、多次读取的大文件顺序访问。随机写、频繁小修改、低延迟点查不是 HDFS 的主场；删除和副本恢复也有成本。参考 [HDFS Architecture](https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html)。

### MapReduce：移动计算，按 key 重新分发

按书统计词频时，每个 Mapper 只处理本地分片，产生中间键值对；Shuffle 按 key 分区、排序，Reducer 拉取属于自己分区的数据再聚合。Combiner 是可选的本地预聚合，不能替代正确性，也不保证执行次数。

Map 输出通常先写环形内存缓冲区，超过阈值会 **spill 到本地磁盘**，Map 结束前合并排序；Reducer 通过 HTTP 拉取多个 Map 的分区，再归并。不是“每个中间结果都必定落盘”，也不是“完全不依赖磁盘”。Shuffle 的序列化、落盘、网络和倾斜是大作业的重要成本，尤其遇到热点 key 时，加机器未必解决单个 reducer 过载。

### Hive：把 SQL 带进批处理

Hive 早期把 SQL 主要编译成 MapReduce 作业，靠 Metastore 管理表、分区、Serde 等元数据；今天也可使用 Tez、Spark 等引擎，并非只能生成 MapReduce。它擅长声明式离线批处理，不等于交互式秒查；分区/分桶和文件布局决定能否裁剪数据，执行引擎决定速度。用户不必会 Java 就能分析，但仍需理解数据模型、倾斜与资源。

## 第二幕：反复读写磁盘太慢

### Spark：内存与磁盘并用，DAG 减少不必要落盘

Spark 的 RDD 是不可变、分区、可并行操作的数据集合；转换形成血缘和 DAG。“内存计算”意味着尽量让中间结果留在内存/缓存中，不是强制永远不写磁盘。Shuffle 仍要序列化、写本地临时文件和网络传输；内存不足会溢写磁盘，缓存也可能被驱逐。窄依赖允许在同阶段流水线执行，宽依赖产生 Shuffle 边界，并非“把多个算子合成一个阶段”。

容错主要依赖血缘重算丢失分区；若原始数据不可重复读取、Shuffle 文件丢失或计划很长，恢复重算可能昂贵，所以持久化和检查点是不同取舍。Spark 的 [RDD programming guide](https://spark.apache.org/docs/latest/rdd-programming-guide.html) 明确区分 cache/persist 的存储级别与 Shuffle 行为。对迭代内存计算，Spark 常比磁盘型 MapReduce 快很多，但“某作业快 100 倍”必须说明数据、缓存、机器与基线，不能当普遍常数。

## 第三幕：业务不想等到明天

### Storm 与 Spark Streaming：低延迟的不同实现

Storm 的 topology 是常驻算子图，偏原生流式、至少一次等处理语义；Trident 等在其上提供更高层抽象。Spark Streaming（DStream）把连续输入切成按时间间隔的小批次，由 Spark 引擎执行，因此延迟至少受批次调度影响，但也复用批处理生态。Structured Streaming 默认走向微批执行，并提供事件时间、watermark、状态与检查点；并非所有“连续处理”模式在所有场景都成熟可用，选型要查目标版本的执行模式与连接器。

“流处理就是小批处理”只描述 Spark Streaming 的一类模型，不是所有流引擎的定义。延迟也不能简单说成“Spark 必然秒级、Flink 必然毫秒级”：窗口、状态、Checkpoint、网络、消费端提交和存储都在总延迟里。

### Flink：记录级流水线、受管状态和一致快照

Flink 把无界/有界数据都视作流，原生算子可以在记录到达时连续处理；算子持有受管状态，例如累计值、去重记录和窗口内容。JobManager 协调 Checkpoint，Source 注入 checkpoint barrier，算子对状态做快照并把偏移/状态纳入分布式快照；恢复时回到最近成功 Checkpoint，并让可回放的 Source 重读相应区间。对齐 checkpoint 在反压时可能很慢；非对齐 checkpoint 把在途缓冲也纳入快照以减少对齐等待，但有状态大小和配置取舍。

**Exactly-once 是端到端效果，不是“Flink 自动保证一切”。** 至少要同时满足：Source 能记录并重放到一致位置；状态被正确快照且确定性地恢复；输出端支持事务提交或幂等写入；外部依赖、超时和清理策略配合。对 Kafka 两阶段提交 Sink，数据在 Checkpoint 完成前不能对 `read_committed` 下游可见，事务超时、恢复与旧事务清理需配置；若下游支持幂等 upsert，也仍要保证主键语义与乱序规则。Flink 官方 [Stateful Stream Processing](https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/stateful-stream-processing/) 和 [DataStream Connectors Fault Tolerance](https://nightlies.apache.org/flink/flink-docs-stable/docs/connectors/datastream/overview/) 说明了这个边界。

Checkpoint 是作业自动恢复机制，Savepoint 是带元数据的用户触发镜像，用于计划变更、扩缩容或迁移；两者不是随手互替。RocksDB 等工作状态放本地/可恢复存储，Checkpoint 数据放 HDFS/S3 等耐用文件系统；不能把“状态数据后端”和“Checkpoint 存储目录”混成一个概念。

## 第四幕：算完了，怎样让人快速提问

### OLAP：用布局换扫描和聚合效率

行存把一行字段放在一起，适 OLTP 的整行读写和点更新；列存把同列值放在一起，分析查询只读涉及的列，并便于压缩、向量化和批处理。ClickHouse 的 MergeTree 按排序键组织数据、后台合并 part，分区和排序键决定裁剪，主索引并非每行唯一索引；更新/删除常走开销更大的 mutation 或轻量路径，不能按 MySQL 的更新心智使用。小批高频写入会积累太多 part，应合并批写并监控 merge 压力。见 [ClickHouse MergeTree](https://clickhouse.com/docs/en/engines/table-engines/mergetree-family/mergetree)。

“几亿行一秒出结果”不是产品保证。并发、扫描字节、过滤命中、排序/聚合、冷缓存、数据倾斜和集群规模决定耗时。Druid 适合时序和预聚合，却需要型、段管理；Kylin 通过预计算 Cube 换查询延迟，维度和指标组合会膨胀，构建和模型变更需治理；Trino/Presto 是查询引擎，能连多种数据源，仍受底层扫描与网络影响。不要把它们当成同一层级的替代品。

## 第五幕：湖和仓之间不再复制一份数据

数据湖通常以对象存储/分布式文件系统保存 Parquet/ORC 等开放文件，但对象存储的覆盖写不是原子事务；直接读正在写的文件会有半成品和并发写冲突。Iceberg、Delta Lake、Hudi 等表格式在其上增加清单/快照/提交日志层，让引擎以版本化元数据指向一组完整文件，从而获得快照隔离、部分 schema 演进、时间旅行和更可控的并发提交。见 [Apache Iceberg Spec](https://iceberg.apache.org/spec/)、[Delta Lake Protocol](https://github.com/delta-io/delta/blob/master/PROTOCOL.md) 与 [Apache Hudi](https://hudi.apache.org/docs/overview/)。

这些能力有前提和成本：

* ACID 通常针对**单个支持的提交协议/目录**；不同写引擎并发提交并不天然互相同步，跨表原子性也不是多数场景免费提供。
* 时间旅行只能在保留的快照、日志与数据文件尚未清理时查询；过期清理是治理策略，不是无限历史。
* schema 演进支持改名/加列等受控变更，不等于任意类型转换、重命名列与完全兼容所有引擎。
* 读性能依赖文件裁剪、分区/排序、列统计、缓存与 compaction；小文件、频繁更新和删除文件会拖慢扫描，需定期维护。
* Spark/Flink 写湖需要各自 connector、提交协调与 Checkpoint 配合，失败恢复可能重放；流式近实时写入不意味着查询端没有延迟。

湖仓一体减少了“在湖和仓之间强制复制一份”的必要，并非数据完全不移动：计算节点仍读取对象存储、缓存数据，若用外部查询引擎对外服务，仍可能加载到本地/物化层。对象存储的低单价也不等于扫描和网络免费。

## 选型时真正要问的五个问题

| 约束 | 先问的问题 | 可能的取舍 |
| --- | --- | --- |
| 数据形态 | 文件、行更新、事件流还是图/向量？ | 对象/湖格式、OLTP、日志系统、专用存储各有所长 |
| 时效 | 业务要求的是秒级发现、秒级可查，还是分钟级更新？ | 流计算降延迟，查询引擎/物化层影响可读时延 |
| 语义 | 重复、乱序、删除、更新与回撤怎样处理？ | 事务日志、状态、最终表主键/合并策略需联合设计 |
| 恢复 | 从哪恢复、重放窗口多长、输出能否去重？ | Source 保留前移、Checkpoint/Savepoint、幂等 Sink 和对账 |
| 成本与团队 | 集群利用率、存储扫描、小文件、灾备与值班谁负责？ | 统一平台牵引强，但运维复杂度和成本可能更高 |

技术演进不是“新框架全面替代旧框架”：HDFS 仍是对象存储之外的选项，MapReduce 在某些批作业中可用，Spark 也支持 SQL/流/图，Flink 也做批处理。正确目标是让每种语义、时效和成本在架构里有明确位置，并用故障演练与数据对账验证，而不是追逐年换“最快引擎”。

## 一个端到端案例：从订单日志到可查询营收

假设订单库每秒产生 2 万条更新，财务需要分钟级营收看板，风控需要秒级异常支付，数据保留三年，日批还要重算历史。这不是“装一个 Flink”就结束，链路可以拆成：

```text
MySQL binlog → CDC 快照/增量 → Kafka（保留 7 天，按 order_id 分区）
   ├→ Flink 校验/去重/事件时间窗口 → 风控告警（低延迟）
   └→ Flink/Spark 写 Iceberg 明细表（分钟级提交）
          ├→ 批处理按日重算并校正 → 汇总表
          └→ Trino/ClickHouse 加速查询 → API/BI（按权限与查询 SLA 分区）
```

数字都是假设，关键是每段契约：CDC 首次先在全量快照和 binlog 之间对齐，快照期间不丢更新；binlog 保留至少覆盖最长故障停机，否则 CDC 位点被清理后必须重新做一致性快照。Kafka 的 key 保证同一订单进入同分区，但不保证整个数据库的全局提交顺序；Flink 按 `order_id` 的状态做去重时要为状态设 TTL，TTL 太短会接受重复、太长会吃内存且影响恢复。以 `event_time` 做窗口要设置 watermark 乱序容忍与 `idle` 策略：晚于 watermark 的记录默认会丢，需要决定允许迟到、侧输出补算还是批处理校正，不能说“Flink 会自动处理所有乱序”。

风控告警若从 Kafka 直接发外部动作，要规定业务去重键与重试；告警重复通常比漏报可接受，但需要可解释。营收看板必须明确口径：下单、支付、退款、取消、跨日时区、币种和税费分别怎样入账；流式近似结果和批处理对账差异要有解释与修正路径。数仓查询给用户的结果可以引用数据快照/水位，例如“更新至 10:35:00、迟到容忍 2 分钟”，而不是仅说“实时”。

成本上，对象存储的原始日志保留三年相对便宜，但反复全表扫描、频繁小文件、长保留快照和宽表高基数会把计算与元数据成本推高。分区过细产生小文件，分区过粗又无法裁剪；compaction、快照过期、孤儿文件清理、统计信息收集都必须有人负责。权限与隐私上，明细表包含用户标识、支付信息时要列级脱敏、字段访问控制、密钥管理和审计；不能因为“在数据湖里”就默认可公开。备份策略不仅要备份数据文件，也要覆盖 catalog/metadata 数据库，否则表文件还在但快照和提交历史丢失。灾备演练要验证能从对象存储和 catalog 恢复指定时间点，而不只是看对象数。

## 常见“看起来懂了”的错误说法

| 错误说法 | 更准确的表述 |
| --- | --- |
| HDFS 默认副本数 3，所以永不丢数据 | 默认值可改；副本也可能同故障域、被误删或不可读，仍需备份、纠删码/跨域策略与恢复演练 |
| MapReduce 每个中间结果都一定写磁盘 | 中途有内存缓冲/combiner，超过阈值才 spill；shuffle 边界和最终输出确实依赖磁盘/网络，具体由执行决定 |
| Spark 比 MapReduce 快 100 倍 | 依赖工作负载、缓存、迭代次数、数据源与硬件；不能当通用容量承诺 |
| Flink 的 Exactly-once 表示每条数据只处理一次 | 故障时可能重放计算；对外有效副作用通过事务/幂等呈现一次，非确定性计算、输出冲突需额外处理 |
| 列存数据库天然适合所有查询 | 宽表聚合强，但高并发单行点改、频繁小批写、部分过滤与事务需求可能适得其反 |
| 湖仓一体后数据不用搬、不需要运维 | 少了湖到仓的重复副本和部分 ETL，但对象存储扫描、缓存、compaction、元数据治理、跨引擎兼容仍需成本 |
| 有了 Checkpoint 就能端到端一致 | Source 可重放、状态正确、Sink 事务/幂等、外部依赖与恢复时间共同决定；中间任一环不参与就无法保证 |

## 相关阅读

* [Flink 实践](/posts/tech/practice/backend/flink-practice/)
* [数据库索引一览](/posts/tech/practice/backend/db-index-summary/)
