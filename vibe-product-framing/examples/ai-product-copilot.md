# AI 产品经理 Copilot

## 1. 产品一句话定义

为 AI 产品经理和独立开发者提供一个产品构思 Copilot，帮助他们把模糊想法转化为场景分析、竞品研究、需求拆解、PRD、MVP 范围、技术架构、验收标准和开发提示词。

## 2. 目标用户

- 核心用户：AI 产品经理、独立开发者、vibe coding 创作者、早期创业者。
- 用户阶段：有产品想法，但还没有清晰 PRD、MVP 或开发任务。
- 能力特点：懂业务或懂 AI 工具，但不一定能系统完成产品定义和技术拆解。
- 使用频率：每次启动新项目、做作品集、验证创业想法或准备交给 AI 编程工具前使用。
- 第一版优先用户：想用 Claude Code、Codex、Cursor 快速开发作品集项目的个人创作者。

## 3. 使用场景

- 用户只有一句想法，例如“我想做一个 AI 求职助手”，但不知道如何拆成产品需求。
- 用户准备 vibe coding，但担心直接开写后范围失控。
- 用户想做 AI Agent，却没有明确 Agent 输入、节点、输出和验收标准。
- 用户需要把需求变成可交给 AI 编程工具执行的 Development Prompt。
- 用户想做作品集项目，需要展示产品思维、技术理解和落地能力。

## 4. 核心痛点

- 模糊想法无法直接变成开发任务，AI 编程工具容易生成漂亮但无业务闭环的页面。
- 用户容易跳过目标用户、场景、痛点、业务价值，直接讨论技术栈和界面。
- PRD 太重，vibe coding 又太轻，中间缺少适合快速项目的产品构思层。
- AI Agent 项目容易把“能聊天”误认为“能完成任务”，缺少节点、输入输出和验收标准。
- 用户不知道 MVP 应该砍掉什么，第一版经常变成大平台。

## 5. 现有替代方案

- 传统 PRD 模板：结构完整但过重，不适合快速作品集或 vibe coding。
- Notion 手写规划：灵活但依赖用户经验，输出质量不稳定。
- 直接问 ChatGPT：能生成文档，但容易空泛，缺少固定审查流程。
- 产品经理课程方法论：适合学习，不适合即时转化为开发提示词。
- 直接使用 AI 编程工具：开发速度快，但前期产品判断缺失，返工风险高。

## 6. AI 介入价值

- AI 将用户的模糊想法拆成固定产品框架，降低从想法到需求的转化门槛。
- AI 可以追问或默认假设目标用户、场景、痛点和 MVP 范围。
- AI 可以生成竞品替代方案分析，而不是只列功能清单。
- AI 可以把产品需求转译成技术架构和数据结构。
- AI 可以生成可直接交给 Claude Code / Codex / Cursor 的开发提示词。
- AI 可以做风险与盲点检查，提醒用户不要过度设计或过早工程化。

## 7. 业务价值

- 对用户：减少从想法到开发的前期混乱，提高 AI 编程工具产出质量。
- 对作品集：展示 AI 产品方法论、Agent 工作流设计、需求工程和开发前审查能力。
- 对后续产品化：可扩展为 AI 产品经理工作台，支持项目库、模板库、Agent 节点和协作。
- 对商业化：可面向独立开发者、AI 产品训练营、创业团队提供订阅或模板服务。
- 可验证指标：Brief 生成完成率、Development Prompt 复制次数、用户二次编辑率、项目生成数量、用户从输入到输出耗时。

## 8. MVP 范围

V1 必须实现：

- 用户输入一个模糊产品想法。
- 系统生成结构化 Product Brief。
- 系统生成 MVP Scope。
- 系统生成 Technical Architecture。
- 系统生成 Acceptance Criteria。
- 系统生成 Development Prompt。
- 支持默认假设标注。
- 支持“暂时不做的功能”列表，防止范围膨胀。
- 支持复制最终开发提示词。

V1 应该实现：

- 提供 3 个输入模板：Web App、AI Agent、SaaS。
- 支持输出预览分区折叠。
- 支持用户编辑关键字段后重新生成 Development Prompt。
- 提供示例项目入口，帮助用户理解输入质量。

## 9. 暂时不做的功能

- 不做团队协作。
- 不做真实竞品联网搜索。
- 不做完整项目管理系统。
- 不做任务看板。
- 不做多用户权限。
- 不做支付订阅。
- 不做文档版本历史。
- 不做自动生成代码。
- 不做直接部署 Web App。
- 不做复杂 RAG 知识库。

## 10. 用户主流程

1. 用户进入产品，选择项目类型：Web App、AI Agent、SaaS 或作品集项目。
2. 用户输入模糊想法、目标用户、想解决的问题和是否需要 AI。
3. 系统根据输入生成 Product Brief 草稿。
4. 用户查看默认假设和待确认问题。
5. 用户进入 MVP Scope，确认 V1 必须做、暂不做和最小闭环。
6. 系统生成 Technical Architecture 和 Data Structure。
7. 系统生成 Acceptance Criteria。
8. 系统汇总生成 Development Prompt。
9. 用户复制 Development Prompt，交给 Claude Code / Codex / Cursor 开发。

## 11. 页面结构

- 首页 / 输入页
  - 项目类型选择
  - 模糊想法输入框
  - 目标用户输入
  - 使用场景输入
  - AI / 数据库需求选择
- Product Brief 页
  - 产品一句话
  - 目标用户
  - 使用场景
  - 核心痛点
  - 现有替代方案
  - 业务价值
- MVP Scope 页
  - V1 必须做
  - V1 应该做
  - V1 暂时不做
  - 最小闭环
  - 成功标准
- Technical Architecture 页
  - 前端
  - 后端
  - 数据库
  - AI API
  - 工作流编排
  - V1 mock 策略
- Acceptance Criteria 页
  - 功能验收
  - 页面验收
  - 数据验收
  - AI 输出验收
  - 不做事项验收
- Development Prompt 页
  - 最终提示词预览
  - 复制按钮
  - V1 不做事项确认

## 12. 数据结构

### ProjectInput

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | string | 项目 ID |
| projectType | string | web-app / ai-agent / saas / portfolio |
| rawIdea | string | 用户输入的模糊想法 |
| targetUser | string | 用户填写的目标用户 |
| scenario | string | 使用场景 |
| problem | string | 想解决的问题 |
| needsAI | boolean | 是否需要 AI |
| needsDatabase | boolean | 是否需要数据库 |
| technicalLevel | string | 用户技术水平 |

### DefaultAssumption

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | string | 假设 ID |
| field | string | 缺失或被假设的字段 |
| assumption | string | 默认假设内容 |
| reason | string | 做出该假设的原因 |

### ProductBrief

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| oneLiner | string | 产品一句话 |
| targetUsers | string[] | 目标用户 |
| scenarios | string[] | 使用场景 |
| painPoints | string[] | 核心痛点 |
| alternatives | string[] | 现有替代方案 |
| aiValue | string | AI 介入价值 |
| businessValue | string | 业务价值 |

### MvpScope

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| mustHave | string[] | V1 必须做 |
| shouldHave | string[] | V1 应该做 |
| outOfScope | string[] | V1 暂时不做 |
| v2Ideas | string[] | V2 可考虑 |
| minimumLoop | string | 最小闭环 |
| successCriteria | string[] | 成功标准 |

### TechnicalArchitecture

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| frontend | string | 前端方案 |
| backend | string | 后端方案 |
| database | string | 数据库方案 |
| aiApi | string | AI API 方案 |
| workflow | string[] | 工作流节点 |
| mockStrategy | string | V1 mock 策略 |

### AcceptanceCriteria

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| functional | string[] | 功能验收 |
| page | string[] | 页面验收 |
| data | string[] | 数据验收 |
| aiOutput | string[] | AI 输出验收 |
| outOfScope | string[] | 不做事项验收 |

### DevelopmentPrompt

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | string | 提示词 ID |
| content | string | 可复制的开发提示词 |
| generatedAt | string | 生成时间 |

## 13. 技术架构

- 前端：React 或 Next.js，实现多步骤表单、结构化输出页和复制提示词功能。
- 后端：V1 可以不做真实后端，使用本地生成逻辑和 mock output；如果需要 AI 生成，可通过一个 API route 调用 LLM。
- 数据库：V1 不需要数据库，所有项目输入和输出可存在浏览器本地状态；后续可加入 Supabase 保存项目历史。
- AI API：V1 可先使用模板化生成逻辑和 mock 示例；增强版再接入 LLM，根据用户输入生成结构化文档。
- 工作流编排：输入收集 → Product Brief → MVP Scope → Technical Architecture → Acceptance Criteria → Development Prompt。
- 文件上传：V1 不支持文件上传。
- 认证：V1 不需要登录。
- 导出：V1 支持复制 Development Prompt；可选支持下载 Markdown。
- 部署：V1 可部署到 Vercel，作为作品集项目。
- V1 mock 策略：内置 3 个示例输入和对应输出，用于展示产品能力。

## 14. 验收标准

功能验收：

- 用户可以输入一个模糊产品想法并选择项目类型。
- 系统可以生成完整 Product Brief。
- 系统可以生成 MVP Scope，并明确 V1 不做事项。
- 系统可以生成技术架构和数据结构。
- 系统可以生成验收标准。
- 系统可以生成可复制的 Development Prompt。

页面验收：

- 至少包含输入页、Brief 页、MVP 页、架构页、验收页、Prompt 页。
- 每个输出页必须有清晰标题和结构化内容。
- Development Prompt 页必须有复制按钮。
- 缺少输入时必须展示默认假设或提示。

数据验收：

- 至少内置 3 个示例项目。
- 每个示例项目必须能生成完整 16 节输出。
- 用户当前会话中的输入、输出、默认假设必须能在页面间传递。

AI 输出验收：

- 输出不得只写愿景或口号，必须包含用户、场景、痛点、MVP、技术架构和验收标准。
- Development Prompt 必须包含产品目标、技术栈、页面结构、用户流程、功能需求、数据结构、mock data、验收标准和 V1 不做事项。
- 当用户输入不完整时，必须标注默认假设。

性能验收：

- 使用 mock 生成逻辑时，输出应在 1 秒内展示。
- 页面切换不应丢失用户已填写信息。

不做事项验收：

- V1 不应出现团队协作、支付、真实竞品搜索、自动写代码、部署管理、复杂权限等功能。

## 15. 风险与盲点

- 风险：产品输出变成通用 ChatGPT 文案。
  - 调整：固定输出结构，要求每个字段都绑定用户、场景、痛点或验收标准。
- 风险：用户输入太少，结果质量不稳定。
  - 调整：允许默认假设，但必须明确标注，并提供待确认问题。
- 风险：V1 过早接入复杂 AI 工作流。
  - 调整：先用模板化逻辑和示例数据验证流程，再接 LLM。
- 风险：用户以为这个工具会直接写代码。
  - 调整：明确定位为开发前产品构思和审查工具，最终输出 Development Prompt，而不是代码。
- 风险：技术架构建议过度复杂。
  - 调整：V1 默认本地状态、mock data、无登录、无数据库，除非用户明确需要。

## 16. 可交给 AI 编程工具的开发提示词

```markdown
请构建一个 AI 产品经理 Copilot Web App，用于帮助 AI 产品经理、独立开发者和 vibe coding 创作者，把模糊产品想法转化为 Product Brief、MVP Scope、Technical Architecture、Acceptance Criteria 和可复制的 Development Prompt。

产品目标：
- 做一个作品集级别的 AI 产品构思工具。
- 用户输入一个模糊想法后，可以获得结构化开发前文档。
- V1 重点是产品构思流程和提示词生成，不做真实项目管理平台。

技术栈：
- 使用 React 或 Next.js 实现前端。
- V1 不需要真实数据库。
- V1 不需要用户登录。
- V1 可以先使用本地模板化生成逻辑和 mock 示例。
- 如果接入 AI API，请只通过一个受控接口生成结构化输出，并保留 mock fallback。

页面结构：
- 输入页：项目类型选择、模糊想法输入、目标用户、使用场景、问题描述、是否需要 AI、是否需要数据库、用户技术水平。
- Product Brief 页：产品一句话、目标用户、使用场景、核心痛点、现有替代方案、AI 介入价值、业务价值。
- MVP Scope 页：V1 必须做、V1 应该做、V1 暂时不做、V2 可考虑、最小闭环、成功标准。
- Technical Architecture 页：前端、后端、数据库、AI API、工作流编排、文件上传、认证、导出、部署、V1 mock 策略。
- Acceptance Criteria 页：功能验收、页面验收、数据验收、AI 输出验收、导出验收、性能验收、不做事项验收。
- Development Prompt 页：展示最终可复制提示词，并提供复制按钮。

用户流程：
1. 用户进入输入页。
2. 用户选择项目类型，例如 Web App、AI Agent、SaaS 或作品集项目。
3. 用户填写模糊想法和已知信息。
4. 系统对缺失信息生成默认假设，并明确标注。
5. 系统生成 Product Brief。
6. 用户继续查看 MVP Scope、Technical Architecture 和 Acceptance Criteria。
7. 系统生成最终 Development Prompt。
8. 用户复制 Development Prompt，交给 Claude Code、Codex 或 Cursor。

功能需求：
- 必须支持输入一个模糊产品想法。
- 必须支持选择项目类型。
- 必须生成 Product Brief、MVP Scope、Technical Architecture、Acceptance Criteria 和 Development Prompt。
- 必须标注默认假设。
- 必须明确 V1 暂时不做的功能。
- 必须提供复制 Development Prompt 的按钮。
- 必须内置至少 3 个示例项目，方便用户一键查看效果。

数据结构：
- ProjectInput：id、projectType、rawIdea、targetUser、scenario、problem、needsAI、needsDatabase、technicalLevel。
- DefaultAssumption：id、field、assumption、reason。
- ProductBrief：oneLiner、targetUsers、scenarios、painPoints、alternatives、aiValue、businessValue。
- MvpScope：mustHave、shouldHave、outOfScope、v2Ideas、minimumLoop、successCriteria。
- TechnicalArchitecture：frontend、backend、database、aiApi、workflow、mockStrategy。
- AcceptanceCriteria：functional、page、data、aiOutput、outOfScope。
- DevelopmentPrompt：id、content、generatedAt。

Mock data：
- 示例 1：AI 求职简历优化工具。
- 示例 2：雅思阅读训练 Web App。
- 示例 3：文旅 AI Agent。
- 每个示例都必须能生成完整结构化输出。

验收标准：
- 用户可以输入想法并完成一次完整生成流程。
- 系统输出必须包含 Product Brief、MVP Scope、Technical Architecture、Acceptance Criteria、Development Prompt。
- Development Prompt 必须可以直接复制。
- 缺少用户输入时，输出中必须出现“默认假设”。
- V1 不做事项必须在 MVP 和 Development Prompt 中都出现。
- 页面间切换不能丢失当前输入和生成结果。

V1 暂时不做：
- 不做团队协作。
- 不做支付订阅。
- 不做真实竞品联网搜索。
- 不做自动写代码。
- 不做部署管理。
- 不做复杂权限系统。
- 不做项目历史数据库。
- 不做文件上传。
```

