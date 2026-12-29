---
title: "AI 应用开发-015 分析式AI"
date: 2025-06-06T09:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/AI/应用开发"]
tags: ["AI", "应用开发", "大模型", "分析式AI", "生成式AI", "数据分析"]
---

## 概述

“分析式 AI（Analytical AI）”常被用来指预测、分类、聚类、优化等决策分析系统，“生成式 AI”常指生成文本、图像等内容的模型。这是便于讨论的工程分类，不是严谨的模型谱系：分类器是判别式模型，朴素贝叶斯、语言模型也能生成；生成模型也可用于分类、表示学习和异常检测。下面按“任务主要产出预测还是内容”讨论，避免把某一类模型说得天然更可解释或更安全。

> **截至 2026-12 核对。** scikit-learn 的估计器接口、`Pipeline`、`ColumnTransformer` 和指标定义保持稳定；变化更快的是模型与工具选择，而不是准确率、F1、校准这些评估原则。本文修复了三处实践问题：随机森林特征重要性被当成因果解释、LLM 只看摘要就断言模型结论、把统计 JSON 直接截断 1000 字符后交给模型。LLM 段落仍是需要密钥的远程调用示例，未在本次审校中执行。

**系列位置：**[上一篇：模型微调](/posts/tech/ai/app-dev/014-fine-tuning/) · [下一篇：AI 算法基础](/posts/tech/ai/app-dev/016-ai-algorithm/)

## 一、分析式AI vs 生成式AI

### 1.1 核心区别

| 维度 | 分析式AI | 生成式AI |
|------|----------|----------|
| 目标 | 估计关系、预测、排序或选择动作 | 建模数据分布并采样新内容 |
| 输出 | 类别、数值、分数、分组 | 文本、图像、代码等 |
| 方法 | 既可是线性模型，也可是深度网络或 Transformer | 也可是统计/概率图模型，不限于 Transformer |
| 评估 | 任务相关的准确率、F1、召回率、校准、决策收益 | 任务约束、事实性、人工偏好、专用自动评测 |
| 典型任务 | 分类、回归、聚类、异常检测、因果推断 | 生成、改写、对话、代码与多模态合成 |
| 可解释性 | 取决于模型与解释工具；随机森林也需谨慎解释 | 可能通过引用、工具记录验证，但不天然可信 |

### 1.2 两者结合的趋势

```
分析式AI（理解数据） + 生成式AI（生成内容） = 智能AI应用
```

典型案例：
- **RAG**：分析式AI（检索排序）+ 生成式AI（答案生成）
- **智能BI**：分析式AI（数据聚合）+ 生成式AI（报告生成）
- **风控系统**：分析式AI（风险评估）+ 生成式AI（风险报告）

## 二、分析式AI核心方法

### 2.1 分类

```python
from sklearn.datasets import load_iris
from sklearn.model_selection import StratifiedKFold, cross_val_score, train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.inspection import permutation_importance
from sklearn.metrics import classification_report, accuracy_score
from sklearn.pipeline import make_pipeline
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


def classification_example():
    iris = load_iris()
    X_train, X_test, y_train, y_test = train_test_split(
        iris.data, iris.target, test_size=0.2, random_state=42, stratify=iris.target
    )

    clf = make_pipeline(
        RandomForestClassifier(n_estimators=200, random_state=42, min_samples_leaf=2)
    )
    clf.fit(X_train, y_train)

    cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
    cv_scores = cross_val_score(clf, X_train, y_train, cv=cv, scoring="f1_macro")
    y_pred = clf.predict(X_test)
    accuracy = accuracy_score(y_test, y_pred)

    logger.info(f"分类准确率: {accuracy:.4f}")
    logger.info(f"\n{classification_report(y_test, y_pred, target_names=iris.target_names)}")

    # 在留出集上看“打乱该列后准确率下降多少”，比不稳定的不纯度重要性更贴近当前任务；
    # 相关性仍不是因果效应，相关特征会分摊重要性。
    perm = permutation_importance(
        clf, X_test, y_test, scoring="accuracy", n_repeats=30, random_state=42
    )
    feature_importance = sorted(
        zip(iris.feature_names, perm.importances_mean),
        key=lambda x: x[1], reverse=True
    )
    logger.info("训练集 5 折 F1-macro: %.4f ± %.4f", cv_scores.mean(), cv_scores.std())
    for name, importance in feature_importance:
        logger.info("置换重要性: %s = %.4f", name, importance)

    return clf


if __name__ == "__main__":
    classification_example()
```

### 2.2 回归

```python
from sklearn.datasets import fetch_california_housing
from sklearn.model_selection import train_test_split
from sklearn.ensemble import GradientBoostingRegressor
from sklearn.metrics import mean_squared_error, r2_score
import numpy as np
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


def regression_example():
    housing = fetch_california_housing()
    X_train, X_test, y_train, y_test = train_test_split(
        housing.data, housing.target, test_size=0.2, random_state=42
    )

    model = GradientBoostingRegressor(
        n_estimators=200,
        max_depth=5,
        learning_rate=0.1,
        random_state=42
    )
    model.fit(X_train, y_train)

    y_pred = model.predict(X_test)
    rmse = np.sqrt(mean_squared_error(y_test, y_pred))
    r2 = r2_score(y_test, y_pred)

    logger.info(f"RMSE: {rmse:.4f}")
    logger.info(f"R²: {r2:.4f}")

    return model


if __name__ == "__main__":
    regression_example()
```

### 2.3 聚类

```python
from sklearn.datasets import make_blobs
from sklearn.cluster import KMeans
from sklearn.metrics import silhouette_score
from sklearn.preprocessing import StandardScaler
import numpy as np
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


def clustering_example():
    X, _ = make_blobs(n_samples=300, centers=4, random_state=42)
    X = StandardScaler().fit_transform(X)

    best_k = 2
    best_score = -1
    scores = {}

    for k in range(2, 8):
        kmeans = KMeans(n_clusters=k, random_state=42, n_init=10)
        labels = kmeans.fit_predict(X)
        score = silhouette_score(X, labels)
        scores[k] = score

        if score > best_score:
            best_score = score
            best_k = k

    logger.info(f"最优聚类数: {best_k}, 轮廓系数: {best_score:.4f}")
    for k, score in scores.items():
        logger.info(f"  K={k}: 轮廓系数={score:.4f}")

    final_kmeans = KMeans(n_clusters=best_k, random_state=42, n_init=10)
    final_labels = final_kmeans.fit_predict(X)

    return final_kmeans, final_labels


if __name__ == "__main__":
    clustering_example()
```

轮廓系数只能在“簇内紧凑、簇间分离”的度量下比较，适合作为候选 K 的参考，不是“正确簇数”的概率。这里用生成数据的真值检查方法是否找回结构；真实业务中还要看簇大小、可行动性和稳定性。聚类前标准化避免量纲大的列支配距离；若使用业务标签评估，标签不参与聚类拟合。随机划分的分类结果也只反映此类分布；高准确率不推导因果，类别不平衡时应重点看每类召回、PR-AUC、混淆矩阵与误判成本，概率输出还需用校准曲线/ECE/Brier 检查。

## 三、分析式AI与LLM的结合

### 3.1 LLM增强分析式AI

```python
import dashscope
import json
import logging
import os

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

dashscope.api_key = os.environ["DASHSCOPE_API_KEY"]


class LLMEnhancedAnalyzer:
    def __init__(self):
        self.model = "qwen-turbo"

    def interpret_model_result(self, model_type: str, metrics: dict, feature_importance: list = None) -> str:
        prompt = f"""请把以下指标改写成给业务方看的数据说明，不得新增未提供的事实：

模型类型：{model_type}
评估指标：{json.dumps(metrics, ensure_ascii=False)}
特征重要性：{json.dumps(feature_importance, ensure_ascii=False) if feature_importance else '无'}

请包含：
1. 指标在什么数据、标签和阈值下计算；没有 test 指标就不要宣称泛化效果
2. 指标数值本身，不把 accuracy=0.95 改写成“95% 的人会流失/95% 可靠”
3. 相关特征不等于因果；特征重要性会受编码、相关性和采样波动影响
4. 如需改进建议，标为待实验验证的假设，并说明缺少什么数据"""

        response = dashscope.Generation.call(
            model=self.model,
            messages=[{"role": "user", "content": prompt}],
            result_format="message"
        )
        if response.status_code == 200:
            return response.output.choices[0].message.content
        return "分析报告生成失败"

    def suggest_features(self, domain: str, existing_features: list[str], target: str) -> str:
        prompt = f"""在{domain}领域，现有特征为{existing_features}，预测目标为{target}。
请建议5-10个可能有用的衍生特征，并说明理由。"""

        response = dashscope.Generation.call(
            model=self.model,
            messages=[{"role": "user", "content": prompt}],
            result_format="message"
        )
        if response.status_code == 200:
            return response.output.choices[0].message.content
        return "特征建议生成失败"


if __name__ == "__main__":
    analyzer = LLMEnhancedAnalyzer()

    report = analyzer.interpret_model_result(
        model_type="鸢尾花随机森林（演示配置）",
        metrics={"test_accuracy": 0.95, "test_f1_macro": 0.94},
        feature_importance=[("花瓣长度（置换重要性）", 0.45), ("花瓣宽度（置换重要性）", 0.35)]
    )
    print(report)
```

上面传入的指标是手工构造的演示值，不是前两个训练函数跑出的实测结果；此前把它们写成“随机森林准确率 0.95、特征重要性 0.45”会让人误以为训练已产出这些数。可复现报告应直接把真实 `metrics` 和 `perm.importances_mean` 序列化传入。LLM 未看到原始数据、特征分布或业务定义，只能改写报告，不能判断因果或替代模型验收；没有契约的“生成改进建议”也只能算头脑风暴。

### 3.2 分析式AI增强LLM

```python
class AnalyticsEnhancedRAG:
    def __init__(self):
        self.model = "qwen-turbo"

    def analyze_and_respond(self, query: str, data: list[dict]) -> str:
        import pandas as pd
        df = pd.DataFrame(data)

        numeric = df.select_dtypes(include="number")
        stats = {
            "row_count": len(df),
            "column_count": len(df.columns),
            "missing_by_column": df.isna().sum().to_dict(),
            "numeric_stats": numeric.describe().to_dict() if not numeric.empty else {},
        }
        payload = json.dumps(stats, ensure_ascii=False, default=str)
        if len(payload) > 12000:
            # 明确报错，不截断半段 JSON 后让模型自行“脑补”。
            return "统计结果过大，请先选择与问题相关的聚合指标再生成说明"

        prompt = f"""仅根据下面已计算的统计事实回答用户问题；不得推测未提供的因果。

        数据概况：{payload}

        用户问题：{query}

        如果统计量不足以回答问题，请明确说明还需要哪些分组或指标。"""

        response = dashscope.Generation.call(
            model=self.model,
            messages=[{"role": "user", "content": prompt}],
            result_format="message"
        )
        if response.status_code == 200:
            return response.output.choices[0].message.content
        return "分析回答生成失败"
```

旧版只给 `describe()`、再切前 1000 个字符，既可能把 JSON 截断成半个对象，也会删掉后面的列；而“各区域销售额是否有差异”需要按区域 `groupby`，仅看全局均值无从回答。现在缺列/量级过大时明确拒绝生成，而不是给出貌似完整的结论。真实系统应把“问题→经过校验的聚合查询→结果表”作为工具，模型只叙述结果；查询需带单位、过滤条件、时间范围、样本量和缺失处理。

## 四、分析式AI应用场景

| 场景 | 分析式AI | 生成式AI | 结合方式 |
|------|----------|----------|----------|
| 智能BI | 数据聚合、趋势分析 | 报告生成、图表描述 | 分析→生成报告 |
| 风控 | 风险评分、异常检测 | 风险报告、处置建议 | 评分→生成建议 |
| 推荐系统 | 协同过滤、内容匹配 | 推荐理由生成 | 推序→生成解释 |
| 舆情监控 | 情感分析、话题聚类 | 舆情报告、预警 | 分析→生成预警 |

## 总结

1. **概念边界**：按任务产出区分预测与生成更准确；生成模型可判别，判别模型也不只来自统计学习。
2. **评估先行**：分类看分层留出集、混淆矩阵与任务阈值；回归看单位和残差及时间/分组外推；聚类看稳定性与业务可解释性，不能只追一个全局指标。
3. **解释的边界**：置换重要性是模型在特定数据分布上的依赖程度，不是因果效应；受相关特征与采样影响，需重复实验并标注不确定性。
4. **LLM 的位置**：适合把已计算的指标转成业务语言、提出待验证假设；不适合替代统计检验、编造缺失数值或仅凭截断摘要断言事实。
5. **可落地组合**：确定性统计/规则产生可审计证据，LLM 生成说明；任何面向人的结论附数据范围、单位、时间和局限，写操作/高风险决策保留人工复核。

核对来源：[scikit-learn 置换重要性](https://scikit-learn.org/stable/modules/permutation_importance.html)、[scikit-learn Pipeline](https://scikit-learn.org/stable/modules/compose.html)、[scikit-learn 度量指标](https://scikit-learn.org/stable/modules/model_evaluation.html)。本文的分类、回归和聚类是本地小型可运行示例；LLM 报告函数依赖网络与密钥，本次未调用，示例指标已明确标为手工构造。
