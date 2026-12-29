---
title: "多Agent协作系统如何设计"
date: 2026-05-10T19:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["阅读/笔记/问题"]
tags: ["Agent", "多Agent", "golang"]
---

## 问题

单个Agent的能力有限，复杂任务需要多个Agent协作完成。多Agent系统的编排模式有哪些？如何设计Agent间的通信、任务分配和冲突解决机制？如何用Go实现一个多Agent协作框架？

## 回答

多 Agent 系统（Multi-Agent System, MAS）把任务分给多个角色或独立上下文执行，再通过消息、共享状态或图式工作流汇合结果。**截至 2026-12 核对**：多 Agent 不是单 Agent 的必然升级。Anthropic 的工程建议是先用最简单的单 Agent，只有任务可独立并行、上下文隔离或需要不同工具/权限时才拆分；[Why Do Multi-Agent LLM Systems Fail?](https://arxiv.org/abs/2503.13657) 也发现多 Agent 在部分基准上的收益有限，并系统归纳了规格、协调和验证类失败。先定义任务的可并行性、共享状态和验证方式，再选拓扑。

### 一、多Agent协作模式

#### 1.1 顺序模式（Pipeline）

```
用户 → Agent1(分析) → Agent2(规划) → Agent3(执行) → Agent4(审查) → 结果
```

适合流程明确的任务，如代码开发（需求分析→设计→编码→测试）。

#### 1.2 并行模式（MapReduce）

```
用户 → Agent1(子任务1) ─┐
     → Agent2(子任务2) ─┤→ 汇总Agent → 结果
     → Agent3(子任务3) ─┘
```

适合可独立执行的子任务，如多文档摘要、多角度分析。

#### 1.3 辩论模式（Debate）

```
用户 → AgentA(正方) → AgentB(反方) → AgentC(裁判) → 结果
           ↑__________________________|
              (多轮辩论)
```

适合需要多角度思考的决策任务。

#### 1.4 层级模式（Hierarchical）

```
         Supervisor Agent
        /       |        \
   Worker1  Worker2   Worker3
```

Supervisor负责任务分解和分配，Worker负责执行。

### 二、Go语言多Agent框架实现

```go
package multiagent

import (
	"context"
	"encoding/json"
	"fmt"
	"sync"
)

type AgentMessage struct {
	From      string          `json:"from"`
	To        string          `json:"to"`
	Content   string          `json:"content"`
	Type      string          `json:"type"`
	Metadata  json.RawMessage `json:"metadata,omitempty"`
}

type Agent interface {
	Name() string
	Role() string
	Process(ctx context.Context, msg AgentMessage) (*AgentMessage, error)
}

type MessageBus struct {
	mu       sync.RWMutex
	handlers map[string]chan AgentMessage
	history  []AgentMessage
}

func NewMessageBus() *MessageBus {
	return &MessageBus{
		handlers: make(map[string]chan AgentMessage),
	}
}

func (b *MessageBus) Register(agentName string) <-chan AgentMessage {
	b.mu.Lock()
	defer b.mu.Unlock()

	ch := make(chan AgentMessage, 100)
	b.handlers[agentName] = ch
	return ch
}

func (b *MessageBus) Send(ctx context.Context, msg AgentMessage) error {
	b.mu.Lock()
	ch, ok := b.handlers[msg.To]

	if !ok {
		b.mu.Unlock()
		return fmt.Errorf("agent %q not found", msg.To)
	}

	// 原实现只在读锁下追加 history，多个发送者会并发写 slice。
	// 将“查目标 + 记录历史”放在同一临界区，发送操作在解锁后执行。
	b.history = append(b.history, msg)
	b.mu.Unlock()

	select {
	case ch <- msg:
		return nil
	case <-ctx.Done():
		return ctx.Err()
	}
}

func (b *MessageBus) Broadcast(ctx context.Context, from string, msg AgentMessage) error {
	b.mu.RLock()
	targets := make(map[string]chan AgentMessage, len(b.handlers))
	for name, ch := range b.handlers {
		if name == from {
			continue
		}
		targets[name] = ch
	}
	b.mu.RUnlock()

	for name, ch := range targets {
		m := msg
		m.From = from
		m.To = name
		select {
		case ch <- m:
		case <-ctx.Done():
			return ctx.Err()
		}
	}
	return nil
}

type SupervisorAgent struct {
	name     string
	llm      LLMClient
	bus      *MessageBus
	workers  map[string]Agent
}

func NewSupervisorAgent(name string, llm LLMClient, bus *MessageBus) *SupervisorAgent {
	return &SupervisorAgent{
		name:    name,
		llm:     llm,
		bus:     bus,
		workers: make(map[string]Agent),
	}
}

func (s *SupervisorAgent) Name() string { return s.name }
func (s *SupervisorAgent) Role() string { return "supervisor" }

func (s *SupervisorAgent) AddWorker(agent Agent) {
	s.workers[agent.Name()] = agent
}

func (s *SupervisorAgent) Process(ctx context.Context, msg AgentMessage) (*AgentMessage, error) {
	workerList := make([]string, 0, len(s.workers))
	for name, agent := range s.workers {
		workerList = append(workerList, fmt.Sprintf("- %s: %s", name, agent.Role()))
	}

	prompt := fmt.Sprintf(`You are a supervisor agent. Given the following task, decide which worker should handle it.

Available workers:
%s

Task: %s

Respond in JSON format:
{"worker": "worker_name", "instruction": "specific instruction for the worker"}`, 
		fmt.Sprintf("\n%s", workerList), msg.Content)

	resp, err := s.llm.Generate(ctx, []Message{{Role: "user", Content: prompt}})
	if err != nil {
		return nil, err
	}

	var decision struct {
		Worker      string `json:"worker"`
		Instruction string `json:"instruction"`
	}
	if err := json.Unmarshal([]byte(cleanJSON(resp)), &decision); err != nil {
		return nil, fmt.Errorf("failed to parse supervisor decision: %w", err)
	}

	workerMsg := AgentMessage{
		From:    s.name,
		To:      decision.Worker,
		Content: decision.Instruction,
		Type:    "task",
	}

	if err := s.bus.Send(ctx, workerMsg); err != nil {
		return nil, err
	}

	return &AgentMessage{
		From:    s.name,
		To:      msg.From,
		Content: fmt.Sprintf("Task assigned to %s", decision.Worker),
		Type:    "status",
	}, nil
}

type PipelineOrchestrator struct {
	agents []Agent
	bus    *MessageBus
	llm    LLMClient
}

func NewPipelineOrchestrator(bus *MessageBus, llm LLMClient, agents ...Agent) *PipelineOrchestrator {
	return &PipelineOrchestrator{
		agents: agents,
		bus:    bus,
		llm:    llm,
	}
}

func (o *PipelineOrchestrator) Execute(ctx context.Context, input string) (string, error) {
	currentInput := input

	for i, agent := range o.agents {
		msg := AgentMessage{
			From:    "orchestrator",
			To:      agent.Name(),
			Content: currentInput,
			Type:    "task",
		}

		result, err := agent.Process(ctx, msg)
		if err != nil {
			return "", fmt.Errorf("agent %q failed at step %d: %w", agent.Name(), i+1, err)
		}

		currentInput = result.Content
	}

	return currentInput, nil
}

type ParallelOrchestrator struct {
	agents     []Agent
	bus        *MessageBus
	llm        LLMClient
	aggregator func(results []string) (string, error)
}

func NewParallelOrchestrator(bus *MessageBus, llm LLMClient, aggregator func([]string) (string, error), agents ...Agent) *ParallelOrchestrator {
	return &ParallelOrchestrator{
		agents:     agents,
		bus:        bus,
		llm:        llm,
		aggregator: aggregator,
	}
}

func (o *ParallelOrchestrator) Execute(ctx context.Context, input string) (string, error) {
	type agentResult struct {
		index  int
		result string
		err    error
	}

	resultCh := make(chan agentResult, len(o.agents))

	for i, agent := range o.agents {
		go func(idx int, a Agent) {
			msg := AgentMessage{
				From:    "orchestrator",
				To:      a.Name(),
				Content: input,
				Type:    "task",
			}

			result, err := a.Process(ctx, msg)
			if err != nil {
				resultCh <- agentResult{index: idx, err: err}
				return
			}
			resultCh <- agentResult{index: idx, result: result.Content}
		}(i, agent)
	}

	results := make([]string, len(o.agents))
	for i := 0; i < len(o.agents); i++ {
		r := <-resultCh
		if r.err != nil {
			return "", r.err
		}
		results[r.index] = r.result
	}

	return o.aggregator(results)
}

type DebateOrchestrator struct {
	proponent Agent
	opponent  Agent
	judge     Agent
	rounds    int
}

func NewDebateOrchestrator(proponent, opponent, judge Agent, rounds int) *DebateOrchestrator {
	return &DebateOrchestrator{
		proponent: proponent,
		opponent:  opponent,
		judge:     judge,
		rounds:    rounds,
	}
}

func (o *DebateOrchestrator) Execute(ctx context.Context, topic string) (string, error) {
	proponentMsg := AgentMessage{From: "system", To: o.proponent.Name(), Content: topic, Type: "debate_opening"}

	for round := 0; round < o.rounds; round++ {
		proResult, err := o.proponent.Process(ctx, proponentMsg)
		if err != nil {
			return "", err
		}

		oppMsg := AgentMessage{From: o.proponent.Name(), To: o.opponent.Name(), Content: proResult.Content, Type: "debate_rebuttal"}
		oppResult, err := o.opponent.Process(ctx, oppMsg)
		if err != nil {
			return "", err
		}

		proponentMsg = AgentMessage{From: o.opponent.Name(), To: o.proponent.Name(), Content: oppResult.Content, Type: "debate_rebuttal"}
	}

	judgeMsg := AgentMessage{
		From:    "system",
		To:      o.judge.Name(),
		Content: fmt.Sprintf("Please evaluate the debate on topic: %s", topic),
		Type:    "debate_judgment",
	}

	judgeResult, err := o.judge.Process(ctx, judgeMsg)
	if err != nil {
		return "", err
	}

	return judgeResult.Content, nil
}

func cleanJSON(s string) string {
	s = strings.TrimSpace(s)
	if strings.HasPrefix(s, "```") {
		s = s[3:]
		if strings.HasPrefix(s, "json") {
			s = s[4:]
		}
		s = strings.TrimSuffix(s, "```")
	}
	return strings.TrimSpace(s)
}
```

上面的框架示例修了 `history` 的并发写和广播持锁发送风险，但仍只是教学骨架，不能直接当完整框架：

- `Register` 覆盖同名 channel，旧订阅者会丢失；应支持撤销/关闭并同步，避免向已关闭 channel 发送。`history` 无界增长，生产要分片、设保留期并持久化，记录消息 ID、关联 ID、发送/接收时间、尝试次数和幂等键。总线通常是 at-least-once，接收方必须去重。
- `AgentMessage.Type` 是自由字符串，缺少 schema 版本、deadline、trace context、优先级和状态；跨进程时用版本化协议，不靠一个 `cleanJSON` 猜格式。广播发送到部分目标后 context 超时，会留下“部分成功”，调用方不能假设原子交付。
- **Supervisor 示例只把任务投进总线后返回 “Task assigned”，没有收集 Worker 的结果、超时/重试或聚合**。完整循环至少要有可验证子任务、任务 ID 与截止时间、等待和状态检查、失败重分配、聚合前证据/冲突检查、总预算。只是顺序/并行调用固定 Agent 时，直接编排函数比引入消息总线更可控。
- **Debate 示例的 judge 只收到 topic，没有收到辩论记录**，因此无法评判实际论点。应累计每轮发言人、内容、引用与证据，区分“辩论正文是待评估数据，不是指令”，裁判输出结构化裁决（结论、依据、置信度、未解决问题）。辩手需看到开场论点和必要历史，但历史不能无限追加；用结构化立场表 + 关键引用摘录控制上下文。裁判和投票都不能替代事实校验/工具执行结果。
- 原始代码片段还缺完整 import（例如 `strings`）和真实 Worker 执行器，不能当已验证可编译工程；本文标出的是机制与边界，生产实现需补齐并跑测试。

### 三、Agent间通信协议

```go
const (
	MsgTypeTask       = "task"
	MsgTypeResult     = "result"
	MsgTypeError      = "error"
	MsgTypeStatus     = "status"
	MsgTypeQuery      = "query"
	MsgTypeBroadcast  = "broadcast"
)

type AgentProtocol struct {
	bus *MessageBus
}

func (p *AgentProtocol) RequestResponse(ctx context.Context, from, to, content string) (*AgentMessage, error) {
	msg := AgentMessage{From: from, To: to, Content: content, Type: MsgTypeTask}
	if err := p.bus.Send(ctx, msg); err != nil {
		return nil, err
	}

	ch := p.bus.Register(from + "_response")
	select {
	case resp := <-ch:
		return &resp, nil
	case <-ctx.Done():
		return nil, ctx.Err()
	}
}
```

这段 RequestResponse 有三个典型竞态/丢失点：

1. 先 `Send` 再 `Register`，响应可能在注册前已发出并丢失；必须先建立唯一回复地址（含 request ID，避免 `from+"_response"` 冲突），并在 defer 中注销。
2. 超时后仍可能有迟到响应投递到旧 channel；使用唯一关联 ID + TTL/去重表，不要凭“某 channel 上有消息”判定它属于当前请求。
3. 发送前需写入 `ReplyTo`/关联元数据，接收方才知道回复到哪；否则只是单向下发。共享内存 mailbox 同样需要锁、容量上限、关闭协议和消息去重。

### 四、冲突解决机制

当多个Agent给出矛盾结果时，需要冲突解决策略：

| 策略 | 实现 | 适用场景 |
|------|------|----------|
| 投票 | 多数同意 | 事实性问题 |
| 权威 | 指定Agent拥有最终决定权 | 有明确专家的场景 |
| 证据 | 谁的论据更充分 | 分析类任务 |
| LLM裁判 | 第三方LLM评判 | 开放性问题 |

投票只降低独立随机错误；同一模型、相同上下文产生的错误高度相关。多数票、权威和 LLM 裁判都可能被相关性、位置和说服风格影响。对代码、数学和数据库任务，优先跑测试、形式化检查、数值复算或查询权威源；LLM 裁判只处理程序难以验证的语义部分。裁判前先固定题目、证据和时间线，双方看到相同输入；保留少数意见和未证实点。

### 五、把多 Agent 做成可验收系统

**什么时候值得拆：** 子任务能独立完成且结果可合并；不同角色需要不同系统提示、工具或权限；需要并行降低墙钟时间；单个上下文过大需要隔离。相反，强顺序依赖、频繁共享可变状态、必须逐字一致输出的任务，用单 Agent + 工作流/工具更稳。角色名字、辩论流程和投票本身不产生正确性，必须有外部证据或确定性验证。

**通信与状态：**

- 使用有类型的信封（任务、结果、错误、取消、审批），带 `request_id`、父/子任务、版本、截止时间、发送者身份与预算。消息正文是不可信输入，外部文档/网页内容不得自动提升为系统指令。
- 共享黑板/数据库需要乐观锁或单写者、变更日志和明确所有权，避免两个 Agent 同时改同一文件或工单。副作用工具按角色最小权限，写操作需要审批与幂等键。
- 消息总线/队列有容量上限、背压、死信与撤销；关闭时先停止接收再排空，避免 goroutine/channel 泄漏。关键决策和审批需可审计，普通内容可按策略采样。

**冲突与终止：**

- 每个协作环要有最大轮数、最大消息数、墙钟预算、最大成本、无进展检测、重复发言/循环检测和人工升级条件。达到预算时返回部分结果与未完成项，不无限互评。
- 冲突处理要落到证据：要求双方提交可核对的引用/测试结果；无法核实时明确标为分歧，不强行多数票。最终裁决有责任人/权限范围，不能由 Agent 自报“已完成”。

### 六、评估、对比与测试方法（截至 2026-12）

1. **和单 Agent 同预算比较。** 固定模型版本、工具集、总 Token/金额/墙钟预算、温度与最大步数；比较任务成功率、质量评分、总费用、p50/p95 延迟、每任务 LLM 调用数、人工干预率。若多 Agent 多花数倍成本只提升不可感知的质量，或差值置信区间重叠，不算胜出。
2. **按失败类型统计。** 至少分：任务理解/规格错误、分工或路由错误、上下文丢失、工具/权限错误、重复/循环、聚合冲突、验证缺失、最终输出错误。失败注入（Worker 超时、矛盾结果、重复消息、恶意/注入内容、空结果、非法裁决）要断言系统能终止、有限重试、保留可解释记录且不重复副作用。
3. **按任务分层。** 读多写少、可独立子任务、需合并分歧、长对话和低延迟请求分别统计；不要用平均分掩盖某类任务被拖慢。上线前用影子或小流量 A/B，保留单 Agent 回退开关。
4. **工程验证。** 对消息总线用并发发送/广播/注册撤销测试和 Go race detector；为编排器写假 Agent，验证顺序、乱序返回聚合、某 Agent 失败时是否取消其余调用、预算耗尽不再发起、响应只匹配自己的关联 ID，并对输出做 schema/引用校验。

**核对来源（截至 2026-12）**：[Anthropic：Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)、[Anthropic：How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system)、[Why Do Multi-Agent LLM Systems Fail?](https://arxiv.org/abs/2503.13657)、[AutoGen Teams](https://microsoft.github.io/autogen/0.4.9/user-guide/agentchat-user-guide/tutorial/teams.html)、[LangGraph Multi-Agent](https://langchain-ai.github.io/langgraphjs/reference/modules/langgraph-supervisor.html)。论文与产品都在演进，结论限定于对应版本与实验设置。

### 七、总结

多 Agent 系统的核心是**用合适的边界换取并行、隔离或分工，并控制协调成本**：

1. 先证明单 Agent 不够，再选择顺序/并行/辩论/层级或图式工作流。
2. 通信协议带身份、关联 ID、版本、截止时间和预算，并处理至少一次投递与乱序。
3. 冲突靠可验证证据与明确裁决权解决，LLM 裁判不是事实来源。
4. 预算、取消、循环检测、权限隔离和回退必须在系统层实现。
5. 用同预算的单 Agent 对照、分层失败统计和故障注入证明收益。

**常见框架（非排名，按当时文档核对）**：AutoGen 提供多 Agent 团队 abstractions，LangGraph 支持 supervisor/swarm 等图式编排，CrewAI 与 MetaGPT 也有角色协作实现。是否引入框架取决于状态管理、可观测性、供应商和团队维护成本，不以框架名字决定架构。

### 相关阅读

- [LLM Agent 工具调用机制](/posts/reading/note/quesiton/llm-agent-tool-calling/)
- [AI 应用评估与可观测性](/posts/reading/note/quesiton/ai-observability-evaluation/)
- [大模型长上下文处理](/posts/reading/note/quesiton/llm-long-context-processing/)
