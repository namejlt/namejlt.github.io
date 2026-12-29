---
title: "大模型微调方案如何选择"
date: 2026-05-10T19:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["阅读/笔记/问题"]
tags: ["大模型", "微调", "LoRA"]
---

## 问题

大模型微调有全量微调（Full Fine-tuning）、LoRA、QLoRA等方案，它们各自的原理、资源需求和适用场景是什么？如何根据模型大小、数据量、GPU资源选择最优方案？

## 回答

微调是让预训练大模型适应特定领域或任务的一种技术，不是所有问题的默认答案。**截至 2026-12 核对**：先用 Prompt、Few-shot、检索和工具调用建立可测基线，再比较微调是否在目标任务上带来净收益；不同的 PEFT/全量方案在可训练参数、训练显存、极限质量和部署方式上各有取舍。下面的资源数字都是特定配置的估算，实际以模型结构、序列长度、batch、激活检查点、优化器实现和硬件为准。

### 一、微调方案概览

| 方案 | 可训练参数量 | 显存需求 | 效果 | 训练速度 |
|------|------------|---------|------|---------|
| Full Fine-tuning | 100% | 极高 | 最好 | 最慢 |
| LoRA | 0.1%~1% | 中 | 接近全量 | 快 |
| QLoRA | 0.1%~1% | 低 | 接近LoRA | 中 |
| Prompt Tuning | <0.01% | 极低 | 一般 | 极快 |
| Adapter | 1%~5% | 中 | 较好 | 中 |

### 二、全量微调（Full Fine-tuning）

全量微调更新模型的所有参数。

**显存计算**（以 7B 模型、混合精度 AdamW 为例，数量级估算）：

```
FP16/BF16 权重:       7B × 2 B = 14 GB
FP16/BF16 梯度:       7B × 2 B = 14 GB
FP32 主权重:          7B × 4 B = 28 GB
AdamW 一阶/二阶矩:    7B × 8 B = 56 GB
──────────────────────────────────
仅权重/梯度/优化器 ≈ 112 GB（十进制），尚未计激活值和通信缓冲
```

原稿的 `~88 GB` 漏掉了混合精度常见的 FP32 主权重，且把激活值写成固定的 `~4 GB`。激活值和中间 logits 随序列长度、batch、隐藏维度增长，可用激活检查点（gradient checkpointing）显著降低但会增加重算；ZeRO/FSDP 等分片策略把优化器状态、梯度、参数切到多卡，不是单卡显存公式。**先说“总量多少钱、几张卡、每张卡放哪部分”，再谈能否跑。** 例如 7B 全量微调通常需要远高于 112 GB 的聚合显存余量，4×A100 40GB 也只是可能容纳一部分组合，不能当作普适最低配置。

**问题**：
- 显存需求巨大，7B模型需要4张A100
- 训练时间长，成本高
- 容易过拟合（数据量不足时）
- 灾难性遗忘（忘记预训练知识）

### 三、LoRA（Low-Rank Adaptation）

LoRA的核心思想：模型微调时的权重变化矩阵是低秩的，可以用两个小矩阵的乘积近似。

**原理**：

```
原始权重: W (d×d)
微调变化: ΔW = A × B
  其中 A: d×r, B: r×d, r << d

前向传播: y = (W + ΔW) × x = W × x + A × B × x

可训练参数: 2 × d × r (原始为 d × d)
当 r=8, d=4096: 2×4096×8 = 65536 vs 4096×4096 = 16777216
参数量减少256倍!
```

**Go实现LoRA推理**：

```go
package lora

import (
	"math/rand"
)

type Matrix struct {
	Rows int
	Cols int
	Data []float32
}

func NewMatrix(rows, cols int) *Matrix {
	return &Matrix{
		Rows: rows,
		Cols: cols,
		Data: make([]float32, rows*cols),
	}
}

func (m *Matrix) At(i, j int) float32 {
	return m.Data[i*m.Cols+j]
}

func (m *Matrix) Set(i, j int, v float32) {
	m.Data[i*m.Cols+j] = v
}

func MatMul(a, b *Matrix) *Matrix {
	if a.Cols != b.Rows {
		panic("matrix dimensions mismatch")
	}
	result := NewMatrix(a.Rows, b.Cols)
	for i := 0; i < a.Rows; i++ {
		for j := 0; j < b.Cols; j++ {
			var sum float32
			for k := 0; k < a.Cols; k++ {
				sum += a.At(i, k) * b.At(k, j)
			}
			result.Set(i, j, sum)
		}
	}
	return result
}

func MatAdd(a, b *Matrix) *Matrix {
	result := NewMatrix(a.Rows, a.Cols)
	for i := range a.Data {
		result.Data[i] = a.Data[i] + b.Data[i]
	}
	return result
}

type LoRALayer struct {
	OriginalWeight *Matrix
	Alpha          float32
	Scale          float32
	A              *Matrix
	B              *Matrix
}

func NewLoRALayer(weight *Matrix, rank int, alpha float32) *LoRALayer {
	inDim, outDim := weight.Rows, weight.Cols
	scale := alpha / float32(rank)

	a := NewMatrix(inDim, rank)
	b := NewMatrix(rank, outDim)

	for i := range a.Data {
		a.Data[i] = (rand.Float32()*2 - 1) * 0.01
	}
	// B 保持为 0：初始时 ΔW = 0，训练从基座模型的行为出发。

	return &LoRALayer{
		OriginalWeight: weight,
		Alpha:          alpha,
		Scale:          scale,
		A:              a,
		B:              b,
	}
}

func (l *LoRALayer) Forward(x *Matrix) *Matrix {
	original := MatMul(x, l.OriginalWeight)

	delta := MatMul(l.A, l.B)
	for i := range delta.Data {
		delta.Data[i] *= l.Scale
	}

	adaptation := MatMul(x, delta)

	return MatAdd(original, adaptation)
}

func (l *LoRALayer) MergeWeights() *Matrix {
	delta := MatMul(l.A, l.B)
	for i := range delta.Data {
		delta.Data[i] *= l.Scale
	}
	return MatAdd(l.OriginalWeight, delta)
}

type LoRAModel struct {
	layers map[string]*LoRALayer
}

func NewLoRAModel() *LoRAModel {
	return &LoRAModel{
		layers: make(map[string]*LoRALayer),
	}
}

func (m *LoRAModel) AddLayer(name string, weight *Matrix, rank int, alpha float32) {
	m.layers[name] = NewLoRALayer(weight, rank, alpha)
}

func (m *LoRAModel) GetLayer(name string) (*LoRALayer, bool) {
	l, ok := m.layers[name]
	return l, ok
}

func (m *LoRAModel) TrainableParams() int64 {
	var total int64
	for _, layer := range m.layers {
		total += int64(layer.A.Rows*layer.A.Cols + layer.B.Rows*layer.B.Cols)
	}
	return total
}

func (m *LoRAModel) MergeAll() map[string]*Matrix {
	merged := make(map[string]*Matrix)
	for name, layer := range m.layers {
		merged[name] = layer.MergeWeights()
	}
	return merged
}
```

上面的修正让适配器支持非方阵线性层：若基座权重形状是 `(inDim, outDim)`，则 `A` 为 `(inDim, rank)`、`B` 为 `(rank, outDim)`，`ΔW = scale × A × B`。LoRA 的 `A/B` 初始化、scale 定义、dropout 和哪些模块加适配器，在不同库中有差异（如 PEFT 的 `lora_alpha`/`r`）；这里用 `A` 小随机、`B=0` 保证训练起点等价。示例只覆盖矩阵乘法，不含反向传播、量化反量化、bias、adapter dropout 和多适配器管理。

**LoRA的关键参数**：

| 参数 | 推荐值 | 说明 |
|------|--------|------|
| rank (r) | 8~64 作为起点 | 越大表达能力通常越强但参数越多、过拟合和通信开销风险也上升；用验证集选，不凭大小判断 |
| alpha | 常见起点 `2×r` | 只决定缩放 `alpha/r` 的一部分；学习率、rank、dropout 要联合调 |
| target_modules | 按架构命名 | `q_proj/v_proj` 只是常见起点，很多任务也覆盖 `k_proj/o_proj` 和 MLP；需查具体模型的模块名与显存预算 |

LoRA 适配器可以合并回基座权重以消除推理额外分支，但合并有前提：同一基座上只合并预期适配器，权重布局/量化格式兼容，且合并后做数值和任务回归。多租户同时使用不同适配器时通常不合并，而是由推理引擎管理 adapter 缓存；这种情况下 adapter 加载、切换、量化基座兼容性和批调度会成为新成本。全量微调也不是“数据超过 100K 就必须”：数据量不是唯一决策变量，若 PEFT 在验证集上持续欠拟合且全量微调的收益足以覆盖训练与多版本部署成本，再考虑全量。

### 四、QLoRA

QLoRA在LoRA基础上增加了量化，进一步降低显存需求。

**核心创新（按 QLoRA 论文）**：
1. **4-bit NormalFloat（NF4）**：针对按分块缩放的近似正态权重，在正态假设下接近信息论最优的 4-bit 表示；它是量化数据类型和映射，不是对所有分布、所有任务的通用最优。
2. **双重量化**：对第一层量化常数再次量化。论文报告平均每参数节省约 0.37 bit；节省量依分块大小、常数分布和实现而变。
3. **分页优化器**：借助 CUDA 统一内存管理，在显存紧张时把优化器状态临时分页到 CPU 内存，再按需调回；它是缓解峰值 OOM 的机制，不承诺“不会 OOM”，性能和可用性取决于训练框架、硬件和配置。

**显存对比的数量级示意**（7B 模型；训练长度、batch、beta、检查点开关都会改变结果）：

```
Full FT（混合精度 AdamW）：约 112 GB 起（不含激活/通信）
LoRA（FP16 基座）：基座权重约 14 GB + 激活 + 少量优化器/梯度
QLoRA（4-bit 基座）：基座权重量级约 3.5–4 GB + 激活 + 优化器/临时缓冲
```

因此 QLoRA 的“10 GB 能跑 7B”只在特定模型的层数、序列长度、batch、梯度检查点、compute dtype 等配置下可能成立，不能推成“单张 RTX 4090 一定够”。部署时还要区分训练显存和推理显存：训练用 4-bit 基座 + LoRA，不等于推理也用同样量化方式；合并后的权重、量化方式和推理引擎要分别验证。参考 [LoRA 论文](https://arxiv.org/abs/2106.09685)、[QLoRA 论文](https://arxiv.org/abs/2305.14314) 和 [PEFT LoRA 文档](https://huggingface.co/docs/peft/developer_guides/lora)。

### 五、方案选型决策

```
GPU显存是否充足（≥4×A100）？
├── 是 → 数据量是否很大（>100K）？
│   ├── 是 → Full Fine-tuning
│   └── 否 → LoRA
└── 否 → 是否有单张A100？
    ├── 是 → LoRA
    └── 否 → QLoRA（消费级GPU可用）
```

**数据量与方案的关系**：

| 数据量 | 推荐方案 | 原因 |
|--------|---------|------|
| <1K | Prompt Engineering / Few-Shot | 数据太少，微调容易过拟合 |
| 1K~10K | LoRA / QLoRA | 足够学习领域特征 |
| 10K~100K | LoRA (rank=64) | 增大rank提升表达能力 |
| >100K | Full Fine-tuning | 数据充足，全量微调效果最好 |

### 六、微调数据准备

```go
package finetune

import (
	"encoding/json"
	"fmt"
	"io"
	"os"
	"strings"
)

type TrainingSample struct {
	Messages []Message `json:"messages"`
}

type Message struct {
	Role    string `json:"role"`
	Content string `json:"content"`
}

type Dataset struct {
	Samples []TrainingSample
}

func LoadDataset(path string) (*Dataset, error) {
	file, err := os.Open(path)
	if err != nil {
		return nil, err
	}
	defer file.Close()

	data, err := io.ReadAll(file)
	if err != nil {
		return nil, err
	}

	var samples []TrainingSample
	for lineNo, line := range strings.Split(string(data), "\n") {
		line = strings.TrimSpace(line)
		if line == "" {
			continue
		}
		var s TrainingSample
		if err := json.Unmarshal([]byte(line), &s); err != nil {
			return nil, fmt.Errorf("line %d: %w", lineNo+1, err)
		}
		samples = append(samples, s)
	}

	return &Dataset{Samples: samples}, nil
}

func (d *Dataset) Validate() error {
	for i, s := range d.Samples {
		if len(s.Messages) < 2 {
			return fmt.Errorf("sample %d: must have at least 2 messages", i)
		}
		if s.Messages[0].Role != "system" && s.Messages[0].Role != "user" {
			return fmt.Errorf("sample %d: first message must be system or user", i)
		}
		hasAssistant := false
		for j, m := range s.Messages {
			if m.Role != "system" && m.Role != "user" && m.Role != "assistant" {
				return fmt.Errorf("sample %d: invalid role %q", i, m.Role)
			}
			if m.Role == "assistant" {
				hasAssistant = true
			}
			if j > 0 && m.Role == "system" {
				return fmt.Errorf("sample %d: system message must be first", i)
			}
		}
		if !hasAssistant {
			return fmt.Errorf("sample %d: must contain at least one assistant target", i)
		}
		if s.Messages[len(s.Messages)-1].Role != "assistant" {
			return fmt.Errorf("sample %d: last message must be assistant target", i)
		}
	}
	return nil
}

func (d *Dataset) Stats() {
	roles := make(map[string]int)
	totalTokens := 0
	for _, s := range d.Samples {
		for _, m := range s.Messages {
			roles[m.Role]++
			totalTokens += len(m.Content) / 4
		}
	}
	fmt.Printf("Total samples: %d\n", len(d.Samples))
	fmt.Printf("Estimated tokens: %d\n", totalTokens)
	for role, count := range roles {
		fmt.Printf("  %s messages: %d\n", role, count)
	}
}
```

旧版 `json.Unmarshal(..., s)` 传的是结构体值而不是指针，错误被忽略后样本会被静默跳过；上面改为 `&s` 并在坏行立即报错。`len(content)/4` 只是英文的粗暴估算，中文 UTF-8 字节数和实际子词切分并不对应，不应用于计费、截断或长度上限；生产中用目标模型的 tokenizer 并保留特殊 token 开销。数据校验也应覆盖空内容、相邻同角色消息、工具调用/结果的配对、标签泄漏、PII、重复样本和评估集污染。

### 七、总结

微调方案的选择取决于目标与基线差距、可用数据、训练/服务预算、延迟和许可，而不是只看 GPU 显存和数据条数。

**核心结论**：
1. **先建立基线和验收集**：没有明确指标、允许误差和冻结的测试集，就不知道微调是否值得。
2. **预算受限的任务通常从 LoRA/QLoRA 开始验证**，但不是自动优于其他方案；若任务需要学新知识、大幅改变行为或 PEFT 持续欠拟合，再评估全量微调、继续预训练、检索或工具增强。
3. **QLoRA 降低训练门槛**，但显存取决于模型和训练配置，部署格式/推理成本另算。
4. **数据质量与覆盖面比数量更重要**，但“1000 条高质量胜过 10000 条噪声”只是经验判断，需在 held-out 上验证。
5. **rank=16、alpha=32 只能作为起点**，最终由目标任务、基座、目标模块、学习率和验证集决定。

### 八、上线前的误差与成本对照（截至 2026-12）

| 目标 | 对比 | 必须记录 |
|------|------|----------|
| 任务质量 | 基座直接推理 vs RAG vs LoRA vs 全量（按预算） | 冻结测试集、指标、置信区间、失败样例 |
| 泛化/遗忘 | 目标域提升 vs 通用能力/安全拒答/格式遵循退化 | 分能力回归集、near-duplicate 检查 |
| 训练稳定性 | 不同 seed、rank、alpha、学习率、序列长度、batch | 训练/验证 loss、梯度范数、是否欠拟合/过拟合 |
| 推理经济性 | 未合并 adapter、已合并、量化基座、不同推理引擎 | TTFT、每输出 token 延迟、显存、批次吞吐、可服务 adapter 数 |
| 数据合规 | 训练/评估来源、许可、删除请求 | 数据版本、保留策略、去标识化，文档中不记录密钥 |

**核对来源（截至 2026-12）**：[LoRA](https://arxiv.org/abs/2106.09685)、[QLoRA](https://arxiv.org/abs/2305.14314)、[Hugging Face PEFT](https://huggingface.co/docs/peft/developer_guides/lora)。论文数字针对其模型与实验设置，不能直接外推到任意硬件或 2026 年的新架构。

**常见工具（非排名）**：Hugging Face PEFT 提供 LoRA/QLoRA 等参数高效微调实现；LLaMA-Factory、Axolotl 提供配置驱动的训练流程。具体支持模型、依赖版本和量化后端以对应版本的官方文档为准。

### 相关阅读

- [Embedding 模型训练与评估](/posts/reading/note/quesiton/embedding-model-training/)
- [大模型推理服务优化](/posts/reading/note/quesiton/llm-inference-optimization/)
- [RAG 系统设计](/posts/reading/note/quesiton/rag-system-design/)
