---
title: "延迟队列如何设计与实现"
date: 2026-05-10T19:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["阅读/笔记/问题"]
tags: ["延迟队列", "golang", "Redis"]
---

## 问题

在业务系统中经常需要处理延迟任务，如订单30分钟未支付自动取消、消息延迟投递、定时提醒等。如何设计一个高可用、高性能的延迟队列？基于时间轮、Redis、消息队列的方案各有什么优劣？

## 回答

延迟队列是分布式系统中的基础组件，广泛应用于订单超时、延迟通知、定时任务等场景。不同的实现方案在性能、可靠性、精确度上有显著差异，需要根据业务特点选择。

### 一、延迟队列的核心需求

1. **精确延迟**：消息在指定的延迟时间后被消费，误差在可接受范围内
2. **可靠性**：消息不能丢失，即使服务重启也能恢复
3. **高性能**：支持大量延迟消息的插入和消费
4. **可扩展**：支持不同粒度的延迟时间（秒级、分钟级、小时级）

### 二、方案1：时间轮（Time Wheel）

时间轮是一种高效的定时器实现，适合单机、内存级别的延迟任务管理。

**原理**：一个环形数组，每个槽（Slot）代表一个时间间隔，指针以固定速率转动。任务放入对应的槽中，指针转到该槽时执行任务。

```
单层时间轮（12个槽，每槽1小时）：

     0
  11/ \1
  10   2
   9   3
  8\  /4
    5-6-7

当前指针指向3，一个5小时后执行的任务放入槽8
```

**Go实现**：

```go
package delayqueue

import (
	"container/list"
	"sync"
	"time"
)

type TimeWheel struct {
	tickDuration time.Duration
	ticks        int
	currentPos   int
	slots        []*list.List
	mu           sync.Mutex
	quit         chan struct{}
	stopOnce     sync.Once
}

type task struct {
	delay    time.Duration
	circle   int
	callback func()
}

func NewTimeWheel(tickDuration time.Duration, ticks int) *TimeWheel {
	tw := &TimeWheel{
		tickDuration: tickDuration,
		ticks:        ticks,
		currentPos:   0,
		slots:        make([]*list.List, ticks),
		quit:         make(chan struct{}),
	}

	for i := range tw.slots {
		tw.slots[i] = list.New()
	}

	return tw
}

func (tw *TimeWheel) Start() {
	ticker := time.NewTicker(tw.tickDuration)
	go func() {
		for {
			select {
			case <-tw.quit:
				ticker.Stop()
				return
			case <-ticker.C:
				tw.tickHandler()
			}
		}
	}()
}

func (tw *TimeWheel) Stop() {
	tw.stopOnce.Do(func() { close(tw.quit) }) // 重复 Stop 不应 panic
}

func (tw *TimeWheel) AddTask(delay time.Duration, callback func()) {
	tw.mu.Lock()
	defer tw.mu.Unlock()

	if delay < 0 {
		delay = 0
	}
	// 向上取整，保证任务不会被提前触发；短于一个 tick 的任务排到下一个 tick。
	steps := int((delay + tw.tickDuration - 1) / tw.tickDuration)
	if steps < 1 {
		steps = 1
	}
	circle := (steps - 1) / tw.ticks
	slotPos := (tw.currentPos + steps) % tw.ticks

	t := &task{
		delay:    delay,
		circle:   circle,
		callback: callback,
	}

	tw.slots[slotPos].PushBack(t)
}

func (tw *TimeWheel) tickHandler() {
	tw.mu.Lock()
	defer tw.mu.Unlock()

	// 先推进指针，再处理“当前 tick 到期的槽”。AddTask 用 currentPos+steps
	// 定位后，delay=1 个 tick 的任务下一 tick 就会被处理，delay=ticks 圈也准确。
	tw.currentPos = (tw.currentPos + 1) % tw.ticks
	currentSlot := tw.slots[tw.currentPos]
	next := currentSlot.Front()

	for next != nil {
		t := next.Value.(*task)
		if t.circle > 0 {
			t.circle--
			next = next.Next()
			continue
		}

		go t.callback()

		removeNext := next.Next()
		currentSlot.Remove(next)
		next = removeNext
	}

}
```

**时间轮的局限**：
- 纯内存实现，服务重启后任务丢失
- 单机方案，无法在分布式环境中使用
- 延迟精度受限于tickDuration
- 回调在 goroutine 中异步执行，进程退出会丢任务；超长延迟需要分层时间轮，不能只把 `ticks` 设得极大。任务执行时间不占轮询锁，但仍要有界并发、panic 恢复和可追踪的任务 ID。

### 三、方案2：基于Redis的延迟队列

#### 2.1 ZSET方案

利用Redis的有序集合（ZSET），将延迟时间作为Score，定时轮询到期消息：

```go
package delayqueue

import (
	"context"
	"fmt"
	"log"
	"time"

	"github.com/go-redis/redis/v8"
)

type RedisDelayQueue struct {
	client   *redis.Client
	queueKey string
}

func NewRedisDelayQueue(client *redis.Client, queueKey string) *RedisDelayQueue {
	return &RedisDelayQueue{
		client:   client,
		queueKey: queueKey,
	}
}

func (q *RedisDelayQueue) Push(ctx context.Context, id string, payload string, delay time.Duration) error {
	execAt := time.Now().Add(delay).UnixMilli()
	return q.client.ZAdd(ctx, q.queueKey, &redis.Z{
		Score:  float64(execAt),
		Member: id,
	}).Err()
}

func (q *RedisDelayQueue) PushWithPayload(ctx context.Context, id string, payload string, delay time.Duration) error {
	pipe := q.client.TxPipeline() // MULTI/EXEC：索引和 payload 要么一起写入，要么都不写入

	execAt := time.Now().Add(delay).UnixMilli()
	pipe.ZAdd(ctx, q.queueKey, &redis.Z{
		Score:  float64(execAt),
		Member: id,
	})

	payloadKey := fmt.Sprintf("%s:payload:%s", q.queueKey, id)
	pipe.Set(ctx, payloadKey, payload, delay+time.Hour) // 仍需大于可接受的最终积压时间

	_, err := pipe.Exec(ctx)
	return err
}

func (q *RedisDelayQueue) Pop(ctx context.Context) (string, error) {
	now := time.Now().UnixMilli()

	members, err := q.client.ZRangeByScore(ctx, q.queueKey, &redis.ZRangeBy{
		Min: "0",
		Max: fmt.Sprintf("%d", now),
	}).Result()
	if err != nil {
		return "", err
	}

	if len(members) == 0 {
		return "", nil
	}

	for _, member := range members {
		removed, err := q.client.ZRem(ctx, q.queueKey, member).Result()
		if err != nil {
			continue
		}
		if removed > 0 {
			return member, nil
		}
	}

	return "", nil
}

func (q *RedisDelayQueue) Consume(ctx context.Context, handler func(id string) error) {
	ticker := time.NewTicker(100 * time.Millisecond)
	defer ticker.Stop()

	for {
		select {
		case <-ctx.Done():
			return
		case <-ticker.C:
			id, err := q.Pop(ctx)
			if err != nil {
				log.Printf("Failed to pop message: %v", err)
				continue
			}
			if id == "" {
				continue
			}

			if err := handler(id); err != nil {
				log.Printf("Failed to handle message %s: %v", id, err)
			}
		}
	}
}
```

**ZSET方案的问题**：
- 轮询间隔影响延迟精度和Redis压力
- 多消费者竞争时`ZRangeByScore + ZRem`不是原子操作，需要Lua脚本

**Lua脚本保证原子性**：

```go
const popScript = `
local messages = redis.call('ZRANGEBYSCORE', KEYS[1], '0', ARGV[1], 'LIMIT', 0, 1)
if #messages > 0 then
    redis.call('ZREM', KEYS[1], messages[1])
    return messages[1]
end
return nil
`

func (q *RedisDelayQueue) PopAtomic(ctx context.Context) (string, error) {
	now := fmt.Sprintf("%d", time.Now().UnixMilli())
	result, err := q.client.Eval(ctx, popScript, []string{q.queueKey}, now).Result()
	if err != nil {
		return "", err
	}
	if result == nil {
		return "", nil
	}
	return result.(string), nil
}
```

#### 2.2 Redis Keyspace Notification方案

利用Redis的键空间通知，在Key过期时触发回调：

```go
package delayqueue

import (
	"context"
	"fmt"
	"log"
	"strings"
	"time"

	"github.com/go-redis/redis/v8"
)

type RedisExpiredDelayQueue struct {
	client  *redis.Client
	channel string
}

func NewRedisExpiredDelayQueue(client *redis.Client) *RedisExpiredDelayQueue {
	return &RedisExpiredDelayQueue{
		client:  client,
		channel: "__keyevent@0__:expired",
	}
}

func (q *RedisExpiredDelayQueue) Push(ctx context.Context, id string, payload string, delay string) error {
	ttl, err := time.ParseDuration(delay)
	if err != nil || ttl <= 0 {
		return fmt.Errorf("invalid delay %q", delay)
	}
	key := fmt.Sprintf("delay:%s", id)
	// 过期通知只带 key；handler 收到 id 后应从数据库/对象存储读取权威 payload，
	// 不要把 payload 拼进 key，也不要在过期后才发现值已经读不到。
	return q.client.Set(ctx, key, payload, ttl).Err()
}

func (q *RedisExpiredDelayQueue) Consume(ctx context.Context, handler func(id string) error) {
	sub := q.client.Subscribe(ctx, q.channel)
	defer sub.Close()

	ch := sub.Channel()
	for {
		select {
		case <-ctx.Done():
			return
		case msg, ok := <-ch:
			if !ok {
				return
			}
			if err := handler(strings.TrimPrefix(msg.Payload, "delay:")); err != nil {
				log.Printf("handling expired key %s: %v", msg.Payload, err)
			}
		}
	}
}
```

**Keyspace Notification的局限**：
- 过期通知是 Pub/Sub fire-and-forget，断连期间、进程重启时事件直接丢失，没有 ack/重试。
- `expired` 事件在 key 真正被删除时产生；惰性过期和后台抽样使事件可能晚于 TTL，不能作为准点调度器。
- 需要开启 `notify-keyspace-events`（如 `Ex` 事件类）；Redis Cluster 中每个节点只发布自己负责的 key 的事件，客户端要订阅相应节点或聚合服务。

### 四、方案3：基于消息队列的延迟队列

#### Kafka：用“到期扫描 + 重新投递”实现，不要在消费线程里 sleep

截至 2026-12 核对的 Kafka 官方 producer/consumer 文档没有“按消息设置延迟投递时间”的通用属性；`linger.ms` 是攒批等待、`delivery.timeout.ms` 是发送结果的超时上限，都不是延迟调度。可以用“延迟分区/时间桶 + 到期转投到就绪 Topic”的架构，但下面这段代码只演示“消费时检查 deliver-at、未到点就 sleep”的基本思路，**不能直接作为延迟队列**：在 `ReadMessage` 的消费者循环里 sleep 会卡住整个分区的其他消息，破坏分区内处理顺序并触发 rebalance；offset 未提交又会在重启后重复投递。生产实现应把未到期消息写入可检索的延迟存储/时间桶 Topic，由调度器到期后 produce 到目标 Topic，再让普通消费者处理。

```go
package delayqueue

import (
	"context"
	"fmt"
	"log"
	"time"

	"github.com/segmentio/kafka-go"
)

type KafkaDelayQueue struct {
	brokers    []string
	delayTopic string
	targetTopic string
	groupID    string
}

func NewKafkaDelayQueue(brokers []string, delayTopic, targetTopic, groupID string) *KafkaDelayQueue {
	return &KafkaDelayQueue{
		brokers:     brokers,
		delayTopic:  delayTopic,
		targetTopic: targetTopic,
		groupID:     groupID,
	}
}

func (q *KafkaDelayQueue) SendDelayMessage(ctx context.Context, key, value []byte, delay time.Duration) error {
	writer := &kafka.Writer{
		Addr:         kafka.TCP(q.brokers...),
		Topic:        q.delayTopic,
		RequiredAcks: kafka.RequireAll,
	}
	defer writer.Close()

	return writer.WriteMessages(ctx, kafka.Message{
		Key:   key,
		Value: value,
		Headers: []kafka.Header{
			{Key: "target-topic", Value: []byte(q.targetTopic)},
			{Key: "deliver-at", Value: []byte(fmt.Sprintf("%d", time.Now().Add(delay).UnixMilli()))},
		},
	})
}

func (q *KafkaDelayQueue) StartDelayWorker(ctx context.Context) {
	reader := kafka.NewReader(kafka.ReaderConfig{
		Brokers:  q.brokers,
		Topic:    q.delayTopic,
		GroupID:  q.groupID + "-delay",
		MinBytes: 10e3,
		MaxBytes: 10e6,
	})
	defer reader.Close()

	writer := &kafka.Writer{
		Addr:         kafka.TCP(q.brokers...),
		Topic:        q.targetTopic,
		RequiredAcks: kafka.RequireAll,
	}
	defer writer.Close()

	for {
		msg, err := reader.ReadMessage(ctx)
		if err != nil {
			continue
		}

		var deliverAt int64
		for _, h := range msg.Headers {
			if h.Key == "deliver-at" {
				fmt.Sscanf(string(h.Value), "%d", &deliverAt)
			}
		}

		now := time.Now().UnixMilli()
		if deliverAt > now {
			time.Sleep(time.Duration(deliverAt-now) * time.Millisecond)
		}

		if _, err := writer.WriteMessages(ctx, kafka.Message{
			Key:   msg.Key,
			Value: msg.Value,
		}); err != nil {
			// 输出未确认时不能提交输入 offset；否则进程崩溃会丢失输出消息。
			log.Printf("publish delayed message: %v", err)
			continue
		}

		if err := reader.CommitMessages(ctx, msg); err != nil {
			log.Printf("commit delayed message: %v", err)
		}
	}
}
```

该示例的“先 sleep 再 produce”仍有吞吐与重平衡问题，上述错误处理只保证不把未确认的输出误当成成功。Kafka 的可靠性取决于副本因子、`acks`、`min.insync.replicas`、幂等生产者与事务/消费 offset 提交策略；延迟调度本身还需要独立的状态与恢复机制。

### 五、方案4：基于数据库的延迟队列

最简单但可靠的方案，适合对性能要求不高的场景：

```go
package delayqueue

import (
	"context"
	"database/sql"
	"time"
)

type DBDelayQueue struct {
	db *sql.DB
}

func NewDBDelayQueue(db *sql.DB) *DBDelayQueue {
	return &DBDelayQueue{db: db}
}

func (q *DBDelayQueue) Push(tx *sql.Tx, topic, payload string, delay time.Duration) error {
	deliverAt := time.Now().Add(delay)
	_, err := tx.Exec(`
		INSERT INTO delay_messages (topic, payload, deliver_at, status, created_at)
		VALUES (?, ?, ?, 'PENDING', ?)
	`, topic, payload, deliverAt, time.Now())
	return err
}

func (q *DBDelayQueue) Pop(ctx context.Context, topic string, limit int) ([]DelayMessage, error) {
	// SELECT ... FOR UPDATE 的锁只在事务内有效；必须在同一个事务里完成
	// 选中、标记 PROCESSING 和提交，否则锁随语句结束释放，多个消费者会重复领取。
	tx, err := q.db.BeginTx(ctx, &sql.TxOptions{Isolation: sql.LevelReadCommitted})
	if err != nil {
		return nil, err
	}
	defer tx.Rollback()

	rows, err := tx.QueryContext(ctx, `
		SELECT id, topic, payload, deliver_at
		FROM delay_messages
		WHERE topic = ? AND status = 'PENDING' AND deliver_at <= ?
		ORDER BY deliver_at ASC
		LIMIT ?
		FOR UPDATE SKIP LOCKED
	`, topic, time.Now().UTC(), limit)
	if err != nil {
		return nil, err
	}

	var messages []DelayMessage
	for rows.Next() {
		var m DelayMessage
		if err := rows.Scan(&m.ID, &m.Topic, &m.Payload, &m.DeliverAt); err != nil {
			rows.Close()
			return nil, err
		}
		messages = append(messages, m)
	}
	if err := rows.Err(); err != nil {
		rows.Close()
		return nil, err
	}
	rows.Close()

	if len(messages) == 0 {
		return nil, nil
	}

	for _, m := range messages {
		_, err := tx.ExecContext(ctx, `UPDATE delay_messages SET status = 'PROCESSING', updated_at = ? WHERE id = ? AND status = 'PENDING'`, time.Now().UTC(), m.ID)
		if err != nil {
			return nil, err
		}
	}

	if err := tx.Commit(); err != nil {
		return nil, err
	}

	return messages, nil
}

func (q *DBDelayQueue) Ack(id int64) error {
	_, err := q.db.Exec(`UPDATE delay_messages SET status = 'COMPLETED', updated_at = ? WHERE id = ? AND status = 'PROCESSING'`, time.Now().UTC(), id)
	return err
}

func (q *DBDelayQueue) Nack(id int64) error {
	_, err := q.db.Exec(`UPDATE delay_messages SET status = 'PENDING', updated_at = ? WHERE id = ? AND status = 'PROCESSING'`, time.Now().UTC(), id)
	return err
}

type DelayMessage struct {
	ID        int64
	Topic     string
	Payload   string
	DeliverAt time.Time
}
```

**`FOR UPDATE SKIP LOCKED`**：MySQL 8.0+ 与 PostgreSQL 9.5+ 都支持，允许多个消费者并发领取行，已锁定的行自动跳过。上面已把领取放进单个事务。仍需补上生产所需的可见性超时/租约、领取 token 和幂等：消费者崩溃后 `PROCESSING` 行要能重新可见，回收由 `updated_at` 加超时扫描完成；Ack/Nack 必须携带领取 token 并在同一行上条件更新，防止超时后被其他消费者重新领取时，原消费者迟到 Ack 把状态写错。

### 六、方案对比

| 方案 | 延迟精度 | 可靠性 | 性能 | 实现复杂度 | 适用场景 |
|------|---------|--------|------|-----------|---------|
| 时间轮 | 毫秒级 | 低（内存） | 极高 | 低 | 单机定时任务 |
| Redis ZSET | 取决于轮询/触发间隔，可做到毫秒级但有空轮询成本 | 中（受持久化与故障转移影响） | 高 | 中 | 中小规模、可重试且业务幂等的延迟任务 |
| Redis过期通知 | 秒级 | 低 | 高 | 低 | 非关键通知 |
| Kafka | 取决于自建调度层，没有内建逐消息延迟 | 取决于副本/确认/幂等配置 | 高 | 高 | 已有 Kafka 且能承担调度状态的大规模系统 |
| 数据库 | 取决于扫描周期，可做到秒级/毫秒级 | 取决于事务、复制与 HA，至少一次 | 中低（受扫描与锁影响） | 低到中 | 低频关键任务、需要与业务写入同事务 |

### 七、生产环境最佳实践

**推荐架构**：数据库事务 Outbox（或业务表）+ 中继到消息队列；缓存只做加速，不做事实来源

```
业务事务: 写业务数据 + 写 outbox(delay_at, payload, status)
      ↓ 提交后由中继扫描/CDC 读取（至少一次）
调度: due = now 时投递到 MQ/Redis ready 队列，记录 claim token
      ↓
消费: 处理业务，幂等键去重；成功后 ack，失败按退避 Nack/重试
      ↓
超过重试上限: 死信 + 告警；补偿/人工处理
```

**关键设计要点**：
1. 业务写入与“待调度记录”在同一数据库事务里提交，避免双写到 Redis/DB 一半成功一半失败；中继可重复运行但必须有幂等键。
2. 到期消息从延迟 ZSET 原子地“领取并租约”到 processing 结构（或直接由数据库 `FOR UPDATE SKIP LOCKED` 领取）；只有业务成功并 ack 后才完成，不能把 `ZREM` 当作处理成功。
3. Redis 的 `ZRANGEBYSCORE + ZREM` 分两步不是原子操作；用 Lua/事务脚本一次完成领取，并给每个领取者独立 token，续租和完成都校验 token。延迟队列 API 应返回 claim token/lease，而不是 `Pop` 后无上下文处理。
4. 延迟消息必须至少有“可重试 + 幂等”语义；消费者去重表/唯一约束由业务键支撑。锁或 Lua 只能保证本轮只有一个领取者，不能保证故障转移、超时重试时业务只执行一次。
5. 用数据库时间或统一时钟比较 `deliver_at`，记录入队时间、投递时间、尝试次数、最后错误和幂等键；清理过期 payload/索引，监控到期积压和调度延迟，不要把无界任务塞进单个 ZSET。
6. 中继/调度器本身要有选主、租约、批量上限与背压；大批到期任务若同时转到同一分区，会把“延迟问题”变成下游瞬时突发。可按秒/分钟分桶并以有限速率消费。

### 八、总结

延迟队列的选择取决于业务场景的可靠性要求和性能需求：

- **单机场景**：时间轮，简单高效
- **中小规模**：Redis ZSET + processing 队列/租约，兼容性能和可重试语义
- **大规模消息**：RocketMQ 5.x 的定时/延时消息，或 Kafka 上自建时间桶/调度层
- **关键业务**：数据库事务 Outbox/任务表作为事实来源，独立中继投递，不与 Redis 双写赌原子性

**行业实践（截至 2026-12 核对的版本前提）**：
- **RocketMQ**：4.x 常见延迟级别为 18 档（1s~2h）；5.x 定时消息支持任意时间粒度的定时/延时投递，不再受固定等级限制。最大定时时长随版本和部署限制变化（官方不同版本文档分别出现 24 小时、40 天等上限），上线前必须以所部署版本参数为准，且不能把“支持定时”外推为强可靠 exactly-once。
- **RabbitMQ**：DLX + 消息级 TTL 可做延迟，但同一队列中不同 TTL 会出现队头阻塞；队列级 TTL 或延迟交换机插件（需单独安装/启用）是常见替代，后者同样不是跨队列 exactly-once。
- **Kafka**：截至 Kafka 4.x 的官方 producer 参数没有 delayed delivery 字段；任何“延迟 Topic”都必须设计到期状态、重复投递、顺序和恢复，不应写成 broker 原生能力。

### 九、截至 2026-12 核对：延迟精度、可靠性与容量

**延迟行为要分清三种时间。**

1. **notice time**：消息写入调度器并持久化的时间；
2. **due time**：业务希望最早被投递/处理的时间；
3. **delivery time**：实际被消费者取得的时间。

延迟队列通常只能保证 `delivery >= due` 且尽量小，不能保证恰好到点。时间轮受 tick 与调度器暂停影响；Redis ZSET 受轮询间隔影响；MQ 受 broker 调度、消费者吞吐和重平衡影响。积压后“补发”会产生突发，应限速并让下游有背压。时间比较用统一 UTC；客户端时钟偏斜会让任务提前/延后，至少选一个权威时钟或让 Redis/数据库的 `TIME` 参与排序。

**Redis 方案的持久性边界。** 若只用 ZSET，AOF `everysec` 在宕机时可能丢掉最近约 1 秒写入；主从异步复制下 Sentinel 故障转移也可能丢掉已确认写。`WAIT` 能等待副本确认，但不自动解决主从切换和脑裂，不能当成线性一致队列的证明。把 payload 另存一个带 `delay+1h` 的 key，在大积压时可能先过期；要用 `delay + 最大允许积压时间` 或单独持久化，并在消费前校验 payload 是否存在。Redis Cluster 下一个 Lua 涉及的所有 key 必须落在同一个 hash slot，用 hash tag 固定 `queue:{tenant}`、`processing:{tenant}` 等；跨租户批量领取会增加复杂性。

**数据库方案的索引与公平性。** 任务表至少需要 `(status, deliver_at)` 组合索引（若按 topic/租户查询，则加入相应前缀），否则定时扫描会全表扫。`FOR UPDATE SKIP LOCKED` 避免消费者互相等锁，但无法把低优先级任务变没；高流量 Topic 可让其他 Topic 饥饿，应分表/分 topic 或限制单批领取量。处理中状态必须有 `lease_until` 与 `claim_token`，批量领取后提交，租约过期只允许持有匹配 token 的消费者续租/完成；否则“崩溃重投”会与“迟到 Ack”竞态，把新一轮处理误标为成功。扫描周期、批量大小和每批事务持锁时间是调参核心：每秒扫描一次、每批最多 100 条，只能提供秒级最佳延迟，积压下降速率还受消费者与批量上限约束。

**容量估算示例。** 假定每天延迟消息 2,000 万条，平均保留 1 小时：稳态待处理约 `20,000,000 × 1/24 ≈ 83.3 万` 条。每条元数据 300 字节、索引/复制放大合计约 2.5 倍，则约 625 MB，需要用真实行、索引和副本验证；若 2,000 万条同时到期，每秒只投 2,000 条也要 10,000 秒才能发完，因此必须提前做分桶、限流和容量规划。ZSET 的每成员存储、每个单独 payload key 的字典开销与服务端内存同样算在模型内，不能只按 JSON 字符串长度估算。

**验证清单。**

1. 边界测试：0、1ms、恰好一个 tick、恰好一轮、多轮；检查不会提前触发，最多晚一个 tick，停止操作幂等。用可控时钟验证 tick 边界。
2. 并发测试：10 个消费者同时 Pop/领取，只允许一个成功且其余能继续不等；进程在处理中被杀、租约到期、旧 token 迟到 Ack 时，不会错误完成新一轮任务。
3. 故障测试：Redis 主从切换/AOF 重启后是否丢消息；Kafka 重平衡、producer 超时、consumer 重复投递；数据库主从切换/长事务期间调度器是否误领。所有场景都验证业务幂等键的有效性。
4. 指标至少看 enqueue 延迟、due 到 claim 的 backlog 年龄、处理时长、重试/死信数、租约过期数、重复领取数、调度器轮询耗时与单日到期尖峰；超长 payload 用引用而非内联，敏感内容加密/最小化权限。

来源：[Redis keyspace notifications](https://redis.io/docs/latest/develop/pubsub/keyspace-notifications/)、[Redis SET](https://redis.io/docs/latest/commands/set/)、[Redis Cluster specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)、[Apache RocketMQ 定时/延时消息](https://rocketmq.apache.org/zh/docs/featureBehavior/02delaymessage/)、[RocketMQ 5.0 发布说明（任意时间延时）](https://rocketmq.apache.org/release-notes/2022/09/09/5.0.0/)、[Kafka documentation](https://kafka.apache.org/documentation/)、[RabbitMQ DLX](https://www.rabbitmq.com/docs/dlx)。

## 相关阅读

- [数据库连接池如何设计与实现](/posts/reading/note/quesiton/database-connection-pool/)
- [分布式锁如何设计](/posts/reading/note/quesiton/distributed-lock-design/)
- [分布式 ID 生成方案如何设计](/posts/reading/note/quesiton/distributed-id-generation/)
