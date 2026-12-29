---
title: "AI 应用开发-004 Cursor数据可视化与洞察实战"
date: 2025-05-26T09:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/AI/应用开发"]
tags: ["AI", "应用开发", "大模型", "cursor", "数据可视化"]
---

## 概述

在掌握了Cursor的基础用法和规则体系之后，本章节将深入实战层面，通过数据可视化与数据洞察两个核心场景，展示如何用Cursor高效完成从数据处理到可视化呈现的全流程开发。数据可视化是AI应用开发中连接"数据"与"决策"的关键桥梁，而Cursor的AI辅助能力可以让这一过程效率提升数倍。

本章将覆盖三大实战场景：多Excel报表自动化处理、疫情实时监控大屏搭建、以及DeepSeek本地私有化部署与Prompt工程结合。每个场景都包含完整的代码实现和Cursor协作技巧。

**截至 2026-12 核对。** 数据清洗/展示代码是本地教学样例，不代表真实生产数据；疫情接口使用占位地址，不会凭空生成实时数据；Ollama 示例需本机模型与足够内存，本次未连接真实服务。代码中用到的模型、参数和包 API 以文末官方资料为准。

## 一、多Excel报表自动化处理

### 1.1 场景描述

在企业日常运营中，数据分析师经常需要处理多张Excel报表，进行数据清洗、汇总、对比分析。传统方式需要手动操作Excel，耗时且易错。借助Cursor，可以用自然语言描述需求，快速生成Python数据处理脚本。

### 1.2 技术选型

- **pandas**：数据清洗与转换
- **openpyxl**：Excel文件读写
- **matplotlib / plotly**：数据可视化
- **Cursor**：AI辅助编码

### 1.3 实战步骤

#### 步骤一：项目初始化与规则设定

在`.cursor/rules/rules-main.mdc`中添加数据处理规范：

```markdown
# 数据处理项目规范
- 使用Python 3.10+
- 数据处理统一使用pandas
- Excel读写使用openpyxl引擎
- 可视化优先使用plotly（交互式）
- 所有函数必须包含类型注解
- 文件路径使用pathlib.Path
- 日志使用logging模块
```

#### 步骤二：多Excel合并与清洗

在Cursor中输入Prompt：

```plaintext
请用Python实现以下功能：
1. 读取data目录下所有xlsx文件（约10张销售报表）
2. 每张报表格式相同：日期、产品名、销售额、区域
3. 合并所有报表到一个DataFrame
4. 清洗：去除缺少日期/产品/销售额的行，统一日期格式；负金额单独告警并从销售汇总中排除，不能静默当成零收入
5. 按区域和月份汇总，输出汇总表
6. 生成月度趋势图
```

Cursor生成的核心代码：

```python
import pandas as pd
from pathlib import Path
import logging
import plotly.express as px

logging.basicConfig(level=logging.INFO, format='%(asctime)s - %(levelname)s - %(message)s')
logger = logging.getLogger(__name__)


def load_and_merge_excel(data_dir: str = "data") -> pd.DataFrame:
    data_path = Path(data_dir)
    if not data_path.exists():
        raise FileNotFoundError(f"数据目录不存在: {data_dir}")

    dfs = []
    for file in data_path.glob("*.xlsx"):
        try:
            df = pd.read_excel(file, engine="openpyxl")
            required = {"日期", "产品名", "销售额", "区域"}
            missing = required - set(df.columns)
            if missing:
                raise ValueError(f"缺少列: {sorted(missing)}")
            df["source_file"] = file.name
            dfs.append(df)
            logger.info(f"成功读取: {file.name}, 行数: {len(df)}")
        except Exception as e:
            logger.error(f"读取失败: {file.name}, 错误: {e}")

    if not dfs:
        raise ValueError("未找到有效的Excel文件")

    merged = pd.concat(dfs, ignore_index=True)
    logger.info(f"合并完成，总行数: {len(merged)}")
    return merged


def clean_data(df: pd.DataFrame) -> pd.DataFrame:
    df = df.copy()
    df["日期"] = pd.to_datetime(df["日期"], errors="coerce")
    df["销售额"] = pd.to_numeric(df["销售额"], errors="coerce")
    invalid_dates = int(df["日期"].isna().sum())
    invalid_amounts = int(df["销售额"].isna().sum())
    negative_amounts = int((df["销售额"] < 0).sum())
    logger.warning("异常行：日期无效=%d，金额非数值=%d，负金额=%d", invalid_dates, invalid_amounts, negative_amounts)
    df = df.dropna(subset=["日期", "产品名", "销售额"])
    df = df[df["销售额"] >= 0]

    df["月份"] = df["日期"].dt.to_period("M").astype(str)
    logger.info(f"清洗完成，剩余行数: {len(df)}")
    return df


def summarize_by_region_month(df: pd.DataFrame) -> pd.DataFrame:
    summary = df.groupby(["区域", "月份"]).agg(
        总销售额=("销售额", "sum"),
        订单数=("销售额", "count"),
        平均销售额=("销售额", "mean")
    ).reset_index()
    return summary


def plot_monthly_trend(df: pd.DataFrame, output_path: str = "output/monthly_trend.html"):
    monthly = df.groupby("月份").agg(总销售额=("销售额", "sum")).reset_index()
    fig = px.line(monthly, x="月份", y="总销售额", title="月度销售趋势")
    fig.update_layout(xaxis_title="月份", yaxis_title="销售额（元）")
    Path(output_path).parent.mkdir(parents=True, exist_ok=True)
    fig.write_html(output_path)
    logger.info(f"趋势图已保存: {output_path}")


if __name__ == "__main__":
    merged_df = load_and_merge_excel("data")
    cleaned_df = clean_data(merged_df)
    summary_df = summarize_by_region_month(cleaned_df)
    Path("output").mkdir(parents=True, exist_ok=True)
    summary_df.to_excel("output/summary.xlsx", index=False)
    plot_monthly_trend(cleaned_df)
```

#### 步骤三：Cursor协作技巧

- 把表头、数据类型和一两行**脱敏后**的样例写成数据字典，或提供读取后的 `df.head()` 与 `dtypes`；不要把真实员工/客户明细直接贴进对话，也不要期待 `@file` 解析二进制 Excel 就能理解全部格式。
- 逐步迭代：先让Cursor生成基础合并逻辑，再追加清洗和可视化
- 遇到pandas警告时，直接粘贴警告信息让Cursor修复

## 二、疫情实时监控大屏

### 2.1 场景描述

搭建一个疫情数据实时监控大屏，展示全国各省市疫情数据、趋势曲线和区域热力图。这是数据可视化中典型的Dashboard场景，涉及数据获取、实时更新、多图表联动。

**代码边界：** `https://api.example.com/epidemic` 是明确的占位服务，不可当作可联网的数据源。要复现，应替换为经授权的数据接口并记录 `fetched_at`、统计口径和缺失值；基础示例只有刷新取数、不包含推送或 WebSocket，也不能保证“实时”。图中未实现的“地图热力图/点击联动”应单列为扩展，不要把 Prompt 中的需求当成已经完成的功能。

### 2.2 技术选型

- **Streamlit**：快速搭建数据大屏
- **pandas**：数据处理
- **plotly**：交互式图表
- **pyecharts**：地图热力图
- **Cursor**：AI辅助全流程开发

### 2.3 实战步骤

#### 步骤一：数据获取层

```python
import pandas as pd
import requests
import logging
from typing import Optional

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


class EpidemicDataFetcher:
    def __init__(self, api_base: str = "https://api.example.com/epidemic"):
        self.api_base = api_base

    def fetch_province_data(self) -> Optional[pd.DataFrame]:
        try:
            response = requests.get(f"{self.api_base}/provinces", timeout=10)
            response.raise_for_status()
            data = response.json()
            rows = data.get("data")
            if not isinstance(rows, list) or not rows:
                raise ValueError("接口未返回非空 data 数组")
            df = pd.DataFrame(rows)
            required = {"province", "current_confirmed", "total_confirmed", "cured", "dead"}
            if not required.issubset(df.columns):
                raise ValueError(f"接口字段缺失: {sorted(required - set(df.columns))}")
            logger.info(f"获取省份数据成功，共 {len(df)} 条")
            return df
        except (requests.RequestException, ValueError) as e:
            logger.error(f"获取省份数据失败: {e}")
            return None

    def fetch_trend_data(self, province: str = "全国") -> Optional[pd.DataFrame]:
        try:
            response = requests.get(
                f"{self.api_base}/trend",
                params={"province": province},
                timeout=10
            )
            response.raise_for_status()
            data = response.json()
            rows = data.get("data")
            if not isinstance(rows, list) or not rows:
                raise ValueError("接口未返回非空 data 数组")
            df = pd.DataFrame(rows)
            df["date"] = pd.to_datetime(df["date"])
            return df
        except (requests.RequestException, ValueError) as e:
            logger.error(f"获取趋势数据失败: {e}")
            return None
```

#### 步骤二：大屏展示层

```python
import streamlit as st
import plotly.express as px
import plotly.graph_objects as go
from fetcher import EpidemicDataFetcher

st.set_page_config(page_title="疫情监控大屏", layout="wide")

fetcher = EpidemicDataFetcher()

st.title("全国疫情数据面板（示例接口）")

province_df = fetcher.fetch_province_data()
trend_df = fetcher.fetch_trend_data()

if province_df is not None:
    col1, col2, col3, col4 = st.columns(4)
    col1.metric("现存确诊", f"{province_df['current_confirmed'].sum():,}")
    col2.metric("累计确诊", f"{province_df['total_confirmed'].sum():,}")
    col3.metric("累计治愈", f"{province_df['cured'].sum():,}")
    col4.metric("累计死亡", f"{province_df['dead'].sum():,}")

    st.markdown("---")

    col_left, col_right = st.columns(2)

    with col_left:
        st.subheader("各省份确诊排行")
        top10 = province_df.nlargest(10, "current_confirmed")
        fig_bar = px.bar(top10, x="current_confirmed", y="province", orientation="h",
                         color="current_confirmed", color_continuous_scale="Reds")
        st.plotly_chart(fig_bar, use_container_width=True)

    with col_right:
        st.subheader("每日新增趋势")
        if trend_df is not None:
            fig_trend = go.Figure()
            fig_trend.add_trace(go.Scatter(x=trend_df["date"], y=trend_df["new_confirmed"],
                                           mode="lines+markers", name="新增确诊"))
            fig_trend.add_trace(go.Scatter(x=trend_df["date"], y=trend_df["new_cured"],
                                           mode="lines+markers", name="新增治愈"))
            st.plotly_chart(fig_trend, use_container_width=True)

    st.markdown("---")
    st.subheader("省份明细数据")
    st.dataframe(province_df, use_container_width=True)

st.caption("数据更新时间取决于已配置的上游接口；示例占位地址不会返回真实数据。")
```

#### 步骤三：Cursor高效开发技巧

在开发大屏时，Cursor的协作模式推荐：

1. **先描述布局**：用自然语言描述大屏的整体布局（几行几列、每个区域放什么图表）
2. **逐区域生成**：让Cursor逐个区域生成图表代码，而非一次性生成整个页面
3. **样式微调**：把颜色、字号和布局验收写成设计变量/截图对照；修改当前代码或规则即可，不依赖模型跨会话“记住”。

```plaintext
// Cursor Prompt 示例
请用Streamlit实现一个疫情监控大屏，布局如下：
- 顶部：4个指标卡片（现存确诊、累计确诊、治愈、死亡）
- 中间左：各省份确诊排行横向柱状图
- 中间右：每日新增趋势折线图
- 底部：省份明细数据表格
要求：使用plotly绑定交互式图表，支持点击省份联动趋势图
```

## 三、DeepSeek本地私有化部署与Prompt工程

### 3.1 场景描述

在数据安全要求较高的场景下，企业需要将大模型部署在本地，实现私有化推理。DeepSeek提供了开源模型，可通过Ollama在本地快速部署，结合Prompt工程实现高质量的数据洞察。

### 3.2 Ollama本地部署

#### 安装Ollama

```bash
# macOS / Linux
curl -fsSL https://ollama.com/install.sh | sh

# 拉取DeepSeek模型
ollama pull deepseek-r1:7b

# 启动服务
ollama serve
```

#### Python调用本地模型

```python
import requests
import json
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

OLLAMA_API = "http://localhost:11434/api/chat"


def chat_with_deepseek(
    messages: list, model: str = "deepseek-r1:7b", response_format: dict | None = None
) -> str:
    payload = {
        "model": model,
        "messages": messages,
        "stream": False
    }
    if response_format is not None:
        payload["format"] = response_format  # Ollama 用 JSON Schema 约束最终输出

    try:
        response = requests.post(OLLAMA_API, json=payload, timeout=120)
        response.raise_for_status()
        result = response.json()
        content = result["message"]["content"]
        logger.info(f"模型响应长度: {len(content)}")
        return content
    except requests.RequestException as e:
        logger.error(f"调用本地模型失败: {e}")
        return ""


def analyze_sales_data(sales_summary: str) -> str:
    system_prompt = """你是一位资深数据分析师，擅长从销售数据中提取洞察。
请按照以下结构输出分析报告：
1. 整体趋势判断（上升/下降/平稳）
2. 关键发现（列出3-5个）
3. 异常点识别
4. 行动建议（具体可执行）
请用中文回答，语言简洁专业。"""

    messages = [
        {"role": "system", "content": system_prompt},
        {"role": "user", "content": f"请分析以下销售数据：\n{sales_summary}"}
    ]

    return chat_with_deepseek(messages)


if __name__ == "__main__":
    sample_data = """
    2025年Q1销售数据：
    - 1月：总销售额580万，同比增长12%
    - 2月：总销售额420万，同比下降8%（春节影响）
    - 3月：总销售额650万，同比增长18%
    - 华东区域占比45%，华南30%，华北15%，其他10%
    - 产品A销量暴增35%，产品B下降12%
    """

    result = analyze_sales_data(sample_data)
    print(result)
```

### 3.3 Prompt工程在数据洞察中的应用

#### 分步分析：要求可核对依据，不强制输出隐藏思维链

`deepseek-r1:7b` 是推理增强的蒸馏模型。让它把内部推理全文输出会增加延迟，展示的解释也未必等于实际计算过程；应要求结论、依据、假设和风险分开。下面的“步骤”是答案检查表，不是要求模型泄露思维链。

```python
def deep_analysis_with_cot(data_description: str) -> str:
    prompt = f"""请对以下数据进行审慎分析：

数据：{data_description}

步骤1：识别数据中的关键指标和趋势
步骤2：分析各指标之间的关联关系
步骤3：识别异常值和潜在风险
步骤4：基于以上分析，给出具体可执行的建议

只输出简洁结论、每条结论对应的数据依据、必要假设和不确定性；信息不足时明确说“不足以判断”，不要编造归因。"""

    messages = [{"role": "user", "content": prompt}]
    return chat_with_deepseek(messages)
```

#### 角色扮演与JSON格式输出

```python
def structured_analysis(data_description: str) -> dict:
    schema = {
        "type": "object",
        "properties": {
            "trend": {"type": "string", "enum": ["上升", "下降", "平稳", "不足以判断"]},
            "key_findings": {"type": "array", "items": {"type": "string"}},
            "risks": {"type": "array", "items": {"type": "string"}},
            "recommendations": {"type": "array", "items": {"type": "string"}},
        },
        "required": ["trend", "key_findings", "risks", "recommendations"],
        "additionalProperties": False,
    }
    prompt = f"""你是企业数据分析顾问。请依据以下数据给出可核对结论，不要自行补充数据中没有的事实。

数据：{data_description}

输出 JSON，至少给出三项 key_findings（若数据不足则指出缺什么）。"""

    messages = [{"role": "user", "content": prompt}]
    result = chat_with_deepseek(messages, response_format=schema)

    try:
            data = json.loads(result.strip())
            if data.get("trend") not in schema["properties"]["trend"]["enum"]:
                raise ValueError("趋势枚举无效")
            return data
    except (json.JSONDecodeError, ValueError):
        logger.warning("JSON解析失败，返回原始文本")
        return {"raw_response": result}
```

### 3.4 本地部署最佳实践

| 维度 | 建议 |
|------|------|
| 硬件 | 显存需求=权重+KV cache+运行时开销，随量化、上下文长度、并行数变化。官方 `deepseek-r1:7b` 标签约 7.62B 参数、Q4_K_M 权重约 4.7GB；不能据此承诺 8GB 显存一定可跑，需以目标机器压测为准。CPU/统一内存可运行但延迟通常更高。 |
| 量化 | Q4_K_M 是显存与质量的一种折中，不是所有任务的“生产最优”；用固定评测集比较量化前后的事实错误、格式成功率和延迟。 |
| 并发 | Ollama 可并行处理请求；`OLLAMA_NUM_PARALLEL` 会提高资源占用，显存不足时会排队或降低吞吐，应按机器内存、上下文长度和延迟目标压测，不盲目调大。 |
| 监控 | `ollama ps` 查看已加载模型，`nvidia-smi`/系统监控查看显存与利用率，同时记录请求延迟和超时率。 |
| 安全 | Ollama 默认本地 API 不应直接暴露公网；如需远程访问，用受控反向代理、TLS、强认证和调用配额。本地模型也不会自动消除日志/数据脱敏问题。 |

## 四、Cursor实战效率提升总结

### 4.1 数据可视化项目的Cursor工作流

```
需求描述 → Cursor生成代码骨架 → 人工审查与微调 → Cursor补充细节 → 测试验证 → 迭代优化
```

### 4.2 关键技巧回顾

1. **规则先行**：项目开始前设定好`.cursor/rules`，包含技术栈、代码风格、依赖库版本
2. **分步生成**：复杂项目拆分为小模块，逐个让Cursor生成，避免大段代码失控
3. **上下文管理**：用`@file`指定相关文件，用Notepad记录方案，保持对话连贯
4. **错误驱动**：遇到报错直接粘贴给Cursor，比手动排查更高效
5. **反馈固化为约束**：人工修改后把重复问题写进规则、lint 或单元测试，并在同条件下重跑验收；不要依赖 `@fixed` 或“模型已经记住”。

### 4.3 常见问题与解决方案

| 问题 | 解决方案 |
|------|----------|
| 生成的pandas代码有SettingWithCopyWarning | 粘贴警告信息让Cursor修复，或要求使用`.copy()` |
| Streamlit布局不符合预期 | 用ASCII图描述布局结构，让Cursor按图生成 |
| plotly图表样式不美观 | 提供参考图表截图，让Cursor模仿样式 |
| 本地模型响应慢 | 先记录预填充/生成耗时与显存占用；减少无用的输入与 `num_ctx`，选择目标硬件能承受的模型/量化，必要时换服务化推理。缩短上下文可能截断证据，需同步检查质量。 |

## 总结

本章通过三个实战场景，展示了Cursor在数据可视化与数据洞察领域的强大能力：

1. **多Excel报表自动化**：从数据合并、清洗到汇总输出，Cursor可快速生成完整的pandas处理流水线
2. **疫情监控大屏**：Streamlit + Plotly的组合，配合Cursor的布局描述能力，可快速搭建交互式Dashboard
3. **DeepSeek本地部署**：Ollama私有化部署结合Prompt工程，实现安全可控的数据分析能力

核心要点：Cursor不是替代思考，而是加速实现。善用规则、上下文和迭代反馈，可以让AI成为数据可视化开发的高效搭档。

**验收建议：** Excel 流水线用两份含空值、文本金额、负金额和缺列的小表验证异常路径，检查输出目录是否自动创建；大屏先接真实授权接口并显示数据时间，再验证请求失败时是否有明确空态；本地模型在目标硬件记录上下文长度、显存、首 token 延迟和格式校验通过率。本次审校未连接占位疫情接口、未下载模型，也没有执行带密钥的示例。

---

截至 2026-12 核对来源：

- [Ollama — Chat API](https://docs.ollama.com/api/chat)：`messages`、`stream`、`format`（JSON Schema）与 `think` 参数。
- [Ollama — deepseek-r1:7b](https://ollama.com/library/deepseek-r1:7b)：7B 标签为 Qwen 蒸馏模型，参数规模、量化与权重体积。
- [Ollama — Structured outputs](https://ollama.com/blog/structured-outputs)：使用 JSON Schema 约束输出，比仅靠 Prompt 要求 JSON 更可靠。
- [Streamlit — Plotly charts](https://docs.streamlit.io/develop/api-reference/charts/st.plotly_chart)：图表刷新、宽高与交互参数；接口占位与图表联动不在本次实测范围。

[返回系列目录](/posts/tech/ai/app-dev/start/) · [上一篇：AI 辅助编程工具 Cursor](/posts/tech/ai/app-dev/003-ai-code-cursor/) · [下一篇：Embeddings 与向量数据库](/posts/tech/ai/app-dev/005-embeddings-vcdb/)
