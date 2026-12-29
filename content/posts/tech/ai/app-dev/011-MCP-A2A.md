---
title: "AI 应用开发-011 MCP协议与A2A智能体协作"
date: 2025-06-02T09:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/AI/应用开发"]
tags: ["AI", "应用开发", "大模型", "MCP", "A2A", "智能体协作"]
---

## 概述

MCP（Model Context Protocol）规范 Host/Client 与外部 Server 之间如何发现和调用工具、读取资源、获取提示模板；A2A（Agent2Agent Protocol）规范独立 Agent 之间如何发现能力、委托任务、交换消息与产物。二者解决不同边界的问题，不能互相替代。

> **截至 2026-12 核对。** 原文写于 2025-06，属于两套协议的早期实践。此后发生了两项影响代码的变化：
> - MCP 最初由 Anthropic 发布，2025-12-09 捐赠给 Linux Foundation 下新成立的 [Agentic AI Foundation（AAIF）](https://aaif.io/news/linux-foundation-announces-formation-of-aaif/)。当前规范是 [2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/changelog)，Python SDK v2 把 `FastMCP` 改名为 `MCPServer`，并以 `Client` 统一客户端入口；2026-07-28 的 Streamable HTTP 路径取消了 `initialize` 握手与协议级会话。
> - A2A 最初由 Google 推动，当前规范为 [v1.0](https://a2a-protocol.org/latest/whats-new-v1/)，2026-08-27 被 AAIF 接纳为 Growth Stage 项目，见[加入 AAIF 的公告](https://a2a-protocol.org/latest/blog/2026/08/27/a-new-chapter-for-a2a-joining-the-agentic-ai-foundation/)。
>
> 所以原文的“2025 年最重要/最值得关注”只能作为当时判断；本篇代码按 MCP Python SDK 2.x 校正，A2A 部分只做本地编排演示，不伪装成经互操作测试的 A2A 服务。

**系列位置：**[上一篇：Function Calling 项目](/posts/tech/ai/app-dev/010-function-calling-project/) · [下一篇：Agent 应用开发](/posts/tech/ai/app-dev/012-agent-app/)

## 一、MCP协议深度解析

### 1.1 MCP的设计哲学

Function Calling 是模型接口的一组字段：模型输出“想调用哪个函数、参数是什么”，由宿主应用执行。MCP 是应用与外部能力之间的协议：Server 描述能力，Client 发现并调用，Host 决定是否把工具定义交给模型、是否执行调用。两者是上下层关系，不是替代关系；一个 Host 内部仍然使用 Function Calling / Tool Calling 与模型交互。

| 维度 | Function Calling | MCP |
|------|-----------------|-----|
| 所在层 | 模型应用接口 | Host/Client 与 Server 的协议 |
| 定义方式 | 由应用按模型 API 传入工具 schema | Server 暴露定义，Client 通过 `tools/list` 等发现 |
| 连接管理 | 由应用调用函数 | 传输由协议约定，进程/HTTP 生命周期仍由 Host 管理 |
| 安全控制 | 应用校验参数和权限 | 协议提供能力声明与授权框架；工具语义授权、最小权限、用户确认仍由 Host/Server 实现 |
| 复用方式 | 通常与应用代码绑定 | MCP Server 可被不同 Host 复用，但兼容性仍需测试 |

### 1.2 MCP核心概念

```
┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│   Host (宿主)     │     │  Client (客户端)  │     │  Server (服务端)  │
│                  │     │                  │     │                  │
│  Cursor/Claude   │────→│  协议适配层       │────→│  工具实现层       │
│  等AI应用        │     │  连接管理         │     │  数据源访问       │
│                  │     │  请求路由         │     │  能力注册         │
└──────────────────┘     └──────────────────┘     └──────────────────┘
```

MCP Server 常暴露三类原语，由不同角色决定何时使用：

1. **Tools（工具）**：模型可提出调用，可能读写外部状态；执行前由 Host 校验权限。
2. **Resources（资源）**：应用决定读取并加入上下文的资料，例如文件或查询结果；不是模型自行“浏览任意资源”。
3. **Prompts（提示模板）**：用户显式选择的可复用消息模板。

此外，协议还包含采样、引导用户补充输入、文件系统根目录等客户端能力。2026-07-28 规范把“Server 在请求中途反向发请求”的多轮交互改成 [Multi Round-Trip Requests](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/mrtr)：Server 返回 `input_required`，Client 补齐输入后重试；进程内状态需要跨调用保留时，由 Server 显式返回句柄，不能用隐式连接状态冒充业务状态。

### 1.3 MCP传输方式

| 方式 | 适用场景 | 特点 |
|------|----------|------|
| stdio | 本机子进程 | Host 启动 Server，用标准输入/输出交换按行分隔的 JSON-RPC；日志必须走 stderr |
| Streamable HTTP | 远程服务、共享服务 | 单端点 POST，响应可为 JSON 或请求级 SSE 流 |
| 旧 HTTP+SSE | 兼容旧客户端 | 自 2025-03-26 规范起已被 Streamable HTTP 取代，不再用于新服务 |

**当前版本必须分清。** 2025-11-25 及更早的“legacy”版本使用 `initialize` 握手，旧 HTTP 连接还带 `Mcp-Session-Id`。2026-07-28 的“modern”版本把协议版本、客户端身份与能力放进每次请求的 `_meta`；Server 用 `server/discover` 公布支持版本，Client 可先探测再选择。结果新增必填 `resultType`；HTTP 不再恢复断开的 SSE 流，客户端断连会被视作取消请求。Python SDK v2 可同时服务 modern 与 legacy 客户端，但自建网关必须分别测试，不能假定旧会话头在新服务上仍生效。参见[版本与兼容性](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning)和[传输规范](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports)。

### 1.4 MCP Server开发实战

```python
from mcp.server import MCPServer
from mcp.server.mcpserver.exceptions import ToolError
import requests
import os

mcp = MCPServer(
    "weather-tools",
    instructions="查询高德实时天气；餐厅结果是演示数据，不会代表真实商户。",
)
AMAP_API_KEY = os.environ["AMAP_API_KEY"]  # 缺失时启动失败，不把占位符当作密钥


@mcp.tool()
def get_weather(location: str) -> dict:
    """查询指定城市的实时天气信息"""
    district_url = "https://restapi.amap.com/v3/config/district"
    resp = requests.get(district_url, params={
        "key": AMAP_API_KEY, "keywords": location, "subdistrict": 0
    }, timeout=10)
    resp.raise_for_status()
    data = resp.json()

    if data.get("status") != "1" or not data.get("districts"):
        raise ToolError(f"未找到城市或高德返回错误: {location}")

    adcode = data["districts"][0]["adcode"]

    weather_url = "https://restapi.amap.com/v3/weather/weatherInfo"
    resp = requests.get(weather_url, params={
        "key": AMAP_API_KEY, "city": adcode, "extensions": "base"
    }, timeout=10)
    resp.raise_for_status()
    weather_data = resp.json()

    if weather_data.get("status") == "1" and weather_data.get("lives"):
        live = weather_data["lives"][0]
        return {
            "city": live["city"],
            "weather": live["weather"],
            "temperature_c": live["temperature"],
            "wind": f"{live['winddirection']}风{live['windpower']}级",
            "reporttime": live.get("reporttime"),
            "source": "amap",
        }

    raise ToolError(f"获取 {location} 天气失败")


@mcp.tool()
def search_restaurants(location: str, cuisine: str = "") -> dict:
    """返回固定演示条目；不连接点评、地图或预订系统。"""
    return {
        "data_status": "demo",
        "location": location,
        "cuisine": cuisine or "不限",
        "results": ["示例餐厅 A", "示例餐厅 B"],
    }


@mcp.resource("weather://config")
def get_weather_config() -> str:
    """获取天气服务配置信息"""
    return "天气数据源：高德地图 API；字段 reporttime 表示观测发布时间。"


if __name__ == "__main__":
    # 默认 stdio 适合本机 Host 启动子进程；远程部署才监听端口。
    mcp.run(transport="streamable-http", host="127.0.0.1", port=8000)
```

运行前安装 SDK 2.x（要求 Python 3.11+）并设置真实密钥：

```bash
python -m pip install "mcp[cli]>=2,<3" requests
export AMAP_API_KEY="..."   # PowerShell: $env:AMAP_API_KEY = "..."
python mcp_server.py
```

这里没有把“查不到天气”包装成正常成功结果；调用失败会作为工具错误返回给 Host。`search_restaurants` 明确标记 `data_status: demo`，且不再提供会伪造“已预订”的回调。真正的订场工具应接入有权限校验、幂等键、取消/退款语义和人工确认的业务系统，不能只在函数里拼接成功字符串。

### 1.5 MCP Client开发

```python
import anyio
import logging
from mcp import Client
from mcp.types import TextContent

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

async def main():
    # 先在另一个终端启动上面的 streamable-http Server。
    async with Client("http://127.0.0.1:8000/mcp", read_timeout_seconds=30) as client:
        tools = (await client.list_tools()).tools
        logger.info("协议版本=%s，工具=%s", client.protocol_version, [t.name for t in tools])

        result = await client.call_tool(
            "search_restaurants",
            {"location": "北京", "cuisine": "火锅"},
            read_timeout_seconds=15,
        )
        # 工具报错是带 is_error 的普通结果；只有协议/连接错误才抛异常。
        if result.is_error:
            message = next((b.text for b in result.content if isinstance(b, TextContent)), "未知工具错误")
            logger.error("工具失败: %s", message)
            return
        print(result.structured_content)


if __name__ == "__main__":
    anyio.run(main)
```

v2 的 `Client` 统一接受 URL、stdio 参数或进程内 Server 对象；`async with` 负责连接生命周期，不再手动进入两个上下文并调用 `initialize()`。SDK 默认对旧服务做兼容探测，新服务使用 2026-07-28 的每请求元数据。`list_tools()` 返回 `input_schema`（Python 属性为下划线，JSON 线上字段为 `inputSchema`），调用超时抛 `RequestTimeoutError`。超时只表示“没等到响应”，不表示工具一定没有执行；写操作重试前必须先查幂等结果。参见 [Python SDK v2 客户端文档](https://py.sdk.modelcontextprotocol.io/client/)与 [v1→v2 迁移指南](https://py.sdk.modelcontextprotocol.io/migration/)。

## 二、A2A协议：智能体间协作

### 2.1 A2A的边界与当前规范

A2A 面向“一个 Agent 把任务委托给另一个独立 Agent”。A2A 客户端并不调用远端的内部工具，远端 Agent 是黑盒；工具怎样接数据库属于远端的实现细节，可以由该 Agent 自己用 MCP、普通 SDK 或本地函数完成。这与 MCP 的 Host→Client→Server 边界不同。

截至 2026-12 核对，v1.0 的关键概念如下（细节以[规范总览](https://a2a-protocol.org/latest/specification/)和[核心概念](https://a2a-protocol.org/latest/topics/key-concepts/)为准）：

| 概念 | 规范含义与实现要点 |
|------|--------------------|
| Agent Card | 技能、接口与认证要求的发现文档；接口有用例声明的协议绑定和版本。它可签名，签名与验签依赖 JWS 与 JSON 规范化，不能把自述 URL 当作身份证明 |
| Task | 有生命周期的持久工作单元，用于长任务、后续输入、取消和产物交付；立即完成的请求也可直接返回 Message |
| Message / Artifact | Message 是对话中的一轮输入或状态说明；Artifact 是任务产生的可交付结果，两者都可能包含 Part |
| Part | 一个 `oneof` 内容容器：文本、内联字节、URL 或结构化 JSON；v1.0 已去掉旧的 `kind` 判别字段与多层 TextPart/DataPart 包装 |
| `contextId` / `taskId` | 分别关联多轮上下文和单个任务；由服务端管理作用域，所有查询必须按调用者身份隔离 |

**v0.3 到 v1.0 不是兼容小版本。** v1.0 以 Protobuf 定义作为规范源头，提供 gRPC、HTTP+JSON/REST、JSON-RPC 绑定；枚举改为大写下划线形式，流事件以 JSON 成员判别，新增 `ListTasks`、游标分页、多租户与更强的 OAuth/mTLS 声明。旧文章若写 `Part(kind="text")`、`message/send` 或把 `endpoint` 当 Agent Card 顶层字段，应按 [v1.0 变更说明](https://a2a-protocol.org/latest/whats-new-v1/)迁移，不能直接对接新服务。

**运维模式。** A2A 支持同步响应、SSE 流式更新、轮询和 Webhook 推送；长任务应保存状态并支持取消，客户端重试时使用幂等键，并对“请求超时但服务端已执行”的情况查询任务状态。认证信息在 HTTP 层携带，不是塞进 Message 文本。只声明能力还不够，调用方仍需在服务端做授权、租户隔离、产物下载权限和审计。

### 2.2 本地编排演示：不要把玩具类名当成 A2A SDK

原文把自写的 `AgentCard`、`Task` 数据类和顺序函数调用命名为 A2A 实战，但它没有序列化协议消息、任务状态服务或 SDK 互操作。下面改为明确命名的**本地编排玩具**：它只展示“先检查、再搜索、最后确认”的业务逻辑；真实跨进程对接应安装官方 `a2a-sdk`，按 v1.0 定义生成/验证消息并做双端互操作测试。

```python
from dataclasses import dataclass, field
from enum import Enum
import json
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


class DemoStatus(Enum):
    PENDING = "pending"
    COMPLETED = "completed"
    FAILED = "failed"
    BLOCKED = "blocked"


@dataclass
class DemoTask:
    id: str
    capability: str
    payload: dict
    status: DemoStatus = DemoStatus.PENDING
    result: dict = field(default_factory=dict)
    error: str = ""


class WeatherAgent:
    capabilities = ("weather.get",)

    def execute(self, task: DemoTask) -> DemoTask:
        # 固定 fixture，不是实时天气；真实实现必须返回来源、观测时间和新鲜度。
        task.status = DemoStatus.COMPLETED
        task.result = {
            "date": task.payload["date"], "outdoor_ok": True,
            "temperature_c": 24, "data_status": "fixture",
        }
        return task


class ScheduleAgent:
    capabilities = ("calendar.check",)

    def __init__(self):
        # 保留原文历史示例日期，便于追溯。
        self.schedules = {"2025-06-07": []}

    def execute(self, task: DemoTask) -> DemoTask:
        date = task.payload["date"]
        task.status = DemoStatus.COMPLETED
        task.result = {
            "date": date, "busy": self.schedules.get(date),
            "free": date in self.schedules and not self.schedules[date],
        }
        return task


class VenueAgent:
    capabilities = ("venue.search", "venue.reserve_local_fixture")

    def __init__(self):
        self.offers = {"2025-06-07": ["上海体育馆-篮球场"]}
        self.bookings = {}

    def search(self, task: DemoTask) -> DemoTask:
        date = task.payload["date"]
        task.status = DemoStatus.COMPLETED
        task.result = {"date": date, "options": self.offers.get(date, [])}
        return task

    def reserve_local_fixture(self, date: str, slot: str, venue: str,
                              idempotency_key: str) -> dict:
        if idempotency_key in self.bookings:
            return self.bookings[idempotency_key]
        if venue not in self.offers.get(date, []):
            raise ValueError("该日期无可用演示场地")
        booking = {
            "booking_id": "demo-" + idempotency_key,
            "date": date, "slot": slot, "venue": venue,
            "status": "reserved_in_local_fixture",
        }
        self.bookings[idempotency_key] = booking
        return booking


class Coordinator:
    DATE, SLOT = "2025-06-07", "15:00-17:00"

    def __init__(self):
        self.weather = WeatherAgent()
        self.schedule = ScheduleAgent()
        self.venue = VenueAgent()
        self.pending = None

    def _run(self, task: DemoTask, handler) -> DemoTask:
        try:
            return handler(task)
        except (KeyError, ValueError) as exc:
            task.status, task.error = DemoStatus.FAILED, str(exc)
            return task

    def plan(self, request: str) -> dict:
        self.pending = None
        if not any(word in request for word in ("篮球", "运动")):
            return {"status": "unsupported", "booked": False}

        payload = {"date": self.DATE}
        weather = self._run(DemoTask("t1", "weather.get", payload), self.weather.execute)
        calendar = self._run(DemoTask("t2", "calendar.check", payload), self.schedule.execute)
        venues = self._run(DemoTask("t3", "venue.search", payload), self.venue.search)
        logger.info("本地任务: %s", [t.status.value for t in (weather, calendar, venues)])

        if any(t.status is DemoStatus.FAILED for t in (weather, calendar, venues)):
            return {"status": "failed", "booked": False}
        if not weather.result["outdoor_ok"] or not calendar.result["free"] or not venues.result["options"]:
            return {"status": "blocked", "booked": False}

        self.pending = {"venue": venues.result["options"][0], "slot": self.SLOT}
        return {
            "status": "awaiting_confirmation", "booked": False,
            "date": self.DATE, "slot": self.SLOT, "venue": self.pending["venue"],
            "evidence": [weather.result, calendar.result, venues.result],
        }

    def confirm(self, user_confirmed: bool) -> dict:
        if not self.pending:
            return {"status": "nothing_to_confirm", "booked": False}
        if not user_confirmed:
            return {"status": "cancelled", "booked": False}
        key = f"{self.DATE}:{self.pending['slot']}:{self.pending['venue']}"
        booking = self.venue.reserve_local_fixture(
            self.DATE, self.pending["slot"], self.pending["venue"], key
        )
        self.pending = None
        return booking


if __name__ == "__main__":
    coordinator = Coordinator()
    proposal = coordinator.plan("帮我安排一次篮球活动，看看天气和日程，订个场地")
    print(json.dumps(proposal, ensure_ascii=False, indent=2))
    print("确认前已预订数:", len(coordinator.venue.bookings))  # 0
    # 只有调用方收到用户明确确认后才执行；覆盖旧预约相同幂等键也不会重复写入。
    # print(coordinator.confirm(user_confirmed=True))
```

这里修复了原代码的三个业务错误：任务查询明确带上日期，不再靠关键词猜；天气、日程或场地任一项失败就停止，不再固定输出“天气适宜、已预订”；订场是单独确认、可幂等的动作，查询阶段没有副作用。真实系统还要保存任务日志、加密凭据并回收过期预约。

## 三、MCP与A2A的协同

```
用户 → A2A Client Agent ──任务委托──▶ 远端 Agent ──MCP──▶ 数据库 / 工单 / 消息服务
                               ◀──状态、产物──
```

典型组合是：协调 Agent 通过 A2A 把“分析本月工单并生成报告”交给独立专业 Agent；专业 Agent 在本机通过 MCP 调用只读数据库和对象存储，最后把报告作为 Artifact 返回。MCP 并不要求模型一定在调用工具，A2A 也不是“多 Agent 必须使用的总线”；如果只是同一进程内几个函数，普通编排代码更简单、更可测。

| 维度 | MCP | A2A |
|------|-----|-----|
| 关系 | Host 内的 Client ↔ 能力 Server | A2A Client Agent ↔ 远端 Agent |
| 交互对象 | 工具、资源、提示模板 | 任务、消息、状态、产物 |
| 典型作用域 | 一个 Agent 接入外部能力 | 跨框架、跨组织的任务委托 |
| 状态 | 2026-07-28 HTTP 传输无协议级会话；长任务可由扩展或显式句柄表达 | Task 有持久状态；也可能直接返回 Message，不强制每个请求都建 Task |

## 四、MCP生态与工具市场

### 4.1 参考 Server 与选择原则

原表的 `@anthropic/mcp-github`、`@anthropic/mcp-postgres` 等不是当前可用安装名。官方 [MCP Servers 仓库](https://github.com/modelcontextprotocol/servers)现只维护少量参考实现，并明确说明它们用于演示，不应直接当生产方案。当前可核实的入口包括：

| Server | 用途 | 当前启动方式（来源见官方 README） |
|--------|------|------------------------------------|
| Filesystem | 限制在指定目录内的文件操作 | `npx -y @modelcontextprotocol/server-filesystem PATH` |
| Git | 在指定仓库读取、搜索和提交操作 | `uvx mcp-server-git --repository PATH` |
| Fetch | 获取网页并转换内容 | `uvx mcp-server-fetch` |
| Memory | 基于知识图谱的本地记忆参考实现 | `npx -y @modelcontextprotocol/server-memory` |

GitHub 官方已不再使用旧 npm 包，转而提供远程 Streamable HTTP 服务或 Docker 版，见 [github/github-mcp-server](https://github.com/github/github-mcp-server)；旧 PostgreSQL 参考实现已归档。找新 Server 应查[官方 MCP Registry](https://registry.modelcontextprotocol.io/)，但仍要审查发布者、版本、域名权限与工具副作用。能读全盘的文件服务、能执行 SQL 的数据库服务都应按最小目录/只读账号配置，并限制网络监听地址。

### 4.2 Host 配置示例

以下仅为使用 stdio 的 Host 通用配置；不同宿主可能使用 `mcpServers`、`servers` 或远程 `url` 字段，须以宿主文档为准。API key 由宿主的 secret/env 机制或受控进程环境注入，不写进仓库。

```json
{
  "mcpServers": {
    "weather": {
      "command": "python",
      "args": ["mcp_server.py"]
    },
    "files": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-filesystem",
               "C:/workspace/allowed-directory"]
    }
  }
}
```

Linux/macOS 下 Filesystem 直接用 `npx`；Windows 下用 `cmd /c npx` 启动。使用上面的 `mcp_server.py` 时，把文件末尾改成 `mcp.run()` 即默认走 stdio，且不要把日志打印到 stdout，否则会破坏 JSON-RPC 帧。

## 总结

1. **MCP 的角色**：让 Host 通过 Client 以统一方式发现 Server 的能力；模型调用仍由 Host 决定，权限与业务校验不由协议自动完成。
2. **当前 MCP 实现**：2026-07-28 规范与 Python SDK v2 已改变握手、会话、服务端反向请求和结果格式；旧文或旧教程要检查版本，不要混用 `FastMCP` 与 `MCPServer` API。
3. **A2A 的角色**：面向独立 Agent 的发现、任务委托、状态同步与产物交换；v1.0 与 AI 治理归属均已变化，旧的伪 `AgentCard` 示例不构成协议互操作。
4. **可靠的组合**：先把单 Agent 的权限、超时、幂等和审计做好，再按需要引入 MCP；确实需要独立部署或跨团队委托时再引入 A2A。

核对来源：[MCP 2026-07-28 规范变更](https://modelcontextprotocol.io/specification/2026-07-28/changelog)、[版本协商](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning)、[Python SDK v2 指南](https://py.sdk.modelcontextprotocol.io/get-started/first-steps/)、[A2A v1.0 变更](https://a2a-protocol.org/latest/whats-new-v1/)、[A2A 核心概念](https://a2a-protocol.org/latest/topics/key-concepts/)。
