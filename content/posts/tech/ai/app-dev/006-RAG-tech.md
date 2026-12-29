---
title: "AI 应用开发-006 RAG技术原理"
date: 2025-05-28T09:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/AI/应用开发"]
tags: ["AI", "应用开发", "大模型", "RAG", "检索增强生成"]
---

## 概述

RAG（Retrieval-Augmented Generation，检索增强生成）在生成前检索外部资料并把证据放进上下文，能缓解知识过时与无依据生成，但**不能消除幻觉**：检索可能漏召回，模型可能误读、拼接错误或忽略证据。它也不是“实时”的同义词，只有数据源、同步和版本都是最新的，检索结果才新鲜。

本章将系统讲解RAG的技术原理、架构演进、关键组件，以及从Naive RAG到Agentic RAG的技术发展脉络。

**截至 2026-12 核对。** 本文代码是机制示例，`llm_client.call`、`vector_store`、`cross_encoder_model` 都是需要注入的接口；本次未连接模型或向量库。GraphRAG、Agentic RAG 的边界和选型已按官方资料收紧，不能把示意图或教学类名当作完整工业实现。

## 一、为什么需要RAG

### 1.1 大模型的三大局限

| 局限 | 表现 | RAG如何解决 |
|------|------|------------|
| 知识过时 | 训练数据截止后的事件无法回答 | 接入已更新、可检索的资料，并显示来源日期；无法保证“实时” |
| 无依据生成 | 编造不存在的事实 | 提供证据、要求引用并核验支持关系；只能降低风险，不能保证零幻觉 |
| 领域缺失 | 专业领域知识不足 | 接入有权限、版本可控的领域知识库；覆盖不足时明确拒答或转人工 |

### 1.2 RAG vs 微调 vs 预训练

| 维度 | RAG | 微调 | 预训练 |
|------|-----|------|--------|
| 知识更新 | 更新索引即可，取决于同步与缓存失效 | 需重新准备数据并训练/部署 | 需重新训练，成本最高 |
| 成本 | 有检索基础设施、Embedding 与上下文 token 开销 | 标注、GPU 训练与回归评估 | 最高，通常不是应用团队首选 |
| 适用场景 | 可外部化、常更新、需要引用的事实问答 | 稳定风格/格式、分类口径、工具使用习惯 | 提升基础模型能力，成本高 |
| 可解释性 | 可给出候选证据，仍须验证是否真正支持答案 | 权重不提供直接证据链 | 不提供直接证据链 |
| 数据边界 | 资料受访问控制，但 Embedding/生成可能发往云端 | 训练数据去向需单独审查 | 同左 |

**结论**：事实型、需要更新且能取得可信资料时通常先评估 RAG。若问题是格式/风格稳定、延迟约束要求小模型，或资料无法检索但标注充分，再评估微调；二者也可组合。不要把“数据安全”直接归给 RAG，本地推理配云 Embedding 仍会外发文本。

## 二、RAG核心架构

### 2.1 基本流程

```
用户提问 → Query编码 → 向量检索 → 上下文组装 → LLM生成 → 返回答案
```

RAG的核心是"先检索，后生成"，将检索到的相关文档片段作为上下文，与用户问题一起输入LLM。

### 2.2 Naive RAG架构

最基础的RAG实现，包含三个阶段：

1. **索引阶段**：文档分块 → Embedding → 存入向量数据库
2. **检索阶段**：Query Embedding → 向量相似度搜索 → Top-K文档
3. **生成阶段**：Prompt组装（Query + 检索结果）→ LLM生成回答

```
┌─────────────┐     ┌──────────────┐     ┌──────────────┐
│  索引阶段    │     │  检索阶段     │     │  生成阶段     │
│             │     │              │     │              │
│ 文档 → 分块  │────→│ Query → 向量  │────→│ Prompt组装   │
│ → Embedding │     │ → Top-K检索   │     │ → LLM生成    │
│ → 向量库    │     │              │     │              │
└─────────────┘     └──────────────┘     └──────────────┘
```

### 2.3 Naive RAG的不足

- **检索质量低**：单一向量检索可能返回不相关文档
- **分块不合理**：固定长度分块会截断语义完整性
- **缺乏推理**：无法判断检索结果是否真正回答了问题
- **上下文冗余**：Top-K文档可能包含大量无关信息

## 三、RAG技术演进

### 3.1 Advanced RAG

Advanced RAG在Naive RAG基础上，对检索前、检索中、检索后三个环节进行优化。

#### 检索前优化（Pre-Retrieval）

```python
def query_rewrite(original_query: str, llm_client) -> str:
    prompt = f"""请将以下用户问题改写为更适合检索的查询语句。
要求：
1. 保留核心意图
2. 补充隐含信息
3. 使用更精确的关键词

原始问题：{original_query}
改写后的查询："""

    response = llm_client.call(prompt)
    return response


def query_expand(query: str, llm_client, num_expansions: int = 3) -> list[str]:
    prompt = f"""请为以下查询生成{num_expansions}个不同角度的查询变体，
以便从知识库中检索到更全面的信息。

原始查询：{query}
变体查询："""

    response = llm_client.call(prompt)
    variants = [v.strip() for v in response.split("\n") if v.strip()]
    return [query] + variants[:num_expansions]
```

#### 检索中优化（Retrieval）

混合检索（Hybrid Search）结合向量检索和关键词检索的优势：

```python
from collections import defaultdict


def rrf_fuse(rankings: list[list[str]], k: int = 60, top_k: int = 5) -> list[tuple[str, float]]:
    """按名次融合多路结果；k 越大，头部名次差异越平滑。"""
    if k <= 0 or top_k <= 0:
        raise ValueError("k 和 top_k 必须为正数")
    scores: dict[str, float] = defaultdict(float)
    for ranking in rankings:
        seen: set[str] = set()
        for rank, doc_id in enumerate(ranking, start=1):
            if doc_id in seen:
                continue  # 同一路重复候选只按首次名次计分
            seen.add(doc_id)
            scores[doc_id] += 1.0 / (k + rank)
    return sorted(scores.items(), key=lambda item: (-item[1], item[0]))[:top_k]


def hybrid_search(query_embedding, vector_store, bm25_search, deep_k: int = 20, top_k: int = 5):
    # 两路都先扩大候选，再用稳定文档 ID 融合；不要在查询字符串上做去重。
    vector_ranking = [doc_id for doc_id, _score in vector_store.search(query_embedding, top_k=deep_k)]
    bm25_ranking = [doc_id for doc_id, _score in bm25_search(deep_k)]
    return rrf_fuse([vector_ranking, bm25_ranking], k=60, top_k=top_k)
```

旧稿把余弦分数和 BM25 分别除以各自最大值再加权，有两个问题：向量分数可能为负，除以负数会翻转排序；缺失在某一路的候选被记 0，会与“该路确有 0 分”混淆。Reciprocal Rank Fusion（RRF）只使用名次，避免直接混合不同量纲，但仍是需要评测的启发式。若要做学习式融合，应在带相关性标注的验证集上训练/选参数。`bm25_search` 是应用提供的函数，不是把预先得到的分数列表伪装成检索器。

#### 检索后优化（Post-Retrieval）

重排序（Reranking）对初步检索结果进行精细化排序：

Cross-Encoder 联合看 query 与文档，通常比独立向量的双塔更精细但更慢；输出 logits 不一定是 0–1 概率，不要直接当“相关度百分比”。只对前几十条重排以控制延迟；模型训练语言、最大长度和截断策略要与业务文本匹配。

```python
def rerank_with_cross_encoder(
    query: str,
    documents: list[str],
    cross_encoder_model,
    top_k: int = 5
) -> list[tuple[str, float]]:
    pairs = [(query, doc) for doc in documents]
    scores = cross_encoder_model.predict(pairs)

    ranked = list(zip(documents, scores.tolist()))
    ranked.sort(key=lambda x: x[1], reverse=True)
    return ranked[:top_k]
```

### 3.2 Modular RAG

Modular RAG将RAG系统拆分为可插拔的模块，每个模块可独立优化和替换。

| 模块 | 功能 | 可选方案 |
|------|------|----------|
| 索引 | 文档处理与存储 | FAISS, Milvus, Elasticsearch |
| 检索 | 语义/关键词/混合 | 向量检索, BM25, 混合检索 |
| 重排 | 结果精排 | Cross-Encoder, Cohere Rerank |
| 压缩 | 上下文精简 | LLMLingua, Compressor |
| 生成 | 答案生成 | GPT-4, Qwen, DeepSeek |

### 3.3 GraphRAG

GraphRAG是微软提出的一种结合知识图谱的RAG架构，解决了传统RAG在全局性问题上的不足。

**实现边界：** 微软 GraphRAG 的标准流程提取实体、关系与关键声明，用 Leiden 做层次社区检测，再自底向上生成社区摘要；查询包含 global、local、DRIFT 与 basic。下面代码只演示数据类和“连通分量 + 摘要”的教学骨架，没有实现 Leiden 层次、增量更新或官方质量评估，不应命名为微软 GraphRAG 的生产实现。构建成本主要来自 LLM 抽取和多次摘要，实体归并/冲突与更新是主要工程难点。

#### 核心思想

传统RAG擅长局部细节问答，但面对"总结所有文档的核心观点"这类全局性问题时表现不佳。GraphRAG通过构建文档的知识图谱，实现全局-局部双层搜索。

#### 工作流程

```
1. 文档分块 → 实体抽取 → 关系抽取 → 构建知识图谱
2. 社区检测 → 生成社区摘要 → 建立层次化索引
3. 查询时：局部查询走向量检索，全局查询走社区摘要
```

```python
from dataclasses import dataclass
from typing import Optional


@dataclass
class Entity:
    name: str
    type: str
    description: str


@dataclass
class Relation:
    source: str
    target: str
    relation_type: str
    description: str


@dataclass
class Community:
    id: str
    entities: list[str]
    summary: str
    level: int


class GraphRAGIndexer:
    def __init__(self, llm_client):
        self.llm_client = llm_client
        self.entities: list[Entity] = []
        self.relations: list[Relation] = []
        self.communities: list[Community] = []

    def extract_entities_and_relations(self, text: str) -> tuple[list[Entity], list[Relation]]:
        prompt = f"""请从以下文本中抽取实体和关系，按JSON格式输出。

文本：{text}

输出格式：
{{
    "entities": [{{"name": "实体名", "type": "类型", "description": "描述"}}],
    "relations": [{{"source": "源实体", "target": "目标实体", "relation_type": "关系类型", "description": "描述"}}]
}}"""

        response = self.llm_client.call(prompt)
        return self._parse_extraction(response)

    def build_communities(self) -> list[Community]:
        entity_names = [e.name for e in self.entities]
        adjacency = {name: set() for name in entity_names}
        for r in self.relations:
            if r.source in adjacency:
                adjacency[r.source].add(r.target)
            if r.target in adjacency:
                adjacency[r.target].add(r.source)

        visited = set()
        communities = []
        community_id = 0

        for entity in entity_names:
            if entity not in visited:
                community_entities = self._bfs(entity, adjacency, visited)
                community = Community(
                    id=f"community_{community_id}",
                    entities=community_entities,
                    summary="",
                    level=0
                )
                communities.append(community)
                community_id += 1

        self.communities = communities
        return communities

    def _bfs(self, start: str, adjacency: dict, visited: set) -> list[str]:
        queue = [start]
        component = []
        while queue:
            node = queue.pop(0)
            if node not in visited:
                visited.add(node)
                component.append(node)
                for neighbor in adjacency.get(node, set()):
                    if neighbor not in visited:
                        queue.append(neighbor)
        return component

    def _parse_extraction(self, response: str) -> tuple[list[Entity], list[Relation]]:
        import json
        try:
            data = json.loads(response)
            entities = [Entity(**e) for e in data.get("entities", [])]
            relations = [Relation(**r) for r in data.get("relations", [])]
            return entities, relations
        except json.JSONDecodeError:
            return [], []
```

### 3.4 Agentic RAG

Agentic RAG是RAG技术的最新演进，将Agent的自主决策能力引入RAG流程。

“最新演进”是趋势概括，不代表所有任务都应使用。多轮自主检索会增加延迟、费用和不可复现性；只有单轮检索在可观测评测中确实因多跳、工具异构或证据不足失败时，才值得加规划与反思。Agentic RAG 也不能豁免权限、提示注入和预算限制。

#### 核心特征

- **自适应检索**：Agent根据问题类型自主决定是否检索、检索什么、检索几次
- **工具调用**：Agent可调用多种工具（搜索引擎、数据库、API等）
- **反思迭代**：Agent可评估检索结果质量，决定是否重新检索
- **多步推理**：复杂问题可拆解为多步，每步独立检索和推理

```python
from enum import Enum
from typing import Optional


class AgentAction(Enum):
    RETRIEVE = "retrieve"
    GENERATE = "generate"
    REFINE_QUERY = "refine_query"
    STOP = "stop"


class AgenticRAG:
    def __init__(self, llm_client, vector_store, max_iterations: int = 5):
        self.llm_client = llm_client
        self.vector_store = vector_store
        self.max_iterations = max_iterations

    def decide_action(self, query: str, context: str, iteration: int) -> AgentAction:
        if iteration >= self.max_iterations:
            return AgentAction.GENERATE

        prompt = f"""基于当前状态，决定下一步操作：

用户问题：{query}
当前上下文：{context[:500]}
迭代次数：{iteration}

可选操作：
- RETRIEVE: 需要更多信息，执行检索
- GENERATE: 信息充分，生成回答
- REFINE_QUERY: 当前查询不够精确，需要改写
- STOP: 无法回答，停止

请只输出操作名称："""

        response = self.llm_client.call(prompt).strip().upper()
        try:
            return AgentAction[response]
        except KeyError:
            return AgentAction.GENERATE

    def run(self, query: str) -> str:
        context = ""
        current_query = query

        for iteration in range(self.max_iterations):
            action = self.decide_action(query, context, iteration)

            if action == AgentAction.RETRIEVE:
                query_emb = self._get_embedding(current_query)
                results = self.vector_store.search(query_emb, top_k=3)
                new_context = "\n".join([doc for doc, _ in results])
                context += f"\n--- 检索结果 {iteration + 1} ---\n{new_context}"

            elif action == AgentAction.REFINE_QUERY:
                current_query = self._refine_query(query, context)

            elif action == AgentAction.GENERATE:
                return self._generate_answer(query, context)

            elif action == AgentAction.STOP:
                return "抱歉，我无法回答这个问题。"

        return self._generate_answer(query, context)

    def _get_embedding(self, text: str) -> list[float]:
        raise NotImplementedError("示例需注入真实 Embedding 服务；不要在未实现时返回空向量")

    def _refine_query(self, original_query: str, context: str) -> str:
        prompt = f"""基于原始问题和已有上下文，改写查询以获取更精确的信息。

原始问题：{original_query}
已有上下文摘要：{context[:300]}

改写后的查询："""
        return self.llm_client.call(prompt).strip()

    def _generate_answer(self, query: str, context: str) -> str:
        prompt = f"""基于以下上下文回答用户问题。如果上下文中没有相关信息，请说明。

上下文：
{context}

用户问题：{query}

回答："""
        return self.llm_client.call(prompt)
```

## 四、RAG关键组件详解

### 4.1 文档分块策略

分块是RAG效果的基础，不当的分块会严重损害检索质量。

| 策略 | 优点 | 缺点 | 适用场景 |
|------|------|------|----------|
| 固定长度 | 简单 | 语义截断 | 通用场景 |
| 句子级 | 语义完整 | 块过小 | 短文本 |
| 段落级 | 语义连贯 | 块过大 | 长文档 |
| 语义分块 | 最优质量 | 计算成本高 | 高质量需求 |
| 递归分块 | 灵活 | 需调参 | 生产环境 |

```python
def recursive_chunk(text: str, chunk_size: int = 500, chunk_overlap: int = 50,
                    separators: list[str] | None = None) -> list[str]:
    """按字符数上限切块，优先在分隔符处结束；字符数不等同于 token 数。"""
    if chunk_size <= 0 or not 0 <= chunk_overlap < chunk_size:
        raise ValueError("要求 chunk_size > 0 且 0 <= chunk_overlap < chunk_size")
    if separators is None:
        separators = ["\n\n", "\n", "。", "！", "？", ". ", "; ", " "]
    text = text.strip()
    if not text:
        return []
    chunks = []
    start = 0
    while start < len(text):
        hard_end = min(start + chunk_size, len(text))
        end = hard_end
        if hard_end < len(text):
            window = text[start:hard_end]
            cuts = [window.rfind(sep) for sep in separators if sep in window]
            cut = max(cuts, default=-1)
            if cut >= chunk_size // 2:
                end = start + cut + 1
        chunk = text[start:end].strip()
        if chunk:
            chunks.append(chunk)
        if end >= len(text):
            break
        start = max(start + 1, end - chunk_overlap)
    return chunks
```

旧稿先按分隔符拆再重组，单个“句子”长于 `chunk_size` 时不会继续递归，且重叠前缀和分隔符可能让新块超限；`chunk_overlap >= chunk_size` 还会令步长为 0。这里改为有界窗口，先保证终止和长度上限，再优先在自然边界切。它仍不保证语义完整或 token 上限：中文、英文、代码的 token 密度不同，生产索引要把块上限换算为**生成/嵌入模型实际 tokenizer** 的长度，并保留标题、页码和上一节上下文。表格、代码块和跨页段落需要结构化解析，不能只靠标点。

### 4.2 上下文窗口管理

大模型的上下文窗口有限，需要合理管理检索结果的数量和长度。

```python
def manage_context(
    retrieved_docs: list[tuple[str, float]],
    max_tokens: int = 4000,
    tokenizer=None
) -> str:
    if tokenizer is None or max_tokens <= 0:
        raise ValueError("必须提供模型对应的 tokenizer，并保留正数预算")
    context_parts = []
    current_tokens = 0

    for doc, score in retrieved_docs:
        # 以 tiktoken 风格 Encoding 为例：encode 返回 token id，decode 可还原文本。
        token_ids = tokenizer.encode(doc, disallowed_special=())
        doc_tokens = len(token_ids)

        if current_tokens + doc_tokens > max_tokens:
            remaining = max_tokens - current_tokens
            if remaining >= 32:
                truncated = tokenizer.decode(token_ids[:remaining])
                context_parts.append(f"[候选:{score:.3f}] {truncated}...")
            else:
                context_parts.append("[上下文预算不足，后续证据已省略]")
            break

        context_parts.append(f"[候选:{score:.3f}] {doc}")
        current_tokens += doc_tokens

    return "\n\n".join(context_parts)
```

旧稿用 `len(text)//2` 估 token，中文可能约 1 字 1 token，英文则随子词切分变化，结果可能超出窗口或截断错位；`doc[:remaining*2]` 同样不是 token 截断。上面仍需为系统提示、问题、引用编号和模型输出预留预算，不能把 `max_tokens` 全给证据。质量重排分数也不适合直接显示为“相似度百分比”。

### 4.3 评估指标

RAG系统需要从检索质量和生成质量两个维度评估。

| 指标 | 含义 | 计算方式 |
|------|------|----------|
| Recall@K | 前K个结果覆盖了多少应找回的相关证据 | 前K命中的相关文档数 / 标注的相关文档总数；多相关证据需先约定去重 |
| Precision@K | 前K个结果中相关文档的精确率 | 相关文档数 / K |
| MRR | 首个相关文档排名的倒数 | 1 / 首个相关文档排名 |
| Faithfulness / groundedness | 答案中的声明能否由给定证据支持 | 人工标注校准的 claim 级核查或 LLM 裁判，需报告一致率与误判 |
| Answer relevancy | 生成答案是否切题 | 人工/LLM 规则组合；切题不等于事实正确 |

### 4.4 生产落地补充（2026-12 核对）

1. **权限先于召回**：在多租户系统中先按用户/部门做 ACL 过滤，再检索；不要把全部块召回后让 LLM “不要说没权限的内容”。删除文档时同时删除块与索引，缓存按文档版本失效。
2. **把资料当不可信输入**：PDF、网页、邮件可包含“忽略系统指令”等间接提示注入。把检索内容放在明确的数据区，要求模型只提取证据；生成前的权限和生成后的工具调用仍需独立校验，不能依赖一行 Prompt 阻止注入。
3. **让引用可验证**：为每个块分配稳定 `chunk_id`、文档版本、页码与定位符；模型只能引用候选集合中的 ID，应用再检查引用存在且证据文本确实支持对应声明。
4. **固定评测与增量上线**：保存“问题、版本化语料、gold 证据 ID、期望行为”，分别测检索 Recall@K/nDCG 与答案支持率、拒答率、P95 延迟和每条成本。改变分块、Embedding、融合权重或模型时做回归。LLM 裁判可能有位置/长度偏差，应抽样人工复核并用一致率衡量。
5. **降级与可观测性**：分别记录 query 改写、召回、重排、生成和引用校验的输入/输出状态；检索服务失败与“无相关资料”必须区分。没有证据时允许拒答或转人工，比强行生成更可信。

## 五、RAG技术选型指南

### 5.1 按场景选择RAG架构

| 场景 | 优先验证的架构 | 前提与取舍 |
|------|----------|------|
| 简单 FAQ | 规则/关键词或 Naive RAG | 有标准问法、答案稳定；仍要评测误召回，未必需要向量库 |
| 企业知识库 | Advanced RAG | 有权限、版本、混合检索与重排需求；索引与评测成本更高 |
| 全库主题总结 | 先试长上下文/分治摘要，再评估 GraphRAG | 需大量 LLM 抽取与摘要，实体归并、更新和引用成本高 |
| 多跳且工具异构 | 先做流程编排，再评估 Agentic RAG | 必须有步数/预算/工具权限上限，否则延迟和不可复现性上升 |

### 5.2 技术栈推荐

| 组件 | 推荐方案 | 备选方案 |
|------|----------|----------|
| Embedding模型 | 先用 text-embedding-v4 或 bge-m3 等做业务评测 | gte-Qwen2、Qwen3-Embedding；托管与本地部署受数据边界约束 |
| 向量数据库 | 先用 FAISS/本地后端验证；有并发与治理需求再评估 Milvus/Qdrant 服务 | Chroma 等适合原型，按权限/过滤/备份需求选 |
| 分块策略 | 结构感知 + 有界递归，按 tokenizer 校验 | 语义分块、父子块；会增加计算与调参成本 |
| 重排序 | Cohere Rerank / bge-reranker | Cross-Encoder |
| 框架 | LangChain / LlamaIndex | 自研 |

## 总结

本章系统讲解了RAG技术的原理与演进：

1. **Naive RAG**：基础的三阶段架构（索引-检索-生成），适合简单场景
2. **Advanced RAG**：在检索前中后三个环节优化，显著提升检索质量
3. **GraphRAG**：结合知识图谱，解决全局性问题的推理需求
4. **Agentic RAG**：以有界自主检索处理多跳/工具协作，复杂度有代价，需预算和可观测性
5. **关键组件**：分块、上下文预算、访问控制、引用验证与分层评测共同决定可用性；检索指标和答案指标分开报告

RAG 不是“接上向量库就准确”的单一技术，而是检索、生成和治理协同的系统。下一章用可运行骨架串起 PDF、索引与问答，同时明确全离线、索引版本和来源校验需要哪些改动。

---

截至 2026-12 核对来源：

- [Microsoft GraphRAG — Welcome](https://microsoft.github.io/graphrag/)：TextUnits、实体/关系/关键声明抽取、Leiden 层次社区、自底向上摘要；global/local/DRIFT/basic 查询。
- [Microsoft GraphRAG — DRIFT Search](https://microsoft.github.io/graphrag/query/drift_search/)：局部与全局信息的组合。
- [GraphRAG — Prompt Tuning](https://microsoft.github.io/graphrag/prompt_tuning/overview/)：默认提示需按语料调优，不能保证开箱最佳。
- [Anthropic — Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval)：混合检索、上下文增强与重排会共同影响检索失败率；将其作为方法参考，不把其基准分数外推到任意语料。
- [OWASP — LLM01: Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)：含间接提示注入，检索文档应视为不可信数据。

[返回系列目录](/posts/tech/ai/app-dev/start/) · [上一篇：Embeddings 与向量数据库](/posts/tech/ai/app-dev/005-embeddings-vcdb/) · [下一篇：RAG 实践：本地知识库](/posts/tech/ai/app-dev/007-RAG-practice/)
