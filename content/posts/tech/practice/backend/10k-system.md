---
title: "高并发设计"
date: 2025-10-18T14:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
featured: false
categories: ["技术/实践/后端"]
tags: ["系统设计"]
---

## 先定义目标，再谈“1 万 QPS”

“10k QPS”不是架构验收标准。至少要把它拆成：读/写比例、峰值与突发系数、请求体大小、p99 延迟目标、可接受的受理后完成时间、超卖下限、重复下单语义、故障时优先保可用还是保一致。下面的秒杀样例只针对一种场景：**同一活动、同一商品、限购一件**。它以“至少一次投递、至多一次有效副作用”为目标；用户看到 `202 Accepted` 只表示请求已被持久化受理，不等于已经买到。

截至 2026-12 核对，Redis 与 Kafka 的官方语义仍然是理解本设计的基础：[Redis EVAL](https://redis.io/docs/latest/commands/eval/)、[Eval 脚本介绍](https://redis.io/docs/latest/develop/programmability/eval-intro/)、[Kafka 消息投递语义](https://kafka.apache.org/documentation/#semantics)。单机 Redis 的脚本吞吐会随命令复杂度、持久化、复制和网络变化；Kafka 的确认策略只描述消息复制，不会替业务数据库去重。

## 不变量与第一个决策

必须始终成立的不变量：

1. 一个活动内一个用户至多一个有效订单；
2. 任意时刻有效订单数不大于已释放库存，取消、超时释放必须同样入账；
3. 同一 `request_id` 的重试不会二次扣减或二次发券；
4. 返回“已下单”前，订单结果已经能被查询，不依赖可能消失的消费者内存。

最危险的写法是把 Redis 扣减与 Kafka 发送拼成“看似原子”的两步：

```text
Redis 扣库存成功 → Kafka 发送超时 → 返回失败 → 用户重试 → 再次扣减
```

发送超时不代表 Kafka 没收到：Broker 可能已经提交，只是响应丢了。反过来先发 Kafka 再扣 Redis，也可能在扣减失败后留下一个有效命令。Redis 事务、Lua、Redis 锁都不能和 Kafka/MySQL 组成一个原子事务。至少一种效果必须先成为唯一事实源，其余系统只能重放、补偿或推导。

## 推荐主链路：先持久化命令，再幂等落账

### 1. 接入和耐久受理

1. 网关完成认证、限流、参数校验，由服务端确定 `activity_id / product_id / 价格版本`，绝不信任客户端传来的价格、库存或用户身份。
2. 客户端带 `Idempotency-Key`。API 生成全局唯一 `request_id`（UUIDv7 可用于排序，但唯一性不能只靠时间）。
3. API 将命令写入 Kafka 并等待耐久确认。生产端至少配置 `acks=all`；对重试敏感时启用幂等生产端并按官方约束配置。应用仍须以 `request_id` 去重，因为生产端幂等不覆盖“业务副作用”。
4. Broker 持久确认后返回 `202` 和 `request_id`，表示“受理”；发布失败则不扣 Redis、不改库存，可直接返回 `503` 让客户端重试。若需要“可恢复的 API 受理状态”，先在业务库提交请求和 outbox，再由 relay 发布，不能同时裸写数据库和 Kafka。

这条链路里 Kafka 是耐久缓冲区，不是库存数据库。活动结束后仍可能重放，因此保留期、清理策略和最终对账都要按重放窗口设计。

### 2. Redis 只做加速，不做事实库存

把活动开关、限购标记、售罄提示、热点元数据放 Redis，可以减少无效访问；不要把它当作唯一库存。把 Lua 的 `GET + DECRBY` 视为“原子”只在单个 Redis 主节点执行某个 key 的脚本时有意义：主从异步复制、故障切换、淘汰或误删都可能让已确认的写入丢失，`WAIT` 也不是强一致提交协议。用 `SADD` 做限购还会留下“已占位但订单失败”的记录，错误路径必须显式定义释放、重试和过期，不能只靠扫库猜。

一个可落地的分工是：Redis 返回“确定售罄”时可以快速拒绝；缓存丢失或未命中则保守地放行到后端判定。Redis 故障时关闭缓存判定，降级为限流后的后端路径，而非根据 `DB 库存 - Kafka 未消费量` 即兴重建。后者在流式消费、并发写入和偏移提交之间存在竞态。

### 3. 消费端把三种结果放进同一个本地事务

消费服务按 `product_id` 或活动分片处理，必要时用单写入者把同一活动的命令串行化。以下数据库结构是 MySQL 8 InnoDB 示意；MySQL 的连接、隔离级别与复制行为见 [InnoDB 事务模型](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-model.html)。

```sql
CREATE TABLE purchase_requests (
  request_id VARCHAR(36) PRIMARY KEY,
  user_id BIGINT NOT NULL,
  activity_id BIGINT NOT NULL,
  product_id BIGINT NOT NULL,
  status ENUM('PROCESSING','CONFIRMED','SOLD_OUT','REJECTED') NOT NULL,
  created_at TIMESTAMP(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  UNIQUE KEY uk_activity_user (activity_id, user_id)
);

CREATE TABLE inventory (
  product_id BIGINT PRIMARY KEY,
  available INT NOT NULL,
  CONSTRAINT chk_available CHECK (available >= 0)
);

CREATE TABLE orders (
  order_id BIGINT PRIMARY KEY,
  request_id VARCHAR(36) NOT NULL UNIQUE,
  activity_id BIGINT NOT NULL,
  user_id BIGINT NOT NULL,
  product_id BIGINT NOT NULL,
  UNIQUE KEY uk_activity_user (activity_id, user_id)
);

CREATE TABLE outbox (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  event_key VARCHAR(64) NOT NULL UNIQUE,
  payload JSON NOT NULL,
  published_at TIMESTAMP(6) NULL,
  UNIQUE KEY uk_event (event_key)
);
```

单个命令的事务形状如下。它是核心语义示意，不是可直接编译的完整服务。

```text
BEGIN
INSERT purchase_requests(request_id, user_id, activity_id, product_id, status)
VALUES (?, ?, ?, ?, 'PROCESSING')
-- 1062 重复键：回滚后查询已存在记录。request_id 命中同一请求；
-- (activity_id,user_id) 命中说明同一用户换了幂等键，返回已有结果或拒绝。

UPDATE inventory SET available = available - 1
 WHERE product_id = ? AND available > 0
-- 影响行数为 0：把请求状态改为 SOLD_OUT，提交；不创建订单。

INSERT INTO orders(order_id, request_id, activity_id, user_id, product_id)
VALUES (?, ?, ?, ?, ?)
UPDATE purchase_requests SET status = 'CONFIRMED' WHERE request_id = ?
INSERT INTO outbox(event_key, payload) VALUES (?, ?)
COMMIT
```

提交成功后才能向 Kafka 确认消费进度。若提交成功而响应丢失或消费进度未提交，重放会遇到 `request_id` 唯一键，查到 `CONFIRMED/SOLD_OUT` 后直接返回既有结果，不能再执行库存更新。若数据库回滚，唯一键和库存更新也一起回滚，可安全重试。`orders` 和 `purchase_requests` 都保留活动内用户唯一键，防止同一用户用不同幂等键绕过限购。

这里仍有一个真实瓶颈：所有请求更新同一个 `inventory` 行时，InnoDB 行锁会把写操作串行化，增加消费者不会让单行变快。先压测确认瓶颈。若确需拆热点，可采用**分桶库存配额**：每个桶有独立行，事务内最多扣一个桶，失败后按有界策略尝试其他桶，并以配额总量作为守恒约束。分桶会让“哪个桶被选中”影响拒绝概率与公平性，必须单独设计、核对总账并说明售罄判定语义，不能把“平均分 16 份”当成自动获得 16 倍写吞吐。

### 4. 批处理与消费进度

`Fetch` 一批不等于可以整批提交。只有这一批中每个命令都已在数据库中落到确定状态（成功、售罄、已处理、永久拒绝）之后，才可提交该批的 **连续前缀** 偏移。可选的加速方式是：先批量拉取，再按数据库事务边界逐条/分组幂等处理；或者先把结果写入独立的幂等账本，再批量合并订单与库存，但合并逻辑仍必须具备唯一键和不重复扣减的证明。

```
拉取一批 → 对每条执行幂等事务 → 记录每条结果
→ 只有前缀全部有确定结果时才提交前缀，崩溃后从未提交位置重放
→ 永久失败（坏 JSON、非法活动）则写入带原因的失败表/DLQ 后再推进
```

不要原样保留“`INSERT IGNORE` 批量插订单，再按消息条数聚合更新库存”。重复消息被忽略后仍被计入聚合数，重放就会多扣库存；把重复键当成事务成功，也可能掩盖唯一的用户限购冲突；一条坏消息或数据库错误若让整批不提交，后面已成功的消息会反复重放。也不要用“不提交等 Kafka 自动重发”代替本地退避、可观测告警和失败上限：在 Kafka 中，未提交的偏移仍属于该消费组，重启通常从已提交位置继续，并不是队列会自动把同一条重新发给任意消费者。

## 故障、补偿与恢复

| 故障点 | 可能状态 | 正确处理 |
| --- | --- | --- |
| 发布 Kafka 超时 | 消息可能存在，也可能不存在 | 用 `request_id` 查询结果或安全重发；不要先扣 Redis 再回滚库存 |
| 消费提交前宕机 | 数据库可能已提交 | 重放命中唯一键，返回既有结果，不再扣库存 |
| DB 提交后、Kafka ack 前宕机 | 结果已持久化、进度未提交 | 同上；offset 可以靠重放推进，不丢正确性 |
| Redis 整体丢失 | 加速信息缺失；不影响主账本 | 切为保守放行或关闭活动降级，禁止直接用 DB 行覆盖热路径 |
| 消息永久不可解析 | 无法进入业务事务 | 有界重试后落入 DLQ/失败表并告警；从连续前缀继续 |
| 下单后调用通知服务失败 | 主交易已完成 | outbox relay 重试，按 event_key 去重；不影响订单事实 |

订单确认后的短信、推送、积分通过同一事务中的 outbox 发出，由独立 relay 至少一次投递；接收方用事件 ID 去重。outbox 也需要积压、重试和清理监控。[Transactional Outbox 语义](https://microservices.io/patterns/data/transactional-outbox.html)是模式资料，实现细节以实际数据库事务为准。

如果运营需要“紧急停售”，控制表写 `ACTIVITY_SUSPENDED` 并等待已受理命令被消费者按活动版本处理，不能用仅存在 Redis 的开关当唯一真相。对账作业应比较：初始库存、有效订单、取消释放、仍在处理的请求和库存余额；核对结果落表，重复跑不得二次修正。

## 其他高并发手段：能用在哪里，边界是什么

### 读写分离

适用于读多写少、能接受复制延迟的查询。让支付结果、余额、刚刚提交的订单等关键读走主库或使用带位点的一致性读；路由不能只按 SQL 关键字判断，事务内混读、重试读、预编译语句和读己之写都需要明确策略。从库同样会因大查询、复制线程和锁竞争变慢，不是无限读扩展。

### 分库分表

能扩展总存储和总写入，但不会自动拆开同一个热点。`product_id` 路由会把同一商品的所有抢占压到单库单行；拆成库存桶或按活动时间分区才可能降低锁竞争，代价是聚合、跨分片事务、扩容搬迁和全局唯一性。不要以“16 个库所以每库 625 QPS”推导可承载，分片数不是吞吐保证。跨库一致性用本地事务加 outbox/Saga 和对账，避免把分布式事务当默认答案。

### 乐观锁与条件更新

`UPDATE inventory SET available = available - 1 WHERE product_id = ? AND available > 0` 本身就是带条件的原子行更新，通常比“先 SELECT 版本再 UPDATE”少一次读写竞争。数据库仍会持有行锁和事务日志，它不是无锁算法。高冲突时限制重试次数、随机退避并把最终结果返回给调用方，勿让失败请求自旋放大风暴。

### CDN 和边缘

CDN 适合静态资源、可公开缓存的商品详情和活动页；缓存键、`Cache-Control`、失效版本和隐私数据隔离必须明确。边缘节点适合返回“活动尚未开始/已结束”和静态页面，不能代替库存的权威扣减。CDN 能吸收部分流量，但不等于完整的 DDoS 防护，也不能缓存用户的个性化结果和认证响应。

## 验证与上线清单

* 用真实数据库和 Kafka 做故障注入：在 Redis 返回后、发布前、发布后、消费前、DB 提交后、offset 提交后分别杀进程；检查每个 `request_id` 的效果恰好一次。
* 并发压测同一活动、同一用户、不同幂等键、重复消息、乱序、取消与释放；检查 `SUM(有效订单 + 可用库存 + 已释放)` 守恒，不允许负库存。
* 记录受理延迟（通常是 202 的时间）、最终确认延迟、消费 Lag、DB 锁等待、重试次数、重复键、DLQ 和库存对账差异，而不是只看接口 QPS。
* Kafka 保留期必须覆盖最长故障恢复窗口；消费者的 `max.poll`/单批处理时长、并发数、背压和 DB 连接池需联合压测。静态库版本确认后记录在部署清单里。
* 数据库备份/PITR 与 Kafka 重放不是同一件事；“最终一致”不能替代对账、告警、人工/自动补偿及重放隔离。

## 容量模型：把“1 万”变成可验证的数字

先用开环到达率 `λ`、平均处理时间 `S`、并发槽位数 `C` 做初算：按 Little 定律，在系统稳定时 `L = λW`，`W` 是受理到结果落账的端到端时间；所需并发至少约为 `λ×S`，再除以目标利用率留余量。比如 10,000 次/秒、每次 DB 事务占用 20 ms，仅这一段的未利用率下界就是 200 个同时在途事务；若连接池与服务端线程只有 50，排队会持续增长。这个计算只用于定容量方向，真正并发受主键锁、WAL/redo、复制、网络和检查点影响，必须压测。

需要分别设目标：网关受理 p99、最终确认 p99、99.9 分位积压清空时间、可接受失败率、单活动最大库存和用户数。若峰值到达为 30k/s 持续 10 秒、后端稳态 5k/s，则队列至少可吸收 `(30k-5k)×10=250k` 条，另加故障恢复余量；Kafka 按字节和分区分片估算磁盘与保留期，不能只按条数。消费者吞吐要大于到达均值并留出恢复余量，而 `10k/s` 的库存写若全部更新一行，增加分区也没用；要么业务接受某活动串行、降低确定性流量，要么用配额分桶。

```text
受理 QPS        = 通过校验并成功持久化到 Kafka 的请求 / 秒
确认 QPS        = 在 SLA 内可查询到 CONFIRMED/SOLD_OUT/REJECTED 的请求 / 秒
有效成交        = 唯一用户、唯一有效订单、库存守恒
消费 Lag        = 最新生产位点 - 已提交位点（按分区求和，同时看最老消息年龄）
数据库锁等待    = 热点行 UPDATE 的 lock_wait_p99 / 超时次数
故障恢复指标    = 杀进程/断网后无人工干预下的 RTO、重复副作用数、对账差异
```

容量测试要使用真实 MySQL/Kafka，而不只是压 API：先单分区递增生产速率测受理极限，再开多消费者观察吞吐是否线性；固定库存和唯一活动测热点锁；分别测空库、1000 万订单、索引膨胀、主从延迟和 checkpoint 刷盘。关闭压测客户端的自动重试再测一次，避免把重试放大误判为吞吐。至少运行 30 分钟稳态和一次 2 倍突发；报告原始样本数、p50/p95/p99、最大延迟、错误类别与资源瓶颈，而不是只给平均 QPS。按 [Google SRE 的监控与负载分摊原则](https://sre.google/sre-book/monitoring-distributed-systems/)看尾延迟和饱和度，单条请求的低均值会掩盖消费者堵住后的大量超时。

## 生产者与代理层：参数不是装饰

Kafka 生产端的耐久确认、幂等生产、重试和顺序要一起理解。`acks=all` 让 Leader 等待当前 ISR 中副本确认；如果 `min.insync.replicas` 与副本因子设置不当，仍可能在可用性优先时接受风险写入。[Kafka Producer Configs](https://kafka.apache.org/documentation/#producerconfigs) 与 [Delivery Semantics](https://kafka.apache.org/documentation/#semantics) 的要点：

| 关注点 | 建议起点 | 失败方式/限制 |
| --- | --- | --- |
| 持久确认 | `acks=all`、合理 `min.insync.replicas`、`replication.factor>=3`（按可用区/成本调整） | 不会让不存在的副本变多；ISR 不足时生产者会失败，API 应返回可重试的 503 |
| 幂等生产端 | `enable.idempotence=true`、`retries>0`、默认/受支持的 `max.in.flight.requests.per.connection<=5` | 只防单个生产会话重试造成的 Broker 重复/乱序，不防业务重复、跨会话重复或消费端重复 |
| 顺序 | 同一业务键进同一分区；避免应用并发多写者依然假设时间顺序 | 分区扩缩容、重试与多生产者仍会改变顺序；消费端按版本/时间戳处理 |
| 背压 | `linger.ms` 适度、`batch.size` 控制批次、`buffer.memory`/超时与错误可观测 | 无限重试/缓冲会把 API 线程拖死；客户端超时并不证明 Broker 未提交 |
| 压缩 | 对较大 JSON/Avro 选可支持的压缩 | 压缩降低网络/磁盘但增加 CPU；查询/审计的解码成本要算 |

API 层要做大小上限、JSON/模式校验、认证和频率限制；活动状态、价格版本、限购规则与商品 ID 的服务端映射在发布前固化到命令中。内部消费不能因为收到 Kafka 消息就信任 `user_id` 或 `price_cents`；消息若可跨系统死信/转发，需签名或至少服务间认证、schema 版本和输入边界。生产消息保留 `schema_version`、`request_id`、`activity_id`、`product_id`、`user_id`、`quantity`、`price_version`、`created_at`，消费者拒绝未知版本并入库失败原因；绝不在日志打印 token。

重试策略：连接失败可在调用方超时预算内退避重发；Broker 已确认但响应超时的“不确定结果”用同一 `request_id` 重发即可，消费端唯一键会处理。API 无状态可水平扩容，但要让超时、连接池与 broker 配额匹配。若使用 `segmentio/kafka-go`、Sarama 或其他客户端，请按实际版本的配置语义核对；不要仅凭某个库的默认重试次数声称“恰好一次”。

## 消费端 Go 骨架：正确性先于速度

以下函数展示一个命令如何在自己的短事务里落账。省略日志脱敏、指标、订单号生成器和重试层；编译依赖 `database/sql` 与 MySQL 驱动。

```go
package worker

import (
	"context"
	"database/sql"
	"errors"
	"fmt"
	"github.com/go-sql-driver/mysql"
)

type Command struct {
	RequestID   string
	UserID      int64
	ActivityID  int64
	ProductID   int64
	PriceVersion int64
}

var ErrPermanent = errors.New("permanent command error")

// Reserve 返回 CONFIRMED、SOLD_OUT、ALREADY_ORDERED 等确定状态。
// 同一个 request_id 重放不会再次扣库存；业务唯一键独立保护限购。
func Reserve(ctx context.Context, db *sql.DB, c Command, newOrderID func() int64) (string, error) {
	if c.RequestID == "" || c.UserID <= 0 || c.ActivityID <= 0 || c.ProductID <= 0 {
		return "", fmt.Errorf("%w: invalid command", ErrPermanent)
	}
	tx, err := db.BeginTx(ctx, &sql.TxOptions{Isolation: sql.LevelReadCommitted})
	if err != nil {
		return "", err
	}
	defer tx.Rollback()

	_, err = tx.ExecContext(ctx, `
		INSERT INTO purchase_requests(request_id, user_id, activity_id, product_id, status)
		VALUES (?, ?, ?, ?, 'PROCESSING')`,
		c.RequestID, c.UserID, c.ActivityID, c.ProductID)
	if err != nil {
		var myErr *mysql.MySQLError
		if !errors.As(err, &myErr) || myErr.Number != 1062 {
			return "", err
		}
		// 在回滚后的独立读里查询已提交结果；若冲突事务尚未提交，上面的 INSERT 会等待它。
		_ = tx.Rollback()
		var status string
		err = db.QueryRowContext(ctx,
			`SELECT status FROM purchase_requests WHERE request_id = ?`, c.RequestID).Scan(&status)
		if errors.Is(err, sql.ErrNoRows) {
			err = db.QueryRowContext(ctx,
				`SELECT status FROM purchase_requests WHERE activity_id = ? AND user_id = ?`,
				c.ActivityID, c.UserID).Scan(&status)
			if err == nil && status == "CONFIRMED" {
				return "ALREADY_ORDERED", nil
			}
		}
		if err != nil {
			return "", err
		}
		switch status {
		case "CONFIRMED", "SOLD_OUT":
			return status, nil
		case "REJECTED":
			return "", fmt.Errorf("%w: rejected request", ErrPermanent)
		default:
			// PROCESSING 不应在已提交行上长期存在；说明前面存在未完成流程，报错交给重试/告警。
			return "", fmt.Errorf("request %s still processing", c.RequestID)
		}
	}

	res, err := tx.ExecContext(ctx, `
		UPDATE inventory SET available = available - 1
		WHERE product_id = ? AND available > 0`, c.ProductID)
	if err != nil {
		return "", err
	}
	n, err := res.RowsAffected()
	if err != nil {
		return "", err
	}
	if n == 0 {
		if _, err := tx.ExecContext(ctx,
			`UPDATE purchase_requests SET status = 'SOLD_OUT' WHERE request_id = ?`, c.RequestID); err != nil {
			return "", err
		}
		if err := tx.Commit(); err != nil {
			return "", err
		}
		return "SOLD_OUT", nil
	}

	orderID := newOrderID()
	if _, err := tx.ExecContext(ctx, `
		INSERT INTO orders(order_id, request_id, activity_id, user_id, product_id)
		VALUES (?, ?, ?, ?, ?)`, orderID, c.RequestID, c.ActivityID, c.UserID, c.ProductID); err != nil {
		return "", err
	}
	if _, err := tx.ExecContext(ctx,
		`UPDATE purchase_requests SET status = 'CONFIRMED' WHERE request_id = ?`, c.RequestID); err != nil {
		return "", err
	}
	eventKey := "order:" + c.RequestID
	payload := fmt.Sprintf(`{"order_id":%d,"request_id":%q,"status":"CONFIRMED"}`, orderID, c.RequestID)
	if _, err := tx.ExecContext(ctx,
		`INSERT INTO outbox(event_key, payload) VALUES (?, ?)`, eventKey, []byte(payload)); err != nil {
		return "", err
	}
	if err := tx.Commit(); err != nil {
		return "", err
	}
	return "CONFIRMED", nil
}
```

骨架仍须配合下列约束才是正确实现：`purchase_requests`、`orders`、`outbox` 在同一事务数据库；订单号生成可重复但不会在同一业务键下产生不同结果，若订单号由外部发号器生成，应在事务前取号或持久化；`JSON` 用参数绑定/结构化序列化，不照抄字符串；上下文取消发生在 `Commit` 附近时，应用无法仅凭 `context.Canceled` 判断事务是否已提交，应让提交阶段使用有界的独立超时，并在错误后以 `request_id` 查询真实状态。不要给事务加过长超时；网络分区时事务可能被数据库回滚，重试必须重新从 `BEGIN` 开始。

`ALREADY_ORDERED` 与重复请求的 HTTP 语义应区分：同一幂等键重放返回原结果（如 200/`request_id` 相同）；同一活动不同幂等键返回 409/明确业务码；`PROCESSING` 返回可轮询的 202 或 409，不再次扣库存。`SOLD_OUT` 是确定业务结果，不要当临时 500 让客户端无限重试。

## Outbox relay 与通知链路

下列 SQL 给出每轮取任务的形状；实际需按 MySQL 版本、索引与事务大小压测：

```sql
BEGIN;
SELECT id, event_key, payload
FROM outbox
WHERE published_at IS NULL
ORDER BY id
LIMIT 100
FOR UPDATE SKIP LOCKED;
-- 在事务外逐条/有限并发发布到 Kafka；发布成功记录 published_at
-- 发布失败不要提前标记；事务需避免覆盖整个网络发送时间
COMMIT;
```

更实用的实现是短事务“租约领取”任务（`locked_until`、`attempts`），发送成功以 `id + event_key` 条件更新 `published_at`，发送结果不确定时重发；多实例用租约/`SKIP LOCKED` 避免重复领取，但崩溃后的租约过期可能重复发送。接收端用事件键幂等：短信/推送供应商可能要求其幂等键，积分账本需唯一事件 ID；第三方不支持幂等时要对账/去重窗口。超过重试上限进入人工队列并告警，不能永久阻塞整张 outbox 表。清理只删除已发布且超过重放/审计保留期的行；未发布积压要按最老年龄告警，不只看总数。

## 消费循环与偏移：把连续前缀说透

```go
// 示意：假设 r 已配置 GroupID；ProcessOne 是上面的幂等事务包装。
for {
	msg, err := r.FetchMessage(ctx)
	if err != nil {
		if errors.Is(err, context.Canceled) { return }
		backoff(ctx); continue
	}
	c, err := decodeAndValidate(msg.Value) // 非法 JSON/未知版本 -> 有界重试后 DLQ
	if err != nil && errors.Is(err, ErrPermanent) {
		if err := toDLQ(ctx, msg, err); err != nil { backoff(ctx); continue }
		if err := r.CommitMessages(ctx, msg); err != nil { backoff(ctx); continue }
		continue
	}
	if err != nil { backoff(ctx); continue } // 不提交，重读同一条

	state, err := reserveWithRetry(ctx, c)
	if err != nil {
		// 可重试错误：退避后重试同一 offset；不要在这里继续 Fetch 下一批并提交更后的 offset。
		backoff(ctx); continue
	}
	metrics.Inc(state)
	if err := r.CommitMessages(ctx, msg); err != nil { backoff(ctx); continue }
}
```

`CommitMessages` 若只提交某条消息，分区后续未提交消息仍会重放；如果先提交 offset 9 而 offset 8 未成功，offset 8 在重启后可能被跳过。**只在当前已处理消息之前无空洞时推进提交位点**。若想批量提交，必须按分区追踪每个 offset 的结果，遇到失败保存住该分区的提交水位，直到失败消息达到确定状态，不能简单 `batch = batch[:0]` 或把成功但未提交的整批丢掉。Kafka 的每次 rebalance 会撤销分区；在 `FetchMessage` 到 `CommitMessages` 之间要检查上下文和撤销事件，必要时用 rebalance callback 的会话模型提交已完成前缀，避免旧消费者持有分区却无法提交/重复提交。库的具体 API 随版本变化，务必按其文档编写集成测试。

JVM 客户端通常用 `max.poll.records` 控单批大小、`max.poll.interval.ms` 控处理间隔；纯 Go `kafka-go` 没有相同默认语义，应按自己的拉取/单条处理/提交周期设计心跳或并发边界。并发处理多条会让完成顺序乱序，只有能为每个分区维护完成集合和最小未提交位点时，才可并行落账；否则单分区串行更简单正确。吞吐靠更多分区/活动分片和足够 DB 连接，而不是放弃提交顺序。

事务型 Kafka 生产者在“读-处理-写 Kafka”链路中可用 `sendOffsetsToTransaction` 把输出与消费 offset 放进 Kafka 事务，但下游只有 `isolation.level=read_committed` 才能不读未提交记录；这仍没有把业务数据库事务包含进去。若消费者既写 MySQL 又写 Kafka，优先本地 outbox；若把 offset 存在 MySQL 而非 Kafka，重平衡后需用保存位点恢复且清理旧位点，复杂度更高，不作为默认方案。

## Redis 的可用性、脚本与恢复边界

* **Sentinel/Cluster 不是同步强一致提交。** 异步复制窗口内主节点宕机可能丢失最后确认写入；`min-replicas-to-write`、`WAIT`、AOF 策略只能降低某类风险，不能把 Redis 变成可跨系统原子提交的数据库。Cluster 中多 key Lua 必须确保所有 key 在同一 hash slot；使用 `{productID}` 等 hash tag 可以让相关 key 共槽，但单槽仍由同一主节点串行执行，跨槽脚本不可直接执行。Lua 应只访问声明的 KEYS、避免随机写/系统时间等非确定性副作用，脚本不要因错误重试反复扣减。
* **脚本幂等不自动成立。** “检查后 DECRBY”只保证脚本执行期间不插入其他命令；客户端超时后重试同一脚本可能再次扣减。若仅作限流/缓存，可接受重复影响；若参与钱或库存，必须有请求 ID 幂等记录、Lua 内部去重键及 TTL 语义，或改用数据库唯一账本。Lua 里的“先查幂等键再扣”能把多命令做成一个原子单元，但键淘汰、主从切换和 TTL 到期后重放仍是边界，不能替代持久事实源。
* **高可用演练。** 分别演练主节点 kill、Sentinel 切换、Cluster slot 迁移、网络分区、只读副本、内存满 `maxmemory-policy`。如策略会驱逐库存/幂等键，正确性立即失效；业务 key 应避免被通用驱逐策略清理。监控 `evicted_keys`、复制偏移差、脚本慢查询与连接池等待。
* **缓存恢复使用 generation。** 若确实把有 TTL 的库存令牌作为前置配额，活动开始时由权威账本生成带 `generation` 的唯一令牌集；网关不能自行把某普通计数复制成权威库存。Redis 丢失后停写、等旧 generation 租约过期、从权威账本重建令牌/标记并提升 generation；旧实例的异步写回若 generation 更小要拒绝。不要运行“`DB stock` 减 `Kafka 积压条数` 再 `SET`”的脚本，因为积压中有取消/拒绝/已落账消息，而且读取不是原子快照。若架构只把 Redis 当性能提示，则丢失后直接关闭提示，不必重建权威库存，这是最简单的恢复设计。
* **熔断状态也要耐久。** 原稿在 Redis 已经疑似故障时还 `SET circuit:product`，此时写入可能也失败。把活动冻结状态存服务端配置/数据库控制表并广播到网关，设置操作人和恢复条件；熔断只阻止新写入，不停止消费者处理已受理命令。恢复前确认所有分区消费到目标水位、所有在途事务结束，再对账并重新开放；对账 SQL 至少要覆盖 `初始可用 + 回补 - 有效占用 = 当前可用`，状态和事件金额重算一致。

## 排查与演练手册

| 现象 | 先查什么 | 不要做什么 |
| --- | --- | --- |
| API 返回 503 增多 | Kafka 写入错误分类、ISR、请求超时、代理连接、Broker 磁盘/网络 | 扣减 Redis 后再异步补 Kafka；把超时一概视为未写入 |
| 受理正常但结果延迟升高 | 消费 Lag 最老年龄、DB 锁等待/连接池、GC、批次处理时间、重平衡频率 | 无限扩消费者而不查单行热点；无界加大批大小 |
| 同一订单短信/积分重复 | outbox 是否至少一次、接收方幂等键、offset 回退范围、事务提交不确定性 | 直接删除重复账本或把重复当消费成功静默跳过 |
| 库存出现负值/订单多于库存 | 约束是否启用、是否有绕过服务写库存、回填/取消是否对账、重放是否绕过幂等 | 直接 `UPDATE inventory` 补差而不留审计与根因 |
| 消费卡住且不停重试 | 坏消息、确定性业务错误、约束冲突、下游超时、重试上限与 DLQ 状态 | 让整批无限重试并阻塞所有活动；直接跳 offset |

故障注入用例必须编号、可重复、有期望：①发布成功但 API 响应丢失，客户端重试；②消费事务提交后 kill，未提交 offset；③已提交 offset 后模拟本地崩溃但输出未完成（若使用 outbox，确认 relay 能补发）；④同一用户十路并发不同幂等键；⑤取消与支付回调乱序；⑥Redis 清库/切主；⑦Kafka 某分区不可用后恢复；⑧数据库主从延迟导致读不到结果。每项核对最终数据库行、outbox 唯一性、消息数与业务可查询状态，而不只核对 HTTP 状态码。

## 更完整的方案取舍

| 方案 | 主要收益 | 新增代价/失败模式 | 何时先用 |
| --- | --- | --- | --- |
| 单库条件 UPDATE + 唯一订单 | 语义最直接、可事务对账 | 热点行串行、连接/写吞吐受单库限制 | 低到中并发、强一致优先、限购规则复杂 |
| Kafka 受理 + DB 幂等账本（本文） | 接入耐久缓冲、削峰、结果可重试恢复 | 最终完成延迟、重复投递处理、Lag/积压与运维复杂度 | 能接受异步确认、需要吸收突发且能保证幂等 |
| 数据库分桶配额 + outbox | 热点拆成多行，总账可核对 | 桶间均衡/释放、分桶策略与迁移复杂 | 单行压测确认瓶颈，且可接受分区配额规则 |
| 中心化排队服务/内存队列 | 单活动顺序清楚、低延迟 | 节点故障丢任务、扩缩容重平衡，通常不适合跨可用区持久性 | 进程内低价值、可丢任务；高价值订单不应仅靠内存 |
| 直接乐观锁版本重试 | 低冲突业务简单 | 高冲突重试风暴、事务重读快照问题 | 编辑类低竞争；不用于万人抢一行 |

“异步必然最终一致”不是业务免责声明：必须定义每种结果何时可见、失败如何通知、如何取消退款、对账由谁负责。若用户需要立即知道是否抢到，可把确认请求做成对 `request_id` 的只读查询，结果表/订单状态就是事实；不要在最终未落账时直接返回“下单成功”。读流量大的商品页与活动页经 CDN/缓存卸载，写操作保持独立入口；查询结果按 uid 与 request_id 做授权，防止通过猜测 ID 查看他人订单。

## 受理 API 的最小实现骨架

下面只演示边界与错误语义，真正编译时需接入项目的认证中间件、日志、指标和 Kafka 客户端。关键点是：客户端不能指定用户、价格或库存，超时不等于消息未写入，查询必须校验订单归属。

```go
type PurchaseRequest struct {
	ActivityID int64  `json:"activity_id"`
	ProductID  int64  `json:"product_id"`
	Quantity   int    `json:"quantity"`
}

type Publisher interface {
	Publish(ctx context.Context, requestID, key string, body []byte) error
}

func HandlePurchase(pub Publisher) http.HandlerFunc {
	return func(w http.ResponseWriter, r *http.Request) {
		if r.Method != http.MethodPost {
			http.Error(w, "method not allowed", http.StatusMethodNotAllowed)
			return
		}
		userID, ok := authenticatedUserID(r.Context()) // 由签名会话/已验证令牌注入
		if !ok {
			http.Error(w, "unauthenticated", http.StatusUnauthorized)
			return
		}
		key := r.Header.Get("Idempotency-Key")
		if len(key) < 16 || len(key) > 128 {
			http.Error(w, "missing or invalid Idempotency-Key", http.StatusBadRequest)
			return
		}
		var in PurchaseRequest
		dec := json.NewDecoder(http.MaxBytesReader(w, r.Body, 32<<10))
		dec.DisallowUnknownFields()
		if err := dec.Decode(&in); err != nil || in.ActivityID <= 0 || in.ProductID <= 0 || in.Quantity != 1 {
			http.Error(w, "invalid request", http.StatusBadRequest)
			return
		}
		// 真实服务在此查活动快照与价格版本，并校验活动时间、库存上限和用户资格。
		// 不要把 in.ActivityID/ProductID 直接当已授权的价格与范围。
		requestID := newRequestID() // 服务端生成的全局唯一 ID
		cmd := mustMarshalCommand(Command{
			SchemaVersion: 1, RequestID: requestID, IdemKey: key,
			UserID: userID, ActivityID: in.ActivityID, ProductID: in.ProductID,
			Quantity: in.Quantity, PriceVersion: 0, // 由服务端活动快照填充
		})
		ctx, cancel := context.WithTimeout(r.Context(), 150*time.Millisecond)
		defer cancel()
		if err := pub.Publish(ctx, requestID, strconv.FormatInt(in.ProductID, 10), cmd); err != nil {
			// 客户端可以带同一 Idempotency-Key 重试；重试仍生成新的 request_id 时，
			// 需要 API 层把 (user,idem_key) 映射到原 request_id，或由消费端业务键去重。
			http.Error(w, "accepted queue unavailable, retry", http.StatusServiceUnavailable)
			return
		}
		w.Header().Set("Content-Type", "application/json")
		w.WriteHeader(http.StatusAccepted)
		_ = json.NewEncoder(w).Encode(map[string]any{
			"request_id": requestID, "status": "ACCEPTED",
		})
	}
}
```

**幂等键映射的细节**：如果 API 每次重试都生成新 `request_id`，数据库只能按“同一活动同一用户仅一单”挡住重复，但无法返回第一次受理的确切 `request_id`，也可能同一用户不同活动或合法多单时失效。高价值场景应在受理层持久化 `(user_id, scope, idem_key) → request_id` 与请求哈希：同键同参数返回原 `request_id`，同键不同参数返回冲突；这张表放独立、可扩展的接入库，或把幂等键作为 Kafka 消息键并让消费者维护映射，代价不同。若业务天然只允许一个活动一单，数据库唯一键是最后防线，接入层幂等映射是可查询性的补充。

若 API 在认证后拿到的 `userID` 来自客户端可伪造 Header，必须只在可信网关剥离外部同名 Header 后注入；服务不能直接信任公网请求头。CDN/WAF 用于活动页可缓存元数据，购买接口设置 `Cache-Control: no-store`，禁止把带 Cookie/订单结果缓存在共享缓存。

## 生产 Kafka 接口接入要点（与库版本无关）

```text
writer := new durable writer factory from config
required: cluster bootstrap from secret config, TLS/SASL where applicable
         acks=all, idempotent producer if supported and tested,
         bounded delivery timeout, retry backoff, per-attempt observability
publishOne:
  ctx with deadline derived from request budget
  key = activity_id + ":" + product_id or request_id by ordering requirement
  value = versioned JSON/Avro/Protobuf; schema validation before enqueue
  await broker acknowledgement; on error record error class, request_id, bytes, latency
close on SIGTERM: stop accepting traffic; flush within bounded deadline; force-exit according to runbook
```

不同版本客户端的重试、幂等生产压缩、批和事务 API 不一样，不建议从博客复制一段初始化代码就投入生产。必须做集成测试：Broker 返回确认前断连、Leader 切换、ISR 不足、消息超过 `max.message.bytes`、Topic 不存在/权限不足、DNS 轮换、证书轮换、Broker 磁盘满。为权限有限的生产账号只授予写必要 Topic，不要复用超级管理员；Schema Registry 或消息模式版本独立治理，禁止把 `password/token` 写进消息与日志。

## 消费并行、事务边界与查询

吞吐不足时，先判断是“分区少导致消费并行不足”还是“单数据库热点行锁”。前者可增加分区并确保同业务键同分区，但增加分区会使按 key 的既有顺序保证在极端情况下需要重新评估，消费组也要同步扩到足够成员；后者增加消费者只会让更多事务排队等同一行锁。消费者批量大小、数据库连接池、`max.poll`/事务时长和下游写入能力要同时调参。典型公式是：每实例并发事务数受连接池与行锁等待约束，`吞吐 ≈ 并发有效事务数 / (事务服务时间 + 等待时间)`，这里的服务时间包括提交与 fsync，不只有 SQL 执行。

事务以单个命令为边界时更易理解正确性和错误恢复；如需批量减少网络往返，可将多个命令合并为一个事务，但任何一条需要永久拒绝时会导致整个事务如何处理要预先定义，并保证重放不重复。不要把“读 100 条 + 一个巨大事务”当无成本优化：长事务延长行锁、undo、MVCC 版本和复制 apply 时间。提交后再更新 Redis 售罄提示是 best-effort，不把它放进正确性路径；若售罄提示丢了，最多再让少量请求到后端得出 `SOLD_OUT`。

结果查询接口根据 `request_id` 返回 `ACCEPTED/PROCESSING/CONFIRMED/SOLD_OUT/REJECTED/EXPIRED`，必须从当前用户会话隔离访问；不要返回他人订单。`PROCESSING` 超过阈值应告警排查消费者/数据库，而不是简单改成成功或失败。接口层缓存状态需短 TTL 或版本化，避免刚变 `CONFIRMED` 后长时间读旧值；客户端轮询使用指数退避与 jitter，有服务端 `Retry-After` 更好。

## 一次压测与故障演练脚本骨架

```javascript
// k6 思路骨架：使用真实认证流程/测试账号，不在脚本里写生产令牌。
import http from 'k6/http';
import { check, sleep } from 'k6';
import { uuidv4 } from 'https://jslib.k6.io/k6-utils/1.4.0/index.js';

export const options = {
  scenarios: {
    accepted_burst: { executor: 'ramping-arrival-rate', startRate: 100,
      timeUnit: '1s', preAllocatedVUs: 200, maxVUs: 2000,
      stages: [{ target: 10000, duration: '10s' }, { target: 10000, duration: '30s' }] },
  },
  thresholds: { http_req_failed: ['rate<0.001'], http_req_duration: ['p(99)<200'] },
};

export default function () {
  const key = uuidv4(); // 同一 VU 重试时复用 key，独立样本才生成新 key
  const body = JSON.stringify({ activity_id: 123, product_id: 456, quantity: 1 });
  const res = http.post(`${__ENV.BASE_URL}/purchases`, body, {
    headers: { 'Content-Type': 'application/json', 'Idempotency-Key': key },
    timeout: '1s',
  });
  check(res, { 'accepted': (r) => r.status === 202 });
  sleep(0.01);
}
```

这个脚本只测受理路径且需补认证、签名与真实压测网络，不证明结算正确性。另写“用户唯一/库存守恒/重复投递”测试：先预热库存与活动，记录受理请求的 `request_id`，并发结束后用数据库/查询接口取齐结果，校验每用户至多一单、确认数+售罄数+拒绝数≤受理数、`available = 初始 - 已确认 - 预留 + 已释放`。用故障注入而不是期望“不会出错”：在各个环节 kill -9、暂停网络、限制 DB/Redis/Kafka 带宽、填满磁盘，观察是否出现重复扣减、offset 跳跃、无限重试或把不确定结果回滚为“从未发生”。

## 技术选型复核表

| 组件/建议 | 本文修订后的结论 | 复核证据 |
| --- | --- | --- |
| Redis Lua 扣库存 | 单脚本原子，但不是持久强一致，也不是分布式提交 | Redis EVAL/复制文档；副本丢失与重放测试 |
| Sentinel/Cluster | 提高可用性，不保证已确认写入绝不丢；Cluster 多 key 受 slot 约束 | 主节点故障/切主测试；Redis Cluster 规范 |
| Kafka `acks=all` | 降低已确认消息丢失风险，需 ISR 配置配合；不等于消费仅一次 | Broker 故障与生产者重试测试 |
| Kafka 幂等生产者 | 仅覆盖生产者会话/分区内序列去重，不防消费端与跨系统重复 | 生产者配置文档与断连重试实验 |
| `INSERT IGNORE` + 聚合扣库存 | 错误：去重与实际扣减分离且忽略错误语义 | 重放测试会出现重复扣减或负库存/顺序丢失 |
| 批量拉取、批量提交 | 只能在完整连续前缀成功后提交，否则会跳过未完成 offset | 失败在批中间位置后重启观察最终结果 |
| Redis 丢失后从 DB 直接重建 | 会把尚未落账命令对应的库存再次卖出 | 构造在途消息重放，验证超卖复现 |
| 取消/退款 | 必须有预算释放账本与状态机，不能直接改库存行无审计 | 对账 SQL 与乱序取消测试 |

最后，任何方案都应写入实际版本号、参数、可观测指标、故障演练结果与责任边界。架构图无法替代一次进程杀死的实验；当业务要求强一致且不能接受异步确认延迟时，选择更直接的事务/队列模型并降低单活动并发，比把多个中间件包装成“原子”更可靠。

## 上线后的复盘与反例

可把一次压测结论写成决策记录：假设“单活动 10 万请求、库存 1000、每用户限购 1、用户能接受 2 秒内查到结果”，压测发现单行库存事务在 8 个消费者时吞吐到 1800/s 后 p99 升至 900 ms，继续加到 32 个消费者吞吐不升、锁超时上升，则瓶颈是热点行而非接入。若业务要求 10k/s 持续吞吐，就需要重新设计配额/分片与活动规则，而不是继续加消费者。反过来，如果 Lag 上升但 DB 锁等待不高，说明消费并行/分区/下游写入不足；若 Kafka 生产 p99 高但 DB 正常，不要先重写数据库，应先查 Broker ISR、批处理与客户端 retry buffer。

上线后的对账要做到可解释：每个拒绝都应有唯一原因码和可重放的输入版本，每个确认订单都要能关联支付/退款事件，每个释放都要有原订单与操作者。指标看板同时显示“业务成功”和“系统健康”：`CONFIRMED` 多不一定是好事（可能超卖），`SOLD_OUT` 多也可能是缓存失效把请求误放行。每周抽样回放一部分已确认消息到隔离影子表，验证修复后的消费者仍能得到相同结果；当 schema、活动规则、版本或索引变更时，重新跑幂等/顺序/取消测试。以上复盘记录应和代码一起版本化，避免只剩一张漂亮但没有边界条件的架构图。

### 最小可观测性面板

至少监控五组指标：入口的 `accepted_total{result}` 与 202/503、Kafka 分区的生产失败率/延迟与消费 Lag、数据库事务吞吐/锁等待/死锁/连接池、outbox 未发布数与最老年龄、业务对账差异（库存、有效订单、重复/拒绝原因）。日志以 `request_id` 关联 API、生产、消费和通知，但不要记录完整令牌或敏感载荷。告警阈值来自压测基线与业务容忍时间，例如“最老未提交命令年龄 > 2×SLO”比单独“Lag 条数 > 10000”更贴近用户影响；条数在活动高峰和低峰含义不同。告警须链接处置手册与负责人，不允许只发消息无人响应。

## 相关阅读

* [数据库索引一览](/posts/tech/practice/backend/db-index-summary/)
* [核心大表结构修改的实践](/posts/tech/practice/backend/big-table-alter-add-field/)
* [Flink 实践](/posts/tech/practice/backend/flink-practice/)
