---
title: "消息队列如何保证消息不丢失"
date: 2026-05-10T19:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["阅读/笔记/问题"]
tags: ["消息队列", "可靠性", "golang"]
---

## 问题

在使用消息队列（如Kafka、RabbitMQ）时，消息可能在生产端、MQ自身、消费端三个环节丢失。如何从架构层面和代码层面保证消息的可靠传递，实现"至少一次"（at-least-once）甚至"精确一次"（exactly-once）的语义？

## 回答

> 截至 2026-12 核对。Kafka/RabbitMQ 行为以各自当前官方文档为准；Go 示例按 `github.com/segmentio/kafka-go` v0.4.x 的公开 API 说明，不表示已在某个集群执行。依赖外部 MQ 的代码需要集成测试和故障注入验证。

消息丢失通常不发生在“消息队列坏了”这一句话里，而是发生在几个具体窗口：生产者没收到确认就继续、Broker 确认了但副本/磁盘不具备生存条件、消费者提前提交 offset/ACK、业务处理失败却被后续提交跳过、失败消息进入死信队列后再也没人处理。**可靠性是一条端到端链路，不是某个配置项；同时必须区分“消息没丢”和“消息没有重复、没有乱序、业务效果恰好一次”。**

### 一、先定义投递语义与失败模型

```
生产者 ──发送/确认──→ Broker（持久化、复制、保留）──投递/ACK──→ 消费者 ──→ 本地事务/外部副作用
   ↑ 超时？重复？未路由？          ↑ leader 切换？ISR 不足？              ↑ 处理完成前崩溃？
```

| 语义 | 允许重复？ | 允许丢失？ | 常见来源 |
|---|---|---|---|
| at-most-once | 否（通常不重试） | 是 | 自动提交 offset、自动 ACK、无重试 |
| at-least-once | 是 | 在限定故障模型下尽量避免 | 处理成功后 ACK；处理超时/崩溃后重投 |
| effectively-once（业务等效一次） | 网络/队列层仍可能重复 | 在约束内避免业务重复 | 幂等消费、Inbox、事务性 read-process-write |
| exactly-once | 端到端协议不产生重复业务效果 | 特定边界内 | Kafka 事务只限于其参与的资源；不存在跨任意 DB/HTTP 的免费保证 |

至少要明确三个窗口：**发送窗口**（生产端写入与确认）、**存储窗口**（Broker 接收确认到 leader 切换/重启后仍可读）、**消费窗口**（业务效果提交与 offset/ACK 提交）。每个窗口若不能原子完成，就必须接受重复或丢失中的一个；可用性取舍和业务对账必须写清楚。

### 二、生产端：确认、重试与 Outbox

#### 1. Kafka 的 acks、ISR 与幂等生产者

原稿把 `acks=all` 解释成“持久化到多数节点”、把 `min.insync.replicas=2` 和 `acks` 混在同一张配置表，均需要校正：

- `acks` 是**生产者端**配置。`acks=all`（Kafka 别名 `-1`）表示 leader 等待当前所有 ISR（in-sync replicas）确认后才向生产者成功；它不是“多数节点”，也不是等待所有已配置副本（落后到 ISR 之外的副本不算）。
- `min.insync.replicas` 是 topic/ broker 级配置。当 ISR 数量低于它时，`acks=all` 的生产请求会失败（如 `NotEnoughReplicas`），从而拒绝在失去耐久保障时继续确认。典型配置是 replication factor=3、`min.insync.replicas=2`、`acks=all`：可容忍一个副本故障而仍有 2 个可同步确认；若 replication factor=3 但 min ISR=1，任何唯一存活副本都可能被当成足够，风险更高。副本应跨机架/可用区，并监控 under-replicated/offline 分区及 ISR 抖动。
- `unclean.leader.election.enable=false` 阻止落后于 leader 的副本被选为 leader（默认通常为 false，仍需核对版本），用可用性换数据安全；代价是分区无合格 leader 时不可写。
- Kafka 的 `acks=all` 证明消息进入每个 ISR 的日志（通常先在 page cache），**不等于每条消息 `fsync` 到物理磁盘**。Kafka 耐久性主要依赖复制与故障独立性；如果所有同步副本同时掉电/存储损坏，尚未刷盘的数据仍可能丢。不要把 `acks=all` 宣传成“同步刷盘到所有节点”。跨机架复制与监控磁盘/fsync 健康才是完整方案。
- `replication.factor` 是 topic 级副本因子，不是“至少 3 就万无一失”；副本还需要足够的 Broker/rack 分布和容量。Kafka 4.x 的当前生产者配置中 `enable.idempotence` 默认通常为 true，但依赖版本、客户端库与显式配置；要确认 `acks=all`、`retries>0`、`max.in.flight.requests.per.connection<=5` 与幂等配置兼容，否则可能失去幂等保证或被客户端拒绝启动。幂等生产者通过 producer id/epoch 与分区序列去重，防止“重试导致的重复追加”和乱序，**不是**消费者崩溃重投或业务 DB+Kafka 的端到端 exactly-once。

应用层重试的正确边界：

```go
// 伪代码示意（write/isRetryable/backoff/Message 由项目实现）：只处理可重试错误；
// 实际重试常交给经过验证的客户端库，避免双层无限重试。
func (p *Publisher) Publish(ctx context.Context, msg Message) error {
	for attempt := 0; ; attempt++ {
		// 使用稳定的 MessageID；它由业务/Outbox 生成，重试不能重新生成。
		err := p.write(ctx, msg)
		if err == nil {
			return nil
		}
		if !isRetryable(err) || attempt >= p.maxAttempts {
			return fmt.Errorf("publish %s: %w", msg.ID, err)
		}
		// 超时/未知结果按可重试处理；服务端可能已经写入，因此重试只能使用同一 MessageID。
		if err := sleepWithContext(ctx, backoff(attempt)); err != nil {
			return err
		}
	}
}
```

原稿自定义循环存在几处问题：对不可重试错误（消息过大、schema/权限错误）也重试；`time.Sleep` 不响应 context 取消；Writer 的 `MaxAttempts` 与应用层重试叠加，无法判断实际重试次数；`context.DeadlineExceeded` 直接返回但此前失败可能已产生重复。更稳妥的做法是：**优先交给经过验证的客户端库的幂等生产者/重试策略**，应用只对可重试错误做有限重试、带截止时间与抖动，所有重试共用稳定消息 ID。超时属于“结果未知”，不能当未写入，也不能在 DB 中标记为已发送；下游必须按 ID 去重。

#### 2. Outbox：解决数据库与消息发布双写

直接“先写 DB，再发 MQ”会丢消息（DB 成功、发送失败/进程崩溃）；“先发 MQ，再写 DB”会发出无法回滚的幽灵消息。Transactional Outbox 在业务本地事务里同时写 outbox 行，再由独立 relay 投递：

```sql
-- 示例：PostgreSQL；业务表更新与 outbox 插入必须是同一个本地事务
BEGIN;
UPDATE stock SET available = available - 1 WHERE sku = :sku AND available > 0;
INSERT INTO outbox (id, aggregate_id, seq, topic, message_key, payload, headers, status, next_attempt_at)
VALUES (:event_id, :sku, :version, 'stock-events', :sku, :payload_json, :headers_json, 'PENDING', now());
COMMIT;
```

Outbox 行和业务数据一起 COMMIT/ROLLBACK，所以“业务成功但消息记录不存在”不会发生。Relay 要用数据库租约/`FOR UPDATE SKIP LOCKED` 领取行，记录 `PROCESSING`、租约 owner/until 与 attempts；发布成功才标 `SENT`，失败回到可重试状态并设置退避的 `next_attempt_at`，超过重试上限进入 `DEAD` 并告警/提供重放工具。原稿中失败行变成 `FAILED`，而选择查询只查 `PENDING`，会让一次失败永久等于消息丢失；另外无锁扫描会被多个 relay 同时取到重复发送。**发布成功但标 SENT 前崩溃**仍会重发，因此下游必须幂等；若先标 SENT 再发布则在崩溃时丢消息。可靠方案只能选择至少一次并确保重复可收敛。

还要保证同一聚合事件的顺序：`ORDER BY id` 并不保证多个 relay 并发时按序送达；需要对同一个 `aggregate_id` 保持单 in-flight 或按 key 分区，并由消费者处理重复/重排。Outbox 表会持续增长，SENT 行按时间归档清理，不能因为清理误删未处理行。CDC（如 Debezium Outbox Event Router）可免轮询，但快照/重放/连接器 offset 也可能导致重复，Inbox/幂等仍不可省。完整的 Inbox 与幂等事务实现见本站[分布式事务与一致性](/posts/reading/note/quesiton/distributed-transaction-consistency/)。

### 三、Broker：持久化、复制与高可用

#### Kafka 清单

- topic 副本因子至少 3（或按故障域/成本策略验证），要求副本跨 rack/AZ；设置 `min.insync.replicas=2` 并让生产者 `acks=all`；禁止 unclean leader election。小集群、单副本或 `min.insync.replicas=1` 下的“持久化”无法承受计划外 leader 故障。
- 区分“broker 接收”与“消费者可见”：开启 `read_committed` 的消费者只看到已提交事务记录；普通消费者可读到未提交事务消息（它依赖事务边界判断可见性）。不要混用不同隔离级别并假设语义一致。
- 容量与保留：分区大小/保留时间不足会被删除（不是“丢失”，但对业务等价于不可恢复）；监控 log retention、磁盘水位、controller/quorum 健康。Kafka 4.x 使用 KRaft 元数据仲裁，controller 故障与 Broker 复制都要演练。
- Producer 对未知结果重试会重复；幂等/事务解决 Kafka 内部的重复追加和原子写入，但不替代消费端幂等。消费延迟高不等于丢消息，必须监控 consumer lag 与最老未消费记录年龄。

#### RabbitMQ 清单

RabbitMQ 的“durable”只说明队列/消息元数据被持久化，离端到端不丢还差复制与确认。当前官方建议高可用复制队列使用 **Quorum Queues**（基于 Raft，需多数成员在线）；经典队列镜像（classic mirrored queues）在 RabbitMQ 4.0 已被移除，旧教程的 HA 队列配置不能作为新部署依据。Quorum queue 的队列类型声明、复制成员数、磁盘/内存水位与 leader 切换都要验证；节点失去 quorum 时队列不可用，这是数据安全换可用性的取舍。

发布端要同时满足：

- Exchange 和 Queue 声明为 `durable=true`，消息使用 `DeliveryMode=2`（persistent），队列类型按需使用 `x-queue-type: quorum`（由支持的客户端/管理工具声明；不要照抄不存在的“镜像参数”）。
- 开启 publisher confirms 并**等待对应消息的 ack**；`Confirm(false)` 只是进入确认模式，不表示发布已获确认。处理 nack、超时、连接断开后的未知结果。启用 mandatory 或备用交换路由处理不可路由消息；仅 durable queue 而消息被路由到不存在队列，仍可能被丢弃，发布成功也不代表“业务已处理”。
- 消费者手动 ACK，处理业务成功后 `basic.ack`；失败可按策略 `basic.nack/reject` 且 `requeue=false` 进入 DLX/DLQ，避免立即 requeue 形成热循环；设置合理的 `basic.qos` prefetch 限制未确认消息，防止消费者内存被推爆。自动 ACK 在消息写入 TCP 缓冲后就被视为送达，崩溃或处理失败会丢消息（官方可靠性指南明确将自动 ACK 视为 unsafe）。
- RabbitMQ 的 publisher confirm 和 consumer ACK 是彼此独立的两段保证：confirm 只说明 Broker 接收；consumer ACK 才说明处理完成。持久化+confirm 不等于消费端不丢，仍需业务幂等与 DLQ 处置。

### 四、消费端：正确 ACK、顺序与重试

#### 1. 先处理后提交，失败不能“continue 然后提交后面的 offset”

原稿使用 `kafka-go` 的 `reader.ReadMessage(ctx)` 后，再 `handler`、再 `CommitMessages`。这不安全：**`Reader.ReadMessage` 在配置了 GroupID 时会自动提交 offset，提交发生在返回消息之前/读取时**；业务处理失败时消息很可能已经被确认。应使用 `FetchMessage` 显式控制提交窗口，并且只在当前消息处理成功（或已可靠交接给重试/DLQ）后提交：

```go
func Consume(ctx context.Context, r *kafka.Reader, handle func(context.Context, kafka.Message) error) error {
	for {
		msg, err := r.FetchMessage(ctx)
		if err != nil {
			if ctx.Err() != nil {
				return ctx.Err()
			}
			if errors.Is(err, io.EOF) {
				return nil
			}
			return fmt.Errorf("fetch: %w", err) // 由上层监督器退避/重启，未提交的 offset 保留
		}

		if err := handle(ctx, msg); err != nil {
			// handle 只有在业务成功，或消息已持久交给重试队列/DLQ 时才返回 nil。
			// 这里不能 continue 后提交下一条：Kafka 的 offset 是分区级连续前缀。
			return fmt.Errorf("process topic=%s partition=%d offset=%d: %w",
				msg.Topic, msg.Partition, msg.Offset, err)
		}
		if err := r.CommitMessages(ctx, msg); err != nil {
			// 业务效果可能已完成但 offset 未提交；重启后会重投，靠 Inbox/幂等收敛。
			return fmt.Errorf("commit topic=%s partition=%d offset=%d: %w",
				msg.Topic, msg.Partition, msg.Offset, err)
		}
	}
}
```

配套约束：

- `handle` 必须实现可恢复的重试策略：瞬时错误指数退避、抖动、有限次数；仍失败或不可重试的业务错误，先发布到**重试队列/DLQ**，等待其持久确认后再返回成功并提交原 offset。DLQ 发布失败时返回错误、不要提交原消息。若重试是“延迟重试 topic”，Kafka 没有原生任意延迟，需要延迟调度或重试消费者退避；重试消息仍用稳定业务幂等键。
- `CommitMessages` 提交传入消息及之前更高 offset 的逻辑见 kafka-go 文档：consumer group 每个分区只记录一个位置，调用更高 offset 会覆盖之前的。因此**必须按分区顺序处理并只在连续成功前缀后提交**。如果并行处理同一分区多条消息，必须做 contiguous-offset 追踪，不能哪个 worker 先完成就先提交最大 offset；否则失败消息会被成功者越过。不同分区可以并行，但分区内顺序和 offset 提交由单 owner/序列协调。
- 处理耗时要短于会话/心跳/poll 超时（Java 客户端尤其注意 `max.poll.interval.ms`），长任务应拆分、异步状态机或转发到任务 topic，而不是阻塞消费者导致重平衡循环。重平衡会撤销分区，提交失败在旧 generation 会失败，代码要处理；优雅关闭先停止拉取、等待手头完成、提交，再 Close。
- 失败消息不要无限热重试占满队列。DLQ 是隔离区不是垃圾桶：要保存原 topic/partition/offset、稳定消息 ID、错误类型/摘要（避免把敏感异常正文直接外泄）、attempt、时间与 trace context，设置与主队列相当的持久性和足够保留期，监控积压/最老年龄，提供修复后的受控重放工具与跳过名单。重放必须幂等。

原稿的 DLQ 示例 `ProcessMessage` 在 handler 失败且未到最大次数时直接 `return nil`，没有增加重试计数，也没有重新发布；调用方会误以为处理成功。它还会 `append(msg.Headers, ...)` 可能复用底层切片修改原消息头。正确实现应复制 headers、明确 attempt 递增、只在实际持久发送成功后确认，并让 `maxRetries` 与退避策略可配置。若 DLQ 发送成功但 offset 提交失败，重投可能再次进入 DLQ，需要 DLQ 侧按消息 ID 去重或接受重复并幂等处理。

#### 2. 幂等消费：同事务写 Inbox

“At-least-once + 幂等消费 = effectively-once”只在幂等覆盖的副作用上成立。对本地数据库可事务化的效果，把去重记录和业务更新放在**同一个数据库事务**里；原稿先 `SELECT` 检查、再在事务外调用 handler、再插 `consumed_messages`，既没有唯一约束保护并发重复，也不能让业务更新与去重记录原子提交。

```sql
-- PostgreSQL 示意；consumer + message_id 是主键/唯一约束
BEGIN;
INSERT INTO inbox (consumer, message_id, received_at) VALUES ('billing', 'evt-123', now());
-- 若唯一约束冲突：整个事务回滚，随后查询已提交结果并 ACK（或按幂等结果返回）。
UPDATE account_balance SET balance = balance - 100
WHERE account_id = :account AND balance >= 100;
UPDATE inbox SET result = '{"balance_after":...}'::jsonb
WHERE consumer = 'billing' AND message_id = 'evt-123';
COMMIT;
```

唯一约束让并发重复插入之一等待/失败，只有一个事务提交业务效果；业务失败则 Inbox 行随事务回滚，重投可以重试。`message_id` 必须由生产者稳定生成并在重试间不变，不能被消费端每次重试重新分配；去重记录保留期要覆盖最大重试/回放/保留期。查询已存在记录必须在另一个事务或 READ COMMITTED 下看到已提交行，隔离级别要测试，不能假设“插入冲突就一定能读到对方结果”。若 handler 还要调用外部支付/邮件/HTTP，Inbox 无法与其原子提交：使用外部系统的幂等键、持久化“处理中/结果”状态、超时查询和对账；重复和未知结果要能收敛，不能宣称存在跨系统免费 exactly-once。

### 五、Exactly-once 的准确边界

- **Kafka 幂等生产者**：在同一 transactional/idempotent producer 会话与分区序列内，Broker 按 producer epoch/sequence 去重重试追加，并保留顺序；它不覆盖消费者崩溃、业务 DB 写成功但 offset 未提交等窗口，也不阻止业务层重复调用。
- **Kafka 事务**：将多个 Kafka topic 的 produce 与消费输入 offset 放进同一事务，配合 `transactional.id` fencing 和 `read_committed` 消费者，得到 Kafka 范围内的 read-process-write exactly-once。事务过程必须是 `initTransactions → beginTransaction → produce → sendOffsetsToTransaction → commitTransaction/abortTransaction`；仅设置一个 `TransactionalID` 不会自动开启或提交事务。本地数据库更新不属于 Kafka 事务。
- **数据库 + Kafka**：用 Outbox 保证事件记录与本地业务原子，用至少一次 relay + Inbox 保证消费侧本地事务幂等；在故障下仍会重发/重复处理尝试，但业务结果在幂等覆盖范围内等效一次。CDC/事务消息框架也不能越过“外部系统是否参与同一原子协议”的边界。
- **RabbitMQ 和其他 MQ**：通常提供持久化+复制+确认+手动 ACK 的至少一次投递，不提供跨任意业务资源的 exactly-once；消费者必须按业务键幂等，DLQ/重试路径也要幂等。事务性发送不等于消费业务原子。

### 六、端到端架构与生产清单

```
可靠生产：  业务本地事务 + Outbox 行（同库原子）
                    │ relay/CDC（至少一次、可重试、租约、稳定消息 ID）
                    ▼
可靠存储：  副本因子/放置、min ISR、acks=all、禁 unclean；或 Quorum Queue+持久消息
                    │ 至少一次投递
                    ▼
可靠消费：  Fetch/手动 ACK → 业务+Inbox 同事务 → 提交 offset → 重试/DLQ → 对账
```

**上线清单**：

- [ ] 发送：业务失败/超时/进程崩溃/结果未知时，消息不会“既没发出也没记录”；重试有上限、截止时间、抖动与稳定 ID；生产者与 Broker 的 acks/ISR/幂等配置经过版本核对。
- [ ] Broker：副本与故障域、min ISR、unclean election、对账/保留/磁盘/controller/quorum 健康；RabbitMQ 使用 Quorum Queue 并理解多数派不可用；容量和保留策略不会悄悄删除仍需处理的数据。
- [ ] 消费：手动 ACK/offset 只在成功或可靠交接后提交；失败不越过、不无限热重试；重平衡、慢处理、优雅退出、并行顺序和幂等记录保留期都有测试。
- [ ] 恢复：DLQ 有 owner、告警、重放工具与去重；Outbox 有租约超时、重试、DEAD、归档；业务有对账/补偿；指标包含 lag/最老年龄/重试/DLQ/租约冲突/发送失败，而不仅是 CPU/连接数。

### 七、验证与故障注入

1. **生产端**：在写入前/后、收到 ack 前分别断开连接；验证重复用同一消息 ID、Outbox 可重放、数据库与 outbox 事务无半提交；Broker 单副本故障/ISR 不足时 `acks=all` 应失败而不是假装成功；确认磁盘/副本放置与 unclean leader 设置符合预期。
2. **消费端**：handler 成功前 kill、handler 成功后提交 offset 前 kill、提交成功但响应丢失；验证消息最终可处理且 Inbox 不产生重复业务效果；处理失败后绝不被后续 offset 覆盖。并发同分区处理测试连续 offset 逻辑，重平衡和关闭测试确保未处理消息不被提前提交。
3. **DLQ/重试**：注入不可重试错误、超过最大重试、DLQ 写入失败、offset 提交失败；确认不会无限循环、不会丢失原消息、headers 完整、重放幂等；制造长时间积压验证容量与告警。
4. **性能与顺序**：压测生产批处理/重试开销、消费者吞吐与端到端延迟；检查单分区内顺序、跨分区无序业务影响、重复消息比例。用消息 ID 追踪“发送成功/入库/消费成功/重复次数”，不要仅看队列 UI 显示为空。

相关阅读：[分布式事务与 Outbox](/posts/reading/note/quesiton/distributed-transaction-consistency/)、[优雅上下线与平滑发布](/posts/reading/note/quesiton/graceful-shutdown-rolling-update/)。

### 参考

- [Apache Kafka Documentation：Design / Replication / Message Delivery Semantics](https://kafka.apache.org/documentation/)
- [Apache Kafka：Producer Configs（acks、min.insync.replicas、enable.idempotence）](https://kafka.apache.org/44/configuration/producer-configs/)
- [kafka-go：Reader、FetchMessage、CommitMessages 与 ReadMessage 自动提交说明](https://pkg.go.dev/github.com/segmentio/kafka-go#Reader)
- [RabbitMQ：Reliability Guide](https://www.rabbitmq.com/docs/reliability)
- [RabbitMQ：Consumer Acknowledgements and Publisher Confirms](https://www.rabbitmq.com/docs/confirms)
- [RabbitMQ：Quorum Queues](https://www.rabbitmq.com/docs/quorum-queues)
- [Microservices.io：Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html)
- [Debezium：Outbox Event Router](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html)
