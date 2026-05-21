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
    │   └── acceptance-criteria-template.md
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
- When to Use
- Input Expected
- Step-by-step Workflow
- Output Format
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

### examples/

完整案例，用于测试 Skill 是否能产出真实作品集级别的结果。

- `ielts-reading-app.md`：雅思阅读结构脑训练 Web App。
- `ai-product-copilot.md`：AI 产品经理 Copilot。

## Skill 工作流

使用 Skill 时，按以下顺序生成结果：

1. Product One-liner
2. Target User and Scenario
3. Core Pain Point
4. Current Alternative Solution
5. Business Value
6. MVP Scope
7. Technical Architecture
8. Data Structure
9. Acceptance Criteria
10. Risk and Blind Spot Check
11. Development Prompt

## 固定输出格式

Skill 的最终输出应使用以下结构：

```markdown
# Vibe Coding Product Brief

## 1. 产品一句话定义
## 2. 目标用户
## 3. 使用场景
## 4. 核心痛点
## 5. 现有替代方案
## 6. AI 介入价值
## 7. 业务价值
## 8. MVP 范围
## 9. 暂时不做的功能
## 10. 用户主流程
## 11. 页面结构
## 12. 数据结构
## 13. 技术架构
## 14. 验收标准
## 15. 风险与盲点
## 16. 可交给 AI 编程工具的开发提示词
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

| 节点 | 作用 | 输出 |
| --- | --- | --- |
| Input Collector | 收集用户想法和上下文 | 原始输入、缺失字段 |
| Assumption Builder | 补全默认假设 | 默认假设、待确认问题 |
| Product Framer | 生成产品定义 | 一句话、用户、场景、痛点 |
| Business Analyzer | 分析业务价值 | 旧方案、AI 价值、业务价值 |
| MVP Scoper | 收敛 V1 范围 | 必做、暂不做、最小闭环 |
| Architecture Planner | 设计技术架构 | 页面、数据、AI、mock 策略 |
| Acceptance Designer | 生成验收标准 | 功能、页面、数据、AI 输出验收 |
| Risk Reviewer | 检查风险盲点 | 风险列表、调整建议 |
| Prompt Composer | 生成开发提示词 | Development Prompt |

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
- 四份可复用模板：`assets/`
- 两个完整案例：`examples/`

待补充：

- 文旅 AI Agent 案例：`examples/cultural-tourism-agent.md`
- 可选 Coze 节点细化文档
- 可选未来 Web App 页面与数据逻辑文档

