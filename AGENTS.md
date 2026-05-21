# Codex 工作约束

## 仓库定位

本仓库是一个 Codex Skill 文档项目，不是 Web App 项目。

当前目标是沉淀一个名为 `Vibe Product Framing Skill` 的 Skill，用于帮助 vibe coding 创作者、AI 产品经理、独立开发者，在正式写代码之前，把模糊产品想法转化为结构化、可执行、可复用的产品构思文档。

所有工作都必须服务于“Vibe Coding 前期产品构思”，而不是直接进入应用开发阶段。

## 当前阶段允许的工作

当前阶段只允许创建和修改 Markdown 文档。

允许的产出包括：

- Skill 说明文档
- 产品构思方法论
- 业务分析方法论
- 技术拆解方法论
- Product Brief 模板
- MVP Scope 模板
- Technical Architecture 模板
- Acceptance Criteria 模板
- 示例案例文档
- 可交给 AI 编程工具执行的 Development Prompt

## 禁止事项

除非用户明确要求进入后续阶段，否则不要创建、修改或初始化以下内容：

- Next.js 项目
- React 组件
- 前端页面
- 后端服务
- API 路由
- 数据库 Schema
- ORM 配置
- 部署配置
- CI/CD 配置
- 运行时环境配置
- 遥测、埋点或分析代码

不要主动执行 `npm create`、`npx create-next-app`、`pnpm create`、数据库初始化、部署初始化等会把仓库转为 Web App 或工程项目的操作。

## Skill 最终目标

本 Skill 的最终目标是把一个模糊产品想法转化为以下结构化交付物：

- Product Brief
- MVP Scope
- Technical Architecture
- Acceptance Criteria
- Development Prompt

这些交付物必须能够继续服务于后续的 Agent 工作流拆解和产品化开发。

## 三阶段路线

所有文档都要面向以下三阶段路线设计：

1. 第一阶段：Skill
   - 沉淀可复用的产品构思方法、模板和案例。
   - 让 Codex 能根据用户的模糊想法生成结构化 Product Brief。

2. 第二阶段：Coze Agent 工作流
   - 将 Skill 中的步骤拆解为可执行的 Agent 节点。
   - 每个节点应有明确输入、处理逻辑、输出格式和验收标准。

3. 第三阶段：Web App
   - 将已验证的 Skill 和 Coze Agent 工作流产品化。
   - Web App 阶段之前，不要提前创建前端、后端、数据库或部署代码。

## 输出风格

所有输出应遵循以下风格：

- 中文为主，必要时保留英文产品术语。
- 结构化，优先使用标题、列表、表格和模板字段。
- 直接，不绕弯，不写无关背景。
- 可执行，每个建议都要能转化为下一步动作。
- 避免空话、鸡汤、泛泛鼓励和不可验证的判断。

## 文档质量要求

所有 Markdown 文档都应满足以下要求：

- 能直接用于后续 Agent 工作流拆解。
- 字段定义清晰，避免只写概念不写用途。
- 模板必须可以被用户直接填充。
- 示例必须可以作为测试样例。
- 输出内容要能支持生成完整 Product Brief。
- 技术建议应保持前期架构层级，不进入具体代码实现。

## 完成标准

一次修改完成时，应检查是否满足以下标准：

- Skill 可以被复用。
- 模板可以被填充。
- 示例可以作为测试样例。
- 后续可以拆成 Coze 节点。
- 文档内容能支撑从模糊想法到 Product Brief、MVP Scope、Technical Architecture、Acceptance Criteria、Development Prompt 的完整转化。

