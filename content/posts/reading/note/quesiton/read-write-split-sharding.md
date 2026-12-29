---
title: "读写分离与分库分表如何设计"
date: 2026-05-10T19:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["阅读/笔记/问题"]
tags: ["数据库", "分库分表", "golang"]
---

## 问题

单机数据库的容量和性能有上限，如何通过读写分离和分库分表来扩展？分片键如何选择？跨分片查询如何处理？如何用 Go 实现一个分库分表中间件？

## 回答

读写分离主要分摊读流量和降低主库读压力，分片主要分摊单库的存储量与写吞吐；两者都不能自动带来强一致或无限扩展。正确顺序通常是：先优化 schema/索引/查询与连接预算，再用缓存、只读副本，最后才按明确容量目标分片。截至 2026-12 核对的产品行为与边界见第五节。

### 一、读写分离：先定义允许读到多旧的数据

典型拓扑是主库接收写，若干个副本接收只读查询。PostgreSQL 流复制默认是异步的，主库提交后副本上存在可见延迟；同步复制通过 `synchronous_commit`（`on`、`remote_write`、`remote_apply` 等）和 `synchronous_standby_names` 把提交确认扩展到副本，代价是写事务 RTT 与等待副本的可用性风险。MySQL 也有异步复制、半同步复制与 Group Replication 等不同机制；不能笼统说“主从同步”或“从库总能立即读到”。

核心是复制延迟和读己之写（read-your-writes）：

| 需求 | 可行方案 | 代价与边界 |
|------|----------|------------|
| 写后立即读自己的修改 | 同一请求/会话内写后读主库；或把一致性窗口 pin 到主库 | 主库读压力增加；固定“写后 N 秒读主”只是启发式，无法覆盖长时间延迟 |
| 能等待到指定位点 | PostgreSQL 可取得主库 WAL 位点，在副本等待重放到该 LSN（新版提供 `WAIT FOR LSN`，旧版本需用 replay LSN 轮询/应用层等待） | 需要驱动/代理支持，等待有超时，不能无限阻塞请求 |
| 按 GTID 追赶 | MySQL 使用 GTID 记录写事务集，在副本执行等待已执行事务集的函数或由中间件跟踪 | GTID 只定位事务，不保证副本已应用到你需要的所有 read view；需按版本文档验证 |
| 全量强一致读 | 同步复制设置足够副本确认，或关键读走主库 | 写延迟、可用性下降/上升取决于同步提交级别与 quorum；仍不是跨库事务 |

PostgreSQL 19 文档专门给出“read-your-writes”方式：从主库取得 `pg_current_wal_insert_lsn()` 之类的位点，让副本在重放到该位点前等待。注意取得位点的时机要在提交之后，且要确认该位点覆盖事务提交记录；`pg_current_wal_lsn()` 与 insert LSN 的语义不同。等待失败/超时后应回主库或返回明确错误，而不是悄悄从落后副本读。

Go 中不要用一个进程级 `lastWrite` 时间戳代表所有用户。应由请求/会话携带“是否读到自己的写”的约束，并把它下传路由层；连接池不能混用同一副本故障时的主库连接：

```go
package dbroute

import (
	"context"
	"database/sql"
	"sync/atomic"
	"time"
)

type Router struct {
	Master   *sql.DB
	Replicas []*sql.DB
	next     atomic.Uint64
}

// Session 的一致性只绑定这个逻辑会话，不能用全局时间戳替所有用户 pin 主库。
type Session struct {
	router      *Router
	pinnedUntil time.Time
}

func (s *Session) Write(ctx context.Context, query string, args ...any) (sql.Result, error) {
	res, err := s.router.Master.ExecContext(ctx, query, args...)
	if err == nil {
		s.pinnedUntil = time.Now().Add(2 * time.Second) // 只是启发式，不是位点一致性保证
	}
	return res, err
}

func (s *Session) Read(ctx context.Context, query string, args ...any) (*sql.Rows, error) {
	if time.Now().Before(s.pinnedUntil) || len(s.router.Replicas) == 0 {
		return s.router.Master.QueryContext(ctx, query, args...)
	}
	n := s.router.next.Add(1)
	replica := s.router.Replicas[(n-1)%uint64(len(s.router.Replicas))]
	return replica.QueryContext(ctx, query, args...)
}
```

这段示例只展示会话 pin 与主库回退；它没有实现 GTID/LSN 等待、副本健康检查、延迟阈值和超时预算。生产中间件还应：对副本做健康/延迟探测，超过阈值摘除并回主库，避免“所有从库都落后但请求继续打过去”；事务内所有语句固定同一节点，绝不能在主库 `BEGIN` 后从副本继续；读副本查询也要设置与入口预算一致的上下文超时；主库故障切换时，旧连接失败、连接池重连与路由表的版本切换要一起完成。

延迟指标要看“主库当前位点 − 副本已重放位点”，而不能只看 `Seconds_Behind_Source` 或单个时间戳。PostgreSQL 可比较 `pg_current_wal_lsn()` 与副本的 `pg_last_wal_replay_lsn()`/`pg_stat_replication`；MySQL 可看 `performance_schema.replication_applier_status*` 与 GTID 集合。副本延迟为 0 也不代表同步复制已就绪，要区分接收、落盘、重放三个位点。

### 二、分库分表：路由不变量先于代码

分片前要写下容量目标：数据增长速率、保留周期、单库/单表目标大小、写入 QPS、索引/副本/备份窗口、DDL/恢复时间、故障域和查询模式。假设每月新增 1 亿行、平均（含索引前）0.5 KB，月增约 50 GB；12 个月约 600 GB，若索引和行开销合计约 2 倍则约 1.2 TB，副本再按副本数另计。目标若为单分片 150 GB 以下，则至少需要 8 个分片（1.2 TB / 150 GB），还要为峰值增长、重建和余量增加分片数。这个例子只用于展示算法，真实值要用写入放大与 `pg_total_relation_size`/`information_schema.tables` 量出来。

**固定逻辑分片 + 映射到物理库**通常比直接 `hash(key) % N` 更容易在线扩缩容：先选较多逻辑桶（如 64、256 或按容量算出的质数/2 的幂），每个物理库承载一组桶。扩容时迁移桶而不是改所有 key 的模数。Redis Cluster 用 16384 个固定 slot 并通过 `MOVED`/`ASK` 重定向，是这一思路的专门形态；它不代表可以直接照搬到自己数据库，也不意味着 slot 迁移没有短暂不可用。

分片路由必须满足：

1. **同一业务键在所有语言/服务中路由一致**：明确整数还是字符串、字符串编码、是否有符号、哈希函数与种子；不要用 Go `map` 的随机种子、进程随机盐或随运行时不同的 `hash/maphash`。数字和字符串 `"123"` 不应被隐式视为同一个键；若业务需要，先规范化为固定字节长度。
2. **总桶数不能取错**：`db = bucket / tablesPerDB`，`table = bucket % tablesPerDB`，其中 `bucket = hash(key) % (dbCount × tablesPerDB)`。原示例分别做 `shardIdx % dbCount` 和 `shardIdx % tableCount`，只使用了 `lcm(dbCount, tableCount)` 个有效组合；例如 2 库 × 4 表只用到 4 个分片，另 4 个“表”没有相应数据或数据分布不均。
3. **路由表是受控配置**：规则、实际库连接、表名白名单在启动时验证并在路由版本变化时原子切换；分片键变更等于数据搬迁，需迁移工具与双写/回放，不应静默更新。
4. **SQL 不靠 `strings.Replace` 重写**：`strings.Replace` 会替换列名、别名、字符串常量、注释和其他表名，产生错误结果甚至注入。使用 SQL 解析器/ORM 元数据生成带标识符引用的实际表名，或在中间件协议层解析；无法静态确定分片键的 SQL 应拒绝或明确走受控的 scatter-gather。

下面是一个正确的路由核心（省略连接池、事务和 SQL 解析），其中的哈希只针对已规范化的 `bucketKey`：

```go
package shard

import (
	"database/sql"
	"fmt"
	"hash/fnv"
	"strings"
	"sync"
)

type ShardRule struct {
	DBCount      int
	TablesPerDB  int
}

type Route struct {
	DBName    string
	TableName string
	DBIndex   int
	TableIdx  int
}

type ShardRouter struct {
	mu      sync.RWMutex
	rules   map[string]ShardRule
	dbNames []string // 长度为总库数，初始化后由原子快照替换
	dbs     map[string]*sql.DB
}

type ShardRoute struct {
	Route
	DB *sql.DB
}

type ShardedDB struct {
	router *ShardRouter
}

func (r *ShardRouter) RouteAll(logicTable string) ([]ShardRoute, error) {
	r.mu.RLock()
	rule, ok := r.rules[logicTable]
	dbNames := r.dbNames
	dbs := r.dbs
	r.mu.RUnlock()
	if !ok || rule.DBCount <= 0 || rule.TablesPerDB <= 0 {
		return nil, fmt.Errorf("invalid shard rule for %q", logicTable)
	}
	out := make([]ShardRoute, 0, rule.DBCount*rule.TablesPerDB)
	for dbIndex := 0; dbIndex < rule.DBCount; dbIndex++ {
		if dbIndex >= len(dbNames) {
			return nil, fmt.Errorf("db index %d exceeds routing table", dbIndex)
		}
		db := dbs[dbNames[dbIndex]]
		if db == nil {
			return nil, fmt.Errorf("db %q has no connection", dbNames[dbIndex])
		}
		for tableIndex := 0; tableIndex < rule.TablesPerDB; tableIndex++ {
			out = append(out, ShardRoute{
				Route: Route{
					DBName: dbNames[dbIndex], TableName: fmt.Sprintf("%s_%04d", logicTable, tableIndex),
					DBIndex: dbIndex, TableIdx: tableIndex,
				},
				DB: db,
			})
		}
	}
	return out, nil
}

func mix64(x uint64) uint64 {
	// SplitMix64 的最终混合步骤：先获得稳定、雪崩较好的 64 位值再取模。
	// 生产应固定该函数版本，并用跨语言测试向量约束实现。
	x += 0x9e3779b97f4a7c15
	x = (x ^ (x >> 30)) * 0xbf58476d1ce4e5b9
	x = (x ^ (x >> 27)) * 0x94d049bb133111eb
	return x ^ (x >> 31)
}

func (r *ShardRouter) Route(logicTable, bucketKey string) (Route, error) {
	r.mu.RLock()
	rule, ok := r.rules[logicTable]
	dbNames := r.dbNames
	r.mu.RUnlock()
	if !ok || rule.DBCount <= 0 || rule.TablesPerDB <= 0 {
		return Route{}, fmt.Errorf("invalid shard rule for %q", logicTable)
	}
	total := rule.DBCount * rule.TablesPerDB

	// 这里要求 bucketKey 已做字符集/数值规范化；字符串哈希的实现必须与测试向量一致。
	hash := mix64(stableStringHash(bucketKey))
	bucket := hash % uint64(total)
	dbIndex := int(bucket / uint64(rule.TablesPerDB))
	tableIndex := int(bucket % uint64(rule.TablesPerDB))
	if dbIndex >= len(dbNames) {
		return Route{}, fmt.Errorf("db index %d exceeds routing table", dbIndex)
	}
	return Route{
		DBName:    dbNames[dbIndex],
		TableName: fmt.Sprintf("%s_%04d", logicTable, tableIndex),
		DBIndex:   dbIndex,
		TableIdx:  tableIndex,
	}, nil
}

// FNV-1a 是此处可运行的确定性示例，分布质量并不优于专用哈希；
// 更换算法时必须升级路由协议版本并准备数据迁移，不能只改一个函数。
func stableStringHash(s string) uint64 {
	h := fnv.New64a()
	_, _ = h.Write([]byte(s))
	return h.Sum64()
}

// quoteIdent 是 MySQL 方言的标识符引用；其他数据库替换为各自规则。
func quoteIdent(s string) string {
	return "`" + strings.ReplaceAll(s, "`", "``") + "`"
}
```

这里的 FNV-1a + `mix64` 是可运行、确定性的最小实现，不代表它的分布或抗碰撞性能满足所有业务。哈希算法是协议的一部分：若替换为 xxHash、SipHash 等，要固定库版本、种子与输入编码，写出 Go/Java/Python 共享的测试向量，并检查 `uint64` 溢出、空串、负数、Unicode 归一化与最大键长。整数键应先转 `uint64` 再 `mix64`；不要对同一数值键在不同路径分别按 int 和字符串哈希。

### 三、跨分片查询与分布式事务

**结果合并。** 如果每个分片都按 `(sort_key, unique_key)` 排序并返回 Top-K，可在内存里用大小为 K 的小顶堆做 k 路归并；总排序键必须包含唯一 tie-breaker，否则相同排序值的行在不同分片间可能漏/重。不要加载所有行再 `sort.Slice`，那会把分片收益变成应用 OOM。没有唯一 tie-breaker 的深分页无法保证稳定；`OFFSET` 越深，每个分片需要读取并丢弃的行越多，改用基于游标的 keyset pagination。

**聚合。** `COUNT`、`SUM` 可直接合并；`AVG` 不能把各分片平均值再平均，应先分别取 `SUM` 与 `COUNT` 再相除；`MIN`/`MAX` 可合并，`COUNT(DISTINCT)`、精确百分位、复杂 HAVING/JOIN 往往需要重分布或专用分析库。跨分片二级索引需要全局索引表或按查询字段再建一份分片，索引一致性要额外维护。

**把行留在分片内。** `[]*sql.Rows` 返回给上层是个常见陷阱：它会同时占用每个分片的连接，调用方稍慢就耗尽管道；中途一个分片失败时如果 `continue` 静默忽略，结果就是不完整但看似成功。正确做法是每拿到一个分片的结果就完整扫描、检查 `rows.Err()` 并关闭，再把标量/小批数据汇总；并发 fan-out 用有限并发信号量、`context` 取消所有未完成任务、任何分片错误都返回明确失败（或按业务定义的 partial-success 协议标注缺失分片）。

```go
func (s *ShardedDB) CountByTable(ctx context.Context, logicTable string) (int64, error) {
	routes, err := s.router.RouteAll(logicTable)
	if err != nil {
		return 0, err
	}
	var total int64
	for _, route := range routes {
		var n int64
		err := func() error {
			rows, err := route.DB.QueryContext(ctx,
				"SELECT COUNT(*) FROM "+quoteIdent(route.TableName))
			if err != nil {
				return err
			}
			defer rows.Close()
			if !rows.Next() {
				return sql.ErrNoRows
			}
			if err := rows.Scan(&n); err != nil {
				return err
			}
			if err := rows.Err(); err != nil {
				return err
			}
			return nil
		}()
		if err != nil {
			return 0, fmt.Errorf("count %s/%s: %w", route.DBName, route.TableName, err)
		}
		total += n
	}
	return total, nil
}
```

`quoteIdent` 必须是数据库方言的标识符引用函数，表名只能来自规则和已校验元数据，不能拼接用户输入。该示例是串行扇出，延迟是各分片之和；对延迟敏感时使用有界并发，并设每分片超时和全局截止时间，避免尾分片拖死整个请求。

**事务与一致性。** 单分片事务保持 ACID；跨分片写不能靠本地 `Begin` 覆盖多个数据库。常见做法是按业务键保证操作落单分片、用 Outbox/消息与幂等消费者实现 Saga 补偿、或建立专门的对账/重试任务。XA/2PC 能提供原子提交，但会放大锁持有时间、协调者故障恢复成本和性能开销，是否可用取决于数据库/驱动与业务容忍度，不能默认开启。全局唯一约束在分片数据库中通常需要单独的唯一发放器或去重表；唯一索引只在其所在分片内生效。

**分片键的选择**要同时看基数、分布、不可变性和访问模式。用户维度常见 `user_id`；订单若主要按买家查则按 `buyer_id`，商家后台查询则需要额外的商家索引/异构视图，不能同时把一张表按两个键等值均匀分片。时间范围分片便于归档和范围查询，却会在当前时间分片形成写热点；可用“时间桶 + 用户哈希”或先按业务键再在桶内按时间分区。热点大客户要单独识别、拆分或限流，哈希均匀不会消除单 key 热点。

**扩容迁移。** 固定逻辑桶、逐桶搬运时，先用快照/备份建立目标副本，再回放 binlog/WAL 到接近追上，短暂停写或双写保证一致，校验行数/校验和/业务抽样后切换路由并保留回滚。双写要明确失败处理、顺序、幂等和冲突优先级；不能假设两次写总有一致结果。迁移期间限速、监控复制延迟和旧库负载，先演练 DDL 与回滚耗时。

### 四、容量与压测示例

目标不是“分片越多越快”，而是让单分片在峰值下满足写延迟、复制延迟、备份/恢复与 DDL 窗口。假设在线写入峰值 5,000 TPS、每个分片在 p99 100ms 内能稳定处理 800 TPS，则至少需要 7 个分片，考虑故障域和高峰留 30% 余量后选 16 个逻辑桶；若选 2 的幂便于扩容，则可以考虑 16→32/64 的迁移，而不是上线时直接定 1024 导致过多小表和查询扇出。查询 QPS 还受每个分片副本读能力限制；bill-of-materials 里要把副本、索引、WAL 和临时排序空间算进去。

压测至少覆盖：最常见的按键等值查询、时间范围查询、分页、聚合、批量写和跨分片扇出；模拟一个分片变慢/不可用、一个副本延迟增大、路由表切换、数据库主库切换、DDL 锁等待。观察每分片 QPS/p99/连接数/CPU/IO、副本延迟、错误分类、跨分片查询放大系数、连接池等待与应用 GC；不要只对空表或单个热点做基准。

### 五、截至 2026-12 核对：产品机制和常见误区

- PostgreSQL 流复制默认异步；`synchronous_commit=remote_apply` 会让主库等待同步副本重放，才把提交视为完成，适合需要读己之写的特定事务，但通常需专门的事务级设置，不能配置一个全局开关后就认为所有只读查询都强一致。`synchronous_standby_names` 需指定足够候选副本，否则主库写入会等待缺失的同步副本（PostgreSQL 文档明确警示）。复制槽会保留 WAL，但无人消费的槽可能撑满 WAL 磁盘，必须监控并设置保留上限。
- MySQL 的 dubbo/代理读写分离不是数据库语义的一部分；半同步复制提升的是提交确认强度，不是“任意副本实时一致”。`FOR UPDATE SKIP LOCKED` 等特性与版本相关；分片中间件对语句的改写和事务支持要在目标版本上做回归。
- 分库分表工具（ShardingSphere、Vitess、MyCat 等）能承担 SQL 解析、路由、改写、结果归并或部分分布式事务，但“支持分片”不代表所有 SQL/事务/子查询都可透明执行。选型要列出不支持的语句、分页/聚合语义、DDL 流程、扩缩容方式、故障降级和运维边界；生产优先用官方支持的数据库版本矩阵，避免只照 README 的示例。
- Redis Cluster 的 slot 映射是固定 16384、CRC16 后取模，不是 2^32 环形虚拟节点，也不提供跨 slot 原子多键事务；这属于缓存方案，不应与数据库分片规则混用。一致性哈希适合缓存归属、可重建数据，数据库分片还需要持久化迁移和路由版本管理。
- 读写分离与分片是两套正交问题：每个分片仍需要主从高可用；读写分离不增加写吞吐，副本读也可能因重放冲突、长时间查询、连接数或网络分区而不稳定。先明确每类数据的一致性等级、允许的陈旧时间和读副本回退策略，再谈“扩展”。

**验证清单：**

1. 对路由函数做黄金向量测试，确认整数/字符串/负数/Unicode/空值、边界桶、`dbCount×tablesPerDB` 分配、所有分片可达且无遗漏；并发配置版本切换时旧请求仍使用一致的规则快照。
2. 在副本延迟、只读故障、主库切换下验证写后读、等待位点超时、会话 pin、连接池重建与错误返回；确认没有在事务中途切节点。
3. 对 `QueryAll`/聚合/分页做故障注入：单分片失败、取消、超时、结果重复/缺失，验证返回错误或明确 partial 标记、连接不泄漏、内存不随总行数增长。
4. 演练扩缩容、WAL/binlog 回放、双写冲突、校验和与回滚；校验数据行数和业务不变量，吞吐达标后再切主路由。

来源：[PostgreSQL 文档：Log-Shipping Standby Servers（含流复制、同步复制与 read-your-writes）](https://www.postgresql.org/docs/current/warm-standby.html)、[PostgreSQL 当前版本说明](https://www.postgresql.org/docs/current/index.html)、[MySQL 8.4 Replication](https://dev.mysql.com/doc/refman/8.4/en/replication.html)、[MySQL GTID Concepts](https://dev.mysql.com/doc/refman/8.4/en/replication-gtids-concepts.html)、[Redis Cluster specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)、[Apache ShardingSphere 文档](https://shardingsphere.apache.org/document/current/en/overview/)、[Vitess 文档](https://vitess.io/docs/)。

## 相关阅读

- [数据库连接池如何设计与实现](/posts/reading/note/quesiton/database-connection-pool/)
- [一致性哈希算法如何设计与实现](/posts/reading/note/quesiton/consistent-hashing-design/)
- [分布式 ID 生成方案如何设计](/posts/reading/note/quesiton/distributed-id-generation/)
