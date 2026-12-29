---
title: "Prompt工程与结构化输出如何保证可靠性"
date: 2026-05-10T19:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["阅读/笔记/问题"]
tags: ["Prompt", "大模型", "golang"]
---

## 问题

大模型输出具有不确定性，如何通过Prompt工程和结构化输出技术保证LLM生成结果的可靠性？如何实现JSON Schema约束、输出校验和自动重试？

## 回答

LLM 是概率模型，同样的输入也可能产生不同输出；但可靠性不能只靠 Prompt。**截至 2026-12 核对**：工程上要把“语法有效 JSON”“符合 Schema”“业务规则成立”“内容事实正确”拆成不同关卡，分别测量、分别重试/降级。下面讨论的是接口模式与数据校验，不把解析成功当成语义正确。

### 一、Prompt工程的核心原则

#### 1.1 结构化Prompt模板

```go
package prompt

import (
	"bytes"
	"text/template"
)

type PromptTemplate struct {
	tmpl *template.Template
}

func NewPromptTemplate(tmplStr string) (*PromptTemplate, error) {
	tmpl, err := template.New("prompt").Parse(tmplStr)
	if err != nil {
		return nil, err
	}
	return &PromptTemplate{tmpl: tmpl}, nil
}

func (p *PromptTemplate) Execute(data map[string]interface{}) (string, error) {
	var buf bytes.Buffer
	if err := p.tmpl.Execute(&buf, data); err != nil {
		return "", err
	}
	return buf.String(), nil
}

const SystemPromptTemplate = `You are a {{.Role}}.

Your responsibilities:
{{range .Responsibilities}}
- {{.}}
{{end}}

Rules you must follow:
1. Always respond in valid JSON format matching the provided schema
2. Never fabricate information not present in the context
3. If you are uncertain, explicitly state your uncertainty
4. Do not include any text outside the JSON structure`
```

#### 1.2 Few-Shot示例

```go
type FewShotExample struct {
	Input  string
	Output string
}

func BuildFewShotPrompt(task string, examples []FewShotExample, query string) string {
	prompt := task + "\n\nExamples:\n"
	for i, ex := range examples {
		prompt += fmt.Sprintf("\nExample %d:\nInput: %s\nOutput: %s", i+1, ex.Input, ex.Output)
	}
	prompt += fmt.Sprintf("\n\nNow process this:\nInput: %s\nOutput:", query)
	return prompt
}
```

### 二、结构化输出

#### 2.1 JSON Schema约束

```go
package structured

import (
	"context"
	"encoding/json"
	"fmt"
	"reflect"
	"strings"
)

type JSONSchema struct {
	Type                 string                    `json:"type"`
	Properties           map[string]SchemaProperty `json:"properties,omitempty"`
	Required             []string                  `json:"required,omitempty"`
	Items                *JSONSchema               `json:"items,omitempty"`
	AdditionalProperties *bool                     `json:"additionalProperties,omitempty"`
}

type SchemaProperty struct {
	Type        string   `json:"type"`
	Description string   `json:"description"`
	Enum        []string `json:"enum,omitempty"`
	Items       *JSONSchema `json:"items,omitempty"`
}

func GenerateSchema(v interface{}) *JSONSchema {
	t := reflect.TypeOf(v)
	if t.Kind() == reflect.Ptr {
		t = t.Elem()
	}
	return generateSchemaFromType(t)
}

func generateSchemaFromType(t reflect.Type) *JSONSchema {
	switch t.Kind() {
	case reflect.Struct:
		falseValue := false
		schema := &JSONSchema{
			Type:                 "object",
			Properties:           make(map[string]SchemaProperty),
			AdditionalProperties: &falseValue,
		}
		for i := 0; i < t.NumField(); i++ {
			field := t.Field(i)
			jsonTag := field.Tag.Get("json")
			if jsonTag == "-" || jsonTag == "" {
				continue
			}
			name := strings.Split(jsonTag, ",")[0]
			prop := SchemaProperty{
				Type:        goTypeToJSONType(field.Type),
				Description: field.Tag.Get("desc"),
			}
			if enum := field.Tag.Get("enum"); enum != "" {
				prop.Enum = strings.Split(enum, "|")
			}
			schema.Properties[name] = prop
			schema.Required = append(schema.Required, name)
		}
		return schema
	case reflect.Slice:
		return &JSONSchema{
			Type:  "array",
			Items: generateSchemaFromType(t.Elem()),
		}
	case reflect.String:
		return &JSONSchema{Type: "string"}
	case reflect.Int, reflect.Int64:
		return &JSONSchema{Type: "integer"}
	case reflect.Float64:
		return &JSONSchema{Type: "number"}
	case reflect.Bool:
		return &JSONSchema{Type: "boolean"}
	default:
		return &JSONSchema{Type: "string"}
	}
}

func goTypeToJSONType(t reflect.Type) string {
	switch t.Kind() {
	case reflect.String:
		return "string"
	case reflect.Int, reflect.Int64:
		return "integer"
	case reflect.Float64:
		return "number"
	case reflect.Bool:
		return "boolean"
	case reflect.Slice:
		return "array"
	case reflect.Struct:
		return "object"
	default:
		return "string"
	}
}
```

这个反射生成器只覆盖教学所需的基本类型；它把所有字段都列为 `required`，没有表达可选字段（常见做法是 `["string","null"]` 或 `anyOf`）、默认值、数值范围、字符串格式、数组长度上限、嵌套 `$defs/$ref` 和递归类型。不同供应商的“严格模式”接受的是 JSON Schema 的一个子集，可能要求对象所有属性都进入 `required`、禁止不支持的组合关键字，遇到不支持的 Schema 会直接拒绝请求（见 [OpenAI Structured Outputs 公告](https://openai.com/index/introducing-structured-outputs-in-the-api/)）。生产中用经过验证的 Schema 库生成，再按目标接口的严格子集测试；不要靠字符串拼接 JSON Schema。

#### 2.2 输出校验与自动重试

```go
type StructuredOutputClient struct {
	llm       LLMClient
	maxRetries int
}

type LLMClient interface {
	Generate(ctx context.Context, messages []Message) (string, error)
}

func NewStructuredOutputClient(llm LLMClient, maxRetries int) *StructuredOutputClient {
	return &StructuredOutputClient{llm: llm, maxRetries: maxRetries}
}

func (c *StructuredOutputClient) GenerateStructured(ctx context.Context, prompt string, schema *JSONSchema, result interface{}) error {
	schemaJSON, _ := json.MarshalIndent(schema, "", "2")

	systemPrompt := fmt.Sprintf(`You must respond with valid JSON that conforms to the following schema:

%s

Important:
- Output ONLY valid JSON, no markdown code blocks, no extra text
- All required fields must be present
- String values must be properly escaped
- Do not include comments in JSON`, string(schemaJSON))

	messages := []Message{
		{Role: "system", Content: systemPrompt},
		{Role: "user", Content: prompt},
	}

	var lastErr error
	for attempt := 0; attempt <= c.maxRetries; attempt++ {
		resp, err := c.llm.Generate(ctx, messages)
		if err != nil {
			return fmt.Errorf("LLM call failed: %w", err)
		}

		cleaned := cleanJSONResponse(resp)

		// 每次尝试解码到新的值，避免失败尝试把半截字段留在 result 中。
		v := reflect.ValueOf(result)
		if v.Kind() != reflect.Ptr || v.IsNil() {
			return fmt.Errorf("result must be a non-nil pointer")
		}
		candidate := reflect.New(v.Elem().Type())
		if err := json.Unmarshal([]byte(cleaned), candidate.Interface()); err != nil {
			lastErr = fmt.Errorf("JSON parse error: %w", err)
			messages = append(messages,
				Message{Role: "assistant", Content: resp},
				Message{Role: "user", Content: fmt.Sprintf("Your previous output was invalid: %v. Output ONLY valid JSON conforming to the schema.", lastErr)},
			)
			continue
		}

		if err := validateResult(candidate.Interface(), schema); err != nil {
			lastErr = fmt.Errorf("schema validation error: %w", err)
			messages = append(messages,
				Message{Role: "assistant", Content: resp},
				Message{Role: "user", Content: fmt.Sprintf("Your previous output failed validation: %v. Output ONLY corrected JSON conforming to the schema.", lastErr)},
			)
			continue
		}

		v.Elem().Set(candidate.Elem())
		return nil
	}

	return fmt.Errorf("failed after %d retries: %w", c.maxRetries, lastErr)
}

func cleanJSONResponse(resp string) string {
	resp = strings.TrimSpace(resp)

	if strings.HasPrefix(resp, "```json") {
		resp = strings.TrimPrefix(resp, "```json")
		resp = strings.TrimSuffix(resp, "```")
	} else if strings.HasPrefix(resp, "```") {
		resp = strings.TrimPrefix(resp, "```")
		resp = strings.TrimSuffix(resp, "```")
	}

	resp = strings.TrimSpace(resp)
	return resp
}

func validateResult(result interface{}, schema *JSONSchema) error {
	data, _ := json.Marshal(result)
	var raw map[string]interface{}
	json.Unmarshal(data, &raw)

	for _, req := range schema.Required {
		if _, ok := raw[req]; !ok {
			return fmt.Errorf("missing required field: %s", req)
		}
	}

	for name, prop := range schema.Properties {
		val, ok := raw[name]
		if !ok {
			continue
		}
		if len(prop.Enum) > 0 {
			strVal, _ := val.(string)
			if !contains(prop.Enum, strVal) {
				return fmt.Errorf("field %s value %q not in enum %v", name, strVal, prop.Enum)
			}
		}
	}

	return nil
}

func contains(slice []string, item string) bool {
	for _, s := range slice {
		if s == item {
			return true
		}
	}
	return false
}
```

### 三、Chain of Thought与Self-Consistency

```go
type CoTGenerator struct {
	llm      LLMClient
	numPaths int
}

func (g *CoTGenerator) GenerateWithSelfConsistency(ctx context.Context, question string) (string, error) {
	var answers []string

	for i := 0; i < g.numPaths; i++ {
		prompt := fmt.Sprintf(`Think step by step to answer the following question. Show your reasoning process.

Question: %s

Let's think step by step:`, question)

		resp, err := g.llm.Generate(ctx, []Message{{Role: "user", Content: prompt}})
		if err != nil {
			continue
		}

		extractPrompt := fmt.Sprintf(`Based on the following reasoning, provide ONLY the final answer (no explanation):

%s

Final answer:`, resp)

		answer, err := g.llm.Generate(ctx, []Message{{Role: "user", Content: extractPrompt}})
		if err != nil {
			continue
		}
		answers = append(answers, strings.TrimSpace(answer))
	}

	if len(answers) == 0 {
		return "", fmt.Errorf("all self-consistency samples failed")
	}
	return majorityVote(answers), nil
}

func majorityVote(answers []string) string {
	counts := make(map[string]int)
	for _, a := range answers {
		counts[a]++
	}

	var best string
	maxCount := 0
	for a, c := range counts {
		if c > maxCount {
			maxCount = c
			best = a
		}
	}
	return best
}
```

### 四、五层防线与各自能保证什么

| 层级 | 做法 | 能保证/不能保证 |
|------|------|------------------|
| Prompt 约束 | 明确角色、任务、字段、单位、缺失值、示例和拒答条件 | 提高遵循概率；不保证每次合法，也不能替代校验 |
| 接口模式 | JSON Mode、函数参数 Schema；能配置 Structured Outputs/严格模式时启用并核对支持的 Schema 子集 | JSON Mode 通常只约束语法；Schema 约束能提高结构与类型遵循，仍不保证字段内容真实、权限正确 |
| 解析与 Schema 校验 | 标准 JSON 解析器、无尾随数据、`DisallowUnknownFields`、完整 JSON Schema 验证器 + 业务规则 | 捕获语法/结构错误；自定义枚举、范围、金额精度、跨字段一致性要另写断言 |
| 重试与修复 | 把实际失败输出与具体错误回给模型，最多有限次；瞬态传输错误独立重试 | 对部分格式错误有效；可能重复相同错误、引入迎合式修改、增加延迟和费用，不能无限重试 |
| 降级与人审 | 重试耗尽后返回可解释错误/人工队列/只读安全状态；不可逆操作暂停 | 保证失败可控；不要随意填默认值冒充成功，也不能把“模型说完成了”当执行结果 |

**截至 2026-12 核对：** OpenAI 的 [Structured Outputs](https://openai.com/index/introducing-structured-outputs-in-the-api/) 与其 API 文档区分 JSON Mode 与严格 Schema 遵循；[Gemini Structured Output](https://ai.google.dev/gemini-api/docs/structured-output)、Anthropic 的 tool use（`input_schema`）也各有自己的模式、支持子集与限制。不要把某家“strict”要求或字段名套到另一家；调用前查所用模型和 API 版本的文档，并用真实请求做 Schema 编译检查。模型名列表会变化，不把文中的旧型号当现状。

### 五、把“可靠”做成可测指标

1. **语法/结构**：`json_parse_success_rate`、`schema_valid_rate`、`unknown_field_rate`。解析成功后仍要验证业务规则，例如金额总和、日期范围、枚举组合、引用存在和跨字段条件。
2. **任务正确性**：字段级精确率/召回率、整条记录完全匹配率、数值容差、拒答/澄清正确率；用人工标注的 held-out 集，不只看结构通过率。数据抽取可报告每字段误差与置信区间。
3. **运行质量**：首次成功率、平均重试次数、重试后成功率、p95 端到端延迟、每次成功结果成本、校验失败分类。对重试率突然升高和相同错误循环告警。
4. **鲁棒性**：空输入、超长输入、缺字段、矛盾输入、HTML/Markdown、不同语言、数字/日期边界、恶意指令、要求输出 Schema 外信息。验证无效输入会拒答或走兜底，不凭空编造。
5. **服务端校验**：来自模型的工具参数在服务器端重新做类型/范围/权限校验；不要 `eval` 或直接拼接 SQL/shell。Schema 只描述形状，不提供授权，也不证明内容符合事实。

**关于 CoT 与 Self-Consistency：** 让模型输出“完整思维过程”并不是正确性的保证，也可能是不可靠的事后解释；生产更常用任务分解、可检查的中间结果、工具验证或模型提供的结构化 reasoning/output 字段。Self-Consistency 是对多条独立采样路径的最终答案做聚合（见 [论文](https://arxiv.org/abs/2203.11171)），适用于答案可离散归一化（数值、选项、短标签）且错误不会完全相关的任务。它要付出 N 倍生成成本，可能把常见错误投票成“多数”，平票/无法归一化时应弃权或交人工；上面的 `majorityVote` 依赖 Go map 遍历，平票结果不稳定，报告中应把平票单列。

### 六、总结

1. **Prompt 层**：模板、清晰字段定义、适量示例、缺失/拒答规则，不堆砌无验证的“保证 JSON”措辞。
2. **接口层**：优先使用能约束 Schema 的原生能力（若有），核对严格模式支持子集；JSON Mode 与 Schema 约束分开理解。
3. **校验层**：严格解析 + 完整 Schema/业务验证 + 权限与服务端校验；示例的反射生成器和 `validateResult` 只做必填/枚举演示，不是完整验证器。
4. **容错层**：把实际失败输出和错误反馈给模型，有上限地重试；传输错误单独处理；失败可降级、留证、可回滚。
5. **评估层**：结构通过率、字段正确率、重试率、延迟与成本同时监控，版本化 Prompt/Schema/模型并维护回归集。

### 相关阅读

- [LLM Agent 工具调用机制](/posts/reading/note/quesiton/llm-agent-tool-calling/)
- [AI 应用评估与可观测性](/posts/reading/note/quesiton/ai-observability-evaluation/)
- [RAG 系统设计](/posts/reading/note/quesiton/rag-system-design/)
