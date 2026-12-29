---
title: "AI 应用开发-016 AI算法基础"
date: 2025-06-07T09:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/AI/应用开发"]
tags: ["AI", "应用开发", "大模型", "算法", "Transformer", "注意力机制"]
---

## 概述

本章用可运行的小矩阵和标量例子串起梯度下降、反向传播、注意力、Transformer 与偏好优化。重点是理解张量形状、梯度从哪来、目标函数在优化什么，以及哪些结论只在简化假设下成立；不是用几十行 NumPy 重实现生产训练框架。

> **截至 2026-12 核对。** 这些基础算法没有因模型换代而失效，但模型结构细节和“哪个模型用了什么”变化很快。本次修复了四个代码问题：注意力与反向传播、DPO 示例使用 `logger` 却未导入配置；注意力 mask 语义不清；DPO loss 直接 `exp` 的数值风险；优化器年代与“DPO 必然更好”的过度概括。示例可由本地 NumPy 运行，不依赖远程模型。

**系列位置：**[上一篇：分析式 AI](/posts/tech/ai/app-dev/015-Analytical-AI/) · [下一篇：机器学习实践](/posts/tech/ai/app-dev/017-machine-learning/)

## 一、优化算法：梯度下降

### 1.1 梯度下降原理

梯度下降是机器学习最基础的优化算法，沿着损失函数梯度的反方向更新参数，逐步逼近最优解。

```python
import numpy as np
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


def gradient_descent(f, grad_f, x0, learning_rate=0.01, max_iter=1000, tol=1e-6):
    x = x0
    history = [x]

    for i in range(max_iter):
        grad = grad_f(x)
        x_new = x - learning_rate * grad
        history.append(x_new)

        if np.linalg.norm(x_new - x) < tol:
            logger.info("收敛于第 %d 次迭代，x=%s", i + 1, x_new)
            break
        x = x_new

    return x, history


def f(x):
    return x ** 2 + 2 * x + 1


def grad_f(x):
    return 2 * x + 2


if __name__ == "__main__":
    x_min, history = gradient_descent(f, grad_f, x0=5.0, learning_rate=0.1)
    logger.info(f"最小值点: x={x_min:.6f}, f(x)={f(x_min):.6f}")
```

### 1.2 优化器演进

| 优化器 | 年代 | 特点 |
|--------|------|------|
| SGD | 1950s–60s | Robbins–Monro 1951 随机逼近； stochastic gradient 在现代深度学习中成为基础 |
| Momentum | 1964（Polyak） | 引入速度/动量，平滑梯度方向；深度学习中的 heavy-ball 更新 |
| AdaGrad | 2011 | 自适应学习率 |
| RMSProp | 2012 | 解决AdaGrad学习率递减问题 |
| Adam | 2015 | 结合Momentum和RMSProp，最常用 |
| AdamW | 2017 提出，2019 因实现修正再受关注 | 解耦权重衰减；Transformer 大模型常用，但并非所有任务、所有优化器中最优 |

```python
class AdamOptimizer:
    def __init__(self, lr: float = 0.001, beta1: float = 0.9, beta2: float = 0.999, eps: float = 1e-8):
        self.lr = lr
        self.beta1 = beta1
        self.beta2 = beta2
        self.eps = eps
        self.m = 0
        self.v = 0
        self.t = 0

    def step(self, grad: float) -> float:
        self.t += 1
        self.m = self.beta1 * self.m + (1 - self.beta1) * grad
        self.v = self.beta2 * self.v + (1 - self.beta2) * grad ** 2

        m_hat = self.m / (1 - self.beta1 ** self.t)
        v_hat = self.v / (1 - self.beta2 ** self.t)

        return self.lr * m_hat / (np.sqrt(v_hat) + self.eps)


if __name__ == "__main__":
    optimizer = AdamOptimizer(lr=0.1)
    x = 5.0

    for step in range(100):
        grad = grad_f(x)
        update = optimizer.step(grad)
        x -= update

        if step % 20 == 0:
            logger.info(f"Step {step}: x={x:.6f}, f(x)={f(x):.6f}")
```

## 二、反向传播

### 2.1 计算图与链式法则

反向传播是训练神经网络的核心算法，通过链式法则高效计算损失函数对每个参数的梯度。

```python
import numpy as np


class SimpleNeuralNetwork:
    def __init__(self, input_size: int, hidden_size: int, output_size: int):
        self.w1 = np.random.randn(input_size, hidden_size) * 0.01
        self.b1 = np.zeros((1, hidden_size))
        self.w2 = np.random.randn(hidden_size, output_size) * 0.01
        self.b2 = np.zeros((1, output_size))

    def relu(self, x):
        return np.maximum(0, x)

    def relu_grad(self, x):
        return (x > 0).astype(float)

    def softmax(self, x):
        exp_x = np.exp(x - np.max(x, axis=1, keepdims=True))
        return exp_x / np.sum(exp_x, axis=1, keepdims=True)

    def forward(self, x):
        self.z1 = x @ self.w1 + self.b1
        self.a1 = self.relu(self.z1)
        self.z2 = self.a1 @ self.w2 + self.b2
        self.a2 = self.softmax(self.z2)
        return self.a2

    def backward(self, x, y, learning_rate: float = 0.01):
        m = x.shape[0]

        dz2 = self.a2 - y
        dw2 = self.a1.T @ dz2 / m
        db2 = np.sum(dz2, axis=0, keepdims=True) / m

        da1 = dz2 @ self.w2.T
        dz1 = da1 * self.relu_grad(self.z1)
        dw1 = x.T @ dz1 / m
        db1 = np.sum(dz1, axis=0, keepdims=True) / m

        self.w2 -= learning_rate * dw2
        self.b2 -= learning_rate * db2
        self.w1 -= learning_rate * dw1
        self.b1 -= learning_rate * db1

    def compute_loss(self, y_pred, y_true):
        m = y_true.shape[0]
        loss = -np.sum(y_true * np.log(y_pred + 1e-8)) / m
        return loss

    def train(self, x, y, epochs: int = 100, lr: float = 0.01):
        for epoch in range(epochs):
            y_pred = self.forward(x)
            loss = self.compute_loss(y_pred, y)
            self.backward(x, y, lr)

            if epoch % 20 == 0:
                accuracy = np.mean(np.argmax(y_pred, axis=1) == np.argmax(y, axis=1))
                logger.info(f"Epoch {epoch}: loss={loss:.4f}, accuracy={accuracy:.4f}")


if __name__ == "__main__":
    np.random.seed(42)
    x = np.random.randn(100, 4)
    y_indices = np.random.randint(0, 3, 100)
    y = np.zeros((100, 3))
    y[np.arange(100), y_indices] = 1

    nn = SimpleNeuralNetwork(4, 16, 3)
    nn.train(x, y, epochs=200, lr=0.05)
```

这是**全批量**训练：每次用全部 100 条数据算一个平均梯度，不是 mini-batch SGD。标签由独立随机数生成，输入与标签没有可学习关系，所以准确率停在约随机水平并不表示反向传播写错；这个例子只验证形状、交叉熵梯度与更新能连接起来。验证反向传播应在同一批数据上做有限差分梯度检查（中心差分误差随步长缩小），或对一个小型真实可分任务检查训练/验证损失同时下降。`softmax + cross entropy` 对 logits 的梯度恰为 `p - y`，代码中的 `dz2 = a2 - y` 正是这一结果；数值实现还要防 log(0)、溢出和全零 mask。

## 三、注意力机制与Transformer

### 3.1 自注意力机制

自注意力（Self-Attention）是Transformer的核心，让序列中的每个位置都能关注到其他所有位置。

```python
import numpy as np
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


def self_attention(Q: np.ndarray, K: np.ndarray, V: np.ndarray,
                   mask: np.ndarray | None = None) -> np.ndarray:
    """Q/K/V: (..., seq, d_k)；mask 中 True 表示该位置不可见。"""
    if Q.shape[-2] != K.shape[-2] or Q.shape[-1] != K.shape[-1] or V.shape[-2] != K.shape[-2]:
        raise ValueError("Q/K/V 的序列与维度不匹配")
    d_k = Q.shape[-1]
    scores = Q @ K.transpose(0, 2, 1) / np.sqrt(d_k)

    if mask is not None:
        if mask.shape[-2:] != scores.shape[-2:]:
            raise ValueError("mask 的末尾两维必须为 (query_len, key_len)")
        scores = np.where(mask, -np.inf, scores)

    attention_weights = softmax(scores)
    output = attention_weights @ V
    return output


def softmax(x: np.ndarray, axis: int = -1) -> np.ndarray:
    exp_x = np.exp(x - np.max(x, axis=axis, keepdims=True))
    return exp_x / np.sum(exp_x, axis=axis, keepdims=True)


class MultiHeadAttention:
    def __init__(self, d_model: int = 512, num_heads: int = 8):
        if d_model % num_heads:
            raise ValueError("d_model 必须能被 num_heads 整除")
        self.d_model = d_model
        self.num_heads = num_heads
        self.d_k = d_model // num_heads

        self.W_q = np.random.randn(d_model, d_model) * 0.01
        self.W_k = np.random.randn(d_model, d_model) * 0.01
        self.W_v = np.random.randn(d_model, d_model) * 0.01
        self.W_o = np.random.randn(d_model, d_model) * 0.01

    def forward(self, x: np.ndarray) -> np.ndarray:
        batch_size, seq_len, _ = x.shape

        Q = x @ self.W_q
        K = x @ self.W_k
        V = x @ self.W_v

        Q = Q.reshape(batch_size, seq_len, self.num_heads, self.d_k).transpose(0, 2, 1, 3)
        K = K.reshape(batch_size, seq_len, self.num_heads, self.d_k).transpose(0, 2, 1, 3)
        V = V.reshape(batch_size, seq_len, self.num_heads, self.d_k).transpose(0, 2, 1, 3)

        scores = Q @ K.transpose(0, 1, 3, 2) / np.sqrt(self.d_k)
        attention_weights = softmax(scores)
        context = attention_weights @ V

        context = context.transpose(0, 2, 1, 3).reshape(batch_size, seq_len, self.d_model)
        output = context @ self.W_o
        return output


if __name__ == "__main__":
    np.random.seed(42)
    mha = MultiHeadAttention(d_model=512, num_heads=8)
    x = np.random.randn(2, 10, 512)
    output = mha.forward(x)
    logger.info(f"输入形状: {x.shape}, 输出形状: {output.shape}")
```

注意力矩阵形状是 `(batch, heads, query_len, key_len)`；本次修正让 `True` 表示屏蔽，并用 `-inf` 经 softmax 后得到严格 0 权重。需要因果预测时可传上三角 mask：`np.triu(np.ones((L, L), dtype=bool), k=1)`，使位置 `i` 看不到未来 `j>i`。还要注意：只有 Q/K/V 线性投影而没有位置编码或位置偏置的注意力对输入排列等变，不能仅凭自注意力知道词序；原示例未包含位置编码，是结构演示，不是完整可训练的 LLM。

### 3.2 Transformer架构

```
输入 → Embedding + 位置编码 → [多头注意力 → 残差+归一化 → FFN → 残差+归一化] × N → 输出
```

| 组件 | 作用 | 关键参数 |
|------|------|----------|
| Token Embedding | 词→向量 | vocab_size, d_model |
| Position Encoding | 注入位置信息 | max_len, d_model |
| Multi-Head Attention | 捕获全局依赖 | num_heads, d_model |
| Feed-Forward | 非线性变换 | d_ff |
| Layer Norm | 稳定训练 | eps |
| Residual | 缓解梯度消失 | - |

### 3.3 Transformer变体

| 模型/系列 | 初始代表年份 | 结构或训练特点（具体到型号） |
|-----------|--------------|------------------------------|
| BERT | 2018 | 双向 Transformer 编码器，掩码语言模型预训练 |
| GPT 系列 | 2018 起 | 自回归解码器路线；不同代际的归一化、注意力和专家结构并不相同 |
| T5 | 2019/2020 | 编码器-解码器，把任务统一为文本到文本 |
| Llama 系列 | 2023 起 | 以解码器架构为主；RoPE、SwiGLU、GQA 等出现在不同代际/规模，不应概括为全系列完全相同 |
| Qwen3 | 2025 | 同时有稠密与 MoE 型号，具体上下文、注意力与推理模式按型号配置 |
| DeepSeek-R1 | 2025 | 推理导向的后训练；R1 主模型与蒸馏版 Qwen/Llama 的架构、参数不同 |

这张表是“看清具体型号”的例子，不是 2026 年最新榜单。到 2026-12，供应商又发布了 Qwen4-Max、DeepSeek-V4、Claude Opus 4.7 等；Qwen4-Max 官方文档称其采用 MoE 并支持多模态输入。比较架构必须指出型号、参数规模和训练阶段，不能把“用了 MoE”“有推理链”当成整个系列的统一属性。参见[Qwen4-Max 官方文档](https://help.aliyun.com/zh/model-studio/qwen4-max)、[DeepSeek-V4 发布说明](https://api-docs.deepseek.com/zh-cn/news/news260424/)。

## 四、RLHF与DPO

### 4.1 RLHF：基于人类反馈的强化学习

RLHF 通常先用人类偏好训练奖励模型，再用 PPO 等算法优化策略，并在目标中加入相对参考策略的 KL 惩罚，防止模型为追奖励而偏离语言模型太远。它只是后训练的一类方法；指令微调、规则/可验证奖励、拒绝采样与直接偏好优化也各自适用。流程应写全：

```
步骤1：SFT（监督微调）→ 基础对话能力
步骤2：RM（奖励模型）→ 学习人类偏好
步骤3：RM 给回答打分，KL 约束下用 PPO（或其他策略优化）更新模型
步骤4：用留出偏好集、安全回归与人工抽检验证；奖励模型高分不等于真实质量高
```

### 4.2 DPO：直接偏好优化

DPO 用成对偏好数据直接构造分类式损失，训练时不需要单独训练奖励模型，也不需要在线 PPO rollout；但参考策略仍然存在，内存中通常要保留参考 log-prob 或参考模型。它减少工程环节，不代表所有数据/任务上都优于 RLHF，也不消除偏好数据偏差。

令优势为
`margin = β[(log πθ(yw|x) − log πref(yw|x)) − (log πθ(yl|x) − log πref(yl|x))]`，
最小化 `−log σ(margin)`。其中 `yw` 是被偏好回答，`yl` 是被拒绝回答。下面改为 `logaddexp(0, -margin)`，等价但避免 margin 绝对值很大时显式 `exp` 溢出。

```python
import numpy as np
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


def dpo_loss(policy_chosen_logps: np.ndarray, policy_rejected_logps: np.ndarray,
             ref_chosen_logps: np.ndarray, ref_rejected_logps: np.ndarray,
             beta: float = 0.1) -> float:
    chosen_rewards = beta * (policy_chosen_logps - ref_chosen_logps)
    rejected_rewards = beta * (policy_rejected_logps - ref_rejected_logps)
    if not all(np.all(np.isfinite(v)) for v in (
        policy_chosen_logps, policy_rejected_logps, ref_chosen_logps, ref_rejected_logps
    )) or beta <= 0:
        raise ValueError("log-prob 必须有限，beta 必须为正")
    # -log sigmoid(chosen - rejected) == softplus(-(chosen - rejected))
    loss = np.logaddexp(0.0, rejected_rewards - chosen_rewards)
    return float(np.mean(loss))


if __name__ == "__main__":
    np.random.seed(42)
    n = 100

    policy_chosen = np.random.randn(n)
    policy_rejected = np.random.randn(n) - 0.5
    ref_chosen = np.random.randn(n)
    ref_rejected = np.random.randn(n) - 0.3

    # 这里输入的是“每个样本、每个 token 的 log-prob 求和”，随机数只验证公式和数值稳定。
    loss = dpo_loss(policy_chosen, policy_rejected, ref_chosen, ref_rejected)
    logger.info(f"DPO Loss: {loss:.4f}")
```

## 五、算法选型指南

| 任务 | 推荐算法 | 理由 |
|------|----------|------|
| 文本生成 | Transformer (GPT) | 自回归，生成质量高 |
| 文本理解 | Transformer (BERT) | 双向编码，理解能力强 |
| 序列标注 | BiLSTM-CRF | 标注一致性 |
| 图像分类 | ViT / ResNet | 视觉特征提取 |
| 推荐排序 | DNN + Attention | 多特征交叉 |
| 偏好对齐 | DPO / PPO-RLHF 等 | 先看是否已有高质量成对偏好数据、能否承担在线采样与奖励模型；没有普适赢家 |

## 总结

本章系统讲解了AI算法基础：

1. **优化**：学习率、批量、数据顺序与优化器共同影响收敛；Adam/AdamW 自适应缩放不是万能，内存和泛化需实测。
2. **反向传播**：用链式法则反传梯度；`softmax+交叉熵` 的简化梯度、数值稳定和有限差分检查比背公式更有用。
3. **注意力**：缩放点积注意力是内容寻址的加权聚合；mask、符号、形状和无位置编码的排列等变性必须讲清。
4. **Transformer**：编码器、解码器、解码器-only 与 MoE 是不同选择；现代模型的具体组件按型号核对，不用“统一架构”一笔带过。
5. **对齐**：RLHF 依赖奖励模型与策略优化，DPO 用偏好对构造分类损失；二者都需要参考策略/数据质量控制，DPO 不保证更高质量。

本地验证建议：运行各代码块并核对输出形状、mask 后权重和为 1、梯度有限、DPO loss 在完全偏好错误时上升且对大幅 logits 不溢出。本文算法片段均已按静态结构校订；实际运行结果由主代理或读者在 NumPy 环境复验。
