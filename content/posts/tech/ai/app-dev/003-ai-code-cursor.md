---
title: "AI 应用开发-003 AI辅助编程工具 cursor"
date: 2025-05-25T19:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["技术/AI/应用开发"]
tags: ["AI", "应用开发", "大模型", "cursor"]
---

## 概述

AI编程工具正经历从"代码补全"到"全局智能协作"的飞跃。Cursor作为新一代AI驱动的代码编辑器，集成了多模型、全局索引、自然语言编辑、规则驱动等创新能力，成为开发者高效协作与创新的强力引擎。

本文系统梳理Cursor的历史、基础用法、规则最佳实践、12条高效心法、MCP自动化，以及实战案例，助你全面掌握AI编程新时代的核心工具。

**截至 2026-12 核对。** Cursor 的产品界面、模型清单、可用功能和价格迭代很快，下文以官方 Rules、MCP、搜索与 CLI 文档核对机制；没有在本次审校对 Cursor 客户端逐项点击复验。旧截图与旧模型建议保留为历史语境，不作为当前购买或选型依据。

## 0. AI编程工具的历史与发展

- 早期AI工具（TabNine、Kite）：以局部补全为主，上下文范围和工具能力与现在不同。
- Copilot时代：引入大模型，支持多行、语义级代码生成，极大提升效率。（但因为大公司的平台和稳定的特性，该工具缺少更多野心，导致了cursor的诞生）
- Cursor创新：多模型集成、全局代码库理解、规则驱动、自然语言编辑、MCP自动化，成为AI辅助编程的集大成者。
- 未来趋势：AI将成为开发团队的"智能搭档"，推动协作、创新与知识沉淀。

cursor就是AI大模型时代的杀手级应用，一个专注编程领域的智能体（很可能，变成其他领域的超强智能体）

## 1. Cursor基础使用

- 安装：官网下载，支持Mac/Win/Linux，一键导入VSCode扩展、主题、快捷键。
- 主要功能：
  - Tab补全：智能预测下一步编辑。
  - 自然语言编辑：用中文/英文描述需求，AI自动生成/修改代码。
  - 代码库索引：全局理解项目结构，支持跨文件、跨模块建议。
  - 多模型切换：按需选择GPT-4、Claude、Gemini等（构建于强大的LLM之上）。
  - 隐私边界：搜索索引可以构建在本地；这不等于完全离线。官方说明，本地搜索不会为建索引上传文件路径/代码、也不保存代码 Embedding，但 Agent 打开文件后，内容仍可能作为模型请求的一部分发送给所选模型提供方。隐私模式、零数据保留与可用模型受账号和提供方策略约束，需查看当时 Data Use 设置。
- 高效工作流：
  - @file/@folder/@git等指令精准指定上下文。
  - Notepad记录方案与上下文，便于多轮对话和Agent模式切换。
  - Apply/Accept机制，确保每次修改可控、可回滚。
  - 多种模式选择

### 1.1 代码补全与自然语言编辑详细示例

#### 1.1.1 代码补全

假设你在写一个简单的加法函数，只需输入函数定义，Cursor会自动补全后续内容：

```typescript
// 输入
function add(a: number, b: number): number {
// 按下Tab，Cursor自动补全
  return a + b;
}
```
> **解释**：你只需写出函数头部，Cursor会智能预测并补全函数体，大大提升编码效率。

#### 1.1.2 自然语言编辑

你可以直接用中文或英文描述需求，让Cursor帮你生成或修改代码。例如：

```plaintext
// 选中以下代码并输入自然语言指令
let result = add(1, 2);

// 指令：请将add函数改为支持任意数量参数
```
Cursor会自动将`add`函数修改为可变参数版本：

```typescript
function add(...args: number[]): number {
  return args.reduce((sum, cur) => sum + cur, 0);
}
```
> **解释**：通过自然语言指令，初学者可以轻松实现复杂的代码修改，无需手动查找语法。

#### 1.1.3 常见问题与技巧

- **问题**：AI补全不准确怎么办？
  - **解决**：把稳定规范写进规则和可检查的 lint/test，并缩小当前上下文；不要把几次手动修改当成会持久更新模型权重。Tab 可以适应当前编辑习惯，但跨会话表现不保证。
- **技巧**：用"// TODO: "注释提示AI补全特定功能。

```typescript
function multiply(a: number, b: number): number {
  // TODO: 实现乘法
  throw new Error("TODO");
}
```

### 1.2 代码优化和代码问题处理示例

#### 1.2.1 代码优化示例

假设你有如下低效的代码：

```typescript
// 初始代码：查找数组最大值
function findMax(arr: number[]): number {
  let max = 0;
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] > max) {
      max = arr[i];
    }
  }
  return max;
}
```

你可以选中这段代码，输入自然语言指令：

```plaintext
请优化此函数，提升健壮性和可读性
```

AI优化后代码：

```typescript
function findMax(arr: number[]): number | undefined {
  if (arr.length === 0) return undefined;
  return arr.reduce((max, value) => (value > max ? value : max), arr[0]);
}
```

> **解释**：
> - 修正了原实现把 `max` 初始化为 0 导致全负数数组返回 0 的错误。
> - 不使用 `Math.max(...arr)`，避免超大数组展开参数导致调用栈溢出；空数组仍显式返回 `undefined`。
> - 返回类型更合理。

#### 1.2.2 代码问题定位与修复示例

假设你有如下有bug的代码：

```typescript
function isEven(num: number): boolean {
  return num % 2 == 1;
}
```

你发现所有偶数都返回`false`，选中代码并输入：

```plaintext
请帮我找出并修复此函数的逻辑错误
```

AI修复后代码：

```typescript
function isEven(num: number): boolean {
  return num % 2 === 0;
}
```

> **解释**：
> - 原代码判断了"奇数"，而不是"偶数"。
> - AI自动识别并修正为正确的偶数判断。

#### 1.2.3 复杂重构与注释增强

```typescript
// 初始代码：
function getUserInfo(user) {
  return user.name + '-' + user.age + '-' + user.email;
}
```

自然语言指令：

```plaintext
请将此函数类型补全，增加参数和返回值类型注解，并添加详细注释
```

AI优化后代码：

```typescript
/**
 * 获取用户信息字符串
 * @param user 用户对象，包含name、age、email属性
 * @returns 格式化后的用户信息字符串
 */
function getUserInfo(user: { name: string; age: number; email: string }): string {
  return `${user.name}-${user.age}-${user.email}`;
}
```

> **解释**：
> - 增加了类型注解，提升类型安全。
> - 用模板字符串优化拼接。
> - 增加了详细注释，便于团队协作。

#### 1.2.4 常见问题与AI协作技巧

- **问题**：AI优化后代码不符合项目规范？
  - **解决**：补充规则文件，或用自然语言补充"请遵循XX规范"。
- **技巧**：可以多轮对话，逐步细化优化目标。
- **建议**：遇到复杂问题时，先让AI解释原理，再让其优化或修复。

## 2. Cursor Rules最佳实践与示例

- 规则是AI理解项目规范的"说明书"，建议在`.cursor/`下集中管理。
- 编写建议：
  - 明确代码风格、命名约定、依赖库、接口规范等。
  - 截至 2026-12，官方文档列出的内置技能包含 `/create-rule`，可按作用域生成规则初稿；旧版的 `/Generate Cursor Rules` 属于历史写法。生成内容必须人工检查，不能把模型写出的规则直接当团队规范。
  - 借助其他工具：CursorFocus、PromptCoder
- 示例（前端项目）：
  1. 组件命名采用大驼峰（PascalCase）。
  2. API请求统一封装在`/src/api/`。
  3. 禁止直接操作DOM，必须通过Ref。
  4. 样式采用CSS Modules。
  5. 表单校验逻辑抽离为hooks。
- 最佳实践：
  - 项目初期设定5-10条核心规则，后续增量完善。
  - 规则变更需同步团队，保持AI与人类认知一致。
  - 复杂项目可分模块设定子规则。

### 2.1 规则文件详细示例

在项目根目录下新建`.cursor/rules/rules-main.mdc`，内容如下：

```markdown
# 前端项目开发规范

## 技术栈规范
- **框架与语言**
  - 使用 React 18+ 及 TypeScript 5.0+
  - 状态管理优先使用 Redux Toolkit 或 React Context
  - 路由使用 React Router v6
- **样式方案**
  - 主样式方案：Tailwind CSS v3 + CSS Modules
  - 图标库：Font Awesome 6 或 Heroicons
  - 避免内联样式，特殊情况需添加注释说明

## 代码风格规范
### TypeScript 规范
- 接口命名使用 PascalCase，类型别名使用 `T` 前缀（如 `TUserInfo`）
- 优先使用 `unknown` 替代 `any`，禁止使用 `any` 作为函数参数类型
- 泛型参数统一使用 `T/U/K` 命名，复杂场景添加语义化前缀（如 `TItem`）
- 示例：
  ```typescript
  interface User {
    id: number;
    name: string;
  }
  
  type TResponse<T> = {
    code: number;
    data: T;
  };
```
> **解释**：此文件让AI了解你的项目规范，生成和修改代码时会自动遵循这些规则。

### 2.2 规则驱动的AI对话与代码生成

```plaintext
// 你输入
请帮我新建一个名为UserProfile的React组件，放在src/components/目录下，并遵循项目规则

// Cursor自动生成
src/components/UserProfile.tsx
------------------------------
import React from 'react';
import styles from './UserProfile.module.css';

export function UserProfile() {
  return (
    <div className={styles.userProfile}>
      {/* 组件内容 */}
    </div>
  );
}
```
> **解释**：AI会自动遵循你在规则文件中设定的命名、目录、样式等规范。

### 2.3 规则变更与团队协作

- 规则变更后，建议通过团队沟通工具同步，确保AI和团队成员都遵循最新规范。
- 复杂项目可为不同模块设定子规则，如`.cursor/rules/rules-api.mdc`、`.cursor/rules/rules-ui.mdc`。

## 3. Cursor 12条高效规则

1. **设定明确规则**：预先设定5-10条可检查的项目规则，让 Agent 了解架构和限制。现有代码库可用 `/create-rule` 生成初稿。项目规则位于 `.cursor/rules/*.mdc`，靠 `description`、`globs`、`alwaysApply` frontmatter 控制触发；Always、Agent Requested、Manual、Auto Attached 是四种应用方式。纯 `.md` 放在该目录不会被这套规则系统读取；若偏好普通 Markdown，可用 `AGENTS.md`。
2. **精准Prompt**：Prompt要具体，像写需求文档一样列清楚技术栈、行为、约束等。明确目标、边界、输入输出，能减少反复沟通。比如，不要只说"写一个登录功能"，而应精准表述为"用React+TypeScript实现OAuth2.0登录组件，禁止使用任何第三方库，按钮需兼容暗黑模式"。
3. **小步快跑，逐文件推进**：逐文件处理代码，以小而专注的模块为单位进行生成、测试和审查。一次只让Cursor处理一个文件，便于回滚和定位问题，避免全局失控。
4. **先写测试**：采用测试驱动开发（TDD）模式，先编写测试用例并锁定，然后让Cursor生成代码，直到所有测试通过。例如使用Jest编写单元测试，若测试失败，将错误日志提供给AI让其修正，可解决AI"逻辑正确但功能错误"的问题。
5. **人工审查**：始终审阅 diff，并运行类型检查、lint 和测试。把反复出现的问题写成具体规则或自动化检查（例如“金额用 Decimal，不用 float”）；不要依赖 `@fixed` 或聊天让模型持久“记住风格”，模型权重不会因一次编辑而改变。
6. **精准聚焦**：善用@file、@folder、@git等命令，将Cursor的注意力限制在代码库的正确部分。例如，@src/components可限定修改范围为该组件目录，@git#main可用于对比分支差异，避免误改。
7. **设计文档**：把设计文档、检查清单等放在.cursor/目录下，如架构图、流程图、接口文档等。更新代码时同步更新文档，让AI有全局视野，确保上下文连贯，有助于其更好地理解任务。
8. **直接示范**：如果AI生成的代码有误，直接自己动手修改并编写正确代码。Cursor从编辑中学习的速度比从解释中更快。例如，若AI生成的排序算法低效，可直接重写并注释"优先使用快速排序而非冒泡排序"。
9. **复用聊天历史**：利用聊天历史迭代旧提示，无需从头开始。可使用/history调取历史对话，对于高频问题，如代码风格相关内容，可保存为模板一键调用，也可直接拖动旧对话到新任务，继承上下文。
10. **模型搭配**：根据需求有目的地选择模型。Gemini模型适合对精度要求高的任务，如算法相关；Claude模型侧重广度，适合创意性任务，如UI设计等，复杂逻辑也可使用Claude。
11. **不懂就问**：在面对新的或不熟悉的技术栈时，粘贴官方文档链接，让Cursor逐行解释所有错误和修复方法，将其作为学习助手。
12. **索引优先**：对于大型项目，让其 overnight（整夜）建立索引，并限制上下文范围以保持性能敏捷。可使用.cursorignore排除无关目录，提升索引命中率，确保Cursor在处理大型项目时能高效运行。

### 3.1 Cursor 首席设计师 Ryo Lu 的建议与实践

Cursor 首席设计师 Ryo Lu 强调：

> "AI 不是替代人类，而是让开发者成为'超级个体'。要用好 AI 编程工具，关键在于'结构化思考'、'明确目标'、'善用规则'和'持续反馈'。"

#### 3.1.1 结构化思考

- **建议**：在开发前，先用自然语言或伪代码梳理需求和模块结构。
- **示例**：

```plaintext
// 需求：实现一个用户登录表单，包含输入校验和错误提示
// 模块拆解：
// 1. LoginForm 组件
// 2. useLoginForm hook（管理表单状态和校验）
// 3. ErrorMessage 组件
```

> **讲解**：结构化拆解后，AI更容易理解你的意图，生成的代码更贴合实际需求。

#### 3.1.2 明确目标与Prompt

- **建议**：用"像写需求文档一样"的方式描述你的目标，避免模糊指令。
- **示例**：

```plaintext
请用React+TypeScript实现一个带邮箱和密码校验的登录表单，要求：
- 邮箱格式校验，密码不少于8位
- 错误信息友好提示
- 提交按钮禁用状态逻辑
```

> **讲解**：目标越具体，AI生成的代码越高质量。

#### 3.1.3 善用规则与上下文

- **建议**：为项目设定清晰的规则文件，并在对话中用@file/@folder等指令精准指定上下文。
- **示例**：

```markdown:.cursor/rules/rules-main.mdc
# 登录表单开发规范
- 所有表单组件必须使用受控组件写法
- 校验逻辑抽离为自定义hook
- 错误提示样式统一
```

```plaintext
@file src/components/LoginForm.tsx
请优化此组件，确保符合表单开发规范
```

> **讲解**：规则和上下文让AI更懂你的项目，减少返工。

#### 3.1.4 持续反馈与增量优化

- **建议**：每次让AI生成代码后，及时人工审查和反馈，发现问题直接修正或用自然语言补充说明。
- **示例**：

```typescript
// AI初版生成：
function validateEmail(email: string): boolean {
  return email.includes('@');
}

// 你反馈：请用正则表达式严格校验邮箱格式

// AI优化后：
function validateEmail(email: string): boolean {
  return /^[\w.-]+@[\w.-]+\.[a-zA-Z]{2,}$/.test(email);
}
```

> **讲解**：通过多轮反馈，AI会逐步贴合你的风格和需求。

#### 3.1.5 真实案例：表单开发全流程

**需求描述**：实现一个注册表单，包含用户名、邮箱、密码，所有字段必填，邮箱需校验格式。

**结构化拆解**：
- RegisterForm 组件
- useRegisterForm hook
- validateEmail 工具函数

**规则文件片段**：
```markdown:.cursor/rules/rules-main.mdc
# 注册表单规范
- 所有输入框必须有label
- 校验逻辑抽离为hooks
- 错误提示统一用ErrorMessage组件
```

**Prompt与AI对话**：
```plaintext
请用React+TypeScript实现注册表单，要求：
- 用户名、邮箱、密码必填
- 邮箱格式校验，错误时显示ErrorMessage
- 校验逻辑抽离为useRegisterForm hook
```

**AI生成代码示例**：

```tsx:src/components/RegisterForm.tsx
import { useRegisterForm } from '../hooks/useRegisterForm';
import { ErrorMessage } from './ErrorMessage';

export function RegisterForm() {
  const { values, errors, handleChange, handleSubmit } = useRegisterForm();

  return (
    <form onSubmit={handleSubmit}>
      <label>
        用户名：
        <input name="username" value={values.username} onChange={handleChange} />
      </label>
      {errors.username && <ErrorMessage message={errors.username} />}
      <label>
        邮箱：
        <input name="email" value={values.email} onChange={handleChange} />
      </label>
      {errors.email && <ErrorMessage message={errors.email} />}
      <label>
        密码：
        <input name="password" type="password" value={values.password} onChange={handleChange} />
      </label>
      {errors.password && <ErrorMessage message={errors.password} />}
      <button type="submit">注册</button>
    </form>
  );
}
```

```typescript:src/hooks/useRegisterForm.ts
import { useState, type ChangeEvent, type FormEvent } from 'react';

function validateEmail(email: string): boolean {
  return /^[\w.-]+@[\w.-]+\.[a-zA-Z]{2,}$/.test(email);
}

export function useRegisterForm() {
  const [values, setValues] = useState({ username: '', email: '', password: '' });
  const [errors, setErrors] = useState<{ [k: string]: string }>({});

  function handleChange(e: ChangeEvent<HTMLInputElement>) {
    setValues((previous) => ({ ...previous, [e.target.name]: e.target.value }));
  }

  function handleSubmit(e: FormEvent) {
    e.preventDefault();
    const newErrors: { [k: string]: string } = {};
    if (!values.username) newErrors.username = '用户名必填';
    if (!values.email) newErrors.email = '邮箱必填';
    else if (!validateEmail(values.email)) newErrors.email = '邮箱格式错误';
    if (!values.password) newErrors.password = '密码必填';
    setErrors(newErrors);
    if (Object.keys(newErrors).length === 0) {
      // 提交逻辑
      alert('注册成功！');
    }
  }

  return { values, errors, handleChange, handleSubmit };
}
```

> **总结**：Ryo Lu 的建议核心是"结构化、明确、规则驱动、持续反馈"。只要你善用这些方法，AI就能成为你高效开发的超级助手。

### 3.2 测试用例驱动开发详细示例

```typescript
// 先写测试用例
// 文件：src/utils/__tests__/add.test.ts
import { add } from '../add';

test('add函数可以正确相加', () => {
  expect(add(1, 2)).toBe(3);
  expect(add(1, 2, 3)).toBe(6);
});

// 然后让AI根据测试用例生成add函数
// 文件：src/utils/add.ts
export function add(...args: number[]): number {
  return args.reduce((sum, cur) => sum + cur, 0);
}
```
> **解释**：先写测试用例，锁定功能目标，AI会自动生成通过测试的代码。

### 3.3 错误修正与AI学习

```typescript
// AI生成的代码有误，直接手动修正
function add(...args: number[]): number {
  // AI生成的有bug，手动修正
  return args.reduce((sum, cur) => sum + cur, 0);
}
```
> **解释**：人工修正是验收手段，不会自动形成可靠记忆。若某类错误重复出现，应把它变成项目规则、测试或 lint 规则，才能在新会话中稳定生效。

### 3.4 上下文精准控制

- 使用@file、@folder指令指定AI关注的文件或目录。
- 例如：

```plaintext
@file src/components/UserProfile.tsx
请优化此组件的可读性和注释
```

## 4. Cursor MCP最佳实践推荐

### 4.1 MCP 协议核心概念与价值

#### 1. MCP 协议定义
MCP（Model Context Protocol）是 Host 与外部 Server 交换上下文、工具和资源的协议；数据层用 JSON-RPC。Cursor 是 Host 客户端，不负责决定协议规范，也不是“插件系统”的同义词。工具调用通常要用户批准，模型只能提出调用，Server 才真正访问数据库或 API。**MCP 不等于多智能体协议，也不是自动沙箱。** 2026-12 的官方 Python SDK v2 入口是 `MCPServer`/`Client`；完整协议示例见 [001 的 MCP 一节](/posts/tech/ai/app-dev/001-api-function-call/)。

#### 2. 核心优势
- **可复用接入**：同一 Server 可被支持 MCP 的不同 Host 发现和调用，减少每个 IDE 单独写集成的成本。
- **能力可发现**：客户端通过协议获取工具名称、说明、输入 Schema，不必把数据库 Schema 或 API 文档永久塞进系统提示。
- **语言无关但须实现协议**：Server 可用多种语言编写，仅仅“打印到 stdout”或暴露一个 HTTP URL 并不等于实现了 MCP。

### 4.2 MCP 服务器部署最佳实践

#### 1. 选择合适的传输模式

- **本地 stdio 传输（适合个人开发）**
  - Cursor 启动子进程，经 stdin/stdout 传 JSON-RPC；stdout 必须只输出协议消息，日志写 stderr，否则协议流会被污染。
  - 适用场景：本地文件、代码分析、开发数据库。能读本机文件不代表权限自动受控，仍按最小权限运行。

- **远程 Streamable HTTP（优先）与旧 SSE**
  - 截至 2026-12 Cursor 官方列出 stdio、SSE、Streamable HTTP 三种传输；远程新服务优先单端点 `/mcp` 的 Streamable HTTP，SSE 为旧端点兼容路线。
  - 远程共享需要 TLS、鉴权、租户配额、审计和最小权限；不要为了团队共享就把带写权限的数据库直连服务裸露在公网。

#### 2. 配置示例与步骤

- **本地 Node.js MCP 服务器配置**
  1. 在项目根目录创建 `.cursor/mcp.json`。把连接串放在已加入 `.gitignore` 的 `.cursor/mcp-db.env`，不要写进项目 JSON。
  2. 写入以下配置：

     ```json
     {
       "mcpServers": {
         "database-connector": {
           "command": "node",
           "args": ["scripts/mcp-db.js"],
            "envFile": ".cursor/mcp-db.env"
         }
       }
     }
     ```
  3. 在编辑器的 Customize → MCP 页面确认服务器已启用；CLI 用户可运行 `agent mcp list` 查看状态、`agent mcp enable database-connector` 加入本地批准列表。旧稿的 `cursor sync mcp` 不是现行官方命令。

  > **验收**：先用只读账号查询 `SELECT 1`，再确认越权表不可读、写语句失败。若连接器是自写 Flask 接口，需要改为真正的 MCP SDK，不能只把 REST 路由改名。

- **远程 Streamable HTTP 服务器配置**
  1. 部署实现 MCP、支持 Streamable HTTP 和认证的服务，以 `/mcp` 暴露。
  2. 在用户级 `~/.cursor/mcp.json` 中添加。OAuth 由 Cursor 的登录流程处理时，不在文件里写 token；静态 token 只放本机、限制文件权限并准备轮换。

     ```json
     {
       "mcpServers": {
         "remote-api": {
            "url": "https://mcp.example.com/mcp"
         }
       }
     }
     ```
  3. 在 Customize → MCP 完成 OAuth 登录或检查连接；CLI 同样可用 `agent mcp list`。旧稿中的 `auth.bearerToken`、`compression`、`syncInterval` 字段并非可依赖的官方配置项。

  > **验收**：分别测试 token 缺失、过期、无权限工具、上游超时和重复调用；失败不能显示成成功。远程 Server 的授权、日志和限流在服务端实现，不能靠 Cursor 配置文件保证。

### 4.3 MCP 工具在开发中的实战应用

#### 1. 数据库交互最佳实践

- **场景：自动生成数据库查询代码**
  1. 配置数据库 MCP 服务器（如 PostgreSQL 连接器）
  2. 在 Cursor 中输入提示：

     ```plaintext
     使用 PostgreSQL 数据库查询用户表中注册时间在近30天内的用户，并按注册时间降序排列
     ```
  3. 批准工具调用请求

  > **结果**：Cursor 自动生成 SQL 查询语句，并返回结果：

     ```sql
     SELECT * FROM users
     WHERE registration_time >= NOW() - INTERVAL '30 days'
     ORDER BY registration_time DESC;
     ```

#### 2. GitHub 协作集成

- **场景：自动创建 PR 并生成变更说明**
  1. 配置 GitHub MCP 服务器（需提供 Personal Access Token）
  2. 完成代码修改后输入提示：

     ```plaintext
     创建一个名为 "feat/add-user-authentication" 的分支，并生成 PR，标题为"添加用户认证功能"，描述中包含登录、注册接口的变更
     ```
  3. 优先让 Agent 只准备分支名、变更摘要和 PR 草稿，由开发者检查 diff 后手动推送。若要自动执行工具，应限权到目标仓库、限制分支并关闭强制推送；不要对拥有生产写权限的 token 开放无审批执行。

  > **成功时预期结果**（取决于 token 权限与仓库保护；本次未执行）：
  > - 自动创建分支并推送代码
  > - 生成包含详细变更说明的 PR
  > - PR 描述示例：

     ```markdown
     ### 变更内容
     - 添加登录接口（`src/api/auth/login.ts`）
     - 实现注册功能（`src/controllers/register.ts`）
     - 更新认证中间件（`src/middleware/auth.ts`）
     ```

#### 3. 文档与代码同步生成

- **场景：根据 Notion 设计文档生成代码**
  1. 配置 Notion MCP 服务器（授权访问指定页面）
  2. 输入提示：

     ```plaintext
     根据 Notion 文档 "用户中心设计方案" 生成 React 组件，要求包含用户信息展示、设置按钮和退出登录功能
     ```
  3. 指定文档路径：`/company/product/user-center-design`

  > **结果**：
  > - 自动读取 Notion 文档中的设计要求
  > - 生成符合规范的 React 组件代码
  > - 组件示例：

     ```tsx
     import React, { useState } from 'react';
     import { Button, Card, Avatar } from 'antd';
     import { SettingOutlined, LogoutOutlined } from '@ant-design/icons';
     
     // 从 Notion 文档获取的用户信息结构
     interface UserInfo {
       name: string;
       email: string;
       avatarUrl: string;
     }
     
     const UserCenter: React.FC = () => {
       const [userInfo, setUserInfo] = useState<UserInfo>({
         name: '张三',
         email: 'zhangsan@example.com',
         avatarUrl: 'https://example.com/avatar.png'
       });
     
       const handleLogout = () => {
         // 从 Notion 文档获取的退出逻辑
         localStorage.removeItem('token');
         window.location.href = '/login';
       };
     
       return (
         <Card className="user-center-card">
           <Avatar size="large" src={userInfo.avatarUrl} />
           <div className="user-info">
             <h3>{userInfo.name}</h3>
             <p>{userInfo.email}</p>
           </div>
           <div className="action-buttons">
             <Button type="primary" icon={<SettingOutlined />}>
               账户设置
             </Button>
             <Button danger icon={<LogoutOutlined />} onClick={handleLogout}>
               退出登录
             </Button>
           </div>
         </Card>
       );
     };
     
     export default UserCenter;
     ```

### 4.4 高级技巧与性能优化

#### 1. 多工具协同工作流

- **场景：自动化测试与代码生成联动**
  1. 配置 Jest 测试生成 MCP 工具和代码生成工具
  2. 输入提示：

     ```plaintext
     生成一个计算订单总价的函数，并为其编写单元测试，要求：
     - 支持数组输入
     - 处理空数组情况
     - 包含边界值测试
     ```
  3. 启用工具链自动调用

  > **结果**：
  > - 生成业务代码 `calculateOrderTotal.ts`：

     ```typescript
     /**
      * 计算订单总价
      * @param items 订单商品数组，每个商品包含price和quantity
      * @returns 订单总价
      */
     export function calculateOrderTotal(items: { price: number; quantity: number }[]): number {
       if (!items || items.length === 0) {
         return 0;
       }
     
       return items.reduce((total, item) => {
         return total + (item.price * item.quantity);
       }, 0);
     }
     ```
  > - 自动生成测试文件 `calculateOrderTotal.test.ts`：

     ```typescript
     import { calculateOrderTotal } from './calculateOrderTotal';
     
     describe('calculateOrderTotal', () => {
       it('should return 0 for empty array', () => {
         expect(calculateOrderTotal([])).toBe(0);
       });
     
       it('should calculate total correctly', () => {
         const items = [
           { price: 10, quantity: 2 },
           { price: 5, quantity: 3 }
         ];
         expect(calculateOrderTotal(items)).toBe(35);
       });
     
       it('should handle single item', () => {
         expect(calculateOrderTotal([{ price: 20, quantity: 1 }])).toBe(20);
       });
     });
     ```

#### 2. 性能优化策略

- **配置工具过滤**
  在 `.cursor/mcp.json` 中添加工具过滤：

  ```json
  {
    "mcpServers": {
      "filtered-tools": {
        "command": "node",
        "args": ["scripts/mcp-tools.js"],
        "env": {
          "FILTER_TOOLS": "database,github" // 仅启用指定工具
        }
      }
    }
  }
  ```

- **工具过滤与上下文预算**
  Cursor 的 MCP 清单不是完整安全策略。选择少量与当前任务相关的 Server，在 Server 端只注册必要工具；记录每个 Server 返回的工具数和 Schema 大小，观察上下文占用、选择错误率和延迟。旧稿的 `FILTER_TOOLS` 环境变量、`compression: "gzip"`、`syncInterval: 500` 只是自写 Server 才可能识别的自定义字段，不能写成通用 Cursor 配置。

### 4.5 安全与权限管理

#### 1. 敏感信息保护

- 避免在配置文件中硬编码 API 密钥
- 使用环境变量管理认证信息
- 在项目 `.gitignore` 中添加 `.cursor/mcp-db.env` 等密钥文件；没有密钥的服务器清单可以版本控制，含静态 token 的用户级配置不要提交。

  本地配置示例（环境文件内容的键名由 Server 代码约定，本示例不写真实值）：
  ```json
  {
    "mcpServers": {
      "secure-api": {
        "command": "python",
        "args": ["scripts/secure-mcp.py"],
        "envFile": ".cursor/mcp-db.env"
      }
    }
  }
  ```

#### 2. 远程服务安全

- 启用 HTTPS 加密传输
- 实现 Token 认证机制
- 限制 IP 访问白名单

### 4.6 常见问题与解决方案

#### 1. 工具调用失败

- 配置路径错误
- 服务端口被占用
- 认证信息失效

  解决方案：
  1. 检查 `mcp.json` 配置格式
  2. 在 Customize → MCP 查看状态，或用 `agent mcp list` / `agent mcp list-tools <identifier>` 检查服务器与工具；旧稿的 `cursor mcp status` 不是现行官方命令。
  3. 重新生成并配置 API 密钥

#### 2. 多工具冲突

- 现象：Cursor 无法正确选择工具

  解决方案：
   - 在 Server 中保证工具名唯一，说明中写清“何时用、何时不用”，不要只靠模型猜。
   - 在提示里明确指定要调用的工具名和成功标准；减少同时启用的无关 Server。
   - 不设没有来源的“最多 40 个”门槛，按实际上下文占用和工具选择评测决定启用范围。

### 4.7 实践结果与效率提升

通过合理应用 MCP，团队可以复用工具接入、统一审计字段并减少重复开发；净收益要通过任务完成时间、审批等待、错误率与维护成本测量。旧稿“效率提升 30%+”没有受控实验支撑，不能当作承诺；工具统一也不会自动消除数据权限和间接提示注入风险。


## 5. Cursor编写吃豆人小游戏详细示例

- 步骤拆解：
  1. 设定项目规则（如React+TypeScript，组件结构、样式规范）。
  2. 用Prompt描述需求："用React+TypeScript实现基础吃豆人小游戏，含玩家、豆子、怪物、地图四大模块。"
  3. 逐步细化每个模块功能，先实现地图和玩家移动。
  4. 添加豆子、怪物、计分板等，每步写测试用例。
  5. 反复调试，人工修正AI生成细节，确保体验流畅。
  6. 集成所有模块，完善UI和交互。
- 创新性实践：可让AI自动生成部分美术资源（如SVG），用MCP一键打包部署线上预览。

### 5.1 项目结构与规则设定

```plaintext
src/
  components/
    Pacman.tsx
    Map.tsx
    Ghost.tsx
    ScoreBoard.tsx
    PacmanGame.tsx
  hooks/
    usePlayerMove.ts
    useGhostAI.ts
  assets/
    pacman.svg
    ghost.svg
```

`.cursor/rules/nextjs.mdc` 等 `.mdc` 规则文件（参考上文）；不存在可依赖的 `.cursor/rules.json` 规则入口。

### 5.2 用Prompt生成基础组件

```plaintext
// 你输入
用React+TypeScript实现一个基础的吃豆人地图组件，地图为10x10格子，玩家初始在左上角

// Cursor生成
src/components/Map.tsx
----------------------
import React from 'react';

const SIZE = 10;

export function Map({ playerPosition }: { playerPosition: [number, number] }) {
  return (
    <div style={{ display: 'grid', gridTemplateColumns: `repeat(${SIZE}, 20px)` }}>
      {Array.from({ length: SIZE * SIZE }).map((_, idx) => {
        const x = Math.floor(idx / SIZE);
        const y = idx % SIZE;
        const isPlayer = playerPosition[0] === x && playerPosition[1] === y;
        return (
          <div key={idx} style={{
            width: 20, height: 20, border: '1px solid #ccc',
            background: isPlayer ? 'yellow' : 'white'
          }}>
            {isPlayer ? '😃' : ''}
          </div>
        );
      })}
    </div>
  );
}
```
> **解释**：通过自然语言描述，AI自动生成地图组件代码，初学者只需理解和微调。

### 5.3 玩家移动逻辑（自定义Hook）

```typescript:src/hooks/usePlayerMove.ts
import { useState } from 'react';

export function usePlayerMove(initial: [number, number]) {
  const [pos, setPos] = useState(initial);

  function move(direction: 'up' | 'down' | 'left' | 'right') {
    setPos(([x, y]) => {
      switch (direction) {
        case 'up': return [Math.max(0, x - 1), y];
        case 'down': return [Math.min(9, x + 1), y];
        case 'left': return [x, Math.max(0, y - 1)];
        case 'right': return [x, Math.min(9, y + 1)];
        default: return [x, y];
      }
    });
  }

  return [pos, move] as const;
}
```
> **解释**：自定义Hook管理玩家位置，支持上下左右移动，边界自动限制。

### 5.4 组件集成与交互

```tsx:src/components/PacmanGame.tsx
import { Map } from './Map';
import { usePlayerMove } from '../hooks/usePlayerMove';

export function PacmanGame() {
  const [playerPos, move] = usePlayerMove([0, 0]);

  return (
    <div>
      <Map playerPosition={playerPos} />
      <div style={{ marginTop: 10 }}>
        <button onClick={() => move('up')}>上</button>
        <button onClick={() => move('down')}>下</button>
        <button onClick={() => move('left')}>左</button>
        <button onClick={() => move('right')}>右</button>
      </div>
    </div>
  );
}
```
> **解释**：将地图和移动逻辑集成，初学者可通过按钮控制玩家移动，体验完整开发流程。

### 5.5 扩展：添加豆子与怪物

```tsx:src/components/Map.tsx
import React from 'react';
const SIZE = 10;

// 扩展版：替换前文同名 Map 组件；豆子与怪物都是示例坐标。
export function Map({ playerPosition, beans = [], ghosts = [] }: {
  playerPosition: [number, number],
  beans?: [number, number][],
  ghosts?: [number, number][]
}) {
  return (
    <div style={{ display: 'grid', gridTemplateColumns: `repeat(${SIZE}, 20px)` }}>
      {Array.from({ length: SIZE * SIZE }).map((_, idx) => {
        const x = Math.floor(idx / SIZE);
        const y = idx % SIZE;
        const isPlayer = playerPosition[0] === x && playerPosition[1] === y;
        const isBean = beans.some(([bx, by]) => bx === x && by === y);
        const isGhost = ghosts.some(([gx, gy]) => gx === x && gy === y);
        return (
          <div key={idx} style={{
            width: 20, height: 20, border: '1px solid #ccc',
            background: isPlayer ? 'yellow' : isGhost ? 'red' : 'white'
          }}>
            {isPlayer ? '😃' : isGhost ? '👻' : isBean ? '•' : ''}
          </div>
        );
      })}
    </div>
  );
}
```
> **解释**：支持传入豆子和怪物的位置，地图上会显示不同的图标。

### 5.6 常见问题与调试技巧

- **问题**：组件未渲染或报错？
  - **解决**：检查props类型、导入路径、React版本。
- **技巧**：用`console.log`调试玩家位置、豆子数组等。
- **进阶**：可用AI生成SVG美术资源，提升游戏美观度。

## 总结

Cursor代表了AI编程工具的最新进化方向。通过规则驱动、上下文管理、多模型协作、自动化MCP和创新实战，开发者可以极大提升效率与代码质量。善用Cursor，既能加速个人成长，也能推动团队协作与创新。未来，AI将成为每个开发者不可或缺的"超级搭档"。

**结论与建议**  
- 建议团队和个人开发者尽快尝试Cursor，将其纳入日常开发流程，结合规则、MCP和最佳实践，持续优化AI协作体验。
- 鼓励在实际项目中不断总结和完善规则，推动AI与人类开发者的深度融合。
- 关注Cursor官方和社区的最新动态，持续学习和迭代，保持技术领先。

---

> **实测边界**：这些片段是用于讲解协作流程的 TypeScript/React 示例，不是完整吃豆人游戏，也没有在本次审校中启动 Cursor 或浏览器逐段运行。复制到项目时仍需配置 TypeScript/JSX 工具链、安装依赖并运行类型检查；涉及真实 MCP 服务器时先验证工具与授权。把“生成代码”变成“通过测试且人工审阅的 diff”，才是使用 AI 编程工具的完成标准。

---

截至 2026-12 核对来源：

- [Cursor Docs — Rules](https://cursor.com/docs/rules)：`.cursor/rules/*.mdc`、frontmatter、四种应用方式与替代的 `AGENTS.md`。
- [Cursor Docs — MCP](https://cursor.com/docs/mcp)：三种传输、stdio/远程配置、OAuth、工具审批；文中旧命令与自定义字段已按此纠正。
- [Cursor Docs — Search](https://cursor.com/docs/agent/tools/search)：Instant Grep 本地搜索与“打开文件仍可能进入模型请求”的边界。
- [Cursor Docs — CLI reference: MCP](https://cursor.com/docs/cli/reference/parameters)：`agent mcp list/list-tools/enable/login`。
- [Cursor Docs — Agent Skills](https://cursor.com/docs/skills)：`/create-rule` 等内置技能。

[返回系列目录](/posts/tech/ai/app-dev/start/) · [上一篇：Prompt 提示词](/posts/tech/ai/app-dev/002-prompt/) · [下一篇：Cursor 数据可视化与洞察实战](/posts/tech/ai/app-dev/004-cursor-learn/)
