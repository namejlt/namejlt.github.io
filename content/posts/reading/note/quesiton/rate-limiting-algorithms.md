---
title: "高并发下的限流算法如何设计与实现"
date: 2026-05-10T19:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["阅读/笔记/问题"]
tags: ["限流", "高并发", "golang"]
---

## 问题

在高并发系统中，如何设计限流策略来保护后端服务不被过载？固定窗口、滑动窗口、令牌桶、漏桶这四种限流算法各自的原理、优劣和适用场景是什么？如何用Go语言实现生产级的限流器？

## 回答

限流是保护分布式系统的第一道防线。当流量超过系统承载能力时，限流通过拒绝部分请求来保证核心功能的可用性。选择错误的限流算法可能导致限流效果不佳，甚至反而加剧系统问题。

### 一、限流的核心概念

**限流（Rate Limiting）**：在给定时间窗口内，限制某个资源被访问的次数或速率。超过限制的请求将被拒绝、排队或降级。

**关键指标**：
- **QPS（Queries Per Second）**：每秒请求数，衡量系统吞吐量
- **阈值（Threshold）**：允许通过的最大请求数
- **拒绝策略**：超限请求的处理方式（直接拒绝、排队等待、降级处理）

### 二、四种限流算法深度剖析

#### 1. 固定窗口计数器（Fixed Window）

**原理**：将时间划分为固定大小的窗口（如每秒、每分钟），在每个窗口内维护一个计数器，请求到达时计数器加1，超过阈值则拒绝。窗口结束时计数器归零。

```
时间轴: |--- 窗口1 ---|--- 窗口2 ---|
计数:   0→1→2→...→100  0→1→2→...
        ↑ 阈值100     ↑ 重置
```

**临界突变问题**：

这是固定窗口最致命的缺陷。假设阈值100/秒，在窗口1的最后100ms涌入100个请求，窗口2的前100ms又涌入100个请求。从业务角度看，200ms内通过了200个请求，瞬时QPS达到了1000，是阈值的10倍。

```
窗口1:                    窗口2:
[0...100ms...200ms...900ms|100ms][100ms|200ms...]
                         100请求↑    ↑100请求
                    ← 200ms内200请求，QPS=1000 →
```

**Go实现**：

```go
package ratelimit

import (
	"sync"
	"time"
)

type FixedWindowLimiter struct {
	mu       sync.Mutex
	limit    int
	window   time.Duration
	count    int
	windowStart time.Time
}

func NewFixedWindow(limit int, window time.Duration) *FixedWindowLimiter {
	return &FixedWindowLimiter{
		limit:  limit,
		window: window,
	}
}

func (l *FixedWindowLimiter) Allow() bool {
	l.mu.Lock()
	defer l.mu.Unlock()

	now := time.Now()
	if now.Sub(l.windowStart) >= l.window {
		l.count = 0
		l.windowStart = now
	}

	if l.count >= l.limit {
		return false
	}

	l.count++
	return true
}
```

**适用场景**：对限流精度要求不高、资源限制严格的场景，如API调用次数限制（每日100次）。

#### 2. 滑动窗口计数器（Sliding Window）

**原理**：将固定窗口细分为更小的格子，窗口随时间滑动。每到一个新的小格子时间，窗口向前滑动一格，丢弃最老格子的计数，加入新格子。

```
固定窗口:  |-------- 窗口 --------|
滑动窗口:  [格1][格2][格3][格4][格5]
                [格2][格3][格4][格5][格6]  ← 滑动后
```

**边界与近似性**：按小格子滚动的计数器不会出现固定窗口到期时“整窗清零”，但格子是离散的，求和的是“当前格 + 前面若干整格”，并非精确的任意时刻滑动区间。格子越细越平滑，内存/更新成本越高；要精确统计最近 W 内每个请求，需要滑动日志（保存每条请求时间戳或近似压缩），以 O(limit) 内存换取精确性。示例实现中清错槽位会把新格也清掉，下面已修正。

**Go实现**：

```go
package ratelimit

import (
	"sync"
	"time"
)

type SlidingWindowLimiter struct {
	mu       sync.Mutex
	limit    int
	window   time.Duration
	slots    int
	counters []int
	slotTime time.Duration
	lastSlot int64
}

func NewSlidingWindow(limit int, window time.Duration, slots int) *SlidingWindowLimiter {
	return &SlidingWindowLimiter{
		limit:    limit,
		window:   window,
		slots:    slots,
		counters: make([]int, slots),
		slotTime: window / time.Duration(slots),
	}
}

func (l *SlidingWindowLimiter) Allow() bool {
	l.mu.Lock()
	defer l.mu.Unlock()

	now := time.Now()
	currentSlot := now.UnixMilli() / l.slotTime.Milliseconds()

	l.advanceSlots(currentSlot)

	total := 0
	for _, c := range l.counters {
		total += c
	}

	if total >= l.limit {
		return false
	}

	idx := currentSlot % int64(l.slots)
	l.counters[idx]++
	return true
}

func (l *SlidingWindowLimiter) advanceSlots(currentSlot int64) {
	if l.lastSlot == 0 {
		l.lastSlot = currentSlot
		return
	}

	diff := currentSlot - l.lastSlot
	if diff <= 0 {
		return
	}

	if diff >= int64(l.slots) {
		for i := range l.counters {
			l.counters[i] = 0
		}
	} else {
		// 只清除 lastSlot 之后、currentSlot 之前已经滑出窗口的槽；
		// 原示例清的是 (currentSlot-slots) 起始的槽，会误清当前/其他有效槽。
		for i := int64(1); i <= diff; i++ {
			idx := (l.lastSlot + i) % int64(l.slots)
			l.counters[idx] = 0
		}
	}

	l.lastSlot = currentSlot
}
```

**适用场景**：需要平滑限流的场景，如消息队列消费限速、API网关限流。Sentinel默认采用滑动窗口。

#### 3. 漏桶算法（Leaky Bucket）

**原理**：请求如同水倒入漏桶，桶以固定速率漏水（处理请求）。桶满时新请求被拒绝。无论请求多么突发，处理速率始终恒定。

```
请求流入 →  ┌─────────┐  → 固定速率流出（处理）
            │ 漏桶     │
            │ ████     │  ← 桶满则拒绝
            └─────────┘
```

**核心特征（取决于实现语义）**：真正的漏桶整形器把请求放进有界队列，以固定速率出队执行，所以输出匀速、不能利用空闲容量追回积压；但下面的计数式实现只判断“水位是否还能再加 1”，返回 true 并不延迟请求。它是速率计量/准入器，允许在容量内突发，不能单独保证下游实际收到的请求匀速。需要匀速执行就必须接入队列和调度器，并在队列满时拒绝或返回等待时间。

**Go实现**：

```go
package ratelimit

import (
	"sync"
	"time"
)

type LeakyBucketLimiter struct {
	mu       sync.Mutex
	rate     float64
	capacity int
	water    float64
	lastLeak time.Time
}

func NewLeakyBucket(rate float64, capacity int) *LeakyBucketLimiter {
	return &LeakyBucketLimiter{
		rate:     rate,
		capacity: capacity,
		lastLeak: time.Now(),
	}
}

func (l *LeakyBucketLimiter) Allow() bool {
	l.mu.Lock()
	defer l.mu.Unlock()

	now := time.Now()
	elapsed := now.Sub(l.lastLeak).Seconds()
	l.water -= elapsed * l.rate
	if l.water < 0 {
		l.water = 0
	}
	l.lastLeak = now

	if l.water >= float64(l.capacity) {
		return false
	}

	l.water++
	return true
}
```

**适用场景**：需要严格匀速处理请求的场景，如秒杀系统的订单处理、日志写入、与第三方API的交互（对方有严格的QPS限制）。

#### 4. 令牌桶算法（Token Bucket）

**原理**：系统以固定速率向桶中放入令牌，请求到达时需要从桶中取走一个令牌，桶空则拒绝请求。桶有最大容量，允许积累一定量的令牌以应对突发流量。

```
          令牌以固定速率放入
               ↓ ↓ ↓
            ┌─────────┐
请求 → 取令牌 │ ○○○○○   │
            │ ○○○     │  ← 桶满则停止放入
            └─────────┘
```

**与漏桶的区别**：令牌桶用“先可用令牌”允许突发流量。若桶最多存 B 个令牌、初始为满桶，则从空载开始任意时间长度 T（包含瞬间 T=0）最多可通过 `B + R×T` 个请求（边界取整、忽略浮点误差），之后回复到平均速率 R；这不会突破瞬时容量 B，但也不是严格匀速。漏桶整形器若无积压队列，输出被固定服务率限制；计量式漏桶与令牌桶在“容量内允许突发”这一点上很接近，具体看计数和出队实现。

**Go实现**：

```go
package ratelimit

import (
	"sync"
	"time"
)

type TokenBucketLimiter struct {
	mu         sync.Mutex
	rate       float64
	burst      int
	tokens     float64
	lastRefill time.Time
}

func NewTokenBucket(rate float64, burst int) *TokenBucketLimiter {
	return &TokenBucketLimiter{
		rate:       rate,
		burst:      burst,
		tokens:     float64(burst),
		lastRefill: time.Now(),
	}
}

func (l *TokenBucketLimiter) Allow() bool {
	return l.AllowN(1)
}

func (l *TokenBucketLimiter) AllowN(n int) bool {
	l.mu.Lock()
	defer l.mu.Unlock()

	now := time.Now()
	elapsed := now.Sub(l.lastRefill).Seconds()
	l.tokens += elapsed * l.rate
	if l.tokens > float64(l.burst) {
		l.tokens = float64(l.burst)
	}
	l.lastRefill = now

	if l.tokens < float64(n) {
		return false
	}

	l.tokens -= float64(n)
	return true
}

func (l *TokenBucketLimiter) Wait(n int) {
	for {
		if l.AllowN(n) {
			return
		}
		time.Sleep(time.Millisecond * 10)
	}
}
```

**适用场景**：大多数互联网场景的速率限制，如 API 网关、微服务间调用限流。Guava `RateLimiter` 提供按配置速率发放 permit 的语义；Nginx `limit_req` 官方明确采用 leaky bucket，不能用它来证明“Nginx 是令牌桶”。两者都要看 burst 参数怎样影响立即通过量。

### 三、四种算法对比

| 维度 | 固定窗口 | 滑动窗口 | 漏桶 | 令牌桶 |
|------|---------|---------|------|--------|
| 平滑性 | 差（窗口边界最多约 2 倍配额） | 较好但为格子近似 | 整形器匀速；计量器不延迟 | 允许容量内突发，平均速率受限 |
| 突发流量处理 | 固定窗口边界可形成突发 | 受格子粒度影响 | 整形器可排队；计量器取决于容量 | 支持，最多 B 个令牌后按 R 补充 |
| 实现复杂度 | 低 | 中 | 中 | 中 |
| 内存消耗 | 极低 | 中（需存格子） | 极低 | 极低 |
| 精确度 | 低 | 高 | 高 | 高 |
| 典型应用 | 简单配额限制 | Sentinel 的统计窗口 | Nginx `limit_req`、第三方 API | API 网关、Guava RateLimiter |

### 四、分布式限流

单机限流只能保护单个实例，在集群部署时需要分布式限流来保证全局阈值。

#### 基于Redis的滑动窗口限流

```go
package ratelimit

import (
	"context"
	"crypto/rand"
	"encoding/hex"
	"fmt"
	"time"

	"github.com/go-redis/redis/v8"
)

func newRequestMember() string {
	var b [8]byte
	if _, err := rand.Read(b[:]); err != nil {
		panic(err)
	}
	return hex.EncodeToString(b[:])
}

type RedisSlidingWindowLimiter struct {
	client *redis.Client
	key    string
	limit  int
	window time.Duration
}

func NewRedisSlidingWindow(client *redis.Client, key string, limit int, window time.Duration) *RedisSlidingWindowLimiter {
	return &RedisSlidingWindowLimiter{
		client: client,
		key:    key,
		limit:  limit,
		window: window,
	}
}

func (l *RedisSlidingWindowLimiter) Allow(ctx context.Context) (bool, error) {
	// Pipeline 只减少往返，不提供原子性；而且原示例在检查之前就 ZADD，
	// 被拒绝的请求也会占住窗口。生产实现直接使用下面的 Lua 脚本。
	return l.AllowWithLua(ctx)
}
```

**Lua脚本保证原子性**（生产级推荐）：

```go
const slidingWindowScript = `
local key = KEYS[1]
local limit = tonumber(ARGV[1])
local window = tonumber(ARGV[2])
local now = tonumber(ARGV[3])
local member = ARGV[4]

local windowStart = now - window
redis.call('ZREMRANGEBYSCORE', key, '-inf', windowStart)

local count = redis.call('ZCARD', key)
if count >= limit then
    return 0
end

redis.call('ZADD', key, now, member)
redis.call('PEXPIRE', key, window + 1000)
return 1
`

func (l *RedisSlidingWindowLimiter) AllowWithLua(ctx context.Context) (bool, error) {
	now := time.Now().UnixMilli()
	// 同一毫秒可能有很多请求；只用 now%10000 或自增序号会让同毫秒成员撞名，
	// ZADD 更新已有成员，计数少算从而超发。每次请求用独立随机成员。
	member := fmt.Sprintf("%d:%s", now, newRequestMember())

	result, err := l.client.Eval(ctx, slidingWindowScript,
		[]string{l.key},
		l.limit,
		l.window.Milliseconds(),
		now,
		member,
	).Int()

	if err != nil {
		return false, err
	}

	return result == 1, nil
}
```

### 五、限流在微服务架构中的位置

```
客户端 → CDN/WAF限流 → API网关限流 → 微服务限流 → 数据库连接池限流
         (IP级)        (租户/API级)   (实例级)     (资源级)
```

**多级限流策略**：
1. **入口层**（Nginx/网关）：基于IP、租户、API路径的粗粒度限流，使用令牌桶
2. **服务层**（应用内）：基于实例的细粒度限流，使用滑动窗口或令牌桶
3. **资源层**（数据库/缓存）：基于连接数的资源保护限流，使用固定窗口或信号量

### 六、拒绝策略

限流触发后如何处理被拒绝的请求，直接影响用户体验：

| 策略 | 实现 | 适用场景 |
|------|------|----------|
| 直接拒绝 | 返回429/503 | API网关、非核心功能 |
| 排队等待 | 请求进入队列，超时则拒绝 | 秒杀、下单 |
| 降级处理 | 返回缓存数据或默认值 | 推荐系统、搜索 |
| 匀速排队 | 控制请求匀速通过 | 消息消费 |

### 七、截至 2026-12 核对：先决定拒绝还是排队，再选算法

**Nginx 的真实语义。** `limit_req` 官方文档明确写的是 leaky bucket：超速率请求会被延迟到按配置速率处理，延迟请求数超过 `burst` 后按 `limit_req_status` 拒绝（默认 503，可改为 429）。`burst` 默认 0；`nodelay` 让 burst 内请求立即处理、超出后拒绝；`delay=N` 指定超过多少后才开始延迟。它不是“令牌桶 + 固定阈值”的同义词。状态在共享内存中按 key 保存；zone 内存耗尽会按 LRU 移除状态，连新状态都放不下时请求失败。官方给出 64 位平台每状态约 128 字节、1 MB 约 8 千个状态的数量级，设计多少 IP/租户要按 key 基数扩大 zone，并监控 zone 状态淘汰。多个 `limit_req` 可以叠加（如每 IP 与每虚拟主机各一个 zone），效果是同时受限而不是取其一。

**固定窗口、滑动日志、滑动计数不要混称“精确”。**

- 固定窗口状态 O(1)，但在窗口边界附近，任意长度为 W 的区间最多可包含两个窗口各 B 次，即约 2B；跨节点时按 `floor(unix_ms/W)` 分桶还会有时钟偏斜。
- 滑动日志（每请求一个时间戳/member）能精确判断 `(now-W, now]` 内的请求数，代价是每个 key 最多存 B 条记录，突增时 Redis ZSET 的内存与垃圾回收成本不可忽略。成员必须唯一；`now%1000` 或“毫秒时间戳当唯一成员”都会在同毫秒覆盖，导致漏计超发。上面的 Lua 已在加成员前计数，因此被拒绝的请求不占窗口；用 Pipeline 先 add 后检查的版本既不原子，也会让失败请求消耗配额。
- 滑动计数/多格窗口是近似：每格只保存计数，边界处按整格保留或丢弃，最坏会多宁可拒绝或少量少计，误差随格数减少而减小；它不能证明精确实时窗口。Sentinel 的实时指标窗口也基于时间桶统计，把它当“精确每请求时间窗”会误导容量规划。需要精确时明确写下约定、存储成本和时钟来源。

**令牌桶不是无限突发。** 速率 R、容量 B 的令牌桶在空桶/满桶初始状态下，允许的短期峰值为 B，长期平均不超过 R（忽略取整）。B 越大，对瞬时突发越宽容，但会让下游数据库在冷启动时立刻承受 B 个并发；网关 QPS 限流之外还要限制并发/队列，否则 B 个慢请求就能占满连接。一个实用计算是：入口 1,000 QPS、平均响应 300ms，平均需要 300 个并发槽；如果数据库连接池预算只有 50，就不能让 300 个请求同时进入数据库，应把入口速率或超时压到可承受范围，或把请求排队并限制等待时间。`Wait` 轮询 sleep 10ms 的实现既不保证公平，也不尊重上下文取消，更不能用固定 sleep 代替预约式等待。

**Redis 限流的正确原子边界与集群限制。**

- 每个 key 的 Lua 脚本应把“清理过期成员 → 计数 → 条件添加 → 设置 TTL”放进同一次原子执行；单 key 的操作在 Redis 中串行，但跨 key 的 Lua 在 Redis Cluster 中需要落在同一 hash slot，应按租户路由或使用 hash tag。不要把多个限流 key 随意放进同一脚本。
- 脚本以应用传入的 `now` 作为时间会产生跨实例时钟偏差；即使 NTP 同步，也可能出现慢时钟节点把已过期成员留在窗口里（更严格）或快时钟节点提前清理（更宽松）。对严格全局配额，应让所有节点使用同一时间源/Redis 服务时间并按引擎行为验证；否则宁可加合理时钟偏差容限。Redis 故障转移还可能丢失最近写入的限流状态，导致短暂放量，需设计 fail-open/fail-closed 策略。
- Redis 集群中热点租户的所有请求都命中一个 key，这个 key 所在节点成为瓶颈；按租户/桶分散会丢掉严格的全局上限。若采用“本地令牌预取 + 全局余量”，每个实例必须从全局领取配额并设置有效期、返还余量，不能每个实例各自补满后宣称全局限 R。
- 本地令牌桶在 Redis 不可用时是否 fail-open 取决于接口：登录/搜索限流可短暂按本地上限 fail-open，交易/扣款等保护资源建议 fail-closed 或更严格本地降级。无论哪种都记录降级次数和持续时长；不能用“有本地限流”掩盖全局超卖。

**维度、成本与观测。** IP 限流在 NAT、IPv6 轮换、移动网络下会误伤或绕过；登录后按用户/租户/API key 限流通常更稳定，但不能把不可信 `X-Forwarded-For` 当身份。按路由/方法计不同成本（例如导出、搜索、写接口按权重扣令牌），并限制并发大请求/慢接口。指标按规则而非完整 key 聚合：通过/拒绝、延迟、配额余量、Redis 错误与超时、重试占比、429/503 比例、被限流请求的重试次数。客户端收到 429 应尊重 `Retry-After` 并退避，否则网关的重试会变成新的流量尖峰。

**可验证的边界测试。**

1. 固定窗口在边界两侧连续发 B、B 次，确认允许在任意 W 内最多约 2B；若要求严格不超过 B，改滑动日志/计数或采用相对满足速率的 leaky bucket/令牌桶。
2. 令牌桶测 B=0、B=1、B=10、R=0.5：冷启动可立即通过多少、补满需多久、`AllowN(n)` 不足时是否错误丢令牌；补零/负参数应构造时拒绝。漏桶计数式与“实际延迟执行”分别测，确认测试测的是速率还是排空队列。
3. 多节点并发同 key：请求总数超过限值时只允许恰好限值进入（若算法规定窗口内 B），检查成员唯一、Lua 原子、时钟偏差、集群路由；在 Redis 超时、主从切换、网络分区时验证 fail-open/closed 与恢复。
4. 压测参数组合并观察数据库/下游并发、p99、队列深度与内存；不要只测单机 `Allow` 的纳秒级耗时，因为真实瓶颈通常是 Redis RTT、集中热点和上游慢请求。

来源：[Nginx ngx_http_limit_req_module](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html)、[Guava RateLimiter](https://guava.dev/releases/snapshot-jre/api/docs/com/google/common/util/concurrent/RateLimiter.html)、[Redis Cluster specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)、[Redis EVAL](https://redis.io/docs/latest/commands/eval/)、[RFC 6585: 429 Too Many Requests](https://www.rfc-editor.org/rfc/rfc6585)。

### 八、总结

限流算法的选择取决于业务特征：

- **需要允许突发流量**（大多数互联网场景）→ **令牌桶**
- **需要严格匀速或排队整形**（第三方 API 调用、日志写入）→ **整形漏桶**（带队列与速率调度；Nginx `limit_req` 是 leaky bucket）
- **需要较平滑且可控内存的速率估计** → **滑动窗口计数/多格**；确需精确逐请求判断时用滑动日志并接受 O(B) 内存/清理成本
- **简单配额限制**（每日调用次数）→ **固定窗口**

分布式限流常用 Redis + Lua 做单 key 原子操作，但“原子”只意味着脚本不被打断，不自动提供跨 key 的全局配额、精确时钟或对 Redis 故障的可用性；限流还必须覆盖下游并发与排队上限。采用本地 + 全局两级时，必须设计本地配额的领取、过期、返还和降级策略，不能让每个实例独立放宽上限后声称全局仍然精确。

## 相关阅读

- [API 网关如何设计](/posts/reading/note/quesiton/api-gateway-design/)
- [高可用架构中的熔断器](/posts/reading/note/quesiton/circuit-breaker-design/)
- [数据库连接池如何设计与实现](/posts/reading/note/quesiton/database-connection-pool/)
