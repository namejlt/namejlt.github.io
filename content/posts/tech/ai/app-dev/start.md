---
title: "AI 应用开发入门指南"
date: 2025-05-15T09:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/AI/应用开发"]
tags: ["AI", "应用开发"]
---

## 概述

这是“AI 应用开发”系列的目录与学习路线。系列从调用模型开始，依次讲工具调用、提示词、AI 编程、向量检索、RAG、Text2SQL、LangChain，最后用项目把组件组合起来。它面向能读写基础 Python、了解 HTTP/JSON 的开发者；不需要先训练大模型，也不需要购买 GPU。

截至 2026-12 核对：目录只列本次审校的 001–009。模型名称、SDK、托管平台与价格变化很快，文章里的调用示例以官方文档为准；涉及真实服务的代码需要在本地配置密钥后自行验证。

## 一、系列目录：001 → 009

| 篇目 | 主题 | 学完能做什么 | 关键验收物 |
|---|---|---|---|
| [001 API 与 Function Calling](/posts/tech/ai/app-dev/001-api-function-call/) | 消息接口、工具调用、MCP | 调通一次模型请求；完成“模型提出工具调用→应用校验并执行→模型汇总”的闭环 | 无密钥静态检查、密钥存在时的天气工具实测 |
| [002 Prompt 提示词](/posts/tech/ai/app-dev/002-prompt/) | 任务契约、少样本、结构化输出、注入防护 | 写出可测试的 Prompt，并能解释失败原因 | 带无答案/注入样本的回归表 |
| [003 AI 辅助编程 Cursor](/posts/tech/ai/app-dev/003-ai-code-cursor/) | Rules、上下文、审查与小步修改 | 让 Agent 按项目约束完成一次小改动并运行测试 | 可审阅 diff、通过的测试或明确的失败日志 |
| [004 Cursor 数据可视化实战](/posts/tech/ai/app-dev/004-cursor-learn/) | Excel 清洗、Streamlit 大屏、本地模型 | 将原始表变成可复算的指标、图表和洞察 | 输入校验规则、输出文件、脱敏检查 |
| [005 Embeddings 与向量数据库](/posts/tech/ai/app-dev/005-embeddings-vcdb/) | 向量表示、FAISS、Milvus、相似度 | 建立可持久化的语义检索，并评估它是否真的更好 | Recall@K、索引与元数据一致性测试 |
| [006 RAG 技术原理](/posts/tech/ai/app-dev/006-RAG-tech/) | 分块、混合检索、重排、评估 | 诊断 RAG 是“没检索到”还是“答错了” | 固定知识版本的评测集与指标定义 |
| [007 RAG 实践：本地知识库](/posts/tech/ai/app-dev/007-RAG-practice/) | PDF、索引、问答、引用 | 搭出一个带来源的最小问答链，并明确本地/云边界 | 失败可回滚、引用可定位、空检索不会硬答 |
| [008 Text2SQL](/posts/tech/ai/app-dev/008-text2sql/) | Schema、SQL 生成、只读执行 | 把自然语言查询变成受权限、超时与行数限制的查询 | 注入/写操作/大查询测试与审计记录 |
| [009 LangChain 与 LangGraph](/posts/tech/ai/app-dev/009-langchain/) | 当前 Agent API、线程记忆、图工作流 | 用框架搭一个有界工具循环和可持久化会话 | 工具调用日志、线程隔离、重试上限 |

建议顺序学习，也可以带着问题跳读：只做问答先看 002、005–007；做 BI 看 004、008；做 Agent 先把 001 的工具调用跑通，再看 009。

## 二、环境与最小基线

准备 Python 3.11+、一个虚拟环境和 Git；先使用 `.env` 管理本地密钥并确保不提交。示例中常见的环境变量有 `DASHSCOPE_API_KEY`、`AMAP_API_KEY`；MCP Python SDK v2 的官方入门要求 Python 3.11+，安装命令是 `uv add "mcp[cli]"` 或 `pip install "mcp[cli]"`。是否需要安装 `openai`、`dashscope`、`langchain`、`faiss-cpu`、`pymilvus`、`fitz` 取决于所跑示例，不要一次装完整套生产栈。

把项目分成四层，后面每篇都对应其中一层：

```text
接口层：模型 API、超时、重试、限流、流式输出
编排层：Prompt、工具循环、缓存、会话与评测
知识层：文档解析、分块、Embedding、向量/全文索引、权限
治理层：密钥、租户隔离、只读权限、审计、回滚与成本预算
```

学习时先做纵向最小闭环：一个请求、一个工具、一个来源、一条测试。只有闭环可验证，再增加模型、索引或框架。

## 三、四个阶段的目标与练习

### 阶段 A：调用与工具（001–003）

理清 token、消息角色、上下文窗口、采样参数和工具调用协议。API 返回的 `tool_calls` 是建议参数，不是已经执行的事实；应用负责 JSON 解析、参数校验、权限检查、幂等与错误回传。MCP 是模型应用与外部工具/资源之间的协议，不等于多智能体协议，也不会自动替你完成授权。

练习：给天气工具加“缺密钥/API 超时/模型返回非法 JSON/未知工具名”四种测试，确认每种都能给出明确错误而不崩溃。用 Cursor 做一个小重构，要求它先说明计划、只改指定文件、运行已有测试并展示结果。

### 阶段 B：检索与知识（005–007）

Embedding 把文本映射为向量，相似度只表示模型学到的“接近程度”，不是事实正确率。先建立基线检索，再决定是否需要混合检索、重排或 GraphRAG；每增加一个模块，都在同一评测集上比较 Recall@K、答案支持率和延迟。

练习：把同一批带页码的文本分别切成短块与长块，记录标注问题在前 5 条结果中的召回率；再加一条修改文档，验证旧块被删除、新块可检索、索引与元数据条数一致。

### 阶段 C：结构化数据与编排（008–009）

Text2SQL 的价值在让业务人员取数，难点却在语义层、权限和查询成本。生成 SQL 只是中间产物，执行必须使用只读连接、SQLite authorizer 权限校验、进度超时和结果行数限制；高风险字段需要脱敏或视图隔离。LangChain/LangGraph 适合组织工具循环和人工审批，但框架不会自动保证模型输出正确。

练习：为 Text2SQL 建十条验收样例，必须包含“查部门平均薪资”“不存在的字段”“要求删除记录”“无结果”“尝试大小写/注释绕过只读校验”；断言写操作被拒绝且没有副作用。为客服 Agent 用不同 `thread_id` 跑两段会话，确认记忆不会串线。

## 四、先修知识与可选扩展

需要这些基础但不必在第一天全学完：

- HTTP/JSON、错误码与超时；Python 类型、异常和虚拟环境。
- SQL 的 SELECT、JOIN、GROUP BY、索引与查询计划。
- 概率基础、向量内积/余弦距离、精确率和召回率。
- Git diff、单元测试、日志脱敏与最小权限。

低代码平台、微调、GraphRAG、多代理和时序预测可作为后续专题；先确认指标与数据闭环，再选择复杂度。微调适合稳定风格/格式与有标注数据的行为适配，不是更新私有事实的首选；RAG适合可检索、需更新且能引用来源的知识。

## 五、完成标准与上线前清单

能独立完成系列，不以“跑出一次回答”为标准，而以以下证据为准：

1. 代码与依赖可复现，密钥不在源码、日志或截图里；真实服务未验证的部分明确标成待实测。
2. 每项功能有可区分对错的测试：工具参数错误、空检索、SQL 写入、乱序输入、超时、部分批次失败至少覆盖相应路径。
3. 有固定版本评测集，记录模型/Prompt/知识库版本、通过率、延迟和成本；模型升级后可以回归。
4. 有降级路径：模型/检索引擎不可用、输出超时、索引与元数据不一致时，停止返回或用带错误说明的安全结果，不把猜测展示成事实。
5. 有数据边界：外部 Embedding 会把文本发往云端；所谓“本地知识库”若混用云 Embedding 就不是全离线。上传、存储、日志、删除和访问控制逐项核对。

---

截至 2026-12 核对的入口资料：

- [Model Context Protocol — Architecture](https://modelcontextprotocol.io/docs/learn/architecture)
- [MCP Python SDK v2](https://py.sdk.modelcontextprotocol.io/)
- [阿里云百炼 — OpenAI 兼容 Chat](https://help.aliyun.com/zh/model-studio/compatibility-of-openai-with-dashscope)
- [阿里云百炼 — 文本向量化](https://help.aliyun.com/zh/model-studio/embedding)
- [LangChain — Agents](https://docs.langchain.com/oss/python/langchain/agents)
- [Microsoft GraphRAG](https://microsoft.github.io/graphrag/)

下一篇：[001 API 与 Function Calling](/posts/tech/ai/app-dev/001-api-function-call/)
