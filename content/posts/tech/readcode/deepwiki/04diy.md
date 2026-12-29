---
title: "deepwiki源码阅读-04 修改验证"
date: 2025-05-27T18:40:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/源码阅读/deepwiki"]
tags: ["源码阅读", "deepwiki"]
---

## DeepWiki 源码阅读-04：扩展、修改与验证

> 系列导航：[索引/01 开篇](/posts/tech/readcode/deepwiki/01start/) · [上一篇：03 核心逻辑分析](/posts/tech/readcode/deepwiki/03core/) · 下一篇：无
>
> 核对快照（截至 2026-12）：commit `ae9300cac413ff3bdac963043859b299410a5f24`（2026-12-23）。本文给出的是基于当前源码的扩展路径和验证清单，不是在本地已经跑通所有外部 provider 的保证；凡涉及模型、Git 托管或嵌入 API 的步骤，都需要相应 key 和网络。

## 一、先明确要扩展哪一层

DeepWiki 当前的扩展点可以分成四层：

| 想改什么 | 主要文件 | 影响范围 |
| --- | --- | --- |
| 新增/切换 LLM provider | `api/config/generator.json`、`api/chat/_stream.py`、`api/clients/` | 聊天、Wiki 页面生成、CodeMap |
| 新增嵌入模型 | `api/config/embedder.json`、`api/config.py`、`api/clients/` | 仓库索引、RAG 检索 |
| 改变 Wiki 结构/页面风格 | `api/services/wiki/prompts.py`、`structure.py`、`schemas/wiki.py` | 结构 XML、页面生成、缓存格式 |
| 接入非代码语料（书籍、论文、工单） | `api/rag/pipeline.py`、`api/services/research.py`、`api/services/wiki/tasks.py` | 读取、过滤、分块、上下文、引用 |

先把“改生成提示词”和“改数据管线”分开。只改提示词不会改变文件过滤、分块和引用定位；反过来，只改分块而不更新提示词里的引用格式，模型可能生成无法解析的 `Sources:`。

## 二、扩展 LLM provider

### 1. 配置模型

在 `api/config/generator.json` 的 `providers` 下增加条目，至少包含 `default_model`、`supportsCustomModel` 和 `models`：

```json
{
  "providers": {
    "myprovider": {
      "default_model": "my-model",
      "supportsCustomModel": true,
      "models": {
        "my-model": { "temperature": 0.7, "top_p": 0.8 }
      }
    }
  }
}
```

当前 `api/config.py` 的 `get_model_config(provider, model)` 会读取这个配置并返回 `model_kwargs`；`/models/config` 会把它暴露给前端。配置结构要和 `api/schemas/models.py` 的 `ModelConfig`/`Provider` 保持兼容。

### 2. 实现流式适配器

当前 `api/chat/_stream.py` 用类属性自动注册 provider：

```python
class ChatStreamer(ABC):
    _registry: dict[str, type["ChatStreamer"]] = {}

    def __init_subclass__(cls, **kwargs) -> None:
        super().__init_subclass__(**kwargs)
        if provider := getattr(cls, "provider", None):
            ChatStreamer._registry[provider] = cls

    @classmethod
    def create(cls, *, provider: str, model: str | None = None, model_config: MODEL_CFG):
        model = model or model_config.get("model")
        registered = ChatStreamer._registry.get(provider)
        if registered:
            return registered(model=model, model_config=model_config)
        raise RuntimeError(f"Provider {provider} not registered")
```

新增 provider 时，照着现有的 `OpenAIChatStreamer`/`OllamaChatStreamer` 实现一个类：

```python
class MyProviderChatStreamer(ChatStreamer):
    provider = "myprovider"

    def __init__(self, *, model: str, model_config: dict):
        self.model = model
        self.model_config = model_config
        # 初始化 SDK 客户端；不要在导入模块时做网络请求

    async def respond_stream(self, prompt: str):
        # 把 prompt 转成 SDK 请求，逐块 yield 文本
        # 注意统一去掉/保留 <think> 等标记，保持和前端约定一致
        ...
```

关键约束：

- `provider` 名称必须与 `generator.json` 和请求中的 `provider` 完全一致；
- `respond_stream` 必须是异步生成器，异常要能传播给 `stream_and_fallback` 判断是否 token limit；
- 如果 provider 使用非 OpenAI 协议，需要新增 `api/clients/` 下的客户端或封装，不要假设 `adalflow` 已有对应适配；
- `api/config.py` 可能需要增加 key 环境变量读取逻辑（例如 `MYPROVIDER_API_KEY`），并处理未配置 key 时的明确错误。

### 3. 验证

先做不依赖外部网络的单元测试：用假 streamer 替换 `ChatStreamer.create`，验证 `research_chat` 的 prompt 拼装、历史配对和 token 回退；再用真实 key 跑一条小请求。检查：

```text
POST /chat/completions/stream
  → 状态 200，Content-Type: text/event-stream
  → 响应逐块可读
  → provider 报错时返回可读的错误文本/HTTP 错误，不泄露 key
```

## 三、扩展嵌入模型

`api/config/embedder.json` 目前包含 OpenAI、Ollama、Google、Bedrock 四组配置，每组指定 `client_class`、`model_kwargs`，可选 `batch_size`。`api/config.py` 的 `get_embedder_config()`、`get_embedder_type()`、`get_embedder()` 负责选择并实例化。

新增嵌入模型时：

1. 在 `embedder.json` 增加 `embedder_xxx` 配置；
2. 在 `api/config.py` 的类型判断与 `get_embedder` 分支中接入；
3. 如 SDK 不兼容 `adalflow.Embedder`，在 `api/clients/` 增加一个 `DataComponent`/`ModelClient` 适配器；
4. 确认输出向量维度与已有索引兼容，或让 `RAG._validate_and_filter_embeddings` 处理维度差异；
5. 清理旧的 `.pkl` 索引后重新 `/repo/prepare`，否则会继续加载旧嵌入。

验证时重点看：

```python
rag = RAG(provider="google", model="...")
await rag.aprepare_retriever(repo_url, repo_type)
assert rag.transformed_docs
docs = await rag.acall("这个仓库的入口在哪里？")
assert docs and docs[0].documents
```

这段是检查 RAG 层的最小脚本思路；需要配置好的嵌入 key。不要只用“索引文件存在”判断成功，还要确认 `transformed_docs` 非空且维度一致。

## 四、自定义 Wiki 结构与页面

### 1. 修改结构提示词

`api/services/wiki/prompts.py` 的 `build_structure_prompt` 决定：

- 精简/全面模式的页面数量（4–6 / 8–12）；
- XML 的元素和属性；
- 是否包含 sections/subsections；
- 输出语言和图表建议。

如果新增 `<page>` 字段，必须同步修改 `api/services/wiki/structure.py` 的 `_page_from_element` 和正则回退 `_pages_via_regex`，以及 `api/schemas/wiki.py` 的 `WikiPage`。否则模型即使返回了新字段，也会被 Pydantic 忽略或解析失败。

### 2. 修改页面提示词

`build_page_prompt` 要求页面：

- 以 `<details>` 源文件列表开头；
- 使用 H1/H2/H3 和 Mermaid；
- 使用 `Sources: [path:line]()` 格式；
- 至少引用 5 个源文件（这是提示词要求，不是硬校验）。

改完提示词后，至少验证三件事：

1. 模型输出仍能被 `_strip_markdown_fences` 和 `post_process_wiki_content` 处理；
2. `post_process_wiki_content` 能解析新格式引用（必要时更新正则）；
3. 结构解析器能接受新的 XML，不会静默丢页。

### 3. 增加任务类型或阶段

如果要生成“API 参考”“变更日志”等不同 Wiki 类型，建议在 `WikiTaskRequest` 增加 `wiki_type` 字段，并在 `tasks.py` 中根据类型选择 prompt 和页面 schema；不要复用 `comprehensive` 布尔值硬塞所有变体。新增阶段要同步更新：

- `TaskStatus` 枚举（`api/schemas/repo.py`）；
- 前端进度展示（`src/app/[owner]/[repo]/page.tsx` 和 `src/utils/wikiTask.ts`）；
- SSE `event: progress/done/error` 的消费逻辑；
- 任务 TTL 与缓存键。

## 五、接入非代码语料

当前管线默认按代码仓库设计：`repo.json` 过滤 `node_modules`/锁文件/二进制，`read_all_documents` 按代码/文档扩展名标记 `is_code`，prompt 要求引用“源文件”。如果要做书籍、论文或工单分析，建议按以下顺序改：

1. **数据源适配器**：把“拉取内容”抽象成与 `Repo` 类似的对象，输出统一的本地目录或 `Document` 列表；不要直接把 HTTP 抓取逻辑塞进 `research_chat`。
2. **过滤与分块**：为长文档设置章节/页码元数据；扩展现有 `meta_data`，保留 `file_path`、`start_line`、`end_line` 或等价的 `page`/`section`，让引用后处理能定位。
3. **提示词**：把 `build_structure_prompt`/`build_page_prompt` 改成面向该语料的版本，明确引用格式；不要让模型引用不存在的代码行号。
4. **检索**：复用 `RAG`/`FAISSRetriever`，但调整 `top_k`、分块大小和 overlap；长文档可能需要更大的 chunk 或层次化摘要。
5. **验证**：用一组带标准答案的问题做回归，检查引用是否可点击、是否定位到正确段落；仅看生成文本“像样”不够。

## 六、新增 API 路由与前端代理

后端新增路由的最小步骤：

1. 在 `api/routers/` 新建模块，定义 `router = APIRouter(...)` 和端点；
2. 在 `api/main.py` 的 `for module in (...)` 中注册；
3. 在 `api/schemas/` 增加 Pydantic 请求/响应模型；
4. 如果需要前端调用，在 `src/app/api/` 新建 Next.js route，转发到 `${SERVER_BASE_URL}/...`；
5. 更新 `api/README.md` 的端点说明和测试。

流式端点要注意：

- 后端返回 `StreamingResponse` 时设置正确的 `media_type` 和 `Cache-Control: no-cache, no-transform`；
- 反向代理可能缓冲 SSE，设置 `X-Accel-Buffering: no`；
- Next.js route 要把 `ReadableStream` 原样 pipe 给客户端，并处理上游非 2xx；
- 如果端点会读取本地文件，复用 `DEEPWIKI_PUBLIC_LOCAL_REPOS` 之类的白名单，不要直接接受任意绝对路径。

## 七、修改后的验证清单

### 静态/单元测试

```bash
pytest tests/backend/services/test_wiki_structure.py
pytest tests/backend/services/test_wiki_content.py
pytest tests/backend/services/test_wiki_task.py
pytest tests/backend/routers/test_wiki_tasks_api.py
pytest tests/backend/rag/test_rag.py
pytest tests/backend/chat/test_adalflow_compat.py
npm test
```

### 端到端手工检查

1. `POST /repo/prepare` 返回 SSE，最终收到 `event: done`；
2. `GET /repo/index/status` 返回 `ready: true`；
3. `POST /wiki/tasks` 返回 `created/joined/from_cache` 之一；
4. `GET /wiki/tasks/{id}/stream` 依次收到 `progress` 和 `done`；
5. 打开 `/[owner]/[repo]`，检查页面内容、Mermaid、引用链接和导出；
6. 通过 Ask 发一条普通问题，再发一条 `mode=deep_research` 的问题，检查流式响应；
7. 删除缓存后重新生成，确认不依赖旧缓存。

### 回归风险

- 修改 `embedder.json` 后旧 `.pkl` 仍存在，可能加载到旧维度；
- 修改 XML 结构后，旧缓存中的 `wiki_structure` 可能无法被新代码读取；
- 新增 provider 但没有更新 `/models/config`，前端模型下拉框看不到；
- 在 `research_chat` 中加入阻塞 I/O，会拖慢整个事件循环；
- 把 token 写进日志或缓存会泄露凭据；`tasks.py` 的 `_save` 已经显式置空 token，新增缓存路径要保持这一点。

## 八、参考

- [DeepWiki 仓库（对应快照）](https://github.com/AsyncFuncAI/deepwiki-open/tree/ae9300cac413ff3bdac963043859b299410a5f24)
- [`api/config.py`](https://github.com/AsyncFuncAI/deepwiki-open/blob/ae9300cac413ff3bdac963043859b299410a5f24/api/config.py)
- [`api/chat/_stream.py`](https://github.com/AsyncFuncAI/deepwiki-open/blob/ae9300cac413ff3bdac963043859b299410a5f24/api/chat/_stream.py)
- [`api/services/wiki/prompts.py`](https://github.com/AsyncFuncAI/deepwiki-open/blob/ae9300cac413ff3bdac963043859b299410a5f24/api/services/wiki/prompts.py)
- [`tests/backend/`](https://github.com/AsyncFuncAI/deepwiki-open/tree/ae9300cac413ff3bdac963043859b299410a5f24/tests/backend)

> 说明：本文没有声称上述测试已在本地执行；测试命令来自仓库现有测试目录和配置。外部 provider 的真实调用需要相应 key，运行前请先检查 `.env` 与 `api/config/*.json` 的一致性。
