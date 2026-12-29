---
title: "deepwiki源码阅读-01 开篇"
date: 2025-05-27T18:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/源码阅读/deepwiki"]
tags: ["源码阅读", "deepwiki"]
---

## DeepWiki 源码阅读-01：项目定位与当前快照

> 系列导航：[索引/01 开篇](/posts/tech/readcode/deepwiki/01start/) · 上一篇：无 · [下一篇：02 项目整体分析](/posts/tech/readcode/deepwiki/02project/)
>
> 核对快照（截至 2026-12）：`AsyncFuncAI/deepwiki-open` 的 `master`，commit `ae9300cac413ff3bdac963043859b299410a5f24`（2026-12-23，提交信息：`Fix OpenAI-compatible providers (openai/litellm/azure) with adalflow 1.1.x (#658)`）。本文最初写于 2025-05；当前仓库已把 Wiki 生成迁到后端任务队列，旧文中的 `api/api.py`、`api/data_pipeline.py`、`api/simple_chat.py`、`api/websocket_wiki.py` 等路径已不存在。下文的“当前”均指这个快照，不把历史结构当成现状。

DeepWiki-Open（README 中也称 Grok-Wiki）是一个面向代码仓库的 AI 文档系统：输入 GitHub、GitLab 或 Bitbucket 仓库（也支持本地路径），系统会分析代码结构、建立向量索引、生成结构化 Wiki 页面，并提供基于 RAG 的问答和代码地图（CodeMap）。

项目 README 当前非常短，开头写着 “DeepWiki-Open (Grok-Wiki)”，并说明 “Deepwiki-Open 2.0 (Grok Wiki is now live)” 以及下载地址 `https://grok-wiki.com`。因此，阅读源码时要区分三件事：

1. 本仓库中的开源实现（MIT License）；
2. README 指向的 Grok Wiki 页面（`https://grok-wiki.com`）；
3. 历史文章或旧 README 描述的功能。本文只对第 1 项的当前快照负责。

## 一、项目解决什么问题

传统文档生成器通常按目录或文件逐个生成说明，难以回答“这个功能跨哪些文件”“数据如何流动”“某个接口被谁调用”。DeepWiki 的做法是把仓库当作知识库：

- **仓库准备**：克隆仓库、过滤文件、按行号感知的文本分块、生成嵌入向量；
- **Wiki 生成**：先让模型根据文件树和 README 产出 XML 结构，再逐页生成 Markdown 内容；
- **RAG 问答**：根据用户问题检索相关代码片段，把文件路径和行号作为上下文交给模型；
- **深度研究**：通过 `deep_research` 模式和 `research_iteration` 进行多轮迭代；
- **代码地图**：生成以代码为中心的引导式浏览路径（`api/services/codemap.py`）；
- **可视化**：页面内容中的 Mermaid 图由前端组件渲染。

这些能力共享同一套仓库索引，但入口和任务生命周期不同：Wiki 生成走后端任务 API，问答走流式 HTTP/WebSocket，CodeMap 走独立路由。

## 二、当前架构总览

```text
┌──────────────────────────────────────────────────────────────┐
│ 浏览器：Next.js 15 / React 19 / TypeScript / Tailwind 4      │
│  src/app/page.tsx                                            │
│  src/app/[owner]/[repo]/page.tsx                             │
│  src/app/api/{chat,repo,wiki,...}/route.ts                   │
└───────────────────────┬──────────────────────────────────────┘
                        │ HTTP / SSE / WebSocket
                        ▼
┌──────────────────────────────────────────────────────────────┐
│ FastAPI：api/main.py                                         │
│  routers/repo.py   /repo/prepare、/repo/index/status         │
│  routers/wiki.py   /wiki/tasks、/api/wiki_cache、/export/wiki│
│  routers/chat.py   /ws/chat、/chat/completions/stream        │
│  routers/codemap.py、system.py、auth.py                       │
└───────────────────────┬──────────────────────────────────────┘
                        │
       ┌────────────────┼─────────────────┐
       ▼                ▼                 ▼
 services/research  services/wiki     services/codemap
   prepare_repo_      TaskRegistry     代码地图生成
   index / research   → 结构 → 页面
       │                │
       ▼                ▼
 rag/pipeline.py    rag/rag.py
 克隆/过滤/分块      FAISSRetriever
 LocalDB(.pkl)      RAG.acall()
       │                │
       └────────┬───────┘
                ▼
     ~/.adalflow/：repos、databases、wikicache
```

### 技术栈

- **前端**：Next.js `^15.5.28`、React `^19.0.0`、TypeScript 5、Tailwind CSS 4、Mermaid 11、next-intl、next-themes；
- **后端**：Python `^3.11`、FastAPI、Uvicorn、Pydantic 2、adalflow、FAISS CPU、tiktoken、GitPython、python-dotenv；
- **模型接入**：`api/config/generator.json` 中可见 Google、OpenAI、OpenRouter、Ollama、DashScope、Bedrock、Azure 等 provider；`api/clients/` 中还有 LiteLLM、Anthropic、DashScope 等适配器；
- **嵌入**：`api/config/embedder.json` 默认 OpenAI `text-embedding-3-small`（dimensions 256），另有 Ollama、Google、Bedrock 配置；
- **存储**：克隆仓库、索引和 Wiki 缓存都在本机 `~/.adalflow/`（由 `api/utils.py` 的 `deepwiki_root()` 解析）；当前源码中克隆目录是 `~/.adalflow/repo/{owner}_{repo}`，索引是 `~/.adalflow/repo/databases/{owner}_{repo}.pkl`，Wiki 缓存是 `~/.adalflow/wikicache/deepwiki_cache_{type}_{owner}_{repo}_{language}.json`；
- **部署**：Docker Compose、Dockerfile、Helm chart（`charts/deepwiki-open`）。

## 三、当前源码模块速查

| 模块 | 当前路径 | 读源码时的关注点 |
| --- | --- | --- |
| FastAPI 入口 | `api/main.py` | 加载 `.env`、注册 routers、CORS、开发模式 watchfiles |
| 仓库准备 | `api/routers/repo.py`、`api/services/research.py` | `/repo/prepare` 的 SSE 心跳、`prepare_repo_index` 缓存键 |
| 仓库克隆 | `api/repository.py` | `Repo` 的本地/远程路径、下载与分支处理 |
| 索引管线 | `api/rag/pipeline.py` | 文件过滤、token 估算、`LineTrackingTextSplitter`、`LocalDB` |
| 检索 | `api/rag/rag.py` | 嵌入维度校验、`FAISSRetriever`、`top_k=20` |
| 聊天/研究 | `api/services/research.py`、`api/chat/_stream.py` | 上下文拼装、token 超限回退、流式 provider |
| Wiki 任务 | `api/services/wiki/tasks.py` | 状态机、并发、重试、缓存写入 |
| Wiki 结构 | `api/services/wiki/structure.py`、`prompts.py` | XML 解析容错、页面数量、prompt 版本 |
| Wiki 内容后处理 | `api/services/wiki/content.py` | 引用链接、文件 URL、行号锚点 |
| Wiki 缓存/导出 | `api/services/wiki/io.py`、`api/routers/wiki.py` | 缓存命名、Markdown/JSON 导出、删除鉴权 |
| CodeMap | `api/services/codemap.py`、`api/routers/codemap.py` | 代码引用校验、JSON 修复 |
| 前端页面 | `src/app/[owner]/[repo]/page.tsx` | Wiki 展示、Ask、模型选择、任务进度 |
| 前端代理 | `src/app/api/*/route.ts` | 把浏览器请求转发到 `SERVER_BASE_URL`（默认 `http://localhost:8001`） |

## 四、典型使用流程

1. 前端提交仓库 URL、仓库类型、可选 token、语言、provider、模型和文件过滤条件；
2. 需要索引时调用 `/repo/prepare`，后端克隆仓库并建立 `~/.adalflow/repo/databases/*.pkl`；
3. 提交 `/wiki/tasks`，`TaskRegistry` 按 `repo_key` 去重；任务依次经过 `INDEXING → DETERMINING_STRUCTURE → GENERATING → COMPLETED`；
4. 结构阶段读取文件树和 README，调用模型生成 XML；页面阶段逐页调用 RAG 聊天管线并写回缓存；
5. 用户在 `/[owner]/[repo]` 页面浏览 Wiki，通过 Ask 调用 `/ws/chat` 或 `/chat/completions/stream`；
6. 需要导出时调用 `/export/wiki` 获取 Markdown 或 JSON。

更细的请求字段、任务状态和模块关系放在[02 项目整体分析](/posts/tech/readcode/deepwiki/02project/)，RAG 与生成算法放在[03 核心逻辑分析](/posts/tech/readcode/deepwiki/03core/)。

## 五、本地启动与验证边界

按当前仓库文档，本地开发大致是：

```bash
git clone https://github.com/AsyncFuncAI/deepwiki-open.git
cd deepwiki-open
python -m pip install poetry==2.0.1
poetry install -C api
npm install
# 根目录创建 .env，至少配置所选 provider/embedder 需要的 key
python -m api.main       # 后端，默认 :8001
npm run dev              # 前端，默认 :3000
```

`api/README.md` 说明：非 Ollama 嵌入模式通常需要 OpenAI key；Google/OpenRouter/Bedrock 等 key 只在选用对应 provider 时需要。实际运行前请以当前 `api/config/*.json` 和 `api/pyproject.toml` 为准。

需要特别留意的当前行为：

- `DEEPWIKI_PUBLIC_LOCAL_REPOS` 默认不开放 `/local_repo/structure`；它只接受显式列出的规范绝对路径，且会跳过符号链接；
- `DEEPWIKI_CONFIG_DIR` 可以覆盖配置目录；
- Wiki 任务注册表在进程内存中，进程重启会丢失进行中的任务状态，但已完成的 Wiki 缓存在磁盘；
- 缓存文件不保存访问 token（`tasks.py` 的 `_save` 把 `token` 置为 `None`）。

## 六、参考资料

- [AsyncFuncAI/deepwiki-open](https://github.com/AsyncFuncAI/deepwiki-open)
- [本文对应 commit](https://github.com/AsyncFuncAI/deepwiki-open/tree/ae9300cac413ff3bdac963043859b299410a5f24)
- [项目 README](https://github.com/AsyncFuncAI/deepwiki-open/blob/ae9300cac413ff3bdac963043859b299410a5f24/README.md)
- [后端 API 说明](https://github.com/AsyncFuncAI/deepwiki-open/blob/ae9300cac413ff3bdac963043859b299410a5f24/api/README.md)

> 版本提醒：当前上游的 README 仍保留一些早期目录描述，但实际代码已演进为 `api/rag/`、`api/services/wiki/`、`api/routers/` 的结构。后续文章一律以该 commit 的源码为准；若阅读时上游已更新，请先比较 `api/main.py` 的路由注册和 `api/services/wiki/tasks.py` 的状态机。
