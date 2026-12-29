---
title: "大模型推理服务如何优化延迟与吞吐"
date: 2026-05-10T19:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["阅读/笔记/问题"]
tags: ["大模型", "推理优化", "golang"]
---

## 问题

大模型推理的延迟和吞吐是AI应用落地的关键瓶颈。KV Cache、Continuous Batching、Speculative Decoding等优化技术的原理是什么？如何设计一个高吞吐低延迟的推理服务架构？

## 回答

自回归推理的瓶颈随阶段和 batch 大小变化：**prefill**（处理提示词）通常是计算受限，**decode**（逐 token 生成）在 batch 较小时常受权重与 KV Cache 的显存带宽限制，batch 增大后又可能转为计算受限。因此优化的核心是“减少重复计算、等待和显存浪费”，并在目标负载上测量，而不是假定永远只在省带宽。**截至 2026-12 核对**：以下仍以 decoder-only Transformer 的 KV Cache、连续批处理与投机解码为主，具体引擎支持和性能取决于模型结构、GPU、精度和调度配置。

### 一、推理性能瓶颈分析

**自回归生成的本质**：每生成一个Token，都需要读取全部模型参数和KV Cache，但只做一次矩阵乘法。计算利用率极低。

```
生成1个Token的过程：
1. 读取模型参数（数十GB） → 内存带宽瓶颈
2. 读取KV Cache（数GB）   → 内存带宽瓶颈
3. 计算一次前向传播       → 计算量小
4. 生成1个Token           → 输出
```

**关键指标**（必须固定测量口径）：
- **TTFT（Time To First Token）**：从请求到达到首 token 返回，受排队、prefill、调度影响。
- **TPOT（Time Per Output Token）**：通常按首 token 之后的输出 token 平均间隔计算；与 **ITL**（相邻 token 间隔）分布一起看，不能把 TTFT 混入 TPOT。
- **吞吐量**：每秒输入/输出 token、每秒完成请求数；还要看**有效吞吐**（满足延迟约束的请求率/成功请求率）。
- **资源与稳定性**：GPU 利用率、KV Cache 占用、等待队列、抢占/重算率、OOM、错误率。低平均延迟可能隐藏长尾和优先级反转。

### 二、KV Cache优化

KV Cache是推理优化的基础，缓存Attention的Key和Value矩阵，避免重复计算。

```go
package inference

import (
	"sync"
	"time"
)

type KVCache struct {
	mu      sync.Mutex
	slots   map[int64]*CacheSlot
	maxSize int
	current int
	lru     *LRUQueue
}

type CacheSlot struct {
	ID       int64
	SeqLen   int
	KeyCache []float32
	ValCache []float32
	LastUsed int64
}

func NewKVCache(maxSize int) *KVCache {
	return &KVCache{
		slots:   make(map[int64]*CacheSlot),
		maxSize: maxSize,
		lru:     NewLRUQueue(),
	}
}

func (c *KVCache) Get(id int64) (*CacheSlot, bool) {
	c.mu.Lock()
	defer c.mu.Unlock()

	slot, ok := c.slots[id]
	if ok {
		slot.LastUsed = currentTime()
		c.lru.Touch(id)
	}
	return slot, ok
}

func (c *KVCache) Put(id int64, slot *CacheSlot) error {
	c.mu.Lock()
	defer c.mu.Unlock()

	if _, ok := c.slots[id]; ok {
		slot.LastUsed = currentTime()
		c.slots[id] = slot
		c.lru.Touch(id)
		return nil
	}

	if c.current >= c.maxSize {
		evicted := c.lru.Evict()
		if evicted >= 0 {
			delete(c.slots, evicted)
			c.current--
		}
	}

	c.slots[id] = slot
	c.lru.Add(id)
	c.current++
	return nil
}

func (c *KVCache) Delete(id int64) {
	c.mu.Lock()
	defer c.mu.Unlock()

	if _, ok := c.slots[id]; !ok {
		return
	}
	delete(c.slots, id)
	c.lru.Remove(id)
	c.current--
}

type LRUQueue struct {
	head *lruNode
	tail *lruNode
}

type lruNode struct {
	id   int64
	prev *lruNode
	next *lruNode
}

func NewLRUQueue() *LRUQueue {
	return &LRUQueue{}
}

func (q *LRUQueue) Add(id int64) {
	node := &lruNode{id: id}
	if q.head == nil {
		q.head = node
		q.tail = node
	} else {
		node.next = q.head
		q.head.prev = node
		q.head = node
	}
}

func (q *LRUQueue) Touch(id int64) {
	if q.head == nil || q.head.id == id {
		return
	}
	node := q.head
	for node != nil && node.id != id {
		node = node.next
	}
	if node == nil {
		return
	}
	q.detach(node)
	node.prev = nil
	node.next = q.head
	if q.head != nil {
		q.head.prev = node
	}
	q.head = node
}

func (q *LRUQueue) Remove(id int64) {
	node := q.head
	for node != nil && node.id != id {
		node = node.next
	}
	if node != nil {
		q.detach(node)
	}
}

func (q *LRUQueue) detach(node *lruNode) {
	if node.prev != nil {
		node.prev.next = node.next
	} else {
		q.head = node.next
	}
	if node.next != nil {
		node.next.prev = node.prev
	} else {
		q.tail = node.prev
	}
	node.prev, node.next = nil, nil
}

func (q *LRUQueue) Evict() int64 {
	if q.tail == nil {
		return -1
	}
	id := q.tail.id
	if q.tail.prev != nil {
		q.tail.prev.next = nil
		q.tail = q.tail.prev
	} else {
		q.head = nil
		q.tail = nil
	}
	return id
}

func currentTime() int64 { return time.Now().UnixNano() }
```

上面是“按条数”的 LRU 教学实现，已补上 `Touch`/`Remove` 和重复插入计数；它不是生产 KV Cache。真实引擎按 token/block/字节预算和请求优先级分配，正在生成、被共享前缀引用或等待解码的块不能被普通 LRU 淘汰，否则会触发重算或错误；并发更新还要避免在持有锁时做 GPU/拷贝等慢操作。嵌入、长上下文或 GQA/MQA 模型的内存模型不同，应按实际配置核算。

**KV Cache的内存计算**：

```
KV Cache 字节数 = 2 × num_layers × num_kv_heads × head_dim
                  × seq_len × batch_size × bytes_per_element

（若按 token 数计，最后一个 batch_size 换成总 token 数；
 GQA/MQA 时 num_kv_heads 小于注意力 query 头数。）

示例（MHA，32 层、32 个 KV 头、head_dim=128，seq_len=2048、batch=32、FP16）:
= 2 × 32 × 32 × 128 × 2048 × 32 × 2 bytes
= 34,359,738,368 bytes = 32 GiB
```

注意十进制 GB 与二进制 GiB 的差异；上面的 32 GiB 是 34.36 GB。KV Cache 只是峰值显存的一部分，还要加权重、激活、工作区和调度开销。GQA/MQA 通过减少 KV 头数降低缓存；量化 KV 也能压缩，但会影响精度和某些内核的支持。

**PagedAttention**：把每条序列的 KV Cache 分成固定大小的逻辑块，通过块表映射到非连续的物理显存，按需分配并可共享相同前缀。它显著降低预留浪费和外部碎片，但不能消除所有权重、激活和全部碎片；跨请求共享还要有前缀缓存与生命周期管理。参考 [vLLM 设计文档](https://docs.vllm.ai/en/latest/design/paged_attention/) 和 [PagedAttention 论文](https://arxiv.org/abs/2309.06180)。

### 三、Continuous Batching

传统Static Batching等待所有序列完成后才处理下一批，造成大量计算浪费。Continuous Batching在每个迭代步动态调度，完成的序列立即替换为新序列。

```go
package inference

import (
	"container/heap"
	"context"
	"sync"
	"time"
)

type Request struct {
	ID       int64
	Prompt   []int
	MaxTokens int
	Stream   chan Token
	Done     chan struct{}
}

type Token struct {
	ID    int
	Text  string
	Final bool
}

type Scheduler struct {
	mu          sync.Mutex
	waiting     []*Request
	running     []*Request
	maxBatchSize int
	maxTokens   int
}

func NewScheduler(maxBatchSize, maxTokens int) *Scheduler {
	return &Scheduler{
		maxBatchSize: maxBatchSize,
		maxTokens:    maxTokens,
	}
}

func (s *Scheduler) Submit(req *Request) {
	s.mu.Lock()
	s.waiting = append(s.waiting, req)
	s.mu.Unlock()
}

func (s *Scheduler) Run(ctx context.Context, engine InferenceEngine) {
	ticker := time.NewTicker(10 * time.Millisecond)
	defer ticker.Stop()

	for {
		select {
		case <-ctx.Done():
			return
		case <-ticker.C:
			s.schedule()
			s.step(engine)
		}
	}
}

func (s *Scheduler) schedule() {
	s.mu.Lock()
	defer s.mu.Unlock()

	for len(s.running) < s.maxBatchSize && len(s.waiting) > 0 {
		req := s.waiting[0]
		s.waiting = s.waiting[1:]
		s.running = append(s.running, req)
	}
}

func (s *Scheduler) step(engine InferenceEngine) {
	s.mu.Lock()
	defer s.mu.Unlock()

	if len(s.running) == 0 {
		return
	}

	tokens := engine.BatchDecode(s.running)

	var stillRunning []*Request
	for i, req := range s.running {
		token := tokens[i]
		req.Stream <- token

		if token.Final {
			close(req.Stream)
			close(req.Done)
		} else {
			stillRunning = append(stillRunning, req)
		}
	}

	s.running = stillRunning
}

type InferenceEngine interface {
	BatchDecode(requests []*Request) []Token
}
```

**Continuous Batching vs Static Batching**：

```

上面的 Go 调度器只演示“每一步重新组成运行批次”的思想，离生产实现还差：prefill 与 decode 的 token 预算/算力预算、max_tokens 截止、取消与超时、优先级和公平性、KV 块分配/释放、抢占后的重算、背压，以及不能在持锁时向慢消费者写 channel（原示例的 `req.Stream <- token` 可能阻塞整个调度循环）。10ms ticker 也不是必需的；真实引擎在每次迭代后调度，避免让解码等固定定时器。`Request.MaxTokens` 在原代码里从未被检查，不能当作已实现。不要把此类骨架直接用于无界并发服务。
Static Batching:
  Seq1: [prefill][decode][decode][decode][idle][idle]
  Seq2: [prefill][decode][decode][decode][decode][decode]
  Seq3: [prefill][decode][decode][idle][idle][idle]
  → 短序列完成后空等长序列

Continuous Batching:
  Seq1: [prefill][decode][decode][decode]✓
  Seq2: [prefill][decode][decode][decode][decode][decode]
  Seq3: [prefill][decode][decode]✓
  Seq4:                [prefill][decode][decode]✓
  → 完成的序列立即被新序列替换
```

### 四、Speculative Decoding

用小模型"猜测"多个Token，大模型并行验证，正确则一次接受多个Token。

```go
type SpeculativeDecoder struct {
	draftModel  InferenceEngine
	targetModel InferenceEngine
	specLength  int
}

func NewSpeculativeDecoder(draft, target InferenceEngine, specLength int) *SpeculativeDecoder {
	return &SpeculativeDecoder{
		draftModel:  draft,
		targetModel: target,
		specLength:  specLength,
	}
}

func (d *SpeculativeDecoder) Generate(ctx context.Context, prompt []int, maxTokens int) []Token {
	var result []Token
	currentTokens := prompt

	for len(result) < maxTokens {
		draftTokens := d.draftModel.GenerateDraft(ctx, currentTokens, d.specLength)

		allTokens := append(currentTokens, tokensToIDs(draftTokens)...)

		verified := d.targetModel.Verify(ctx, allTokens)

		accepted := 0
		for i, vToken := range verified {
			if i < len(draftTokens) {
				if vToken.ID == draftTokens[i].ID {
					accepted++
					result = append(result, vToken)
				} else {
					result = append(result, vToken)
					accepted++
					break
				}
			} else {
				result = append(result, vToken)
				accepted++
				break
			}
		}

		if accepted == 0 {
			break
		}

		newTokens := make([]int, 0, accepted)
		for i := len(result) - accepted; i < len(result); i++ {
			newTokens = append(newTokens, result[i].ID)
		}
		currentTokens = append(currentTokens, newTokens...)
	}

	return result
}
```

**加速原理与边界**：若小模型草拟 `γ` 个 token，大模型一次前向验证这些位置；在精确采样实现中，对每个草稿 token 按 `min(1, p_target(x)/p_draft(x))` 的概率接受，遇到第一个拒绝位置就从修正分布采样一个 token，若全部接受还可额外得到一个 bonus token。这样目标输出分布才保持不变（假设目标/草稿分布和随机数实现正确）。贪心解码可以按“相等就接受、首个不等处用目标 token 修正”理解，但不等价于采样场景的概率接受规则。

因此不是“猜 5 个、对 4 个就一定快 5 倍”。端到端收益约为 `(1 + 接受token数期望) / (草稿成本 + 一次目标验证成本 + 调度开销)` 的比值；接受率低、草稿模型太重、batch 很大时，额外计算/显存可能让收益变小甚至为负。上面的示例还存在 `maxTokens` 越界、接口未定义、每轮重算整个 prompt 等教学简化。真实实现要缓存 KV、限制草稿与验证长度、处理停止符与采样参数，并测不同任务/温度下的接受率。参考 [投机解码论文](https://arxiv.org/abs/2211.17192) 和 [投机采样论文](https://arxiv.org/abs/2302.01318)。

### 五、推理服务架构

```
客户端 → 负载均衡 → 推理网关 → GPU Worker Pool
                      ↓
                   请求队列
                   优先级调度
                   批处理引擎
```

```go
type InferenceService struct {
	scheduler  *Scheduler
	engine     InferenceEngine
	gpuWorkers []*GPUWorker
}

type GPUWorker struct {
	id     int
	engine InferenceEngine
	busy   bool
}

func (s *InferenceService) Generate(ctx context.Context, prompt string, maxTokens int) (<-chan Token, error) {
	req := &Request{
		ID:        generateID(),
		MaxTokens: maxTokens,
		Stream:    make(chan Token, 100),
		Done:      make(chan struct{}),
	}

	s.scheduler.Submit(req)

	return req.Stream, nil
}
```

### 六、优化技术总结

| 技术 | 优化目标 | 原理 | 收益与代价 |
|------|---------|------|--------|
| KV Cache | 避免逐 token 重复算历史 K/V | 缓存过去位置 | 主要改善 decode 延迟/吞吐；占显存，需管理生命周期 |
| Prefix/Prompt Caching | 复用重复提示的前缀 | 跨请求共享前缀 KV | 有效时降 TTFT 和算力；命中率、缓存策略和失效决定收益 |
| Continuous Batching | 提升吞吐/GPU 利用率 | 每个迭代步动态进出请求 | 收益取决于负载、长度分布与调度；会增加排队和延迟尾部 |
| PagedAttention | 减少 KV 显存浪费、支持共享 | 分页与块表 | 可提高可并发序列数；内核开销与碎片/共享模式相关 |
| Speculative Decoding | 降低低 batch 解码延迟 | 草稿 + 目标验证 | 接受率与成本结构决定；batch 大或任务难时可能无收益 |
| 量化（INT8/INT4/FP8 等） | 降显存占用与带宽需求 | 降低权重/激活/KV 精度 | 需校准/量化感知与内核支持；质量、吞吐和硬件收益不保证 |
| Tensor Parallelism | 单模型放不下/降单卡延迟 | 层内矩阵切分 + 集合通信 | 受互连与通信比例约束，不等于线性加速；需要正确切分注意力头等 |

量化、张量并行、FlashAttention 等改变的是不同瓶颈；例如 FlashAttention 通过 IO 感知的分块减少 HBM 读写与中间显存，但不会把 O(n²) 注意力计算变成线性。不同技术叠加时可能互相限制（如 KV 量化与 PagedAttention、投机解码与大批量），必须组合压测。

### 七、上线评测方法（截至 2026-12）

1. **固定并公开压测条件**：模型版本/量化格式、硬件、张量并行度、输入长度分布、预期输出长度、采样参数、并发曲线、warmup 与是否启用前缀缓存。否则两套跑分不可比。至少分别测短输入/短输出、长输入/短输出、长输入/长输出和混合负载。
2. **同时看延迟、吞吐与质量**：汇报 TTFT、TPOT/ITL 的 p50/p95/p99、端到端完成时间、每秒输出 token、每秒完成请求、排队时间、错误/OOM 率和每请求成本。只报最高吞吐会把延迟尾部推得很长；只报平均延迟会忽略被丢弃的请求。
3. **做质量回归**：量化/加速前后跑同一任务评测（含事实、格式、长上下文和拒答），并检查小变化是否被采样随机性放大；用配对样本、固定 seed（若支持）和置信区间。投机解码要额外核对分布等价性测试或高质量采样评测。
4. **灰度与回滚**：先小流量影子或金丝雀，监控真实输入长度/并发分桶；发现 p99 或 OOM 升高时回退模型/精度/版本。批处理与缓存改变了延迟特征，要防请求饥饿；多租户场景需配额、优先级和隔离。
5. **不要跨硬件抄加速比**：论文里的倍数来自指定模型、GPU、batch、SLA 和基线。选 vLLM、TensorRT-LLM、TGI、llama.cpp 或自研引擎时，用自己的模型/硬件/负载跑 POC，核对许可证、量化后端和功能支持。

**核对来源（截至 2026-12）**：[PagedAttention/vLLM 论文](https://arxiv.org/abs/2309.06180)、[vLLM Paged Attention 设计](https://docs.vllm.ai/en/latest/design/paged_attention/)、[投机解码](https://arxiv.org/abs/2211.17192)、[FlashAttention](https://arxiv.org/abs/2205.14135)、[GQA](https://arxiv.org/abs/2305.13245)。论文基线不同，具体倍数以自身复现为准。

### 八、总结

大模型推理优化的核心思路是"减少等待和浪费"：

1. **KV Cache**：避免重复计算已处理的Token
2. **Continuous Batching**：消除序列间的空闲等待
3. **PagedAttention**：消除KV Cache的内存碎片
4. **Speculative Decoding**：用小模型加速大模型
5. **量化**：用精度换速度和内存

**行业实践**：
- **vLLM**：PagedAttention + Continuous Batching，当前最流行的推理框架
- **TensorRT-LLM**：NVIDIA官方，深度优化CUDA内核
- **TGI**：HuggingFace的推理服务，支持Continuous Batching
- **llama.cpp**：CPU/Apple Silicon优化推理，支持量化

> 产品特性/支持矩阵以各自官方文档为准；“最流行”这类绝对表述不应当作选型依据。模型能否运行、某特性是否支持（如具体量化、投机解码、LoRA 多租户、结构化输出）都需要在锁定版本上实测。

### 相关阅读

- [大模型长上下文处理](/posts/reading/note/quesiton/llm-long-context-processing/)
- [大模型微调方案选择](/posts/reading/note/quesiton/llm-finetuning-selection/)
- [AI 应用评估与可观测性](/posts/reading/note/quesiton/ai-observability-evaluation/)
