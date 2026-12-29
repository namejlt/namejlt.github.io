---
title: "AI 应用开发-013 多模型协作与编排"
date: 2025-06-04T09:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/AI/应用开发"]
tags: ["AI", "应用开发", "大模型", "多模型", "模型编排", "MoE"]
---

## 概述

单一模型难以同时满足全部质量、延迟、成本和数据驻留要求。多模型编排把这些取舍放到应用侧：按任务路由、先用便宜模型再升级、并行采样后验证，或把不同供应商作为故障备份。本章同时区分“模型内部的稀疏 MoE 架构”和“应用把请求分给不同完整模型的路由”，两者不是同一层技术。

> **截至 2026-12 核对。** 原文的模型表是 2025-06 快照，不能回答 2026 年谁“最强”。官方文档显示通用模型已多次换代：阿里云 [Qwen4-Max](https://help.aliyun.com/zh/model-studio/qwen4-max)是支持文本/图像/视频输入与工具调用的 MoE 多模态模型，API ID 为 `qwen4-max`；[模型价格页](https://help.aliyun.com/zh/model-studio/model-pricing)还列出 `qwen3.5-flash`、`qwen3.5-plus` 等按上下文分档计费的模型。Anthropic [发布记录](https://docs.anthropic.com/en/release-notes/api)列出 Claude Opus 4.7；DeepSeek [V4 发布说明](https://api-docs.deepseek.com/zh-cn/news/news260424/)列出 `deepseek-v4-pro`（1.6T 总参数/49B 激活）与 `deepseek-v4-flash`（284B/13B）。这些是能力与计费会变化的服务，不是固定排名；生产代码应固定版本并做自有任务评测。

**系列位置：**[上一篇：Agent 应用开发](/posts/tech/ai/app-dev/012-agent-app/) · [下一篇：模型微调](/posts/tech/ai/app-dev/014-fine-tuning/)

## 一、为什么需要多模型协作

### 1.1 单模型的局限

| 局限 | 表现 | 多模型方案 |
|------|------|-----------|
| 能力边界 | 通用模型专业能力不足 | 路由到专业模型 |
| 成本效率 | 所有请求用最强模型太贵 | 简单问题用小模型 |
| 延迟 | 大模型推理慢 | 简单场景用快速模型 |
| 可靠性 | 单点故障 | 多模型互备 |
| 合规 | 数据不能出境 | 本地模型处理敏感数据 |

### 1.2 2025 年原表的定性修正

“GPT-4o 综合最强”“Claude 3.5 长文本最好”“Llama 4 是 400B+”都属于会过期的横向断言，而且参数量、开放权重与 API 可用模型不能混为一谈。2025 年的多模型判断仍可用于理解历史选型：小模型承接分类和简单抽取、通用中模型承接日常生成、旗舰模型处理长上下文或多步任务。但具体胜者必须由当期基准和业务评测决定。

| 维度 | 应核对的事实 | 对编排的影响 |
|------|--------------|--------------|
| 能力与模态 | 输入/输出模态、工具调用、结构化输出、上下文长度 | 先硬过滤不满足要求的模型，再比较质量 |
| 参数激活 | 总参数、每 token 激活参数、是否开放权重 | 总参数大不等于每请求成本一定高；本地部署看显存、吞吐与并发 |
| 推理模式 | 是否默认思考/深度推理、最大输出与推理预算 | 思考模式可能增加延迟和输出计费，不能只比较每百万输入 token 单价 |
| 区域与数据 | 区域部署、缓存、日志保留、可用模型 ID | 合规/驻留约束可能比排行榜更能决定候选集 |

上表不是替代官方模型列表；模型别名可能滚动升级。需要可重复评测时固定带日期的模型快照；若供应商不提供快照，记录调用日期和响应模型名。

## 二、多模型协作架构

### 2.1 路由模式

根据请求特征将任务路由到最合适的模型。

```python
import dashscope
import logging
import os
import time
from enum import Enum

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

dashscope.api_key = os.environ["DASHSCOPE_API_KEY"]


class TaskComplexity(Enum):
    SIMPLE = "simple"
    MEDIUM = "medium"
    COMPLEX = "complex"


class ModelRouter:
    def __init__(self):
        # 模型 ID 是可替换配置，不在业务代码里假定“最贵 = 最强”。
        self.models = {
            TaskComplexity.SIMPLE: os.getenv("MODEL_SIMPLE", "qwen3.5-flash"),
            TaskComplexity.MEDIUM: os.getenv("MODEL_MEDIUM", "qwen3.5-plus"),
            TaskComplexity.COMPLEX: os.getenv("MODEL_COMPLEX", "qwen4-max"),
        }

    def classify_complexity(self, query: str) -> TaskComplexity:
        """可解释的基线规则；上线前必须用带标签的真实请求测路由准确率。"""
        complex_keywords = ["分析", "推理", "比较", "评估", "设计", "架构", "优化"]
        medium_keywords = ["解释", "总结", "翻译", "改写", "提取"]

        if any(kw in query for kw in complex_keywords):
            return TaskComplexity.COMPLEX
        elif any(kw in query for kw in medium_keywords):
            return TaskComplexity.MEDIUM
        else:
            return TaskComplexity.SIMPLE

    def route(self, query: str) -> str:
        complexity = self.classify_complexity(query)
        model = self.models[complexity]
        logger.info(f"路由: {query[:30]}... → {model} (复杂度: {complexity.value})")
        return model


class MultiModelClient:
    def __init__(self):
        self.router = ModelRouter()

    def chat(self, query: str) -> dict:
        model = self.router.route(query)
        start_time = time.time()

        try:
            response = dashscope.Generation.call(
                model=model,
                messages=[{"role": "user", "content": query}],
                result_format="message"
            )
            elapsed = time.time() - start_time

            if response.status_code == 200:
                return {
                    "query": query,
                    "model": model,
                    "answer": response.output.choices[0].message.content,
                    "latency": round(elapsed, 2),
                    "tokens": response.usage.total_tokens if response.usage else 0
                }
        except Exception as e:
            logger.error(f"模型调用失败: {e}")

        return {
            "query": query, "model": model, "answer": None,
            "latency": round(time.time() - start_time, 2), "tokens": 0,
            "error": "模型调用失败或返回非 200",
        }


if __name__ == "__main__":
    client = MultiModelClient()

    queries = [
        "你好",
        "请解释什么是RAG技术",
        "请分析RAG和微调在知识密集型应用中的优劣，并给出架构设计建议"
    ]

    for q in queries:
        result = client.chat(q)
        print(f"问题: {q}")
        print(f"模型: {result['model']}, 延迟: {result['latency']}s")
        print(f"回答: {result['answer'][:100]}...\n")
```

### 2.2 级联模式

先由小模型尝试，只有可验证的失败或验收器不通过才升级。模型自己说“可能”“不确定”不是校准过的置信度；生成模型的自然语言置信度通常不可靠。下面把验收器做成显式回调，便于按任务使用 JSON Schema、单元测试、数值校验或有标注集的分类器。

```python
import logging
import os
import time
import dashscope
from typing import Callable

dashscope.api_key = os.environ["DASHSCOPE_API_KEY"]
logger = logging.getLogger(__name__)

class CascadeClient:
    def __init__(
        self,
        verifier: Callable[[str, str], float],
        models: list[str] | None = None,
        threshold: float = 1.0,
    ):
        self.models = models or ["qwen3.5-flash", "qwen3.5-plus", "qwen4-max"]
        self.verifier = verifier
        self.threshold = threshold

    def chat(self, query: str) -> dict:
        attempts = []
        for model in self.models:
            started = time.monotonic()
            try:
                response = dashscope.Generation.call(
                    model=model,
                    messages=[{"role": "user", "content": query}],
                    result_format="message"
                )
                if response.status_code != 200:
                    attempts.append({"model": model, "status": response.status_code})
                    continue
                answer = response.output.choices[0].message.content or ""
                score = float(self.verifier(query, answer))
                attempts.append({
                    "model": model, "score": score,
                    "latency": round(time.monotonic() - started, 3),
                    "status": "accepted" if score >= self.threshold else "rejected",
                })
                if score >= self.threshold:
                    return {
                        "status": "ok", "model": model, "answer": answer,
                        "score": score, "attempts": attempts,
                        "escalated": model != self.models[0],
                    }
            except Exception as e:
                logger.error("模型 %s 调用失败: %s", model, e)
                attempts.append({"model": model, "error": str(e)})
                continue

        # 不要谎称最后一个模型给出了答案；所有尝试失败就明确失败。
        return {
            "status": "failed", "model": None, "answer": None,
            "score": 0.0, "attempts": attempts, "escalated": len(attempts) > 1,
        }


def nonempty_guard(query: str, answer: str) -> float:
    """仅作最小格式验收演示，不是“答案正确概率”。"""
    return 1.0 if answer.strip() else 0.0
```

真实任务应替换 `nonempty_guard`：抽取任务校验 JSON 与字段类型并核对源文，代码任务运行单测，带标准答案的任务判断最终数值，开放式问答用有标注样本校准的评审器。升级前还要区分“答案不合格”与“服务限流/超时”；对后者直接重试同模型可能更便宜，且非幂等请求不能盲目重试。

### 2.3 并行模式

多个模型同时回答，选择最优结果或融合多个结果。

```python
import concurrent.futures
import os
import dashscope
from typing import Callable

dashscope.api_key = os.environ["DASHSCOPE_API_KEY"]

class ParallelClient:
    def __init__(self, evaluator: Callable[[str, str], float], models: list[str] | None = None):
        self.models = models or ["qwen3.5-flash", "qwen3.5-plus"]
        self.evaluator = evaluator

    def _call_model(self, model: str, query: str) -> dict:
        try:
            response = dashscope.Generation.call(
                model=model,
                messages=[{"role": "user", "content": query}],
                result_format="message"
            )
            if response.status_code != 200:
                return {"ok": False, "model": model, "answer": None,
                        "error": f"HTTP status {response.status_code}"}
            return {"ok": True, "model": model,
                    "answer": response.output.choices[0].message.content or ""}
        except Exception as e:
            return {"ok": False, "model": model, "answer": None, "error": str(e)}

    def chat(self, query: str) -> dict:
        with concurrent.futures.ThreadPoolExecutor(max_workers=len(self.models)) as executor:
            futures = {
                executor.submit(self._call_model, model, query): index
                for index, model in enumerate(self.models)
            }
            results = [None] * len(self.models)
            for future in concurrent.futures.as_completed(futures):
                results[futures[future]] = future.result()

        successful = [item for item in results if item["ok"]]
        if not successful:
            return {"status": "failed", "query": query, "results": results, "best": None}

        def rank(item):
            try:
                score = float(self.evaluator(query, item["answer"]))
            except Exception:
                score = float("-inf")
            return score, -results.index(item)

        best = max(successful, key=rank)
        return {"status": "ok", "query": query, "results": results, "best": best}
```

原代码在非 200 时忘记返回字典，`max(..., key=lambda r: len(r["answer"]))` 既会因 `None` 报错，也会把“调用失败: ...”“不知道”或更长但更错的文本排在前面。修正版要求每个结果带 `ok`，失败项不参与选择，由任务专用评审器打分；平票保持配置顺序。文档问答的评审器应先核对引用证据，代码生成应运行测试，不能默认“更长 = 更好”。

## 三、混合专家（MoE）架构

### 3.1 MoE原理

MoE（Mixture of Experts）是 Transformer 内部的一种层结构：门控网络针对每个 token 给多个前馈“专家”打分，通常只计算 Top-K 专家再按权重合并。它改变的是模型内部的参数激活方式，不是把请求交给几个独立 LLM 投票。DeepSeek-V3/R1、Qwen3 的 MoE 版本以及 Qwen4-Max 是例子，但 Qwen3 系列也有稠密模型；`DeepSeek-R1-Distill` 则是蒸馏模型，不能把蒸馏版的参数或行为直接等同于原 MoE 模型。

```
输入 → 门控网络(Gate) → 选择Top-K专家 → 专家并行计算 → 加权融合 → 输出
```

### 3.2 应用层专家路由（不是 MoE）

应用层按任务选择完整模型可以称为“专家路由”或“模型路由”，不要称为 MoE。下面只产出路由计划；真正执行前还需按供应商构造请求。原文把 `deepseek-r1:7b` 和 DashScope 模型 ID 放进同一个映射，但前者通常是 Ollama 拉取的蒸馏模型，不能直接传给 `dashscope.Generation.call`。

```python
class ApplicationRouter:
    def __init__(self):
        self.experts = {
            "code": {"provider": "dashscope", "model": os.getenv("EXPERT_CODE_MODEL", "qwen3.5-plus")},
            "math": {"provider": "dashscope", "model": os.getenv("EXPERT_MATH_MODEL", "qwen4-max")},
            "creative": {"provider": "dashscope", "model": os.getenv("EXPERT_CREATIVE_MODEL", "qwen3.5-plus")},
            "analysis": {"provider": "dashscope", "model": os.getenv("EXPERT_ANALYSIS_MODEL", "qwen4-max")},
            "chat": {"provider": "dashscope", "model": os.getenv("EXPERT_CHAT_MODEL", "qwen3.5-flash")},
        }

    def gate(self, query: str) -> list[str]:
        if any(kw in query for kw in ["代码", "编程", "函数", "bug", "debug"]):
            return ["code"]
        elif any(kw in query for kw in ["计算", "数学", "方程", "证明"]):
            return ["math"]
        elif any(kw in query for kw in ["写", "创作", "故事", "文案"]):
            return ["creative"]
        elif any(kw in query for kw in ["分析", "对比", "评估", "深度"]):
            return ["analysis"]
        else:
            return ["chat"]

    def plan(self, query: str) -> dict:
        selected_experts = self.gate(query)
        expert = self.experts[selected_experts[0]]

        return {
            "query": query,
            "expert": selected_experts[0],
            "provider": expert["provider"],
            "model": expert["model"],
            "selected_experts": selected_experts,
            "executed": False,
        }
```

这段 `gate` 仍是关键词演示，不能证明模型在代码或数学上更强。若要走本地模型，应使用对应运行时（例如 Ollama 的 HTTP API）并配置超时、并发和显存；若走云端，就使用该供应商的客户端。跨供应商还要统一消息格式、工具调用和错误码，保存路由原因与降级记录。

## 四、多模型编排最佳实践

### 4.1 编排策略选择

| 策略 | 适用场景 | 优势 | 劣势 |
|------|----------|------|------|
| 路由 | 明确的任务分类 | 成本低、延迟低 | 分类可能不准 |
| 级联 | 置信度要求高 | 质量有保障 | 可能多次调用 |
| 并行 | 结果质量要求高 | 可选最优 | 成本高 |
| 领域路由 | 任务类型边界清楚 | 可针对领域选模型 | 路由错时质量骤降，需维护标签与评测 |

### 4.2 成本优化

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class TokenPrice:
    input_per_million: float
    output_per_million: float
    currency: str = "CNY"


class CostOptimizer:
    # 示例快照：北京地域、普通在线调用、未计缓存/批量/思考预算差异。
    # 价格会变，应从供应商价目表加载并记录生效日期，不能把本表当实时报价。
    PRICES = {
        "qwen4-max": TokenPrice(10.0, 30.0),
        "qwen3.5-flash": TokenPrice(0.2, 2.0),
    }

    def estimate_cost(self, model: str, input_tokens: int, output_tokens: int) -> float:
        if min(input_tokens, output_tokens) < 0:
            raise ValueError("token 数不能为负")
        price = self.PRICES[model]
        return (
            input_tokens * price.input_per_million
            + output_tokens * price.output_per_million
        ) / 1_000_000

    def affordable(self, input_tokens: int, output_tokens: int, budget: float) -> list[str]:
        if budget < 0:
            raise ValueError("预算不能为负")
        return [
            model for model in self.PRICES
            if self.estimate_cost(model, input_tokens, output_tokens) <= budget
        ]
```

这里修正了三个成本问题：输入与输出分开计价；按每百万 token 而不是来源不明的“每 1K 统一价”；用调用方提供的 token 估算或真实计量，不用字符数乘 2 假充 tokenizer。价目快照取自[百炼模型价格页](https://help.aliyun.com/zh/model-studio/model-pricing)（2026-12 核对，阶梯价与缓存另计）。选择最便宜且预算内的模型前，仍要先通过质量门槛；自部署模型的边际 API 费用为 0，但 GPU、闲置和运维成本不是 0。

## 总结

1. **路由**：根据输入类型、难度、驻留与预算选择模型。关键词规则只是基线；用留出的真实请求、人工标签和线上质量监控校准，分类错误要有回退。
2. **级联**：小模型输出经过任务验收器再决定是否升级；不再把“可能”“不确定”等词换算成伪置信度，也不把全部失败伪装成最后模型已回答。
3. **并行**：只在任务可验证且错误成本高时使用。失败结果不参与排序，评分函数必须面向正确性，不能偏向长度。
4. **架构区分**：MoE 是模型内部的稀疏专家计算；应用层路由选择完整模型；二者可以同时出现，但不是同一个机制。
5. **成本**：分别估算输入、输出、推理 token、缓存和重试，记录币种、地域、上下文分档与价目日期。准确率或任务成功率、P50/P95 延迟、每成功任务成本应一起看。

**验证边界。** `ModelRouter.classify_complexity`、`ApplicationRouter.plan`、`CostOptimizer`、失败回退和评审器排序可以离线单测；本文没有执行真实 DashScope 请求，也没有在 2026 年的模型上测出质量提升。上线前应固定一组任务及标准答案，分别跑每个候选模型和编排策略，比较质量、延迟与成本；任何“最强”“最快”结论都以该评测结果和调用日期为限。

核对来源：[Qwen4-Max](https://help.aliyun.com/zh/model-studio/qwen4-max)、[百炼计费](https://help.aliyun.com/zh/model-studio/model-pricing)、[DeepSeek V4 发布与模型规格](https://api-docs.deepseek.com/zh-cn/news/news260424/)、[DeepSeek R1 仓库](https://github.com/deepseek-ai/DeepSeek-R1)、[Anthropic API 发布记录](https://docs.anthropic.com/en/release-notes/api)。
