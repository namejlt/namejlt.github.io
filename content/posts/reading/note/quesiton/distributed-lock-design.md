---
title: "分布式锁如何设计与实现"
date: 2026-05-10T19:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["阅读/笔记/问题"]
tags: ["分布式", "锁", "golang", "Redis"]
---

## 问题

在分布式系统中，多个进程或服务实例可能同时访问共享资源，如何设计一个可靠的分布式锁？基于Redis和etcd的分布式锁各有什么优劣？如何解决锁超时、锁续期、锁误删等关键问题？

## 回答

分布式锁是分布式系统中最常用的协调原语之一。与单机锁不同，分布式锁需要跨越网络和进程边界来保证互斥性，这引入了一系列单机环境下不存在的挑战。

### 一、分布式锁的核心需求

一个可靠的分布式锁必须满足以下条件：

1. **互斥性**：任意时刻，只有一个客户端能持有锁
2. **可重入性（可选）**：同一执行上下文已持锁时可再次获取；是否必要要由临界区设计决定，很多场景保持“不可重入、最小临界区”更安全
3. **防死锁**：锁必须有超时机制，持有者崩溃后锁能自动释放
4. **高可用**：锁服务不能有单点故障
5. **高性能**：加锁/解锁延迟要低
6. **防误删**：客户端A的锁不能被客户端B释放

### 二、基于Redis的分布式锁

#### 2.1 基础实现

最简单的Redis分布式锁使用`SET key value NX EX timeout`命令：

```go
package distlock

import (
	"context"
	"crypto/rand"
	"encoding/hex"
	"errors"
	"time"

	"github.com/go-redis/redis/v8"
)

var ErrLockFailed = errors.New("failed to acquire lock")
var ErrLockNotHeld = errors.New("lock is not owned by this holder")

type RedisLock struct {
	client   *redis.Client
	key      string
	value    string
	ttl      time.Duration
}

func NewRedisLock(client *redis.Client, key string, ttl time.Duration) *RedisLock {
	return &RedisLock{
		client: client,
		key:    key,
		value:  generateLockValue(),
		ttl:    ttl,
	}
}

func generateLockValue() string {
	b := make([]byte, 16)
	if _, err := rand.Read(b); err != nil {
		panic(err)
	}
	return hex.EncodeToString(b)
}

func (l *RedisLock) TryLock(ctx context.Context) error {
	ok, err := l.client.SetNX(ctx, l.key, l.value, l.ttl).Result()
	if err != nil {
		return err
	}
	if !ok {
		return ErrLockFailed
	}
	return nil
}

func (l *RedisLock) Unlock(ctx context.Context) error {
	script := `
	if redis.call("GET", KEYS[1]) == ARGV[1] then
		return redis.call("DEL", KEYS[1])
	else
		return 0
	end
	`
	removed, err := l.client.Eval(ctx, script, []string{l.key}, l.value).Int64()
	if err != nil {
		return err
	}
	if removed == 0 {
		return ErrLockNotHeld // 已被过期/被别人取得；调用方必须把这次临界区视为已失去保护
	}
	return nil
}
```

**为什么value要用随机值？** 这是防误删的关键。考虑以下场景：

```
时间线:
T1: 客户端A获取锁，value="aaa"，TTL=10s
T2: 客户端A执行业务逻辑（耗时超过10s）
T3: 锁自动过期
T4: 客户端B获取锁，value="bbb"
T5: 客户端A执行完毕，尝试删除锁
    → 如果不校验value，A会删掉B的锁！
```

使用Lua脚本保证"检查value + 删除"的原子性，避免了竞态条件。

#### 2.2 锁续期（Watchdog）

业务逻辑执行时间可能超过锁的TTL，需要自动续期机制：

```go
package distlock

import (
	"context"
	"errors"
	"sync"
	"time"

	"github.com/go-redis/redis/v8"
)

type RedisLockWithWatchdog struct {
	client    *redis.Client
	key       string
	value     string
	ttl       time.Duration
	cancelFn  context.CancelFunc
	mu        sync.Mutex
	lost      chan struct{}
	lostOnce  sync.Once
}

func NewRedisLockWithWatchdog(client *redis.Client, key string, ttl time.Duration) *RedisLockWithWatchdog {
	if ttl < 3*time.Millisecond {
		panic("lock ttl must be at least 3ms")
	}
	return &RedisLockWithWatchdog{
		client: client,
		key:    key,
		value:  generateLockValue(),
		ttl:    ttl,
		lost:   make(chan struct{}),
	}
}

func (l *RedisLockWithWatchdog) TryLock(ctx context.Context) error {
	l.mu.Lock()
	if l.cancelFn != nil { // 同一个对象重复加锁会遗留旧 watchdog，必须显式禁止
		l.mu.Unlock()
		return errors.New("lock object already used; create a new lock per acquisition")
	}
	l.mu.Unlock()

	ok, err := l.client.SetNX(ctx, l.key, l.value, l.ttl).Result()
	if err != nil {
		return err
	}
	if !ok {
		return ErrLockFailed
	}

	renewCtx, cancel := context.WithCancel(context.Background())
	l.cancelFn = cancel
	l.mu.Unlock()

	go l.startWatchdog(renewCtx)

	return nil
}

func (l *RedisLockWithWatchdog) startWatchdog(ctx context.Context) {
	ticker := time.NewTicker(l.ttl / 3)
	defer ticker.Stop()

	for {
		select {
		case <-ctx.Done():
			return
		case <-ticker.C:
			if !l.renew(ctx) {
				l.lostOnce.Do(func() { close(l.lost) })
				return
			}
		}
	}
}

func (l *RedisLockWithWatchdog) Lost() <-chan struct{} {
	return l.lost
}

func (l *RedisLockWithWatchdog) renew(ctx context.Context) bool {
	script := `
	if redis.call("GET", KEYS[1]) == ARGV[1] then
		return redis.call("PEXPIRE", KEYS[1], ARGV[2])
	else
		return 0
	end
	`
	n, err := l.client.Eval(ctx, script,
		[]string{l.key},
		l.value,
		l.ttl.Milliseconds(),
	).Int64()
	return err == nil && n == 1
}

func (l *RedisLockWithWatchdog) Unlock(ctx context.Context) error {
	l.mu.Lock()
	defer l.mu.Unlock()

	if l.cancelFn != nil {
		l.cancelFn()
	}

	script := `
	if redis.call("GET", KEYS[1]) == ARGV[1] then
		return redis.call("DEL", KEYS[1])
	else
		return 0
	end
	`
	_, err := l.client.Eval(ctx, script, []string{l.key}, l.value).Result()
	return err
}
```

**Watchdog机制**：Redisson（Java）的默认实现是TTL=30s，每10s续期一次（TTL的1/3）。如果持有锁的进程崩溃，Watchdog停止续期，锁会在TTL后自动释放。

#### 2.3 Redlock算法

单节点Redis存在单点故障问题。Redis作者Antirez提出了Redlock算法，使用N个（通常5个）独立的Redis实例：

**算法步骤**：
1. 记录当前时间T1
2. 依次向5个Redis实例请求加锁，使用相同的key和随机value，设置较小的超时时间（远小于锁的TTL）
3. 至少要在 `N/2+1` 个独立实例上成功；通常 N=5 时需要 3 个
4. 如果总耗时（T2-T1）已不小于锁 TTL，则不能把这次获取视为成功
5. 加锁成功后，安全有效时间 = `TTL - (T2 - T1) - CLOCK_DRIFT`；不能把名义 TTL 全用来占用/执行临界区
6. 失败时对所有可能写入过 value 的实例执行“比较 value 后删除”；重试要加随机退避，避免多个客户端同步重试

这里的实例必须是故障域独立的 Redis masters，不是主从组。依赖异步复制的主从故障转移不满足互斥：旧主已向客户端确认 `SET` 但尚未复制到新主时崩溃，新主会让另一个客户端再次加锁。Redis 官方文档也列出时钟漂移、进程暂停、持久化/重启策略对安全性的影响。Redlock 只能降低风险，跨垃圾回收暂停的进程仍可能在锁过期后继续写共享资源，所以任何外部副作用都应由资源端 fencing token 或条件写保护。

**Redlock 的争议**：分布式系统专家 Martin Kleppmann 指出：
- 依赖系统时钟的准确性（时钟跳跃可能导致锁提前过期）
- 在网络分区或GC暂停期间可能违反互斥性
- 需要用 fencing token（递增令牌）让资源拒绝旧持有者的迟到写入。Antirez 的回应强调该方案在时钟假设下的安全性，双方分歧集中在“锁服务能在进程暂停/网络分区时保证什么”；截至 2026-12 官方文档仍建议实现 fencing token。

### 三、基于etcd的分布式锁

etcd基于Raft协议，提供强一致性保证，天然适合实现分布式锁。

```go
package distlock

import (
	"context"
	"fmt"
	"time"

	clientv3 "go.etcd.io/etcd/client/v3"
	"go.etcd.io/etcd/client/v3/concurrency"
)

type EtcdLock struct {
	client *clientv3.Client
	prefix string
}

func NewEtcdLock(endpoints []string, prefix string) (*EtcdLock, error) {
	cli, err := clientv3.New(clientv3.Config{
		Endpoints:   endpoints,
		DialTimeout: 5 * time.Second,
	})
	if err != nil {
		return nil, err
	}
	return &EtcdLock{client: cli, prefix: prefix}, nil
}

func (l *EtcdLock) Lock(acquireCtx context.Context, lockKey string, ttl time.Duration) (*concurrency.Mutex, func(), error) {
	if ttl < time.Second {
		return nil, nil, fmt.Errorf("etcd lease ttl must be at least 1s")
	}
	// acquireCtx 只控制排队获取；sessionCtx 覆盖整个持锁期。
	// 若把同一个短 acquireCtx 交给 NewSession，获取超时/请求取消会提前关闭租约，
	// 使已获得的锁在临界区内失效。
	sessionCtx, cancelSession := context.WithCancel(context.Background())
	session, err := concurrency.NewSession(l.client,
		concurrency.WithTTL(int(ttl/time.Second)),
		concurrency.WithContext(sessionCtx),
	)
	if err != nil {
		cancelSession()
		return nil, nil, fmt.Errorf("failed to create session: %w", err)
	}

	mutex := concurrency.NewMutex(session, l.prefix+lockKey)

	if err := mutex.Lock(acquireCtx); err != nil {
		_ = session.Close()
		cancelSession()
		return nil, nil, fmt.Errorf("failed to acquire lock: %w", err)
	}

	unlock := func() {
		unlockCtx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
		defer cancel()
		_ = mutex.Unlock(unlockCtx) // 调用方需要记录错误；网络分区时可能删不掉，仍靠租约到期释放
		_ = session.Close()
		cancelSession()
	}

	return mutex, unlock, nil
}
```

**etcd锁的工作原理**：

etcd的`concurrency.Mutex`基于租约（Lease）和前缀目录实现：

1. 创建一个带TTL的Session（底层是Lease）
2. 在指定前缀下创建一个有序的Key（如`/lock/order/xxx-0001`）
3. 查询前缀下所有Key，判断自己的Key是否是最小的
4. 如果是最小的，获取锁成功
5. 如果不是，监听前一个Key的删除事件，等待前一个Key被删除后重新判断
6. Session过期（Lease TTL到期）时，Key自动删除，锁自动释放

**etcd 锁的保证与边界**：
- Raft 保证多数派中的写入按 revision 线性化，key 的创建/删除有明确顺序；但租约 TTL 的到期由 leader 的计时与心跳决定。时钟跳变可能让租约提前或延后失效，因此它不是“完全没有时钟问题”。
- `concurrency.Mutex` 以 revision 排序排队；正常情况下先创建等待者先获得，前一个释放或会话过期后后继才可进入。会话必须由调用方持续保活；长 GC、网络分区或进程暂停会让 lease 过期，旧持有者恢复后仍可能继续执行外部副作用，资源侧 fencing 不能被省略。
- `Lock(acquireCtx)` 取消只取消排队/获取；持有期间的取消由 session context 或显式续约/解锁控制。上面的修正把两个生命周期分开，避免把获取超时误当成持锁 TTL。
- 会话自动续期是 keepalive，不是“进程一定活着”的证明，也不是无限租约；解锁超时导致删除未完成时，锁仍会在 TTL 后释放，资源操作必须幂等。

### 四、Redis vs etcd对比

| 维度 | Redis | etcd |
|------|-------|------|
| 一致性模型 | 单主写入串行化；主从异步复制，故障转移可能丢写 | 默认线性一致读写需多数派，Leader 切换短暂不可用 |
| 性能 | 单实例延迟低；吞吐取决于命令、批次、网络和持久化 | 取决于 Raft 往返、磁盘 fsync、节点数与请求大小 |
| 锁类型 | 非公平锁 | 公平锁 |
| 时钟依赖 | TTL 受 Redis 过期语义与系统时钟影响；Redlock 还要求各实例时钟速率接近 | Lease TTL/心跳依赖集群时钟与网络，但写入顺序由 Raft 决定 |
| 可重入 | 原语不自动提供；需按 owner 设计计数/续租 | `concurrency.Mutex` 不自动提供；需自建 owner/计数 |
| 运维复杂度 | 低 | 中 |
| 适用场景 | 高性能、持有者能在资源侧 fencing，或偶尔双持可接受 | 需要严格排队/线性一致的协调元数据；外部副作用仍需 fencing |

### 五、可重入锁的实现

Redis 锁原语和 etcd 的 `concurrency.Mutex` 都不自动提供可重入语义；Redisson 等产品在客户端/服务端提供了可重入实现。自行实现时必须把 owner token、重入计数、TTL 和续租作为一个原子状态。下面仅演示单进程内同一实例的重入计数：“可重入”指同一 owner 的同一把锁，不是“任意 goroutine 共享这个对象都算同一 owner”：

```go
package distlock

import (
	"context"
	"fmt"
	"sync"
	"time"

	"github.com/go-redis/redis/v8"
)

type ReentrantRedisLock struct {
	client   *redis.Client
	key      string
	value    string
	ttl      time.Duration
	count    int
	mu       sync.Mutex
	cancelFn context.CancelFunc
}

func NewReentrantRedisLock(client *redis.Client, key string, ttl time.Duration) *ReentrantRedisLock {
	return &ReentrantRedisLock{
		client: client,
		key:    key,
		value:  generateLockValue(),
		ttl:    ttl,
	}
}

func (l *ReentrantRedisLock) Lock(ctx context.Context) error {
	l.mu.Lock()
	defer l.mu.Unlock()

	if l.count > 0 {
		// 重入前先确认 Redis 里仍是自己的锁并续约；否则 TTL 已过期、
		// 别的持有者已接手时，本地计数会制造“仍然持锁”的错觉。
		ok, err := l.client.Eval(ctx, `
			if redis.call("GET", KEYS[1]) == ARGV[1] then
				return redis.call("PEXPIRE", KEYS[1], ARGV[2])
			end
			return 0
		`, []string{l.key}, l.value, l.ttl.Milliseconds()).Int64()
		if err != nil {
			return err
		}
		if ok != 1 {
			l.count = 0
			return ErrLockNotHeld
		}
		l.count++
		return nil
	}

	script := `
	if redis.call("GET", KEYS[1]) == ARGV[1] then
		redis.call("PEXPIRE", KEYS[1], ARGV[2])
		return 1
	end
	return redis.call("SET", KEYS[1], ARGV[1], "NX", "PX", ARGV[2]) and 1 or 0
	`

	ok, err := l.client.Eval(ctx, script,
		[]string{l.key},
		l.value,
		l.ttl.Milliseconds(),
	).Int64()
	if err != nil {
		return err
	}
	if ok == 0 {
		return ErrLockFailed
	}

	l.count = 1
	renewCtx, cancel := context.WithCancel(context.Background())
	l.cancelFn = cancel
	go l.startWatchdog(renewCtx)

	return nil
}

func (l *ReentrantRedisLock) Unlock(ctx context.Context) error {
	l.mu.Lock()
	defer l.mu.Unlock()

	if l.count <= 0 {
		return fmt.Errorf("lock not held")
	}

	l.count--

	if l.count > 0 {
		return nil
	}

	if l.cancelFn != nil {
		l.cancelFn()
	}

	script := `
	if redis.call("GET", KEYS[1]) == ARGV[1] then
		return redis.call("DEL", KEYS[1])
	else
		return 0
	end
	`
	_, err := l.client.Eval(ctx, script, []string{l.key}, l.value).Result()
	return err
}

func (l *ReentrantRedisLock) startWatchdog(ctx context.Context) {
	ticker := l.ttl / 3
	for {
		select {
		case <-ctx.Done():
			return
		case <-time.After(ticker):
			script := `
			if redis.call("GET", KEYS[1]) == ARGV[1] then
				return redis.call("PEXPIRE", KEYS[1], ARGV[2])
			else
				return 0
			end
			`
			n, err := l.client.Eval(ctx, script,
				[]string{l.key},
				l.value,
				l.ttl.Milliseconds(),
			).Int64()
			if err != nil {
				return
			}
			if n != 1 {
				l.mu.Lock()
				l.count = 0
				l.mu.Unlock()
				return
			}
		}
	}
}
```

### 六、Fencing Token方案

Martin Kleppmann 提出的 fencing token 不是让锁永不失效，而是在租约失效、旧持有者迟到写入时，由资源端提供最后一道单调性校验：

原示例用进程内 `counter++` 生成 token、用在进程内互斥的 `ProtectedResource` 校验，根本不是在保护共享资源：两个进程都会生成 token=1，两个进程的内存锁互不可见，数据库/storage 也看不到“已处理最大 token”。正确实现需要两部分：

1. **token 本身来自线性化、单调递增的发放者**：例如 etcd 锁成功创建/切换时的 revision、数据库序列、ZooKeeper zxid。客户端本地时间戳或 `time.Now()` 不满足跨进程单调。
2. **检查 token 与写资源是同一个原子操作**：token 存储在要被保护的数据旁，资源端在同一事务/条件写里比较并更新。仅把 token 传给一个无状态 API、API 内部再检查缓存不构成 fencing。

```go
type SQLResource struct{ db *sql.DB }

// token 必须由锁服务/数据库序列等线性化单调来源分配；同一个资源的 fence
// 与业务值必须在同一行、同一事务中条件更新，不能只在应用内存里比较。
func (r *SQLResource) Apply(ctx context.Context, id string, token int64, value string) (bool, error) {
	res, err := r.db.ExecContext(ctx, `
		UPDATE resources
		   SET value = $1, fence = $2
		 WHERE id = $3 AND fence < $2`,
		value, token, id)
	if err != nil {
		return false, err
	}
	n, err := res.RowsAffected()
	return n == 1, err
}
```

**原理**：旧持有者在 GC 暂停后恢复，携带较小的 token 来写；资源已经记录更大的 fence，所以条件更新 0 行并拒绝。若操作跨越多个资源，要在同一数据库事务中更新多个 fence 行，或者把共享外部系统本身设计成支持条件写；对象存储、消息队列等不一定能提供任意 `fence < token` 的条件语义，需要依据其原子条件能力单独构造。fencing 也不能让一个已经被暂停的进程“撤回”已经发出的网络请求，必须让迟到请求在资源端被拒绝或成为无效果的重复操作。

### 七、截至 2026-12 核对：锁服务只能发租约，资源端才决定谁还能写

**Redis 交付与故障。** Redis 官方推荐的基础获取方式是 `SET key token NX PX ttl`，值必须在所有请求间唯一；解锁比较 token，Redis 8.4+ 可用 `DELEX`，更早版本用 Lua 的 `GET`+`DEL`。官方明确说明：主从异步复制下，主节点已确认的锁写在故障转移后可能丢失，旧持有者和新持有者会同时进入临界区。`WAIT` 并不能把这种故障转移变成线性一致；若双持不可接受，要选多数派协调的 etcd/DB，或让所有实际资源写入受 fencing token 保护。示例中的 `Lost()` 只通知本进程，真正阻止迟到写入还需要资源端。

**Watchdog 与 GC。** 看门狗续租只应维持一个仍然有效、仍在积极工作的 owner。Go 的 STW、容器冻结/迁移、宿主机暂停都可能超过 TTL；恢复后进程先检查 `Lost()`/本地 deadline 再继续，不能把“退出 watchdog 循环但业务继续执行”当成安全。续租脚本必须比较 token 并返回是否仍持有；网络错误时不能无限重试后假定成功。TTL 不是越大越安全：更大的 TTL 降低误过期，却延长崩溃后的不可用窗口，也让时钟异常影响更大；应以操作 p99/p999、GC 预算、续租周期（例如 TTL/3）和最大可接受停顿测算，且对临界区设置业务 deadline。不要让锁无限续期来掩盖卡死的业务任务。

**etcd 不是“无时钟”的锁。** etcd 通过 Raft 在多数派内线性化 key 的创建/删除，Watch 也按 revision 有序；租约 TTL 由 leader 维护，依赖时钟推进与心跳，网络分区/暂停会使租约提前或延后到期。因此它减少了 Redis 异步复制丢写的风险，但不免除 fencing。`concurrency.Mutex` 不自动可重入；重入需要 owner token、计数和租约绑定，且要处理“锁过期后旧 owner 恢复”的计数错误。若使用 `concurrency.Session`，保持会话上下文覆盖整个持锁期；不要把获取锁的短超时 context 传给会话。

**Redlock 的正确适用条件。** 需要多个相互独立的 Redis masters（不是主从组），逐实例超时、并行获取、按 quorum 判断，并在有效期中扣除网络耗时与时钟漂移；失败后按 token 清理所有已尝试实例。它降低单实例故障风险，但对 GC 暂停、时钟跳变和客户端与 Redis 之间延迟的不确定性没有资源端 fencing 那样确定的安全保证。对“偶发双持可以接受”的任务可用单实例锁；对“双持会破坏余额/库存/唯一状态”的任务，先设计数据库条件更新、唯一约束、幂等键或单调版本号，再决定锁产品。

**可操作的检查表。**

1. 用 token 校验解锁失败/自己已失去锁的测试：A 超时过期，B 获取，A 解锁必须不影响 B；A 恢复后继续写资源必须被 fence 拒绝。
2. 注入 STW/暂停：在取得锁后暂停超过 TTL，恢复时确认进程不会发号或写资源；再测试续租 Eval 返回 0、网络超时、Redis 主从切换。
3. 用同一业务键并发 1000 次、每个操作耗时超过 TTL 的压测，核对数据库唯一约束/条件更新仍然无重复副作用；锁只是减少竞争，不代替幂等。
4. 监控获取等待、锁持有时间/历史分位、续租失败、锁丢失、因 fence 被拒的写入、租约数量与 TTL 余量；不要只记录“加锁成功”。

来源：[Distributed Locks with Redis](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/)、[Redis SET](https://redis.io/docs/latest/commands/set/)、[etcd API guarantees](https://etcd.io/docs/v3.6/learning/api_guarantees/)、[etcd concurrency package](https://pkg.go.dev/go.etcd.io/etcd/client/v3/concurrency#Mutex)、[How to do distributed locking (Kleppmann)](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)、[Is Redlock safe? (Antirez)](https://antirez.com/news/101)。

### 八、总结

分布式锁的选择取决于业务场景：

- **可容忍偶发双持的场景**：单实例 Redis 锁 + 唯一 token + 必要的续租/丢失通知；解锁后用 Lua/DELEX 校验，重要写入仍加幂等
- **需要多数派协调元数据的场景**：etcd 租约/排队锁；仍要处理会话过期与 fencing
- **正确性不能靠锁时刻的互斥来保证**：资源端采用条件写、唯一约束或 fencing token，锁只用来降低竞争与协调

**最佳实践**：
1. 原子获取用 `SET NX PX`；解锁用比较 token 的 Lua 或 Redis 8.4+ 的 `DELEX`，不要无条件 `DEL`
2. value 必须是每次获取唯一，不能使用固定值或客户端本地时间戳单独充当 owner
3. 续租只针对仍有效的 owner，并在失去锁时停止业务；不要把 Watchdog 当作防崩溃/防 GC 暂停的保证
4. 业务逻辑要幂等，资源写入要能拒绝旧 token；锁服务与资源端之间不存在跨系统原子性
5. 锁的粒度尽可能小、持有时间尽可能短；避免在持锁时做网络调用，使用独立 lock 对象防止误释放

## 相关阅读

- [缓存穿透、击穿与雪崩](/posts/reading/note/quesiton/cache-penetration-breakdown-avalanche/)
- [分布式 ID 生成方案如何设计](/posts/reading/note/quesiton/distributed-id-generation/)
- [数据库连接池如何设计与实现](/posts/reading/note/quesiton/database-connection-pool/)
