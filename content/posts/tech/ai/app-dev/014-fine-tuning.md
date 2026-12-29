---
title: "AI 应用开发-014 模型微调技术"
date: 2025-06-05T09:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/AI/应用开发"]
tags: ["AI", "应用开发", "大模型", "微调", "LoRA", "QLoRA"]
---

## 概述

模型微调（Fine-tuning）是在预训练模型基础上，用目标任务数据继续训练。它擅长塑造输出格式、分类边界、工具调用习惯或风格，也可注入少量稳定事实；但不能把微调当作可靠数据库。事实会过时，训练数据中的错误会被模仿，模型仍可能在未见问题上编造答案。

> **截至 2026-12 核对。** LoRA 与 QLoRA 的原理没有改变；本文重点修复旧文示例中不能闭环的地方：数据切分与重复泄漏、只建适配器却没有训练、量化示例缺导入、按字符集合重叠打评估分。当前 [PEFT 文档](https://huggingface.co/docs/peft/main/package_reference/lora)仍以 `LoraConfig`、`get_peft_model` 和 `merge_and_unload` 为核心；[LLaMA-Factory](https://github.com/hiyouga/LLaMA-Factory) 已支持 Qwen3、DeepSeek、Llama 4 等更多模型，但配置格式和模板须跟版本匹配。下面的环境以文中固定的 `Qwen/Qwen2.5-7B-Instruct` 为历史示例，不代表 2026 年最佳基座。
>
> 本篇不运行 GPU 训练。流程、导入和参数可按官方 API 做静态核对；真实训练需在准备好的 GPU 环境验证，数值收益以任务评测为准。

**系列位置：**[上一篇：多模型编排](/posts/tech/ai/app-dev/013-mutil-llm/) · [下一篇：分析式 AI](/posts/tech/ai/app-dev/015-Analytical-AI/)

## 一、微调方法对比

### 1.1 三种微调策略

| 方法 | 原理 | 显存需求 | 训练速度 | 效果 |
|------|------|----------|----------|------|
| 全量微调 | 更新所有参数 | 最高，含梯度与优化器状态 | 较慢 | 任务上限不保证最高，小数据更易遗忘 |
| LoRA | 冻结基座，训练 `B·A` 低秩增量 | 中，显著低于全量 | 通常较快 | 许多任务接近全量，差距取决于任务与超参 |
| QLoRA | 基座 4-bit 存储，反量化计算，训练 LoRA | 较低 | 不保证更快，可能因量化算子变慢 | 原论文在设定任务上接近 16-bit 微调，不能概括为固定“略低” |

### 1.2 何时选择微调

| 场景 | 推荐方案 | 理由 |
|------|----------|------|
| 频繁变更的事实、需要引用来源 | 检索增强 RAG / 工具查询 | 可更新索引、返回出处；微调模型不天然提供事实出处 |
| 固定 JSON/字段格式、分类、路由 | 微调或结构化输出约束 | 许多规则先用提示词/解码约束即可，确认基线不足再微调 |
| 术语理解 | 检索术语表 + 提示词，必要时微调 | 术语含义变化不大且标注充足时再训练 |
| 固定语气、作者风格、领域语用 | 高质量 SFT 微调 | 评估是否损失通用能力与安全行为 |
| 新语言适配 | 持续预训练 / SFT，取决于目标 | 需足量语料；少量翻译对不保证改变模型语言能力 |
| 只有较低显存预算 | QLoRA；否则先比较 LoRA | QLoRA 降显存但引入量化误差/算子依赖，并非所有场景性价比最高 |

执行顺序应是：**提示词/结构化输出 → 检索 → 标注更高质量数据 → LoRA/QLoRA → 必要时全量微调**。每一步都保留基座基线和留出测试集，不要仅凭“微调更高级”跳到训练。

## 二、数据准备

### 2.1 数据格式

Alpaca 的 `instruction/input/output` 是 LLaMA-Factory 等框架支持的一种格式，不是所有训练器的统一格式；TRL 也接受 `messages` 或 `prompt/completion`。训练时使用的 chat template、是否只对 assistant 输出计算 loss、推理时模板必须一致。以下 JSON 每行一条：

```json
{"instruction": "请将以下文本翻译为英文", "input": "今天天气真好", "output": "The weather is really nice today"}
{"instruction": "请对以下评论进行情感分析", "input": "这款产品体验非常好，强烈推荐！", "output": "正面"}
```

### 2.2 数据清洗与构建

```python
import json
import logging
import random
from pathlib import Path

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


class FineTuningDataBuilder:
    def __init__(self, output_dir: str = "finetune_data"):
        self.output_dir = Path(output_dir)
        self.output_dir.mkdir(parents=True, exist_ok=True)
        self.samples = []
        self._seen = set()

    def add_qa_pair(self, instruction: str, input_text: str, output_text: str):
        sample = {
            "instruction": instruction,
            "input": input_text,
            "output": output_text
        }
        # 仅去精确重复；语义近重复仍需 MinHash/向量聚类或人工检查。
        key = tuple(" ".join(v.split()) for v in sample.values())
        if not instruction.strip() or not output_text.strip() or key in self._seen:
            return
        self._seen.add(key)
        self.samples.append(sample)

    def add_from_conversations(self, conversations: list[dict]):
        for conv in conversations:
            if len(conv.get("conversations", [])) >= 2:
                pairs = conv["conversations"]
                for i in range(0, len(pairs) - 1, 2):
                    human_msg = pairs[i].get("value", "")
                    assistant_msg = pairs[i + 1].get("value", "") if i + 1 < len(pairs) else ""
                    if human_msg and assistant_msg:
                        self.add_qa_pair(
                            instruction="请根据用户问题给出专业回答",
                            input_text=human_msg,
                            output_text=assistant_msg
                        )

    def validate_data(self, min_output_chars: int = 1, max_output_chars: int = 8000) -> dict:
        stats = {
            "total": len(self.samples),
            "empty_instruction": 0,
            "empty_output": 0,
            "too_short": 0,
            "too_long": 0
        }

        valid_samples = []
        for sample in self.samples:
            if not sample["instruction"].strip():
                stats["empty_instruction"] += 1
                continue
            if not sample["output"].strip():
                stats["empty_output"] += 1
                continue
            if len(sample["output"]) < min_output_chars:
                stats["too_short"] += 1
                continue
            if len(sample["output"]) > max_output_chars:
                stats["too_long"] += 1
                continue
            valid_samples.append(sample)

        self.samples = valid_samples
        stats["valid"] = len(valid_samples)
        logger.info(f"数据验证: {stats}")
        return stats

    def split_and_save(self, train_ratio: float = 0.9, seed: int = 42):
        if not 0 < train_ratio < 1 or len(self.samples) < 2:
            raise ValueError("至少需要两条样本，且 train_ratio 必须在 (0,1) 内")
        random.Random(seed).shuffle(self.samples)
        split_idx = int(len(self.samples) * train_ratio)

        train_data = self.samples[:split_idx]
        val_data = self.samples[split_idx:]

        train_path = self.output_dir / "train.jsonl"
        val_path = self.output_dir / "val.jsonl"

        with open(train_path, "w", encoding="utf-8") as f:
            for sample in train_data:
                f.write(json.dumps(sample, ensure_ascii=False) + "\n")

        with open(val_path, "w", encoding="utf-8") as f:
            for sample in val_data:
                f.write(json.dumps(sample, ensure_ascii=False) + "\n")

        logger.info(f"数据已保存: 训练集{len(train_data)}条, 验证集{len(val_data)}条")
        return str(train_path), str(val_path)


if __name__ == "__main__":
    builder = FineTuningDataBuilder()

    qa_pairs = [
        ("请解释什么是机器学习", "", "机器学习是人工智能的一个分支，它使计算机能够从数据中自动学习和改进，而无需显式编程。其核心思想是通过算法从历史数据中学习模式，然后对新数据做出预测或决策。"),
        ("什么是深度学习？", "", "深度学习是机器学习的一种方法，使用多层神经网络来建模数据中的复杂模式。与传统机器学习相比，深度学习能够自动提取特征，减少人工特征工程的工作量。"),
        ("RAG和微调有什么区别？", "", "RAG通过检索外部知识库来增强生成，适合知识频繁更新的场景；微调通过在特定数据上训练模型来内化知识和风格，适合需要稳定输出格式和深度领域理解的场景。"),
    ]

    for instruction, input_text, output_text in qa_pairs:
        builder.add_qa_pair(instruction, input_text, output_text)

    builder.validate_data()
    builder.split_and_save()
```

这个三条例子的任务只是演示格式，不能据此声称微调有效。真实数据要先划分 train/validation/test，**先切分再统计、清洗、构造衍生特征**；同一用户、同一工单模板或近重复样本要整组进入同一侧，否则验证集会被记忆污染。类别任务按标签分层，低资源类保留足够评估样本。长度截断应在 token 级并保留完整目标答案；原代码按 10/4000 字符硬过滤会删掉短标签、留下超上下文样本。数据许可证、个人信息和脱敏也要在训练前登记。

## 三、LoRA微调实战

### 3.1 LoRA原理

LoRA（Low-Rank Adaptation）的核心思想：在预训练权重矩阵旁添加低秩分解矩阵，只训练这些小矩阵，冻结原始权重。

```
原始权重 W (d×d)  →  冻结W，训练 A(d×r) × B(r×d)，r << d
输出 = W·x + (A·B)·x
```

### 3.2 使用LLaMA-Factory微调

```bash
git clone --depth 1 https://github.com/hiyouga/LLaMA-Factory.git
cd LLaMA-Factory
python -m pip install -e ".[torch,metrics]"
# 把前一步生成的 train.jsonl / val.jsonl 复制到 data/，并按官方 data/README.md 登记：
# data/dataset_info.json 中增加：
# "sales_train": {"file_name":"train.jsonl","formatting":"alpaca"},
# "sales_val":   {"file_name":"val.jsonl","formatting":"alpaca"}
```

```yaml
model_name_or_path: Qwen/Qwen3-4B-Instruct-2507
stage: sft
do_train: true
finetuning_type: lora
lora_target: all
lora_rank: 8
lora_alpha: 16
dataset_dir: data
dataset: sales_train
eval_dataset: sales_val
template: qwen3_nothink
cutoff_len: 1024
max_samples: 1000
overwrite_cache: true
overwrite_output_dir: false
preprocessing_num_workers: 4
per_device_train_batch_size: 2
per_device_eval_batch_size: 1
gradient_accumulation_steps: 8
lr_scheduler_type: cosine
logging_steps: 10
warmup_ratio: 0.1
num_train_epochs: 3
save_steps: 100
learning_rate: 1.0e-4
bf16: true
eval_strategy: steps
eval_steps: 100
report_to: none
output_dir: saves/qwen3-4b-lora
```

```bash
llamafactory-cli train config/lora_sft.yaml
```

这里把基座更新为 LLaMA-Factory 当前官方示例使用的 Qwen3，并采用其 `qwen3_nothink` 模板；旧文的 Qwen2.5 + `template: qwen` 不是同一代模板。`dataset_info.json` 是自定义数据必需步骤，原配置少了它。`bf16` 需 GPU 支持；不支持时按框架文档选 `fp16`，不要两种同时开。先用一小批数据过拟合测试（验证损失应明显下降，模板/标签无错位），再跑正式数据；最终报告要用独立 test，而非反复调参的 validation。

### 3.3 Python代码实现LoRA

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
from peft import LoraConfig, get_peft_model, TaskType
import torch
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


def setup_lora_model(model_path: str = "Qwen/Qwen2.5-7B-Instruct"):
    tokenizer = AutoTokenizer.from_pretrained(model_path)
    if tokenizer.pad_token_id is None:
        tokenizer.pad_token = tokenizer.eos_token
    dtype = (
        torch.bfloat16 if torch.cuda.is_available() and torch.cuda.is_bf16_supported()
        else torch.float16 if torch.cuda.is_available() else torch.float32
    )
    model = AutoModelForCausalLM.from_pretrained(
        model_path,
        dtype=dtype,
        device_map="auto",
    )

    lora_config = LoraConfig(
        task_type=TaskType.CAUSAL_LM,
        r=8,
        lora_alpha=16,
        lora_dropout=0.05,
        target_modules=["q_proj", "v_proj", "k_proj", "o_proj", "gate_proj", "up_proj", "down_proj"],
        bias="none"
    )

    model = get_peft_model(model, lora_config)
    model.print_trainable_parameters()

    return model, tokenizer


def train_lora(model, tokenizer, pairs, max_length: int = 1024, grad_accum: int = 8):
    """最小因果语言模型训练循环；超长样本跳过而不是截掉部分目标答案。"""
    device = next(p for p in model.parameters() if p.requires_grad).device
    optimizer = torch.optim.AdamW(
        [p for p in model.parameters() if p.requires_grad], lr=1e-4
    )
    model.config.use_cache = False
    model.train()
    optimizer.zero_grad(set_to_none=True)
    pending, updated, skipped = 0, 0, 0

    for epoch in range(2):
        for instruction, input_text, output in pairs:
            user = f"{instruction}\n{input_text}".strip()
            prompt = tokenizer.apply_chat_template(
                [{"role": "user", "content": user}],
                tokenize=False, add_generation_prompt=True
            )
            full = prompt + output + tokenizer.eos_token
            prompt_ids = tokenizer(prompt, add_special_tokens=False)["input_ids"]
            ids = tokenizer(full, add_special_tokens=False)["input_ids"]
            if len(ids) > max_length:
                skipped += 1
                continue
            # 只对 assistant 输出计算 loss，prompt 位置标为 -100。
            labels = [-100] * len(prompt_ids) + ids[len(prompt_ids):]
            loss = model(
                input_ids=torch.tensor([ids], device=device),
                labels=torch.tensor([labels], device=device),
            ).loss / grad_accum
            loss.backward()
            pending += 1
            if pending == grad_accum:
                torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)
                optimizer.step()
                optimizer.zero_grad(set_to_none=True)
                pending, updated = 0, updated + 1
        logger.info("epoch=%s，优化步=%s，跳过超长=%s", epoch + 1, updated, skipped)
    if pending:
        torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)
        optimizer.step()
        optimizer.zero_grad(set_to_none=True)
    model.config.use_cache = True
    return model


def inference_with_lora(model, tokenizer, query: str, max_new_tokens: int = 512):
    messages = [{"role": "user", "content": query}]
    text = tokenizer.apply_chat_template(messages, tokenize=False, add_generation_prompt=True)
    inputs = tokenizer(text, return_tensors="pt").to(model.device)

    with torch.no_grad():
        outputs = model.generate(
            **inputs,
            max_new_tokens=max_new_tokens,
            temperature=0.7,
            top_p=0.9,
            do_sample=True
        )

    response = tokenizer.decode(outputs[0][inputs["input_ids"].shape[1]:], skip_special_tokens=True)
    return response


if __name__ == "__main__":
    model, tokenizer = setup_lora_model()
    train_lora(model, tokenizer, [
        ("请将以下文本翻译为英文", "今天天气真好", "The weather is really nice today"),
        ("请对以下评论进行情感分析", "体验非常好，强烈推荐", "正面"),
    ])
    model.save_pretrained("outputs/qwen2.5-7b-lora")
    # 保存后必须用独立 test 比较基座与适配器；下面的单条输出只是推理冒烟。
    result = inference_with_lora(model, tokenizer, "什么是机器学习？")
    print(result)
```

这段补上了原代码缺少的训练步骤：原来 `main` 直接加载随机初始化的 LoRA 层做推理，不能代表微调效果。训练时输入与标签错位一位由模型内部处理，标签中的 `-100` 不参与 loss；原代码保存了可训练参数，却没有对它们做任何梯度更新。实际训练要用 `Trainer`/TRL 或成熟框架做 batching、梯度检查点、验证与断点续训；这段小循环用于看清流程，不是 7B 全量生产的性能实现。7B 的 FP16/BF16 适配器训练通常需要数 GB 到十几 GB 以上显存，取决于序列、batch、梯度检查点和优化器，不能按“模型大小 × 2”单独估。

## 四、QLoRA：更低显存的微调

### 4.1 QLoRA原理

QLoRA在LoRA基础上引入4-bit量化，将预训练模型量化到4-bit存储，训练时反量化到bf16计算，进一步降低显存需求。

```python
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer, BitsAndBytesConfig
from peft import LoraConfig, TaskType, get_peft_model, prepare_model_for_kbit_training


def setup_qlora_model(model_path: str = "Qwen/Qwen2.5-7B-Instruct"):
    if not torch.cuda.is_available():
        raise RuntimeError("bitsandbytes 4-bit 训练需要先在目标环境验证可用 GPU 后端")
    tokenizer = AutoTokenizer.from_pretrained(model_path)
    if tokenizer.pad_token_id is None:
        tokenizer.pad_token = tokenizer.eos_token
    compute_dtype = torch.bfloat16 if torch.cuda.is_bf16_supported() else torch.float16

    bnb_config = BitsAndBytesConfig(
        load_in_4bit=True,
        bnb_4bit_quant_type="nf4",
        bnb_4bit_compute_dtype=compute_dtype,
        bnb_4bit_use_double_quant=True
    )

    model = AutoModelForCausalLM.from_pretrained(
        model_path,
        quantization_config=bnb_config,
        device_map="auto",
    )
    model = prepare_model_for_kbit_training(model)

    lora_config = LoraConfig(
        task_type=TaskType.CAUSAL_LM,
        r=8,
        lora_alpha=16,
        lora_dropout=0.05,
        target_modules=["q_proj", "k_proj", "v_proj", "o_proj",
                        "gate_proj", "up_proj", "down_proj"],
        bias="none"
    )

    model = get_peft_model(model, lora_config)
    model.print_trainable_parameters()

    return model, tokenizer
```

量化基座参数冻结并保持 4-bit 存储，反向传播穿过反量化计算更新 LoRA 参数；不是把 LoRA 权重也量化成 4-bit，也不是所有算子都以 4-bit 计算。`BitsAndBytesConfig` 能导入不代表环境支持 NF4，需要兼容 GPU 与 bitsandbytes 后端；CPU 或其他加速器路径应改用该平台支持的量化方案。`prepare_model_for_kbit_training` 会准备梯度检查点所需的输入梯度设置，训练循环沿用上面的 `train_lora` 即可。QLoRA 原论文的显存收益来自 NF4、双量化、分页优化器与梯度检查点等组合，不能只打开 `load_in_4bit` 就保证“7B 只需 10GB”。参见 [QLoRA 论文](https://arxiv.org/abs/2305.14314)与 [bitsandbytes 4-bit 实战文档](https://huggingface.co/blog/4bit-transformers-bitsandbytes)。

### 4.2 显存需求对比

| 模型 | 全量微调 | LoRA | QLoRA |
|------|----------|------|-------|
| 7B | 数十 GB | 十几到数十 GB | 数 GB 到十几 GB |
| 14B | 数十到上百 GB | 数十 GB | 十几到数十 GB |
| 72B | 数百 GB | 上百 GB | 数十 GB 或更高 |

上表只是量级，不是可下单的硬件配置。实际峰值由序列长度、micro-batch、优化器状态、梯度检查点、LoRA 注入范围和张量并行决定；先做短序列小 batch 峰值记录，再拿 `torch.cuda.max_memory_allocated` 与目标卡容量比较。显存足够不等于训练更快或效果相同。

## 五、微调效果评估

### 5.1 评估指标

| 指标 | 说明 | 计算方式 |
|------|------|----------|
| Loss | 训练损失 | 交叉熵 |
| Perplexity | 困惑度 | exp(loss) |
| BLEU / ROUGE | 与参考文本的 n-gram/重叠程度 | 可做回归辅助，不等于事实正确或任务成功 |
| 任务指标 | 分类 F1、JSON/字段合法率、抽取 exact match、工具调用成功率 | 应尽量用可执行校验器 |
| 人工/评审模型 | 开放性质量与风格 | 盲评基座/微调/RAG，控制位置与长度偏差 |

### 5.2 评估脚本

```python
import json
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


import re
import unicodedata


def normalize_answer(text: str) -> str:
    text = unicodedata.normalize("NFKC", text).lower()
    return re.sub(r"[\s\W_]+", "", text)


def evaluate_short_answer(model, tokenizer, eval_data_path: str, max_samples: int = 100):
    """仅用于有唯一短答案的任务；开放问答要使用 rubric/人工或经验证的评审器。"""
    with open(eval_data_path, "r", encoding="utf-8") as f:
        eval_data = [json.loads(line) for line in f][:max_samples]

    correct = total = 0

    for sample in eval_data:
        instruction = sample["instruction"]
        input_text = sample.get("input", "")
        expected = sample["output"]

        query = f"{instruction}\n{input_text}" if input_text else instruction
        prediction = inference_with_lora(model, tokenizer, query, max_new_tokens=256)

        if normalize_answer(prediction) == normalize_answer(expected):
            correct += 1
        total += 1

    accuracy = correct / total if total > 0 else None
    logger.info("评估结果: %s/%s = %s", correct, total, "N/A" if accuracy is None else f"{accuracy:.2%}")
    return {"exact_match": accuracy, "correct": correct, "total": total}
```

原评估用字符集合交集占标准答案集合的比例超过 0.5 就算正确：预测复制问题里的字、堆砌关键词或重复标点都可能得高分，和答案语义无关，现已删除。上面的 exact match 适合单标签、日期、数字等短答案；自由文本应分别评估事实正确性、引用支持、完整性、格式与安全性，并给出置信区间。Loss/Perplexity 低也不等于回答更真实；BLEU/ROUGE 更不能代替任务指标。至少要报告：基座、基座+提示/RAG、微调后三者的独立 test 指标、延迟与显存、训练前后通用能力回归，以及随机种子波动。

## 六、微调最佳实践

### 6.1 数据质量与覆盖决定上限

没有“100 条可用、1000 条良好”的通用阈值。分类任务可能几十条/类就够验证流程，JSON 格式行为需要覆盖字段组合和反例；知识问答需要的事实，优先放进可更新检索库。关注：任务分布覆盖、标签一致性、近重复与测试泄漏、长尾与拒答样本、许可证和敏感信息。低质量语料会强化错误与偏见，更多数据只是让问题更稳定地出现。

### 6.2 超参数建议

| 参数 | LoRA建议 | QLoRA建议 |
|------|----------|-----------|
| lora_rank | 8-64 | 8-32 |
| lora_alpha | 16-32 | 16-32 |
| learning_rate | 1e-4 | 2e-4 |
| epochs | 3-5 | 3-5 |
| batch_size | 2-8 | 2-4 |
| warmup_steps | 50-100 | 50-100 |

### 6.3 常见问题

| 问题 | 原因 | 解决方案 |
|------|------|----------|
| 过拟合 | 数据太少 | 增加数据、减少epoch、增大dropout |
| 灾难性遗忘 | 学习率太大 | 降低学习率、减少epoch |
| 训练不稳定 | 数据质量差 | 清洗数据、降低学习率 |
| 显存不足 | 模型太大 | 使用QLoRA、减小batch_size |
| 格式学会了但事实更错 | 把微调当知识库/标签噪声 | 事实走检索，清标签，加“无证据就说明不足”的训练样本 |
| 模板/标签错位 | SFT 对全序列算 loss 或 chat template 不一致 | 检查 token 边界与 loss mask，保存可复现样本对照 |

## 总结

1. **选型**：先把提示、结构化输出和检索做扎实，再决定是否微调；事实高频变化用检索，稳定格式/分类/风格才优先考虑 SFT。
2. **数据**：登记来源与许可证，先分组切分再清洗，去重并保留近重复/测试泄漏检查；数据格式与训练模板必须一致。
3. **LoRA**：冻结基座，更新低秩增量；`lora_alpha/r` 控制缩放。QLoRA 进一步降低基座存储，但不是所有 GPU 都更快，也不保证与 16-bit 训练等价。
4. **训练闭环**：损失只对目标回答计算，处理 padding、截断、梯度累积和验证；保存适配器、基座版本、模板、随机种子与数据版本，能够复现同一 checkpoint。
5. **推理与部署**：适配器可单独挂载以便多租户共享基座，也可按[PEFT 文档](https://huggingface.co/docs/peft/main/package_reference/lora)的 `merge_and_unload()` 合并后独立部署。合并前在独立测试集比较基座/适配器，合并后至少做 logits 或输出抽样回归。量化推理会引入额外数值变化，需单独测质量、吞吐与显存。
6. **评估**：短答案用 exact match/任务指标，JSON 用解析与字段校验，代码跑测试，开放问答用盲评与人工复核；报告基座、RAG、微调的对比及失败样本，不用字符重叠或单个训练 loss 代替质量。

核对来源：[PEFT LoRA 文档](https://huggingface.co/docs/peft/main/package_reference/lora)、[QLoRA 论文](https://arxiv.org/abs/2305.14314)、[LLaMA-Factory 仓库与数据格式](https://github.com/hiyouga/LLaMA-Factory)、[TRL SFT 文档](https://huggingface.co/docs/trl/main/sft_trainer)。文中没有执行真实 GPU 训练，显存量级、效果和模型选型需由主代理或读者在目标硬件复验。
