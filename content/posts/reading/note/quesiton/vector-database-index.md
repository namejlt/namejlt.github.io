---
title: "向量数据库索引算法如何选择与实现"
date: 2026-05-10T19:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["阅读/笔记/问题"]
tags: ["向量数据库", "索引", "golang"]
---

## 问题

在AI应用中，向量检索是核心能力。HNSW、IVF、PQ等向量索引算法各自的原理和适用场景是什么？如何根据数据规模、查询延迟、召回率要求选择合适的索引？如何用Go实现一个HNSW索引？

## 回答

向量数据库是 AI 应用的基础设施，索引算法直接影响检索性能、精度和成本。**截至 2026-12 核对**：没有对所有数据、过滤条件和更新负载都最优的索引；HNSW、IVF、PQ、DiskANN 等在不同维度、规模、内存、过滤选择性和延迟目标下取舍。任何“召回率 99%+”“O(log N)”都必须附参数、数据和测试条件，不能当默认保证。

### 一、向量检索的核心挑战

给定一个查询向量q，从N个向量中找到与q最相似的K个向量（KNN问题）。

**暴力搜索**：计算q与所有N个向量的距离，排序取TopK。时间复杂度O(N)，数据量大时不可接受。

**索引的目标**：在保证召回率的前提下，将搜索范围从N缩小到一个很小的子集。

### 二、主流索引算法

#### 2.1 HNSW（Hierarchical Navigable Small World）

当前最主流的向量索引算法，基于图结构。

**核心思想**：构建一个多层图，上层是稀疏的"高速公路"（长距离连接），下层是密集的局部连接。搜索时从顶层开始，逐层向下逼近目标。

```
Layer 2:    A ──────────────── Z
            |                  |
Layer 1:    A ──── D ──── M ── Z
            |   / | \    |  / |
Layer 0:    A-B-C-D-E-F-G-M-N-Z
```

**搜索过程**：
1. 从Layer 2的入口点开始，找到最近的节点
2. 跳到Layer 1，从该节点附近继续搜索
3. 跳到Layer 0，做精细搜索，返回TopK

**Go实现**：

```go
package vectorindex

import (
	"container/heap"
	"math"
	"math/rand"
	"sync"
)

type Vector = []float32

func cosineDistance(a, b Vector) float32 {
	if len(a) != len(b) || len(a) == 0 {
		panic("cosineDistance: empty vector or dimension mismatch")
	}
	var dot, normA, normB float32
	for i := range a {
		dot += a[i] * b[i]
		normA += a[i] * a[i]
		normB += b[i] * b[i]
	}
	if normA == 0 || normB == 0 {
		return 1.0
	}
	return 1.0 - dot/(float32(math.Sqrt(float64(normA)))*float32(math.Sqrt(float64(normB))))
}

type HNSWNode struct {
	ID     int
	Vector Vector
	Layers [][]int
}

type HNSW struct {
	mu         sync.RWMutex
	nodes      map[int]*HNSWNode
	M          int
	MMax0      int
	efConstruction int
	maxLevel   int
	entryPoint int
	levelMult  float64
	rng        *rand.Rand
}

func NewHNSW(M, efConstruction int) *HNSW {
	if M < 2 {
		panic("HNSW: M must be >= 2")
	}
	if efConstruction < 1 {
		panic("HNSW: efConstruction must be >= 1")
	}
	return &HNSW{
		nodes:      make(map[int]*HNSWNode),
		M:          M,
		MMax0:      M * 2,
		efConstruction: efConstruction,
		levelMult:  1.0 / math.Log(float64(M)),
		rng:        rand.New(rand.NewSource(42)),
	}
}

func (h *HNSW) randomLevel() int {
	level := 0
	for h.rng.Float64() < math.Exp(-float64(level)/h.levelMult) && level < 16 {
		level++
	}
	return level
}

func (h *HNSW) Insert(id int, vec Vector) {
	h.mu.Lock()
	defer h.mu.Unlock()

	if len(vec) == 0 {
		panic("HNSW: empty vector")
	}
	if _, exists := h.nodes[id]; exists {
		panic("HNSW: duplicate id; delete/reinsert or update in production API")
	}
	if len(h.nodes) > 0 {
		// entryPoint 默认值是 0，不能用它判断空图；长度才是判据。
		for _, existing := range h.nodes {
			if len(existing.Vector) != len(vec) {
				panic("HNSW: vector dimension mismatch")
			}
			break
		}
	}

	level := h.randomLevel()
	node := &HNSWNode{
		ID:     id,
		Vector: vec,
		Layers: make([][]int, level+1),
	}
	h.nodes[id] = node

	if len(h.nodes) == 1 {
		h.entryPoint = id
		h.maxLevel = level
		return
	}

	ep := h.entryPoint

	for l := h.maxLevel; l > level; l-- {
		ep = h.searchLayer(vec, ep, 1, l)[0].ID
	}

	for l := min(level, h.maxLevel); l >= 0; l-- {
		candidates := h.searchLayer(vec, ep, h.efConstruction, l)

		M := h.M
		if l == 0 {
			M = h.MMax0
		}

		neighbors := h.selectNeighbors(vec, candidates, M)

		node.Layers[l] = make([]int, 0, len(neighbors))
		for _, n := range neighbors {
			node.Layers[l] = append(node.Layers[l], n.ID)

			neighborNode := h.nodes[n.ID]
			if !containsID(neighborNode.Layers[l], id) {
				neighborNode.Layers[l] = append(neighborNode.Layers[l], id)
			}

			if len(neighborNode.Layers[l]) > M {
				neighborVec := neighborNode.Vector
				pruned := h.selectNeighbors(neighborVec, h.toCandidates(neighborVec, neighborNode.Layers[l]), M)
				neighborNode.Layers[l] = make([]int, 0, len(pruned))
				for _, p := range pruned {
					neighborNode.Layers[l] = append(neighborNode.Layers[l], p.ID)
				}
			}
		}

		if len(neighbors) > 0 {
			ep = neighbors[0].ID
		}
	}

	if level > h.maxLevel {
		h.maxLevel = level
		h.entryPoint = id
	}
}

type candidate struct {
	ID       int
	Distance float32
}

func (h *HNSW) searchLayer(query Vector, entryPoint int, ef int, layer int) []candidate {
	visited := make(map[int]bool)
	epNode := h.nodes[entryPoint]
	epDist := cosineDistance(query, epNode.Vector)

	candidates := &minHeap{}
	heap.Init(candidates)
	heap.Push(candidates, &candidate{ID: entryPoint, Distance: epDist})

	results := &maxHeap{}
	heap.Init(results)
	heap.Push(results, &candidate{ID: entryPoint, Distance: epDist})

	visited[entryPoint] = true

	for candidates.Len() > 0 {
		c := heap.Pop(candidates).(*candidate)
		furthest := (*results)[0]

		if c.Distance > furthest.Distance {
			break
		}

		node := h.nodes[c.ID]
		if layer >= len(node.Layers) {
			continue
		}

		for _, neighborID := range node.Layers[layer] {
			if visited[neighborID] {
				continue
			}
			visited[neighborID] = true

			neighborNode := h.nodes[neighborID]
			dist := cosineDistance(query, neighborNode.Vector)

			if results.Len() < ef || dist < (*results)[0].Distance {
				heap.Push(candidates, &candidate{ID: neighborID, Distance: dist})
				heap.Push(results, &candidate{ID: neighborID, Distance: dist})

				if results.Len() > ef {
					heap.Pop(results)
				}
			}
		}
	}

	var result []candidate
	for results.Len() > 0 {
		result = append(result, *heap.Pop(results).(*candidate))
	}
	// maxHeap 依次弹出的是距离从大到小；调用方需要最近的结果在前。
	for i, j := 0, len(result)-1; i < j; i, j = i+1, j-1 {
		result[i], result[j] = result[j], result[i]
	}
	return result
}

func (h *HNSW) selectNeighbors(query Vector, candidates []candidate, M int) []candidate {
	if len(candidates) <= M {
		return candidates
	}

	sorted := make([]candidate, len(candidates))
	copy(sorted, candidates)

	for i := 0; i < len(sorted)-1; i++ {
		for j := i + 1; j < len(sorted); j++ {
			if sorted[i].Distance > sorted[j].Distance {
				sorted[i], sorted[j] = sorted[j], sorted[i]
			}
		}
	}

	if M < len(sorted) {
		return sorted[:M]
	}
	return sorted
}

func (h *HNSW) toCandidates(query Vector, ids []int) []candidate {
	result := make([]candidate, 0, len(ids))
	for _, id := range ids {
		node, ok := h.nodes[id]
		if !ok {
			continue
		}
		// 原实现把 Distance 固定为 0，导致后续裁剪按相等距离任意取邻居。
		result = append(result, candidate{ID: id, Distance: cosineDistance(query, node.Vector)})
	}
	return result
}

func containsID(ids []int, target int) bool {
	for _, id := range ids {
		if id == target {
			return true
		}
	}
	return false
}

func (h *HNSW) Search(query Vector, K int, ef int) []candidate {
	h.mu.RLock()
	defer h.mu.RUnlock()

	if len(h.nodes) == 0 {
		return nil
	}

	ep := h.entryPoint

	for l := h.maxLevel; l > 0; l-- {
		results := h.searchLayer(query, ep, 1, l)
		if len(results) > 0 {
			ep = results[0].ID
		}
	}

	if ef < K {
		ef = K
	}

	results := h.searchLayer(query, ep, ef, 0)

	if len(results) > K {
		results = results[:K]
	}

	return results
}

type minHeap []*candidate

func (h minHeap) Len() int           { return len(h) }
func (h minHeap) Less(i, j int) bool { return h[i].Distance < h[j].Distance }
func (h minHeap) Swap(i, j int)      { h[i], h[j] = h[j], h[i] }
func (h *minHeap) Push(x interface{}) { *h = append(*h, x.(*candidate)) }
func (h *minHeap) Pop() interface{} {
	old := *h
	n := len(old)
	x := old[n-1]
	*h = old[:n-1]
	return x
}

type maxHeap []*candidate

func (h maxHeap) Len() int           { return len(h) }
func (h maxHeap) Less(i, j int) bool { return h[i].Distance > h[j].Distance }
func (h maxHeap) Swap(i, j int)      { h[i], h[j] = h[j], h[i] }
func (h *maxHeap) Push(x interface{}) { *h = append(*h, x.(*candidate)) }
func (h *maxHeap) Pop() interface{} {
	old := *h
	n := len(old)
	x := old[n-1]
	*h = old[:n-1]
	return x
}

func min(a, b int) int {
	if a < b {
		return a
	}
	return b
}
```

**这段 HNSW 修复了三个会直接降低效果的实现缺陷：**

1. `searchLayer` 用最大堆保存候选，弹出顺序是距离从远到近；原实现直接 `results[:K]` 会把“最远的 K 个”当最近邻。现在返回前按距离升序反转，上层入口和最终 TopK 都用最近点。
2. 邻接表裁剪时原 `toCandidates` 把所有候选距离设为 0，所谓“按距离选 M 个”实际是按 map/数组任意顺序选。现在以邻居向量为 query 重新计算真实距离。
3. 重复插入同一 ID 会覆盖节点但不更新计数/反向边，维度不一致或 `M<2` 会让 `Log(M)`/距离计算异常；现在入口直接 panic，生产 API 应改为返回错误并禁止静默覆盖。添加反向边前也做去重。

它仍是**教学/原型实现**，不是生产 HNSW：`selectNeighbors` 用的是“最近 M 个”的简单选择，而原论文的启发式邻居选择会通过相对距离判断多样性，必要时保留少量被裁剪连接；没有访问位图/标记数组复用、没有删除/tombstone、没有过滤搜索、没有持久化/压缩、没有跨层邻居修复，也没有处理并发写/读时 entryPoint 删除后失效。`cosineDistance` 用 float32 累加，高维时精度和速度需基准；生产可预先归一化并用点积，或使用 float64/稳定实现并测误差。重建/删除后应做召回率回归，不能只检查“能返回 K 条”。

#### 2.2 IVF（Inverted File Index）

将向量空间划分为多个聚类（Voronoi单元），搜索时只查询最近的几个聚类。

```
全部向量 → K-Means聚类 → 每个向量归属最近的聚类中心
查询时 → 计算q与所有聚类中心的距离 → 只搜索最近的nprobe个聚类
```

**成本与边界**：训练 K-Means（或分层粗量化）需要代表性样本和迭代时间，不是所有场景都比 HNSW 构建快；未压缩的 IVF_FLAT 仍保存完整向量，节省的主要是扫描量而非向量本身的内存。每个 query 先与 `nlist` 个中心算距离，再扫描最接近的 `nprobe` 个倒排列表，因此近似复杂度约为

`O(nlist × d + nprobe × (N / nlist) × d)`

其中各列表大小不均，实际还要加去重/过滤。`nprobe` 增大通常提高召回但也增加距离计算；`nprobe = nlist` 时（无 PQ、无过滤）退化为全量精确扫描。数据分布变化后中心会过时，需要定期重训/重建或使用支持在线更新的实现。

#### 2.3 PQ（Product Quantization）

将高维向量切分为多个子空间，每个子空间独立量化，大幅压缩存储。

```
128 维 FP32 向量 → 512 字节
切分为 8 个 16 维子空间；每个子空间训练 256 个码字
每个子向量 → 存最近的码字编号，M=8 时占 8 字节
512 字节 → 8 字节 = 64× 压缩（相对 FP32；相对 128 字节 INT8 是 16×）
```

**距离计算**：ADC（非对称距离）把 query 也切为 8 个子向量，预计算 query 子向量到每个码字的距离表，查询时对每个数据库向量的 8 个码字查表求和；对称距离则预计算码字之间的表。码本大小通常是 `子空间数 × 256 × 子维度` 个浮点数，需计入内存；查表仍是近似距离，不能把“不做大量浮点距离”说成完全无浮点运算。PQ 压缩会损失精度，常见用法是先多取候选（扩大 `nprobe`/K），再用原始向量或更高精度重排。

### 三、索引算法对比

| 算法 | 精确性/召回 | 查询与内存特征 | 构建/更新 | 更适用的起点 |
|------|--------------|----------------|-----------|--------------|
| Flat/暴力 | 精确（同距离定义下） | 每 query O(N·d)，存完整向量；延迟随 N 线性 | 无需训练，增量插入简单 | 小规模、低 QPS、需要黄金基线或精确重排 |
| HNSW | 近似，召回随 `M`、`efConstruction`、`efSearch` 变 | 图遍历通常比对全量快，内存含向量 + 邻接边（若存原始向量更高） | 构建/插入较重，删除常需 tombstone + 重建或专用实现 | 低延迟、数据可入内存、更新频率可接受 |
| IVF_FLAT | 近似，召回随 `nprobe` 增 | 只扫部分列表，仍存完整向量和 ID；构建训练 K-Means | 批量建库/重训友好，单条增量取决于实现 | 内存足够但想减少扫描；批量、可定期重建 |
| IVF_PQ | 近似，PQ 再引入量化误差 | 低内存、查表快；需要码本和重排 | 训练/调参更多，码本和列表需维护 | 超大规模、内存/带宽受限，能接受重排两阶段 |
| DiskANN/磁盘图类 | 近似，参数相关 | 图/部分向量放 SSD，RAM 较低；延迟受磁盘/缓存影响 | 构建与更新复杂，需压测 SSD 寿命/IOPS | 数据远超 RAM、可接受更高尾延迟 |

“HNSW 一定召回 99%+”“IVF+PQ 一定 95%+”“HNSW 适合百万到亿”都不是可移植的结论：维度、分布、查询难度、参数、删除/过滤和硬件都会改变结果。Milvus 等实现还提供标量量化、DiskANN 等组合；具体可选索引名、默认参数和支持的过滤/更新语义以所用版本文档为准，不能仅凭产品名推断性能。

### 四、按约束选型，而不是按数据量套表

1. **先定义目标。** 目标 recall@K 是相对精确 TopK 的多少？允许 p95 延迟、QPS、内存/磁盘上限、索引新鲜度、删除和租户过滤是什么？没有这些数，“最合适”没有意义。
2. **留精确基线。** 在小规模或抽样 query 上跑 Flat，记录真实最近邻与距离；近似索引的召回、排序质量都相对这个基线计算。距离函数（cosine、内积、L2）必须与 Embedding 训练和归一化一致；做内积时未归一化向量与 cosine 不等价。
3. **优先减少内存压力。** 能接受较低内存时先考虑 IVF 系列或 scalar/PQ 量化；内存足够且要求低延迟再看 HNSW。需要 SSD 容量但可接受尾延迟再看 DiskANN/磁盘图索引。PQ/量化往往配合重排，不要只看压缩率而忽略召回损失。
4. **把过滤单独压测。** 高选择性标签过滤、ACL 过滤可能让图遍历无路可走或让 IVF 某列表被滤空；有的系统支持过滤感知构建/搜索，有的先取 top-k 再后过滤导致召回骤降。验证“过滤条件命中很少但仍能返回足够结果”的边界，并警惕跨租户泄漏。
5. **把更新和删除纳入决策。** HNSW 图对删除/改向量不如追加友好，tombstone 积累会增加扫描和内存；IVF 需要定期重训；磁盘索引更新代价更高。数据频繁变更时，写入放大、重建时间、双索引切换和回滚比单一查询延迟更重要。
6. **用真实向量和真实查询调参。** `M`/`efConstruction`/`efSearch`、`nlist`/`nprobe`、PQ 子空间数/码字数和重排候选一起网格或贝叶斯搜索；先在验证集调，冻结后在独立测试查询上报告。合成高斯数据通常过于乐观。

### 五、可复现的评测与实现验证（截至 2026-12）

- **质量：** 对 N 个真实查询，将 ANN 返回的 K 个 ID 与精确 TopK 比较，报告 `Recall@K = |ANN_K ∩ exact_K| / K` 的均值和分位数；也可报与业务相关性标注的 nDCG/Recall。K 取实际送给重排/生成的数量，而不只报 K=10。查询难易、维度、过滤选择性和新增/删除后的状态都要分层。
- **性能：** 预热后测 query p50/p95/p99、QPS、构建耗时、峰值内存/磁盘、索引体积和更新吞吐；并发从 1 到目标值扫描，观察尾延迟而非只看平均。单线程延迟与系统吞吐是不同指标。
- **正确性小测试：** 用 2D/3D 可知答案的点集核对距离与 TopK 顺序；加入重复 ID、空向量、维度不一致、`efSearch < K`、删除后搜索、过滤后不足 K、全零向量等边界。对本篇 HNSW，核心断言是 `Search` 结果距离单调不降、返回 ID 属于已插入集合、重复 ID 被拒绝、`efSearch` 增大时召回不突然变差（统计上）。这些是单测，不替代真实数据基准。
- **单测/集成测试：** 随机小规模数据与暴力结果对照，验证归一化处理和距离函数；图/列表序列化后重建结果一致；并发读写不产生数据竞争；删除/更新后旧 ID 不再返回；租户受限数据不能通过过滤绕过。高维 float32 距离的误差可用 float64 参考值检查。
- **来源与工具：** [HNSW 论文](https://arxiv.org/abs/1603.09320)、[Product Quantization](https://arxiv.org/abs/1005.0073)、[FAISS 索引选择指南](https://github.com/facebookresearch/faiss/wiki/Guidelines-to-choose-an-index)、[Milvus 索引文档](https://milvus.io/docs/index.md)、[Qdrant 索引文档](https://qdrant.tech/documentation/manage-data/indexing/)。**截至 2026-12 核对**，具体索引参数/功能会随版本变化，以部署版本的官方文档为准。

### 六、总结

向量索引的选择是召回率、延迟、内存、磁盘、构建/更新成本和多租户过滤之间的多目标问题。HNSW 在“内存足够、追求低延迟”时很有竞争力，但不是所有规模的默认赢家；数据远超内存或需要高压缩时应系统评估 IVF、PQ、量化与磁盘索引，并保留精确基线和重排。

**常见系统（示例，不是性能排名）**：
- **Milvus**：支持 Flat、HNSW、IVF、DiskANN 及量化等多种索引/组合，按版本和部署模式核对。
- **FAISS**：库而非完整数据库，提供 Flat、IVF、PQ、HNSW 等可组合组件，适合自建检索内核；内存和持久化需自己管理。
- **Qdrant**：以 HNSW 及其变体为核心，支持过滤/量化，参数和功能以版本文档为准。
- **Weaviate、Pinecone 等**：提供的索引类型、托管限制、成本与过滤语义各不相同，选型需用同一批查询/数据做 POC。

### 相关阅读

- [Embedding 模型训练与评估](/posts/reading/note/quesiton/embedding-model-training/)
- [RAG 系统设计](/posts/reading/note/quesiton/rag-system-design/)
- [大模型推理服务优化](/posts/reading/note/quesiton/llm-inference-optimization/)
