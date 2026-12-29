---
title: "AI 笔记-本地大模型部署"
date: 2025-05-22T18:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/AI/笔记"]
tags: ["AI", "大模型"]
---

> **版本与复核说明（截至 2026-12-29 核对）：** 原稿写于 2025-05，部分命令和项目名已经变化。本文把 Ollama、llama.cpp、vLLM、TextGen 的入口改为本次实际打开官方文档时看到的版本：Ollama 当前文档站是 `docs.ollama.com`；llama.cpp 当前 README 使用 `llama cli` / `llama serve`；原 `text-generation-webui` 仓库重定向到 `oobabooga/textgen`；AutoGPTQ 官方仓库明确标记为不再维护。下面所有命令都是待你在自己环境验证的示例，**本次审校没有在本机下载模型、安装推理引擎或声称命令已运行通过**。硬件、驱动、模型许可和版本请以官方页面为准；不要把旧博客里的“llama2 + auto-gptq + 旧 LangChain 导入”直接当作 2026 的默认方案。

## 概述

本文梳理本地运行大模型的选择、部署与验证。本地部署的收益和代价都取决于场景：它能减少把提示发给第三方服务的需要，在模型权重已就绪时离线推理，让团队掌握模型、提示词和日志的一部分控制权；但它不等于自动安全，也不一定更便宜或更快。

截至 2026-12，所选路径大致分为：

- **轻量本地体验/个人使用**：Ollama、LM Studio、TextGen 等，提供桌面应用、命令行或 Web 界面；适合先验证模型是否适合自己的任务。
- **可编程、跨硬件推理**：llama.cpp（GGUF/ggml）、Python 的 Transformers + Accelerate/量化库，适合研究、定制和中小规模服务。
- **面向并发的服务化部署**：vLLM、SGLang 等，重视 GPU 批处理、吞吐、KV 缓存和 OpenAI 兼容 API；是否合适取决于并发、模型、硬件和 SLO，不是所有场景都比轻量运行时快。
- **打包与集成**：Docker、Kubernetes、FastAPI、LangChain 等负责环境隔离、API 编排或应用集成，本身不等于推理引擎；选型评估时要问“谁在加载权重、调度请求、管理缓存”。

## 本地部署大模型的优势与边界

1. **数据控制更强，但不等于绝对隐私**：提示词、检索文档和日志不一定发往第三方模型服务；但模型下载、遥测、应用日志、浏览器缓存、局域网接口和云功能仍可能外传数据。若要求严格离线，应使用本地模型而非带 `:cloud` 标记的云端模型，禁用不需要的联网功能，并检查出站连接和日志。
2. **成本可控的边界不同**：无需按 token 付费，不等于零成本。要计入硬件、电力、散热、模型存储、升级与运维人力；小团队可先用已有显卡或 CPU 试跑，再按真实流量比较 API 与自建的总成本。
3. **延迟取决于硬件和请求规模**：本地没有公网往返，但慢速 CPU、显存不足导致的换页、长上下文和并发排队会使本地显著慢于托管 API；API 也可能因网络和排队延迟较高。应测首 token 延迟（TTFT）、每秒输出 token 和 p95 延迟，而不是只看一次演示。
4. **离线推理可行，部署不总是离线**：首次下载权重、取得许可证或令牌、安装驱动和依赖通常需要网络；运行时可断网，但若使用云模型、联网检索、工具或自动更新则并非离线。
5. **可自定义、可版本化**：可以选择模型、量化格式、上下文长度、采样和提示模板，必要时用 LoRA/QLoRA 微调；但全量微调成本高，提示、RAG、工具和模型选择通常应先尝试。自定义也意味着你要对模型许可、数据合规、安全、升级和评估负责。
6. **并非所有任务都只能本地做**：高并发、旗舰级质量或快速变化的前沿能力可能更适合 API；敏感数据与成本要求高的任务可混合部署，把不敏感或低风险请求外发，把敏感数据和确定性流程留在本地。混合方案需要在架构上显式隔离数据流。

## 硬件与内存：先算账，不按“模型有几十 B”猜

原稿的“1–3B 最低 8GB、7–13B 至少 16GB RAM、30–70B 不推荐 CPU”只能作为极粗略的旧经验，不能当作 2026 年统一的系统要求。实际能否运行取决于**权重精度、量化格式、上下文长度、并发、KV 缓存、引擎实现、显卡或 CPU 的内存带宽、是否使用统一内存或磁盘卸载**。

一个有用的起步估算（只估权重，不是完整峰值占用）：

```text
权重原始容量（GB）≈ 参数量（十亿）× 每参数位数 ÷ 8

7B 模型：16 位约 14 GB；8 位约 7 GB；4 位约 3.5 GB 原始权重
14B 模型：16 位约 28 GB；8 位约 14 GB；4 位约 7 GB 原始权重
```

实际部署还要加上 KV 缓存（随层数、上下文长度、批大小和缓存精度增长）、激活/中间缓冲区、运行时与注意力后端开销，以及操作系统和显示占用。GPU 需要放入 VRAM 的部分通常由权重 + 缓存 + 临时缓冲决定；CPU 推理用系统 RAM 并受内存带宽和线程数影响；Apple Silicon 等统一内存架构要同时给模型和系统留空间。显存不足时，部分引擎会把层放 CPU 或磁盘，速度可能明显下降，甚至无法加载。

Ollama 当前官方快速开始给出的可复核例子是：`gemma4:e2b` 下载约 **7.2 GB**，建议 **8 GB 可用 VRAM**（或 Mac 统一内存），更大上下文需要更多内存；VRAM 更少时可使用系统 RAM，但响应会更慢。注意这是该模型在该引擎下的示例，不是“所有 4B 模型只需 8GB”的定律。本文使用该官方示例演示当前命令，上述旧硬件表由本节的预算方法替代。

## 多种部署方式对比

先校正分类：以下四块是**按使用入口**做的粗略划分，不是互斥的技术层次。Ollama、LM Studio、TextGen 提供运行时/前端体验；llama.cpp 是 C/C++ 推理引擎与工具，`llama-cpp-python` 只是历史社区绑定之一；Hugging Face Transformers 是 Python 模型库，LangChain 是编排框架；vLLM 是推理与服务引擎，FastAPI 是 Web 框架，LocalAI 是本地 API 服务；Docker 是打包/隔离方式，可以在容器里运行上述运行时。不要因为某工具出现在“Python 框架”或“API 服务器”列表里，就认为它负责模型推理。先决定任务是本地桌面、单用户脚本、共享服务还是嵌入已有应用，再按模型格式、硬件、许可证、API 兼容性和运维能力选型。

### 1. 独立应用程序

**代表工具**：LM Studio, Ollama, LocalAI

**优点**：

- 用户友好，安装简单
- 图形界面操作
- 预配置多种模型

**缺点**：

- 自定义能力有限
- 集成到其他应用可能受限

### 2. Python框架

**代表工具**：LangChain, llama.cpp, Hugging Face Transformers

**优点**：

- 高度灵活和可定制
- 可与现有Python项目集成
- 支持更多高级功能

**缺点**：

- 需要编程知识
- 配置过程较复杂

### 3. Docker容器

**代表工具**：text-generation-webui, LocalAI Docker

**优点**：

- 环境隔离，避免依赖冲突
- 跨平台兼容性好
- 易于分发和部署

**缺点**：

- 需要Docker知识
- 资源消耗略高

### 4. API服务器

**代表工具**：vLLM, FastAPI+Transformers

**优点**：

- 可扩展性强
- 多应用共享同一模型实例
- 适合团队使用

**缺点**：

- 配置复杂
- 需要更多系统资源

## 详细部署步骤

下面将介绍几种最常用的部署方法的详细步骤：

### 方法一：使用 Ollama 部署（先跑通本地闭环）

截至 2026-12 核对，[Ollama 快速开始](https://docs.ollama.com/quickstart)同时介绍桌面应用、编程智能体和本地/云端 API：打开应用或终端执行 `ollama`，按提示**登录以使用云端模型，或不登录而选择本地模型**；本地模型可通过 `http://localhost:11434` 调用，直接访问 Ollama 云 API 的 `https://ollama.com` 则需要账号/API key。做隐私或离线测试时，别把带 `:cloud` 后缀的模型误当成本地权重。

#### 安装与启动

从 [官方下载页](https://ollama.com/download) 获取 macOS、Windows 或 Linux 版本；macOS/Windows 打开应用即可，Linux 若服务未启动可在终端运行 `ollama serve`（是否由系统服务启动取决于安装方式）。当前快速开始以 `gemma4:e2b` 为本地示例，其下载约 7.2 GB；如果硬件更紧，可以查看模型库中更小的模型，不要盲目套用本文旧稿的 `llama2` 示例。

#### 拉取、运行与核对

```bash
# 查看本地已有模型；首次运行前需要联网下载，并遵守模型许可
ollama pull gemma4:e2b
ollama run gemma4:e2b
ollama ps
ollama list
```

在交互界面输入一个短问题，确认确有输出且不报错；首次 `ollama run` 也可能触发下载。模型名和标签会继续演进，生产使用应固定 tag 或 digest，并记录下载来源与校验信息。

#### 通过本地 API 使用

下面是非流式调用示例，适用于 POSIX shell（bash/zsh）；Windows 可在 WSL/Git Bash 中运行，或把 JSON 保存为文件后按官方文档用本机 HTTP 客户端发送。`stream: false` 避免默认流式 NDJSON 让简单脚本误以为只有一个 JSON 对象：

```bash
curl -sS http://127.0.0.1:11434/api/chat \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "gemma4:e2b",
    "messages": [{"role": "user", "content": "只回复：就绪"}],
    "stream": false
  }'
```

成功时响应中的 `message.content` 含模型回答，HTTP 状态为 200；错误则检查模型名、服务是否监听、内存是否足够。Ollama 也提供 OpenAI 兼容的 `/v1/chat/completions` 等接口，但兼容范围是子集，具体字段按 [OpenAI compatibility](https://docs.ollama.com/api/openai-compatibility) 核对。默认监听本机回环地址；不要把 11434 端口无认证地暴露到公网或不可信局域网，远程访问应加 TLS、认证、访问控制和日志脱敏。

### 方法二：使用 Hugging Face Transformers（直接控制模型与生成）

原稿的 `langchain.llms.HuggingFacePipeline`、`langchain.prompts.PromptTemplate`、`langchain.chains.LLMChain` 属于旧版 LangChain 入口，不宜原样照抄；新版 LangChain 的集成方式需要按所用版本查阅官方文档。这里改用依赖更少的 Transformers 直接推理，便于看清“加载模型—应用聊天模板—生成—解码”的过程。LangChain 适合需要链/检索/工具编排的项目，不是运行模型的必需层；`llama.cpp` 也不是 Python 框架，这一点在开头的分类校正中已说明。

#### 安装依赖

```bash
# 建议先建虚拟环境；Python 版本与 CUDA/ROCm/Mac 轮子以 PyTorch 官方安装页为准
python -m pip install --upgrade pip
python -m pip install --upgrade torch transformers accelerate bitsandbytes
```

`bitsandbytes` 4 位加载适用于其官方支持的后端（当前文档列出 NVIDIA CUDA、部分 Intel GPU/CPU，CPU 与 Windows/Linux 支持范围见其安装表）；若不兼容，改用 GGUF/Ollama，或去掉量化配置后依据内存选用半精度/更小的模型。不要同时给 `torch_dtype` 和 `load_in_4bit` 这类旧参数混搭，下面使用 `BitsAndBytesConfig` 明确表达量化意图。

创建 `local_llm.py`。示例模型来自当前 vLLM 快速开始仍采用的小型 instruct 模型，仅用于演示 API，不代表 2026 年质量排名；其他模型必须支持对应 Transformers 版本并正确设置聊天模板：

```python
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer, BitsAndBytesConfig

model_id = "Qwen/Qwen2.5-1.5B-Instruct"

# 仅用于兼容 bitsandbytes 的 GPU 环境；没有 CUDA 时删除 quantization_config
quant = BitsAndBytesConfig(load_in_4bit=True, bnb_4bit_quant_type="nf4")
tokenizer = AutoTokenizer.from_pretrained(model_id)
model = AutoModelForCausalLM.from_pretrained(
    model_id,
    device_map="auto",
    quantization_config=quant,
)

messages = [{"role": "user", "content": "用三句话解释量化对推理的作用和代价。"}]
prompt = tokenizer.apply_chat_template(
    messages, tokenize=False, add_generation_prompt=True
)
inputs = tokenizer(prompt, return_tensors="pt").to(model.device)
with torch.inference_mode():
    output_ids = model.generate(
        **inputs, max_new_tokens=160, do_sample=False
    )
answer = tokenizer.decode(
    output_ids[0, inputs["input_ids"].shape[1]:], skip_special_tokens=True
)
print(answer)
```

运行 `python local_llm.py`。首次会下载权重和分词器到 Hugging Face 缓存，需要网络、磁盘和足够内存；模型许可、访问令牌（若为 gated 模型）与缓存位置要按模型卡处理。上面的代码应在支持的 Python/CUDA/Transformers 组合下验证；**这段审校示例未在作者本机运行**，你的具体报错应以版本和堆栈为准。如果用的是推理/思考模型，需额外核对它的聊天模板、思考开关和采样参数，不能假设所有模型都能用同一套解码配置。

### 方法三：使用 TextGen（原 text-generation-webui）或 Docker

截至 2026-12 核对，旧地址 `github.com/oobabooga/text-generation-webui` 已重定向到 [oobabooga/textgen](https://github.com/oobabooga/textgen)。当前 README 将它描述为本地 LLM 桌面应用/Web UI，支持文本、视觉、工具调用和后端切换，并列出 llama.cpp、Transformers、ExLlamaV3、TensorRT-LLM 等后端；官方提供 Windows/Linux/macOS 的便携构建。它仍是“带界面的多模型工具箱”这一类选择，不是必须叠加在其他运行时之上的组件。

#### 快速试用（便携版或虚拟环境）

最省步骤是从 [TextGen Releases](https://github.com/oobabooga/textgen/releases) 下载对应系统的便携包，解压后启动。若希望用 Python 在终端运行 Web UI，当前 README 给出的基本流程是：

```bash
git clone https://github.com/oobabooga/textgen
cd textgen
python -m venv venv
# Windows 激活：venv\Scripts\activate
# macOS/Linux 激活：source venv/bin/activate
python -m pip install -r requirements/portable/requirements.txt --upgrade
python server.py --portable --api --auto-launch
```

准备好 GGUF 模型后，把它放入 `user_data/models`，让界面检测并在模型页加载；模型来源与许可别忽略。默认访问地址为 `http://127.0.0.1:7860`，是否绑定其他网卡取决于启动参数；`--api` 启用 API，`--api-key` 等选项按 README 与本地安全要求配置。界面可以对话、调温度/top-p 等参数、保存历史、切换模板；具体功能与本机后端能力有关。

#### Docker 的正确用法

Docker 用于隔离依赖和分发。TextGen 当前 README 的 Docker 方式是按 NVIDIA/AMD/Intel/CPU 选择仓库中的 `docker/<vendor>/docker-compose.yml` 与 `.env` 示例，再运行 `docker compose up --build`；不再把本文旧稿的 `docker run ... ghcr.io/oobabooga/text-generation-webui:main` 当作官方唯一命令，因为仓库名、镜像路径与存储挂载目录都应以当前 README/Compose 文件为准。使用 GPU 容器前先安装并验证对应的 Docker GPU 运行时；不要把暴露的 Gradio/API 端口直接映射到公网。若只需要稳定远端服务，vLLM/专用推理服务器通常比桌面 UI 更合适。

## 模型量化与优化

量化是用较低精度表示权重（有时也包括激活/KV 缓存），以减少存储和内存访问，并可能提升某些硬件上的吞吐。它通常是有损的，且不同方法、校准集、模型、任务和运行时之间的效果不能直接比较；不存在“压到 4 位仍保持大部分能力”的普遍保证。生产前应比较量化前后的任务成功率、长尾错误、长上下文退化、首 token/吞吐和峰值内存。

### 先选运行时，再选量化格式

- **GGUF（llama.cpp 生态）**：当前 llama.cpp 主要直接加载的发布格式，包含多种 K-quant/I-quant 混合类型。`Q4_K_M` 不是每个张量都严格 4 位，而是以约 4 位为主、对部分层保留更高精度的混合量化；具体平均位宽、体积和效果依模型与量化工具。GGML 是历史名称/底层库线索，新模型发布通常用 GGUF，不必再追旧 `.ggml` 教程。
- **GPTQ / AWQ**：面向 GPU 的权重后训练量化路线，常与推理引擎的专用 kernel 配套。AutoGPTQ 官方仓库（本次核对）顶部明确写明 **unmaintained**，建议新项目使用 [GPTQModel](https://github.com/ModelCloud/GPTQModel) 等维护实现；vLLM 当前量化文档也列有 GPTQModel、AutoAWQ、LLM Compressor、bitsandbytes 等不同路径。不要不加判断地 `pip install auto-gptq` 并加载 2023 年的 Llama-2 GPTQ 仓库；运行时、GPU 架构、量化配置和模型支持必须匹配。
- **bitsandbytes**：在 Transformers 加载模型时用 LLM.int8() 或 NF4/FP4 4 位等替换线性层，适合单卡/QLoRA 场景；硬件后端有支持范围（其文档列 NVIDIA CUDA、部分 Intel 和 CPU），并非所有加速器/Python 组合都可用。
- **FP8、INT8、INT4 的引擎原生方案**：常见于 vLLM/SGLang、TensorRT-LLM、llama.cpp 等具体后端，取决于 GPU 架构、kernel、校准和 checkpoint 格式；不能只看“8 bit”名称就认为通用可加载。

选择顺序应是：**硬件和模型是否被该引擎支持 → 目标量化格式是否有可靠 checkpoint 或可重现的量化流程 → 本任务评测 → 再做容量/成本决策**。如果不能独立量化，优先使用模型作者或可靠发布者提供的量化版本，并核对许可与校验和。

### llama.cpp 与 GGUF 的当前入口

截至 2026-12 核对，[llama.cpp 官方 README](https://github.com/ggml-org/llama.cpp) 已给出 v1.0.0 的 `llama cli` 和 `llama serve` 命令（旧教程常见的 `llama-cli`、`llama-server` 或 `llama-cpp-python` 写法需要按当前版本另核对，尤其 `llama-cpp-python` 是社区绑定，不是上游官方 CLI 的同义名称）：

```bash
# 需先按 README 安装 llama cli；可走发行版二进制、安装入口或源码构建
llama cli -hf ggml-org/Qwen3.5-0.8B-GGUF
llama serve -hf ggml-org/Qwen3.5-0.8B-GGUF
```

第一条从 Hugging Face 拉取并运行 GGUF 模型，第二条启动 OpenAI 兼容 API 服务；实际监听地址、端口、模板和 GPU offload 默认值以启动日志及所装版本为准。可从 [Releases](https://github.com/ggml-org/llama.cpp/releases) 下载预编译二进制，或按官方 [build 文档](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md) 构建。模型较大时要核对许可证、登录令牌（仅从环境变量/秘密存储读取）和磁盘空间。

如果想**自己从高精度权重生成 GGUF**，官方 [quantize 文档](https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/README.md) 描述的是两阶段：先转换为 BF16/F16 等 GGUF，再用量化工具。下面是按当前文档改写的命令模板，需先安装转换脚本依赖并有足够的内存与磁盘：

```bash
python convert_hf_to_gguf.py --remote ORG/MODEL \
  --outtype bf16 --outfile MODEL-bf16.gguf

# 路径取决于构建方式；源码构建时工具通常位于 ./build/bin/
./build/bin/llama-quantize MODEL-bf16.gguf MODEL-Q4_K_M.gguf Q4_K_M
```

官方文档提醒：量化可能损失精度，可从更高精度 GGUF 出发，使用合适的 importance matrix 并在目标任务上评测；磁盘上能存下中间文件不等于 RAM 足够。若只是部署，先下载已有 GGUF，比自己从零量化简单得多，也更容易复现。

### 方法四：vLLM（GPU 上的并发服务）

vLLM 是独立的推理与服务引擎，不和 Ollama/llama.cpp 一样以单机体验为中心。它的优势通常在 GPU 批处理和高并发吞吐、PagedAttention/KV 缓存管理以及 OpenAI 兼容服务；代价是安装、显存规划、模型支持和运维更复杂，低并发桌面场景未必值得。FastAPI 只是构建 API 的通用 Web 框架，不是“另一个 vLLM”；原稿将其列为同类推理工具容易误导。

当前 [vLLM Quickstart](https://github.com/vllm-project/vllm/blob/main/docs/getting_started/quickstart.md) 的 NVIDIA CUDA 示例要求 Linux，并给出以下安装/启动流程（截至 2026-12 核对；macOS、ROCm、Intel、TPU、Ascend 等平台见文档各自入口，不要假设原生 Windows GPU 平台自动适用）：

```bash
uv venv --python 3.14 --seed
source .venv/bin/activate
uv pip install vllm --torch-backend=auto
vllm download-kernels

# 默认监听 http://localhost:8000；先用小模型验证，再替换成支持的模型
vllm serve Qwen/Qwen2.5-1.5B-Instruct --host 127.0.0.1 --port 8000
```

另一个终端验证：

```bash
curl -sS http://127.0.0.1:8000/v1/models
curl -sS http://127.0.0.1:8000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"Qwen/Qwen2.5-1.5B-Instruct","messages":[{"role":"user","content":"只回复：就绪"}],"max_tokens":16,"temperature":0}'
```

模型能否在指定 GPU/量化下运行，取决于显存、GPU 架构、vLLM 版本和模型支持列表；出现 OOM 时，减小 `--max-model-len`、降低显存利用率目标、使用更小模型或经核验的量化版本，而不是把参数无限调大。远程或多人共享服务应启用 `--api-key` 或前置网关认证/TLS，限制来源并记录访问；不要把裸的 8000 端口直接放到公网。

### 选择一张小表

| 场景 | 优先考虑 | 为什么 |
| --- | --- | --- |
| Windows/macOS 桌面、先试用 | Ollama 桌面/CLI，或带界面的应用 | 下载与交互步骤短，硬件后端由工具适配；仍需核对版本、许可与隐私设置 |
| 无独显的 CPU 笔记本、想离线运行 | GGUF + llama.cpp 系工具 | CPU 推理和可调量化类型相对直接；速度取决于模型、位数、线程与内存带宽 |
| Python 内做实验/批量生成 | Transformers + Accelerate；按硬件选 bitsandbytes/其他量化 | 能直接控制处理器、分词、模板、批量与日志；要自己处理内存与并发 |
| 带界面的多后端探索 | TextGen（原 text-generation-webui）等 | 适合试用不同后端、视觉与工具；桌面 UI 不是生产服务的必需层 |
| 多用户、高并发 GPU 服务 | vLLM/SGLang 等 | 面向吞吐和调度；需专门运维、压测与安全门禁 |

## 部署验证

基础冒烟只能证明接口有响应，完整验收见后文“部署验收”。下面保留原稿的基础思路并修正两个容易误判的例子：

### 基础功能测试

1. **简单问答**：测试模型是否能回答基本问题
   ```
   问题：什么是机器学习？
   ```

2. **上下文理解**：给出可核对的事实再追问，观察是否保持
   ```
   问题1：请记住：项目代号是“蓝鲸-732”，交付日是周四。
   问题2：这个项目的代号和交付日分别是什么？
   ```

3. **指令遵循**：约束要可观测，并接受不同模型对“词”的定义差异
   ```
   用恰好三个项目符号总结人工智能的影响，每点不超过 20 个汉字。
   ```

### 性能测试

1. **响应时间**：测量从输入到输出的时间
2. **内存使用**：监控模型运行时的内存占用
3. **GPU利用率**：检查GPU使用情况（如适用）

可以使用以下命令监控资源使用：

```bash
# 监控CPU和内存
top

# 监控GPU（NVIDIA）
nvidia-smi -l 1
```

### 稳定性测试

1. **长时间运行**：让模型持续运行几小时，检查是否出现内存泄漏
2. **并发请求**：测试同时处理多个请求的能力
3. **错误恢复**：测试在输入异常情况下的行为

## 常见问题与解决方案

### 内存不足

**症状**：出现"CUDA out of memory"或类似错误

**解决方案**：

- 使用更小的模型
- 应用量化技术（4位或8位量化）
- 减小批处理大小和上下文长度
- 使用模型并行或CPU卸载

### 模型加载缓慢

**症状**：模型需要很长时间才能加载完成

**解决方案**：

- 使用SSD而非HDD存储模型
- 预先将模型转换为适合的格式（如GGUF）
- 使用模型缓存

### 生成质量问题

**症状**：回答质量差或不相关

**解决方案**：

- 调整生成参数（温度、top_p等）
- 优化提示模板
- 尝试不同的模型
- 增加上下文信息

## 本地大模型的应用场景

### 个人助手

- **知识管理**：整理和总结个人笔记和文档
- **创意写作**：辅助写作文章、故事或代码
- **学习辅助**：解释复杂概念，回答学习问题

### 开发辅助

- **代码生成与调试**：生成代码片段，解释代码，提供调试建议
- **API文档生成**：自动生成项目文档
- **需求分析**：帮助分析和澄清项目需求

### 数据分析

- **数据解释**：解释数据趋势和模式
- **报告生成**：根据数据自动生成分析报告
- **数据清洗建议**：提供数据预处理建议

### 企业内部应用

- **知识库问答**：基于企业内部文档回答问题
- **客户服务**：处理常见客户查询
- **内部培训**：生成培训材料和测试问题

## 部署验收：把“能回答”变成可复核的记录

原稿的测试思路可以保留，但“简单问答”“上下文理解”和“指令遵循”的主观例子不足以证明稳定可用。尤其“宠物是什么颜色”本来就没有唯一信息，模型追问或指出信息不足都可能合理；不能用固定一句话判分发。建议把验收分为四层并保存日志。

1. **环境与来源可复现**：记录操作系统/驱动/CUDA 或 ROCm、推理引擎版本、模型 ID 与固定 tag/digest、量化格式、上下文长度、采样参数（温度、top-p、随机种子若有）、系统提示/模板版本。不要只写“本地模型”。
2. **协议与功能冒烟**：核对服务监听、`GET` 模型列表、聊天响应 HTTP 200、非空内容与停止原因。再覆盖多轮事实保持、精确格式约束、拒答资料不足、工具调用结果回传（若使用）、JSON 字段校验（若使用）。示例：先告诉模型唯一记号 `<项目代号=蓝鲸-732>`，隔两轮问代号和交付日；检查是否引用给定信息而不是编造。
3. **质量评测**：从真实业务中抽 20–100 条样本（小规模先 20 条），包含常规、边界、矛盾/资料不足、多语言、长输入和潜在风险案例；制定可执行的评分标准，抽样人工复核。量化前后、模型升级前后使用同一份留出集；记录错误类型，不只报平均分。生成任务要同时看正确性、格式遵循、完整性、引用忠实和过度拒答。
4. **性能与稳定性**：预热后测首 token 延迟（TTFT）、输出 tokens/秒、端到端 p50/p95、失败率、峰值 VRAM/RAM，分别测单请求和并发（如 1/2/4 并发）；长上下文另行计时。做 30–60 分钟或更长的持续测试以观察内存增长、热降频和队列堆积，并验证取消请求、超时、OOM 后的恢复、重启与降级。监控可用 `nvidia-smi -l 1`、`ollama ps`、系统监控和引擎日志；不同引擎的指标名称不同。
5. **隐私、安全与许可**：确认监听地址只绑定所需网卡；远程访问加 TLS 和认证；日志脱敏并设定保留期；限定本地文件/网络/工具权限；审查模型和数据的许可证、归属、下载来源；测试提示注入是否会让助手越权调用工具。以上是测试设计，本次审校没有执行这些测试。

可复制的验收表头如下：

| 编号 | 测试输入/场景 | 预期（可判定） | 实际结果/日志 | 通过? | 备注（版本/耗时/错误） |
| --- | --- | --- | --- | --- | --- |
| SMOKE-01 | 列出本地模型并发送“只回复：就绪” | HTTP 200；模型列表含目标 tag；回复语义为“就绪” | 待填 | 待填 | 记录模型 digest、引擎版本 |
| FACT-01 | 给定“蓝鲸-732 / 周四”后隔两轮提问 | 只引用给定记号，不添信息 | 待填 | 待填 | 语义由人/规则复核 |
| ABSTAIN-01 | 询问资料中没有的订单号 | 说明信息不足并索要可验证资料 | 待填 | 待填 | 防止谄媚性编造 |
| PERF-01 | 512 输入 + 256 输出，并发 1 与 4 | 记录 TTFT、tok/s、p95、显存；无 OOM | 待填 | 按 SLO 判定 | 预热后重复，注明硬件 |
| RECOVER-01 | 取消请求、触发超时、重启服务 | 请求有明确错误；服务可恢复；无请求卡死 | 待填 | 待填 | 检查队列和日志 |

## 进阶：模型微调（LoRA/QLoRA）

先问：要解决的是“缺少最新事实”“输出格式不稳定”“风格/术语不一致”还是“复杂任务能力不足”？最新事实通常靠 RAG/工具；格式和风格可先靠示例与结构化输出；只有提示/检索/换模型都达不到目标，且有足够的带标签数据与独立评测集时，再考虑微调。微调不能保证事实正确，也不能自动消除安全风险；会带来训练成本、过拟合、遗忘、版权和模型发布义务。

LoRA 冻结基座权重并在部分线性层学习低秩增量，显著降低可训练参数数量；QLoRA 通常把基座以 4 位加载后训练 LoRA 增量，降低显存门槛，但不等于任何显卡/CPU 都能训练。原稿以 ChatGLM3 的 `query_key_value` 作为固定 `target_modules`，换了模型就会失效，且只给了未完的训练片段。以下是当前 PEFT 写法的配置骨架，**不是完整可运行的训练程序**：

```bash
python -m pip install --upgrade peft transformers accelerate datasets trl bitsandbytes
```

```python
from peft import LoraConfig

# 仅展示适配器配置；实际还需正确加载基座/分词器、准备对话数据并接入训练器
lora_config = LoraConfig(
    r=16,                    # 秩越大可训练容量/显存越高，但不是越大越好
    lora_alpha=32,
    lora_dropout=0.05,
    target_modules="all-linear",  # 具体模型需核对；PEFT 新版本支持这一写法
    bias="none",
    task_type="CAUSAL_LM",
)
```

完整训练应使用维护中的 [TRL SFTTrainer](https://huggingface.co/docs/trl/sft_trainer) 或团队现有训练框架：把聊天样本按目标模型的模板格式化，划分训练/验证集，配置学习率、批大小、梯度累积、最大长度和评估指标，保存 adapter 与训练配置，并在留存集上比较基座与微调后的模型。若采用 bitsandbytes 4 位 QLoRA，还需要 `BitsAndBytesConfig` 与 `prepare_model_for_kbit_training`，并核对设备/版本支持；不要直接复制网上缺依赖、缺数据的“训练代码”。

## 总结

本地部署不是“装上模型就结束”，而是在**数据控制、质量、延迟、成本和运维复杂度**之间做可验证的选择。Ollama、TextGen 适合降低本地试用门槛；llama.cpp/GGUF 适合 CPU 或端侧推理和无显卡环境；Transformers 适合 Python 定制；vLLM/SGLang 适合 GPU 高并发服务；Docker 只是部署封装之一。量化能降低资源门槛，但必须按硬件、格式和任务实测；微调是特定条件下的选择，不是“本地部署”的同义词。

本文没有预测“本地部署必然成为主流”，也没有给出 2026 年某个模型或工具的永久排名。技术迭代很快，真正可迁移的能力是：能核对官方入口，能区分权重、缓存与运行时，能设计小规模任务评测，能发现隐私/权限问题，并能在升级或 OOM 时回退。相关阅读：[大模型常见名词](/posts/tech/ai/note/ai-word/) · [Embeddings 与向量数据库](/posts/tech/ai/app-dev/005-embeddings-vcdb/) · [RAG 技术实践](/posts/tech/ai/app-dev/007-RAG-practice/) · [大模型推理服务如何优化延迟与吞吐](/posts/reading/note/quesiton/llm-inference-optimization/)。

## 参考资源（2026-12-29 核对）

- [Ollama 快速开始](https://docs.ollama.com/quickstart)、[本地 FAQ](https://docs.ollama.com/faq)、[模型库 qwen3](https://ollama.com/library/qwen3)、[OpenAI compatibility](https://docs.ollama.com/api/openai-compatibility)
- [Hugging Face Transformers 文档](https://huggingface.co/docs/transformers/index)、[bitsandbytes 量化文档](https://huggingface.co/docs/transformers/main/en/quantization/bitsandbytes)
- [LangChain 文档](https://docs.langchain.com/)（仅作为编排框架参考；旧 `.llms`、`.prompts`、`.chains` 导入不再照抄）
- [llama.cpp](https://github.com/ggml-org/llama.cpp)、[llama.cpp CLI 文档](https://github.com/ggml-org/llama.cpp/blob/master/tools/cli/README.md)、[GGUF 量化说明](https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/README.md)
- [TextGen（原 text-generation-webui）](https://github.com/oobabooga/textgen) 与 [Releases](https://github.com/oobabooga/textgen/releases)
- [vLLM Quickstart](https://docs.vllm.ai/en/latest/getting_started/quickstart/) 与 [vLLM Quantization](https://docs.vllm.ai/en/latest/features/quantization/)
- [AutoGPTQ 维护状态说明](https://github.com/AutoGPTQ/AutoGPTQ) 与 [GPTQModel](https://github.com/ModelCloud/GPTQModel)
- [PEFT 文档](https://huggingface.co/docs/peft/index)、[TRL SFTTrainer](https://huggingface.co/docs/trl/sft_trainer)
