---
title: "deepwiki源码阅读-02 项目整体分析"
date: 2025-05-27T18:10:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/源码阅读/deepwiki"]
tags: ["源码阅读", "deepwiki"]
---

## DeepWiki 源码阅读-02：项目整体结构与运行路径

> 系列导航：[索引/01 开篇](/posts/tech/readcode/deepwiki/01start/) · [上一篇：01 开篇](/posts/tech/readcode/deepwiki/01start/) · [下一篇：03 核心逻辑分析](/posts/tech/readcode/deepwiki/03core/)
>
> 核对快照（截至 2026-12）：commit `ae9300cac413ff3bdac963043859b299410a5f24`（2026-12-23）。旧文写于 2025-05，当时根目录下的 `api/api.py`、`api/data_pipeline.py`、`api/simple_chat.py`、`api/websocket_wiki.py` 以及 `src/app/i18n/` 都已不在当前快照中。下面的目录树来自当前仓库，不是旧 README 的目录示意。

## 一、当前目录结构

```text
deepwiki-open/
├── api/                         # Python 后端（FastAPI）
│   ├── main.py                  # 应用入口：加载 .env、注册 routers
│   ├── config.py                # 配置加载、文件过滤、provider/embedder 解析
│   ├── repository.py            # Repo：本地路径/远程克隆、token 处理
│   ├── prompts.py               # 聊天与深度研究提示词
│   ├── rag/
│   │   ├── pipeline.py          # 读文件、分块、嵌入、LocalDB 持久化
│   │   └── rag.py               # RAG 组件、FAISSRetriever、检索
│   ├── chat/
│   │   ├── _stream.py           # 各 provider 的流式适配器
│   │   └── _prompts.py          # prompt_builder
│   ├── clients/                 # 模型/嵌入客户端适配器
│   ├── routers/
│   │   ├── repo.py              # /repo/prepare、/repo/index/status
│   │   ├── wiki.py              # /wiki/tasks、缓存、导出
│   │   ├── chat.py              # /ws/chat、/chat/completions/stream
│   │   ├── codemap.py           # /ws/codemap、/codemap/stream
│   │   ├── system.py            # 健康检查、语言、模型配置
│   │   └── auth.py              # 可选的授权码配置
│   ├── services/
│   │   ├── research.py          # 仓库准备、RAG 聊天、深度研究
│   │   ├── wiki/                # 任务、结构、prompt、内容、缓存、导出
│   │   └── codemap.py           # 代码地图生成
│   ├── schemas/                 # Pydantic 请求/响应模型
│   ├── config/                  # generator/embedder/repo/lang JSON
│   └── pyproject.toml           # Poetry 依赖，Python ^3.11
├── src/                         # Next.js 前端
│   ├── app/
│   │   ├── page.tsx             # 首页：仓库输入、模型选择
│   │   ├── [owner]/[repo]/      # Wiki 页面、slides、workshop
│   │   ├── wiki/projects/       # 已处理项目列表
│   │   └── api/                 # Next.js 路由处理器（代理到后端）
│   ├── components/              # Ask、CodeMap、Mermaid、WikiTreeView 等
│   ├── utils/                   # websocketClient、prepareRepo、wikiTask
│   └── messages/、contexts/、hooks/、types/
├── charts/deepwiki-open/        # Helm chart
├── tests/                       # 后端单元/集成/API 测试与前端测试
├── docker-compose.yml、Dockerfile、Dockerfile-litellm
├── package.json                 # Next 15.5 / React 19 / Mermaid 11
└── README.md、README.zh.md 等
```

当前后端已经按职责拆成 `rag/`、`chat/`、`routers/`、`services/wiki/`、`schemas/`、`clients/`。这比旧文的“几个大文件”更适合扩展，也意味着读源码时不能只打开一个 `api.py`。

## 二、旧路径与当前路径对照

| 旧文/旧 README 中的位置 | 当前快照中的位置 | 说明 |
| --- | --- | --- |
| `api/api.py` | `api/main.py` + `api/routers/*.py` | FastAPI 应用和路由拆分 |
| `api/data_pipeline.py` | `api/rag/pipeline.py` + `api/repository.py` | 仓库克隆、过滤、分块、嵌入 |
| `api/rag.py` | `api/rag/rag.py` | RAG 类保留，但职责收敛为检索准备与调用 |
| `api/simple_chat.py` | `api/services/research.py` + `api/chat/_stream.py` | 聊天编排与流式 provider 分离 |
| `api/websocket_wiki.py` | `api/routers/wiki.py` + `api/services/wiki/tasks.py` | Wiki 生成改为后端任务队列 |
| `api/websocket_chat.py`（旧资料） | `api/routers/chat.py` | `/ws/chat` 与 HTTP 流式接口 |
| `src/app/i18n/` | `src/messages/`、`next-intl` 配置 | 当前 i18n 资源位置不同 |

这张表也解释了旧文里“由 `handle_websocket_chat` 完成 Wiki 初始化”的说法为什么不再成立：当前 `api/routers/chat.py` 的 `handle_websocket_chat` 只处理聊天，调用的是 `research_chat`；Wiki 初始化由 `POST /wiki/tasks` 触发。

## 三、后端分层

### 1. 应用入口与路由

`api/main.py` 在导入路由前加载 `.env`，配置日志，创建 `FastAPI` 应用并注册六个 router：`system`、`auth`、`repo`、`wiki`、`chat`、`codemap`。开发模式下它会 monkey-patch `watchfiles.watch`，只监听 `api/` 下的源码目录，排除 `logs/` 和缓存目录。

主要 HTTP/WS 路由：

| 路由 | 方法 | 作用 |
| --- | --- | --- |
| `/` | GET | 动态列出可用端点 |
| `/health`、`/lang/config`、`/models/config` | GET | 健康检查、语言列表、模型配置 |
| `/repo/prepare` | POST | 建立索引；SSE 返回 `ready/progress/done/error` |
| `/repo/index/status` | GET | 查询索引文件是否存在 |
| `/wiki/tasks` | POST/GET | 提交/列出 Wiki 任务 |
| `/wiki/tasks/{task_id}` | GET | 查询任务状态 |
| `/wiki/tasks/{task_id}/stream` | GET | SSE 进度流 |
| `/api/wiki_cache` | GET/DELETE | 读取/删除 Wiki 缓存 |
| `/api/processed_projects` | GET | 列出已缓存项目 |
| `/export/wiki` | POST | 导出 Markdown 或 JSON |
| `/ws/chat`、`/chat/completions/stream` | WS/POST | 问答与深度研究 |
| `/ws/codemap`、`/codemap/stream`、`/codemap/file` | WS/POST/GET | CodeMap 生成与文件读取 |

### 2. 服务层

- `services/research.py`：`prepare_repo_index` 构造 RAG 并缓存；`research_chat` 负责 token 检查、检索、上下文拼装、深度研究提示词选择、流式调用和超限回退；
- `services/wiki/tasks.py`：`WikiTask`、`TaskRegistry`、`generate_repo_wiki`、结构确定、页面生成、重试、保存缓存；
- `services/wiki/structure.py`：读取文件树/README、检测默认分支、把模型返回的 XML 解析成 `WikiStructureModel`；
- `services/wiki/content.py`：把页面里的引用路径转换成 GitHub/GitLab/Bitbucket 链接和行号锚点；
- `services/wiki/io.py`：缓存文件命名、读写、项目列表、Markdown/JSON 导出；
- `services/codemap.py`：生成代码地图 JSON，并校验引用文件是否存在。

### 3. RAG 层

`api/rag/pipeline.py` 的 `DatabaseManager` 是索引入口：

1. `reset_database()` 清空内存状态；
2. `_create_repo()` 创建 `Repo`，必要时 `download()`；
3. `prepare_db_index()` 先尝试加载已有 `.pkl`，没有可用嵌入时重新读取文件；
4. `read_all_documents()` 使用 `config.iterate_files()` 过滤文件，读取 UTF-8（失败回退 GBK）并限制超大文件；
5. `LineTrackingTextSplitter` 按配置分块并记录 `start_line`/`end_line`；
6. `ToEmbeddings` 批量生成向量，`LocalDB.save_state()` 持久化。

`api/rag/rag.py` 的 `RAG` 不再负责聊天历史或生成器；它持有 embedder、DatabaseManager 和 FAISSRetriever。`prepare_retriever()` 会校验嵌入维度，选出数量最多的维度并过滤掉不一致的文档，然后创建 `FAISSRetriever`。

### 4. 数据存储

当前源码中的实际路径（与 `api/README.md` 的部分旧描述不同）：

```text
~/.adalflow/
├── repo/
│   ├── {owner}_{repo}/                 # 克隆的仓库（浅克隆、单分支）
│   └── databases/
│       └── {owner}_{repo}.pkl          # LocalDB 序列化索引
└── wikicache/
    └── deepwiki_cache_{type}_{owner}_{repo}_{language}.json
```

`api/repository.py` 的 `CLONE_REPO_ROOT` 是 `~/.adalflow/repo`，`get_repo_db()` 在 `repo.root_path/databases/` 下生成索引路径。Wiki 缓存不保存 token；`TaskRegistry` 只在进程内存里保存进行中的任务，进程重启后需要重新提交未完成任务。

## 四、前端结构与请求代理

当前前端是 Next.js App Router：

- `src/app/page.tsx`：仓库输入、模型选择、提交准备/生成；
- `src/app/[owner]/[repo]/page.tsx`：Wiki 展示、Ask、任务进度、导出；
- `src/app/[owner]/[repo]/slides/page.tsx`、`workshop/page.tsx`：基于 Wiki 的展示/工作坊页面；
- `src/app/wiki/projects/page.tsx`：已处理项目列表；
- `src/components/Ask.tsx`、`CodeMap.tsx`、`CodeViewer.tsx`、`Mermaid.tsx`、`WikiTreeView.tsx`：交互和可视化；
- `src/app/api/chat/stream/route.ts`：把浏览器请求转发到后端 `/chat/completions/stream`，保留 SSE 流；
- `src/app/api/repo/prepare/route.ts`：转发 `/repo/prepare` 的 SSE；
- `src/app/api/wiki/tasks/route.ts`、`[task_id]/stream/route.ts`：转发任务提交和进度流。

`SERVER_BASE_URL` 控制 Next.js 代理访问的后端地址，默认 `http://localhost:8001`。前端也保留 WebSocket 客户端（`src/utils/websocketClient.ts`），HTTP 流是兼容/回退路径。

## 五、任务状态机

Wiki 生成当前是后端异步任务，核心在 `api/services/wiki/tasks.py`：

```text
POST /wiki/tasks
   │
   ├─ 已有同 repo_key 的活动任务 → 返回 joined=true
   ├─ 已有同语言/仓库/类型的缓存 → 返回 from_cache=true
   └─ 创建 asyncio.Task
          │
          ▼
     PENDING → INDEXING（索引不存在时）
             → DETERMINING_STRUCTURE
             → GENERATING
             → COMPLETED
             └─ 任一步异常 → FAILED（记录 error）
```

几个容易忽略的边界：

- 任务键是 `repo_key = f"{type}_{owner}_{repo}"`，不包含 `language` 和 `comprehensive`；因此同一仓库/类型在已有活动任务时，即使新请求换了语言或精简/全面模式，也会返回 `joined=true` 加入已有任务，而不是启动第二个任务。缓存判断则使用 `type/owner/repo/language`；
- 并发任务数由 `DEEPWIKI_MAX_CONCURRENT_WIKI_TASKS` 控制，默认是 CPU 核数的一半（至少 1）；
- 单页生成并发由 `DEEPWIKI_WIKI_PAGE_CONCURRENCY` 控制，默认 1（顺序）；
- 每页重试次数由 `DEEPWIKI_WIKI_PAGE_RETRIES` 控制，默认 2；重试耗尽后写入错误占位内容，任务仍可能 COMPLETED；
- 终态任务在注册表中保留 `DEEPWIKI_WIKI_TASK_TTL_SECONDS`（默认 300 秒）后清理；
- 进度流每 1 秒推送一次 `progress`，终态发送 `done` 或 `error`。

## 六、配置与部署

### 配置

- `api/config/generator.json`：默认 provider、各 provider 的默认模型和模型参数；
- `api/config/embedder.json`：嵌入模型、批量大小、retriever top_k、text_splitter；
- `api/config/repo.json`：文件过滤、代码/文档扩展名、仓库大小上限；
- `api/config/lang.json`：支持语言；
- `DEEPWIKI_CONFIG_DIR`：覆盖配置目录；
- `DEEPWIKI_PUBLIC_LOCAL_REPOS`：允许公开访问的本地仓库绝对路径列表（默认空，路由会拒绝）；
- `DEEPWIKI_MAX_CONCURRENT_RAG`：RAG 准备并发上限，默认 4。

### Docker / Helm

仓库提供 `docker-compose.yml`、`Dockerfile`、`Dockerfile-litellm` 和 `charts/deepwiki-open`。README 给出的 Helm 用法是创建 Secret、安装 chart、端口转发 3000/8001。生产部署时应检查：

- `~/.adalflow` 是否持久化到卷；
- API key 是否通过 Secret/环境变量注入，而不是写入镜像；
- 前端 `SERVER_BASE_URL` 是否指向容器内后端；
- 是否把 pprof/本地仓库结构等调试能力暴露到公网；
- 反向代理是否关闭 SSE 缓冲（`X-Accel-Buffering: no`）。

## 七、验证建议

当前仓库测试分为 `tests/backend/`、`tests/frontend/`、`tests/unit/`、`tests/integration/` 等。静态/纯逻辑改动可以优先运行：

```bash
pytest tests/backend/services/test_wiki_structure.py
pytest tests/backend/services/test_wiki_task.py
pytest tests/backend/services/test_wiki_content.py
pytest tests/backend/routers/test_wiki_tasks_api.py
npm test
```

涉及真实模型、GitHub/GitLab 克隆或嵌入的测试需要对应 key 和网络，不能仅凭单元测试通过就声称端到端已验证。本文没有在本地启动 DeepWiki 服务；结论来自对上述快照源码和配置的静态核对。

## 八、参考

- [当前仓库](https://github.com/AsyncFuncAI/deepwiki-open/tree/ae9300cac413ff3bdac963043859b299410a5f24)
- [`api/main.py`](https://github.com/AsyncFuncAI/deepwiki-open/blob/ae9300cac413ff3bdac963043859b299410a5f24/api/main.py)
- [`api/services/wiki/tasks.py`](https://github.com/AsyncFuncAI/deepwiki-open/blob/ae9300cac413ff3bdac963043859b299410a5f24/api/services/wiki/tasks.py)
- [`api/rag/pipeline.py`](https://github.com/AsyncFuncAI/deepwiki-open/blob/ae9300cac413ff3bdac963043859b299410a5f24/api/rag/pipeline.py)
- [`src/app/[owner]/[repo]/page.tsx`](https://github.com/AsyncFuncAI/deepwiki-open/blob/ae9300cac413ff3bdac963043859b299410a5f24/src/app/%5Bowner%5D/%5Brepo%5D/page.tsx)
