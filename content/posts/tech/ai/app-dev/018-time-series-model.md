---
title: "AI 应用开发-018 时间序列模型"
date: 2025-06-09T09:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/AI/应用开发"]
tags: ["AI", "应用开发", "大模型", "时间序列", "预测", "Transformer"]
---

## 概述

时间序列的观测按时间有序，训练与预测之间隔着未来，不能随机打乱。销售预测、容量规划、库存补货和设备指标各有不同损失函数：点预测的 MAE/RMSE、概率预测的分位数/区间覆盖率、业务决策的缺货或加班成本。本章以可复现的合成序列演示 ARIMA、Prophet、LSTM、Transformer 与 LLM 解读，并明确测试边界。

> **截至 2026-12 核对。** 经典统计与深度模型仍各有位置，但“时间序列基础模型”可零样本或少样本预测，已值得作为基线补充。Amazon [Chronos 仓库](https://github.com/amazon-science/chronos-forecasting)记录 Chronos-2 于 2025-10 发布，称支持单变量/多变量与协变量；Google [TimesFM 仓库](https://github.com/google-research/timesfm)记录 2.5 版本为 200M 参数、支持最长 16k 上下文与可选连续分位数头；Salesforce [Uni2TS/Moirai](https://github.com/SalesforceAIResearch/uni2ts)于 2025-08 发布 Moirai-2.0-R-small。Meta [Prophet 仓库](https://github.com/facebook/prophet)说明截至 2026 更新，1.4.0 后进入维护模式，只做缺陷/依赖等维护。模型性能必须在自己的预测原点、频率和业务损失上验证，不能凭“基础模型/Transformer”直接选型。
>
> 本篇占位预测、统计检验可离线计算；LLM 解释函数需要密钥，本次未调用。原文的 LSTM 示例只展示 API 用法，不构成“优于统计基线”的证据。

**系列位置：**[上一篇：机器学习实践](/posts/tech/ai/app-dev/017-machine-learning/) · 本系列共 18 篇

## 一、时间序列基础

### 1.1 时间序列的组成

```
时间序列 = 趋势(Trend) + 季节性(Seasonality) + 残差(Residual)
```

```python
import numpy as np
import pandas as pd
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


def generate_time_series(n_days: int = 365 * 3, seed: int = 42) -> pd.DataFrame:
    np.random.seed(seed)
    dates = pd.date_range(start="2022-01-01", periods=n_days, freq="D")

    trend = np.linspace(100, 200, n_days)
    seasonality = 20 * np.sin(2 * np.pi * np.arange(n_days) / 365)
    weekly = 5 * np.sin(2 * np.pi * np.arange(n_days) / 7)
    noise = np.random.normal(0, 8, n_days)

    values = trend + seasonality + weekly + noise

    df = pd.DataFrame({
        "date": dates,
        "value": values,
        "trend": trend,
        "seasonality": seasonality + weekly,
        "residual": noise
    })
    df.set_index("date", inplace=True)
    logger.info(f"生成时间序列: {len(df)} 天, 起始{df.index[0]}, 结束{df.index[-1]}")
    return df


if __name__ == "__main__":
    df = generate_time_series()
    logger.info(f"\n{df.describe()}")
```

### 1.2 时间序列特征

| 特征 | 说明 | 检测方法 |
|------|------|----------|
| 平稳性 | 统计特性不随时间变化 | ADF检验 |
| 自相关 | 当前值与历史值的相关性 | ACF/PACF图 |
| 趋势 | 长期上升或下降 | 移动平均 |
| 季节性 | 周期性波动 | STL分解 |

```python
from statsmodels.tsa.stattools import adfuller


def check_stationarity(series: pd.Series) -> dict:
    result = adfuller(series.dropna())
    return {
        "adf_statistic": result[0],
        "p_value": result[1],
        "is_stationary": result[1] < 0.05,
        "critical_values": result[4]
    }


if __name__ == "__main__":
    df = generate_time_series()
    stationarity = check_stationarity(df["value"])
    logger.info(f"平稳性检验: ADF={stationarity['adf_statistic']:.4f}, p={stationarity['p_value']:.4f}")
    logger.info(f"是否平稳: {'是' if stationarity['is_stationary'] else '否'}")
```

## 二、经典统计模型

### 2.1 ARIMA

ARIMA（AutoRegressive Integrated Moving Average）是时间序列预测的经典方法。

```python
from statsmodels.tsa.arima.model import ARIMA
from statsmodels.tsa.statespace.sarimax import SARIMAX
import numpy as np
import pandas as pd
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


class ARIMAForecaster:
    def __init__(self, order: tuple = (1, 1, 1), seasonal_order: tuple = None):
        self.order = order
        self.seasonal_order = seasonal_order
        self.model = None
        self.fitted_model = None

    def fit(self, series: pd.Series):
        if self.seasonal_order:
            self.model = SARIMAX(
                series,
                order=self.order,
                seasonal_order=self.seasonal_order
            )
        else:
            self.model = ARIMA(series, order=self.order)

        self.fitted_model = self.model.fit()
        logger.info(f"ARIMA模型拟合完成: order={self.order}, AIC={self.fitted_model.aic:.2f}")
        return self

    def predict(self, steps: int = 30) -> pd.Series:
        if not self.fitted_model:
            raise ValueError("模型未训练")
        forecast = self.fitted_model.forecast(steps=steps)
        return forecast

    def predict_with_confidence(self, steps: int = 30, alpha: float = 0.05) -> dict:
        forecast = self.fitted_model.get_forecast(steps=steps)
        pred = forecast.predicted_mean
        conf_int = forecast.conf_int(alpha=alpha)
        return {
            "forecast": pred,
            "lower": conf_int.iloc[:, 0],
            "upper": conf_int.iloc[:, 1]
        }


if __name__ == "__main__":
    df = generate_time_series(n_days=365 * 3)
    train = df["value"].iloc[:-30]
    test = df["value"].iloc[-30:]

    forecaster = ARIMAForecaster(order=(2, 1, 2), seasonal_order=(1, 1, 1, 7))
    forecaster.fit(train)

    result = forecaster.predict_with_confidence(steps=30)

    from sklearn.metrics import mean_absolute_error, mean_squared_error
    pred = np.asarray(result["forecast"], dtype=float)
    actual = np.asarray(test, dtype=float)
    mae = mean_absolute_error(actual, pred)
    rmse = np.sqrt(mean_squared_error(actual, pred))
    # 合成销售额远大于 0；真实序列接近 0 时 MAPE 会爆炸，这里用对称 MAPE。
    smape = np.mean(2 * np.abs(actual - pred) / np.maximum(np.abs(actual) + np.abs(pred), 1e-8)) * 100

    logger.info("MAE: %.4f, RMSE: %.4f, sMAPE: %.2f%%", mae, rmse, smape)
```

这里的 30 天是最后一段留出测试；模型阶数、是否差分和季节项不能靠看这 30 天反复调到最好。ADF 的 p≥0.05 只是“未拒绝对单位根的零假设”，不等于证明非平稳，也不直接告诉你差分阶数；还要看 ACF/PACF、差分后诊断与样本外滚动回测。原代码关闭平稳性/可逆性约束会让优化器可能选择数值不稳定参数，默认应保留约束。实际比较至少包含 seasonal naive、简单移动平均等基线，并报告与基线差值、预测区间覆盖率；不同量纲时可用 MASE，`.get_forecast().conf_int(alpha=.05)` 是模型条件区间，不是保证 95% 覆盖。

### 2.2 Prophet

Prophet是Meta开源的可加性趋势/季节模型，可估计趋势变化点与已知节假日效应。它适合有清楚季节结构、缺失较多或趋势转折的业务序列，不是通用最优预测器；截至 2026 的仓库说明其已进入维护模式。

```python
from prophet import Prophet
import pandas as pd
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


class ProphetForecaster:
    def __init__(self, yearly_seasonality: bool = True, weekly_seasonality: bool = True):
        self.model = Prophet(
            yearly_seasonality=yearly_seasonality,
            weekly_seasonality=weekly_seasonality,
            daily_seasonality=False,
            changepoint_prior_scale=0.05
        )

    def fit(self, df: pd.DataFrame, date_col: str = "ds", value_col: str = "y"):
        prophet_df = pd.DataFrame({
            "ds": df[date_col] if date_col in df.columns else df.index,
            "y": df[value_col]
        })
        self.model.fit(prophet_df)
        logger.info("Prophet模型拟合完成")
        return self

    def predict(self, periods: int = 30, freq: str = "D") -> pd.DataFrame:
        future = self.model.make_future_dataframe(periods=periods, freq=freq)
        forecast = self.model.predict(future)
        return forecast[["ds", "yhat", "yhat_lower", "yhat_upper"]].tail(periods)


if __name__ == "__main__":
    df = generate_time_series()
    prophet_df = df.reset_index()[["date", "value"]].rename(columns={"date": "ds", "value": "y"})

    train_df = prophet_df.iloc[:-30]

    forecaster = ProphetForecaster()
    forecaster.fit(train_df)

    forecast = forecaster.predict(periods=30)
    logger.info(f"\n{forecast.head()}")
```

## 三、深度学习时间序列模型

### 3.1 LSTM

LSTM（Long Short-Term Memory）擅长捕获时间序列的长期依赖关系。

```python
import numpy as np
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


def create_sequences(data: np.ndarray, seq_length: int = 30) -> tuple:
    X, y = [], []
    for i in range(len(data) - seq_length):
        X.append(data[i:i + seq_length])
        y.append(data[i + seq_length])
    return np.array(X), np.array(y)


class LSTMForecaster:
    def __init__(self, seq_length: int = 30, hidden_size: int = 64, num_layers: int = 2):
        self.seq_length = seq_length
        self.hidden_size = hidden_size
        self.num_layers = num_layers
        self.model = None
        self.scaler_mean = 0
        self.scaler_std = 1

    def fit(self, series: np.ndarray, epochs: int = 50, batch_size: int = 32, lr: float = 0.001):
        try:
            import torch
            import torch.nn as nn
        except ImportError:
            logger.error("PyTorch未安装，请运行: pip install torch")
            return self

        self.scaler_mean = series.mean()
        self.scaler_std = series.std()
        if len(series) <= self.seq_length or not np.isfinite(self.scaler_std) or self.scaler_std < 1e-8:
            raise ValueError("序列必须长于窗口且标准差非零")
        if len(series) <= self.seq_length or not np.isfinite(self.scaler_std) or self.scaler_std < 1e-8:
            raise ValueError("序列必须长于窗口且标准差非零")
        normalized = (series - self.scaler_mean) / self.scaler_std

        X, y = create_sequences(normalized, self.seq_length)

        X_tensor = torch.FloatTensor(X).unsqueeze(-1)
        y_tensor = torch.FloatTensor(y).unsqueeze(-1)

        class LSTMModel(nn.Module):
            def __init__(self, input_size, hidden_size, num_layers, output_size):
                super().__init__()
                self.lstm = nn.LSTM(input_size, hidden_size, num_layers, batch_first=True, dropout=0.2)
                self.fc = nn.Linear(hidden_size, output_size)

            def forward(self, x):
                out, _ = self.lstm(x)
                out = self.fc(out[:, -1, :])
                return out

        self.model = LSTMModel(1, self.hidden_size, self.num_layers, 1)
        criterion = nn.MSELoss()
        optimizer = torch.optim.Adam(self.model.parameters(), lr=lr)

        for epoch in range(epochs):
            self.model.train()
            perm = torch.randperm(len(X_tensor))
            total_loss = 0

            for i in range(0, len(X_tensor), batch_size):
                idx = perm[i:i + batch_size]
                batch_X = X_tensor[idx]
                batch_y = y_tensor[idx]

                optimizer.zero_grad()
                output = self.model(batch_X)
                loss = criterion(output, batch_y)
                loss.backward()
                optimizer.step()
                total_loss += loss.item()

            if (epoch + 1) % 10 == 0:
                avg_loss = total_loss / (len(X_tensor) // batch_size + 1)
                logger.info(f"Epoch {epoch + 1}/{epochs}, Loss: {avg_loss:.6f}")

        return self

    def predict(self, series: np.ndarray, steps: int = 30) -> np.ndarray:
        try:
            import torch
        except ImportError:
            raise RuntimeError("预测需要 PyTorch") from None

        if self.model is None:
            raise RuntimeError("模型未训练：fit 在缺少 PyTorch 时不会生成可用模型")
        if steps < 1 or len(series) < self.seq_length:
            raise ValueError("steps 必须为正，且历史长度不少于窗口")
        self.model.eval()
        normalized = (series - self.scaler_mean) / self.scaler_std

        current_seq = normalized[-self.seq_length:].reshape(1, self.seq_length, 1)
        predictions = []

        with torch.no_grad():
            for _ in range(steps):
                x = torch.FloatTensor(current_seq)
                pred = self.model(x).item()
                predictions.append(pred)
                current_seq = np.roll(current_seq, -1, axis=1)
                current_seq[0, -1, 0] = pred

        predictions = np.array(predictions) * self.scaler_std + self.scaler_mean
        return predictions


if __name__ == "__main__":
    df = generate_time_series()
    values = df["value"].values

    train_data = values[:-30]
    test_data = values[-30:]

    forecaster = LSTMForecaster(seq_length=30, hidden_size=64, num_layers=2)
    forecaster.fit(train_data, epochs=50)

    predictions = forecaster.predict(train_data, steps=30)

    mae = np.mean(np.abs(test_data - predictions))
    logger.info(f"LSTM MAE: {mae:.4f}")
```

### 3.2 Transformer时间序列

Transformer的自注意力机制天然适合时间序列的长距离依赖建模。

```python
class TransformerForecaster:
    def __init__(self, seq_length: int = 30, d_model: int = 64, nhead: int = 4, num_layers: int = 2):
        self.seq_length = seq_length
        self.d_model = d_model
        self.nhead = nhead
        self.num_layers = num_layers
        self.model = None
        self.scaler_mean = 0
        self.scaler_std = 1

    def fit(self, series: np.ndarray, epochs: int = 50, batch_size: int = 32, lr: float = 0.001):
        try:
            import torch
            import torch.nn as nn
        except ImportError:
            logger.error("PyTorch未安装")
            return self

        self.scaler_mean = series.mean()
        self.scaler_std = series.std()
        normalized = (series - self.scaler_mean) / self.scaler_std

        X, y = create_sequences(normalized, self.seq_length)
        X_tensor = torch.FloatTensor(X).unsqueeze(-1)
        y_tensor = torch.FloatTensor(y).unsqueeze(-1)

        class TimeSeriesTransformer(nn.Module):
            def __init__(self, input_size, d_model, nhead, num_layers, output_size):
                super().__init__()
                self.embedding = nn.Linear(input_size, d_model)
                self.pos_encoding = nn.Parameter(torch.randn(1, 1000, d_model) * 0.01)
                encoder_layer = nn.TransformerEncoderLayer(
                    d_model=d_model, nhead=nhead, dim_feedforward=d_model * 4, dropout=0.1, batch_first=True
                )
                self.transformer = nn.TransformerEncoder(encoder_layer, num_layers=num_layers)
                self.fc = nn.Linear(d_model, output_size)

            def forward(self, x):
                x = self.embedding(x)
                x = x + self.pos_encoding[:, :x.size(1), :]
                x = self.transformer(x)
                x = self.fc(x[:, -1, :])
                return x

        self.model = TimeSeriesTransformer(1, self.d_model, self.nhead, self.num_layers, 1)
        criterion = nn.MSELoss()
        optimizer = torch.optim.AdamW(self.model.parameters(), lr=lr)

        for epoch in range(epochs):
            self.model.train()
            perm = torch.randperm(len(X_tensor))
            total_loss = 0

            for i in range(0, len(X_tensor), batch_size):
                idx = perm[i:i + batch_size]
                batch_X = X_tensor[idx]
                batch_y = y_tensor[idx]

                optimizer.zero_grad()
                output = self.model(batch_X)
                loss = criterion(output, batch_y)
                loss.backward()
                torch.nn.utils.clip_grad_norm_(self.model.parameters(), 1.0)
                optimizer.step()
                total_loss += loss.item()

            if (epoch + 1) % 10 == 0:
                logger.info(f"Epoch {epoch + 1}/{epochs}, Loss: {total_loss / len(X_tensor):.6f}")

        return self

    def predict(self, series: np.ndarray, steps: int = 30) -> np.ndarray:
        try:
            import torch
        except ImportError:
            raise RuntimeError("预测需要 PyTorch") from None

        if self.model is None:
            raise RuntimeError("模型未训练：fit 在缺少 PyTorch 时不会生成可用模型")
        if steps < 1 or len(series) < self.seq_length:
            raise ValueError("steps 必须为正，且历史长度不少于窗口")
        self.model.eval()
        normalized = (series - self.scaler_mean) / self.scaler_std

        current_seq = normalized[-self.seq_length:].reshape(1, self.seq_length, 1)
        predictions = []

        with torch.no_grad():
            for _ in range(steps):
                x = torch.FloatTensor(current_seq)
                pred = self.model(x).item()
                predictions.append(pred)
                current_seq = np.roll(current_seq, -1, axis=1)
                current_seq[0, -1, 0] = pred

        return np.array(predictions) * self.scaler_std + self.scaler_mean
```

## 四、LLM赋能时间序列

### 4.1 用LLM解读时间序列

```python
import dashscope
import json
import logging
import os

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

dashscope.api_key = os.environ["DASHSCOPE_API_KEY"]


class LLMTimeSeriesAnalyzer:
    def __init__(self):
        self.model = "qwen-turbo"

    def analyze(self, series_stats: dict, forecast_result: dict = None) -> str:
        prompt = f"""请仅根据下面给出的统计量，用业务语言说明能确认的事实与不能确认的部分：

统计信息：{json.dumps(series_stats, ensure_ascii=False, default=str)}
预测结果：{json.dumps(forecast_result, ensure_ascii=False, default=str) if forecast_result else '无'}

        不得声称看过原始序列；没有趋势检验/季节分解/异常检测输出时，不得断言存在趋势、季节性、异常点或原因。
        预测结果为空就说明未提供预测；有预测时说明是模型输出、条件于历史，不是保证。业务建议标为待验证假设。"""

        response = dashscope.Generation.call(
            model=self.model,
            messages=[{"role": "user", "content": prompt}],
            result_format="message"
        )
        if response.status_code == 200:
            return response.output.choices[0].message.content
        return "分析报告生成失败"

    def detect_anomalies_description(self, anomalies: list[dict]) -> str:
        prompt = f"""以下是时间序列中检测到的异常点：

{json.dumps(anomalies, ensure_ascii=False, default=str)}

请分析这些异常点可能的原因，并给出排查建议。"""

        response = dashscope.Generation.call(
            model=self.model,
            messages=[{"role": "user", "content": prompt}],
            result_format="message"
        )
        if response.status_code == 200:
            return response.output.choices[0].message.content
        return "异常分析失败"


if __name__ == "__main__":
    df = generate_time_series()

    stats = {
        "mean": float(df["value"].mean()),
        "std": float(df["value"].std()),
        "min": float(df["value"].min()),
        "max": float(df["value"].max()),
        "source": "synthetic",
        "known_generation": "线性趋势 + 7 日与 365 日正弦 + 高斯噪声",
        "forecast_result": None,
    }

    analyzer = LLMTimeSeriesAnalyzer()
    report = analyzer.analyze(stats)
    print(report)
```

主程序中的趋势、季节性来自已知生成过程标签，不是 LLM 从数值发现的；旧代码一边只给五个汇总值，一边要求模型分析异常和季节性，只能靠猜。真实流程应先计算 ADF/KPSS、STL 或 ACF、残差异常点及对应的观测时间，再把确定性结果连同预测区间和回测误差交给模型解释。LLM 数字母语能力不等于数值预测能力；若让它直接猜未来，应只做研究实验并用与统计/深度模型相同的滚动基线评估。

### 4.2 正确的滚动验证与当前模型边界

```python
from sklearn.model_selection import TimeSeriesSplit
import numpy as np

# 仅示意切分：每个训练折都严格早于验证折，不能 shuffle。
# 若直接预测 t+h，训练末端与验证起点之间留 gap=h，避免标签重叠泄漏。
values = generate_time_series()["value"].to_numpy()
splitter = TimeSeriesSplit(n_splits=5, gap=30, test_size=30)
for fold, (train_idx, valid_idx) in enumerate(splitter.split(values)):
    # 在 train_idx 上拟合 scaler/模型，只在 valid_idx 上预测并记录误差。
    print(fold, values[train_idx].min(), values[train_idx].max(),
          "→", values[valid_idx].min(), values[valid_idx].max())
```

上面的 `gap` 单位是样本步长；只有需要跨边界重叠的标签/特征时按预测跨度留间隔，不能把日历日的 gap 直接套到小时数据。比较模型时固定相同预测原点和预测跨度，报告按原点的误差分布及多步误差如何随 h 增长。LSTM/Transformer 示例先标准化训练段，再逐步喂入预测值，误差会递归累积；单次随机窗口损失不能代表长程表现。当前更值得纳入候选的是专用时序基础模型：Chronos-2 支持零样本单变量/多变量/协变量，TimesFM 2.5 支持长上下文与分位数，Moirai 2.0 提供多变量统一预训练路线；它们仍要做本地微调/零样本基线对照，不能把论文基准直接当成你的库存或服务器负载结论。

## 五、模型对比与选型

| 模型 | 适用场景 | 优势 | 劣势 |
|------|----------|------|------|
| ARIMA | 短期预测、单变量 | 可解释性强 | 需要平稳性 |
| SARIMAX | 季节性数据 | 自动处理季节性 | 参数选择复杂 |
| Prophet | 业务预测 | 自动化程度高 | 精度一般 |
| LSTM | 长期依赖 | 捕获复杂模式 | 需要大量数据 |
| Transformer | 多变量、长序列 | 全局注意力 | 计算成本高 |
| LLM 辅助解读 | 把已计算统计量转成业务语言 | 灵活 | 没有从原始数值自动获得统计证据；不能替代预测/检验 |
| 基础模型零样本 | 多序列冷启动、协变量预测 | 少训练、可快速建基线 | 需检查预训练领域偏差、版权/许可、推理成本和概率校准 |

## 六、时间序列最佳实践

| 实践 | 说明 |
|------|------|
| 数据探索先行 | 先画图观察趋势和季节性，再选模型 |
| 基线模型 | 始终用简单模型（如移动平均）作为基线 |
| 交叉验证 | 使用时间序列专用的滚动交叉验证 |
| 多模型融合 | 结合统计模型和深度学习模型的优势 |
| 异常检测 | 先区分录入错误、一次性事件与真实突变；不能默认删除或裁剪，用鲁棒损失/事件指示并回测 |
| 持续监控 | 同时监控输入缺失、分布漂移、各预测原点误差、区间覆盖率、业务成本；缺真实结果时也要监控可用数据 |
| 概率与决策 | 预测均值不等于最优补货/排班；按非对称损失优化分位数，并用回测覆盖率校准 |

## 总结

1. **问题定义**：先明确预测原点、horizon、更新频率、允许使用的未来已知协变量和业务损失；画图、检查缺失/时区/重复时间戳与结构性断点。
2. **基线**：naive、seasonal naive、移动平均/线性回归通常很强；报告相同滚动协议下的 MAE/RMSE、sMAPE/MASE，避免近零 MAPE。
3. **统计模型**：ARIMA/SARIMAX 适合可解释的中短期、线性/季节结构；差分、季节阶数和稳定性需诊断；Prophet 可加性模型适合趋势转折/节假日但已进入维护模式，不默认最准。
4. **深度模型**：LSTM/Transformer 需足够数据、验证早停和确定性种子；递归多步会累积误差，直接多步/概率头需对应训练与评估。小型合成样例不证明其优于基线。
5. **LLM 与基础模型**：LLM 用于解释已检验的统计事实或辅助交互，不凭空看表格就给预测；Chronos-2、TimesFM 2.5、Moirai 2.0 可做零样本/少样本基线，仍以本地时间回测决定是否上线。

核对来源：[Chronos-2](https://github.com/amazon-science/chronos-forecasting)、[TimesFM 2.5](https://github.com/google-research/timesfm)、[Uni2TS / Moirai](https://github.com/SalesforceAIResearch/uni2ts)、[Prophet 维护说明](https://github.com/facebook/prophet)、[statsmodels SARIMAX](https://www.statsmodels.org/stable/generated/statsmodels.tsa.statespace.sarimax.SARIMAX.html)、[scikit-learn TimeSeriesSplit](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.TimeSeriesSplit.html)。本地可验证部分包括合成数据、ADF、ARIMA/SARIMAX、Prophet 若已安装、时间切分与失败输入；本环境未安装 statsmodels/prophet，env 未执行远程 LLM 调用，依赖改动未做安装。
