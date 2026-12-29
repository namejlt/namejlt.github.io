---
title: "deepwiki源码阅读-03 核心逻辑分析"
date: 2025-05-27T18:30:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/源码阅读/deepwiki"]
tags: ["源码阅读", "deepwiki"]
---

## DeepWiki 源码阅读-03：索引、RAG 与 Wiki 生成

> 系列导航：[索引/01 开篇](/posts/tech/readcode/deepwiki/01start/) · [上一篇：02 项目整体分析](/posts/tech/readcode/deepwiki/02project/) · [下一篇：04 修改验证](/posts/tech/readcode/deepwiki/04diy/)
>
> 核对快照（截至 2026-12）：commit `ae9300cac413ff3bdac963043859b299410a5f24`（2026-12-23）。本文按当前源码重写；旧文中的 `DatabaseManager`、`RAG` 等名称仍在，但所在文件和职责已经变化，Wiki 生成也不再由 `handle_websocket_chat` 驱动。

## 一、先纠正旧文的整体流程

旧文把流程概括为“克隆仓库 → 生成嵌入 → 用 LLM 写文档 → 前端展示”，大方向没错，但漏掉了当前实现里最重要的两件事：

1. **索引与聊天解耦**：`/repo/prepare` 可以提前建立索引；聊天和 Wiki 任务只在需要时调用 `prepare_repo_index`，它内部会复用或创建 RAG；
2. **Wiki 生成是后端状态机**：`/wiki/tasks` 创建任务，`generate_repo_wiki` 先确定结构，再逐页生成；结构阶段只读文件树和 README，页面阶段才走 RAG 聊天。

当前数据流可以画成：

```text
仓库 URL / 本地路径
        │
        ▼
Repo._create_repo() ──► 浅克隆到 ~/.adalflow/repo/{owner}_{repo}
        │
        ▼
iterate_files() ──► read_all_documents() ──► Document(text, meta_data)
        │
        ▼
LineTrackingTextSplitter（chunk_size=350, overlap=100）
        │
        ▼
ToEmbeddings ──► LocalDB（~/.adalflow/repo/databases/{name}.pkl）
        │
        ├──────────────► RAG.acall(query) ──► FAISS top_k=20
        │                                      │
        │                                      ▼
        │                          research_chat() 拼装上下文
        │                                      │
        │                     ┌────────────────┴────────────────┐
        │                     ▼                                 ▼
        │              普通 Ask / 深度研究                 Wiki 页面生成
        │
        └──────────────► 文件树 + README ──► 结构 XML ──► Wiki 页面列表
```

## 二、仓库索引：从文件到向量

### 1. 克隆与路径

`api/repository.py` 的 `Repo` 负责把 URL 或本地路径规范化：

- `CLONE_REPO_ROOT = ~/.adalflow/repo`；
- 远程仓库按 `{owner}_{repo}` 命名，克隆参数包含 `--depth=1` 和 `--single-branch`；
- GitHub/GitLab/Bitbucket 的 token 会拼进远端 URL，异常信息里会尝试把 token 和 URL 编码后的 token 替换为 `***TOKEN***`；
- 本地路径不会克隆，`save_path` 直接返回原路径。

`get_repo_db(repo)` 返回 `repo.root_path/databases/{repo.name}.pkl`，`repo_index_exist(repo)` 只检查这个文件是否存在。这意味着“索引存在”不等于“索引内容一定有效”：`prepare_db_index` 还会检查加载出的嵌入是否非空，若全为空会重建。

### 2. 文件过滤与读取

`api/rag/pipeline.py` 的 `read_all_documents()` 通过 `config.iterate_files()` 读取文件，后者综合 `api/config/repo.json` 和请求里的 `excluded_dirs`、`excluded_files`、`included_dirs`、`included_files`。默认过滤包括虚拟环境、`node_modules`、`.git`、构建产物、锁文件、二进制文件等；代码/文档扩展名由配置决定。

读取时先尝试 UTF-8，失败后用 GBK 并替换非法字节。每个文件会转成一个 `Document`，`meta_data` 包含：

```python
{
    "file_path": relative_path,
    "type": file_ext,
    "is_code": is_code,
    "is_implementation": is_implementation,
    "title": relative_path,
    "token_count": token_count,
}
```

`count_tokens` 使用 `tiktoken`；对 Ollama/Google/Bedrock 使用 `cl100k_base` 作为粗略估算，OpenAI 默认用 `text-embedding-3-small` 的编码。单个文件超过 `MAX_EMBEDDING_TOKENS * 10`（81920）会被跳过，避免超大文件拖垮索引。

### 3. 分块与行号

`prepare_data_pipeline()` 创建：

```python
splitter = LineTrackingTextSplitter(**configs["text_splitter"])
embedder = get_embedder(embedder_type=embedder_type)
embedder_transformer = ToEmbeddings(embedder=embedder, batch_size=batch_size)
data_transformer = adal.Sequential(splitter, embedder_transformer)
```

当前默认分块参数在 `api/config/embedder.json`：

```json
{
  "retriever": { "top_k": 20 },
  "text_splitter": {
    "split_by": "word",
    "chunk_size": 350,
    "chunk_overlap": 100
  }
}
```

`LineTrackingTextSplitter` 是当前版本的一个重要改进：adalflow 的 `TextSplitter` 可能让同一父文档的多个 chunk 共享 `meta_data` 字典，所以它在拆分后为每个 chunk 复制一份字典，再用“顺序保持的子串查找”定位该 chunk 在原文中的位置，写入 `start_line`/`end_line`。后续聊天上下文会把这些行号展示给模型，页面引用后处理也依赖它们生成准确的代码链接。

`transform_documents_and_save_to_db()` 把 `Document` 列表交给 `LocalDB`：

```python
db = LocalDB()
db.register_transformer(transformer=data_transformer, key="split_and_embed")
db.load(documents)
db.transform(key="split_and_embed")
db.save_state(filepath=db_path)
```

注意这里持久化的是包含分块和嵌入的 `LocalDB` 状态（pickle），不是独立的 FAISS 索引文件；FAISSRetriever 在每次准备检索器时从这些 `transformed_docs` 构建内存索引。

## 三、检索与 RAG：`RAG` 类现在负责什么

`api/rag/rag.py` 的 `RAG` 继承 `adal.Component`，当前职责比旧文描述的少：

- 初始化时确定 embedder 类型（OpenAI/Google/Ollama/Bedrock 等），若配置为 Ollama 会先检查模型是否存在；
- `initialize_db_manager()` 创建 `DatabaseManager`；
- `prepare_retriever()` 调用 `db_manager.prepare_database(...)`，拿到 `transformed_docs`；
- `_validate_and_filter_embeddings()` 按向量维度分组，选择文档数最多的维度作为目标，过滤掉维度不一致的文档；
- 使用 `FAISSRetriever(**configs["retriever"], embedder=self.embedder, documents=self.transformed_docs, document_map_func=lambda doc: doc.vector)` 创建检索器；
- `call(query)` 调用检索器，把返回的 `doc_indices` 映射回 `Document`；异常时记录日志并返回空列表；
- `acall()` 用 `asyncio.to_thread` 包装同步检索，避免阻塞事件循环。

当前 `RAG` **不**维护对话历史，也不包含 `RAGAnswer`、`Memory` 或生成器模板；这些逻辑已经移到 `api/services/research.py` 和 `api/chat/_prompts.py`。旧文里“RAG 初始化 Memory/Generator”的描述属于历史版本。

`prepare_repo_index()` 还有一层进程内缓存 `_RAG_CACHE`，缓存键包含 `repo_url`、`type`、`token`、`provider`、`model` 和排序后的文件过滤条件。它复用已准备的 `RAG` 对象；`token` 参与缓存键意味着不同 token 的请求不会复用同一检索器。`aprepare_retriever()` 通过模块级 `asyncio.Semaphore` 限制并发，默认 4，可由 `DEEPWIKI_MAX_CONCURRENT_RAG` 调整。

## 四、聊天与深度研究：`research_chat`

`api/services/research.py` 的 `research_chat(request)` 是问答主入口，返回异步字符串流。流程如下：

1. 取最后一条消息，用 `count_tokens` 估算输入；超过 `MAX_INPUT_TOKENS = 7500` 时标记 `input_too_large`；
2. 调用 `prepare_repo_index(request)` 获取 RAG；
3. 检查消息非空、最后一条来自 `user`；
4. 把历史消息按 `user`/`assistant` 成对拼成 `<turn>` 文本；
5. 若最后一条 `mode == "deep_research"`，处理自动续研提示，读取 `research_iteration`；
6. 若输入不过大，调用 `rag.acall(query)`，把检索到的文档按 `file_path` 分组，带上 `[lines start-end]` 行号范围拼成上下文；
7. 根据普通/深度研究、迭代轮次选择系统提示词；
8. 用 `get_model_config(provider, model)` 取得参数，`ChatStreamer.create(...)` 创建流式适配器；
9. 用 `prompt_builder` 组装 prompt，调用 `stream_and_fallback`。

`api/chat/_prompts.py` 的 `prompt_builder` 会加上 `/no_think` 前缀（用于抑制部分模型的思考输出），并按是否存在历史、上下文、是否 `simplify` 拼出 `<conversation_history>`、`<START_OF_CONTEXT>`、`<query>` 等区块。`api/chat/_stream.py` 用 `ChatStreamer.__init_subclass__` 自动注册 `provider` 名称，`ChatStreamer.create` 按名称实例化；当前注册的 streamer 包括 Ollama、OpenRouter、OpenAI、Azure、LiteLLM、Bedrock、DashScope、Google、Anthropic 等（具体以文件内容为准）。

### 深度研究

`ChatMessage.mode` 是 `"normal" | "deep_research"`，请求还带 `research_iteration`（从 1 开始）。`research_chat` 的规则是：

- 第 1 轮使用 `DEEP_RESEARCH_FIRST_ITERATION_PROMPT`，要求输出 `## Research Plan` 和 `## Next Steps`；
- 中间轮使用 `DEEP_RESEARCH_INTERMEDIATE_ITERATION_PROMPT`；
- `research_iteration >= 5` 使用 `DEEP_RESEARCH_FINAL_ITERATION_PROMPT`；
- 客户端发送续研提示时，`is_continue_research_prompt`/`latest_research_topic` 会把当前续研消息替换成最初的用户问题，避免把“继续研究”当成新主题。

这是一种“客户端驱动迭代、服务端选择阶段提示词”的实现，不是服务端自动循环。阅读前端 Ask 组件或调用 API 时，要同时传对 `mode` 和 `research_iteration`。

### 超限回退

`stream_and_fallback` 捕获流式调用异常；若 `is_token_limit_error(e)` 为真，就用 `simplify=True` 重新构造 prompt（去掉 RAG 上下文）重试一次；再失败则返回提示文本。其他异常会拼接 provider 错误和 `error_hint` 后作为流内容返回，而不是抛 HTTP 500。排查时要注意：**流已经开始后，错误可能以正常文本块的形式出现在响应里**，客户端需要识别。

## 五、Wiki 生成：结构优先，再逐页生成

`api/services/wiki/tasks.py` 是当前核心。

### 1. 状态机与并发

`generate_repo_wiki(task)`：

```text
Repo 创建
  ├─ 索引不存在 → task.status = INDEXING → await prepare_repo_index(r)
  ├─ task.status = DETERMINING_STRUCTURE → structure = await _determine_structure(task)
  ├─ task.status = GENERATING → pages = await _generate_pages(task, structure)
  ├─ await _save(task, pages)
  └─ task.status = COMPLETED
异常 → FAILED，task.error = str(e)
```

`_determine_structure` 会读取克隆目录的文件树和 README（`read_repo_file_tree`），检测默认分支（`git rev-parse --abbrev-ref HEAD`），再用 `build_structure_prompt` 构造 XML 结构提示。`build_structure_prompt` 根据 `comprehensive` 选择：

- 精简：4–6 页；
- 全面：8–12 页，并包含 sections/subsections 结构。

模型返回的 XML 交给 `parse_wiki_structure`。它不是简单的 `ET.fromstring`：会剥离 Markdown 代码围栏、处理截断（缺少 `</wiki_structure>` 时补一个闭合标签）、删除控制字符、转义裸 `&`，严格 XML 失败时退回正则解析 `<page>` 和 `<section>`。这是当前实现中比较值得读的容错逻辑。

### 2. 页面生成

`_generate_pages` 用 `asyncio.Semaphore` 控制单任务内的页面并发（`DEEPWIKI_WIKI_PAGE_CONCURRENCY`，默认 1），每页调用 `_generate_page_with_retry`。重试耗尽后返回一个 `content="Error generating content: ..."` 的占位页，任务仍然可能标记 COMPLETED——这是有意的“部分失败不拖垮整篇 Wiki”策略，但调用方需要检查页面内容。

`_generate_page`：

1. 用 `page.filePaths` 生成仓库文件链接；
2. `build_page_prompt` 生成技术写作提示词，要求先输出 `<details>` 源文件列表、再输出 Markdown、使用 Mermaid、引用 `Sources: [path:line]()`；
3. 构造一个普通 `ChatCompletionRequest`，调用 `research_chat` 并累积流式文本；
4. `_strip_markdown_fences` 去掉模型偶尔包在整个页面外的 Markdown 围栏；
5. `post_process_wiki_content` 重建 `<details>`，把空括号引用 `[path:line]()` 解析成 GitHub/GitLab/Bitbucket 的 blob 链接和行号锚点。

`_save` 把 `WikiCacheData` 写入 `~/.adalflow/wikicache/`，其中 `RepoInfo.token` 被置为 `None`，避免把访问令牌落盘。缓存按仓库类型、owner、repo、language 命名；同一仓库/语言/类型的任务如果已有缓存，`TaskRegistry.submit` 直接返回 `from_cache=true`。

### 3. 引用后处理

`api/services/wiki/content.py` 的 `post_process_wiki_content` 处理模型常见的几种引用写法：

- 重建 `Relevant source files` 的 `<details>` 块；
- 把已知 `filePaths` 的 `[path:start-end]()` 解析为真实链接；
- 对未在 `filePaths` 中、但看起来像文件路径的引用，按仓库类型尝试生成链接；
- 清理 `[Sources: path:line]()` 这种前缀放错位置的形式；
- 清理链接后多余的 `()`。

它不调用网络，只做字符串/正则处理；因此可以单独写单元测试。`generate_file_url` 根据类型生成 `blob`/`-/blob`/`src` 路径，并按平台生成行号锚点。

## 六、CodeMap 与导出

`api/services/codemap.py` 的 `generate_codemap` 以 NDJSON 事件流输出阶段进度：先做 RAG 检索，再让模型生成 CodeMap JSON 骨架和步骤，最后用 `_ground_citations` 读取本地源码，定位引用片段并覆盖 `start_line`/`end_line`。这一步是“模型给结构、代码给证据”的校验思路，能减少模型编造行号的问题。

`api/routers/wiki.py` 的 `/export/wiki` 调用 `services/wiki/io.py` 的 `export_wiki`，支持 Markdown 和 JSON；导出文件名包含仓库名和时间戳，并通过 RFC 6266 的 `filename*` 处理非 ASCII 文件名。

## 七、失败模式与排查

| 现象 | 可能原因 | 排查点 |
| --- | --- | --- |
| 聊天总是回答“没有检索上下文” | 输入超过 7500 token 被跳过检索；或 RAG 检索异常被吞掉 | 看 `research_chat` 日志、请求长度、`RAG.acall` 异常 |
| `No valid documents with embeddings found` | 嵌入维度全部不一致或 API 调用失败 | 检查 `_validate_and_filter_embeddings`、embedder 配置与 API key |
| Wiki 任务一直停在 INDEXING | 克隆/嵌入慢、外部 API 超时 | `/repo/prepare` 的 SSE 心跳、`repo_index_exist`、后端日志 |
| 页面内容有 “Error generating content” | 单页重试耗尽 | `DEEPWIKI_WIKI_PAGE_RETRIES`、provider 限流/超时、页面上下文长度 |
| 结构解析失败 | 模型返回非 XML 或截断 | `parse_wiki_structure` 的围栏/控制字符/正则回退逻辑，实际模型输出 |
| 引用链接 404 | 默认分支检测错误、仓库类型不匹配、路径含空格未编码 | `detect_default_branch`、`RepoUrlContext`、`generate_file_url` |

## 八、参考

- [`api/rag/pipeline.py`](https://github.com/AsyncFuncAI/deepwiki-open/blob/ae9300cac413ff3bdac963043859b299410a5f24/api/rag/pipeline.py)
- [`api/rag/rag.py`](https://github.com/AsyncFuncAI/deepwiki-open/blob/ae9300cac413ff3bdac963043859b299410a5f24/api/rag/rag.py)
- [`api/services/research.py`](https://github.com/AsyncFuncAI/deepwiki-open/blob/ae9300cac413ff3bdac963043859b299410a5f24/api/services/research.py)
- [`api/services/wiki/tasks.py`](https://github.com/AsyncFuncAI/deepwiki-open/blob/ae9300cac413ff3bdac963043859b299410a5f24/api/services/wiki/tasks.py)
- [`api/services/wiki/structure.py`](https://github.com/AsyncFuncAI/deepwiki-open/blob/ae9300cac413ff3bdac963043859b299410a5f24/api/services/wiki/structure.py)
- [`api/chat/_stream.py`](https://github.com/AsyncFuncAI/deepwiki-open/blob/ae9300cac413ff3bdac963043859b299410a5f24/api/chat/_stream.py)

> 验证说明：以上行为来自对 `ae9300c` 快照的静态阅读，未在本地启动外部模型或克隆服务；路径和函数名可在对应链接中核对。
