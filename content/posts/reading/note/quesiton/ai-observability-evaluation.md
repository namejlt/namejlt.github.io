---
title: "AI应用评估与可观测性如何设计"
date: 2026-05-10T19:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["阅读/笔记/问题"]
tags: ["AI", "可观测性", "golang"]
---

## 问题

AI应用的输出具有不确定性，如何评估其质量？如何建立可观测性体系来监控LLM调用的延迟、成本、准确率？如何实现自动化的质量评估和告警？

## 回答

AI应用的可观测性比传统软件更重要——传统软件的行为是确定的，而AI应用的输出是概率性的。没有可观测性，AI应用就像一个黑盒，不能发现问题、优化效果和控制系统成本。下面的代码是可运行思路的教学骨架，不是完整可编译包；**截至 2026-12 核对**，生产实现还应遵循 OpenTelemetry 的 GenAI 语义约定（该约定仍在演进，字段以所用版本为准），并把评估结果作为带版本、带采样策略的数据资产管理。

### 一、AI应用可观测性的三大支柱

| 维度 | 关注点 | 指标 |
|------|--------|------|
| 质量 | 输出是否正确 | 准确率、幻觉率、相关性 |
| 性能 | 响应是否及时 | TTFT、TPOT、吞吐 |
| 成本 | 花费是否可控 | Token用量、API费用 |

### 二、LLM调用追踪

```go
package observability

import (
	"context"
	"fmt"
	"sync"
	"time"
)

type LLMSpan struct {
	TraceID    string
	SpanID     string
	ParentID   string
	Model      string
	StartTime  time.Time
	EndTime    time.Time
	InputTokens  int
	OutputTokens int
	Prompt     string
	Completion string
	Status     string
	Error      string
	Metadata   map[string]string
}

type TraceCollector struct {
	mu    sync.Mutex
	spans []LLMSpan
}

func NewTraceCollector() *TraceCollector {
	return &TraceCollector{}
}

func (c *TraceCollector) Record(span LLMSpan) {
	c.mu.Lock()
	defer c.mu.Unlock()
	c.spans = append(c.spans, span)
}

func (c *TraceCollector) GetSpans(traceID string) []LLMSpan {
	c.mu.Lock()
	defer c.mu.Unlock()

	var result []LLMSpan
	for _, s := range c.spans {
		if s.TraceID == traceID {
			result = append(result, s)
		}
	}
	return result
}

type ObservableLLMClient struct {
	inner     LLMClient
	collector *TraceCollector
}

func NewObservableLLMClient(inner LLMClient, collector *TraceCollector) *ObservableLLMClient {
	return &ObservableLLMClient{inner: inner, collector: collector}
}

func (c *ObservableLLMClient) Generate(ctx context.Context, messages []Message) (string, error) {
	span := LLMSpan{
		TraceID:   getTraceID(ctx),
		SpanID:    generateSpanID(),
		StartTime: time.Now(),
		Model:     "default",
		Prompt:    formatMessages(messages),
		Status:    "started",
	}

	resp, err := c.inner.Generate(ctx, messages)

	span.EndTime = time.Now()
	if err != nil {
		span.Status = "error"
		span.Error = err.Error()
	} else {
		span.Status = "success"
		span.Completion = resp
		span.OutputTokens = estimateTokens(resp)
	}

	span.InputTokens = estimateTokens(span.Prompt)
	c.collector.Record(span)

	return resp, err
}
```

### 三、质量评估框架

```go
package observability

type EvaluationMetric struct {
	Name        string
	Description string
	Score       float32
	Reasoning   string
}

type Evaluator interface {
	Evaluate(ctx context.Context, input, output, expected string) (*EvaluationMetric, error)
}

type LLMAsJudgeEvaluator struct {
	llm LLMClient
}

func NewLLMAsJudgeEvaluator(llm LLMClient) *LLMAsJudgeEvaluator {
	return &LLMAsJudgeEvaluator{llm: llm}
}

func (e *LLMAsJudgeEvaluator) Evaluate(ctx context.Context, input, output, expected string) (*EvaluationMetric, error) {
	prompt := fmt.Sprintf(`Evaluate the following AI response on a scale of 0 to 1.

Input: %s
AI Response: %s
Expected Output: %s

Evaluate on these criteria:
1. Relevance (0-1): Is the response relevant to the input?
2. Accuracy (0-1): Is the information correct?
3. Completeness (0-1): Does it cover all aspects?
4. Hallucination (0-1): Does it contain fabricated information? (1 = no hallucination)

Respond in JSON:
{"relevance": 0.0, "accuracy": 0.0, "completeness": 0.0, "hallucination_free": 0.0, "overall": 0.0, "reasoning": "..."}`, input, output, expected)

	resp, err := e.llm.Generate(ctx, []Message{{Role: "user", Content: prompt}})
	if err != nil {
		return nil, err
	}

	var result struct {
		Relevance       float32 `json:"relevance"`
		Accuracy        float32 `json:"accuracy"`
		Completeness    float32 `json:"completeness"`
		HallucinationFree float32 `json:"hallucination_free"`
		Overall         float32 `json:"overall"`
		Reasoning       string  `json:"reasoning"`
	}

	if err := json.Unmarshal([]byte(cleanJSON(resp)), &result); err != nil {
		return nil, fmt.Errorf("parse judge JSON: %w", err)
	}
	if result.Overall < 0 || result.Overall > 1 {
		return nil, fmt.Errorf("judge score out of range: %v", result.Overall)
	}

	return &EvaluationMetric{
		Name:        "llm_judge",
		Description: "LLM-as-Judge evaluation",
		Score:       result.Overall,
		Reasoning:   result.Reasoning,
	}, nil
}

type RuleBasedEvaluator struct{}

func NewRuleBasedEvaluator() *RuleBasedEvaluator {
	return &RuleBasedEvaluator{}
}

func (e *RuleBasedEvaluator) Evaluate(ctx context.Context, input, output, expected string) (*EvaluationMetric, error) {
	// 示例只评估可精确判定的参考答案；真实业务应替换为各自的
	// 确定性断言（字段相等、数字容差、引用命中、必含/禁用项等）。
	if expected == "" {
		return nil, fmt.Errorf("rule-based evaluator requires an expected value")
	}
	var score float32
	got := strings.ToLower(strings.TrimSpace(output))
	want := strings.ToLower(strings.TrimSpace(expected))
	if got != "" {
		switch {
		case got == want:
			score = 1
		case strings.Contains(got, want) || strings.Contains(want, got):
			score = 0.5
		}
	}

	return &EvaluationMetric{
		Name:        "rule_based",
		Description: "Exact/substring reference check; abstention earns no credit",
		Score:       score,
	}, nil
}
```

### 四、指标聚合与监控

```go
package observability

import (
	"sync"
	"sync/atomic"
	"time"
)

type Metrics struct {
	TotalRequests    int64
	SuccessRequests  int64
	FailedRequests   int64
	TotalInputTokens int64
	TotalOutputTokens int64
	TotalLatency     int64
	AvgLatency       float64
	AvgQualityScore  float64
}

type MetricsCollector struct {
	mu             sync.Mutex
	metrics        Metrics
	qualityScores  []float64
	latencyBuckets map[string]int64
	inputCostPerToken  float64
	outputCostPerToken float64
}

func NewMetricsCollector(inputCostPerToken, outputCostPerToken float64) *MetricsCollector {
	return &MetricsCollector{
		inputCostPerToken:  inputCostPerToken,
		outputCostPerToken: outputCostPerToken,
		latencyBuckets:     make(map[string]int64),
	}
}

func (m *MetricsCollector) RecordRequest(success bool, inputTokens, outputTokens int, latency time.Duration, qualityScore float64) {
	m.mu.Lock()
	defer m.mu.Unlock()

	atomic.AddInt64(&m.metrics.TotalRequests, 1)
	if success {
		atomic.AddInt64(&m.metrics.SuccessRequests, 1)
	} else {
		atomic.AddInt64(&m.metrics.FailedRequests, 1)
	}

	atomic.AddInt64(&m.metrics.TotalInputTokens, int64(inputTokens))
	atomic.AddInt64(&m.metrics.TotalOutputTokens, int64(outputTokens))
	atomic.AddInt64(&m.metrics.TotalLatency, int64(latency))

	if qualityScore > 0 {
		m.qualityScores = append(m.qualityScores, qualityScore)
	}

	bucket := latencyBucket(latency)
	m.latencyBuckets[bucket]++
}

func (m *MetricsCollector) GetMetrics() Metrics {
	m.mu.Lock()
	defer m.mu.Unlock()

	metrics := m.metrics
	if metrics.TotalRequests > 0 {
		metrics.AvgLatency = float64(metrics.TotalLatency) / float64(metrics.TotalRequests) / float64(time.Millisecond)
	}

	if len(m.qualityScores) > 0 {
		var sum float64
		for _, s := range m.qualityScores {
			sum += s
		}
		metrics.AvgQualityScore = sum / float64(len(m.qualityScores))
	}

	return metrics
}

func (m *MetricsCollector) GetCost() float64 {
	m.mu.Lock()
	defer m.mu.Unlock()

	return float64(m.metrics.TotalInputTokens)*m.inputCostPerToken +
		float64(m.metrics.TotalOutputTokens)*m.outputCostPerToken
}

func latencyBucket(d time.Duration) string {
	ms := d.Milliseconds()
	switch {
	case ms < 100:
		return "<100ms"
	case ms < 500:
		return "100-500ms"
	case ms < 1000:
		return "500ms-1s"
	case ms < 3000:
		return "1-3s"
	default:
		return ">3s"
	}
}
```

### 五、告警系统

```go
type AlertRule struct {
	Name      string
	Condition func(metrics Metrics) bool
	Severity  string
	Message   string
}

type AlertManager struct {
	rules   []AlertRule
	channel chan Alert
}

type Alert struct {
	Rule      AlertRule
	Timestamp time.Time
	Metrics   Metrics
}

func NewAlertManager() *AlertManager {
	return &AlertManager{
		channel: make(chan Alert, 100),
	}
}

func (a *AlertManager) AddRule(rule AlertRule) {
	a.rules = append(a.rules, rule)
}

func (a *AlertManager) Check(metrics Metrics) {
	for _, rule := range a.rules {
		if rule.Condition(metrics) {
			a.channel <- Alert{
				Rule:      rule,
				Timestamp: time.Now(),
				Metrics:   metrics,
			}
		}
	}
}

func (a *AlertManager) Alerts() <-chan Alert {
	return a.channel
}

func DefaultAlertRules() []AlertRule {
	return []AlertRule{
		{
			Name:     "high_error_rate",
			Severity: "critical",
			Message:  "Error rate exceeds 10%",
			Condition: func(m Metrics) bool {
				if m.TotalRequests == 0 {
					return false
				}
				return float64(m.FailedRequests)/float64(m.TotalRequests) > 0.1
			},
		},
		{
			Name:     "high_latency",
			Severity: "warning",
			Message:  "Average latency exceeds 3 seconds",
			Condition: func(m Metrics) bool {
				return m.AvgLatency > 3000
			},
		},
		{
			Name:     "low_quality",
			Severity: "warning",
			Message:  "Average quality score below 0.7",
			Condition: func(m Metrics) bool {
				return m.AvgQualityScore > 0 && m.AvgQualityScore < 0.7
			},
		},
		{
			Name:     "cost_spike",
			Severity: "warning",
			Message:  "Token usage spike detected",
			Condition: func(m Metrics) bool {
				return m.TotalInputTokens+m.TotalOutputTokens > 1000000
			},
		},
	}
}
```

### 六、可观测性架构

```
LLM调用 → Span记录 → TraceCollector → 指标聚合 → 告警检测
                ↓                        ↓
            日志存储                   仪表盘
                ↓                        ↓
            质量评估 → Evaluator → 质量分数 → 趋势分析
```

### 七、总结

AI应用可观测性的核心是**"让黑盒变白盒"**：

1. **追踪**：记录每次LLM调用的完整信息
2. **评估**：自动化评估输出质量（LLM-as-Judge + 规则）
3. **监控**：实时聚合延迟、成本、质量指标
4. **告警**：异常时及时通知（错误率、延迟、质量、成本）
5. **迭代**：基于数据持续优化Prompt和系统

**行业实践**：
- **LangSmith**：LangChain的可观测性平台
- **Helicone**：LLM调用监控和缓存
- **Arize AI**：ML可观测性平台
- **Weights & Biases Weave**：LLM实验追踪

> 产品名称仅作类别示例，功能与计费会变化，选型时查当时官方文档。上面的告警代码也有两个典型问题：用进程启动以来的累计平均延迟/错误率会掩盖刚刚发生的故障；向有界 channel 直接发送会阻塞请求路径。生产中应使用**带时间窗的指标**（直方图算 p50/p95/p99，并用足够样本量）、可丢弃/去重的告警队列，以及基于错误预算的燃烧率告警。

### 八、把示例改成可上线口径的六项修正

1. **先定义“好”再埋点。** 每个场景写清可接受答案、必须拒答的条件、允许的来源和严重错误。把离线黄金集、线上抽样、用户反馈分开统计；不要用一个 `quality` 分数混合“格式正确”“事实正确”“有帮助”。
2. **评估器分层。** 规则/程序断言优先覆盖可验证部分（字段、工具执行结果、引用是否存在）；语义质量再用 LLM-as-Judge。Judge 要在人工标注的一小批样本上校准，并检查位置偏差、长度偏差、自偏好以及评分漂移（见 [LLM-as-a-Judge 论文](https://arxiv.org/abs/2306.05685)）。关键结论采用人工复核，Judge 输出只当信号，不当事实。
3. **统计口径。** 记录 `TTFT`（首 token）、每输出 token 时间（常以 TPOT 或 ITL 表示，需注明定义）、端到端时延和有效吞吐；同时报请求级与 token 级分布，而不是只报平均。按模型、版本、租户、任务类型、缓存命中、输入/输出长度分层，避免辛普森悖论。
4. **成本拆分。** 输入、输出、缓存输入、缓存写入、推理 token 的单价往往不同，且价格随模型版本变化。按“供应商账单可对账”的维度记录用量，至少保留 `model_version`、输入/输出 token、缓存类别、重试次数和调用方；不要用一个混在一起的 `costPerToken` 估算所有调用。
5. **采样与隐私。** 全量记录元数据、内容按比例采样；Prompt/输出在入库前脱敏、加密并设保留期，支持按租户删除。Judge 调用同样有数据出境、成本和速率限制问题。Trace 中记录内容哈希、长度和采样标记，便于复现实验而不把敏感原文永久落盘。
6. **告警看症状。** 对用户可见的失败率、延迟 SLO、成本预算和关键任务成功率设多窗口燃烧率告警；把“模型变更后质量下降”设为发布门禁（同一评测集、同一解码参数、配对比较），而不是等累计均值变化后才发现。可参考 [Google SRE Workbook：Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)。

### 九、可重复的最小验证

1. 从真实流量分层抽 200–500 条，覆盖常见、边界、对抗与应拒答请求；冻结一份版本化评测集，另留一份不参与调参的测试集。
2. 每条样本保留输入、上下文版本、期望或评分 rubric、引用证据和标注人。随机抽 50–100 条双人标注，先测标注一致性，再测 Judge 与人工的一致性、校准误差和排序相关性。
3. 让 Judge 对同一对回答交换 A/B 顺序跑两次，统计位置翻转率；对故意更长但信息量相同的回答测长度偏差；换一个 Judge 模型复核结论。
4. 发布前跑配对 A/B（旧 Prompt/模型 vs 新版本），报告差值、置信区间与分任务结果，不只报一个平均分。线上先小流量影子或金丝雀，观察错误率、拒答率、投诉、成本与延迟。
5. 对结构化输出另测“语法通过率、Schema 通过率、业务校验通过率、重试后成功率”；这些指标与语义正确率分开，避免把 `json.Unmarshal` 成功当成答案正确。

**核对来源（截至 2026-12）**： [OpenTelemetry GenAI 属性](https://opentelemetry.io/docs/specs/semconv/registry/attributes/gen-ai/)、[Google SRE Workbook](https://sre.google/workbook/alerting-on-slos/)、[MT-Bench / LLM-as-a-Judge](https://arxiv.org/abs/2306.05685)。语义约定和平台功能仍在变更，落地时锁定所用 SDK/文档版本。

### 相关阅读

- [Agent 工具调用机制](/posts/reading/note/quesiton/llm-agent-tool-calling/)
- [RAG 系统设计与评估](/posts/reading/note/quesiton/rag-system-design/)
- [分布式追踪系统设计](/posts/reading/note/quesiton/distributed-tracing-design/)
