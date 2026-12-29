---
title: "AI 应用开发-010 Function Calling项目实战"
date: 2025-06-01T09:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/AI/应用开发"]
tags: ["AI", "应用开发", "大模型", "Function Calling", "项目实战"]
---

## 概述

Function Calling 让模型按约定参数请求应用执行外部操作，但“模型会发起调用”不等于“应用可以安全执行”。本章保留 2025-06 的三个入门项目，并把最容易演示成功、上线失败的环节补上：只读数据库、查询结果与图表绑定、会话状态、工具异常、写操作确认以及模拟数据标识。

> **截至 2026-12 核对。** 本文代码沿用阿里云 DashScope 的 `Generation.call` 历史写法，便于与原文对照；该调用方式目前仍在百炼的兼容范围内，[Qwen4-Max 官方文档](https://help.aliyun.com/zh/model-studio/qwen4-max)同时列出 DashScope、OpenAI Chat Completions、Responses 与 Anthropic Messages 接口。新项目应优先选用团队已有的统一网关并固定模型快照，不要假定本文的 `qwen-plus` 永远指向同一能力版本。Function Calling 的参数规范以所选接口为准，参见[百炼工具调用文档](https://help.aliyun.com/zh/model-studio/qwen-function-calling)。本章不连接真实行情或券商系统；金融项目全部是可离线运行的模拟数据。

**系列位置：**[上一篇：LangChain](/posts/tech/ai/app-dev/009-langchain/) · [下一篇：MCP 与 A2A](/posts/tech/ai/app-dev/011-MCP-A2A/)

## 一、项目一：数据库查询可视化助手

### 1.1 项目目标

用户通过自然语言查询数据库，系统自动生成SQL、执行查询、并将结果可视化展示。

### 1.2 完整实现

```python
from __future__ import annotations

import dashscope
import json
import logging
import os
import sqlite3
import time
from contextlib import closing
from pathlib import Path
from uuid import uuid4

import pandas as pd

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

dashscope.api_key = os.environ["DASHSCOPE_API_KEY"]  # 缺少时立即失败，不发送占位密钥
MAX_ROWS = 200


DB_SCHEMA = """
表: sales（销售记录）
- id INTEGER PRIMARY KEY
- product VARCHAR 产品名称
- category VARCHAR 类别
- amount DECIMAL 销售金额
- region VARCHAR 区域
- sale_date DATE 销售日期
"""


functions = [
    {
        "name": "query_database",
        "description": "执行SQL查询并返回结果",
        "parameters": {
            "type": "object",
            "properties": {
                "sql": {
                    "type": "string",
                    "description": "SQLite查询语句，仅支持SELECT"
                }
            },
            "required": ["sql"]
        }
    },
    {
        "name": "visualize_data",
        "description": "将查询结果可视化为图表",
        "parameters": {
            "type": "object",
            "properties": {
                "chart_type": {
                    "type": "string",
                    "enum": ["bar", "line", "pie"],
                    "description": "图表类型"
                },
                "title": {
                    "type": "string",
                    "description": "图表标题"
                },
                "x_field": {
                    "type": "string",
                    "description": "X轴字段名"
                },
                "y_field": {
                    "type": "string",
                    "description": "Y轴字段名"
                },
                "series_field": {
                    "type": "string",
                    "description": "可选分组字段，例如 region；折线图用不同颜色区分各组"
                }
            },
            "required": ["chart_type", "title", "x_field", "y_field"],
            "additionalProperties": False
        }
    }
]


class AnalyticsTools:
    """一次会话一个实例：图表只能使用本会话最近一次查询的结果。"""

    def __init__(self, db_path: str = "sales.db", output_dir: str = "output"):
        self.db_path = db_path
        self.output_dir = Path(output_dir)
        self.last_result: pd.DataFrame | None = None

    def query_database(self, sql: str) -> str:
        if not isinstance(sql, str) or not sql.strip():
            return json.dumps({"error": "sql 必须是非空字符串"}, ensure_ascii=False)

        def only_read(action, arg1, arg2, dbname, trigger):
            allowed = {
                sqlite3.SQLITE_SELECT,
                sqlite3.SQLITE_READ,
                sqlite3.SQLITE_FUNCTION,
                sqlite3.SQLITE_RECURSIVE,
            }
            return sqlite3.SQLITE_OK if action in allowed else sqlite3.SQLITE_DENY

        deadline = time.monotonic() + 2.0
        try:
            # 文件以只读模式打开；authorizer 再拒绝 ATTACH、PRAGMA 写和所有写操作。
            # 这不是靠关键字黑名单：注释、子查询、CTE 都不会把 DROP 等词误判成语句。
            uri = f"{Path(self.db_path).resolve().as_uri()}?mode=ro"
            with closing(sqlite3.connect(uri, uri=True)) as conn:
                conn.row_factory = sqlite3.Row
                conn.execute("PRAGMA query_only = ON")
                conn.set_authorizer(only_read)
                conn.set_progress_handler(
                    lambda: int(time.monotonic() > deadline), 10_000
                )
                cursor = conn.execute(sql)
                if cursor.description is None:
                    raise ValueError("SQL 没有返回结果集")
                columns = [item[0] for item in cursor.description]
                rows = [tuple(row) for row in cursor.fetchmany(MAX_ROWS + 1)]

            if len(rows) > MAX_ROWS:
                return json.dumps(
                    {"error": f"结果超过 {MAX_ROWS} 行，请先用 SQL 聚合、筛选或分页"},
                    ensure_ascii=False,
                )
            df = pd.DataFrame(rows, columns=columns)
            self.last_result = df
            return json.dumps(
                {
                    "columns": columns,
                    "row_count": len(df),
                    "rows": df.to_dict(orient="records"),
                },
                ensure_ascii=False,
                default=str,
            )
        except (sqlite3.Error, ValueError) as exc:
            return json.dumps({"error": f"查询失败: {exc}"}, ensure_ascii=False)

    def visualize_data(
        self,
        chart_type: str,
        title: str,
        x_field: str,
        y_field: str,
        series_field: str = "",
    ) -> str:
        try:
            import plotly.express as px

            df = self.last_result
            if df is None or df.empty:
                return json.dumps({"error": "请先调用 query_database"}, ensure_ascii=False)
            needed = {x_field, y_field} | ({series_field} if series_field else set())
            missing = needed - set(df.columns)
            if missing:
                return json.dumps({"error": f"结果中不存在字段: {sorted(missing)}"}, ensure_ascii=False)

            color = series_field or None
            if chart_type == "bar":
                fig = px.bar(df, x=x_field, y=y_field, color=color, title=title)
            elif chart_type == "line":
                fig = px.line(
                    df.sort_values(x_field), x=x_field, y=y_field,
                    color=color, markers=True, title=title,
                )
            elif chart_type == "pie":
                values = pd.to_numeric(df[y_field], errors="raise")
                if (values < 0).any():
                    return json.dumps({"error": "饼图数值不得为负"}, ensure_ascii=False)
                fig = px.pie(df, names=x_field, values=y_field, title=title)
            else:
                return json.dumps({"error": f"不支持的图表类型: {chart_type}"}, ensure_ascii=False)

            self.output_dir.mkdir(parents=True, exist_ok=True)
            # 不用模型生成的标题拼路径，避免 ../ 和重名覆盖。
            output_path = self.output_dir / f"chart-{uuid4().hex}.html"
            fig.write_html(output_path, include_plotlyjs="cdn")
            return json.dumps({"status": "success", "path": str(output_path)}, ensure_ascii=False)
        except Exception as exc:
            return json.dumps({"error": f"绘图失败: {exc}"}, ensure_ascii=False)


def run_conversation(query: str, max_rounds: int = 5) -> str:
    tools = AnalyticsTools()
    messages = [{"role": "user", "content": query}]

    system_msg = {
        "role": "system",
        "content": f"""你是一个数据分析助手。你可以查询数据库并生成可视化图表。

数据库Schema：
{DB_SCHEMA}

请根据用户需求，先查询数据，再生成可视化。"""
    }
    messages.insert(0, system_msg)

    for _ in range(max_rounds):
        response = dashscope.Generation.call(
            model="qwen-plus",
            messages=messages,
            functions=functions,
            result_format="message"
        )

        if response.status_code != 200:
            return f"API调用失败: {response.message}"

        choice = response.output.choices[0]
        message = choice.message
        messages.append(dict(message))

        if choice.finish_reason == "function_call":
            func_call = message.function_call
            func_name = func_call["name"]
            try:
                func_args = json.loads(func_call["arguments"])
                if not isinstance(func_args, dict):
                    raise ValueError("arguments 必须是 JSON 对象")
            except (json.JSONDecodeError, ValueError) as exc:
                func_result = json.dumps({"error": f"参数不是合法 JSON 对象: {exc}"}, ensure_ascii=False)
                func_name = func_call["name"]
            else:
                handler = getattr(tools, func_name, None)
                if handler is None:
                    func_result = json.dumps({"error": f"未知工具: {func_name}"}, ensure_ascii=False)
                else:
                    logger.info("调用函数 %s, 参数 %s", func_name, func_args)
                    func_result = handler(**func_args)

            messages.append({
                "role": "function",
                "name": func_name,
                "content": func_result
            })
        else:
            return message.content or ""

    return "达到最大轮次限制"


def init_sales_db():
    conn = sqlite3.connect("sales.db")
    cursor = conn.cursor()
    cursor.execute("""CREATE TABLE IF NOT EXISTS sales (
        id INTEGER PRIMARY KEY, product VARCHAR, category VARCHAR,
        amount DECIMAL, region VARCHAR, sale_date DATE)""")

    import random
    random.seed(42)
    products = [
        ("笔记本电脑", "电子产品"), ("手机", "电子产品"), ("平板", "电子产品"),
        ("运动鞋", "服装"), ("羽绒服", "服装"), ("T恤", "服装"),
        ("咖啡机", "家电"), ("吸尘器", "家电"), ("微波炉", "家电")
    ]
    regions = ["华东", "华南", "华北", "西南", "华中"]

    if cursor.execute("SELECT COUNT(*) FROM sales").fetchone()[0] == 0:
        for i in range(200):
            product, category = random.choice(products)
            amount = round(random.uniform(100, 10000), 2)
            region = random.choice(regions)
            month = random.randint(1, 12)
            cursor.execute(
                "INSERT INTO sales VALUES (?,?,?,?,?,?)",
                (i + 1, product, category, amount, region, f"2025-{month:02d}-{random.randint(1,28):02d}")
            )
    conn.commit()
    conn.close()


if __name__ == "__main__":
    init_sales_db()

    queries = [
        "各产品类别的总销售额是多少？用柱状图展示",
        "华东和华南各月销售额趋势对比，用折线图展示"
    ]

    for q in queries:
        print(f"\n用户: {q}")
        result = run_conversation(q)
        print(f"助手: {result}")
```

运行项目一前安装 `dashscope pandas plotly` 并准备真实 `DASHSCOPE_API_KEY`；SQL 与绘图工具本身不需要模型密钥，可在单元测试中直接调用。`plotly` 缺失时绘图工具返回明确错误，不影响只读查询测试。

## 二、项目二：智能日程管理助手

### 2.1 项目目标

通过自然语言管理日程，支持添加、查询、删除日程，并支持多轮对话。

### 2.2 完整实现

```python
import dashscope
import json
import logging
import os
from datetime import datetime, timedelta

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

dashscope.api_key = os.getenv("DASHSCOPE_API_KEY", "sk-xxx")


schedule_db: list[dict] = []
next_schedule_id = 1


schedule_functions = [
    {
        "name": "add_schedule",
        "description": "添加一条日程",
        "parameters": {
            "type": "object",
            "properties": {
                "title": {"type": "string", "description": "日程标题"},
                "date": {"type": "string", "description": "日期，格式YYYY-MM-DD"},
                "time": {"type": "string", "description": "时间，格式HH:MM"},
                "duration_minutes": {"type": "integer", "description": "持续时长（分钟）"},
                "location": {"type": "string", "description": "地点（可选）"}
            },
            "required": ["title", "date", "time"]
        }
    },
    {
        "name": "query_schedule",
        "description": "查询日程",
        "parameters": {
            "type": "object",
            "properties": {
                "date": {"type": "string", "description": "查询日期，格式YYYY-MM-DD"},
                "date_range_start": {"type": "string", "description": "范围开始日期"},
                "date_range_end": {"type": "string", "description": "范围结束日期"}
            }
        }
    },
    {
        "name": "delete_schedule",
        "description": "删除日程",
        "parameters": {
            "type": "object",
            "properties": {
                "schedule_id": {"type": "integer", "description": "日程ID"}
            },
            "required": ["schedule_id"]
        }
    }
]


def add_schedule(title: str, date: str, time: str, duration_minutes: int = 60, location: str = "") -> str:
    global next_schedule_id
    try:
        if not title.strip():
            return json.dumps({"status": "error", "message": "标题不能为空"}, ensure_ascii=False)
        datetime.strptime(date, "%Y-%m-%d")
        datetime.strptime(time, "%H:%M")
    except ValueError as exc:
        return json.dumps({"status": "error", "message": f"日期或时间格式错误: {exc}"}, ensure_ascii=False)
    if not 1 <= duration_minutes <= 24 * 60:
        return json.dumps({"status": "error", "message": "时长须在 1 到 1440 分钟之间"}, ensure_ascii=False)

    # 删除后再新增也不能复用旧 ID；生产环境应由数据库序列生成。
    schedule_id = next_schedule_id
    next_schedule_id += 1
    schedule = {
        "id": schedule_id,
        "title": title,
        "date": date,
        "time": time,
        "duration_minutes": duration_minutes,
        "location": location
    }
    schedule_db.append(schedule)
    logger.info(f"添加日程: {schedule}")
    return json.dumps({"status": "success", "schedule_id": schedule_id}, ensure_ascii=False)


def query_schedule(date: str = "", date_range_start: str = "", date_range_end: str = "") -> str:
    results = schedule_db
    if date:
        results = [s for s in results if s["date"] == date]
    if date_range_start and date_range_end:
        if date_range_start > date_range_end:
            return json.dumps({"status": "error", "message": "开始日期不能晚于结束日期"}, ensure_ascii=False)
        results = [s for s in results if date_range_start <= s["date"] <= date_range_end]
    results.sort(key=lambda x: (x["date"], x["time"]))
    return json.dumps(results, ensure_ascii=False)


def delete_schedule(schedule_id: int) -> str:
    global schedule_db
    original_len = len(schedule_db)
    schedule_db = [s for s in schedule_db if s["id"] != schedule_id]
    if len(schedule_db) < original_len:
        return json.dumps({"status": "success", "message": f"已删除日程ID: {schedule_id}"})
    return json.dumps({"status": "error", "message": f"未找到日程ID: {schedule_id}"})


SCHEDULE_FUNC_MAP = {
    "add_schedule": add_schedule,
    "query_schedule": query_schedule,
    "delete_schedule": delete_schedule
}


def schedule_chat(query: str, messages: list, max_rounds: int = 5) -> str:
    """传入同一个 messages 列表，才会保留跨轮次的 tool 结果与上下文。"""
    if not messages:
        raise ValueError("messages 必须由调用方初始化并持续复用")

    messages.append({"role": "user", "content": query})

    for _ in range(max_rounds):
        response = dashscope.Generation.call(
            model="qwen-plus",
            messages=messages,
            functions=schedule_functions,
            result_format="message"
        )

        if response.status_code != 200:
            return f"API调用失败: {response.message}"

        choice = response.output.choices[0]
        message = choice.message
        messages.append(dict(message))

        if choice.finish_reason == "function_call":
            func_call = message.function_call
            func_name = func_call["name"]
            try:
                func_args = json.loads(func_call["arguments"])
                if not isinstance(func_args, dict):
                    raise ValueError("arguments 必须是 JSON 对象")
                handler = SCHEDULE_FUNC_MAP.get(func_name)
                if handler is None:
                    raise ValueError(f"未知工具: {func_name}")
                logger.info("调用: %s(%s)", func_name, func_args)
                result = handler(**func_args)
            except (json.JSONDecodeError, TypeError, ValueError) as exc:
                result = json.dumps({"status": "error", "message": str(exc)}, ensure_ascii=False)

            messages.append({"role": "function", "name": func_name, "content": result})
        else:
            return message.content or ""

    return "达到最大轮次限制"


if __name__ == "__main__":
    queries = [
        "帮我明天下午3点添加一个产品评审会议，2小时，在3号会议室",
        "明天有什么日程？",
        "帮我查一下这周的所有日程"
    ]

    # 日期是历史日志快照，固定为 2025-06-01；真实服务应在每轮请求注入带时区的当前时间。
    messages = [{
        "role": "system",
        "content": "你是一个智能日程管理助手。今天是2025-06-01。帮助用户管理日程，包括添加、查询和删除。"
    }]
    for q in queries:
        print(f"\n用户: {q}")
        result = schedule_chat(q, messages)  # 不重新赋值：原代码传 None，跨轮上下文实际每次都丢失
        print(f"助手: {result}")
```

## 三、项目三：金融投顾助手

### 3.1 项目目标

通过Function Calling实时获取用户持仓数据和市场行情，结合Prompt工程生成个性化投顾建议。

### 3.2 完整实现

```python
import dashscope
import json
import logging
import os
import random

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

dashscope.api_key = os.getenv("DASHSCOPE_API_KEY", "sk-xxx")


finance_functions = [
    {
        "name": "get_user_portfolio",
        "description": "获取当前已认证用户的演示持仓；用户身份由服务端绑定",
        "parameters": {
            "type": "object",
            "properties": {},
            "additionalProperties": False
        }
    },
    {
        "name": "get_stock_price",
        "description": "获取演示用模拟行情；数据不是实时行情，不能据此交易",
        "parameters": {
            "type": "object",
            "properties": {
                "symbol": {"type": "string", "description": "股票代码，如600519"}
            },
            "required": ["symbol"]
        }
    },
    {
        "name": "get_market_news",
        "description": "获取演示用模拟新闻；不是实时新闻",
        "parameters": {
            "type": "object",
            "properties": {
                "category": {"type": "string", "enum": ["宏观", "行业", "个股"], "description": "新闻类别"}
            }
        }
    }
]


MOCK_PORTFOLIO = {
    "user001": {
        "name": "张三",
        "holdings": [
            {"symbol": "600519", "name": "贵州茅台", "shares": 100, "cost": 1800.0},
            {"symbol": "000858", "name": "五粮液", "shares": 200, "cost": 150.0},
            {"symbol": "601318", "name": "中国平安", "shares": 500, "cost": 45.0}
        ],
        "risk_level": "稳健型"
    }
}


def get_user_portfolio(user_id: str) -> str:
    portfolio = MOCK_PORTFOLIO.get(user_id)
    if not portfolio:
        return json.dumps({"error": f"未找到用户: {user_id}"})
    return json.dumps(portfolio, ensure_ascii=False)


def get_stock_price(symbol: str) -> str:
    # 使用局部 RNG：不污染全局随机状态，也不依赖每个进程都会变化的 str hash。
    rng = random.Random(f"mock-quote:{symbol}")
    base_prices = {"600519": 1850, "000858": 155, "601318": 48}
    base = base_prices.get(symbol, rng.uniform(10, 200))
    price = round(base * rng.uniform(0.95, 1.05), 2)
    change = round(rng.uniform(-3, 3), 2)
    return json.dumps({
        "data_status": "mock",
        "symbol": symbol,
        "price": price,
        "change_percent": change,
        "volume": rng.randint(10000, 1000000)
    }, ensure_ascii=False)


def get_market_news(category: str = "宏观") -> str:
    news_map = {
        "宏观": ["央行维持LPR不变，市场流动性充裕", "GDP增速超预期，消费复苏明显"],
        "行业": ["白酒行业Q1业绩整体向好", "保险业数字化转型加速"],
        "个股": ["贵州茅台发布年报，营收增长15%", "中国平安推出AI理赔服务"]
    }
    return json.dumps({
        "data_status": "mock",
        "category": category,
        "headlines": news_map.get(category, []),
    }, ensure_ascii=False)


def finance_advisor(query: str, user_id: str = "user001") -> str:
    system_prompt = """你是一个金融数据分析演示助手。所有持仓、行情和新闻均由本地 mock 函数生成，不是实时数据。

注意：
1. 开头必须标注“以下分析基于模拟数据”
2. 只能复述工具返回的数值，不得补造实时价格、收益或新闻
3. 不得声称能预测价格或保证收益；区分事实、情景假设与局限
4. 需要交易时提示由用户另行核验数据并走正式授权流程"""

    messages = [
        {"role": "system", "content": system_prompt},
        {"role": "user", "content": query}
    ]

    # 身份绑定在服务端闭包里：模型既看不到也不需要提供 user_id，
    # 不能通过改参数读取另一个用户的持仓。
    bound_tools = {
        "get_user_portfolio": lambda: get_user_portfolio(user_id),
        "get_stock_price": get_stock_price,
        "get_market_news": get_market_news,
    }

    for _ in range(5):
        response = dashscope.Generation.call(
            model="qwen-plus",
            messages=messages,
            functions=finance_functions,
            result_format="message"
        )

        if response.status_code != 200:
            return "服务暂时不可用"

        choice = response.output.choices[0]
        message = choice.message
        messages.append(dict(message))

        if choice.finish_reason == "function_call":
            func_call = message.function_call
            func_name = func_call["name"]
            try:
                func_args = json.loads(func_call["arguments"])
                if not isinstance(func_args, dict):
                    raise ValueError("arguments 必须是 JSON 对象")
                handler = bound_tools.get(func_name)
                if handler is None:
                    raise ValueError(f"未知工具: {func_name}")
                result = handler(**func_args)
            except (json.JSONDecodeError, TypeError, ValueError) as exc:
                result = json.dumps({"error": str(exc)}, ensure_ascii=False)
            messages.append({"role": "function", "name": func_name, "content": result})
        else:
            return message.content or ""

    return "分析超时，请稍后重试"


if __name__ == "__main__":
    queries = [
        "帮我分析一下我的持仓情况，给出调整建议",
        "贵州茅台现在什么价格？值得加仓吗？",
        "最近市场有什么重要新闻？对我的持仓有什么影响？"
    ]

    for q in queries:
        print(f"\n用户: {q}")
        result = finance_advisor(q)
        print(f"顾问: {result}\n")
```

## 四、Function Calling最佳实践

### 4.1 工具设计原则

| 原则 | 说明 | 示例 |
|------|------|------|
| 单一职责 | 每个工具只做一件事 | `get_weather` vs `get_weather_and_news` |
| 清晰描述 | 函数描述要具体明确 | "查询指定城市的实时天气"而非"查天气" |
| 参数校验 | 在工具内部做参数校验 | 检查日期格式、股票代码有效性 |
| 错误处理 | 返回结构化错误信息 | `{"error": "城市不存在"}` |
| 幂等性 | 重试不会重复副作用 | 写操作使用幂等键；查询也可能随时间变化，不等于天然幂等 |

### 4.2 多工具编排技巧

1. **工具数量控制**：从少量、边界清晰的工具起步，用真实任务集测选择准确率；“不超过 10 个”只是经验起点，不是硬阈值
2. **工具分组**：按场景分组工具，不同场景使用不同工具集
3. **依赖管理**：如果工具B依赖工具A的结果，在Prompt中说明执行顺序
4. **结果缓存**：对频繁调用的工具结果进行缓存

### 4.3 常见问题与解决

| 问题 | 原因 | 解决方案 |
|------|------|----------|
| 模型不调用工具 | Prompt不够明确 | 在Prompt中明确指示何时使用工具 |
| 参数格式错误 | 模型生成不规范 | 工具内部做参数校验和类型转换 |
| 循环调用 | 模型反复调用同一工具 | 设置max_rounds限制 |
| 响应慢 | 工具执行耗时 | 设置超时、取消与幂等重试；不要让所有工具默认并行写库 |

### 4.4 从演示走向生产

1. **权限在服务端判定**：模型传来的 `user_id`、SQL、文件路径和 URL 都是不可信输入。身份从登录态绑定；数据库使用只读账号或只读连接，文件访问限制在允许目录，出站请求校验域名并阻止内网地址。
2. **区分“模型参数错误”与“基础设施错误”**：JSON 不合法、缺参数可把结构化错误回给模型让其修正一次；权限拒绝、超时、下游 5xx 不应无限重试。设置总轮次、总超时、令牌和费用预算。
3. **写操作单独设计**：查询可以自动执行；删除日程、下单、转账一类操作要显示参数摘要并取得明确确认，使用幂等键防止重试重复执行。不要把“模型说已成功”当作业务成功的证据，以工具返回和数据库状态为准。
4. **验证而不是只看对话**：用伪造响应测试多轮消息结构，用固定用例检查选错工具、恶意 SQL、未知字段和超时。本文的本地工具部分可以在单元测试中直接运行；三个模型调用函数需要配置 `DASHSCOPE_API_KEY` 才能做真实 API 验证，正文不把未执行的远程调用写成实测结果。
5. **当前接口迁移点**：若使用新版 `tools` 参数，模型返回 `tool_calls` 列表，每个元素带 `id`；应用需逐个执行，并以 `role: "tool"`、对应 `tool_call_id` 回传结果，支持并行调用。原先的 `functions` / `function_call` 示例只演示一轮一个调用，不能直接当作并行工具实现。

核对来源：[DashScope 工具调用文档](https://help.aliyun.com/zh/model-studio/qwen-function-calling)、[Qwen4-Max 模型与 API 兼容性](https://help.aliyun.com/zh/model-studio/qwen4-max)、[SQLite `query_only`](https://www.sqlite.org/pragma.html#pragma_query_only)、[SQLite authorizer](https://www.sqlite.org/c3ref/set_authorizer.html)。

## 总结

本章通过三个实战项目深入实践了Function Calling技术：

1. **数据库查询可视化**：自然语言→SQL→执行→可视化，展示了多工具协作流程
2. **智能日程管理**：增删查改操作，展示了CRUD类Function Calling的实现
3. **金融数据分析演示**：用明确标注的模拟持仓、行情与新闻验证工具调用，不把 mock 输出包装成实时行情或真实投顾结论

核心经验：Function Calling 的可靠性来自端到端约束——清楚的工具契约、服务端权限、可验证的参数与返回值、有限的重试和清楚的失败提示。模型只负责提出调用意图，执行与责任边界始终在应用侧。
