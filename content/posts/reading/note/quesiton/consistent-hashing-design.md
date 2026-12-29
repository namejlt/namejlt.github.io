---
title: "一致性哈希算法如何设计与实现"
date: 2026-05-10T19:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["阅读/笔记/问题"]
tags: ["一致性哈希", "分布式", "golang"]
---

## 问题

在分布式缓存、分布式存储等场景中，当节点增减时如何最小化数据迁移？一致性哈希算法的原理是什么？虚拟节点如何解决数据倾斜问题？如何用Go实现一个生产级的一致性哈希？

## 回答

一致性哈希是分布式系统中解决数据分布和负载均衡的核心算法。设 key 总数为 K、节点数为 N，取模算法在节点数从 N 变成 N+1 时约有 N/(N+1) 的 key 被重新映射，即 O(K) 次迁移；理想的一致性哈希只迁移新节点按权重接管的约 K/(N+1) 个 key。它优化的是**映射变化量**，不负责复制、持久化或事务。

### 一、传统哈希取模的问题

**哈希取模**：`hash(key) % N`，N为节点数。

```
3个节点: hash(key) % 3 → 节点0, 节点1, 节点2
4个节点: hash(key) % 4 → 节点0, 节点1, 节点2, 节点3
```

**问题**：节点数从 3 变为 4 时，只有 `%3` 与 `%4` 同余的 key 还能留在原节点；对均匀分布的 key，约 1/4 不动、约 3/4 被重新映射。下面四个 key 都迁移并不构成证明，只是展示了可能发生的情况。

```
hash(key1) = 10 → 10%3=1(节点1) → 10%4=2(节点2)  迁移!
hash(key2) = 15 → 15%3=0(节点0) → 15%4=3(节点3)  迁移!
hash(key3) = 20 → 20%3=2(节点2) → 20%4=0(节点0)  迁移!
hash(key4) = 7  →  7%3=1(节点1) →  7%4=3(节点3)  迁移!
```

**结论**：从 N 个节点扩到 N+1 个时，约 `N/(N+1)` 的 key 会改变归属；N 越大越接近全部。是否需要迁移数据取决于缓存是否可重建、存储是否有副本/副本路由；不能一概说“不可接受”，但扩容会直接放大回源和再均衡成本。

### 二、一致性哈希的原理

一致性哈希把哈希函数的值域视为首尾相接的环。示例使用 32 位无符号哈希，所以范围是 `[0, 2^32-1]`；也可以用 64 位或按分片数取模，协议两端必须一致。

**核心步骤**：

1. **计算节点哈希**：将每个节点的标识（如IP:Port）映射到环上的位置
2. **计算Key哈希**：将每个Key映射到环上的位置
3. **顺时针查找**：Key沿环顺时针方向找到的第一个节点就是其归属节点

```
         0
        / \
   NodeA   NodeC
    |        |
  Key1     Key3
    |        |
   NodeB---Key2---2^32-1

Key1 → 顺时针 → NodeA
Key2 → 顺时针 → NodeB
Key3 → 顺时针 → NodeC
```

**节点增减的影响**：

- **增加节点 D**：D 接管其在环上的前驱节点与 D 之间的弧段（按顺时针定义，键落在该弧段时命中 D）；只有这一段 key 迁移，其他 key 不受影响。
- **删除节点 B**：原本落在 B 的 key 改由顺时针后继节点接管；其他节点上的 key 不受影响。

**数据迁移量**：对无权重、均匀打点的理想环，增加或删除一个节点平均迁移约 `K/(N+1)` 或 `K/N` 的 key；具体数量取决于节点在环上的弧长，是一门随机变量而不是硬保证。虚拟节点也不能把单条超热 key 拆到多个节点。

### 三、数据倾斜问题与虚拟节点

**问题**：当节点数较少时，Key在环上的分布可能极不均匀。例如3个节点，可能80%的Key都落在NodeA上。

**解决方案——虚拟节点**：为每个物理节点创建多个虚拟节点，用稳定哈希映射到环上。

```
物理节点: NodeA, NodeB, NodeC
虚拟节点: NodeA#1, NodeA#2, ..., NodeA#100
          NodeB#1, NodeB#2, ..., NodeB#100
          NodeC#1, NodeC#2, ..., NodeC#100
```

虚拟节点越多，随机落点导致的相对负载方差越小，但环内存、构建排序和变更重算成本越高。“每节点 100~200 个”是常见起点，不是协议常数；应根据节点数、hash 质量、权重差异和实测最大/平均负载比选择。

**权重支持**：性能更强的节点可以分配更多虚拟节点，从而承担更多负载。

### 四、Go语言实现

#### 4.1 基础一致性哈希

下面两个示例用于解释映射，不应原样作为生产实现：`hashMap[hash]` 不能保存同一哈希位置上的多个虚拟节点，`uint32` 碰撞时会覆盖；同一个物理节点重复 `Add` 也会重复打点。生产实现应保存 `(hash, node)` 数组、按 `(hash, node)` 排序并在删除时按节点过滤。其他要求见第七节。

```go
package consistenthash

import (
	"hash/crc32"
	"sort"
	"strconv"
	"sync"
)

type Map struct {
	mu       sync.RWMutex
	hash     func(data []byte) uint32
	replicas int
	keys     []int
	hashMap  map[int]string
}

func New(replicas int, fn func(data []byte) uint32) *Map {
	m := &Map{
		replicas: replicas,
		hash:     fn,
		hashMap:  make(map[int]string),
	}
	if m.hash == nil {
		m.hash = crc32.ChecksumIEEE
	}
	return m
}

func (m *Map) Add(nodes ...string) {
	m.mu.Lock()
	defer m.mu.Unlock()

	for _, node := range nodes {
		for i := 0; i < m.replicas; i++ {
			hash := int(m.hash([]byte(strconv.Itoa(i) + node)))
			m.keys = append(m.keys, hash)
			m.hashMap[hash] = node
		}
	}
	sort.Ints(m.keys)
}

func (m *Map) Get(key string) string {
	m.mu.RLock()
	defer m.mu.RUnlock()

	if len(m.keys) == 0 {
		return ""
	}

	hash := int(m.hash([]byte(key)))

	idx := sort.Search(len(m.keys), func(i int) bool {
		return m.keys[i] >= hash
	})

	if idx == len(m.keys) {
		idx = 0
	}

	return m.hashMap[m.keys[idx]]
}

func (m *Map) Remove(node string) {
	m.mu.Lock()
	defer m.mu.Unlock()

	for i := 0; i < m.replicas; i++ {
		hash := int(m.hash([]byte(strconv.Itoa(i) + node)))
		delete(m.hashMap, hash)

		idx := sort.SearchInts(m.keys, hash)
		if idx < len(m.keys) && m.keys[idx] == hash {
			m.keys = append(m.keys[:idx], m.keys[idx+1:]...)
		}
	}
}
```

#### 4.2 带权重的一致性哈希

```go
package consistenthash

import (
	"hash/crc32"
	"sort"
	"strconv"
	"sync"
)

type WeightedNode struct {
	Name   string
	Weight int
}

type WeightedMap struct {
	mu       sync.RWMutex
	hash     func(data []byte) uint32
	keys     []int
	hashMap  map[int]string
	nodes    map[string]int
}

func NewWeighted(fn func(data []byte) uint32) *WeightedMap {
	m := &WeightedMap{
		hash:    fn,
		hashMap: make(map[int]string),
		nodes:   make(map[string]int),
	}
	if m.hash == nil {
		m.hash = crc32.ChecksumIEEE
	}
	return m
}

func (m *WeightedMap) Add(node WeightedNode) {
	m.mu.Lock()
	defer m.mu.Unlock()

	if existing, ok := m.nodes[node.Name]; ok {
		m.removeReplicas(node.Name, existing)
	}

	m.nodes[node.Name] = node.Weight
	replicas := node.Weight * 100

	for i := 0; i < replicas; i++ {
		hash := int(m.hash([]byte(strconv.Itoa(i) + node.Name)))
		m.keys = append(m.keys, hash)
		m.hashMap[hash] = node.Name
	}
	sort.Ints(m.keys)
}

func (m *WeightedMap) removeReplicas(name string, weight int) {
	replicas := weight * 100
	for i := 0; i < replicas; i++ {
		hash := int(m.hash([]byte(strconv.Itoa(i) + name)))
		delete(m.hashMap, hash)

		idx := sort.SearchInts(m.keys, hash)
		if idx < len(m.keys) && m.keys[idx] == hash {
			m.keys = append(m.keys[:idx], m.keys[idx+1:]...)
		}
	}
}

func (m *WeightedMap) Remove(name string) {
	m.mu.Lock()
	defer m.mu.Unlock()

	if weight, ok := m.nodes[name]; ok {
		m.removeReplicas(name, weight)
		delete(m.nodes, name)
	}
}

func (m *WeightedMap) Get(key string) string {
	m.mu.RLock()
	defer m.mu.RUnlock()

	if len(m.keys) == 0 {
		return ""
	}

	hash := int(m.hash([]byte(key)))
	idx := sort.Search(len(m.keys), func(i int) bool {
		return m.keys[i] >= hash
	})

	if idx == len(m.keys) {
		idx = 0
	}

	return m.hashMap[m.keys[idx]]
}
```

#### 4.3 Jump Consistent Hash

Google发表的Jump Consistent Hash算法，无需虚拟节点，零内存占用，分布均匀：

```go
package consistenthash

func JumpHash(key uint64, numBuckets int) int {
	var b int64 = -1
	var j int64

	for j < int64(numBuckets) {
		b = j
		key = key*2862933555777941757 + 1
		j = int64(float64(b+1) * (float64(int64(1)<<31) / float64((key>>33)+1)))
	}

	return int(b)
}
```

**Jump Hash的特点**：
- **常数额外内存**：不需要保存环或映射表，每个节点只在被调用时计算桶编号
- **分布较均匀**：Lamping 与 Veach 的算法保证桶编号在区间内的均匀性，开销不随桶数增长；并不消除 key 热度倾斜
- **桶编号必须从 0 连续到 n-1**：增加尾部桶时每个 key 最多迁移一次，扩展前 n 个桶的映射不变；任意删除中间节点、任意命名节点不属于原始 API 的能力
- **无法按节点属性加权**：只能把多个连续桶解释为同一物理节点的权重，改变权重会改变编号方案，需要评估迁移

### 五、Maglev一致性哈希

Google Maglev 负载均衡器使用的一致性哈希变体，以置换查找表实现 O(1) 查找。表大小 M 应取大于节点数的质数，节点名必须唯一；`offsets` 与 `skips` 必须来自两个独立、稳定的哈希。下面是有参数的示意实现，不适用于每秒数千万条流量的热更新：

```go
package consistenthash

import (
	"errors"
	"hash/fnv"
)

type Maglev struct {
	lookupTable []int
	tableSize   int
	nodes       []string
}

func NewMaglev(nodes []string, tableSize int) (*Maglev, error) {
	if len(nodes) == 0 || tableSize <= len(nodes) || !isPrime(tableSize) {
		return nil, errors.New("maglev requires at least one node and a prime tableSize greater than len(nodes)")
	}
	seen := make(map[string]struct{}, len(nodes))
	for _, node := range nodes {
		if _, ok := seen[node]; ok {
			return nil, errors.New("duplicate node")
		}
		seen[node] = struct{}{}
	}
	m := &Maglev{
		tableSize: tableSize,
		nodes:     nodes,
	}
	m.populate()
	return m, nil
}

func isPrime(n int) bool {
	if n < 2 {
		return false
	}
	for d := 2; d*d <= n; d++ {
		if n%d == 0 {
			return false
		}
	}
	return true
}

func (m *Maglev) populate() {
	n := len(m.nodes)
	m.lookupTable = make([]int, m.tableSize)
	for i := range m.lookupTable {
		m.lookupTable[i] = -1
	}

	offsets := make([]int, n)
	skips := make([]int, n)

	for i, node := range m.nodes {
		h1, h2 := hashNode(node)
		offsets[i] = int(h1 % uint32(m.tableSize))
		skips[i] = int(h2%uint32(m.tableSize-1) + 1)
	}

	filled := 0
	next := make([]int, n)

	for filled < m.tableSize {
		for i := 0; i < n; i++ {
			candidate := (offsets[i] + next[i]*skips[i]) % m.tableSize

			for m.lookupTable[candidate] != -1 {
				next[i]++
				candidate = (offsets[i] + next[i]*skips[i]) % m.tableSize
			}

			m.lookupTable[candidate] = i
			next[i]++
			filled++

			if filled >= m.tableSize {
				break
			}
		}
	}
}

func (m *Maglev) Get(key string) string {
	h := fnv.New32a()
	h.Write([]byte(key))
	idx := h.Sum32() % uint32(m.tableSize)
	return m.nodes[m.lookupTable[idx]]
}

func hashNode(node string) (uint32, uint32) {
	h1 := fnv.New32a()
	h1.Write([]byte(node))
	h2 := fnv.New32a()
	h2.Write([]byte("salt" + node))
	return h1.Sum32(), h2.Sum32()
}
```

### 六、算法对比

| 算法 | 查找复杂度 | 内存占用 | 分布均匀性 | 支持删除 | 支持权重 |
|------|-----------|---------|-----------|---------|---------|
| 哈希取模 | O(1) | O(1) | 好 | 节点变化时大面积重映射 | 否 |
| 一致性哈希+虚拟节点 | O(logN) | O(N*V) | 较好 | 是 | 是 |
| Jump Hash | O(logN) | O(1) 额外状态 | 良好 | 仅支持尾部扩桶 | 仅通过连续桶模拟 |
| Maglev | O(1) | O(M) | 好 | 重建表 | 否 |

### 七、截至 2026-12 核对：映射正确不等于数据正确

**先定义“最小迁移”。** 一致性哈希只保证在节点集合变化、虚拟节点位置固定的前提下，未被新/删节点接管的 key 不改变归属；一旦修改哈希函数、加盐、虚拟节点数量或权重表，就会人为造成一次全量重映射。哈希种子、节点命名、无符号宽度、排序/碰撞规则必须在所有客户端和服务端保持同一版本。`maphash` 这类进程随机种子不能用于需要跨进程共享的 placement；对不可信 key 使用固定且公开的哈希还要考虑碰撞攻击，可用带服务端秘密的 keyed hash，代价是更换秘密需要全量再映射。

**虚拟节点与权重。** 每个物理节点有 `V_i` 个虚拟节点，其期望负载份额为 `V_i / ΣV_j`；可把性能权重乘以基准副本数。随机打点存在抽样误差，不能保证每台机器恰好同负载。增加虚拟节点降低由点位置造成的方差，但键访问热度分布仍可能让一个节点过载；这属于 key 热度问题，应配合本地缓存、请求限流、复制读、key 拆分或显式热点迁移，不应归咎于环不够均匀。负载上限不可超过单节点容量的场景可考虑带负载上限的一致性哈希（bounded-load consistent hashing），在候选节点过载时继续沿环寻找；代价是均匀性/最坏负载保证和请求延迟之间重新权衡，且不能替代应用层限流。

**Maglev 的工程前提。** 原始 Maglev 面向连接级负载均衡：用五元组生成流标识，查表一次，按流而非按请求保持后端；节点变化时重新生成置换表，存活连接通常会断开或重连。它用 O(M) 的表内存换取 O(1) 查找，表大小和最大节点数在部署时确定；新节点加入后，若保持原有节点置换的相对顺序，受影响的查找表项比例近似等于新节点份额。删除节点或改变节点列表顺序会影响后续置换，需自己保证列表顺序稳定并做逐个 flow 影响评估。示例中的 FNV 双哈希只够演示：生产要验证两个哈希的独立性、分布与雪崩性，不能因为“用了哈希”就认为均匀。

**Jump Hash 不是“任意节点”算法。** 它接收 `key` 和桶数，返回 `[0, n)` 的桶号；规范场景是桶数只增不减、从 0 连续编号。删除节点时可以把最大编号桶搬走缩小 n，但这会改变被删除桶与后续桶的映射，不能把它宣传成“不支持删除所以不适合生产”。若物理节点需要名称/权重，必须在上层维护“桶号到实体”的映射，并接受桶与实体重新绑定带来的迁移。它的桶号由输出决定，无法像环一样直接指定某个 key 去某个实例。

**容量估算。** 若有 N=100 个节点、每节点 V=200 个虚拟节点，环上有 20,000 个点；查找是一次二分，约 `log2(20000) ≈ 15` 次比较。每个点除 4/8 字节哈希外还要保存节点标识；Go 字符串共享底层数据时开销较小，但节点名很长或每点独立分配字符串时内存会显著增加。环重建是 `O(NV log(NV))`，每次扩缩容都可能触发；N=1000、V=200 时就是 20 万点，应把 ring 版本化并异步构建后原子切换，避免在请求热路径持锁重建。估算数据迁移量还要乘以平均对象大小、副本数、副本写放大和恢复带宽，不能只看 key 个数。

**验证方法。**

1. 构造 10 万至 100 万个合成 key（包含生成器、地址、租户前缀和对抗性输入），测量每个物理节点份额、最大/最小负载比、p99 查询比对次数，以及键倾斜（Zipf）下的热点分布；权重变更时按理论份额核对。
2. 记录旧 ring 映射，增加一个节点后逐 key 比对：未落进新节点弧段的 key 必须保持原归属；删除节点后同理。验证不同客户端/语言实现得到相同结果，碰撞位置也有确定性 tie-break。
3. 执行扩容时的缓存验证：新节点冷启动时命中率下降和回源 QPS 是多少，是否超过数据库预算；真实迁移需要双读/双写、TTL 预热、升级路由和回滚开关，不能只换一张 ring。
4. 对 Redis Cluster 方案，另测 slot 迁移期间 `MOVED`/`ASK` 重定向、多 key 命令、连接重连与副本切换；不要拿单机环测结果直接替代集群的可用性验证。

来源：[Karger et al., Consistent Hashing and Random Trees (STOC 1997)](https://doi.org/10.1145/258533.258550)、[Lamping & Veach, A Fast, Minimal Memory, Consistent Hash Algorithm](https://arxiv.org/abs/1406.2294)、[Maglev: A Fast and Reliable Software Network Load Balancer (NSDI'16)](https://www.usenix.org/conference/nsdi16/technical-sessions/presentation/eisenbud)、[Redis Cluster specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)。

### 八、实际应用场景

1. **分布式缓存**：Memcached 客户端（如 ketama）；Redis Cluster 实际使用固定 slot 而非直接套用环形一致性哈希
2. **分布式存储**：Ceph的CRUSH算法、Dynamo的数据分区
3. **负载均衡**：第三方 Nginx consistent-hash 模块（不属于 Nginx 核心模块）、Maglev
4. **分布式数据库**：Vitess的keyspace分片、TiKV的Region分布

**Redis Cluster 的特殊方案**：Redis Cluster 使用 16384 个 hash slot，键到 slot 的映射是 `CRC16(key) mod 16384`，支持用 `{hash-tag}` 把需要一起操作的部分键固定到同一 slot。每个 master 负责一部分 slot；增减或重均衡以 slot 为单位，客户端根据 `MOVED`/`ASK` 重定向更新路由。它比“任意算法各自哈希取模”更容易运维，但迁移期间相关多键操作可能暂不可用，且复制仍是异步的、故障转移有已确认写入丢失的窗口（Redis Cluster 规范明确说明）。因此 slot 方案不等于强一致，也不自动解决再均衡和热 key 问题。

### 九、总结

一致性哈希解决了分布式系统中节点增减时的数据迁移问题，是分布式缓存和存储的基石算法。

**选型建议**：
- **通用场景**：一致性哈希 + 虚拟节点（100~200个/物理节点），实现简单，效果良好
- **内存敏感**：Jump Consistent Hash，零内存，分布极均匀，但不支持删除
- **高性能查找**：Maglev，O(1)查找，适合负载均衡器
- **生产级需求**：参考Redis Cluster的Hash Slot方案，更可控更可运维

**关键注意事项**：
1. 哈希函数的选择影响分布均匀性，推荐使用MurmurHash3或xxHash
2. 虚拟节点数量需要根据实际节点数调整，节点越多虚拟节点可以越少
3. 节点增减时需要考虑数据迁移的平滑性，避免瞬间大量迁移

## 相关阅读

- [数据库读写分离与分库分表](/posts/reading/note/quesiton/read-write-split-sharding/)
- [服务注册与发现机制](/posts/reading/note/quesiton/service-registry-discovery/)
- [缓存穿透、击穿与雪崩](/posts/reading/note/quesiton/cache-penetration-breakdown-avalanche/)
