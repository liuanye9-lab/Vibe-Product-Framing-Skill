# Vibe Product Framing Skill

## 项目定位

本仓库是一个 Codex Skill 文档项目，不是 Web App 项目。

当前阶段只沉淀 `vibe-product-framing` Skill 的方法论、模板和案例，用于帮助 vibe coding 创作者、AI 产品经理、独立开发者，在正式写代码之前，把模糊产品想法转化为结构化开发前文档。

这个 Skill 的核心目标是生成：

- Product Brief
- MVP Scope
- Technical Architecture
- Acceptance Criteria
- Development Prompt

## 适用场景

当用户只有一个模糊产品想法，但还没有形成清晰开发需求时，可以使用这个 Skill。

典型场景：

- 想做一个 Web App，但还没想清楚用户、场景、功能和数据结构。
- 想做一个 AI Agent，但还没拆清楚节点、输入、输出和验收标准。
- 想做一个 SaaS 或作品集项目，但还没有收敛 MVP。
- 准备使用 Claude Code、Codex、Cursor 等 AI 编程工具，但担心直接开写导致范围失控。
- 想把 vibe coding 前期构思沉淀为可复用工作流。

## 目录结构

```text
.
├── AGENTS.md
├── README.md
└── vibe-product-framing/
    ├── SKILL.md
    ├── references/
    │   ├── product-thinking.md
    │   ├── business-thinking.md
    │   └── technical-thinking.md
    ├── assets/
    │   ├── product-brief-template.md
    │   ├── mvp-scope-template.md
    │   ├── tech-architecture-template.md
    │   ├── acceptance-criteria-template.md
    │   └── development-prompt-template.md
    └── examples/
        ├── ielts-reading-app.md
        └── ai-product-copilot.md
```

## 核心文件说明

### AGENTS.md

约束 Codex 在本仓库中的工作方式。

重点规则：

- 本仓库是 Skill 文档项目，不是 Web App 项目。
- 当前阶段只允许创建和修改 Markdown 文档。
- 不主动创建 Next.js、React、后端、数据库或部署配置。
- 所有输出服务于“Vibe Coding 前期产品构思”。

### vibe-product-framing/SKILL.md

Skill 核心说明文件。

包含：

- name 和 description
- Purpose
- Invocation Logic
- When to Use
- Input Expected
- Input Triage
- Step-by-step Workflow
- Quality Gates
- Output Format
- Agentic Workflow Mapping
- Rules
- Final Development Prompt Rules

### references/

方法论参考文档，用于支撑 Skill 的判断逻辑。

- `product-thinking.md`：产品思维，负责用户、场景、痛点、旧方案、新方案、MVP 收敛。
- `business-thinking.md`：业务思维，负责用户价值、产品所有者价值、价值假设、商业化和业务风险。
- `technical-thinking.md`：技术思维，负责前端、后端、数据库、AI API、工作流编排、mock 策略和技术风险。

### assets/

可复用模板文件。

- `product-brief-template.md`：用于生成 Product Brief。
- `mvp-scope-template.md`：用于收敛 V1、V2 和最小闭环。
- `tech-architecture-template.md`：用于设计开发前技术架构。
- `acceptance-criteria-template.md`：用于定义可观察、可测试的验收标准。
- `development-prompt-template.md`：用于生成可直接交给 Claude Code、Codex、Cursor 执行的开发提示词。

### examples/

完整案例，用于测试 Skill 是否能产出真实作品集级别的结果。

- `ielts-reading-app.md`：雅思阅读结构脑训练 Web App。
- `ai-product-copilot.md`：AI 产品经理 Copilot。

## Skill 工作流

使用 Skill 时，按以下顺序生成结果：

0. Invocation Logic
1. Input Triage
2. Product One-liner
3. Target User and Scenario
4. Core Pain Point
5. Current Alternative Solution
6. Business Value
7. MVP Scope
8. Technical Architecture
9. Data Structure
10. Acceptance Criteria
11. Risk and Blind Spot Check
12. Quality Gates
13. Development Prompt

## 触发逻辑

当用户输入满足以下任一条件时，应优先使用本 Skill，而不是直接进入代码实现：

- 用户只有一句模糊产品想法。
- 用户想使用 Codex、Claude Code、Cursor、vibe coding 等方式开发产品，但还没有清晰需求。
- 用户提到 Web App、AI Agent、SaaS、作品集项目，但没有说明目标用户、使用场景、核心痛点、MVP 范围或验收标准。
- 用户要求“帮我做页面 / 写代码 / 生成前端”，但需求仍停留在视觉、功能或概念层。
- 用户想把一个项目拆成后续 Coze Agent 工作流或 Web App 产品。

如果用户已经提供完整 PRD、技术方案和验收标准，可以跳过完整 Skill，只执行 Risk Review 或 Development Prompt Composer。

## 输入分诊

生成正式 Product Brief 前，先判断用户输入质量：

- 已知信息：产品想法、目标用户、使用场景、核心痛点、产品形态、AI 能力需求、数据库需求、技术约束。
- 缺失信息：目标用户是否过宽、场景是否不具体、痛点是否空泛、MVP 是否缺少边界、AI 或数据库必要性是否不清楚。
- 默认假设：信息缺失时继续工作，但必须显式标注“默认假设”；方向明显分叉时输出“待确认问题”。

## Quality Gates

每次输出前必须通过以下质量门：

- Gate 1: 用户与场景检查，目标用户不能宽泛，场景必须绑定具体任务。
- Gate 2: MVP 范围检查，V1 只验证一个核心闭环，不默认加入登录、支付、团队协作、复杂后台、数据库、RAG 或文件上传。
- Gate 3: AI 必要性检查，必须说明 AI 介入的具体环节、非 AI 替代方式和 mock output 验证可能。
- Gate 4: 技术复杂度检查，判断 V1 是否真的需要后端、数据库、登录，是否可以用 mock data、local state、静态 JSON 验证。
- Gate 5: Development Prompt 检查，最终提示词必须包含产品目标、技术栈、页面结构或 Agent 节点、用户流程、功能需求、数据结构、Mock data、验收标准和 V1 暂时不做事项。

## 固定输出格式

Skill 的最终输出应使用以下结构：

```markdown
# Vibe Coding Product Brief

## 1. 输入分诊
## 2. 产品一句话定义
## 3. 目标用户
## 4. 使用场景
## 5. 核心痛点
## 6. 现有替代方案
## 7. AI 介入价值
## 8. 业务价值
## 9. MVP 范围
## 10. 暂时不做的功能
## 11. 用户主流程
## 12. 页面结构
## 13. 数据结构
## 14. 技术架构
## 15. 验收标准
## 16. 风险与盲点
## 17. Quality Gates 检查结果
## 18. 可交给 AI 编程工具的开发提示词
```

## 如何测试这个 Skill

可以用以下方式检查 Skill 是否可用。

### 1. 用模糊想法测试

输入：

```markdown
我想做一个 AI 工具，帮助小红书博主规划选题和内容结构。
```

期望输出：

- 明确目标用户，不写“所有内容创作者”。
- 明确使用场景，例如选题策划、内容排期、爆款结构拆解。
- 明确核心痛点。
- 明确旧方案，例如手动刷竞品、Notion 记录、ChatGPT 自由问答。
- 收敛 MVP，不做完整内容运营平台。
- 输出可复制给 AI 编程工具的 Development Prompt。

### 2. 用模板填充测试

检查 `assets/` 中每个模板是否可以直接填写：

- 是否有清晰字段。
- 是否有可填写占位符。
- 是否能生成完整 Product Brief、MVP Scope、技术架构和验收标准。

### 3. 用案例回归测试

检查 `examples/` 中的案例是否满足：

- 包含 16 个固定章节。
- 不是空泛描述。
- 有真实用户、场景、痛点和业务价值。
- 有明确 MVP 和暂时不做事项。
- 最后的 Development Prompt 可以直接复制给 Claude Code、Codex 或 Cursor。

## 面向 Coze Agent 工作流

这个 Skill 后续可以拆成 Coze Agent 工作流节点：

| 模块 | 类似 Command / Agent | 输入 | 输出 | 质量标准 |
| --- | --- | --- | --- | --- |
| Input Collector | /collect-product-input | 用户原始想法 | 已知信息、缺失信息 | 不遗漏关键字段 |
| Assumption Builder | assumption-agent | 缺失字段 | 默认假设、待确认问题 | 假设必须显式标注 |
| Product Framer | product-agent | 用户、场景、痛点 | 产品一句话、核心痛点 | 不空泛、不宽泛 |
| Business Analyzer | business-agent | 产品定义 | 旧方案、业务价值、价值假设 | 能说明为什么值得做 |
| MVP Scoper | mvp-agent | 产品定义和业务价值 | V1、V2、暂不做、最小闭环 | V1 不变成大平台 |
| Architecture Planner | tech-agent | MVP Scope | 技术架构、数据结构、mock 策略 | 不过度工程化 |
| Acceptance Designer | qa-agent | MVP 和架构 | 验收标准 | 可观察、可测试 |
| Risk Reviewer | risk-agent | 完整草稿 | 风险、盲点、调整建议 | 能指出反证和失败条件 |
| Prompt Composer | prompt-agent | 所有前置结果 | Development Prompt | 可直接交给 Codex 执行 |

## 面向未来 Web App

未来 Web App 可以基于当前 Skill 的产品逻辑设计：

- 输入页：收集产品想法、目标用户、场景、技术约束。
- Brief 页：展示 Product Brief。
- MVP 页：展示 V1、V2、暂不做和最小闭环。
- Architecture 页：展示技术架构和数据结构。
- Acceptance 页：展示验收标准。
- Prompt 页：生成并复制 Development Prompt。

当前阶段不创建 Web App，只保留产品逻辑基础。

## 当前完成状态

已完成：

- 仓库行为约束：`AGENTS.md`
- Skill 核心说明：`vibe-product-framing/SKILL.md`
- 三份参考方法论：`references/`
- 五份可复用模板：`assets/`
- 两个完整案例：`examples/`

待补充：

- 文旅 AI Agent 案例：`examples/cultural-tourism-agent.md`
- 可选 Coze 节点细化文档
- 可选未来 Web App 页面与数据逻辑文档
