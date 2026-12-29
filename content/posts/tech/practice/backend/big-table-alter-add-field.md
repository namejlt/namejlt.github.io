---
title: "核心大表结构修改的实践"
date: 2025-07-31T11:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
featured: false
categories: ["技术/实践/后端"]
tags: ["数据库"]
---

## 核心结论：先消除误解，再设计变更

大表 DDL 的风险来自**锁排队、数据复制/回填、副本延迟和不可逆的数据语义变化**，不是“表一大就必然锁几小时”。不同版本、存储引擎、列类型和操作差异很大：加一个可空列可能是短暂元数据变更，也可能触发表重建；删除列在部分 MySQL 版本可走 INSTANT/INPLACE 路径，在 PostgreSQL 通常不再逐行擦除，但磁盘空间不会立刻归还。必须按实际版本核对，不能套用“删列必重写、加列必无锁”的口诀。

截至 2026-12 核对，官方行为以当前 [MySQL 8.4 Online DDL](https://dev.mysql.com/doc/refman/8.4/en/innodb-online-ddl.html)、[MySQL 列操作矩阵](https://dev.mysql.com/doc/refman/8.4/en/innodb-online-ddl-operations.html#online-ddl-column-operations)、[PostgreSQL ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html) 与 [TiDB 在线 DDL/元信息锁说明](https://docs.pingcap.com/tidb/stable/metadata-lock/) 为准；数据库小版本会改变支持矩阵。

## 变更前：把“是否允许执行”量化

1. 记录 `SELECT VERSION()`、引擎、分库分表拓扑、主从/多活、数据量、行宽、索引数、外键、触发器、分区和生成列。检查最近的备份可恢复性与磁盘余量：`COPY` 或 ghost 表可能同时容纳旧表、新表和日志。
2. 明确变更是可加列、回填、修类型还是删列。类型收窄、字符集转换、改主键/索引列常导致整表重写或逻辑不可逆；加列若只是业务读取兼容，应先用“Expand–Migrate–Contract”。
3. 估算复制延迟、binlog 保留、挂起 DDL 持锁的风险。MySQL 的 `ALTER TABLE` 需要元数据锁，短暂的独占时刻也可能被长事务或慢查询卡住；等待中的 DDL 还会阻塞后来的请求。PostgreSQL 的不少 `ALTER TABLE` 需要短暂的 `ACCESS EXCLUSIVE`，同样受长事务影响。设置 `lock_timeout` 与重试，在可回滚的窗口执行；不要无故取消正在复制数据的在线变更，避免留下临时表或复制异常。

## 通用在线迁移流程

### 1. Expand：只增加兼容结构

先加可空列（必要时带默认，由业务校验），旧代码可继续写；新代码同时兼容新旧列。字段命名、类型、字符集和排序规则先统一，禁止把数据迁移和业务规则大改绑成一个不可回滚发布。

```sql
-- MySQL：显式选择算法，避免优化器默认选到不期望的 COPY
ALTER TABLE orders ADD COLUMN new_feature VARCHAR(255) NULL, ALGORITHM=INSTANT;

-- PostgreSQL：无可变默认值的可空列是元数据变更；仍需短暂 ACCESS EXCLUSIVE
ALTER TABLE orders ADD COLUMN new_feature VARCHAR(255);
```

`ALGORITHM=INSTANT` 不可用时 MySQL 会报错，这是安全网：应停下来查原因，不要静默改成锁表 `COPY`。即使元数据变更很快，也须监控元数据锁、长事务与主从延迟；INSTANT 还受行版本数量、列位置/类型和具体版本的限制。`ALGORITHM=INPLACE, LOCK=NONE` 表示“不允许降级为阻塞并发 DML 的路径”，不支持就直接失败，适合作为受控发布中的断言。

### 2. Backfill：应用兼容 + 分批回填

在线变更期间，旧代码仍在写。要决定：

* 应用双写新旧列：同事务写两处，读优先新值，缺失回旧值；发布顺序和回滚需兼容；
* 数据库触发器或 binlog 工具同步增量：注意触发器对吞吐、锁与复制的影响，以及工具对触发器的兼容限制；
* 只回填静态历史数据，随后单独处理增量，不假设“凌晨没人写”。

按稳定游标分片，而不是一次性全表 `UPDATE` 或大 `OFFSET`：

```sql
-- 示例：必须有稳定、唯一的排序键；批次大小与 sleep 由压测/延迟决定
UPDATE orders
SET new_feature = COALESCE(old_feature, 'pending')
WHERE order_id > ? AND order_id <= ?
  AND new_feature IS NULL;
```

每批记录已完成主键水位，使用幂等条件更新，才能在中断后续跑；并发新写入或删除可能跳过/重复处理，需由应用双写或日志补偿覆盖。按库的 CPU、IO、缓冲池、锁等待、复制延迟与业务 p99 做自适应限速和暂停开关，回填完成后再次扫描差异，不只依赖“脚本退出码为 0”。

### 3. Validate：一致性、约束与可读性

用快照或校验批比较新旧值、NULL 数与分布；`COUNT(*)` 与示例校验不能证明全量一致。对新代码做可回滚灰度，确认旧代码仍能写、新代码能读旧数据。PostgreSQL 可先加 `CHECK ... NOT VALID`、后台 `VALIDATE CONSTRAINT`，再 `SET NOT NULL`，比直接 `SET NOT NULL` 更容易控制锁：

```sql
ALTER TABLE orders
  ADD CONSTRAINT orders_new_feature_nn CHECK (new_feature IS NOT NULL) NOT VALID;
ALTER TABLE orders VALIDATE CONSTRAINT orders_new_feature_nn;
ALTER TABLE orders ALTER COLUMN new_feature SET NOT NULL;
ALTER TABLE orders DROP CONSTRAINT orders_new_feature_nn;
```

`VALIDATE` 仍需扫描表，会取得与其他 DDL 冲突的锁级别（不是完全无锁）；最后 `SET NOT NULL` 在某些版本/条件下可借助已验证 CHECK 跳过二次扫描，但应在目标版本和实际约束上验证，不能假定永远瞬时。PostgreSQL 11+ 对添加**非易失常量默认值**避免重写表数据；`now()` 等稳定表达式与 volatile 函数要区分，易失默认仍可能触发表重写。实际以官方文档为准。

MySQL 将列从 NULL 改为 NOT NULL 可能需复制/重建，不能照搬 PostgreSQL 的 NOT VALID 约束语法（MySQL 不支持该写法）。可在影子表/新表上带约束创建，通过在线工具回放增量后切换；或保留应用约束并证明读写路径不产生 NULL。MySQL 8.0.16+ 的 `CHECK` 会执行，但加约束仍可能扫描/重建，需要按版本验证。

### 4. Contract：真正移除旧结构前先停用

先停止代码读写旧列并观察所有调用方：主应用、离线任务、报表、CDC/ETL、缓存序列化、只读副本查询都要列出。随后移除旧字段。删除不是“发布即无感”：索引、统计信息、外键、列依赖、视图/存储过程、应用回滚包都可能仍引用它；先删依赖或保留兼容版本。

## MySQL 专用建议

### 原生 Online DDL

MySQL 8.0+ 有多种列操作支持 INSTANT，但支持范围与版本、行格式、是否在末尾、列类型、是否修改默认值等有关。先在相同版本的隔离数据副本执行，读取警告并观察 `Rows`、锁等待和复制延迟，再在生产按低峰窗口执行。`DROP COLUMN` 不是一律整表 COPY 或一律瞬时：请对照具体版本的矩阵，并注意空间未必回收、表结构版本、统计信息和后续重建成本。删除多个列/索引别拼成一个巨大变更，拆开可以缩短失败恢复半径。

### gh-ost 与 pt-online-schema-change

两者都是影子表方案，不等于零影响：

* **`gh-ost`** 是**无触发器**设计，读取 Row-Based Binlog 并异步把增量重放到 ghost 表，同时分块复制存量、做校验，在受控切换时执行表重命名。它需要合适的 binlog 行格式/镜像与保留窗口、主键/唯一键、权限和复制拓扑校验，需配置负载阈值、复制延迟阈值、节流与 cut-over 策略。细节见 [gh-ost triggerless design](https://github.com/github/gh-ost/blob/master/doc/triggerless-design.md) 与 [cut-over](https://github.com/github/gh-ost/blob/master/doc/cut-over.md)。
* **`pt-online-schema-change`** 使用触发器把原表增量写入 ghost 表；要评估触发器冲突、额外写放大、锁等待和外键。官方用法与限制见 [Percona pt-online-schema-change](https://docs.percona.com/percona-toolkit/pt-online-schema-change.html)。

两者末尾切换都需要 `RENAME TABLE` 类操作并获取元数据锁；如果长事务或大量并发访问一直占着锁，切换会等，长时间等不到就得延期/中止。没有“完全不影响线上”的保证。上线前在副本/影子环境演练失败、暂停、切换和回滚；不要让工具默认自动决定生产切换。

## PostgreSQL 专用建议

* 可空无默认列：更新系统目录，通常不重写堆表，但仍需短暂 `ACCESS EXCLUSIVE`。
* 添加带默认列：PostgreSQL 11+ 对非易失常量默认值可仅改元数据；volatile 默认值、类型转换等仍可能重写。`ADD COLUMN ... DEFAULT ... NOT NULL` 不是跨版本统一安全的捷径，先确认版本与表达式。
* 修改类型：能二进制兼容的放宽/收窄各不相同，许多路径会重写；对 `varchar(n)` 收窄、整数类型转换必须做实际数据校验并规划切换。
* `DROP COLUMN`：通常只是令列不可见并改元数据，表不立即缩小；物理空间回收需后续 `VACUUM`/重写（如 `VACUUM FULL` 或 `pg_repack`），这些操作会锁表/产生额外空间与 IO，需单独变更窗口。
* 所有操作设置会话级 `lock_timeout`，例如在短事务里先 `SET lock_timeout = '2s'`，失败后退避重试；禁止在等待元数据锁时无限占住连接。`CREATE INDEX CONCURRENTLY` 不能放在事务块中，失败可能留下 INVALID 索引，需检查并重建。

## 表设计与 JSON：减少未来 DDL 不等于消除变更

* **预埋 `reserved_col_1`**：类型与语义很快过时，几乎不推荐。
* **JSON/JSONB**：适合稀疏、非核心检索的扩展属性。它并不能自动获得强类型、外键、每键约束和好统计；更新文档会写整值/TOAST，索引需针对具体表达式/路径设计，GIN 并非覆盖所有查询。PostgreSQL 的 GIN、MySQL 的生成列/多值索引和多副本行为会受版本限制。
* **EAV 行模型**：适合属性数量、类型高度动态且能接受复杂查询与连接的少数系统；通常用“实体 + 固定核心列 + 少数 JSON 属性”比全量 EAV 更易维护。
* **冷热拆分**：把低频大字段放扩展表能降低主表行宽与扫描成本，但引入一致性、事务和额外查询。是否值得由实际行宽、页数、读写模式决定，不把“拆表”作为默认答案。

## TiDB 在线 DDL：优势与边界

TiDB 使用在线异步 schema 变更，DDL 状态在集群中推进；从 v6.3 起提供元信息锁，v6.5 默认开启，使 DDL 在切换元数据时等待旧事务并避免多数相关 DML 报错。它仍会**等待长事务**，消耗 PD/TiKV 调度和存储资源，并受版本、DDL 类型、集群负载与副本健康影响；不是提交后立即无成本完成。见 [TiDB Metadata Lock](https://docs.pingcap.com/tidb/stable/metadata-lock/)。

TiDB 也不是“最终方案”：它把分片、调度和分布式一致性下沉到数据库，但需要评估热点、分布式事务代价、GC、备份恢复、跨区延迟、成本、SQL 兼容差异和团队运维能力。多数企业先采用原生在线 DDL 或成熟的影子表工具，通常就能安全完成字段变更；引入 NewSQL 应由整体业务与运维约束驱动，而不是单次加列。

## 删除字段的推荐路径

1. **停止使用**：代码与所有下游停止读写，记录版本和调用方；不要只全局搜索字段名，序列化标签、动态 SQL、缓存和报表也要检查。
2. **观察与拦截**：观察至少覆盖一个完整业务周期；数据库权限/审计可检测旧对象访问。不要急着改名，先确认无旧版本实例或外部客户端。
3. **可选重命名**：将列暂时重命名可让残留引用快速失败；重命名本身要获得元数据锁，也可能影响依赖对象、复制和 ORM，先确认兼容性。不是“一定瞬时”。
4. **删除与归档**：有数据保留要求则先脱敏归档并验证可恢复，低峰使用在线工具或原生支持的算法删除。备份/PITR 的保留期决定误删后能否恢复，备份本身也要做恢复演练。

## 生产变更清单

| 阶段 | 证据 |
| --- | --- |
| 设计评审 | 版本矩阵、顶层表结构、预估行数/磁盘、锁与复制影响、回滚/不可逆边界、备份确认 |
| 预演 | 生产同版本、同引擎、相近数据量和并发；执行 `EXPLAIN`/DDL 警告，记录锁等待与复制延迟峰值 |
| 执行 | 低峰窗口、`lock_timeout`、可回滚检查点、批次节流、暂停开关、监控 CPU/IO/锁/主从延迟/错误率 |
| 验证 | 全量/抽样对账、约束检查、应用回归、复制一致、旧实例兼容、业务指标，保留可回滚发布包 |
| 收尾 | 清理临时表/触发器/工具配置，撤销多余权限，归档 runbook；删除旧列后验证空间与统计信息 |

## 变更矩阵与预演 SQL

下表用于需求评审，不代替目标版本官方矩阵；同一操作在 8.0.29、8.4、最新 9.x 和云数据库分支可能不同。

| 操作 | MySQL/InnoDB 典型路径 | PostgreSQL 典型路径 | 必查项 |
| --- | --- | --- | --- |
| 末尾加可空列 | 支持时 Instant；否则可能 INPLACE 重建 | 元数据变更 | 锁超时、行版本上限、从库应用、列位置 |
| 任意位置加列 | 较新版本可能 Instant，旧版可能重建 | 元数据变更，位置不决定重写 | 版本、行格式、是否触发行版本限制 |
| 加带默认的非空列 | 依版本/类型/默认表达式，可能 Instant 或重建 | 常量非易失默认通常元数据；易失默认重写 | 默认是否重写历史数据、是否需兼容旧应用；不要默认判断 |
| 修改 NULL 为 NOT NULL | 常见需重建，核查约束策略 | 可 CHECK NOT VALID→VALIDATE→SET NOT NULL | 数据是否真的无 NULL、校验锁、SET 是否重扫 |
| 加索引 | 部分可 INPLACE/LOCK=NONE，写流量与合并成本 | `CREATE INDEX CONCURRENTLY` 可并发，不能放事务块 | 空间、失败残余 INVALID、从库延迟、并发 DML 对构建等待 |
| 删除列 | 新版可 Instant；否则可能 INPLACE/COPY；不保证回收空间 | 元数据隐藏列，不立即释放磁盘 | 版本、应用回滚、依赖对象、后续真正回收空间的操作 |
| 改列类型/字符集 | 视兼容性可能重建，常不能并发写 | 多需重写表 | 截断/溢出、排序规则索引重建、跨版本复制解析 |

MySQL 预检可以在只读会话里确认能力，但真正算法仍应以目标表 DDL 的报错/警告为准：

```sql
SELECT VERSION(), @@innodb_file_per_table, @@innodb_default_row_format;
SELECT COUNT(*) AS rows_estimate, AVG_ROW_LENGTH, DATA_LENGTH, INDEX_LENGTH
FROM information_schema.TABLES WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'orders';
SHOW CREATE TABLE orders;
-- 在隔离副本上执行真实语句并记录元数据锁、耗时、复制延迟；不要直接拿生产表试验
ALTER TABLE orders ADD COLUMN new_feature VARCHAR(255) NULL, ALGORITHM=INSTANT;
SHOW WARNINGS;
```

MySQL 8 的 Online DDL 文档指出 INSTANT 受行版本数量等条件约束；达到上限时需要重建表来“压缩”行版本，重建不是瞬时。不要一次发几十条 `ADD/DROP COLUMN` 改变多个依赖、生成列和索引；拆开后可定位失败点。给 `UPDATE` 回填加 `lock_wait_timeout`/语句超时与主从延迟暂停阈值；使用应用连接池之外的迁移账号，限制最大并发。复制格式与 GTID/位点要同步监控，gh-ost 或 pt-osc 的副本延迟可能比主库写入更早告警。

PostgreSQL 预检：

```sql
SELECT version();
SELECT pg_size_pretty(pg_total_relation_size('orders'));
SELECT pid, state, xact_start, wait_event_type, wait_event, left(query, 120)
FROM pg_stat_activity
WHERE datname = current_database() AND xact_start IS NOT NULL
ORDER BY xact_start
LIMIT 20;

-- 单独会话，短超时；超时回滚后重新评估，不在重试循环里无界等待
BEGIN;
SET LOCAL lock_timeout = '2s';
ALTER TABLE orders ADD COLUMN new_feature varchar(255);
COMMIT;
```

`pg_stat_activity` 只能看到当前活跃语句/会话，长空闲事务同样持锁；`pg_locks` 与 `pg_blocking_pids()` 可定位阻塞链。数据库指标要同时看连接数、长事务、锁等待、复制槽/延迟、checkpoint、临时文件、I/O、autovacuum 等。回填过程中不要反复打开/关闭事务导致长快照（长事务会阻止清理并增大膨胀）。对 `NOT VALID` CHECK，约束会在新写入时强制但存量可暂不满足，因此上线顺序必须先让新写不再产生 NULL，再开始验证；否则 `VALIDATE` 会失败且校验阶段仍持锁/扫描。应先在应用层清理脏值并记录剩余异常，再从低峰启动 VALIDATE，监控取消/重试策略。

```sql
-- 检查残留和大小；大表 COUNT 可能很慢，先用限额探测及统计信息，验收时再准确校验
SELECT order_id FROM orders WHERE new_feature IS NULL ORDER BY order_id LIMIT 100;
-- 验证完成后确认约束状态为 validated；PG 中可查看 pg_constraint.convalidated
SELECT conname, convalidated FROM pg_constraint
WHERE conrelid = 'orders'::regclass AND conname = 'orders_new_feature_nn';
```

## 工具切换的可操作检查单

1. **基线**：记录主库/从库版本、复制方式、binlog 格式（gh-ost 需要 ROW；核对 binlog_row_image 等要求）、GTID、表主键/唯一键、外键、触发器、分区、生成列与视图。gh-ost 对许多外键、触发器和表结构有限制，旧版/云环境未必允许；pt-osc 会新增触发器，可能与既有触发器冲突或触发业务递归。
2. **容量**：gh-ost 在目标库建 ghost 表，存量复制占用与原表相近空间，binlog 重放和校验也需要资源；确保磁盘余量和写流量预算。不要用“表 100 GB，新列 20 B，所以空间只增 2 GB”估算影子表。
3. **节流**：配置复制延迟阈值、主库负载阈值、最大写入节流、分块大小与 sleep，让工具在压力过高时暂停。阈值应该联动值班告警，迁移工具不能独占 DBA 账号权限；用户只授予所需对象和连接权限。
4. **校验**：gh-ost 提供 checksum 校验，校验失败的结果必须作为阻塞信号而不是自动忽略；pt-osc 有 `--dry-run`、`--no-drop-old-table` 等选项，先演练。影子表阶段应用仍走旧表，因此最终校验要覆盖回放完成后的增量，并再次确认无在途复制事件。
5. **切换**：cut-over 是短时刻的 `RENAME TABLE`，必须等待旧表上的长查询/事务释放元数据锁，并确保切换时新旧增量都被处理。停业务写入的简单方案适合维护窗口；不停写方案要处理切换窗口内写入被路由到哪张表、应用是否缓存表名、后续工具清理失败如何恢复。不要无计划反复重试 cut-over：长时间排队会产生更多等待请求。
6. **回滚**：保留旧表，不要默认 drop；确认新代码能读旧表、旧代码能读新表，记录切换 binlog 位点/时间点。数据一旦已写入新列/新值，回滚代码不能自动把数据退回旧表示。备份/PITR 必须演练到可查询状态；影子表失败时清理 ghost 表/触发器/附加表并确认无残留锁。

## 发布编排、观测与恢复剧本

建议把一次字段迁移拆成独立可恢复阶段，每一阶段有进入/退出条件和负责人：

| 阶段 | 主要动作 | 成功证据 | 失败处置 |
| --- | --- | --- | --- |
| 0 版本与拓扑冻结 | 确认数据库/库表/复制拓扑/工具版本；导出 show create/架构图；建立备份 | 版本矩阵与高风险清单评审通过；PITR/备份验证 | 版本不支持、无备份或磁盘不足则停止并改方案 |
| 1 Expand | 加可空列/新索引，旧兼容代码继续 | 表结构目标一致；无长时间锁、从库追平、错误率正常 | 按锁等待/超时中止；不要反复盲重试；必要时清理临时对象 |
| 2 写兼容 | 新应用版本写新旧/双读兜底；灰度 | 新旧列在写路径全覆盖，故障回滚到旧版本时旧列仍可用 | 回滚代码版本；未开始回填前最安全 |
| 3 回填 | 按主键水位批量回填，节流/续跑 | 水位推进、延迟在阈值内、无锁等待失控、对账逐步收敛 | 暂停任务、保留水位；调小批次/错峰；分析数据异常，不覆盖合法新写 |
| 4 校验与约束 | 全量/分区对账；修改约束/索引；观察 | 不一致为 0 或有业务确认；约束状态符合预期；复制追平；业务回归 | 解除新约束或回滚 Expand；保留已回填数据，修复脚本幂等 |
| 5 Contract | 停用旧字段读写，下游确认；观察；物理删除/归档 | 旧对象访问为 0；回滚窗口已过；备份可用；业务和计费对账 | 恢复旧列/旧代码需兼容版本；无法恢复则前向修复并通知 |

**观测 SQL/指标示例**：对 MySQL 看 `information_schema.innodb_trx` 的最长事务与锁等待、`performance_schema.metadata_locks` 的 pending、`SHOW REPLICA STATUS`/`SHOW SLAVE STATUS` 的 Seconds_Behind_Master/复制错误、`Threads_running`、缓冲池读命中与磁盘 IO；PostgreSQL 看 `pg_stat_activity` 的最长事务、`pg_stat_replication` 的 `replay_lag`、锁等待、临时文件、autovacuum 进度与 `pg_stat_statements` 前后延迟。不同版本/托管服务可能禁部分系统视图，应以云厂商监控补足。

**规模与长尾**：不要在全表回填事务中每批都 `ORDER BY` 非索引列或 `OFFSET`，否则越往后越慢；主键可以稳定分页但不等同于均匀写入，若写入速度高，应使用水位边界并允许新数据由应用同步或后续小批次补扫。一次更新百万行会生成大量 undo/redo/binlog、造成复制延迟和缓冲池污染；批次大小从 500–2000 行起步由实测决定，并让每批都可重入。`UPDATE ... WHERE id BETWEEN ? AND ?` 可能扫描间隙，使用按主键游标和 `FOR UPDATE` 范围需评估锁范围，不要同时跑多个无序回填实例。

**删除与存储回收**：逻辑删列后，磁盘数据是否释放取决于引擎和版本；PostgreSQL 列被标记 dropped，后续 `VACUUM FULL`/`pg_repack` 才能回收，且会锁/占双倍空间；MySQL 按目标版本矩阵判断，之后可能需 `OPTIMIZE TABLE`/重建，但重建本身又需要窗口和副本。若业务只允许软删，把 `archived_at`/状态建模成显式字段比物理删列更符合审计要求；若需物理删除以满足隐私保留期限，先验证删除是否作用于索引、备份、CDC、日志和物化视图，而不是改完主表就算完成。

**上线前最后复核**：目标 DDL 在隔离副本成功且有锁/性能数据；生产窗口无关键任务；监控与告警就绪；回填脚本能从水位续跑；新代码发布与回滚包都存在；旧表名/引用/序列化都已覆盖；值班人知道何时必须中止。任何一条不能给出证据，就不应在高峰期执行。

## 相关阅读

* [数据库索引一览](/posts/tech/practice/backend/db-index-summary/)
* [高并发设计](/posts/tech/practice/backend/10k-system/)
