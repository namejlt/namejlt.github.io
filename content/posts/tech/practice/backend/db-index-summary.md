---
title: "数据库索引一览"
date: 2025-07-10T09:25:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/实践/后端"]
tags: ["索引"]
---

## 先把“索引类型”说清楚

“列出几乎所有索引”既不现实也容易误导：B-Tree 是访问方法，聚簇/二级是表组织关系，列存是存储布局，位图扫描是执行计划算子，覆盖索引是查询与索引的关系。下面按它们真正解决的问题整理；实现对版本敏感，截至 2026-12 的细节以 [PostgreSQL 索引文档](https://www.postgresql.org/docs/current/indexes.html)、[MySQL 8.4 优化与索引](https://dev.mysql.com/doc/refman/8.4/en/optimization-indexes.html)、[Elasticsearch mapping](https://www.elastic.co/guide/en/elasticsearch/reference/current/mapping.html)、[pgvector README](https://github.com/pgvector/pgvector) 为准。索引不是免费加速器：每个索引都可能增加写放大、锁与复制流量、缓存竞争、优化器选择和重建时间。

## 一、通用访问方法

| 类型 | 本质与擅长 | 关键边界 |
| --- | --- | --- |
| **B-Tree/B+Tree** | 有序树，等值、范围、排序、前缀匹配；PostgreSQL 默认 B-Tree，InnoDB 使用 B+Tree 并采用聚簇表组织 | 大数据量随机写会分裂页；`LIKE '%x'`、函数包住列、排序规则不匹配常无法有效使用；索引列顺序与操作符类（opclass）重要 |
| **Hash** | 只做等值查找；PG 支持 `USING hash`，InnoDB 的 AHI 是内部自适应结构，MySQL MEMORY 可显式建 Hash | 无范围/排序；组合前导列不可省；PG Hash 索引的历史限制已变化，但仍须版本核验；哈希冲突多时查找退化 |
| **全文/倒排** | 分词、归一化、倒排列表、布尔/短语/相关度；PostgreSQL 的 `tsvector + GIN`、MySQL FULLTEXT、ES/OpenSearch 等 | 分析器、语言、停用词与同义词决定召回；ES 通常作为外置搜索索引，主数据一致性、重建、版本映射要单独治理；中文需合适分词策略 |
| **空间** | 点、线、面、范围与最近邻；PostGIS 用 GiST/SP-GiST，MySQL 空间索引基于 R-Tree 等 | 坐标顺序、SRID、距离单位、球面与平面不同；类型转换或函数必须与索引表达式匹配 |
| **GIN** | 多值/复合值的倒排，如 PG `jsonb`、数组、`tsvector` | 更新一行可能更新多个索引项；`fastupdate` 把待处理列表放主索引外，查询需合并；不是所有 JSONB 操作符都由普通 GIN 支持，`jsonb_path_ops` 更小但操作符更少 |
| **BRIN** | 以页范围摘要（min/max 等）跳过块，适合大表、值随物理顺序聚集的时间列 | 需要物理相关性；小表、全量扫描多、随机插入时收效有限；仍需读取块内并过滤，页范围参数需实测 |
| **位图** | 低基数列的位图与位运算；Oracle 是实际位图索引；PG/部分引擎的“Bitmap Scan”是先用其他索引产生 TID 位图再取堆 | OLTP 高并发行更新与位图维护可能冲突；PG 位图扫描不等于存在位图索引；低基数索引未必比顺序扫描好 |
| **LSM-Tree** | 写先进入 WAL/MemTable，再刷成不可变 SSTable，后台 compaction 合并；RocksDB、Cassandra、HBase 等采用 | 有写放大（WAL、刷盘、压缩重写）、读放大（多层查找）和空间放大（旧值/garbage/tombstone）；Bloom filter 降低点查 IO，compaction 消耗 IO/CPU，删除延迟回收 |
| **列存** | 同列连续存储，列裁剪、压缩、向量化、聚合高效；ClickHouse、Doris、Parquet 等 | 频繁单行更新/点查通常不划算；ClickHouse MergeTree 通过 part 合并、mutation 处理更新，需控制 part 数量；压缩效果取决于列分布 |
| **向量 ANN** | HNSW 分层图、IVF 聚类、量化、图/倒排候选搜索；pgvector、Milvus 等 | 是近似 Top-K，召回率与延迟/内存可调；维度并未被“降到低维”；过滤器与多租户、更新删除、索引构建内存、embedding 版本和归一化都影响结果 |

## 二、聚簇、唯一、组合与“覆盖”

* **聚簇索引**描述表行的组织方式。InnoDB 的主键即聚簇索引，二级索引叶子存聚簇键，通常需要回表；无主键时 InnoDB 选第一个非空唯一索引或内部行 ID，主键选择会膨胀所有二级索引。UUIDv4 随机写可造成页分裂；时间有序 UUIDv7/雪花 ID 可改善局部性，但仍需考虑时钟、节点位数与泄露风险；自增也不是任何场景都最优。SQL Server 有聚簇索引；PostgreSQL 是堆表，`CLUSTER` 只是按某索引一次性重排且不随后续写入维持（除非另建维护机制）。一个 InnoDB 表只有一个聚簇索引，不等于“全库一个”。
* **唯一索引/约束**保证业务唯一性，部分数据库允许多个 NULL（如 PG 默认、MySQL 对 NULL 的处理），因此“唯一列不能为空”需另行约束；不能只靠先查再插而忽略并发，唯一键才是最终防线。
* **组合索引**的列顺序要匹配等值、范围、排序与查询投影；传统 B-Tree 对最左前缀敏感，但优化器可能做跳跃扫描、位图组合或索引合并，是否命中及收益受版本、统计信息和谓词影响，不能只背口诀。
* **部分索引**仅索引满足谓词的行（如 PG/SQLite，SQL Server 为筛选索引）；MySQL 没有同名通用部分索引语法。**表达式/函数索引**：PG 示例 `CREATE INDEX ... ON users (lower(email))`；MySQL 需按表达式索引语法使用括号，如 `CREATE INDEX ... ON users ((lower(email)))`，或使用生成列。查询表达式必须匹配。
* **覆盖索引**是查询所需列都能从索引得到，减少回表/堆读取；不等同于 SQL 里的一个声明关键字。InnoDB 二级索引自动包含主键，PG 可用 `INCLUDE`，列过大或更新频繁会增加索引维护成本。覆盖索引并不意味着物理读一定更少：PG 还有可见性判断，读取大量堆页时顺序扫描可能胜出；InnoDB 若需读取未包含的大字段仍需回表。以实际执行计划、栈读取与缓冲命中判断，而不是把查询所有列都 `INCLUDE` 进去。索引页本身也占缓冲池与备份空间，覆盖的收益应与写入/缓存代价一起测量。
* **其他结构**：倒排/向量之外，图索引、时间序列索引、多值/列存跳过索引（zone map、bloom filter 等）属于各自引擎模型，不能当成一种 SQL 语法通用。

## 三、三个真正需要驱动的例子

### 1. PostgreSQL B-Tree 与执行计划

```sql
CREATE INDEX idx_orders_customer_created ON orders (customer_id, created_at DESC);

-- 参数绑定，避免把用户输入拼进 SQL
PREPARE recent_orders(bigint, timestamptz) AS
SELECT order_id, status, created_at
FROM orders
WHERE customer_id = $1 AND created_at >= $2
ORDER BY created_at DESC
LIMIT 50;

EXPLAIN (ANALYZE, BUFFERS) EXECUTE recent_orders(42, now() - interval '7 days');
```

Go 用 `database/sql` 的 `QueryContext` 传参，逐行 `Scan` 后必须检查 `rows.Err()`；`QueryRow` 遇到 `sql.ErrNoRows` 要区分“无结果”和数据库错误。`EXPLAIN` 只给估算计划，`ANALYZE` 会真实执行（包括可能的写入副作用），只在受控环境或只读查询上用；观察实际行数、循环次数、Buffers、排序溢出，而非仅看有没有出现 `Index Scan`。生产不要以一行样本的 `LIMIT 1` 证明全量查询高效。

### 2. PostGIS：让索引表达式与查询一致

```sql
CREATE EXTENSION IF NOT EXISTS postgis;
CREATE TABLE cafes (
  id bigserial PRIMARY KEY,
  name text NOT NULL,
  geog geography(Point, 4326) NOT NULL
);
CREATE INDEX idx_cafes_geog ON cafes USING GIST (geog);

INSERT INTO cafes (name, geog)
VALUES ('Demo', ST_SetSRID(ST_MakePoint(116.397, 39.908), 4326)::geography);

SELECT id, name, ST_Distance(geog, $1::geography) AS meters
FROM cafes
WHERE ST_DWithin(geog, $1::geography, $2)
ORDER BY geog <-> $1::geography
LIMIT 20;
```

`geography` 参数仍通过驱动传入 `POINT/EWkt` 或 WKT 表示，示例占位不是字符串拼接。原稿在 `geom::geography` 上过滤却只为 `geom` 建 GiST，表达式无法直接匹配普通列索引；把列直接定义成 `geography`（或为完全相同表达式建索引），并用 `EXPLAIN (ANALYZE, BUFFERS)` 和真实 SRID/半径验证。经度在前、纬度在后，距离单位由 geography 的米制行为决定；若用 geometry，需要按坐标系选择度数/米投影和相应函数。

### 3. pgvector：测召回，而不是只看“能返回 Top-K”

```sql
CREATE EXTENSION IF NOT EXISTS vector;
CREATE TABLE docs (
  id bigserial PRIMARY KEY,
  tenant_id bigint NOT NULL,
  embedding vector(768) NOT NULL,
  model_version text NOT NULL
);
CREATE INDEX idx_docs_embedding_hnsw ON docs
  USING hnsw (embedding vector_cosine_ops)
  WITH (m = 16, ef_construction = 64);

SELECT id
FROM docs
WHERE tenant_id = $1 AND model_version = $2
ORDER BY embedding <=> $3
LIMIT 20;
```

`<=>` 是余弦距离、`<->` 是 L2、`<#>` 是负内积；索引的 opclass 必须与距离/查询一致。上面示例只有向量索引，`tenant_id/model_version` 过滤是后过滤，可能把候选滤空；大数据量应按过滤选择性设计组合/分区/额外索引并验证召回与迭代扫描能力。embedding 升级/归一化变更会让旧向量与新查询不可比。用同一批查询对比**精确扫描结果**计算 Recall@K，调 `m`/`ef_construction` 与查询时 `ef_search`，同时监控构建内存和索引大小；生产采用 ANN 就接受近似语义，不能声称 Top-K 必然准确。

### 4. Elasticsearch 全文的正确性检查

原稿用 `DocumentID: string(rune(article.ID))` 生成 ID，会得到控制字符而非十进制字符串，应使用 `strconv.FormatInt(int64(article.ID), 10)`；逐条请求 `Refresh: "true"` 会把每次写入都变成昂贵刷新，应在批次结束后按业务可见延迟要求刷新。循环内 `defer res.Body.Close()` 会推迟到函数结束，必须每轮关闭并检查 `res.IsError()`；`err != nil` 时不能继续解引用 `res`。Go 中解析 `hits` 建议用有类型的 struct，避免 `result["hits"].(map[string]interface{})` 的 panic。中文搜索要选对 analyzer/分词器，数据更新通过主数据/outbox 异步索引并可按文档 ID 幂等重建；“能搜”到不能替代对主数据的一致性。

## 四、索引设计与上线验证

1. **从真实 SQL 和分布出发**：区分点查、范围、排序、聚合、分页、稀疏过滤和热点租户；`ORDER BY ... LIMIT` 需要同时考虑过滤与排序；深分页用稳定键游标而非大 OFFSET。记录数据规模、选择性与参数分布，不凭“低基数不能建索引”或“覆盖一定更快”下结论。
2. **控制索引数量与写成本**：每个多余索引都消耗写入 IO、缓冲池、备份和复制；删除索引前查真实使用情况，但 `pg_stat_user_indexes` 的计数可能受统计延迟、副本或时间窗口影响，不能单凭计数为零删除。
3. **查询与索引一起验证**：`EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON)`、MySQL `EXPLAIN ANALYZE`/`EXPLAIN FORMAT=TREE`、实际执行时间与错误率；在只读副本或受控压测中检查冷/热缓存、并发、函数/隐式转换、统计信息与参数化通配计划。`ANALYZE` 在写库上有成本，生产慎用。
4. **在线变更**：MySQL `CREATE INDEX` 受 Online DDL/锁与复制影响；PG `CREATE INDEX CONCURRENTLY` 不阻塞普通 DML，但不能在事务块运行，可能耗时、失败留 INVALID 索引，需监控与清理。大表先评估额外空间与索引重建期间的复制延迟。
5. **分布与引擎特性**：分区裁剪、列存/压缩、Bloom filter、查询并行度、物化视图和缓存各有代价；向量、全文、空间索引还要程控化评估召回/分析器/坐标系统，不是加个索引即完成。

## 五、Go 访问层的共同底线

所有查询都使用上下文、参数绑定超时控制和 `rows.Err()`；`database/sql` 的连接池与服务端并发上限要匹配，不能把连接池大小当吞吐调优旋钮。事务内错误要尽早回滚，不吞唯一约束冲突。索引迁移与查询发布分开，回滚包保留旧列/旧索引；测试用真实数据库版本验证锁、排序规则、扩展和向量 opclass，内存替身无法证明索引行为。

## 附录 A：B-Tree 的列顺序、操作符类与索引组织

组合索引不是“把 WHERE 里出现的列都塞进去”。设计时先写最核心查询，再找一组可复用的索引。以订单为例，若主要查询是“某商户某状态下按创建时间倒序分页”，索引 `(merchant_id, status, created_at DESC, order_id DESC)` 能同时服务过滤与稳定排序；只在 `created_at` 建索引，再对结果过滤商户，通常需要读大量无关行。最后追加 `order_id` 可作为同一时间戳的确定性分页 tie-breaker，避免 `created_at` 重复时漏行/重行。ORDER BY 的 ASC/DESC 混用、NULLS FIRST/LAST 与 collation 需按具体数据库和索引定义匹配。

```sql
-- PostgreSQL 关键查询与覆盖投影（INCLUDE 只减少部分读取，不参与普通 B-tree 排序键语义）
CREATE INDEX idx_orders_merchant_status_time
  ON orders (merchant_id, status, created_at DESC, order_id DESC)
  INCLUDE (total_cents, currency);

-- 分页键应为上一页最后一行的 (created_at, order_id)，不要 OFFSET 1000000
SELECT order_id, created_at, total_cents
FROM orders
WHERE merchant_id = $1
  AND (status, created_at, order_id) < ($2, $3, $4)
ORDER BY status, created_at DESC, order_id DESC
LIMIT 50;
```

上例的 row comparison 与索引前导列/排序同时满足时优化器更容易用索引；如果查询没有约束 `status`，应另建 `(merchant_id, created_at DESC, order_id DESC)`，或者使用足以覆盖常见状态的局部/分区方案。实际计划以 `EXPLAIN (ANALYZE, BUFFERS)` 为准，不保证一个索引覆盖所有排列。统计信息不足、数据高度相关、函数包裹、类型不匹配、`LIKE` collation 不支持都会被优化器判为不可用。可通过 `CREATE STATISTICS` 扩展多列相关性统计（PG），或调整查询/索引；不要用 `enable_seqscan=off` 强制所有人走索引来掩盖问题。

`NULL`、排序规则与操作符类会影响 HASH/BTree 的行为。需要大小写不敏感等值查询时，建 `lower(email)` 表达式索引并让查询同表达式匹配；PG 可为模式建 `varchar_pattern_ops`，但这只适用于受支持的查询形态和 locale。索引的 deduplication（PG 13+ 支持的 B-tree dedup）能减少重复键空间，但并非所有表达式/操作符都有相同收益。并发创建后要检查 `pg_index.indisvalid`；删除无用索引也要用 `DROP INDEX CONCURRENTLY` 减少对写入的阻塞。

无论选哪种访问方法，都应记录“查询形状、过滤列与选择性、排序/分页、数据增长、写入比例”五项输入，再用实际执行计划验证。索引不是模式装饰：字段类型变更、字符序升级、扩展版本变化或数据分布漂移后，原本有效的索引可能失效或不再被选中，应重新跑结果一致性与计划回归。

MySQL InnoDB 的二级索引叶子是“二级键 + 主键”，因此一个 `(merchant_id, status, created_at)` 索引天然包含 `order_id` 查询投影，但不要依赖不可见的内部布局替代明确设计。长 VARCHAR 主键/字符集转换会放大所有二级索引；优先用窄、稳定、不可变主键。若主键频繁更新，会引发聚簇记录搬迁及全部二级索引引用变化。二级索引回表按主键随机访问，若优化器估计命中行很多，可能改为全表扫描；覆盖索引只有在所需列都可得、可见性判断与执行器成本合适时减少回表。

```sql
-- MySQL 8 的索引条件下推与覆盖计划检查；ANALYZE 会执行写语句以外的查询
EXPLAIN ANALYZE
SELECT order_id, status, created_at
FROM orders
WHERE merchant_id = ?
  AND status = ?
ORDER BY created_at DESC
LIMIT 50;
SHOW WARNINGS;
-- 查看表上的索引与基数；基数估算不是精确值
SELECT INDEX_NAME, SEQ_IN_INDEX, COLUMN_NAME, CARDINALITY, NULLABLE
FROM information_schema.STATISTICS
WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'orders'
ORDER BY INDEX_NAME, SEQ_IN_INDEX;
```

InnoDB 的 `EXPLAIN ANALYZE` 输出实际行数、循环与耗时，关注 `Using index condition`、`Using index`、`Using filesort`、`Using temporary` 是否真的出现及代价；它们不是绝对的好坏标签：小结果排序可能比维护额外索引更便宜。索引条件下推（ICP）把部分过滤下推到存储引擎层，减少回表但不等于覆盖。`FORCE INDEX` 是短期应急手段，会让统计信息、数据变化和后续索引评审变复杂。

## 附录 B：位图、BRIN、GIN 与部分索引的验证

### BRIN 真实行为

BRIN 以连续的堆页范围存储摘要。对于按时间追加的日志，物理相关性好，范围查询可以跳过大量块；如果旧行被频繁更新为新时间，或随机插入打散物理顺序，摘要可能每块都覆盖很宽的时间范围，过滤变差。`pages_per_range` 越小摘要越精细、索引越大；`autosummarize`（所支持版本才可用）影响边界页的自动汇总时机。小表没有必要建 BRIN；先用 `pg_relation_size`、`pg_size_pretty(brin_summarize_range(...))`、实际执行计划与扫描页数衡量，而不是只看索引大小。

```sql
CREATE INDEX idx_events_created_brin ON events USING BRIN (created_at)
  WITH (pages_per_range = 64, autosummarize = on);
EXPLAIN (ANALYZE, BUFFERS)
SELECT count(*) FROM events WHERE created_at >= now() - interval '1 hour';
SELECT pg_size_pretty(pg_relation_size('idx_events_created_brin'));
```

若查询需要返回很多列而不是只计数，BRIN 虽能跳块但仍要访问堆页面做可见性和精确过滤；评估冷缓存随机 I/O 与索引仅命中时间过滤的效果。超宽范围过滤后扫描大多数块时，顺序全表扫描可能更快；大规模写入后看着计划变化属于统计与物理布局的正常结果。

### GIN：JSONB 与数组

GIN 为复合值中每个可索引元素生成条目。对 `jsonb`，默认 GIN 操作符类支持 `@>`、`?`、`?&`、`?|` 等；`jsonb_path_ops` 只支持部分操作符，索引更小，择优取决于实际 SQL。查询应构造在结构与操作符上可证明等价的表达式，而不是 `attributes::text LIKE '%...%'`；后者通常无法用 GIN。若只查询某个子字段，可建表达式 GIN 或 B-tree，取决于类型与访问路径。JSONB 更新是整值替换，TOAST 压缩可降低存储，但大文档改一个键仍要写整值并维护所有受影响的 GIN 项；热更新小字段建议独立原生列。

```sql
CREATE INDEX idx_products_attrs_gin ON products USING GIN (attributes jsonb_path_ops);
-- 与 jsonb_path_ops 兼容的包含查询，能表达“标签包含 electronics”
SELECT id, name FROM products
WHERE attributes @> '{"tags":["electronics"]}'::jsonb;

-- 数组包含是另一种常见访问路径；对数组建 GIN 与对 JSONB 建 GIN 不能互相替代
CREATE INDEX idx_products_tags_gin ON products USING GIN (tags);
SELECT id FROM products WHERE tags @> ARRAY['electronics']::text[];
```

`fastupdate` 待处理条目会让查询多扫 pending list，写多读少时可调 `gin_pending_list_limit` 或主动 `gin_clean_pending_list`，但要压测写放大与查询尾延迟。GIN 建索引会占额外空间，批量导入后再建索引通常比逐行写入更可控；生产 `CREATE INDEX CONCURRENTLY` 与后续 `VACUUM` 也要安排。

### 部分索引与唯一约束

```sql
-- 只索引待处理订单，查询条件必须与谓词匹配
CREATE INDEX idx_orders_pending_created ON orders (created_at, order_id)
WHERE status = 'pending';

SELECT order_id FROM orders
WHERE status = 'pending' AND created_at < $1
ORDER BY created_at, order_id
LIMIT 100;
```

部分索引能让小热点集合非常紧凑，但参数化查询若写成 `status = $1`，优化器在通用计划里不一定能证明谓词成立；需要专门查询或实测 plan cache。唯一部分索引可表达“一个用户只有一个 active 记录”等业务约束（PG/SQLite，语法按引擎），MySQL 需用生成列加唯一索引等方法；不要靠应用层“先查”实现唯一性。使用部分索引后，历史完成订单查询需要另一索引或接受扫描，避免一个索引既想小又想覆盖全部历史。

## 附录 C：InnoDB 自增、UUID 与分页实验

主键选择要围绕插入模式、二级索引数量、复制和分片。自增 BIGINT 紧凑且单调，适合单库写入，但暴露业务量并让分库路由依赖发号机制；在分布式场景可用 SNOWFLAKE 变体或 UUIDv7，注意时钟回拨、节点 ID、时钟精度与隐私。UUIDv4 随机性大，若按主键聚簇会导致页写入分散、缓冲池命中下降和二级索引膨胀；普通 UUID 占 16 字节，字符形式 36 字节会放大。优先用 `BINARY(16)`/原生 UUID 类型和一致的比较字节序；不要把“UUID 一定比自增慢”当定理，主键宽度、并发、存储、二级索引数和顺序才是变量。

```sql
-- 用于压测/诊断的示例：比较单表按主键范围分页与 OFFSET
SELECT id, created_at FROM events
WHERE id > ? ORDER BY id LIMIT 500;

-- 需先确认 (created_at,id) 有索引且排序稳定；这里是 keyset 分页
SELECT id, created_at FROM events
WHERE (created_at, id) > (?, ?)
ORDER BY created_at, id LIMIT 500;
```

分页的 `LIMIT/OFFSET` 在深页仍要扫描并丢弃前 N 行；keyset 分页需要稳定排序、唯一 tie-breaker，并明确“新数据插入/旧数据删除”对游标语义的影响。导出任务要记录游标或快照，不能把并发变化结果当作完整导出。唯一键冲突/重复值可能改变删除后的游标位置，必要时用导出时刻的快照或不可变主键。

## 附录 D：全文搜索与搜索引擎连接细节

Elasticsearch/OpenSearch 的 mapping 决定分词、字段是否 `text`/`keyword`、是否可聚合。中文标题/正文应选用合适的 analyzer/分词器并验证召回，不要用英文分析器代替；“精确状态码”用 keyword，可全文分词的描述用 text。查询 `match` 默认分析输入并计算相关度，`term` 查分析后的精确词项，误用 term 查 text 常导致无结果或意外匹配。排序稳定性用唯一文档 ID 兜底，并限制深度分页；大结果用 `search_after`（PIT/快照语义取决于版本）或 scroll 导出，不要深 `from/size`。

写入侧用 `_bulk` 批量，按响应逐项检查每个 item 的错误，不能因为 HTTP 200 就宣布全成功；先禁用/按需 `refresh`，再根据用户可见 SLA 调 `refresh_interval`。删除用文档 ID，版本冲突/乱序更新用外部版本或条件写。主数据与搜索索引之间采用事务 outbox/CDC 事件和可重放重建；不存在跨 MySQL + Elasticsearch 的普通本地事务，索引失败可重试，搜索不可用则降级到数据库/缓存。不要从搜索索引反推成交易事实源。

## 附录 E：可验证的测试矩阵

| 测试对象 | 数据/负载 | 断言/记录 |
| --- | --- | --- |
| B-Tree 组合查询 | 亿级并非必须；先做到缓存/数据分布接近真实，改变 select 分布与参数 | 结果与无索引基准一致；`EXPLAIN ANALYZE` 的实际行数、扫描页、内存、排序与尾延迟；索引增加后的写吞吐 |
| 函数/类型/collation | 同样数据用 `lower(email)`、隐式转换、不同 locale | 查询与索引表达式必须一致；不能仅以某次命中判断；索引构建失败/重建后检查有效性 |
| GIN/JSONB | 含数组/嵌套/大文档、含大量更新与 NULL | `@>` 或 `?` 按操作符类生效；比较 GIN 大小、pending list、写放大、查询 p99 |
| BRIN | 顺序写入与乱序写入两套数据 | 扫描页数与索引大小；小表/高选择性与全表扫描对比；更新后的摘要效果 |
| 空间 | 不同半径、边界、SRID、跨 180 经线 | 与精确 ST_Distance 基准比较结果，检查 GiST 命中与 geography 单位 |
| 向量 | 100 万/1000 万不同维度和过滤条件，带/不带索引 | 精确暴力结果作为基准，量 Recall@K、延迟分位、索引大小、构建内存；过滤后结果数与召回 |
| 全文 | 多语言、同义词、拼写、大小写、聚合 | 查询相关性/召回对比，mapping 版本升级重建，bulk 逐项错误检查，延迟与存储 |
| 列存 | 单条写入、批量写入、覆盖/更新、冷查询与合并 | part 数、merge 压力、压缩率、扫描字节、ICE/查询内存限制、查询延迟；不要用批量写入收益替单行更新背书 |

## 附录 F：不同引擎的索引对象不一样

### MySQL 的全文索引与空间索引

InnoDB 的 FULLTEXT 索引支持自然语言和布尔全文检索；默认停用词、最小词长和分词行为与版本、`ngram_token_size` 等配置有关，中文业务必须实际测试分词与召回，并决定由 MySQL 全文、独立搜索服务还是离线索引承担。`MATCH (...) AGAINST (...)` 的用途是文本检索，不适合代替高选择性等值/范围索引；通配符与运算解析受模式影响。写入高时全文索引维护会消耗资源，批量导入先禁用/后重建在部分版本与工具可用，但应避免未索引期间对外宣称搜索可用。

```sql
-- MySQL 8+ 示例；是否可用取决于引擎版本/安装，中文请先核对 ngram 配置
CREATE TABLE articles (
  id BIGINT PRIMARY KEY,
  title VARCHAR(255) NOT NULL,
  body TEXT NOT NULL,
  FULLTEXT KEY ft_articles (title, body)
) ENGINE=InnoDB;

SELECT id, title,
       MATCH(title, body) AGAINST (? IN NATURAL LANGUAGE MODE) AS score
FROM articles
WHERE MATCH(title, body) AGAINST (? IN NATURAL LANGUAGE MODE)
ORDER BY score DESC
LIMIT 20;
```

上面的 SQL 中两个 `?` 都需绑定搜索词，不能把用户输入拼进 `AGAINST`。MySQL `SPATIAL INDEX` 需要空间类型列，且列有 NOT NULL、引擎/版本限制等条件；SRID 与坐标轴顺序要匹配，距离函数使用需查版本。以下仅为 schema 示意：

```sql
CREATE TABLE places (
  id BIGINT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  position POINT NOT NULL SRID 4326,
  SPATIAL INDEX sp_places_position (position)
);
-- 用与索引 SRID 一致的点构造，并按版本确认可用函数与距离单位
SELECT id, ST_Distance_Sphere(position, ST_SRID(POINT(?, ?), 4326))
FROM places
WHERE ST_Distance_Sphere(position, ST_SRID(POINT(?, ?), 4326)) < ?
ORDER BY 2 LIMIT 50;
```

范围过滤上若 `ST_Distance_Sphere(...) < ?` 包住列，通常不能直接作为 MySQL 的索引访问谓词，应先用边界框/空间关系裁剪再用距离精筛，或把查询写成优化器可用的函数形式并用 EXPLAIN 验证；同时确认 `POINT(lon, lat)` 与 SRID 定义，免得把经纬度写反。上述 SQL 是教学骨架，实际函数接受向量/几何及 SRID 规则需对照所用 MySQL 版本。

### 列存不是“加列索引”

ClickHouse 的 MergeTree 建表关键 `ORDER BY` 是排序键，不是唯一主键；`PRIMARY KEY` 可另指定且必须是排序键前缀。查询过滤若从排序键最左前缀开始，更容易利用稀疏索引和 granule 裁剪；但 `WHERE` 使用未排序表达式、函数包裹、低选择性、跨大量分区会扩大扫描。`PARTITION BY` 只用于生命周期/删除粒度和裁剪，不应按高基数列切出大量小分区。`TTL` 清理是后台 merge，不保证过期瞬间消失；`FINAL` 去重涉及查询时合并，代价依赖版本与表引擎。

```sql
CREATE TABLE events (
  event_date Date,
  tenant_id UInt32,
  user_id UInt64,
  event_type LowCardinality(String),
  amount_cents Int64
) ENGINE = MergeTree
PARTITION BY toYYYYMM(event_date)
ORDER BY (tenant_id, event_type, event_date, user_id);

SELECT event_type, sum(amount_cents) AS amount
FROM events
WHERE tenant_id = {tenant:UInt32}
  AND event_type = {kind:String}
  AND event_date >= {from:Date}
  AND event_date < {to:Date}
GROUP BY event_type;
```

`LowCardinality` 适合低基数字符串编码，但写入字典/演进有成本；基数高、变化大时不合适。查询参数用 ClickHouse 支持的绑定方式，时间范围按分区键可裁剪；`tenant_id` 是否放排序键第一位取决于访问隔离与基数。为每个租户单独建表还是共享表由查询隔离、删除与成本决定，不能仅因“隔离”无限增加表对象。MergeTree 更新/删除通常重写 part 或使用 mutation/轻量更新；频繁单行改状态不是它的强项。去重表引擎/ReplacingMergeTree 需要版本列、排序键与查询语义配合，不能把“存在去重引擎”当作即时唯一约束。

### 位图、列存与查询加速的引擎差异

* Oracle 位图索引是物理索引结构，更新位图范围可能影响并发 DML；它适合低基数、批处理/DW 过滤，而不适合高并发 OLTP 行更新。不要和 PostgreSQL 的 Bitmap Heap/Index Scan 混为一谈。
* SQL Server 行存聚簇/非聚簇索引与列存索引（CCI）可并存，CCI 适合分析/批处理；可更新/增量行列组（上三角洲、rowgroup）与压缩、内存预算和重建窗口有关。列存不代表不能更新，但更新路径需要真实测试。
* ClickHouse、Doris、StarRocks 等都有数据模型/排序/分桶/物化视图/前缀或 ZoneMap，单用“列存”概括会漏掉主要性能决定因素。Doris 的 Key 模型按版本有 UNIQUE/AGGREGATE/DUPLICATE 等，排序键与分桶键决定裁剪和并发；更新/去重通常依赖 merge，不是实时唯一约束。设计前明确是否按主键 upsert、是否只追加、查询是否按时间。
* 向量索引也存在于列存/数据库扩展中：量与质是索引参数和过滤策略，不是一个万能 `VECTOR INDEX` 名称。

## 附录 G：LSM 写入路径与运维指标

```text
client write -> WAL append (group commit) -> memtable insert
   -> memtable full: make immutable + flush to L0 SSTable
   L0 files -> background compaction merges/drops obsolete versions into lower levels
   read: memtable -> immutable memtables -> L0/newer levels -> ... -> older levels
delete: append tombstone; physical removal waits for compaction & no snapshot needs old version
```

WAL 是持久性路径；数据库返回成功前至少要保证 WAL 按配置落盘。MemTable 写入快不代表 compaction 免费：持续写会让 L0 文件堆积、读写延迟升高、空间放大；过低的 compaction 触发阈值会让写入被卡在 write stall。Level compaction 通常减少读放大，size-tiered 或混合策略写放大/空间放大更小但读放大可能增加，具体由 RocksDB 等引擎的 compaction 选项决定。

```text
关键指标: WAL sync latency, memtable bytes/flush, L0 file count,
          pending compaction bytes, stall count/duration, bloom filter miss,
          blocked keys / snapshots held, SST read bytes per Get, disk space amplification
```

常见错误是只看“Put 很快”不看 flush backlog。点查慢先查 Bloom filter、数据块大小、读放大与 block cache；范围扫描多时 Bloom filter 帮助有限，需评估前缀提取器、压缩算法（CPU）与预计算/分层。快照持有会让旧版本和 tombstone 无法回收，大范围删除后空间不降多半是 compaction/快照问题，不要直接删 SST 文件。TTL/备份/关闭顺序与 WAL 回收需按引擎文档演练；备份不是复制运行中的目录就可靠。

## 附录 H：数据库侧诊断查询与 Go 访问模板

PostgreSQL：

```sql
-- 某索引使用统计与表大小；只能作为辅助，统计计数不说明业务收益
SELECT schemaname, relname, indexrelname, idx_scan, idx_tup_read, idx_tup_fetch
FROM pg_stat_user_indexes
WHERE relname = 'orders'
ORDER BY idx_scan;

SELECT indexrelid::regclass, indrelid::regclass, indisvalid, indisready
FROM pg_index WHERE indrelid = 'orders'::regclass;

-- 检查真实查询计划；生产只在只读/受控环境考虑 ANALYZE，避免重复写或重代价
EXPLAIN (ANALYZE, BUFFERS) SELECT ...;
```

MySQL：

```sql
SELECT table_name, index_name, stat_name, stat_value
FROM mysql.innodb_index_stats
WHERE database_name = DATABASE() AND table_name = 'orders'
ORDER BY index_name, stat_name;

SELECT OBJECT_NAME, COUNT_STAR, SUM_ROWS_EXAMINED, SUM_ROWS_SENT, SUM_NO_INDEX_USED
FROM performance_schema.table_io_waits_summary_by_index_usage
WHERE OBJECT_SCHEMA = DATABASE() AND OBJECT_NAME = 'orders';
```

云数据库可能不允许直接查询 `mysql.*` 内部表或以不同方式剥离权限；优先使用官方 `performance_schema`/`sys` schema 表，并只看当前账号可见范围。`sys` 视图名称与权限随版本变化，先用 `SHOW TABLES FROM sys` 确认。诊断数据可能带 SQL 文本，注意脱敏与访问控制。

Go 访问模板（标准库，驱动与参数/PLACEHOLDER 按引擎替换）：

```go
func ListOrders(ctx context.Context, db *sql.DB, tenantID int64, afterID int64) ([]Order, error) {
	ctx, cancel := context.WithTimeout(ctx, 2*time.Second)
	defer cancel()
	rows, err := db.QueryContext(ctx, `
		SELECT order_id, total_cents, currency
		FROM orders
		WHERE tenant_id = $1 AND order_id > $2
		ORDER BY order_id
		LIMIT 200`, tenantID, afterID)
	if err != nil {
		return nil, fmt.Errorf("query orders: %w", err)
	}
	defer rows.Close()
	var out []Order
	for rows.Next() {
		var o Order
		if err := rows.Scan(&o.ID, &o.TotalCents, &o.Currency); err != nil {
			return nil, fmt.Errorf("scan orders: %w", err)
		}
		out = append(out, o)
	}
	if err := rows.Err(); err != nil {
		return nil, fmt.Errorf("iterate orders: %w", err)
	}
	return out, nil
}
```

这段代码的 VALUES 全部通过占位符绑定；表/列/排序方向若必须动态，只能从白名单映射，不拼接请求字符串。`tenant_id` 必须有服务端认证得到的当前租户，不只是 WHERE 条件装饰。超时后连接取消与驱动实现有关；连接池参数、`max_open_conns`、数据库并发上限应一起调。空结果时 `rows` 正常关闭，`QueryContext` 本身不读取所有行，只有迭代完成/关闭后连接才可复用。

## 附录 I：从“索引存在”到“查询正确且划算”

### 统计信息与数据分布

优化器依赖行数、不同值数、NULL 比例、直方图、相关性与索引相关性。批量导入大量数据后统计信息未更新，可能生成灾难计划；过度频繁 ANALYZE 又消耗资源。PostgreSQL 可调整 per-column `attstatstarget`、自动 vacuum/analyze 阈值与多列统计；MySQL 可 `ANALYZE TABLE` 并观察直方图 `information_schema.COLUMN_STATISTICS` 等（按版本权限）。但统计信息永远无法完美预测所有参数，发现参数敏感计划需使用绑定参数探查、计划基线/查询改写或索引调整，不应简单把库切到低隔离级别。

测试集要覆盖真实分位数：大租户、零结果用户、模糊匹配、最新数据、冷历史、以及状态从 pending 变为完成后的分布。只用随机均匀数据会隐藏 skew 与相关性。对比“有/无索引”必须同时验证结果集一致（包括 NULL/排序/分页），否则删除过滤条件或减少数据造成“更快”就是错误优化。

### 数据库写入放大核算

一张表若有多个二级索引，每次 INSERT/UPDATE 可能写聚簇记录 + 各二级索引 + undo/redo/binlog；更新被索引的列才会改对应二级索引，但主键更新通常牵动所有二级索引。LSM 引擎的多个索引/物化视图还会增加 flush/compaction 与写放大。线上的 QPS 上限往往由写放大和复制带宽决定，而不是 SELECT 数。新增索引前记录写吞吐、redo/binlog 字节、复制延迟、缓冲池命中与写延迟；灰度观察一个完整业务周期。

### 常见反模式清单

| 反模式 | 为什么错 | 改法 |
| --- | --- | --- |
| 所有列各建索引 | 写放大、优化器选择困难、缓存浪费 | 按核心查询建组合/局部/覆盖索引并删除冗余 |
| 对低选择性列单独建 B-tree | 过滤 50% 行可能仍选全表扫描，维护无收益 | 组合更有选择性列、分区/列存/物化，观测后决定 |
| 对 `WHERE lower(name)=...` 仅建 `name` 索引 | 表达式不匹配 | 建匹配表达式索引并改变查询或生成列 |
| `LIKE '%kw%'` 指望普通 B-tree | 无稳定前缀无法按序定位 | 全文索引、三元组（扩展）、外部搜索，并测召回 |
| 强制 hint 让索引出现 | 数据变化后计划更坏，升级/统计变更失效 | 修正谓词/索引/统计，用 baseline 时记录过期条件 |
| 深分页 OFFSET | 扫描丢弃成本线性增长 | keyset、search_after、导出游标 |
| 用 SELECT 查完再决定唯一性 | 并发下仍可能写重 | 唯一约束 + 事务/错误处理 |
| 删除索引前只看“从未命中” | 副本统计不完整、统计窗口短、只读流量不在主库 | 查询日志、业务 owner 确认、副本/慢日志、灰度观察 |
| 创建索引未限制并发/复制 | 高峰构建拖垮 I/O，DDL 排队、从库延迟 | 在线算法、停/节流阈值、窗口、残余 INVALID 检查 |

## 附录 J：验收记录模板

```text
变更：
数据库/引擎/扩展版本：
表数据量/分区/索引大小：
原查询与 EXPLAIN ANALYZE 摘要（实际行数、循环、buffers、耗时）：
新增/修改索引 DDL 与并发参数：
结果一致性校验方式（行数、checksum、抽样、边界）：
写放大与复制延迟：
冷/热缓存延迟分位与并发：
失败/回滚步骤：
观察窗口与负责人：
```

对于“每类索引”的 Go 集成，不需要复制十几份 `main` 函数：把每种访问方法封装在 repository 中，用统一 `context.Context`、参数绑定、结构化错误、连接池与 `rows.Err()`；SQL 放在迁移脚本或版本化查询文件里，数据库扩展/版本由集成测试镜像固定。真实执行 `EXPLAIN` 验证访问路径，而不是靠注释声称“这里会走索引”。

## 附录 K：分区、物化视图与分布式数据库中的索引

### 分区不是索引的替代品

分区把一张逻辑表切成多个物理段，用于生命周期管理/批量删除、裁剪和并行；它不是“自动把热点分摊到多台机器”。MySQL 分区表、PostgreSQL declarative partitioning 的裁剪依赖查询谓词能证明目标分区边界，且分区键与主键/唯一约束的关系有各自限制。例如 PostgreSQL 的分区表唯一约束必须包含分区键，不能只按全局 `id` 建一个跨分区唯一约束（除非应用/其他机制保证）。若查询不带分区键，或分区键被函数/隐式类型转换包住，可能扫描所有分区；分区太多会增加规划时间和每个分区索引的维护成本。按日期范围分区后，删除旧分区通常比重建大量索引/执行大 DELETE 更快，但也要同步清理外键、附件、备份和审计策略。

```sql
-- PostgreSQL 声明式范围分区示例：主键必须包含分区键 created_at
CREATE TABLE events (
  id BIGINT NOT NULL,
  tenant_id BIGINT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL,
  payload JSONB,
  PRIMARY KEY (id, created_at)
) PARTITION BY RANGE (created_at);

CREATE TABLE events_2026_12 PARTITION OF events
FOR VALUES FROM ('2026-12-01 00:00:00+00') TO ('2027-01-01 00:00:00+00');

CREATE INDEX events_2026_12_tenant_time
  ON events_2026_12 (tenant_id, created_at DESC)
  INCLUDE (id);
```

上述父表与分区索引创建应在迁移事务中按版本验证；分区裁剪看 `EXPLAIN` 是否只列目标子表。MySQL 分区键需纳入每个唯一键/主键；`ALTER TABLE ... DROP PARTITION` 只删对应分区数据，不会删除分区定义或自动归档，误删分区无法用普通事务回滚，必须用预先备份/交换分区验证。分区裁剪、分区数量、文件句柄、元数据锁和复制延迟都要压测，不要给不同租户无限创建分区。

### 物化视图与索引维护

PostgreSQL 的物化视图保存查询结果，可建索引，但默认不会随基表变更自动增量刷新；`REFRESH MATERIALIZED VIEW` 会执行定义查询并替换快照，`CONCURRENTLY` 需唯一索引且降低读阻塞但有额外成本与限制，不能在事务块内执行。Oracle 等支持物化视图日志/增量刷新，但刷新组、一致性和延迟仍需设计；ClickHouse 的物化视图更像写入路径触发器/投影，查询语义和更新限制依引擎而异。不要把三者当作相同“缓存”。刷新任务要可重入、监控滞后、失败重试，读取方应知道数据新鲜度；在视图上建索引可以加速查询，但刷新期间索引重建/碎片和并发读要验证。

```sql
-- PostgreSQL：为物化视图的并发刷新准备唯一索引，再按低峰/阈值调度
CREATE MATERIALIZED VIEW daily_sales AS
SELECT tenant_id, created_at::date AS day, sum(total_cents) AS amount
FROM orders
GROUP BY tenant_id, created_at::date;
CREATE UNIQUE INDEX daily_sales_pk ON daily_sales (tenant_id, day);
REFRESH MATERIALIZED VIEW CONCURRENTLY daily_sales;
```

如果要求“每次写入立即可见”的精确汇总，用事务内更新聚合表/触发器 + 唯一约束校验或实时查询；物化视图的延迟不满足该契约。汇总表写入要防并发更新丢失（原子增量或版本条件），定期全量重算校验，不能只依赖索引。分区扫描与物化视图叠加会增加刷新峰值 I/O，需错峰/并发控制。

### 分布式/云数据库：索引仍遵循局部性

TiDB 等分布式数据库把行/索引映射到 Region 并按 Raft 复制，索引写入会放大复制/存储、可能产生热点；全局二级索引、聚簇/非聚簇表、分区与排序规则与 MySQL 有兼容但不完全相同，`EXPLAIN` 会显示 cop tasks/tiKV 访问。主键选择可能决定行数据与索引的物理分布，随机 UUIDv4 与单调 ID 的写入热点/倾斜特征需在目标架构实测；分布式数据库可在线扩容/DDL，但跨 Region 事务、JOIN 下推、统计信息和执行计划会引入新的代价。CockroachDB、Spanner 等也类似：索引不是零成本元数据，跨地域一致性等级/延迟预算决定读副本/读写路由。任何“加一个索引立即加速”在分布式架构都不成立，必须测 tuple churn、存储放大、Region 热点、事务重试与在线 DDL 对副本的影响。

读写分离/只读副本上的索引与主库相同或由复制执行，建立索引也会在主库/副本应用造成延迟；某些云服务允许副本延迟创建但副本查询可能落后。备份/恢复会保留索引体积但可能需重建统计信息；物理备份恢复后的执行计划与主库不一致，要重新分析并验证。

## 附录 L：搜索、分析、向量索引的故障模式与容量估算

### 全文搜索的倒排和段合并

Elasticsearch/OpenSearch 的每个分片由若干 Lucene segment 构成，写入先形成新段/缓存，refresh 使文档可搜索，后台 merge 合并小段并回收旧段。大量小文档频繁 refresh/update 会增加段、段合并与 GC；一条 update/delete 常是版本更新 + 删除标记，旧数据回收发生在 merge，磁盘占用不会立刻下降。Mapping 增加新字段通常可动态扩展，但修改已有字段类型/analyzer 通常需 reindex；滚动升级/别名切换/兼容查询可用别名指向旧新索引，回滚要考虑写入双写与消费者切换，不是简单 `PUT /index`。主分片数常在建索引时确定且影响并行与路由；副本增加检索吞吐/可用性但写入要复制全部副本。按时间索引 + ILM 管理冷热层，避免把 retention 当成自动删除保证。

容量估算不是“1 TB 原文配 1 TB 磁盘”就完：倒排词典、posting list、doc values、stored fields、副本、段合并瞬时的额外空间和磁盘水位都要算。查询 `match` 的分词与 `term` 的精确词项、字段长度归一化、BM25 参数、分片路由与查询类型影响相关性；业务要用带标注的相关性测试集评估而不是只测 QPS。高亮、聚合、排序字段开启 doc values/fielddata 有内存/磁盘成本（text 字段的 fielddata 往往需显式开启且易耗尽内存）；用 keyword 子字段/索引排序，而不是把全文 text 当排序键。`search_after` 需稳定的唯一排序 tie-breaker 和一致的 PIT/查询视图，否则并发刷新下可能重复/漏项；scroll 消耗资源，适合离线导出。

安全上给每个租户 filter 条件但在超大共享索引上，过滤可能在高召回后才应用，导致租户间资源干扰/时序侧信道；按租户索引/分片、文档级安全与查询模板需结合，但不能用“记得加 term 查询”保证多租户隔离。索引删除/别名切换要有权限控制、审计和备份 (snapshot 仓库需验证恢复)；搜索引擎通常不是主交易账本。

### 列存/OLAP 常见慢因

ClickHouse 慢查询排查顺序：读取行/字节数是否比预期大几个量级 → 过滤条件是否匹配排序键/分区键 → 是否函数包裹/类型转换/OR 组合破坏裁剪 → 是否扫描太多 part/分区 → 是否聚合/排序/join 超出内存导致落盘或报错 → 是否 join 右表过大/广播失败 → 是否并发查询争用内存/CPU。`system.query_log`、`EXPLAIN`、查询 profile/指标按版本查询；不要照搬 MySQL 的 B-tree 诊断。ORDER BY 把低基数列放前面可能减少有效裁剪；选择高选择性前缀与业务查询模板需一起设计。物化视图/Projection 能提前聚合，但会增写入、存储与回填复杂度；更新历史数据后要重建或替换物化结果，并校验口径。

### 向量索引：召回、过滤与更新

pgvector 示例中 HNSW 参数 `m` 控制每层连接数，`ef_construction` 控制构建候选，查询 `hnsw.ef_search` 控制动态候选（可事务/session 设置）；`m/ef_construction` 越大通常召回/内存/构建时间越高，不是线性。IVFFlat 的 `lists` 与 `probes` 需在有足够训练数据后创建；数据分布变化会使聚类/列表不再适合，重建要双缓冲/蓝绿切换。`CREATE INDEX` 对 HNSW 可用 `maintenance_work_mem`；并行构建、WAL 和复制延迟要算。索引大小、构建内存、查询内存都要纳入数据库资源监控；索引构建失败/版本升级后要校验方法、opclass 与 `indisvalid`。

ANN 的精确率要用同查询 q 的暴力结果做 Recall@K（Top-K 拦截召回）；过滤后召回与全局召回不同：若只对 `tenant_id=...` 过滤，HNSW 先找全局邻居可能全被过滤，需按过滤选择率采用分区、过滤前候选/迭代扫描、专用 filtered index（目标版本支持）或放宽 ef_search，且验证不会漏掉大量目标。删除/更新频繁会导致 HNSW 图质量下降/标记删除，需重建或 vacuum/维护策略；embedding 模型升级不可直接混索引，保存向量版本并双写/回填/离线对比/切流/回滚。稀疏向量、二值量化、降维是额外近似选项，必须验证业务质量与内存收益，不是默认必要。

## 附录 M：性能诊断工作流与可复现压测

### 从慢查询到可解释计划

1. **采集**：日志脱敏后的规范化 SQL、执行时间、返回行数、错误/取消、锁等待、buffer/IO、参数样例；按 fingerprint 分组。PostgreSQL `pg_stat_statements`、MySQL performance_schema/sys 、云监控都可做起点，但采样/权限/重置窗口不同。
2. **重放**：在隔离副本用相同数据分布与参数，运行 `EXPLAIN (ANALYZE, BUFFERS, SETTINGS)`，比较估算行数与实际行数、loops、过滤掉的行、扫描/返回比例。PG 的 `EXPLAIN` 默认不执行 DML；只对 SELECT（确认为只读）或事务回滚中执行 `EXPLAIN ANALYZE`，避免线上实际写入/触发副作用。MySQL `EXPLAIN ANALYZE` 会执行语句，禁止对生产写 SQL 随手运行。
3. **诊断根因**：谓词不可索引/函数隐式转换 → 改写表达式或匹配索引；索引选择性不足/统计过期 → 分析分布或优化索引，不做全表 skip；返回结果少但扫描多 → 检查排序/过滤/回表/分页；只取几列却大量随机 IO → 覆盖/投影或改变访问路径；高并发锁等待 → 事务拆分、热点治理、重试；连接池等待 → 区分 DB 执行慢和获连接慢。
4. **变更与验证**：一次改一个主要变量，保留基准环境、查询集合、数据分布、缓存状态和并发模型；比较结果一致性和 p50/p95/p99、错误/超时、吞吐、缓冲池/CPU/IO/复制延迟。不要只凭优化器估算成本（cost 是内部相对单位，不是毫秒）或翻倍缓存后的速度断言算法收益。

### 可复现实验模板

```text
版本: PostgreSQL x.y / MySQL x.y / 扩展版本
数据: 行数、平均行宽、热/冷比例、字段基数、NULL/倾斜、索引占用
查询: 规范化 SQL、绑定参数取值分布、返回行数、隔离级别、超时
基线: 5 轮，记录原始延迟/IO/buffers/计划与实际行数；标明预热
候选: 仅变更索引/查询/SQL 改写，重复相同轮次，避免并发测试互相污染
结论: 哪个指标改善、哪个退化、对写入/复制/内存的代价、适用边界与回滚
```

压测要避免 coordinated omission：按固定速率产生请求并记录从计划发送到收到的时间，而不是等线程空闲才发；开放环模式下请求等待线程也算延迟。对重试单独计数，避免一次用户动作被放大成多个请求却只统计 HTTP 成功率。对查询缓存/OS page cache 的热身状态明确，冷启动测试需重启实例/清缓存成本很高，改为独立环境；事务隔离/外键/触发器/认证也必须照生产配置。指标展示分位数时说明样本量和统计不确定性，小样本不要报“p99.999”。

### 上线的五个门槛

* **正确性**：SQL 结果对空值/边界/排序一致；唯一/非空/外键不靠应用假设；数据库版本、扩展、字符序、时区与生产一致。
* **性能**：目标并发/数据量下 p99 与资源满足 SLO；不只有热点单条；写入/复制/备份/恢复也能接受新索引；查询超时与降级已演练。
* **迁移**：索引创建不锁业务超过窗口；失败可取消/清理 INVALID；新代码可回滚；统计信息/计划稳定。
* **安全**：所有值参数化、动态标识符白名单；敏感列脱敏/加密与访问控制；查询日志/EXPLAIN 输出限权；多租户隔离在数据库策略与接口两处校验。
* **可运维**：索引命名/owner/用途/删除条件文档化；容量/慢查询/锁/复制/索引膨胀有告警；定期审查冗余/未用索引但结合业务窗口；备份恢复与升级脚本已演练。

## 附录 N：按访问模式选索引的快速索引表

| 业务访问模式 | 首选起点 | 次选/前提 | 反例 |
| --- | --- | --- | --- |
| 按主键/租户 ID 点查 | 主键/唯一键 + `(tenant_id, id)` 组合 | 覆盖投影/连接拆分 | 用 OFFSET 深分页或只给低基数 tenant 单独建索引 |
| 最近 N 条按时间 | `(tenant_id, created_at DESC, id DESC)` | 分区裁剪 + 局部索引 | 随机 UUIDv4 聚簇主键造成写分散；函数包裹时间列 |
| 状态队列（pending→done） | 部分索引或 `(status, created_at)` + 队列锁/SKIP LOCKED 方案 | 按状态分区/归档 | 给 status 单独建索引且每个状态占一半行；无界轮询 |
| 标签包含/JSON 属性 | 原生关联表 + 组合索引 | GIN + 操作符类、表达式 GIN | 把 `jsonb::text LIKE '%tag%'` 当索引查询 |
| 全文搜索 | 专用搜索引擎或目标库全文+经验证的 analyzer | 过滤字段 keyword/组合查询 | 对长文本建普通 B-tree；中文用英文词干分析器 |
| 地理半径/最近邻 | PostGIS geography GiST 或引擎空间索引 | 边界框预筛 + 距离精排 | `geom::geography` 查询但只为 geom 建索引 |
| 大日志时间范围（物理相关） | BRIN 做粗裁剪 + 分区 | B-tree 用于高选择性点查；列存用于聚合 | 乱序更新/小表强用 BRIN 或把 BRIN 当精确查找 |
| 向量 Top-K | 确定性向量 + 合适 ANN 索引/opclass | 精确扫描对照、分区/过滤策略 | 召回未测就宣称生产准确率/延迟；embedding 混版本 |
| 宽表聚合 | 列存/物化视图/预聚合 | 稀疏/跳过索引、分区裁剪 | 高频单行更新放纯列存大表；小批写导致大量 part |
| 低并发编辑/唯一性 | 唯一约束 + 乐观锁/版本号 | 冲突重试与业务提示 | 只靠“先 SELECT 没有重复”防并发 |

索引设计最终是一个有证据的成本收益选择：为每个新增索引写明支撑的查询、采样执行计划、预期写入/存储/复制成本、回滚条件与负责人，再上线观察。没有这样的记录，索引会从加速器变成长期技术债。

## 相关阅读

* [核心大表结构修改的实践](/posts/tech/practice/backend/big-table-alter-add-field/)
* [高并发设计](/posts/tech/practice/backend/10k-system/)
