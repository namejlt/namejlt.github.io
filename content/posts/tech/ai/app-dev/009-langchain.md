---
title: "AI 应用开发-009 LangChain开发框架"
date: 2025-05-31T09:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/AI/应用开发"]
tags: ["AI", "应用开发", "大模型", "LangChain", "智能体"]
---

## 概述

LangChain 提供模型适配、Prompt、工具、结构化输出和 Agent 编排；更底层的状态图、持久化与人工中断由 LangGraph 提供。本文按截至 2026-12 的 LangChain v1 文档重写：新项目围绕 `create_agent`、中间件和 checkpointer 组织工具循环，不再把 0.x 的 `ConversationChain`、`AgentExecutor` 和 `langchain.memory` 当主教程。

旧项目若仍写着 `AgentExecutor`、`ConversationBufferWindowMemory`、`langchain.memory`，通常面向 LangChain 0.x/兼容包。v1 把这些遗留链和记忆类迁到 `langchain-classic` 等兼容位置，不适合作为新代码起点。本文代码使用百炼 OpenAI 兼容端点和当前接口，需安装依赖并配置真实密钥；本次审校未调用模型，纯函数与状态图边界应单独验证。

## 一、依赖、模型与最小边界

```bash
pip install -U langchain langgraph langchain-openai pydantic requests
```

```python
import os
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(
    model=os.getenv("MODEL", "qwen-plus"),
    api_key=os.environ["DASHSCOPE_API_KEY"],
    base_url=f"https://{os.environ['DASHSCOPE_WORKSPACE_ID']}.cn-beijing.maas.aliyuncs.com/compatible-mode/v1",
    temperature=0,
    timeout=20,
    max_retries=2,
)
```

这里用兼容 OpenAI 协议的 `ChatOpenAI`，而不是绑定一个可能随版本迁移的社区聊天类。地域、API Key 和 BASE_URL 必须匹配；`MODEL` 必须支持工具调用。兼容并不表示所有 OpenAI 参数/高级能力都可用，结构化输出策略和推理字段需逐个核对。

### 仍然有用的基础组合

LCEL 管道仍适合“一次模型调用”的确定性任务；需要工具循环时用下一节的 Agent。

```python
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

prompt = ChatPromptTemplate.from_messages([
    ("system", "你是{specialty}。只回答问题，不虚构资料；不确定时说明。"),
    ("human", "{question}"),
])
chain = prompt | llm | StrOutputParser()
print(chain.invoke({"specialty": "数据分析师", "question": "解释精确率和召回率的区别"}))
```

Prompt 中的变量是应用输入，不是可信系统指令。若 `question` 来自用户或外部网页，仍需提示注入边界与输出校验。LCEL 管道没有 Agent 的自动工具循环，解析失败也不会自动重试；需要严格字段时优先模型级 `with_structured_output` 或 `create_agent(response_format=...)`。

## 二、工具与 `create_agent`

Agent 是一个循环：模型看到消息与工具定义，若提出 `tool_calls`，运行时执行工具并把 `ToolMessage` 写回，再让模型决定下一步，直到最终回答或达到上限。框架负责编排与消息格式，不负责替你保证业务正确性、工具幂等或用户授权。

### 1. 只暴露必要工具

```python
import ast
import operator
import os
import requests
from langchain.tools import tool


@tool
def get_current_weather(location: str) -> str:
    """查询中国城市当前实况天气；只读。location 传城市名，例如 上海市。"""
    key = os.environ.get("AMAP_API_KEY")
    if not key:
        return "错误：AMAP_API_KEY 未配置，无法查询天气。"
    try:
        geo = requests.get(
            "https://restapi.amap.com/v3/config/district",
            params={"key": key, "keywords": location, "subdistrict": 0, "output": "JSON"},
            timeout=10,
        )
        geo.raise_for_status()
        districts = geo.json().get("districts") or []
        if not districts:
            return f"未找到城市：{location}"
        live = requests.get(
            "https://restapi.amap.com/v3/weather/weatherInfo",
            params={"key": key, "city": districts[0]["adcode"], "extensions": "base", "output": "JSON"},
            timeout=10,
        )
        live.raise_for_status()
        rows = live.json().get("lives") or []
        if not rows:
            return "上游未返回实况天气，请稍后重试。"
        row = rows[0]
        return f"{row['city']}：{row['weather']}，{row['temperature']}°C，观测时间 {row['reporttime']}"
    except requests.RequestException:
        return "天气服务暂不可用，请稍后重试。"  # 不把内部 URL/密钥细节回传模型


_BINARY = {
    ast.Add: operator.add, ast.Sub: operator.sub, ast.Mult: operator.mul,
    ast.Div: operator.truediv, ast.Mod: operator.mod, ast.Pow: operator.pow,
}


def _safe_number(node: ast.AST, depth: int = 0) -> float:
    if depth > 20:
        raise ValueError("表达式嵌套过深")
    if isinstance(node, ast.Constant) and type(node.value) in (int, float):
        value = node.value
    elif isinstance(node, ast.UnaryOp) and isinstance(node.op, (ast.UAdd, ast.USub)):
        value = _safe_number(node.operand, depth + 1)
        if isinstance(node.op, ast.USub):
            value = -value
    elif isinstance(node, ast.BinOp) and type(node.op) in _BINARY:
        left = _safe_number(node.left, depth + 1)
        right = _safe_number(node.right, depth + 1)
        if isinstance(node.op, ast.Pow) and (abs(right) > 12 or abs(left) > 1_000_000):
            raise ValueError("幂运算超出示例限制")
        value = _BINARY[type(node.op)](left, right)
    else:
        raise ValueError("只支持数字与 + - * / % **")
    if isinstance(value, complex) or abs(value) > 1e12:
        raise ValueError("结果超出示例范围")
    return value


@tool
def calculate(expression: str) -> str:
    """计算纯算术表达式，例如 (25*1.8)+32；不执行变量、函数或代码。"""
    try:
        tree = ast.parse(expression, mode="eval")
        value = _safe_number(tree.body)
        return f"计算结果：{value:.6g}"
    except (SyntaxError, ValueError, ArithmeticError) as exc:
        return f"计算失败：{exc}"
```

这里没有 `eval`，避免把任意代码执行放进工具；但 AST 白名单仍要限制幂运算、数值和嵌套深度。实际服务可用独立计算器或符号计算库。也不要保留旧稿里“返回一段看似搜索结果的字符串”的假知识库工具；没有接入真实检索时，应移除工具或返回明确错误。

```python
from langchain.agents import create_agent

agent = create_agent(
    model=llm,
    tools=[get_current_weather, calculate],
    system_prompt=(
        "你是工具助手。需要实时天气时调用 get_current_weather；"
        "需要算术时调用 calculate。最终回答给出计算依据和天气观测时间。"
        "工具返回错误时如实说明，不编造结果。"
    ),
)

result = agent.invoke(
    {"messages": [{"role": "user", "content": "上海现在几度？把摄氏温度换算成华氏温度。"}]},
    config={"recursion_limit": 10},
)
for message in result["messages"]:
    print(message.type, getattr(message, "tool_calls", None), message.content)
```

`recursion_limit` 是 LangGraph 步骤上限，不是“最多调用模型 N 次”的精确计数；当前官方文档提示 `create_agent` 默认上限很高，生产应显式降低，并可用 `ModelCallLimitMiddleware` 限模型调用。工具本身超时、重试、幂等与审批仍需实现。气象查询只读可以自动；若改成发邮件/删除记录/退款，则作为写工具需要服务端用户授权、不可由模型传 `user_id` 冒充权限、写操作审批与幂等键。建议先用固定查询验证工具被调用、参数正确、错误可回传，再评估任务完成率。

## 三、短期记忆：用线程和 checkpointer，不再用旧 Memory 类

当前 `create_agent` 把会话消息保存在 AgentState；传入 checkpointer 后，同一个 `thread_id` 可续接历史，不同线程相互隔离。

```python
from langchain.agents import create_agent
from langgraph.checkpoint.memory import InMemorySaver
import uuid

support_agent = create_agent(
    model=llm,
    tools=[],
    system_prompt="你是客服。记住当前线程中用户明确提供的订单号；不知道就说不知道，不编造物流状态。",
    checkpointer=InMemorySaver(),
)


class SupportSession:
    def __init__(self, thread_id: str | None = None):
        self.thread_id = thread_id or str(uuid.uuid4())
        self.config = {"configurable": {"thread_id": self.thread_id}, "recursion_limit": 8}

    def chat(self, text: str) -> str:
        result = support_agent.invoke({"messages": [{"role": "user", "content": text}]}, config=self.config)
        return str(result["messages"][-1].content)


if __name__ == "__main__":
    bot = SupportSession()
    print(bot.chat("你好，我叫张三，订单号是 ORD20250501。"))
    print(bot.chat("刚才的订单号是什么？"))
```

这仍是教学示例，不接线真实订单系统，所以只能复述用户说过的话，不能回答“物流到哪了”。`InMemorySaver` 的数据只在当前进程内、重启丢失，适合测试；多实例生产要选共享、持久化、加密与备份受控的 checkpointer，并按用户和租户校验 `thread_id`。历史会无限增长，最终超出上下文或带入过时/敏感信息：按生产需求做窗口裁剪、摘要或仅保留必要事实，并设置保留期与删除机制。官方 v1 的 Memory 概念仍在，但通过 checkpointer 和 middleware 管理，旧具体类不再是新代码的主路径。

## 四、结构化输出：校验比“请输出 JSON”强

```python
from typing import Literal
from pydantic import BaseModel, Field
from langchain.agents import create_agent
from langchain.agents.structured_output import ToolStrategy


class SentimentResult(BaseModel):
    sentiment: Literal["positive", "negative", "neutral", "unknown"]
    evidence: list[str] = Field(min_length=1, max_length=3)
    summary: str = Field(max_length=120)


extractor = create_agent(
    model=llm,
    tools=[],
    response_format=ToolStrategy(SentimentResult),
    system_prompt="只依据用户原文抽取情感与原文短语作为 evidence；无法判断选 unknown。",
)
response = extractor.invoke({
    "messages": [{"role": "user", "content": "音质很好，但电池续航太短。"}]
})
parsed = response["structured_response"]  # 校验后的 SentimentResult 实例
print(parsed.sentiment, parsed.evidence)
```

旧稿使用 `JsonOutputParser + pydantic_v1` 并在失败时回退原始文本。`JsonOutputParser` 仍可用于简单链，但新 Pydantic 应从 `pydantic` 导入；Agent 的 `ToolStrategy`/`ProviderStrategy` 或模型级 `with_structured_output` 能获得 Schema 约束、校验与可配置的重试反馈。`response_format` 的结果在 `structured_response`，不是普通文本。工具策略要求模型支持工具调用；Schema 校验仍只保证形状与枚举合法，不保证 evidence 真是原文、情感判断正确。缺少 `structured_response` 可能是模型未遵循、拒答、截断或达到步数上限，应用必须显式处理。

## 五、LangGraph：图控制与重试上限

`create_agent` 本身也构建在 LangGraph 上。需要可审计的固定审批、分支、循环、并行或人工中断时，直接声明状态图比把规则写进长 Prompt 更可控。下面是不用模型的纯状态机示例，可单独安装 `langgraph` 后运行；`review` 是演示阈值，不代表自动生成代码已安全。

```python
import operator
from typing import Annotated, Literal, TypedDict
from langgraph.graph import StateGraph, START, END


class ReviewState(TypedDict):
    draft: str
    attempts: int
    passed: bool
    history: Annotated[list[str], operator.add]


def draft_node(state: ReviewState) -> dict:
    attempts = state["attempts"] + 1
    return {
        "draft": f"草稿第 {attempts} 版：补充了边界条件和验证步骤",
        "attempts": attempts,
        "history": [f"生成第 {attempts} 版"],
    }


def review_node(state: ReviewState) -> dict:
    passed = "验证" in state["draft"] and "边界" in state["draft"]
    return {"passed": passed, "history": [f"审查：{'通过' if passed else '不通过'}"]}


def route(state: ReviewState) -> Literal["draft", "stop"]:
    # 条件边读取节点输出；硬上限保证不无限返工。
    return "stop" if state["passed"] or state["attempts"] >= 2 else "draft"


workflow = StateGraph(ReviewState)
workflow.add_node("draft", draft_node)
workflow.add_node("review", review_node)
workflow.add_edge(START, "draft")
workflow.add_edge("draft", "review")
workflow.add_conditional_edges("review", route, {"draft": "draft", "stop": END})
app = workflow.compile()

final_state = app.invoke({"draft": "", "attempts": 0, "passed": False, "history": []})
print(final_state["passed"], final_state["attempts"], final_state["history"])
```

注意节点的部分更新语义：返回 `{"attempts": ...}` 即可，`history` 用 `Annotated[list[str], operator.add]` 追加每次增量，不要把整份可变 state 原样返回后叠加 reducer 导致重复消息。真实 Agent 图中应把模型/工具调用作为节点，给循环设步数、费用和工具调用上限；写操作通过 interrupt/checkpointer 等待人工审批，恢复时校验操作者身份。旧稿的 `AgentExecutor`、线性 scratchpad 与 `retry_count` 未实际使用的占位状态不能提供这些保证。

## 六、与 Qwen-Agent 的选择

| 维度 | LangChain / LangGraph（2026-12 文档） | Qwen-Agent |
|---|---|---|
| 定位 | 通用模型适配、Agent harness、状态图编排 | 面向 Qwen 的指令遵循、工具、规划、记忆框架，附示例应用 |
| 模型范围 | 多提供方；本文用 OpenAI 兼容接口接 Qwen | 官方 README 支持 DashScope Qwen 及以 OpenAI API 接入开源 Qwen 服务 |
| 编排能力 | `create_agent` + middleware；复杂有状态流程用 LangGraph | 内置 Agent/工具与 RAG 等示例，按所选版本 API 开发 |
| 适合场景 | 多模型、需要持久化线程、人工中断和细粒度状态图 | Qwen 技术栈、希望直接复用其工具/示例实现 |
| 成本 | 抽象层多，调优需理解消息、中间件、图状态和 tracing | 框架与模型耦合更紧，跨模型迁移需自测 |

选型不是“中文谁更优”或“社区大就无脑选”。先做同一小任务：两工具、一次错误回传、一个线程续聊；比较任务成功率、可观测性、部署依赖和团队熟悉度。Qwen-Agent 是实际框架，但本文没有运行它，也不拿自定义 `MultiLevelRAG` 类冒充其官方 API。

## 总结

1. v1 的新项目从 `create_agent` 开始；工具用 `@tool` 声明，模型、Schema、超时和权限仍由应用负责。
2. 会话记忆可用 `checkpointer + thread_id`；`InMemorySaver` 仅用于单进程测试，生产要持久化、隔离、裁剪与到期删除。
3. 结构化输出用 `ToolStrategy`/`ProviderStrategy` 或模型级 `with_structured_output`，结果位置与失败路径要显式处理。
4. LangGraph 用明确状态、条件边和硬上限实现分支/返工/审批；不要把“图已编译”当成业务正确。
5. 迁移旧文章时删除旧 Memory 类和 `AgentExecutor` 教程代码，不要只改 import 拼成不可运行的新旧混合体。

---

截至 2026-12 核对来源：

- [LangChain Docs — Agents](https://docs.langchain.com/oss/python/langchain/agents)：`create_agent`、`model/tools/system_prompt`、`InMemorySaver`、线程配置、模型/工具调用限制与默认步骤上限。
- [LangChain Docs — Structured output](https://docs.langchain.com/oss/python/langchain/structured-output)：`response_format`、`ToolStrategy`/`ProviderStrategy`、结果键与校验失败处理。
- [LangChain Docs — Short-term memory](https://docs.langchain.com/oss/python/langchain/short-term-memory)：线程级 memory、checkpointer、裁剪与总结问题。
- [LangGraph Docs — Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api)：状态、节点更新、条件边与持久化执行；具体小版本以已安装包为准。
- [Qwen-Agent README](https://github.com/QwenLM/Qwen-Agent)：框架定位、安装 extras 与 DashScope/OpenAI 接入说明。

[返回系列目录](/posts/tech/ai/app-dev/start/) · [上一篇：Text2SQL 自然语言查询](/posts/tech/ai/app-dev/008-text2sql/)
