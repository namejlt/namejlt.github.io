---
title: "缓存穿透击穿雪崩如何解决"
date: 2026-05-10T19:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["阅读/笔记/问题"]
tags: ["缓存", "Redis", "高并发"]
---

## 问题

在高并发系统中，缓存是保护数据库的核心手段。但缓存穿透、缓存击穿、缓存雪崩这三大问题可能导致缓存失效、数据库瞬间被打垮。这三种问题的本质区别是什么？各自的解决方案和Go语言实现是怎样的？

## 回答

缓存是高并发系统的第一道防线，但缓存并非万能。当缓存失效时，大量请求会直接打到数据库，可能导致数据库崩溃、系统雪崩。理解三种缓存问题的本质区别和解决方案，是设计高可用系统的必备能力。

### 一、三种问题的本质区别

```
缓存穿透: 请求的数据在缓存和数据库中都不存在
          → 每次请求都穿透缓存，直达数据库

缓存击穿: 热点Key过期瞬间，大量并发请求同时到达
          → 缓存未命中，大量请求同时查询数据库

缓存雪崩: 大量Key同时过期，或缓存服务宕机
          → 大面积缓存失效，数据库压力骤增
```

| 维度 | 穿透 | 击穿 | 雪崩 |
|------|------|------|------|
| 根因 | 数据不存在 | 热点Key过期 | 大量Key同时过期/宕机 |
| 请求特征 | 查询不存在的数据 | 查询同一热点数据 | 查询多种数据 |
| 影响范围 | 特定不存在的Key | 单个热点Key | 大量Key |
| 发生频率 | 持续性（恶意攻击） | 瞬时性（过期时刻） | 突发性 |

### 二、缓存穿透的解决方案

#### 方案1：布隆过滤器

布隆过滤器是一种空间效率极高的概率型数据结构，可以判断一个元素"一定不存在"或"可能存在"。

**原理**：使用位数组和多个哈希函数。插入元素时，将多个哈希函数计算的位置设为1。查询时，如果所有位置都为1，则"可能存在"；如果任一位置为0，则"一定不存在"。

```go
package bloom

import (
	"hash/fnv"
	"math"
	"sync"
)

type BloomFilter struct {
	mu   sync.RWMutex
	bits []uint64
	size uint
	k    uint
}

func NewBloomFilter(expectedItems uint, falsePositiveRate float64) *BloomFilter {
	size := optimalSize(expectedItems, falsePositiveRate)
	k := optimalHashCount(size, expectedItems)

	return &BloomFilter{
		bits: make([]uint64, (size+63)/64),
		size: size,
		k:    k,
	}
}

func optimalSize(n uint, p float64) uint {
	return uint(math.Ceil(-float64(n) * math.Log(p) / (math.Ln2 * math.Ln2)))
}

func optimalHashCount(m, n uint) uint {
	return uint(float64(m) / float64(n) * math.Ln2)
}

func (bf *BloomFilter) getHashes(data []byte) []uint {
	// 用双重哈希生成 k 个位置。不能复用同一个有状态的 hash.Hash64；
	// 那样每个位置都相同，误判率会远高于公式值。
	h1 := fnv.New64a()
	_, _ = h1.Write(data)
	h2 := fnv.New64a()
	_, _ = h2.Write([]byte{0xff}) // 与 h1 使用不同的输入域
	_, _ = h2.Write(data)
	a, b := h1.Sum64(), h2.Sum64()|1

	hashes := make([]uint, bf.k)
	for i := uint(0); i < bf.k; i++ {
		hashes[i] = uint((a + uint64(i)*b) % uint64(bf.size))
	}
	return hashes
}

func (bf *BloomFilter) Add(data []byte) {
	bf.mu.Lock()
	defer bf.mu.Unlock()
	for _, pos := range bf.getHashes(data) {
		wordIndex := pos / 64
		bitIndex := pos % 64
		bf.bits[wordIndex] |= 1 << bitIndex
	}
}

func (bf *BloomFilter) MightContain(data []byte) bool {
	bf.mu.RLock()
	defer bf.mu.RUnlock()
	for _, pos := range bf.getHashes(data) {
		wordIndex := pos / 64
		bitIndex := pos % 64
		if bf.bits[wordIndex]&(1<<bitIndex) == 0 {
			return false
		}
	}
	return true
}
```

**在缓存架构中的位置**：

```
请求 → 布隆过滤器 → 不存在 → 直接返回
              ↓ 存在
           查询缓存 → 命中 → 返回
              ↓ 未命中
           查询数据库 → 写入缓存 → 返回
```

**布隆过滤器的局限**：
- 存在误判率（可配置，通常1%以下）
- 不支持删除（可用Counting Bloom Filter解决）
- 需要预先加载数据，数据变更时需要重建

#### 方案2：缓存空值

当查询数据库发现数据不存在时，将空值写入缓存，设置较短的TTL：

```go
package cache

import (
	"context"
	"time"

	"github.com/go-redis/redis/v8"
)

const emptyValue = "NULL"

type CacheWithNullValue struct {
	client      *redis.Client
	nullTTL     time.Duration
	defaultTTL  time.Duration
}

func NewCacheWithNullValue(client *redis.Client, defaultTTL, nullTTL time.Duration) *CacheWithNullValue {
	return &CacheWithNullValue{
		client:     client,
		nullTTL:    nullTTL,
		defaultTTL: defaultTTL,
	}
}

func (c *CacheWithNullValue) GetOrLoad(ctx context.Context, key string,
	loadFn func() (string, error)) (string, error) {

	val, err := c.client.Get(ctx, key).Result()
	if err == nil {
		if val == emptyValue {
			return "", nil
		}
		return val, nil
	}

	if err != redis.Nil {
		return "", err
	}

	result, err := loadFn()
	if err != nil {
		return "", err
	}

	if result == "" {
		c.client.Set(ctx, key, emptyValue, c.nullTTL)
		return "", nil
	}

	c.client.Set(ctx, key, result, c.defaultTTL)
	return result, nil
}
```

**注意事项**：
- 空值TTL要短（通常2~5分钟），避免占用过多缓存空间
- 需要区分"数据不存在"和"查询出错"
- 如果不存在的Key很多，会浪费大量缓存空间

### 三、缓存击穿的解决方案

#### 方案1：互斥锁（Mutex Lock）

只允许一个线程查询数据库并重建缓存，其他线程等待：

```go
package cache

import (
	"context"
	"crypto/rand"
	"encoding/hex"
	"errors"
	"time"

	"github.com/go-redis/redis/v8"
)

var ErrLockFailed = errors.New("failed to acquire lock")

const unlockLockScript = `
if redis.call("GET", KEYS[1]) == ARGV[1] then
	return redis.call("DEL", KEYS[1])
end
return 0
`

func newLockToken() string {
	b := make([]byte, 16)
	if _, err := rand.Read(b); err != nil {
		panic(err)
	}
	return hex.EncodeToString(b)
}

type CacheWithMutex struct {
	client     *redis.Client
	defaultTTL time.Duration
	lockTTL    time.Duration
}

func NewCacheWithMutex(client *redis.Client, defaultTTL, lockTTL time.Duration) *CacheWithMutex {
	return &CacheWithMutex{
		client:     client,
		defaultTTL: defaultTTL,
		lockTTL:    lockTTL,
	}
}

func (c *CacheWithMutex) GetOrLoad(ctx context.Context, key string,
	loadFn func() (string, error)) (string, error) {

	val, err := c.client.Get(ctx, key).Result()
	if err == nil {
		return val, nil
	}

	if err != redis.Nil {
		return "", err
	}

	lockKey := "lock:" + key
	lockValue := newLockToken()

	ok, err := c.client.SetNX(ctx, lockKey, lockValue, c.lockTTL).Result()
	if err != nil {
		return "", err
	}

	if ok {
		// 释放时只删除自己持有的锁。即使业务 ctx 已取消，也要用独立的
		// 短超时上下文尝试清理；否则锁要等 TTL 才释放。
		defer func() {
			unlockCtx, cancel := context.WithTimeout(context.Background(), time.Second)
			defer cancel()
			_, _ = c.client.Eval(unlockCtx, unlockLockScript, []string{lockKey}, lockValue).Result()
		}()

		result, err := loadFn()
		if err != nil {
			return "", err
		}

		if err := c.client.Set(ctx, key, result, c.defaultTTL).Err(); err != nil {
			return "", err
		}
		return result, nil
	}

	// 等待者做有界退避，并响应调用方取消。固定 2.5 秒会掩盖下游变慢。
	ticker := time.NewTicker(50 * time.Millisecond)
	defer ticker.Stop()
	timer := time.NewTimer(2 * time.Second)
	defer timer.Stop()
	for {
		select {
		case <-ctx.Done():
			return "", ctx.Err()
		case <-timer.C:
			return "", errors.New("timeout waiting for cache rebuild")
		case <-ticker.C:
		}

		val, err = c.client.Get(ctx, key).Result()
		if err == nil {
			return val, nil
		}

		if err != redis.Nil {
			return "", err
		}
	}
}
```

**互斥锁的优缺点**：
- 优点：保证只有一个请求查询数据库，数据库压力最小
- 缺点：其他请求需要等待，吞吐量下降；存在死锁风险（锁TTL必须大于数据库查询时间）

#### 方案2：逻辑过期

给缓存设置较长的“物理 TTL”作为陈旧数据上限，在值中嵌入较短的“逻辑过期时间”；发现逻辑过期后先返回旧值，再异步刷新，并用 `singleflight` 合并刷新：

```go
package cache

import (
	"context"
	"encoding/json"
	"sync"
	"time"

	"github.com/go-redis/redis/v8"
	"golang.org/x/sync/singleflight"
)

type logicalEntry struct {
	Data     json.RawMessage `json:"data"`
	ExpireAt time.Time       `json:"expire_at"`
}

type CacheWithLogicalExpiry struct {
	client     *redis.Client
	logicalTTL time.Duration
	hardTTL    time.Duration
	loaders    sync.Map // key -> func(context.Context) (json.RawMessage, error)
	flights    singleflight.Group
}

func NewCacheWithLogicalExpiry(client *redis.Client, logicalTTL, hardTTL time.Duration) *CacheWithLogicalExpiry {
	if hardTTL <= logicalTTL {
		hardTTL = logicalTTL * 10
	}
	return &CacheWithLogicalExpiry{
		client:      client,
		logicalTTL:  logicalTTL,
		hardTTL:     hardTTL,
	}
}

func (c *CacheWithLogicalExpiry) GetOrLoad(ctx context.Context, key string,
	loadFn func(context.Context) (json.RawMessage, error)) (json.RawMessage, error) {

	c.loaders.Store(key, loadFn)
	raw, err := c.client.Get(ctx, key).Result()
	if err == redis.Nil {
		return c.loadCoalesced(ctx, key)
	}
	if err != nil {
		return nil, err
	}

	var entry logicalEntry
	if err := json.Unmarshal([]byte(raw), &entry); err != nil {
		return c.loadCoalesced(ctx, key)
	}

	if time.Now().After(entry.ExpireAt) {
		c.refresh(key)
	}
	return entry.Data, nil
}

func (c *CacheWithLogicalExpiry) loadCoalesced(ctx context.Context, key string) (json.RawMessage, error) {
	v, err, _ := c.flights.Do(key, func() (interface{}, error) {
		loadFnValue, ok := c.loaders.Load(key)
		if !ok {
			return nil, context.Canceled // 正常调用会先 Store，不应走到这里
		}
		return c.loadAndSet(ctx, key, loadFnValue.(func(context.Context) (json.RawMessage, error)))
	})
	if err != nil {
		return nil, err
	}
	return v.(json.RawMessage), nil
}

func (c *CacheWithLogicalExpiry) refresh(key string) {
	// 不阻塞当前请求。DoChan 与 loadCoalesced 共用同一个 key；
	// 对比“每个请求往 channel 发 key、由单个 worker 串行刷新”的实现，
	// 这里的刷新可并发但同一 key 只运行一次，也不会因队列丢弃而丢失刷新。
	_, _ = c.flights.DoChan(key, func() (interface{}, error) {
		loadFnValue, ok := c.loaders.Load(key)
		if !ok {
			return nil, context.Canceled
		}
		ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
		defer cancel()
		return c.loadAndSet(ctx, key, loadFnValue.(func(context.Context) (json.RawMessage, error)))
	})
}

func (c *CacheWithLogicalExpiry) loadAndSet(ctx context.Context, key string,
	loadFn func(context.Context) (json.RawMessage, error)) (json.RawMessage, error) {
	data, err := loadFn(ctx)
	if err != nil {
		// 刷新失败保留旧值并记录指标；下一批请求会再次触发刷新。
		return nil, err
	}
	entry := logicalEntry{Data: data, ExpireAt: time.Now().Add(c.logicalTTL)}
	encoded, err := json.Marshal(entry)
	if err != nil {
		return nil, err
	}
	// 物理 TTL 是“旧值还能返回多久”的上限，不是可选项；否则刷新长期失败时会永久返回脏数据。
	if err := c.client.Set(ctx, key, encoded, c.hardTTL).Err(); err != nil {
		return nil, err
	}
	return data, nil
}
```

**逻辑过期的优势与约束**：读到过期值时，请求不必等待重建，仍可拿到旧值；代价是旧值最多可能被返回至物理 TTL。它适合对可用性要求高、可接受有界陈旧的场景，如商品详情页。至少要做到：物理 TTL 上界、刷新失败指标、超过陈旧上限的降级策略、写入后失效/版本控制。不同实例共享同一个 loader 并不可行，上述实现只保证**单个进程内**合并；跨实例仍需共享锁或由写入方主动失效，作者也必须在发布配置变更、商品改价等写路径上处理缓存一致性。`loaders` 以 key 存闭包会随 key 增长，需配合有界缓存或定期清理。

### 四、缓存雪崩的解决方案

#### 方案1：TTL随机化

给缓存的TTL添加随机偏移量，避免大量Key同时过期：

```go
package cache

import (
	"math/rand"
	"time"
)

func RandomizedTTL(baseTTL time.Duration) time.Duration {
	if baseTTL <= 0 {
		return baseTTL
	}
	offset := time.Duration(rand.Int63n(int64(baseTTL) / 5))
	return baseTTL + offset
}
```

#### 方案2：多级缓存

```
请求 → 本地缓存(L1) → Redis缓存(L2) → 数据库
        (进程内)        (分布式)        (持久化)
        TTL短            TTL中          -
        容量小            容量大
```

```go
package cache

import (
	"context"
	"sync"
	"time"

	"github.com/go-redis/redis/v8"
)

type MultiLevelCache struct {
	local  *LocalCache
	remote *redis.Client
}

type LocalCache struct {
	mu    sync.RWMutex
	items map[string]*localItem
}

type localItem struct {
	value    string
	expireAt time.Time
}

func NewLocalCache() *LocalCache {
	lc := &LocalCache{
		items: make(map[string]*localItem),
	}
	go lc.cleanup()
	return lc
}

func (lc *LocalCache) Get(key string) (string, bool) {
	lc.mu.RLock()
	defer lc.mu.RUnlock()

	item, ok := lc.items[key]
	if !ok || time.Now().After(item.expireAt) {
		return "", false
	}
	return item.value, true
}

func (lc *LocalCache) Set(key, value string, ttl time.Duration) {
	lc.mu.Lock()
	defer lc.mu.Unlock()

	lc.items[key] = &localItem{
		value:    value,
		expireAt: time.Now().Add(ttl),
	}
}

func (lc *LocalCache) cleanup() {
	ticker := time.NewTicker(time.Minute)
	for range ticker.C {
		lc.mu.Lock()
		now := time.Now()
		for k, v := range lc.items {
			if now.After(v.expireAt) {
				delete(lc.items, k)
			}
		}
		lc.mu.Unlock()
	}
}

func NewMultiLevelCache(redisClient *redis.Client) *MultiLevelCache {
	return &MultiLevelCache{
		local:  NewLocalCache(),
		remote: redisClient,
	}
}

func (mc *MultiLevelCache) GetOrLoad(ctx context.Context, key string,
	loadFn func() (string, error)) (string, error) {

	if val, ok := mc.local.Get(key); ok {
		return val, nil
	}

	val, err := mc.remote.Get(ctx, key).Result()
	if err == nil {
		mc.local.Set(key, val, 30*time.Second)
		return val, nil
	}
	if err != redis.Nil {
		// Redis 故障不能伪装成“未命中”并把全部流量放给数据库；
		// 这里交给上层熔断/降级，或仅在容量预算内少量回源。
		return "", err
	}

	result, err := loadFn()
	if err != nil {
		return "", err
	}

	mc.remote.Set(ctx, key, result, 30*time.Minute)
	mc.local.Set(key, result, 30*time.Second)

	return result, nil
}
```

#### 方案3：熔断降级

当数据库压力过大时，直接返回降级数据，保护数据库。下面仅展示调用位置；省略了 `isCircuitBreakerOpen`、`recordSuccess`、`recordFailure` 的实现，生产代码应使用[熔断器设计](/posts/reading/note/quesiton/circuit-breaker-design/)中的完整状态机，并且只把数据库超时/不可用计为故障，不把“记录不存在”计为故障：

```go
func (mc *MultiLevelCache) GetWithCircuitBreaker(ctx context.Context, key string,
	loadFn func() (string, error), fallbackFn func() string) string {

	if val, ok := mc.local.Get(key); ok {
		return val
	}

	val, err := mc.remote.Get(ctx, key).Result()
	if err == nil {
		mc.local.Set(key, val, 30*time.Second)
		return val
	}

	if isCircuitBreakerOpen() {
		return fallbackFn()
	}

	result, err := loadFn()
	if err != nil {
		recordFailure()
		return fallbackFn()
	}

	recordSuccess()
	mc.remote.Set(ctx, key, result, 30*time.Minute)
	mc.local.Set(key, result, 30*time.Second)
	return result
}
```

### 五、方案选型总结

| 问题 | 推荐方案 | 适用场景 |
|------|----------|----------|
| 穿透 | 布隆过滤器 | 数据相对固定，可预加载 |
| 穿透 | 缓存空值 | 数据动态变化，不存在Key较少 |
| 击穿 | 互斥锁 | 对一致性要求高，可接受短暂等待 |
| 击穿 | 逻辑过期 | 对可用性要求高，可接受短暂不一致 |
| 雪崩 | TTL随机化 | 最简单，预防性措施 |
| 雪崩 | 多级缓存 | 高可用要求，可接受一定复杂度 |
| 雪崩 | 熔断降级 | 最后防线，保护数据库 |

**生产环境最佳实践**：TTL随机化（预防） + 多级缓存（核心） + 互斥锁（击穿保护） + 布隆过滤器（穿透保护） + 熔断降级（兜底），形成完整的缓存防护体系。

### 六、截至 2026-12 核对：先区分失效模式，再叠加机制

**结论与边界。**

- 穿透是“本来没有的数据被反复查询”；击穿是“少数热点 key 失效后并发重建”；雪崩是“大面积缓存同时失效或缓存层不可用”。空值缓存只能抑制“不存在”，并发重建控制只能抑制“击穿”，两者都不能替代缓存层的容量与故障隔离。
- 布隆过滤器只是概率判断：`存在` 仍可能是误判，不能把“可能存在”当成数据库一定有该记录。误判率公式为 `p ≈ (1 - e^(-kn/m))^k`，位数组长度 `m = -n ln(p)/(ln 2)^2`，哈希次数 `k = (m/n) ln 2`。以 1 亿个 key、1% 误判为例，约需 `m ≈ 9.59 亿 bit ≈ 114 MiB`，`k ≈ 7`；这只是位数组理论下界，不含服务进程、序列化和分片开销。
- 普通 Bloom 不能安全删除（清除位可能让其他元素变成假阴性）；Counting Bloom 删除时计数器溢出/并发扣减仍可能产生假阴性，可改用 Cuckoo Filter，或接受短暂误判。新增 key 期间若只写 Bloom、不写 DB，会漏过查询；必须在“DB 已提交 → 过滤结构可查询”之间设计可重放同步，并保留空值缓存和入口限流兜底。
- Redis `SET ... NX PX` 是单实例原子加锁；`PX` 到期后锁会被删除，不会自动续租。解锁必须比较随机 token 再删，Redis 8.4+ 可用 `DELEX`，较早版本用 Lua 的 `GET`+`DEL`。示例互斥锁的价值是把同一实例中的重建合并为一次，真正跨实例还需要考虑 Redis 故障转移和锁过期后旧持有者仍写回旧值的问题。
- 全量 TTL 随机化只是打散到期时间；若缓存刚启动、实例重启或预热时同时未命中，仍然会雪崩。预热门店、限制回源并发、配置单实例与 Redis 两级限额、对数据库做舱壁隔离，都是同一道题的一部分。

**逻辑过期的硬约束。** `singleflight` 只合并进程内并发；多实例需要共享锁或让写路径发布失效事件。无论用哪种方式，都必须给物理 key 设上限较长的 TTL，否则刷新连年失败会把不一致数据永久返回。刷新回调不能依赖请求上下文（请求一取消，刷新就失败）；也不能把数据不存在直接当作永久过期，空值/负缓存的 TTL 通常应为秒到分钟级，具体取决于写路径是否能可靠删除负缓存。

**缓存与数据库一致性。** 常见 Cache-Aside 是“先更新数据库，再删除缓存”；双写不是分布式事务，删除失败、主从延迟、并发读写都可能留下旧值，所以“延迟双删”只能降低窗口，不能证明没有不一致。可在数据库变更日志（如 MySQL binlog/Canal、PostgreSQL logical decoding）上做可重试的失效/更新，配合版本号避免旧版本回写覆盖新值；也可以直接接受短 TTL 内的最终一致。读路径发现 miss 后从库/主库加载时，要把版本信息写入缓存值，写路径只允许更大的版本覆盖，否则并发重建会回滚数据。

**Redis 层的具体核对（当前文档）。**

- `maxmemory-policy=noeviction` 在内存达到上限时，对会增加数据的写命令返回错误，但已有键的查询仍可工作；`allkeys-lru` 等策略则在写入时按策略淘汰键。缓存 key 多、命中率抖动时，要看 `INFO stats` 的 `evicted_keys`、`expired_keys`、`keyspace_hits/keyspace_misses`，并留出复制缓冲区与 AOF 重写所需内存。
- TTL 到期是惰性删除加后台抽样删除，不保证恰好到点消失；过期的 key 在被访问前仍可能占用内存。Redis 主从复制是异步的，故障转移可能丢失已确认写入，这也是锁 token、缓存重建、负缓存都要配合幂等和版本校验的原因。
- Keyspace notification 的 `expired` 事件发生在 key 真正被删除时，可能明显晚于 TTL，而且 Pub/Sub 是 fire-and-forget；客户端断连期间事件丢失，集群模式下每个节点只发自己那部分事件。不要把它当作可靠的延迟任务队列。

**可操作的容量估算。** 假设峰值 100,000 QPS、命中率 99%、数据库单次回源 5ms：平均回源 1,000 QPS，理论上需约 `1,000 × 0.005 = 5` 个并发查询，留有排队余量后仍应限制回源并发。若某个热点 key 失效，100,000 QPS 同时未命中，即使每个查询只占 5ms，也会瞬时需要约 500 个数据库并发槽；数据库连接池只有 50 时，等待会迅速堆满。因此回源并发上限、队列长度、每 key 重建合并必须同时设置。防止恶意随机 key 撑爆空值缓存时，应按入口 IP/账号限流、对空值设短 TTL、限制空值缓存总量或使用布隆过滤器。

**灰度与验证清单。**

1. 用 `-race` 并发调用 Bloom 的 Add/MightContain；用独立实现的误判率测试核对 `m/k` 与哈希生成，而不是只测“判断正确”。至少覆盖并发重建、刷新返回错误、刷新超时、物理 TTL 到期和 Redis 不可用。
2. 压测热点 key 过期：观察单 key 回源数是否接近 1、等待 p99、超时率；压测全量失效：观察数据库 QPS、连接池等待、缓存重建并发和入口 429/503。
3. 观察指标至少包括：每个 key 的回源 QPS、重建成功/失败、陈旧值年龄、缓存命中率、负缓存数量与命中率、Redis 淘汰/过期数、数据库连接池等待和错误率。不要把完整 key 作为指标标签。
4. 改变空值 TTL、逻辑 TTL、物理 TTL、锁 TTL 时做 A/B 或回放，确认不会把过期风暴转移到下一层；对写路径的缓存失效做故障注入，并验证最终能修复。

来源：[Redis SET](https://redis.io/docs/latest/commands/set/)、[Distributed Locks with Redis](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/)、[Redis key eviction](https://redis.io/docs/latest/develop/reference/eviction/)、[Redis keyspace notifications](https://redis.io/docs/latest/develop/pubsub/keyspace-notifications/)、[Go x/sync/singleflight](https://pkg.go.dev/golang.org/x/sync/singleflight)。

## 相关阅读

- [分布式锁如何设计](/posts/reading/note/quesiton/distributed-lock-design/)
- [高可用架构中的熔断器](/posts/reading/note/quesiton/circuit-breaker-design/)
- [API 网关如何设计](/posts/reading/note/quesiton/api-gateway-design/)
