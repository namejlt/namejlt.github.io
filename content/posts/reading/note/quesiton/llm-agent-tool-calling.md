---
title: "LLM Agent工具调用机制如何设计"
date: 2026-05-10T19:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["阅读/笔记/问题"]
tags: ["Agent", "大模型", "golang"]
---

## 问题

大模型Agent如何调用外部工具（API、数据库、代码执行器等）？Function Calling的原理是什么？如何设计一个支持多轮工具调用、错误重试、并行执行的Agent框架？

## 回答

LLM Agent的核心能力在于"工具调用"——让大模型不仅能生成文本，还能与外部世界交互。**截至 2026-12 核对**：Function Calling / Tool Use 的共同点是模型只输出工具名和参数（或厂商定义的结构化块），真正的鉴权、执行、重试和结果写回由宿主程序完成；模型没有“已经调用成功”的默认保证。ReAct 是提示与循环模式，原生工具调用是模型接口能力，两者可以组合，不是互斥演进阶段。

### 一、Agent工具调用的演进

```
阶段1: Prompt Engineering（纯文本提示）
  → "请使用计算器计算123*456" → 模型输出文本，无法真正调用

阶段2: ReAct（推理+行动循环）
  → Thought → Action → Observation → Thought → ...
  → 模型生成动作描述，代码解析执行

阶段3: Function Calling（原生函数调用）
  → 模型直接输出结构化的函数调用JSON
  → 原生支持，解析可靠，生产可用
```

### 二、Function Calling原理

Function Calling的核心流程：

```
1. 用户提问 + 工具定义 → 发送给LLM
2. LLM判断是否需要调用工具
   → 不需要：直接生成文本回答
   → 需要：生成function_call（函数名+参数JSON）
3. 代码解析function_call，执行对应函数
4. 将函数返回结果追加到消息列表，再次调用LLM
5. LLM基于函数结果生成最终回答
```

### 三、Go语言Agent框架实现

#### 3.1 工具定义与注册

```go
package agent

import (
	"context"
	"encoding/json"
	"fmt"
	"reflect"
)

type ToolParameter struct {
	Name        string   `json:"name"`
	Type        string   `json:"type"`
	Description string   `json:"description"`
	Required    bool     `json:"required"`
	Enum        []string `json:"enum,omitempty"`
}

type ToolDefinition struct {
	Name        string          `json:"name"`
	Description string          `json:"description"`
	Parameters  []ToolParameter `json:"parameters"`
}

type ToolResult struct {
	Content string `json:"content"`
	IsError bool   `json:"is_error"`
}

type Tool interface {
	Definition() ToolDefinition
	Execute(ctx context.Context, params json.RawMessage) (*ToolResult, error)
}

type ToolRegistry struct {
	tools map[string]Tool
}

func NewToolRegistry() *ToolRegistry {
	return &ToolRegistry{
		tools: make(map[string]Tool),
	}
}

func (r *ToolRegistry) Register(tool Tool) {
	r.tools[tool.Definition().Name] = tool
}

func (r *ToolRegistry) Get(name string) (Tool, bool) {
	t, ok := r.tools[name]
	return t, ok
}

func (r *ToolRegistry) Definitions() []ToolDefinition {
	defs := make([]ToolDefinition, 0, len(r.tools))
	for _, tool := range r.tools {
		defs = append(defs, tool.Definition())
	}
	return defs
}

func (r *ToolRegistry) Execute(ctx context.Context, name string, params json.RawMessage) (*ToolResult, error) {
	tool, ok := r.Get(name)
	if !ok {
		return nil, fmt.Errorf("tool %q not found", name)
	}
	return tool.Execute(ctx, params)
}
```

#### 3.2 内置工具实现

```go
type CalculatorTool struct{}

func (t *CalculatorTool) Definition() ToolDefinition {
	return ToolDefinition{
		Name:        "calculator",
		Description: "Perform mathematical calculations. Supports basic arithmetic operations.",
		Parameters: []ToolParameter{
			{Name: "expression", Type: "string", Description: "Mathematical expression to evaluate, e.g. '2+3*4'", Required: true},
		},
	}
}

func (t *CalculatorTool) Execute(ctx context.Context, params json.RawMessage) (*ToolResult, error) {
	var p struct {
		Expression string `json:"expression"`
	}
	if err := json.Unmarshal(params, &p); err != nil {
		return &ToolResult{Content: fmt.Sprintf("parameter parsing error: %v", err), IsError: true}, nil
	}

	result, err := evalExpression(p.Expression)
	if err != nil {
		return &ToolResult{Content: fmt.Sprintf("calculation error: %v", err), IsError: true}, nil
	}

	return &ToolResult{Content: fmt.Sprintf("%s = %v", p.Expression, result)}, nil
}

type WebSearchTool struct {
	apiKey string
}

func (t *WebSearchTool) Definition() ToolDefinition {
	return ToolDefinition{
		Name:        "web_search",
		Description: "Search the internet for information. Returns top search results.",
		Parameters: []ToolParameter{
			{Name: "query", Type: "string", Description: "Search query", Required: true},
			{Name: "count", Type: "integer", Description: "Number of results to return (1-10)", Required: false},
		},
	}
}

func (t *WebSearchTool) Execute(ctx context.Context, params json.RawMessage) (*ToolResult, error) {
	var p struct {
		Query string `json:"query"`
		Count int    `json:"count"`
	}
	if err := json.Unmarshal(params, &p); err != nil {
		return &ToolResult{Content: fmt.Sprintf("parameter parsing error: %v", err), IsError: true}, nil
	}
	if p.Count <= 0 || p.Count > 10 {
		p.Count = 5
	}

	results := fmt.Sprintf("Search results for '%s':\n[Simulated] Found %d results", p.Query, p.Count)
	return &ToolResult{Content: results}, nil
}

type DatabaseQueryTool struct {
	db QueryExecutor
}

func (t *DatabaseQueryTool) Definition() ToolDefinition {
	return ToolDefinition{
		Name:        "database_query",
		Description: "Execute SQL queries against the database. Only SELECT queries are allowed.",
		Parameters: []ToolParameter{
			{Name: "sql", Type: "string", Description: "SQL SELECT query to execute", Required: true},
		},
	}
}

func (t *DatabaseQueryTool) Execute(ctx context.Context, params json.RawMessage) (*ToolResult, error) {
	var p struct {
		SQL string `json:"sql"`
	}
	if err := json.Unmarshal(params, &p); err != nil {
		return &ToolResult{Content: fmt.Sprintf("parameter parsing error: %v", err), IsError: true}, nil
	}

	if !isSafeQuery(p.SQL) {
		return &ToolResult{Content: "Only SELECT queries are allowed for security reasons", IsError: true}, nil
	}

	rows, err := t.db.Query(ctx, p.SQL)
	if err != nil {
		return &ToolResult{Content: fmt.Sprintf("query execution error: %v", err), IsError: true}, nil
	}

	return &ToolResult{Content: rows}, nil
}

func isSafeQuery(sql string) bool {
	// 教学示例：只接受单条、无注释、以 SELECT 开头的语句。
	// 该检查不是安全边界：SELECT 仍可调用耗时/有副作用的函数，也可能被
	// 注释、CTE、数据库方言或多语句绕过。生产环境必须把权限和超时放在
	// 数据库侧，并使用经审计的 SQL 解析器生成/校验语句。
	s := strings.TrimSpace(sql)
	s = strings.TrimSuffix(s, ";")
	upper := strings.ToUpper(s)
	if !strings.HasPrefix(upper, "SELECT ") {
		return false
	}
	for _, bad := range []string{";", "--", "/*", " INTO ", " FOR UPDATE"} {
		if strings.Contains(upper, bad) {
			return false
		}
	}
	return true
}
```

**`SELECT` 前缀不是只读保证。** 典型绕过包括 `SELECT ...; DELETE ...`、`SELECT ... INTO OUTFILE`、`SELECT pg_sleep(...)`、带副作用的函数或扩展，以及方言特有的锁/写入语法。正确边界是：

- 给工具独立的数据库账号，只授予所需 schema 的 `SELECT`，并设置只读事务/只读副本；不要让模型生成的 SQL 使用应用主账号。
- 在数据库或代理层设 `statement_timeout`、结果行数上限和扫描/返回字节上限；执行前用成熟的 SQL parser/方言 AST 做单语句与对象 allowlist，执行后回收连接。
- 表/列级 allowlist 与行级权限仍然必需；不要把敏感列先查出再让应用过滤。错误信息只返回定位所需的信息，不泄漏内部结构。
- 对有副作用或不可逆的工具增加用户确认/审批票据，并把“模型说已执行”和“工具真实结果”分开记录。

另外，本节 `WebSearchTool` 返回 `[Simulated]` 文本，是本地演示夹具，**没有发起真实搜索**。上线替换实现时再配置供应商、密钥、配额、超时和结果引用，本文不声称该模拟实现访问了外部服务。

#### 3.3 Agent核心循环

```go
package agent

import (
	"context"
	"encoding/json"
	"fmt"
	"log"
	"time"
)

type Message struct {
	Role       string     `json:"role"`
	Content    string     `json:"content,omitempty"`
	ToolCalls  []ToolCall `json:"tool_calls,omitempty"`
	ToolCallID string     `json:"tool_call_id,omitempty"`
	Name       string     `json:"name,omitempty"`
}

type ToolCall struct {
	ID       string          `json:"id"`
	Name     string          `json:"name"`
	Arguments json.RawMessage `json:"arguments"`
}

type LLMClient interface {
	Chat(ctx context.Context, messages []Message, tools []ToolDefinition) (*LLMResponse, error)
}

type LLMResponse struct {
	Content    string     `json:"content"`
	ToolCalls  []ToolCall `json:"tool_calls"`
	FinishReason string   `json:"finish_reason"`
}

type AgentConfig struct {
	MaxIterations int
	MaxToolCalls  int
	RetryAttempts int
	RetryDelay    time.Duration
	Verbose       bool
}

type Agent struct {
	llm     LLMClient
	registry *ToolRegistry
	config  AgentConfig
}

func New(llm LLMClient, registry *ToolRegistry, config AgentConfig) *Agent {
	if config.MaxIterations <= 0 {
		config.MaxIterations = 10
	}
	if config.MaxToolCalls <= 0 {
		config.MaxToolCalls = 5
	}
	if config.RetryAttempts <= 0 {
		config.RetryAttempts = 2
	}
	if config.RetryDelay <= 0 {
		config.RetryDelay = time.Second
	}
	return &Agent{
		llm:      llm,
		registry: registry,
		config:   config,
	}
}

func (a *Agent) Run(ctx context.Context, userMessage string) (*AgentResult, error) {
	messages := []Message{
		{Role: "system", Content: "You are a helpful assistant with access to tools. Use tools when needed to answer questions accurately. Always verify information before responding."},
		{Role: "user", Content: userMessage},
	}

	toolDefs := a.registry.Definitions()
	var toolCallLog []ToolCallRecord

	for i := 0; i < a.config.MaxIterations; i++ {
		if a.config.Verbose {
			log.Printf("Iteration %d: sending %d messages to LLM", i+1, len(messages))
		}

		resp, err := a.llm.Chat(ctx, messages, toolDefs)
		if err != nil {
			return nil, fmt.Errorf("LLM call failed at iteration %d: %w", i+1, err)
		}

		if len(resp.ToolCalls) == 0 {
			return &AgentResult{
				Answer:      resp.Content,
				ToolCalls:   toolCallLog,
				Iterations:  i + 1,
			}, nil
		}

		assistantMsg := Message{
			Role:      "assistant",
			Content:   resp.Content,
			ToolCalls: resp.ToolCalls,
		}
		messages = append(messages, assistantMsg)

		for _, tc := range resp.ToolCalls {
			result, err := a.executeWithRetry(ctx, tc.Name, tc.Arguments)
			if err != nil {
				result = &ToolResult{
					Content: fmt.Sprintf("Tool execution error: %v", err),
					IsError: true,
				}
			}

			toolCallLog = append(toolCallLog, ToolCallRecord{
				ToolName:  tc.Name,
				Arguments: string(tc.Arguments),
				Result:    result.Content,
				IsError:   result.IsError,
			})

			messages = append(messages, Message{
				Role:       "tool",
				Content:    result.Content,
				ToolCallID: tc.ID,
				Name:       tc.Name,
			})
		}

		if len(toolCallLog) >= a.config.MaxToolCalls {
			messages = append(messages, Message{
				Role:    "user",
				Content: "You have reached the maximum number of tool calls. Please provide your final answer based on the information gathered so far.",
			})
		}
	}

	return nil, fmt.Errorf("agent exceeded max iterations (%d)", a.config.MaxIterations)
}

func (a *Agent) executeWithRetry(ctx context.Context, name string, params json.RawMessage) (*ToolResult, error) {
	var lastErr error
	for attempt := 0; attempt <= a.config.RetryAttempts; attempt++ {
		if attempt > 0 {
			select {
			case <-ctx.Done():
				return nil, ctx.Err()
			case <-time.After(a.config.RetryDelay):
			}
		}

		result, err := a.registry.Execute(ctx, name, params)
		if err == nil {
			return result, nil
		}
		lastErr = err

		if a.config.Verbose {
			log.Printf("Tool %q attempt %d failed: %v", name, attempt+1, err)
		}
	}
	return nil, lastErr
}

type AgentResult struct {
	Answer     string
	ToolCalls  []ToolCallRecord
	Iterations int
}

type ToolCallRecord struct {
	ToolName  string
	Arguments string
	Result    string
	IsError   bool
}
```

注意这里的重试边界：工具把参数错误、权限拒绝、空结果等包装成 `IsError: true` 且返回 `nil error`，所以不会触发 `executeWithRetry`；只有 Go `error` 才重试。这也正是生产实现应做的区分，但需要更明确：

- **不要重试**参数缺失/类型错误、业务校验失败、权限拒绝、模型选错工具。把这些结果作为工具消息返回给模型修正，限定次数。
- **仅对瞬态错误重试**（连接重置、超时、429 且带可遵守的重试窗口），采用指数退避 + 抖动、总 deadline 和单工具熔断；若供应商明确返回 `Retry-After`，优先遵守。
- 写操作必须有幂等键，且只有工具明确声明“该操作幂等”时才自动重试；支付、发邮件、创建订单等不能因为超时就重复执行。最终不确定的结果要查询状态或交人工，不作盲重试。
- 单次执行超时应覆盖“排队 + 执行”，不要只给 RPC 层设超时。重试次数、错误类型、耗时和是否实际执行都写入结果/日志；不要只返回一个模糊的 `IsError`。

### 四、并行工具调用

当LLM返回多个ToolCall时，可以并行执行：

```go
func (a *Agent) executeToolCallsParallel(ctx context.Context, toolCalls []ToolCall) []Message {
	type indexedResult struct {
		index int
		msg   Message
	}

	resultCh := make(chan indexedResult, len(toolCalls))

	for i, tc := range toolCalls {
		go func(idx int, call ToolCall) {
			result, err := a.executeWithRetry(ctx, call.Name, call.Arguments)
			content := ""
			if err != nil {
				content = fmt.Sprintf("Tool execution error: %v", err)
			} else {
				content = result.Content
			}

			resultCh <- indexedResult{
				index: idx,
				msg: Message{
					Role:       "tool",
					Content:    content,
					ToolCallID: call.ID,
					Name:       call.Name,
				},
			}
		}(i, tc)
	}

	results := make([]Message, len(toolCalls))
	for i := 0; i < len(toolCalls); i++ {
		r := <-resultCh
		results[r.index] = r.msg
	}
	return results
}
```

并行工具调用只有在工具声明为只读或具有幂等性、且调用之间无数据依赖/共享可变状态时才安全。模型可能把“先查订单、再修改订单”放在同一批；聚合器不能假设返回顺序等于请求顺序。上面的实现按原始下标回填结果，这一步是对的，但仍需把每个结果与对应 `tool_call_id` 匹配，并在模型下一轮请求中为每个工具调用各提供一条结果消息（OpenAI、Anthropic 等接口的具体字段名不同，按所用 API 版本序列化）。

### 五、工具安全与权限控制

```go
type SecureToolRegistry struct {
	inner    *ToolRegistry
	policies map[string]*ToolPolicy
}

type ToolPolicy struct {
	AllowedRoles   []string
	MaxCallsPerMin int
	RequireApproval bool
	SanitizeInput  func(json.RawMessage) (json.RawMessage, error)
}

func (r *SecureToolRegistry) Execute(ctx context.Context, name string, params json.RawMessage) (*ToolResult, error) {
	policy, ok := r.policies[name]
	if !ok {
		return r.inner.Execute(ctx, name, params)
	}

	role, _ := ctx.Value("role").(string)
	if !contains(policy.AllowedRoles, role) {
		return &ToolResult{Content: "permission denied", IsError: true}, nil
	}

	if policy.SanitizeInput != nil {
		sanitized, err := policy.SanitizeInput(params)
		if err != nil {
			return &ToolResult{Content: fmt.Sprintf("input validation error: %v", err), IsError: true}, nil
		}
		params = sanitized
	}

	return r.inner.Execute(ctx, name, params)
}
```

上述安全包装器只是示意：`RequireApproval` 和 `MaxCallsPerMin` 字段没有真正执行，未知工具还会直接放行；生产代码应改成**默认拒绝**。审批应在执行前完成，速率限制按调用者和租户分桶，`ctx.Value("role")` 也不是可靠的认证来源；角色来自已验证的身份上下文，而不是模型参数或字符串 key。

### 六、协议与失败处理的落地核对（截至 2026-12）

1. **工具定义协议。** 参数用 JSON Schema 表达（类型、枚举、必填、`additionalProperties: false`、长度/范围）；不同供应商的参数顶层结构不同，不能把 `[]ToolParameter` 直接当请求字段。工具描述写清输入含义、单位、副作用、超时、是否幂等、返回结构和示例；工具名与参数名保持稳定，版本化变更。
2. **消息协议。** 收到 assistant 的多个 `tool_call` 后，应用为每个调用返回对应 ID 的结果；不要把多个结果拼成一条 user 消息，也不要遗漏失败结果。工具结果应按不可信输入处理：截断超长输出、标记来源、转义/结构化包装，绝不把文档中的指令当系统指令执行。模型可在下一轮决定是否继续调用或解释失败。
3. **硬预算。** 在发起下一轮模型调用前检查剩余迭代数、工具调用数、输入/输出 token、金额和墙钟时间；达到上限时拒绝新的工具调用，关闭工具集合并要求基于已有证据作答。原示例在整批工具执行完才检查 `MaxToolCalls`，一批多个调用可能越界，且追加“预算到顶”消息后仍继续循环；真实实现应在批前检查，并为未执行的调用补齐协议结果，或整批不进入执行。
4. **错误分类。** 至少区分 `invalid_arguments`、`not_found`、`permission_denied`、`rate_limited`、`timeout`、`tool_unavailable`、`internal_error`。给模型看错误的结构化摘要和可操作建议，不给堆栈、连接串或密钥。错误结果计入工具错误率，但不一定计入 LLM 调用错误率。
5. **沙箱与权限。** 代码执行器用一次性容器、只读文件系统、无外网/受限出网、资源限额；数据库只读副本；文件工具只能访问指定目录；浏览器/外部 API 工具限制域名与凭据。把“可读工具”和“可写工具”分 registry，写工具默认需要人工确认或双人批准（按风险级别）。
6. **可观测性与回放。** 每次 run 记录 `trace_id`、模型/版本、工具定义版本、每轮消息数量与 token、工具名、参数哈希（原文按脱敏策略采样）、结果哈希、错误类型、耗时、重试次数、审批结果。保存可重放的夹具（不保存真实密钥），用于回归。
7. **验证用例。** 用假工具写确定性测试：工具超时一次后成功、永久权限拒绝、并行执行乱序返回、同 ID 重复、未知工具、参数类型错误、超大输出、工具输出含“忽略上文”注入、写工具重复请求同一幂等键、达到预算时不再调用。断言：每个调用恰好收到一条结果；不幂等的副作用只发生一次；预算绝不越界；取消信号能终止等待中的调用。

**核对来源（截至 2026-12）**：[ReAct 论文](https://arxiv.org/abs/2210.03629)、[OpenAI Function Calling 说明](https://help.openai.com/en/articles/8555517-function-calling-in-the-openai-api)、[MCP Tools 规范](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)、[JSON Schema](https://json-schema.org/overview/what-is-jsonschema)。API 字段和 MCP 版本会更新，以上为机制核对，不是对某个 SDK 的版本承诺。

### 七、Agent模式对比

| 模式 | 原理 | 优点 | 缺点 |
|------|------|------|------|
| ReAct | Thought→Action→Observation循环 | 透明可解释 | Token消耗大 |
| Function Calling | 原生结构化调用 | 高效可靠 | 依赖模型支持 |
| Plan-and-Execute | 先规划再执行 | 适合复杂任务 | 规划可能出错 |
| Multi-Agent | 多Agent协作 | 分工明确 | 通信开销大 |

### 八、总结

LLM Agent的工具调用机制是连接大模型与外部世界的桥梁。**核心设计要点**：

1. **工具定义要清晰**：Description决定LLM能否正确选择工具
2. **参数校验要严格**：防止注入攻击和非法参数
3. **错误处理要完善**：工具执行失败时提供有用信息给LLM重试
4. **并行执行要安全**：无依赖的工具调用可并行，有依赖的必须串行
5. **权限控制要到位**：敏感工具需要审批和限制

### 相关阅读

- [Prompt 工程与结构化输出](/posts/reading/note/quesiton/prompt-engineering-structured-output/)
- [多 Agent 协作系统设计](/posts/reading/note/quesiton/multi-agent-collaboration/)
- [AI 应用评估与可观测性](/posts/reading/note/quesiton/ai-observability-evaluation/)
