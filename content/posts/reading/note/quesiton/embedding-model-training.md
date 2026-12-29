---
title: "Embedding模型如何训练与优化"
date: 2026-05-10T19:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["阅读/笔记/问题"]
tags: ["Embedding", "向量", "golang"]
---

## 问题

Embedding模型是RAG和语义搜索的基础，如何训练一个高质量的领域Embedding模型？对比学习、困难负样本挖掘、知识蒸馏等技术的原理是什么？如何评估Embedding质量？

## 回答

Embedding模型将文本映射到高维向量空间，使语义相似的文本在向量空间中距离更近。通用模型在特定领域、术语或非对称检索任务上可能效果不佳，领域微调是提升手段之一。**截至 2026-12 核对**：选型先看任务、语言、最大输入长度、向量维度、是否要求 query/document 前缀、许可证和部署成本；`text-embedding-ada-002` 已是早期模型名，不应作为当前默认基线。不同模型的“相似度分数”可不具可比性，距离函数和归一化方式必须与训练/模型卡一致。

### 一、Embedding训练的核心方法

#### 1.1 对比学习（Contrastive Learning）

对比学习是Embedding训练最主流的方法，核心是"拉近正样本、推远负样本"。

```
锚点(Anchor): "什么是机器学习"
正样本(Positive): "机器学习的定义是什么"  → 拉近
负样本(Negative): "今天天气怎么样"        → 推远

损失函数: InfoNCE（一个正样本，其余为负样本）
L = -log( exp(sim(anchor, positive)/τ)
           / [exp(sim(anchor, positive)/τ) + Σ_i exp(sim(anchor, negative_i)/τ)] )
```

分母必须包含正样本；多个正样本时用多正样本目标或把每个正样本分别计算。`sim` 常用归一化向量的点积（等价于余弦相似度），温度 τ 越小分布越尖、对困难负样本越敏感，但过小会放大噪声和训练不稳定。负样本可来自 batch 内其他样本，也可来自检索器挖出的困难样本；控制它们对总损失的权重，避免大量简单负样本淹没困难负样本。

#### 1.2 困难负样本挖掘

随机负样本太简单，模型容易"偷懒"。困难负样本（Hard Negatives）与锚点语义相似但不是正样本，能显著提升模型区分能力。

```go
package embedding

import (
	"sort"
)

type HardNegativeMiner struct {
	embedder Embedder
	topK     int
}

type Embedder interface {
	Embed(text string) []float32
}

type Triple struct {
	Anchor    string
	Positive  string
	Negative  string
	Score     float32
}

func NewHardNegativeMiner(embedder Embedder, topK int) *HardNegativeMiner {
	return &HardNegativeMiner{embedder: embedder, topK: topK}
}

func (m *HardNegativeMiner) Mine(anchor string, positives []string, candidates []string) []Triple {
	anchorVec := m.embedder.Embed(anchor)

	type scored struct {
		text  string
		score float32
	}

	var scored []scored
	for _, c := range candidates {
		isPositive := false
		for _, p := range positives {
			if c == p {
				isPositive = true
				break
			}
		}
		if isPositive {
			continue
		}

		cVec := m.embedder.Embed(c)
		sim := cosineSim(anchorVec, cVec)
		scored = append(scored, scored{text: c, score: sim})
	}

	sort.Slice(scored, func(i, j int) bool {
		return scored[i].score > scored[j].score
	})

	var triples []Triple
	for i := 0; i < min(m.topK, len(scored)); i++ {
		for _, pos := range positives {
			triples = append(triples, Triple{
				Anchor:    anchor,
				Positive:  pos,
				Negative:  scored[i].text,
				Score:     scored[i].score,
			})
		}
	}

	return triples
}

func cosineSim(a, b []float32) float32 {
	var dot, normA, normB float32
	for i := range a {
		dot += a[i] * b[i]
		normA += a[i] * a[i]
		normB += b[i] * b[i]
	}
	if normA == 0 || normB == 0 {
		return 0
	}
	return dot / (sqrt32(normA) * sqrt32(normB))
}

func sqrt32(x float32) float32 {
	return float32(sqrt(float64(x)))
}
```

这段实现只是按当前模型的余弦相似度取最近邻，不能直接当作“真实困难负样本”：

- 只按字符串全等排除正样本，会漏掉改写、重复、同一答案的不同表述和训练集中未标注的正例；这些伪负例会教模型把正确语义推远。至少按文档 ID/段落 ID 去重，并用独立标注或跨模型复核高危候选。
- 挖掘器和待训练模型可能是不同版本，甚至教师、学生不同维度；候选分数应标注“由哪个模型挖出”，训练时不要硬编码为监督标签。
- 候选池应混合 batch 内随机负样本、检索器 top-k 困难样本和去重后的随机样本；全用 top-k 会让模型只擅长区分近邻，损害全局判别力。
- 按锚点跨 batch 去重、固定正样本，先预处理向量再排序；线上新增文档时定期重挖，避免只围绕旧语料训练。

### 二、训练数据构造

```go
package embedding

type TrainingDataBuilder struct {
	samples []Triple
}

func NewTrainingDataBuilder() *TrainingDataBuilder {
	return &TrainingDataBuilder{}
}

func (b *TrainingDataBuilder) AddFromQA(questions []string, answers []string) *TrainingDataBuilder {
	for i, q := range questions {
		for j, a := range answers {
			if i == j {
				continue
			}
			b.samples = append(b.samples, Triple{
				Anchor:   q,
				Positive: answers[i],
				Negative: a,
			})
		}
	}
	return b
}

func (b *TrainingDataBuilder) AddFromPairs(pairs [][2]string) *TrainingDataBuilder {
	for i, pair := range pairs {
		for j, other := range pairs {
			if i == j {
				continue
			}
			b.samples = append(b.samples, Triple{
				Anchor:    pair[0],
				Positive:  pair[1],
				Negative:  other[1],
			})
		}
	}
	return b
}

func (b *TrainingDataBuilder) Build() []Triple {
	return b.samples
}
```

`questions[i]` 与 `answers[i]` 必须一一对齐且答案确实回答该问题；不相等下标的 `answers[j]` 只能作为候选负例，仍可能是同义答案或该问题的另一种正确答法。更稳妥的流程是：先按来源/文档切分 train/dev/test 防止同源泄漏，再在训练集内部生成候选对，人工或规则抽检后固定数据版本。QA 对适合问答检索，不覆盖“同一概念的不同表述”“跨语言”“短 query 到长 passage”时，应补充这些类型的正例。

### 三、知识蒸馏（以及常见误写）

用教师模型指导小模型训练，使小模型在日常分布上接近教师表示或排序。下面的 `ComputeLoss` 只比较“单个正样本对的余弦相似度差距”，既没有反向传播，也没有保留教师对多个候选的相对排序；它是概念下的回归目标示例，不是完整蒸馏实现。

```go
type DistillationTrainer struct {
	teacher Embedder
	student Embedder
	temp    float32
}

func NewDistillationTrainer(teacher, student Embedder, temperature float32) *DistillationTrainer {
	return &DistillationTrainer{
		teacher: teacher,
		student: student,
		temp:    temperature,
	}
}

func (t *DistillationTrainer) ComputeLoss(anchor, positive string) float32 {
	teacherAnchor := t.teacher.Embed(anchor)
	teacherPos := t.teacher.Embed(positive)
	studentAnchor := t.student.Embed(anchor)
	studentPos := t.student.Embed(positive)

	teacherSim := cosineSim(teacherAnchor, teacherPos)
	studentSim := cosineSim(studentAnchor, studentPos)

	diff := studentSim - teacherSim
	return diff * diff
}
```

实际训练时，学生要能接收梯度并更新可训练参数；监督信号至少有三种等价的常见形式：

1. **表示回归**：在投影层后对齐学生与教师向量，处理维度不同的问题，损失如 `1 - cosine(student, teacher)`；注意投影层只在训练时使用，推理时可能带来额外成本。
2. **相似度分布蒸馏**：对同一批候选文档，用教师与学生的相似度分布计算 KL 散度（带温度），比只拟合一个正样本分数保留更多“哪些难负例更接近”的信息。
3. **任务损失联合训练**：蒸馏项加对比损失/排序损失，权重在验证集选。若教师模型与领域标签冲突，以人工标注/真实点击为最终目标，蒸馏只是正则和加速。

教师模型只被前向调用，不需要“教授模型可用的全部知识”；小模型是否接近教师、是否在目标任务上提升都要单独评估，不能从训练损失直接推断。

### 四、Embedding质量评估

```go
package embedding

import "math"

type EvaluationResult struct {
	MRR       float32
	RecallAt1  float32
	RecallAt5  float32
	RecallAt10 float32
	NDCGAt10  float32
}

type QueryDocPair struct {
	Query       string
	Relevant    []string
	NonRelevant []string
}

type Evaluator struct {
	embedder Embedder
}

func NewEvaluator(embedder Embedder) *Evaluator {
	return &Evaluator{embedder: embedder}
}

func (e *Evaluator) Evaluate(pairs []QueryDocPair) *EvaluationResult {
	var totalMRR, totalR1, totalR5, totalR10, totalNDCG float32
	var evaluated int

	for _, pair := range pairs {
		if len(pair.Relevant) == 0 {
			continue // 没有相关文档的 query 不能计算召回；单独计数报警
		}
		evaluated++
		queryVec := e.embedder.Embed(pair.Query)

		type scored struct {
			text     string
			score    float32
			relevant bool
		}

		var all []scored
		for _, doc := range pair.Relevant {
			docVec := e.embedder.Embed(doc)
			all = append(all, scored{text: doc, score: cosineSim(queryVec, docVec), relevant: true})
		}
		for _, doc := range pair.NonRelevant {
			docVec := e.embedder.Embed(doc)
			all = append(all, scored{text: doc, score: cosineSim(queryVec, docVec), relevant: false})
		}

		sort.Slice(all, func(i, j int) bool {
			return all[i].score > all[j].score
		})

		for rank, s := range all {
			if s.relevant {
				totalMRR += 1.0 / float32(rank+1)
				break
			}
		}

		// Recall@K：Top-K 中命中的相关文档数 / 该 query 的全部相关文档数。
		totalRelevant := float32(len(pair.Relevant))
		for k := 1; k <= 10 && k <= len(all); k++ {
			if !all[k-1].relevant {
				continue
			}
			switch {
			case k <= 1:
				totalR1 += 1 / totalRelevant
			}
			if k <= 5 {
				totalR5 += 1 / totalRelevant
			}
			totalR10 += 1 / totalRelevant
		}

		// NDCG@10（二值相关性）：每个相关文档的增益为 1。
		var dcg, idcg float32
		for i := 0; i < min(10, len(all)); i++ {
			if all[i].relevant {
				dcg += 1 / float32(math.Log2(float64(i+2)))
			}
		}
		for i := 0; i < min(10, len(pair.Relevant)); i++ {
			idcg += 1 / float32(math.Log2(float64(i+2)))
		}
		if idcg > 0 {
			totalNDCG += dcg / idcg
		}
	}

	n := float32(evaluated)
	if n == 0 {
		return &EvaluationResult{}
	}
	return &EvaluationResult{
		MRR:       totalMRR / n,
		RecallAt1:  totalR1 / n,
		RecallAt5:  totalR5 / n,
		RecallAt10: totalR10 / n,
		NDCGAt10:  totalNDCG / n,
	}
}
```

上面的 `RecallAtK` 才是“命中比例”，旧实现统计的其实是一次以上命中，即 `HitRate@K`；在存在多个相关文档时两者会差很多。评测还应注意：

- 所有 query 的相关文档集合要尽量完整；如果只把少量已标注文档放入候选池，指标会偏乐观。构建固定的全库候选集或池化评测集（pooling），并单独报告标注遗漏率。
- 指标应连同检索延迟、索引内存、向量维度/模型版本、每 query 成本一起报告。低延迟模型有时比高维大模型更划算；MTEB 上的平均排名不等于本领域结果，见 [MTEB](https://arxiv.org/abs/2210.07316) 与 [BEIR](https://arxiv.org/abs/2104.08663)。
- 与基线做配对比较，按 query 计算差值后做 bootstrap 置信区间；切分数据时避免同一文档或模板跨集合泄漏。小样本差值不显著时，不用“提升 5%”这类确定说法。
- 如提供多语言、指令前缀、Matryoshka 截断维度或多向量能力，分别测各配置，不要把训练时的默认配置和后处理裁剪混在一起。

### 五、优化策略总结

| 策略 | 原理 | 效果与边界 |
|------|------|------|
| 困难负样本 | 选取语义相似但非正样本的负样本 | 往往比随机负样本更有效，但取决于去噪与质量；不保证固定提升 |
| 多正样本 | 同一锚点配多个正样本 | 减少把同义表达误当负例，提升稳定性 |
| 温度系数 | 控制softmax的平滑度 | 影响梯度集中度，需与学习率、batch 一起调 |
| 知识蒸馏 | 用教师表示/相似度分布约束学生 | 可缩小模型，但保留率随任务和压缩率变化，必须对照教师 |
| 指令/任务前缀 | 用 query/passage 或任务描述区分不对称检索 | 是否有效取决于基座与训练方式，不能随意添加 |

### 六、总结

Embedding模型的质量直接决定RAG系统的上限。**核心优化路径**：

1. **数据**：高质量领域数据 + 去重且可信的困难负样本
2. **训练**：对比学习 + 温度/学习率/batch 联合调优
3. **蒸馏**：在确有部署收益时，用表示回归或分布蒸馏压缩模型
4. **评估**：Hit/Recall/MRR/NDCG 与成本、延迟一起评估；对照基线 + 领域 held-out
5. **迭代**：线上 Bad Case 分析 → 数据补充 → 可回滚的重新训练与增量索引

**常见模型族与工具（不是排名）**：
- **BGE**：BAAI 开源模型族，含多语言和多粒度变体；是否适合中文任务以本领域评测为准。
- **E5**：面向文本嵌入的预训练方法及模型族，常用于多语言检索；注意模型卡要求的 query/passage 前缀。
- **Sentence-Transformers / PEFT**：训练和部署工具，支持对比学习、蒸馏与参数高效微调；见 [Sentence-Transformers 语义检索文档](https://sbert.net/examples/sentence_transformer/applications/semantic-search/)。

### 七、验证与工程注意（截至 2026-12）

- **训练数据**：每条样本至少保留 `query`、正样本 ID、候选负样本 ID、来源、去重哈希和切分；同一文档的多个 chunk 不应跨 train/test。对隐私数据只保留必要的脱敏文本或哈希。
- **损失计算**：多卡时 batch 内负样本要跨卡 all-gather，并小心重复样本造成假负例；对称的 query→doc 与 doc→query 损失是否都启用，要看任务方向。
- **模型输出**：有些模型要求 `normalize_embeddings=True`，有些用点积更好；更换归一化、维度、前缀或 pooling 方式后，旧索引要重建且做影子对照。
- **评测集**：至少分为 in-domain、跨域、短 query→长文档、否定/数字/专有名词等分层；报告每层样本数和失败样例，避免只报平均分。
- **相关阅读**：[向量数据库索引选择](/posts/reading/note/quesiton/vector-database-index/)、[RAG 系统设计](/posts/reading/note/quesiton/rag-system-design/)、[大模型微调方案选择](/posts/reading/note/quesiton/llm-finetuning-selection/)。
