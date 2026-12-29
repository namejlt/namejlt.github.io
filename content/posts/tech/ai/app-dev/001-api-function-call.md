---
title: "AI 应用开发-001 API Function Call"
date: 2025-05-20T09:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/AI/应用开发"]
tags: ["AI", "应用开发", "大模型"]
---

## 概述

AI应用开发最基础的是如何调用大模型API，以及如何使用Function Call机制。在这一阶段中，学习者将学习如何使用Python调用大模型API，例如使用DashScope平台完成情感分析、表格提取等任务，同时理解Function Call机制在工具调用中的关键作用。

**截至 2026-12 核对。** 本文的接口示例按当时官方文档更新；模型、地域与 SDK 仍会继续演进，运行前请以文末来源为准。以下代码没有在本次审校中调用真实付费服务；涉及密钥的片段只做了静态检查。

MCP 的全称是 **Model Context Protocol（模型上下文协议）**，不是“多智能体协作协议”。Function Calling 主要规范模型如何提出一次工具调用；MCP 规范 Host/客户端与 Server 如何发现工具、资源和提示词并交换消息。两者处在不同层，MCP 也不是 Function Calling 的替代品或多个智能体之间的协调协议。

应用开发基本也解决了大模型的几个薄弱点，包括：

- 上下文记忆能力
- 最新信息获取能力
- 专业领域知识能力

“2025 年趋势主要是 Agent 开发”是写作时的观察，不宜当成长期预测。工程上更可靠的做法是：先做可验证的单轮调用与工具闭环，再增加记忆、规划和多步自主性。

## 零、大模型历史和定义

### 大模型的历史发展

#### 1. 早期基础（2017年之前）

- 传统神经网络时代
- Word2Vec、GloVe等词向量模型
- 注意力机制的提出

#### 2. Transformer革命（2017）

- Google发布Transformer架构论文
- 自注意力机制带来突破性进展
- 为大规模语言模型奠定基础

#### 3. 预训练模型时代（2018-2019）

- BERT的出现开启预训练时代
- GPT-1展示生成式模型潜力
- RoBERTa等模型不断优化性能

#### 4. 规模化时代（2020-2022）

- GPT-3展示大规模语言模型能力
- PaLM、BLOOM等超大规模模型涌现
- 中文模型百川、文心等快速发展

#### 5. 多模态融合时代（2022至今）

- GPT-4开启多模态理解新纪元
- Claude等展示更强的推理能力
- 国内外大模型百花齐放

### 大模型的定义

#### 核心特征

1. **规模巨大**
   - 参数量通常在十亿级以上(人脑250万亿)
   - 训练数据规模庞大
   - 计算资源需求高

2. **架构特点**
   - 基于Transformer架构
   - 采用自注意力机制
   - 多层深度神经网络

3. **能力表现**
   - 强大的自然语言理解能力
   - 上下文学习能力
   - 零样本/少样本学习能力
   - 指令跟随能力

#### 主要类型

1. **基础模型**
   - 通用知识储备
   - 基础语言理解能力
   - 作为下游任务基础

2. **领域专用模型**
   - 特定领域知识深化
   - 专业任务优化
   - 垂直场景应用

3. **多模态模型**
   - 文本、图像理解
   - 跨模态转换能力
   - 多模态协同推理

#### 应用特点

1. **通用性**
   - 适应多种任务场景
   - 迁移学习能力强
   - 知识泛化能力好

2. **可扩展性**
   - 支持微调优化
   - 能力边界可拓展
   - 应用场景丰富

3. **交互性**
   - 自然语言交互
   - 上下文理解准确
   - 响应合理连贯

总而言之，大模型是通过预训练-微调范式，结合监督学习、自监督学习和强化学习等方式，利用大规模数据和计算资源，实现对人类语言的深度理解和生成能力。其核心是基于Transformer架构的注意力机制，通过学习上下文的概率分布来预测下一个token，从而实现语言理解、生成、推理等多方面能力。

## 一、API 使用

大模型是调用的核心，它有其调用规范，最具影响力的API规范是OpenAI的API规范，它的API规范是基于HTTP协议的，使用JSON格式的数据进行交互。

主要参数规范：

- 输入：`messages`（system/user/assistant/tool 角色）、`tools`、`temperature`/`top_p` 等；推理模型可能忽略或限制采样参数。
- 输出：`choices[].message`、`finish_reason`、`usage`；流式响应把内容拆成多个 delta，需要客户端拼接。
- 功能：`stream`、工具调用（OpenAI 兼容接口通常叫 `tools`/`tool_calls`）、结构化输出等，具体支持情况随模型而变。

其他厂商都在一定程度上参考和兼容这一规范，但同时也会根据自身特点进行创新和扩展。这种"兼容+创新"的方式，既保证了生态的统一性，又推动了接口能力的持续进化。

API使用基本按照入参规范调用即可，相关平台已经提供了SDK，开发者可以直接使用。

API 通常以 HTTPS + JSON 提供。下面改用百炼的 OpenAI 兼容 Chat Completions 接口：SDK 负责协议封装，但 API Key、地域与 BASE_URL 必须匹配。2026-12 官方文档推荐北京业务空间使用 `https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/compatible-mode/v1`；旧域名仍可用。下面的 `DASHSCOPE_WORKSPACE_ID` 是业务空间 ID，不是 API Key。

### API 使用 代码示例

#### 舆情分析示例

- 定义大模型角色
- 定义用户输入
- 调用大模型API
- 解析API返回结果

```python
import logging
import os

from openai import OpenAI

logging.basicConfig(level=logging.INFO, format="%(asctime)s - %(levelname)s - %(message)s")


def get_client() -> OpenAI:
    api_key = os.environ["DASHSCOPE_API_KEY"]  # 未配置时立即失败，不发送占位密钥
    workspace_id = os.environ["DASHSCOPE_WORKSPACE_ID"]
    return OpenAI(
        api_key=api_key,
        base_url=f"https://{workspace_id}.cn-beijing.maas.aliyuncs.com/compatible-mode/v1",
        timeout=20.0,
        max_retries=2,
    )


def analyze_sentiment(review: str) -> str:
    completion = get_client().chat.completions.create(
        model=os.getenv("MODEL", "qwen-plus"),
        temperature=0,
        messages=[
            {"role": "system", "content": "判断评论针对产品体验的情感。只输出：正向、负向、中性、无关之一；无法判断时输出无关。"},
            {"role": "user", "content": review},
        ],
    )
    if not completion.choices:
        raise RuntimeError("模型未返回 choices")
    content = (completion.choices[0].message.content or "").strip()
    allowed = {"正向", "负向", "中性", "无关"}
    return content if content in allowed else "无关"


if __name__ == "__main__":
    for review in ["这款音效特别好。", "功能有些少啊"]:
        logging.info("%s -> %s", review, analyze_sentiment(review))
```

下方是 2025-05-20 的旧 SDK 运行快照，仅用于对照当时日志，不是上面代码的当前运行结果：

```shell
2025-05-20 09:41:16,778 - INFO - 评论: '这款音效特别好 给你意想不到的音质。' -> 分析结果: 正向
2025-05-20 09:41:17,206 - INFO - 评论: '你谁啊？为什么在这' -> 分析结果: 中性
2025-05-20 09:41:17,794 - INFO - 评论: '淘宝是一个平台' -> 分析结果: 中性
2025-05-20 09:41:18,332 - INFO - 评论: '京东外卖和美团pk，京东给五险一金，美团没有' -> 分析结果: 正向
2025-05-20 09:41:18,927 - INFO - 评论: '功能有些少啊' -> 分析结果: 负向
```

#### 图片生成示例

- 调用多模态大模型接口
- 入参：prompt、negative prompt、n、size等
- 解析API返回结果

模型名已从写作时的 `wanx2.1-t2i-turbo` 更新为截至 2026-12 官方文档列出的 `wan2.2-t2i-flash`。需要真实的百炼 API Key 和可计费账号；输出 URL 通常有时效，示例下载到当前目录，生产代码还应校验 Content-Type、大小和文件名。

```python
from http import HTTPStatus
from urllib.parse import urlparse, unquote
from pathlib import PurePosixPath
import requests
from dashscope import ImageSynthesis
import os


def extract_filename_from_url(url: str) -> str:
    """从图片 URL 中提取文件名"""
    path = urlparse(url).path
    decoded_path = unquote(path)
    return PurePosixPath(decoded_path).parts[-1]


prompt = "电影画质，明亮，一间有着精致窗户的花店，漂亮的木质门，摆放着花朵"
negative_prompt = "人物"

print('----sync call, please wait a moment----')
rsp = ImageSynthesis.call(
    api_key=os.environ["DASHSCOPE_API_KEY"],
    model="wan2.2-t2i-flash",
    prompt=prompt,
    negative_prompt=negative_prompt,
    n=1,
    size='1024*1024'
)

print('response: %s' % rsp)

if rsp.status_code == HTTPStatus.OK:
    # 检查是否有输出结果
    if hasattr(rsp.output, 'results') and isinstance(rsp.output.results, list):
        for result in rsp.output.results:
            try:
                file_name = extract_filename_from_url(result.url)
                file_path = os.path.join('.', file_name)

                print(f'Downloading image to {file_path}...')
                response = requests.get(result.url, timeout=10)
                response.raise_for_status()  # 检查 HTTP 错误状态码

                with open(file_path, 'wb') as f:
                    f.write(response.content)
            except requests.exceptions.RequestException as e:
                print(f"Failed to download image from {result.url}: {e}")
    else:
        print("No results found in the response.")
else:
    print('sync_call Failed, status_code: %s, code: %s, message: %s' %
          (rsp.status_code, rsp.code, rsp.message))

```

运行结果：
![flower](/imgs/tech/ai/app-dev/flower.png)

## 二、Function Call

Function Calling / Tool Calling 是模型与外部能力协作的接口：开发者把工具名称、说明和 JSON Schema 发给模型，模型可以返回“建议调用哪个工具、参数是什么”，**模型不执行函数**。应用解析参数、做业务校验、调用自己的函数，再把结果作为工具消息交回模型。

它能接入实时信息和业务系统，但可用性取决于工具是否可靠、Schema 是否清楚以及应用是否正确校验。它不是让模型获得任意执行权限，也不自动带来安全：工具参数来自不可信模型输出，必须按用户权限和业务规则重新检查。

Function Call 机制的核心思想是：

1. **声明工具**：应用提供名称、用途、参数 Schema，以及该工具是否需要审批。
2. **模型提出调用**：响应中的 `tool_calls` 包含工具名、参数字符串和唯一 `id`；它可能一次提出多个调用，也可能不调用。
3. **应用执行**：校验 JSON、类型和权限，执行真实函数；写操作还要幂等键、审批和审计。未知工具、非法参数和超时应作为可读错误回传，而不是直接执行。
4. **回填再生成**：为每个调用追加一条 `role="tool"` 的消息，带上对应的 `tool_call_id`，再请求模型；循环直到没有新的工具调用或达到最大轮数。

Function Call 机制的优点包括：

- **可组合**：同一套模型接口可以连接搜索、计算、查询等不同能力；接口清单一变，模型上下文也随之变化，需要评测工具选择率。
- **可追溯**：保留调用 id、参数、结果和用户身份，能够定位错误；但不能仅凭模型选择了工具就信任参数。
- **边界清晰**：模型只提出调用，真正权限由外部系统控制；外部内容可能包含间接提示注入，不能把检索文档当系统指令。

Function Call 机制的应用场景包括：

- **任务自动化**：AI 模型可以根据需要调用外部函数，从而实现自动化的任务。
- **插件系统**：AI 模型可以调用外部函数，从而实现插件系统，从而实现自定义的功能。
- **集成其他系统**：AI 模型可以调用外部函数，从而实现与其他系统的集成。

### Function Call 代码示例

#### 天气查询示例

- 定义查询天气函数（从高德API获取）
- 定义用户输入
- 调用大模型API（传入function定义）
- 大模型会根据情况决定是否调用函数
- 调用函数获取结果
- 大模型根据函数结果生成最终结果

#### 2026-12 推荐写法：OpenAI 兼容 `tools`

以下完整片段使用 `tools` → `tool_calls` → `role="tool"` 的新式消息协议，并循环处理一次或多次工具调用。真实运行需要配置百炼 API Key/业务空间 ID 以及高德 Web 服务 Key；本次审校未执行联网天气请求。模型名可用 `MODEL` 覆盖，须选择账号和地域中支持 Function Calling 的型号。

```python
import json
import logging
import os

import requests
from openai import OpenAI

logger = logging.getLogger(__name__)
client = OpenAI(
    api_key=os.environ["DASHSCOPE_API_KEY"],
    base_url=f"https://{os.environ['DASHSCOPE_WORKSPACE_ID']}.cn-beijing.maas.aliyuncs.com/compatible-mode/v1",
    timeout=20.0,
    max_retries=2,
)

TOOLS = [{
    "type": "function",
    "function": {
        "name": "get_current_weather",
        "description": "查询中国城市当前实况天气；只读、无副作用。",
        "parameters": {
            "type": "object",
            "properties": {"location": {"type": "string", "description": "城市名，如 上海市"}},
            "required": ["location"],
            "additionalProperties": False,
        },
    },
}]


def get_current_weather(location: str) -> dict:
    key = os.environ["AMAP_API_KEY"]
    geo = requests.get(
        "https://restapi.amap.com/v3/config/district",
        params={"key": key, "keywords": location, "subdistrict": 0, "output": "JSON"},
        timeout=10,
    )
    geo.raise_for_status()
    data = geo.json()
    if data.get("status") != "1" or not data.get("districts"):
        raise ValueError(f"找不到行政区：{location}；高德返回：{data.get('info')}")
    adcode = data["districts"][0]["adcode"]
    weather = requests.get(
        "https://restapi.amap.com/v3/weather/weatherInfo",
        params={"key": key, "city": adcode, "extensions": "base", "output": "JSON"},
        timeout=10,
    )
    weather.raise_for_status()
    payload = weather.json()
    if payload.get("status") != "1" or not payload.get("lives"):
        raise ValueError(f"高德未返回实况天气：{payload.get('info')}")
    return payload["lives"][0]


def run_weather(query: str, max_rounds: int = 5) -> str:
    messages = [{"role": "user", "content": query}]
    for _ in range(max_rounds):
        response = client.chat.completions.create(
            model=os.getenv("MODEL", "qwen-plus"), messages=messages, tools=TOOLS, temperature=0
        )
        if not response.choices:
            raise RuntimeError("模型没有返回候选答案")
        message = response.choices[0].message
        if not message.tool_calls:
            return message.content or ""
        messages.append({
            "role": "assistant",
            "content": message.content or "",
            "tool_calls": [
                {"id": call.id, "type": "function", "function": {"name": call.function.name, "arguments": call.function.arguments}}
                for call in message.tool_calls
            ],
        })
        for call in message.tool_calls:
            try:
                arguments = json.loads(call.function.arguments)
                if call.function.name != "get_current_weather" or not isinstance(arguments, dict):
                    raise ValueError("工具名或参数结构不被允许")
                result = get_current_weather(location=arguments["location"])
                content = json.dumps({"ok": True, "data": result}, ensure_ascii=False)
            except (ValueError, KeyError, requests.RequestException) as exc:
                logger.warning("工具调用 %s 失败：%s", call.id, exc)
                content = json.dumps({"ok": False, "error": str(exc)}, ensure_ascii=False)
            messages.append({"role": "tool", "tool_call_id": call.id, "content": content})
    raise RuntimeError("工具调用轮数超限，未生成最终答案")


if __name__ == "__main__":
    print(run_weather("上海的天气怎样？请说明天气更新时间。"))
```

失败模式与取舍：高德返回的 `reporttime` 才是观测时间，不能把请求时间写成实况时间；模型可能重复调用或并行提出多个调用，因此程序记录 `tool_call_id`、设置轮数上限并逐个回填。只读天气查询可自动执行；支付、删除、发信等工具必须由服务端验证用户授权、幂等键和审批状态。Schema 的 `additionalProperties: false` 帮助约束模型，但不是 SQL/XSS/命令注入的替代品。API 错误原文也可能包含内部信息，回传给模型和界面之前应脱敏。

#### 2025 旧版 SDK 示例（历史对照，不建议新项目照抄）

下面保留写作时的 DashScope `functions`/`function_call` 写法，便于读懂旧项目。它不等于上文的 MCP；旧参数在新账号、新模型上是否可用需逐一核对。旧日志的日期与天气值只是当时快照。

```python
import json
import os
import logging

import dashscope
import requests

# 初始化日志
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

# 设置 API Key
dashscope.api_key = os.environ["DASHSCOPE_API_KEY"]
AMAP_API_KEY = os.environ["AMAP_API_KEY"]
amap_api_key = AMAP_API_KEY


def get_current_weather(location, api_key=amap_api_key):
    """
    使用高德地图SDK查询指定位置的天气信息
    :param location: str, 要查询的地点名称或坐标（如 "北京" 或 "116.397428,39.90923"）
    :param api_key: str, 高德地图开发者 API Key
    :return: dict, 包含天气信息的字典；失败时返回 None
    """
    base_url = "https://restapi.amap.com/v3/weather/weatherInfo"
    city_code = get_adcode_by_city_name(location)
    if  not city_code:
        logger.warning("无法获取城市代码")
        return None
    params = {
        "key": api_key,
        "city": city_code,
        "extensions": "base",  # 返回实况天气
        "output": "JSON"
    }

    try:
        response = requests.get(base_url, params=params, timeout=10)
        response.raise_for_status()
        data = response.json()

        if data.get("status") == "1" and isinstance(data.get("lives"), list) and len(data["lives"]) > 0:
            return data["lives"][0]
        else:
            logger.warning("无法获取天气信息: %s", data.get("info", "未知错误"))
            return None
    except requests.RequestException as e:
        logger.error("请求天气数据失败: %s", e)
        return None


def get_response(messages):
    try:
        response = dashscope.Generation.call(
            model='qwen-turbo',
            messages=messages,
            functions=functions,
            result_format='message'
        )
        return response
    except Exception as e:
        logger.error("API调用出错: %s", str(e))
        return None


def run_conversation(query):
    messages = [{"role": "user", "content": query}]

    logger.info(f"第一次请求: {messages}")
    # 第一次响应
    response = get_response(messages)
    if not response or not response.output:
        logger.error("获取响应失败")
        return None
    logger.info(f"第一次响应: {response}")
    message = response.output.choices[0].message
    messages.append(message)

    # Step 2, 判断是否需要调用函数
    if hasattr(message, 'function_call') and message.function_call:
        function_call = message.function_call
        tool_name = function_call['name']
        arguments = json.loads(function_call['arguments'])
        logger.info('arguments=%s', arguments)

        # Step 3, 执行函数调用
        tool_response = get_current_weather(
            location=arguments.get('location'),
        )

        if tool_response is None:
            logger.error("获取天气信息失败")
            return None

        tool_info = {"role": "function", "name": tool_name, "content": json.dumps(tool_response)}
        messages.append(tool_info)

        # Step 4, 获取第二次响应
        logger.info(f"第二次请求: {messages}")
        response = get_response(messages)
        if not response or not response.output:
            logger.error("获取第二次响应失败")
            return None
        logger.info(f"第二次响应: {response}")
        message = response.output.choices[0].message
        return message
    return message

def get_adcode_by_city_name(city_name):
    url = "https://restapi.amap.com/v3/config/district"
    params = {
        "key": amap_api_key,
        "keywords": city_name,
        "subdistrict": 2,
        "output": "JSON"
    }
    try:
        response = requests.get(url, params=params, timeout=10)
        response.raise_for_status()
        data = response.json()

        logger.info(f"获取城市返回结果: {data}")

        if data.get("status") == "1" and data.get("districts"):
            districts = data["districts"][0]
            adcode = districts.get("adcode")
            logger.info(f"获取城市代码成功: {adcode}")
            return adcode
        logger.warning("未找到对应的城市编码")
        return None
    except requests.RequestException as e:
        logger.error("请求城市编码失败: %s", e)
        return None

functions = [
    {
        'name': 'get_current_weather',
        'description': 'Get the current weather in a given location.',
        'parameters': {
            'type': 'object',
            'properties': {
                'location': {
                    'type': 'string',
                    'description': '给出城市名称,类似：深圳市、上海市、北京市'
                }
            },
            'required': ['location']
        }
    }
]

if __name__ == "__main__":

    result = run_conversation("上海的天气怎样")
    if result:
        print("最终结果:", result)
    else:
        print("对话执行失败")

```

运行结果：

```shell
INFO:__main__:第一次请求: [{'role': 'user', 'content': '上海的天气怎样'}]
INFO:__main__:第一次响应: {"status_code": 200, "request_id": "ec1f82a7-19e4-90ec-a081-e92e87ad92b2", "code": "", "message": "", "output": {"text": null, "finish_reason": null, "choices": [{"finish_reason": "function_call", "message": {"role": "assistant", "content": "", "function_call": {"name": "get_current_weather", "arguments": "{\"location\": \"上海市\"}"}}}]}, "usage": {"input_tokens": 205, "output_tokens": 18, "total_tokens": 223, "prompt_tokens_details": {"cached_tokens": 128}}}
INFO:__main__:arguments={'location': '上海市'}
INFO:__main__:获取城市返回结果: {'status': '1', 'info': 'OK', 'infocode': '10000', 'count': '1', 'suggestion': {'keywords': [], 'cities': []}, 'districts': [{'citycode': '021', 'adcode': '310000', 'name': '上海市', 'center': '121.473667,31.230525', 'level': 'province', 'districts': [{'citycode': '021', 'adcode': '310100', 'name': '上海城区', 'center': '121.472644,31.231706', 'level': 'city', 'districts': [{'citycode': '021', 'adcode': '310151', 'name': '崇明区', 'center': '121.397662,31.623863', 'level': 'district', 'districts': []}, {'citycode': '021', 'adcode': '310115', 'name': '浦东新区', 'center': '121.544346,31.221461', 'level': 'district', 'districts': []}, {'citycode': '021', 'adcode': '310116', 'name': '金山区', 'center': '121.341774,30.742769', 'level': 'district', 'districts': []}, {'citycode': '021', 'adcode': '310110', 'name': '杨浦区', 'center': '121.525409,31.259588', 'level': 'district', 'districts': []}, {'citycode': '021', 'adcode': '310109', 'name': '虹口区', 'center': '121.504994,31.264917', 'level': 'district', 'districts': []}, {'citycode': '021', 'adcode': '310106', 'name': '静安区', 'center': '121.447348,31.227718', 'level': 'district', 'districts': []}, {'citycode': '021', 'adcode': '310105', 'name': '长宁区', 'center': '121.424751,31.220537', 'level': 'district', 'districts': []}, {'citycode': '021', 'adcode': '310120', 'name': '奉贤区', 'center': '121.473945,30.918406', 'level': 'district', 'districts': []}, {'citycode': '021', 'adcode': '310118', 'name': '青浦区', 'center': '121.124249,31.15098', 'level': 'district', 'districts': []}, {'citycode': '021', 'adcode': '310113', 'name': '宝山区', 'center': '121.489431,31.405242', 'level': 'district', 'districts': []}, {'citycode': '021', 'adcode': '310107', 'name': '普陀区', 'center': '121.39547,31.249618', 'level': 'district', 'districts': []}, {'citycode': '021', 'adcode': '310117', 'name': '松江区', 'center': '121.227676,31.03257', 'level': 'district', 'districts': []}, {'citycode': '021', 'adcode': '310104', 'name': '徐汇区', 'center': '121.436307,31.188334', 'level': 'district', 'districts': []}, {'citycode': '021', 'adcode': '310101', 'name': '黄浦区', 'center': '121.48442,31.231661', 'level': 'district', 'districts': []}, {'citycode': '021', 'adcode': '310112', 'name': '闵行区', 'center': '121.380857,31.112834', 'level': 'district', 'districts': []}, {'citycode': '021', 'adcode': '310114', 'name': '嘉定区', 'center': '121.265276,31.375566', 'level': 'district', 'districts': []}]}]}]}
INFO:__main__:获取城市代码成功: 310000
INFO:__main__:第二次请求: [{'role': 'user', 'content': '上海的天气怎样'}, Message({'role': 'assistant', 'content': '', 'function_call': {'name': 'get_current_weather', 'arguments': '{"location": "上海市"}'}}), {'role': 'function', 'name': 'get_current_weather', 'content': '{"province": "\\u4e0a\\u6d77", "city": "\\u4e0a\\u6d77\\u5e02", "adcode": "310000", "weather": "\\u5c0f\\u96e8", "temperature": "27", "winddirection": "\\u897f\\u5317", "windpower": "\\u22643", "humidity": "81", "reporttime": "2025-05-20 11:01:07", "temperature_float": "27.0", "humidity_float": "81.0"}'}]
最终结果: {"role": "assistant", "content": "上海市当前的天气情况如下：\n- 天气状况：小雨\n- 温度：27°C\n- 风向：西北风\n- 风力：≤3级\n- 湿度：81%\n\n以上信息更新时间为：2025-05-20 11:01:07。"}
INFO:__main__:第二次响应: {"status_code": 200, "request_id": "ced7a6fb-cb38-9374-a7e0-31999aa6c2b4", "code": "", "message": "", "output": {"text": null, "finish_reason": null, "choices": [{"finish_reason": "stop", "message": {"role": "assistant", "content": "上海市当前的天气情况如下：\n- 天气状况：小雨\n- 温度：27°C\n- 风向：西北风\n- 风力：≤3级\n- 湿度：81%\n\n以上信息更新时间为：2025-05-20 11:01:07。"}}]}, "usage": {"input_tokens": 379, "output_tokens": 81, "total_tokens": 460, "prompt_tokens_details": {"cached_tokens": 0}}}
```

## 三、MCP 使用

**截至 2026-12 核对：** MCP 是 [Model Context Protocol](https://modelcontextprotocol.io/docs/learn/architecture)，最初由 Anthropic 提出，现由开放社区维护。它规定 Host、客户端、Server 如何协商能力并交换上下文，不是“多个智能体协作协议”，也不是 RFC 风格的 REST 工具网关。协议的数据层使用 JSON-RPC，常见传输为本地 stdio 与远程 Streamable HTTP；旧版 HTTP+SSE 传输仍被部分旧客户端支持。

Server 常暴露三类能力：**tools**（可调用动作）、**resources**（可读取数据）和 **prompts**（可复用提示模板）。Host 决定把哪些工具交给模型、何时请求用户同意、如何展示结果。MCP 只规范协议，不负责替服务实现身份认证、租户隔离、参数业务校验或沙箱；远程 HTTP 服务可以使用 OAuth，但部署方仍须配置授权服务器、校验 token audience、限制工具权限。工具提示（annotations）只是给客户端的风险提示，不能替代服务端强制检查。

### 2026-12 Python SDK v2 最小示例

官方 Python SDK v2 的入门接口是 `mcp.server.MCPServer` 和 `mcp.Client`，要求 Python 3.11+；写作时流行的 v1 `FastMCP`/`ClientSession` 写法属于旧接口，升级要读迁移说明。安装：`pip install "mcp[cli]" openai requests`。先保存 `weather_server.py`：

```python
import os
import requests
from mcp.server import MCPServer
from mcp.server.mcpserver.exceptions import ToolError
from mcp.types import ToolAnnotations

mcp = MCPServer("weather", instructions="天气是只读实时数据，请在回答中保留 reporttime。")


@mcp.tool(annotations=ToolAnnotations(read_only_hint=True, open_world_hint=True))
def current_weather(location: str) -> dict:
    """查询中国城市当前实况天气。location 为城市名，例如 上海市。"""
    key = os.environ["AMAP_API_KEY"]
    try:
        geo = requests.get(
            "https://restapi.amap.com/v3/config/district",
            params={"key": key, "keywords": location, "subdistrict": 0, "output": "JSON"},
            timeout=10,
        )
        geo.raise_for_status()
        districts = geo.json().get("districts") or []
        if not districts:
            raise ToolError(f"找不到行政区：{location}")
        live = requests.get(
            "https://restapi.amap.com/v3/weather/weatherInfo",
            params={"key": key, "city": districts[0]["adcode"], "extensions": "base", "output": "JSON"},
            timeout=10,
        )
        live.raise_for_status()
        lives = live.json().get("lives") or []
        if not lives:
            raise ToolError("高德未返回实况天气")
        return lives[0]
    except requests.RequestException as exc:
        # 不让底层异常详情直接外泄；日志记录 request_id 由应用另行实现。
        raise ToolError("天气上游暂不可用，请稍后重试") from exc
```

在该文件目录运行 `mcp run weather_server.py --transport streamable-http`，默认端点为 `http://localhost:8000/mcp`。再运行下面的 Host/客户端示例，它列出 MCP 工具，把名称、说明和 `input_schema` 转成模型可用的函数定义，调用后再把 MCP 结果交回模型。需要真实的百炼和高德密钥；本次审校只做了接口对照与静态检查。

```python
import json
import os
import anyio
import requests
from mcp import Client
from openai import OpenAI

llm = OpenAI(
    api_key=os.environ["DASHSCOPE_API_KEY"],
    base_url=f"https://{os.environ['DASHSCOPE_WORKSPACE_ID']}.cn-beijing.maas.aliyuncs.com/compatible-mode/v1",
    timeout=20.0,
    max_retries=2,
)


async def main() -> None:
    async with Client("http://localhost:8000/mcp", read_timeout_seconds=30) as mcp:
        listed = await mcp.list_tools()
        by_name = {tool.name: tool for tool in listed.tools}
        tools = [{
            "type": "function",
            "function": {
                "name": tool.name,
                "description": tool.description or "",
                "parameters": tool.input_schema,
            },
        } for tool in listed.tools]
        messages = [{"role": "user", "content": "上海现在天气如何？给出观测时间。"}]
        for _ in range(5):
            reply = llm.chat.completions.create(
                model=os.getenv("MODEL", "qwen-plus"), messages=messages, tools=tools, temperature=0
            ).choices[0].message
            if not reply.tool_calls:
                print(reply.content or "")
                return
            messages.append({
                "role": "assistant", "content": reply.content or "",
                "tool_calls": [
                    {"id": c.id, "type": "function", "function": {"name": c.function.name, "arguments": c.function.arguments}}
                    for c in reply.tool_calls
                ],
            })
            for call in reply.tool_calls:
                tool = by_name.get(call.function.name)
                if tool is None:
                    content = "错误：未知工具"
                else:
                    try:
                        args = json.loads(call.function.arguments)
                        if not isinstance(args, dict):
                            raise ValueError("参数必须是对象")
                        result = await mcp.call_tool(tool.name, args)
                        if result.is_error:
                            content = "工具返回错误：" + " ".join(
                                getattr(block, "text", "") for block in result.content
                            )
                        else:
                            content = json.dumps(result.structured_content, ensure_ascii=False)
                    except (json.JSONDecodeError, ValueError):
                        content = "错误：工具参数不是合法 JSON 对象"
                messages.append({"role": "tool", "tool_call_id": call.id, "content": content})
        print("达到调用轮数上限")


if __name__ == "__main__":
    anyio.run(main)
```

验证顺序是：先用 MCP Inspector 或直接 `Client.call_tool` 验证 Server，再接模型。常见失败包括：启动了另一个端口、客户端等待无超时、把参数 Schema 写错导致调用前校验拒绝、工具错误被当成正常文本、上游超时被反复重试写操作。生产部署应记录工具名/调用 id/耗时/结果状态，工具输出脱敏并限制大小，远程服务启用 TLS、OAuth 和来源校验。

### 附：2025 年旧稿归档（以下 REST 实现不是 MCP）

下面保留初稿便于对照，但它把自定义 `POST /mcp/invoke` 且用 `function` 字段分发 REST 路由的做法误称为 MCP；它没有 JSON-RPC、初始化协商、`tools/list`/`tools/call` 或标准传输。下列“智能路由”“Hystrix 兼容”“gVisor 沙箱”“满足 GDPR”等也不是 MCP 协议自动提供的能力，不能作为选型依据。新项目使用上一节的 SDK 示例。

### 旧稿整体架构

MCP 采用 Host—Client—Server 架构；一个 Host 可连接多个 Server。旧稿中的示意图只描述通用调用链，不代表协议规定的路由流程。

![mcp](/imgs/tech/ai/app-dev/mcp.png)

### 核心工作流程

- 上下文请求
主机发起包含语义意图的标准化请求。
- 智能路由
客户端自动选择最优服务端组合。
- 安全访问
Server通过认证机制访问本地/云端资源。
- 上下文组装
多源数据经清洗后形成结构化上下文。
- 响应交付
标准化格式返回LLM可理解的上下文包。

### 技术优势

1. **开发效率提升**
   - 代码生成工具链（OpenAPI 3.0集成）
   - 统一测试框架（支持契约测试）
   - 插件市场生态（NPM风格的包管理）

2. **运行时稳定性**
   - 熔断降级策略（Hystrix兼容）
   - 调用链全链路追踪（OpenTracing支持）
   - 幂等性保障机制（Token桶算法）

3. **安全治理能力**
   - 工具沙箱隔离（基于gVisor/Linux Namespace）
   - 敏感数据过滤（支持正则/规则引擎）
   - 审计日志合规（满足GDPR/等保2.0要求）

### 典型应用场景

1. **企业级智能助手**
   - 多模态工具调用编排
   - 长时记忆会话管理
   - 知识库联动检索

2. **自动化运维系统**
   - 故障诊断工具链集成
   - 工作流自动生成
   - 多系统协同调度

3. **智能体协作网络**
   - 任务分解与分配算法
   - 结果验证与聚合策略
   - 通信协议自适应优化

MCP的创新价值在于构建了大模型与外部系统之间的标准化桥梁，既保留了LLM的灵活性，又赋予了企业级应用所需的可控性、可扩展性和安全性。通过统一的协议规范，开发者可以更高效地构建复杂AI系统，同时降低集成成本和维护难度。

### 旧稿“MCP”代码示例（自定义 REST，请勿当作协议示例）

#### 天气查询示例 - MCP实现

- mcp_server
- mcp_client

mcp_server

```python
import requests
from fastapi import FastAPI, HTTPException
import dashscope
from typing import Dict, Any
import logging
import os

# 初始化日志和 DashScope API Key
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)
dashscope.api_key = os.environ["DASHSCOPE_API_KEY"]
AMAP_API_KEY = os.environ["AMAP_API_KEY"]
amap_api_key = AMAP_API_KEY


def get_current_weather(location):
    """
    使用高德地图SDK查询指定位置的天气信息
    :param location: str, 要查询的地点名称或坐标（如 "北京" 或 "116.397428,39.90923"）
    :param api_key: str, 高德地图开发者 API Key
    :return: dict, 包含天气信息的字典；失败时返回 None
    """
    base_url = "https://restapi.amap.com/v3/weather/weatherInfo"
    city_code = get_adcode_by_city_name(location)
    if not city_code:
        logger.warning("无法获取城市代码")
        return None
    params = {
        "key": amap_api_key,
        "city": city_code,
        "extensions": "base",  # 返回实况天气
        "output": "JSON"
    }

    try:
        response = requests.get(base_url, params=params, timeout=10)
        response.raise_for_status()
        data = response.json()

        if data.get("status") == "1" and isinstance(data.get("lives"), list) and len(data["lives"]) > 0:
            return data["lives"][0]
        else:
            logger.warning("无法获取天气信息: %s", data.get("info", "未知错误"))
            return None
    except requests.RequestException as e:
        logger.error("请求天气数据失败: %s", e)
        return None


def get_adcode_by_city_name(city_name):
    url = "https://restapi.amap.com/v3/config/district"
    params = {
        "key": amap_api_key,
        "keywords": city_name,
        "subdistrict": 2,
        "output": "JSON"
    }
    try:
        response = requests.get(url, params=params, timeout=10)
        response.raise_for_status()
        data = response.json()

        logger.info(f"获取城市返回结果: {data}")

        if data.get("status") == "1" and data.get("districts"):
            districts = data["districts"][0]
            adcode = districts.get("adcode")
            logger.info(f"获取城市代码成功: {adcode}")
            return adcode
        logger.warning("未找到对应的城市编码")
        return None
    except requests.RequestException as e:
        logger.error("请求城市编码失败: %s", e)
        return None


app = FastAPI()


@app.post("/mcp/invoke")
async def invoke_function(data: Dict[str, Any]):
    function_name = data.get("function")
    arguments = data.get("arguments", {})

    logger.info(f"收到 MCP 调用请求: {function_name} with {arguments}")

    if function_name == "get_current_weather":
        result = get_current_weather(location=arguments.get("location"))
        if result is None:
            raise HTTPException(status_code=400, detail="获取天气失败")
        return {"result": result}
    elif function_name == "qwen-turbo":
        try:
            response = dashscope.Generation.call(
                model='qwen-turbo',
                messages=arguments.get("messages"),
                functions=[{
                    'name': 'get_current_weather',
                    'description': 'Get the current weather in a given location.',
                    'parameters': {
                        'type': 'object',
                        'properties': {
                            'location': {'type': 'string', 'description': '给出城市名称,类似：深圳市、上海市、北京市'}
                        },
                        'required': ['location']
                    }
                }],
                result_format='message'
            )

            logger.info(f"调用 Qwen 成功: {response}")

            choice = response.output.choices[0]

            if choice.finish_reason == 'function_call':
                ret = convert_dashscope_response(choice.message)
            else:
                ret = {
                    "role": choice.message.get("role") if isinstance(choice.message, dict) else getattr(choice.message,
                                                                                                        "role", None),
                    "content": choice.message.get("content") if isinstance(choice.message, dict) else getattr(
                        choice.message, "content", None),
                    "function_call": None
                }

            return {"result": ret}
        except Exception as e:
            logger.error(f"调用 Qwen 失败: {e}")
            raise HTTPException(status_code=500, detail="模型调用失败")
    else:
        raise HTTPException(status_code=400, detail="未知函数调用")


def convert_dashscope_response(message):
    """
    将 DashScope 的响应转换为可序列化的 dict 格式
    支持 message 为 dict 或 object 两种形式
    """
    try:
        if isinstance(message, dict):
            return {
                "role": message.get("role"),
                "content": message.get("content"),
                "function_call": message.get("function_call")
            }
        else:
            return {
                "role": getattr(message, "role", None),
                "content": getattr(message, "content", None),
                "function_call": getattr(message, "function_call", None)
            }
    except Exception as e:
        logger.error(f"解析模型响应失败: {e}")
        return {"error": "模型响应格式不正确"}


if __name__ == "__main__":
    import uvicorn

    uvicorn.run(app, host="0.0.0.0", port=8000)

```

mcp_client

```python
import requests
import json
import logging

# 设置日志
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

# MCP 服务地址
MCP_SERVER_URL = "http://localhost:8000/mcp/invoke"

def call_mcp(function_name: str, arguments: dict):
    payload = {
        "function": function_name,
        "arguments": arguments
    }

    try:
        logger.info(f"调用 MCP 函数: {function_name}, 参数: {arguments}")
        response = requests.post(MCP_SERVER_URL, json=payload, timeout=30)
        response.raise_for_status()
        return response.json().get("result")
    except requests.RequestException as e:
        logger.error(f"MCP 调用失败: {e}")
        return None

def run_conversation(query):
    messages = [{"role": "user", "content": query}]
    logger.info(f"第一次请求: {messages}")

    # 第一次调用 Qwen 模型
    qwen_response = call_mcp("qwen-turbo", {"messages": messages})
    if not qwen_response:
        logger.error("第一次响应失败")
        return None

    logger.info(f"第一次响应: {qwen_response}")
    messages.append(qwen_response)

    # 判断是否需要调用工具
    if 'function_call' in qwen_response and qwen_response['function_call']:
        tool_name = qwen_response['function_call']['name']
        arguments = qwen_response['function_call']['arguments']

        # 注意：这里的 arguments 可能是字符串形式的 JSON，需解析
        if isinstance(arguments, str):
            try:
                arguments = json.loads(arguments)
            except json.JSONDecodeError as e:
                logger.error(f"解析 function_call 参数失败: {e}")
                return None

        # 调用天气查询函数
        tool_response = call_mcp(tool_name, arguments)
        if tool_response is None:
            logger.error("获取天气信息失败")
            return None

        # 将工具结果附加到消息中
        messages.append({"role": "function", "name": tool_name, "content": json.dumps(tool_response)})

        # 第二次调用 Qwen 模型
        second_response = call_mcp("qwen-turbo", {"messages": messages})
        if not second_response:
            logger.error("第二次响应失败")
            return None

        return second_response

    return qwen_response


if __name__ == "__main__":

    result = run_conversation("上海的天气怎样")
    if result:
        print("最终结果:", result)
    else:
        print("对话执行失败")

```

运行结果：

```shell
INFO:__main__:第一次请求: [{'role': 'user', 'content': '上海的天气怎样'}]
INFO:__main__:调用 MCP 函数: qwen-turbo, 参数: {'messages': [{'role': 'user', 'content': '上海的天气怎样'}]}
INFO:__main__:第一次响应: {'role': 'assistant', 'content': '', 'function_call': {'name': 'get_current_weather', 'arguments': '{"location": "上海市"}'}}
INFO:__main__:调用 MCP 函数: get_current_weather, 参数: {'location': '上海市'}
INFO:__main__:调用 MCP 函数: qwen-turbo, 参数: {'messages': [{'role': 'user', 'content': '上海的天气怎样'}, {'role': 'assistant', 'content': '', 'function_call': {'name': 'get_current_weather', 'arguments': '{"location": "上海市"}'}}, {'role': 'function', 'name': 'get_current_weather', 'content': '{"province": "\\u4e0a\\u6d77", "city": "\\u4e0a\\u6d77\\u5e02", "adcode": "310000", "weather": "\\u5c0f\\u96e8", "temperature": "25", "winddirection": "\\u897f", "windpower": "\\u22643", "humidity": "91", "reporttime": "2025-05-20 13:33:19", "temperature_float": "25.0", "humidity_float": "91.0"}'}]}
最终结果: {'role': 'assistant', 'content': '上海市现在的天气情况如下：\n- 天气状况：小雨\n- 温度：25°C\n- 风向：西\n- 风力：≤3级\n- 相对湿度：91%\n\n希望这些信息对你有帮助！', 'function_call': None}
```

## 总结

大模型 API 是入口，Function Calling 是模型与应用工具之间的调用约定，MCP 是 Host/客户端与工具服务之间的上下文交换协议。三者相互配合但不等价：模型提出参数，应用执行并担责，MCP 负责标准通信，不能替代业务鉴权和风控。

练习时先验证“无工具直接回答、单次工具调用、多个调用、非法参数、上游超时、达到轮数上限”六条路径，再接入更多工具。模型/价格/可用地域会调整，示例中的 `qwen-plus` 可通过 `MODEL` 替换，不应把某一次运行截图当成长期接口保证。

---

截至 2026-12 核对来源：

- [阿里云百炼 — OpenAI 兼容 Chat 接口](https://help.aliyun.com/zh/model-studio/compatibility-of-openai-with-dashscope)：业务空间域名、地域匹配、Chat Completions 与工具调用协议。
- [阿里云百炼 — Function Calling](https://help.aliyun.com/zh/model-studio/qwen-function-calling)：支持模型的工具调用参数与流程。
- [阿里云百炼 — wan2.2-t2i-flash](https://help.aliyun.com/zh/model-studio/wan2-2-t2i-flash) 与 [万相文生图 V2 API 参考](https://help.aliyun.com/zh/model-studio/text-to-image-v2-api-reference)：模型及 SDK/异步调用说明。
- [MCP — Architecture overview](https://modelcontextprotocol.io/docs/learn/architecture) 与 [Python SDK v2](https://py.sdk.modelcontextprotocol.io/)：架构、协议版本、`MCPServer`、`Client`、超时与工具错误处理。
- [高德开放平台 — 天气查询](https://lbs.amap.com/api/webservice/guide/api/weatherinfo) 与 [行政区查询](https://lbs.amap.com/api/webservice/guide/api/district)：接口用途与参数；本次未联网复验第三方服务配额。

[返回系列目录](/posts/tech/ai/app-dev/start/) · [下一篇：Prompt 提示词](/posts/tech/ai/app-dev/002-prompt/)
