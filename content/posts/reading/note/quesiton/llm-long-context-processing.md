---
title: "大模型长上下文如何处理"
date: 2026-05-10T19:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["阅读/笔记/问题"]
tags: ["大模型", "长上下文", "golang"]
---

## 问题

大模型的上下文窗口有限（4K~128K tokens），长文档、多轮对话等场景如何突破上下文限制？滑动窗口、摘要压缩、MapReduce等方案的原理和实现是什么？

## 回答

长上下文处理是大模型应用的核心挑战。**截至 2026-12 核对**：不同厂商、模型版本和计费档位的上下文上限与价格各不相同，必须以调用时的模型卡/API 文档为准；本文不把某个具体模型的窗口数字当作现状。即使窗口足够，实际有效利用仍受任务类型、信息位置、干扰文本、语言、成本与延迟影响，工程分流和评测仍不可少。

### 一、长上下文的挑战

| 问题 | 原因 | 影响 |
|------|------|------|
| 注意力稀释 | 注意力被分散到大量无关Token | 回答质量下降 |
| 成本飙升 | Token数线性增加费用 | 不可承受 |
| 延迟与显存增加 | prefill 自注意力计算随长度二次增长，KV Cache 随长度增长；decode 还要反复读取历史 KV | 响应变慢、并发下降 |
| 中间遗忘 | “Lost in the Middle”在若干模型/任务中观察到 U 形位置效应 | 中间证据被忽略，但并非所有模型和任务都必然出现 |

FlashAttention 通过 IO 感知分块减少显存读写，降低注意力实现的显存开销并提速，但计算复杂度仍是二次；滑动窗口/稀疏注意力会牺牲对远处 token 的直接交互。缓存重复前缀可以降低重复 prefill 的成本，但不会让模型“记住”超窗内容，也不替代正确性验证。

### 二、方案1：滑动窗口

将长文本按窗口切分，逐窗口处理，最后汇总。

```go
package longcontext

import (
	"fmt"
	"strings"
)

type SlidingWindowProcessor struct {
	windowSize   int
	overlapSize  int
	llm          LLMClient
}

func NewSlidingWindowProcessor(llm LLMClient, windowSize, overlapSize int) *SlidingWindowProcessor {
	return &SlidingWindowProcessor{
		windowSize:  windowSize,
		overlapSize: overlapSize,
		llm:         llm,
	}
}

func (p *SlidingWindowProcessor) Process(ctx context.Context, text string, query string) (string, error) {
	chunks := p.splitText(text)

	var results []string
	failures := 0
	for i, chunk := range chunks {
		prompt := fmt.Sprintf(`Based on the following text chunk, answer the question. If the answer is not in this chunk, say "Not found in this chunk."

Text chunk %d/%d:
%s

Question: %s

Answer:`, i+1, len(chunks), chunk, query)

		resp, err := p.llm.Generate(ctx, []Message{{Role: "user", Content: prompt}})
		if err != nil {
			if ctx.Err() != nil {
				return "", ctx.Err()
			}
			failures++
			continue
		}

		if !strings.Contains(resp, "Not found in this chunk") {
			results = append(results, resp)
		}
	}

	if failures > 0 {
		return "", fmt.Errorf("%d/%d chunks failed; refusing to answer from partial evidence", failures, len(chunks))
	}

	if len(results) == 0 {
		return "Unable to find answer in the document.", nil
	}

	if len(results) == 1 {
		return results[0], nil
	}

	summaryPrompt := fmt.Sprintf(`Based on the following partial answers, provide a comprehensive final answer.

Question: %s

Partial answers:
%s

Comprehensive answer:`, query, strings.Join(results, "\n\n"))

	return p.llm.Generate(ctx, []Message{{Role: "user", Content: summaryPrompt}})
}

func (p *SlidingWindowProcessor) splitText(text string) []string {
	tokens := tokenize(text)
	var chunks []string

	step := p.windowSize - p.overlapSize
	for i := 0; i < len(tokens); i += step {
		end := i + p.windowSize
		if end > len(tokens) {
			end = len(tokens)
		}
		chunks = append(chunks, detokenize(tokens[i:end]))
		if end >= len(tokens) {
			break
		}
	}

	return chunks
}
```

这段代码仍有两个正确性边界：

- `windowSize > overlapSize >= 0` 必须由构造函数/入口校验，否则 `step <= 0` 会无限循环；应根据所用 tokenizer 计 token，而不是按字符估算。重叠只能缓解边界切断，不能保证跨多个 chunk 的推理完整。
- “本块没找到”不等于全文没有；问题答案可能由多块拼合、指代或数值计算得出。上面的循环只做逐块抽取，适合简单的事实定位；需要多跳推理时应改用 RAG 检索候选 + 整段证据/递归 reduce，并保留 chunk 编号与原文位置。所有 chunk 都失败是系统错误，不能伪装成“文档里没有答案”；部分失败若被忽略，也可能生成不完整结论。

### 三、方案2：摘要压缩

对历史对话或长文档进行摘要，用摘要替代原文。

```go
type ConversationCompressor struct {
	llm        LLMClient
	maxTokens  int
	summaryRatio float32
}

func NewConversationCompressor(llm LLMClient, maxTokens int) *ConversationCompressor {
	return &ConversationCompressor{
		llm:        llm,
		maxTokens:  maxTokens,
		summaryRatio: 0.3,
	}
}

func (c *ConversationCompressor) Compress(ctx context.Context, messages []Message) ([]Message, error) {
	totalTokens := estimateTokens(messages)
	if totalTokens <= c.maxTokens {
		return messages, nil
	}

	systemMsg := messages[0]
	conversation := messages[1:]

	splitPoint := len(conversation) / 2

	olderMessages := conversation[:splitPoint]
	recentMessages := conversation[splitPoint:]

	var olderText strings.Builder
	for _, msg := range olderMessages {
		olderText.WriteString(fmt.Sprintf("[%s]: %s\n", msg.Role, msg.Content))
	}

	summaryPrompt := fmt.Sprintf(`Please summarize the following conversation, preserving key information, decisions, and context that may be needed later:

%s

Summary:`, olderText.String())

	summary, err := c.llm.Generate(ctx, []Message{{Role: "user", Content: summaryPrompt}})
	if err != nil {
		return nil, err
	}

	compressed := []Message{systemMsg}
	compressed = append(compressed, Message{
		Role:    "system",
		Content: fmt.Sprintf("Previous conversation summary: %s", summary),
	})
	compressed = append(compressed, recentMessages...)

	return compressed, nil
}

func estimateTokens(messages []Message) int {
	total := 0
	for _, msg := range messages {
		total += len(msg.Content) / 4
	}
	return total
}
```

压缩实现要显式保留而不只是“请模型总结”：固定的系统约束、用户明确要求、未完成的工具调用/结果配对、精确数字、时间、来源 ID 和当前待办。原代码假设 `messages[0]` 是 system 且中间消息是纯文本；没有 system 时会把第一条对话误当 system 丢掉，多模态块/工具调用也会损坏。更稳妥的做法是：

1. 把 system 和不可压缩的安全/权限指令单独固定；只压缩早期普通对话，且按完整 user–assistant 轮次或工具调用对切分。
2. 摘要输出使用固定结构（决策、事实与来源、未解决问题、实体/数字表），并要求引用原始消息 ID；限制摘要长度后检查 `summary + recent` 是否真的低于预算，超了继续分段压缩或减少保留轮数。
3. 最近的关键约束可置于最终用户消息中重复强调，或附加原始片段；摘要每轮都变化，要记录摘要版本并回归“关键信息是否丢失”。压缩需要额外一次生成调用，长期对话会反复付费和累积摘要误差；不是无损压缩，也不适合法律/审计等要求逐字原文的场景。

### 四、方案3：MapReduce

将长文本分片并行处理（Map），再汇总结果（Reduce）。

```go
type MapReduceProcessor struct {
	llm       LLMClient
	chunkSize int
	maxWorkers int
}

func NewMapReduceProcessor(llm LLMClient, chunkSize, maxWorkers int) *MapReduceProcessor {
	return &MapReduceProcessor{
		llm:        llm,
		chunkSize:  chunkSize,
		maxWorkers: maxWorkers,
	}
}

func (p *MapReduceProcessor) Process(ctx context.Context, text string, query string) (string, error) {
	chunks := splitByTokenCount(text, p.chunkSize)

	type mapResult struct {
		index  int
		result string
		err    error
	}

	resultCh := make(chan mapResult, len(chunks))
	sem := make(chan struct{}, p.maxWorkers)

	for i, chunk := range chunks {
		select {
		case sem <- struct{}{}:
		case <-ctx.Done():
			return "", ctx.Err()
		}
		go func(idx int, c string) {
			defer func() { <-sem }()

			prompt := fmt.Sprintf(`Answer the following question based on this text chunk:

Text: %s

Question: %s

Answer:`, c, query)

			resp, err := p.llm.Generate(ctx, []Message{{Role: "user", Content: prompt}})
			resultCh <- mapResult{index: idx, result: resp, err: err}
		}(i, chunk)
	}

	mapResults := make([]string, len(chunks))
	failures := 0
	for i := 0; i < len(chunks); i++ {
		r := <-resultCh
		if r.err != nil {
			failures++
		} else {
			mapResults[r.index] = r.result
		}
	}
	if failures > 0 {
		return "", fmt.Errorf("%d/%d map tasks failed", failures, len(chunks))
	}

	reducePrompt := fmt.Sprintf(`Based on the following partial answers from different parts of a document, provide a comprehensive and coherent final answer.

Question: %s

Partial answers:
%s

Final comprehensive answer:`, query, strings.Join(mapResults, "\n\n---\n\n"))

	return p.llm.Generate(ctx, []Message{{Role: "user", Content: reducePrompt}})
}
```

Map 阶段应带上 `[chunk i/total]` 编号和要求“只基于本块、无答案就明确标记”，最终回答引用编号；错误块不能写成普通文本混入证据。Reduce 的输入本身也可能超窗：块很多或每块回答很长时，需要分组做**层级 reduce**（或先抽取结构化证据、去重后再综合），每层检查 token 预算并设置总调用/费用上限。若任务允许，Map 并发度受供应商速率限制与本地带宽约束，不能只靠 goroutine 数量决定速度。

### 五、方案4：RAG增强

结合向量检索，只将与问题相关的片段送入LLM。

```go
type RAGLongContextProcessor struct {
	embedder  Embedder
	store     VectorStore
	llm       LLMClient
	topK      int
}

func (p *RAGLongContextProcessor) Index(ctx context.Context, docID string, text string) error {
	chunks := splitByTokenCount(text, 512)

	var vecDocs []VectorDocument
	for i, chunk := range chunks {
		vec := p.embedder.Embed(chunk)
		vecDocs = append(vecDocs, VectorDocument{
			ID:       fmt.Sprintf("%s_%d", docID, i),
			Vector:   vec,
			Content:  chunk,
			Metadata: map[string]string{"doc_id": docID, "chunk_index": fmt.Sprintf("%d", i)},
		})
	}

	return p.store.Upsert(ctx, vecDocs)
}

func (p *RAGLongContextProcessor) Query(ctx context.Context, query string) (string, error) {
	queryVec := p.embedder.Embed(query)
	results, err := p.store.Search(ctx, queryVec, p.topK, nil)
	if err != nil {
		return "", err
	}

	var contextParts []string
	for i, r := range results {
		contextParts = append(contextParts, fmt.Sprintf("[Excerpt %d]\n%s", i+1, r.Content))
	}

	prompt := fmt.Sprintf(`Based on the following excerpts from a long document, answer the question.

Excerpts:
%s

Question: %s

Answer:`, strings.Join(contextParts, "\n\n"), query)

	return p.llm.Generate(ctx, []Message{{Role: "user", Content: prompt}})
}
```

这里的固定 chunk 数（512）只是一个教学例子；RAG 的 chunk 大小、重叠、查询改写和 top-k 都要在领域数据上评估，且查询必须经过权限/租户过滤并保留文档版本。HyDE 等改写技术见 [RAG 系统设计](/posts/reading/note/quesiton/rag-system-design/)；它也有额外生成成本，不保证比直接检索好。

### 六、方案对比

| 方案 | 保留原始证据 | 主要风险 | 成本/延迟特征 | 适用场景 |
|------|--------------|----------|----------------|----------|
| 滑动窗口 | 分块保留或重叠 | 跨块指代/多跳被切断；逐块调用次数多 | 调用数随块数增长；可并发但注意速率限制 | 证据可独立定位的抽取 |
| 摘要压缩 | 摘要是有损的 | 数字/条件/约束丢失，摘要漂移，工具消息不合法 | 额外生成调用；摘要可复用但会重复维护 | 长期对话保留决策与待办 |
| MapReduce | 各块回答保留 | 汇总可能再次超窗；中间数值推理易错 | Map 可并行，Reduce 可能多级；需要总预算 | 需要覆盖全文的全局统计/主题归纳 |
| RAG 增强 | 只保留检索片段 | 召回不到、切块/索引过期、跨文档综合不足 | 每次检索+重排+生成；通常比全窗便宜但不绝对 | 大规模知识库的事实问答 |

表中没有“普遍最准/最快”的方案，结果依任务、模型、实现和评测集而变。RAG 与长上下文不是互斥关系：可以检索出一组相关文档，再把它们完整放进窗口；也可以在超长输入中用 RAG 做初筛，再由模型精读。

### 七、如何验证“长上下文真的有用”（截至 2026-12）

1. **按长度和位置分层测。** 构造 4 个以上长度档，把关键证据分别放在开头、中部、结尾和多个文档间；报告各档的准确率、拒答率和引用正确率，而不是只测一个 needle-in-a-haystack。NIAH 只测浅层检索，不能代表多跳、聚合、代码库理解和长文推理；参考 [RULER](https://arxiv.org/abs/2404.06654) 与 [Lost in the Middle](https://arxiv.org/abs/2307.03172)。
2. **区分“有答案”和“没有答案”。** 加入缺失证据、互相矛盾、需要跨段聚合的问题，测 false answer（幻觉）与 abstention。即使窗口塞得下，也要比对“直接全窗”和“检索/压缩”在准确率、输入 token、TTFT、p95 延迟、总费用上的 Pareto 前沿。
3. **注意位置提示不是定律。** 把关键信息放在首尾是缓解手段，不是普遍修复；若证据多、需按时间/版本推理，应按任务结构排序（时间线、章节树、来源等级），再用模型实际测。不要为了“放中间”删掉可追溯的引用。
4. **记录上下文构建。** 记录分词后的上下文 token 数、各段来源与顺序、截断策略、摘要/检索版本和模型版本。有权限过滤和多租户时，截断不能把无权限内容留在摘要里；日志要脱敏。
5. **成本按完整链路计。** 长上下文的输入 token 在每次调用都可能重复计费；MapReduce 并发仍消耗总 token；摘要压缩有生成和维护成本。若供应商提供 prefix/prompt caching，核对缓存命中条件、TTL、最低长度和价格，缓存不命中时准备预算上限。

**核对来源（截至 2026-12）**：[Lost in the Middle](https://arxiv.org/abs/2307.03172)、[RULER](https://arxiv.org/abs/2404.06654)、[FlashAttention](https://arxiv.org/abs/2205.14135)、[Retrieval-Augmented Generation](https://arxiv.org/abs/2005.11401)。这些论文的实验模型/任务不同，不把某篇的 U 形曲线当成所有模型在 2026 年的固定性质。

### 八、总结

长上下文处理的核心思路是**"减少输入、保留关键"**：

1. **先量化任务需要全局理解还是定位证据**：可用 RAG 时不等于应把整库塞进上下文；需要跨文档归纳时再考虑长窗或分层 map-reduce，并测质量。
2. **MapReduce** 适合需要遍历全文的全局性问题，但要防 reduce 超窗、错误块被当证据、总费用失控。
3. **摘要压缩**适合多轮对话维护状态，必须保留未解决事项和精确约束，并检测摘要误差。
4. **滑动窗口** 容易做原型，适合可独立抽取的片段；跨块推理应保留邻接上下文或升级为检索/分层聚合。
5. **RAG 与长窗按成本和效果组合**，不要预设唯一赢家；评测要包括无答案、位置、长度、成本和延迟分层。

“Lost in the Middle”提示我们不要仅假设“只要放进窗口就会读到”；它并不支持把所有任务都机械改造成首尾拼接。最关键的是检索/排序正确、上下文可追溯、对实际模型做分层评测。

### 相关阅读

- [大模型推理服务优化](/posts/reading/note/quesiton/llm-inference-optimization/)
- [RAG 系统设计](/posts/reading/note/quesiton/rag-system-design/)
- [Embedding 模型训练与评估](/posts/reading/note/quesiton/embedding-model-training/)
