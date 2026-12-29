---
title: "AI 应用开发-017 机器学习实践"
date: 2025-06-08T09:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/AI/应用开发"]
tags: ["AI", "应用开发", "大模型", "机器学习", "特征工程", "模型评估"]
---

## 概述

机器学习实践的核心不是“把模型拟合出来”，而是让训练、验证、上线看到同一份可复现的契约。本章用一个**合成数据**客户流失项目演示工作流，并修正旧文中的三类高发错误：在全量数据上拟合预处理器、用测试集挑选模型、API 加载的模型没有经过相同的训练预处理。

> **截至 2026-12 核对。** `scikit-learn` 的 `Pipeline`/`ColumnTransformer` 仍是防止训练-推理偏差的基础工具，FastAPI 仍是可用的服务框架。2026 年新增的模型/服务并不改变这些统计学边界。下面训练代码只使用本机合成数据，可在无网络、无密钥环境运行；它不是对真实运营商流失率的估计。

**系列位置：**[上一篇：AI 算法基础](/posts/tech/ai/app-dev/016-ai-algorithm/) · [下一篇：时间序列模型](/posts/tech/ai/app-dev/018-time-series-model/)

## 一、机器学习工作流

```
业务理解 → 数据获取 → 数据预处理 → 特征工程 → 模型训练 → 模型评估 → 模型部署 → 监控迭代
```

### 1.1 各阶段时间占比

| 阶段 | 占比 | 说明 |
|------|------|------|
| 数据获取与预处理 | 40% | 最耗时的阶段 |
| 特征工程 | 25% | 决定模型上限 |
| 模型训练与调优 | 20% | 算法选择与超参搜索 |
| 评估与部署 | 15% | 验证与上线 |

## 二、数据预处理

### 2.1 常见数据问题与处理

```python
import pandas as pd
import numpy as np
import logging
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler, LabelEncoder

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


class DataPreprocessor:
    def __init__(self):
        self.numeric_imputer = SimpleImputer(strategy="median")
        self.categorical_imputer = SimpleImputer(strategy="most_frequent")
        self.scaler = StandardScaler()
        self.label_encoders = {}

    def fit_transform(self, df: pd.DataFrame, target_col: str = None) -> pd.DataFrame:
        df = df.copy()

        numeric_cols = df.select_dtypes(include=[np.number]).columns.tolist()
        if target_col and target_col in numeric_cols:
            numeric_cols.remove(target_col)

        categorical_cols = df.select_dtypes(include=["object"]).columns.tolist()
        if target_col and target_col in categorical_cols:
            categorical_cols.remove(target_col)

        if numeric_cols:
            df[numeric_cols] = self.numeric_imputer.fit_transform(df[numeric_cols])
            df[numeric_cols] = self.scaler.fit_transform(df[numeric_cols])
            logger.info(f"数值列处理完成: {len(numeric_cols)} 列")

        if categorical_cols:
            df[categorical_cols] = self.categorical_imputer.fit_transform(df[categorical_cols])
            for col in categorical_cols:
                le = LabelEncoder()
                df[col] = le.fit_transform(df[col])
                self.label_encoders[col] = le
            logger.info(f"分类列处理完成: {len(categorical_cols)} 列")

        return df

    def handle_outliers(self, df: pd.DataFrame, columns: list[str], method: str = "iqr") -> pd.DataFrame:
        df = df.copy()
        for col in columns:
            if method == "iqr":
                Q1 = df[col].quantile(0.25)
                Q3 = df[col].quantile(0.75)
                IQR = Q3 - Q1
                lower = Q1 - 1.5 * IQR
                upper = Q3 + 1.5 * IQR
                df[col] = df[col].clip(lower, upper)
            elif method == "zscore":
                mean = df[col].mean()
                std = df[col].std()
                df[col] = df[col].clip(mean - 3 * std, mean + 3 * std)
        return df


if __name__ == "__main__":
    data = {
        "age": [25, 30, np.nan, 45, 50, 200, 35],
        "income": [50000, 60000, 55000, np.nan, 80000, 90000, 65000],
        "city": ["北京", "上海", "北京", np.nan, "广州", "上海", "北京"],
        "churn": [0, 1, 0, 1, 0, 0, 1]
    }
    df = pd.DataFrame(data)

    preprocessor = DataPreprocessor()
    df_processed = preprocessor.fit_transform(df, target_col="churn")
    logger.info(f"预处理完成:\n{df_processed}")
```

**这段是预处理教学，不是可上线流程。** 它没有划分数据，一旦对全表调用 `fit_transform`，中位数、标准差和类别编码就看到了测试集，属于数据泄漏。`LabelEncoder` 还会把城市编码成无序整数，让线性模型误以为“北京 < 上海 < 广州”。正确做法是把 imputer/scaler/encoder 全部放进 `Pipeline`，只在训练集 `fit`，再对验证/测试/线上请求 `transform`；类别用 `OneHotEncoder(handle_unknown="ignore")`，未知类别进入明确桶而不是悄悄变成新编号。下文训练部分使用 `Pipeline`；上面类仅保留说明常见错误，不应复制到生产。

## 三、特征工程

### 3.1 特征构建方法

| 方法 | 说明 | 示例 |
|------|------|------|
| 数值变换 | 对数、平方根 | log(income) |
| 交叉特征 | 两特征组合 | age × income |
| 时间特征 | 提取时间属性 | 月份、星期、小时 |
| 统计特征 | 聚合统计 | 用户近7天消费均值 |
| 文本特征 | TF-IDF、Embedding | 商品描述向量 |

```python
class FeatureEngineer:
    def __init__(self):
        self.feature_names = []

    def create_features(self, df: pd.DataFrame) -> pd.DataFrame:
        df = df.copy()

        if "income" in df.columns and "age" in df.columns:
            df["income_per_age"] = df["income"] / (df["age"] + 1)
            df["log_income"] = np.log1p(df["income"].abs())

        if "signup_date" in df.columns:
            df["signup_date"] = pd.to_datetime(df["signup_date"], errors="coerce")
            df["signup_month"] = df["signup_date"].dt.month
            df["signup_dow"] = df["signup_date"].dt.dayofweek
            df["days_since_signup"] = (pd.Timestamp.now() - df["signup_date"]).dt.days

        numeric_cols = df.select_dtypes(include=[np.number]).columns
        for col in numeric_cols:
            if df[col].std() > 0:
                df[f"{col}_zscore"] = (df[col] - df[col].mean()) / df[col].std()

        self.feature_names = df.columns.tolist()
        logger.info(f"特征构建完成，共 {len(self.feature_names)} 个特征")
        return df


if __name__ == "__main__":
    data = {
        "age": [25, 30, 35, 45, 50],
        "income": [50000, 60000, 55000, 70000, 80000],
        "signup_date": ["2023-01-15", "2023-06-20", "2024-03-10", "2022-11-05", "2024-01-01"],
        "churn": [0, 1, 0, 1, 0]
    }
    df = pd.DataFrame(data)

    fe = FeatureEngineer()
    df_features = fe.create_features(df)
    logger.info(f"特征数量: {len(df_features.columns)}")
```

特征工程同样要分为 `fit` 与 `transform`：`zscore` 的均值/方差只能从训练折估计，`days_since_signup` 应使用观测时点而不是运行训练脚本时的 `Timestamp.now()`，否则离线重跑结果变化并可能泄露未来。阈值裁剪、目标编码、特征选择都只能在训练折拟合。上例只是展示怎么构造列，不能把这些列直接用于评估。

## 四、模型训练与评估

### 4.1 客户流失预测项目

```python
from sklearn.model_selection import StratifiedKFold, train_test_split, cross_val_score
from sklearn.ensemble import RandomForestClassifier, GradientBoostingClassifier
from sklearn.linear_model import LogisticRegression
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.metrics import (
    accuracy_score, precision_score, recall_score, f1_score,
    roc_auc_score, classification_report, confusion_matrix
)
import pandas as pd
import numpy as np
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


def generate_churn_data(n_samples: int = 1000) -> pd.DataFrame:
    np.random.seed(42)

    data = {
        "age": np.random.randint(18, 70, n_samples),
        "income": np.random.randint(20000, 150000, n_samples),
        "tenure_months": np.random.randint(1, 60, n_samples),
        "monthly_charges": np.random.uniform(20, 200, n_samples),
        "total_charges": np.random.uniform(100, 10000, n_samples),
        "num_support_calls": np.random.randint(0, 10, n_samples),
        "has_premium": np.random.choice([0, 1], n_samples, p=[0.7, 0.3]),
        "contract_type": np.random.choice([0, 1, 2], n_samples, p=[0.5, 0.3, 0.2])
    }

    df = pd.DataFrame(data)

    churn_prob = (
        0.1
        - 0.01 * df["tenure_months"]
        + 0.002 * df["num_support_calls"]
        - 0.1 * df["has_premium"]
        - 0.05 * df["contract_type"]
        + 0.001 * df["monthly_charges"]
    )
    churn_prob = np.clip(churn_prob, 0.05, 0.95)
    df["churn"] = np.random.binomial(1, churn_prob)

    return df


def train_and_evaluate():
    df = generate_churn_data(1000)
    logger.info(f"数据集: {len(df)} 条, 流失率: {df['churn'].mean():.2%}")

    feature_cols = [col for col in df.columns if col != "churn"]
    X = df[feature_cols]
    y = df["churn"]

    X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42, stratify=y)

    models = {
        "逻辑回归": make_pipeline(StandardScaler(), LogisticRegression(max_iter=1000, random_state=42)),
        "随机森林": RandomForestClassifier(n_estimators=100, random_state=42),
        "梯度提升": GradientBoostingClassifier(n_estimators=100, random_state=42)
    }

    results = {}
    for name, model in models.items():
        model.fit(X_train, y_train)
        y_pred = model.predict(X_test)
        y_prob = model.predict_proba(X_test)[:, 1]

        cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
        cv_scores = cross_val_score(model, X_train, y_train, cv=cv, scoring="f1")
        metrics = {
            "accuracy": accuracy_score(y_test, y_pred),
            "precision": precision_score(y_test, y_pred, zero_division=0),
            "recall": recall_score(y_test, y_pred),
            "f1": f1_score(y_test, y_pred, zero_division=0),
            "auc": roc_auc_score(y_test, y_prob),
            "cv_f1_mean": cv_scores.mean(), "cv_f1_std": cv_scores.std(),
        }
        results[name] = metrics

        logger.info(f"\n{name}:")
        logger.info(f"  准确率: {metrics['accuracy']:.4f}")
        logger.info(f"  精确率: {metrics['precision']:.4f}")
        logger.info(f"  召回率: {metrics['recall']:.4f}")
        logger.info(f"  F1: {metrics['f1']:.4f}")
        logger.info(f"  AUC: {metrics['auc']:.4f}")
        logger.info(f"  5折CV F1: {cv_scores.mean():.4f} ± {cv_scores.std():.4f}")

    # 只用训练集交叉验证选模型；test 只对最终选择报告一次。
    best_model_name = max(results, key=lambda k: results[k]["cv_f1_mean"])
    logger.info("\n按训练集 CV F1 选择: %s, CV F1=%.4f", best_model_name, results[best_model_name]["cv_f1_mean"])
    logger.info("选中模型留出 test F1=%.4f（不参与选择）", results[best_model_name]["f1"])

    return models[best_model_name], feature_cols


if __name__ == "__main__":
    best_model, features = train_and_evaluate()

    importances = best_model.feature_importances_ if hasattr(best_model, "feature_importances_") else None
    if importances is not None:
        for feat, imp in sorted(zip(features, importances), key=lambda x: x[1], reverse=True):
            logger.info(f"  {feat}: {imp:.4f}")
```

原代码用 `test` 的 F1 选“最佳模型”，测试集参与了选择，分数会乐观偏置；现在只用训练集 5 折 CV 选，测试集只报告最终模型。`f1` 默认针对正类、阈值 0.5 只是默认，不是业务最优；要按漏报/误报成本选阈值，必要时报告 PR-AUC、校准与置信区间。标签由公式合成，只能验证流程能学，不代表真实客户流失规律。

## 五、超参数调优

```python
from sklearn.model_selection import GridSearchCV


def hyperparameter_tuning(X_train, y_train):
    param_grid = {
        "n_estimators": [50, 100, 200],
        "max_depth": [3, 5, 7],
        "learning_rate": [0.01, 0.1, 0.2],
        "min_samples_split": [2, 5, 10]
    }

    model = GradientBoostingClassifier(random_state=42)

    grid_search = GridSearchCV(
        model, param_grid, cv=5, scoring="f1", n_jobs=-1, verbose=0
    )
    grid_search.fit(X_train, y_train)

    logger.info(f"最佳参数: {grid_search.best_params_}")
    logger.info(f"最佳F1: {grid_search.best_score_:.4f}")

    return grid_search.best_estimator_
```

## 六、模型部署

### 6.1 模型持久化

```python
from pathlib import Path
import joblib


def save_model(pipeline, path: str = "model/pipeline.joblib") -> None:
    """训练得到的整条 Pipeline（预处理+分类器）作为一个版本保存。"""
    Path(path).parent.mkdir(parents=True, exist_ok=True)
    # 只加载自己生成且受信任的 joblib；不要反序列化用户上传的文件。
    joblib.dump(pipeline, path)
    logger.info("模型已保存: %s", path)


def load_model(path: str = "model/pipeline.joblib"):
    return joblib.load(path)


def predict_single(pipeline, features: dict) -> dict:
    frame = pd.DataFrame([features])  # 列名、顺序必须与训练一致
    prediction = pipeline.predict(frame)[0]
    probability = pipeline.predict_proba(frame)[0][1]

    return {
        "churn_prediction": int(prediction),
        "churn_probability": float(probability),
        "risk_band": "high" if probability > 0.7 else "medium" if probability > 0.3 else "low"
    }
```

删除单独保存 `preprocessor` 的两件套：训练与线上必须使用同一 `Pipeline`，否则很容易训练用变换后特征、推理却传原始列。旧代码加载 `preprocessor` 后也从未调用，且阈值“高/中/低”没有业务依据。`joblib/pickle` 可执行任意代码，模型文件要校验来源/哈希并限制读取权限。

### 6.2 FastAPI部署

```python
import os
from fastapi import FastAPI
from pydantic import BaseModel, Field

# 启动时加载自己训练并发布的 Pipeline；模型文件缺失就拒绝启动。
pipeline = load_model(os.environ.get("MODEL_PATH", "model/pipeline.joblib"))
app = FastAPI(title="客户流失预测API")


class CustomerFeatures(BaseModel):
    age: int = Field(ge=18, le=120)
    income: float = Field(ge=0)
    tenure_months: int = Field(ge=0)
    monthly_charges: float = Field(ge=0)
    total_charges: float = Field(ge=0)
    num_support_calls: int = Field(ge=0)
    has_premium: int = Field(ge=0, le=1)
    contract_type: int = Field(ge=0, le=2)


@app.post("/predict")
def predict(customer: CustomerFeatures):
    return predict_single(pipeline, customer.model_dump())


@app.get("/health")
def health():
    return {"status": "alive"}
```

训练完成后需在持久化前执行 `save_model(best_model)`，再启动例如 `uvicorn app:app --host 127.0.0.1 --port 8000`；本篇未启动该服务。`/health` 只是进程存活，生产还要检查模型加载、特征版本与依赖就绪。上线后记录输入分布、缺失率、分数分布、人工复核结果和真实标签回流；性能监控应覆盖漂移与业务成本，发现异常按版本回滚，而不是自动在线更新模型。

## 七、机器学习最佳实践

| 实践 | 说明 |
|------|------|
| 数据先行 | 先确保数据质量，再考虑模型选择 |
| 简单起步 | 从简单模型开始，逐步增加复杂度 |
| 交叉验证 | 始终使用交叉验证评估模型 |
| 特征重要 | 特征工程比模型选择更重要 |
| 防止泄漏 | 确保训练数据不含未来信息 |
| 监控漂移 | 上线后持续监控数据分布和模型性能 |

## 总结

1. **工作流**：业务问题→可复现数据→分组/时间切分→训练-only 拟合预处理→交叉验证→独立测试→部署→漂移监控。
2. **防泄漏**：fit 只接触训练折；缺失填充、缩放、类别编码、特征选择、目标编码都放进可保存的 Pipeline。近重复、同用户和时间未来信息也要切分时处理。
3. **评估选择**：CV 选模型和超参，测试集只做最终估计；准确率不够时看 F1/召回/PR-AUC、混淆矩阵、校准与成本。真实数据需要置信区间与容错评估，合成数据结果不外推。
4. **特征工程**：领域知识决定可用信号；重要性和因果不同，时间派生特征必须可由推理时已知信息重算。
5. **部署与监控**：保存整条 Pipeline，输入做类型/范围校验，保留模型/数据版本，监控延迟、错误率、分数漂移、标签漂移和再训练触发条件。

核对来源：[scikit-learn Pipeline 与复合估计器](https://scikit-learn.org/stable/modules/compose.html)、[交叉验证与模型选择](https://scikit-learn.org/stable/modules/cross_validation.html)、[概率校准](https://scikit-learn.org/stable/modules/calibration.html)、[FastAPI 请求体](https://fastapi.tiangolo.com/tutorial/body/)。本地验证范围：合成数据生成、训练/选择/序列化与推理函数；未调用真实用户数据或外部模型服务。
