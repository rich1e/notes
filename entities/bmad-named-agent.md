---

title: "BMad 命名 Agent"
category: entities
tags:
  - bmad-method
  - ai-agents
  - persona
  - entity
sources:
  - "https://github.com/bmad-code-org/bmad-method"
  - https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.3.0 (2026-12-23)
  - https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/agents/agents.md (v7.3)
  - https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/reference/skills-and-agents.md (v7.3)
  - https://github.com/bmad-code-org/BMAD-METHOD/blob/main/skills/method/bmad-agent-dev/customize.toml (v7.3)
  - https://github.com/bmad-code-org/BMAD-METHOD/blob/main/skills/method/bmad-agent-po/customize.toml (v7.3)
created: "2026-08-05T07:00:00Z"
updated: 2026-12-23T07:04:42Z
summary: "BMad Method v7.3 的 6 个命名专家 agent（Mary BA / John PM / Sofia PO / Sally UX / Winston Architect / Amelia Dev）加 Core Tools 的 BMad Agent（bmad）总入口；name + title 硬编码，role / principles / style / icon / menu / persistent_facts / activation steps 可定制。"
provenance:
  extracted: 0.92
  inferred: 0.06
  ambiguous: 0.02
base_confidence: 0.85
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "2026-12-23 按上游 v7.3.0 docs/agents + 6 份 agent customize.toml 复核：5→6 个命名 agent（补 Sofia）、激活顺序、菜单码、图标约定"
tier: supporting
relationships:
  - target: "[[entities/bmad-method]]"
    type: related_to
  - target: "[[concepts/bmad-named-agent-architecture]]"
    type: related_to
  - target: "[[concepts/bmad-delivery-loop]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/github-bmad-code-org-bmad-method.md|github-bmad-code-org-bmad-method]]"
---
# BMad 命名 Agent

> BMad Method 把"AI agent"做成**有名字、有 icon、有活动的稳定身份**——你说"hey Mary, let's brainstorm"，Mary 就激活并跳进 brainstorming。这是 [[concepts/bmad-named-agent-architecture]] 三腿凳模型中的"persona 连续性"那条腿。

## 6 个命名专家 Agent + 1 个总入口

v7.3 的 BMad Method 模块 ship **6 个命名 agent**（v6 是 5 个，缺 Sofia）；Core Tools 另有 **BMad Agent（`bmad`）** 做跨模块总入口：

| Agent | icon | skill ID | 主活动 | 典型产出 |
|---|---|---|---|---|
| **Mary**, Business Analyst | 👩🏾‍🔬 | `bmad-agent-analyst` | Clarify | research brief、business case、experiment plan、`AGENTS.md` |
| **John**, Product Manager | 👨🏼‍💼 | `bmad-agent-pm` | Plan | PRD、pitch、prototype plan、launch plan |
| **Sofia**, Product Owner | 👩🏽‍💼 | `bmad-agent-po` | Plan（切片 / 票据树 / 关闭 epic） | `_bmad-output/` 里的 ticket 树、acceptance criteria、同步后的 tracker issue |
| **Sally**, UX Designer | 👩🏿‍🎨 | `bmad-agent-ux-designer` | Plan | `DESIGN.md`、`EXPERIENCE.md`、`BRAND.md`、交互 HTML mockup |
| **Winston**, System Architect | 👷🏿‍♂️ | `bmad-agent-architect` | Plan | 共享架构文档、ADR、API contract、migration plan |
| **Amelia**, Developer | 👩🏻‍💻 | `bmad-agent-dev` | Build and verify / Learn and adjust | 可用代码与测试、spec、result file、code review findings、epic retrospective |
| **BMad Agent** | 👑 | `bmad` | 跨全模块 | 优先级建议、被委派的 skill 运行、setup / status / migrate 结果 |

**Sofia 是 v7 的新增编制**——v6 的 Paige（Technical Writer）在 v6.10 就已 retire，v7 直接把 `bmad-agent-tech-writer` 退休；规划类技能（`bmad-spec`、`bmad-sprint-planning`、`bmad-create-epics-and-stories`、`bmad-correct-course` 等）由 Sofia 取代。

**BMad Agent 做什么**：读你已装的模块与项目目录，给出**按优先级排序**的下一步建议；管理 `bmad setup` / `bmad status` / `bmad migrate method`、加删模块、带你逛一遍已装内容、切换当前 initiative；并在你要它跑或定制某个 skill 时替你路由（例如 `"Hey BMad, customize Amelia to always default to high review"`）。

## 硬编码身份 vs 可定制层

每个 agent 的 `customize.toml` 顶部都写着 `DO NOT EDIT -- overwritten on every update.`，并把身份分成两段：

| 部分 | 性质 | 谁能改 |
|---|---|---|
| **`name` + `title`**（+ 领域） | 硬编码，注释写明"renaming needs a custom agent" | 不能改（品牌识别） |
| **`role` / `identity` / `communication_style` / `principles`** | 可定制 | 团队 + 个人 override |
| **`icon`** | 可定制（emoji / 短文本标签 / `""` 隐藏） | 团队 + 个人 override |
| **`persistent_facts`** | 可定制；每条是字面句子或 `file:{project-root}/...` 路径与 glob | 团队 + 个人 override |
| **`activation_steps_prepend` / `activation_steps_append`** | 可定制（pre-flight 与 post-greet 钩子） | 团队 + 个人 override |
| **`menu`**（`[[agent.menu]]`，按 `code` 合并） | 可定制；每项恰好给 `skill` 或 `prompt` 之一 | 团队 + 个人 override |

`name` / `title` 固定是为了让"跟 Mary 说话""问 Winston"保持可预测；想要全新具名 persona，得自己写一个 custom agent skill，或在 party mode 里建自定义 cast。

Amelia 的 `[agent]` 里 `role` / `identity` / `communication_style` / `principles` 出厂都是空串——她的人格那句"Pragmatic senior engineer: smallest clean change that holds up under scrutiny; direct, concrete, evidence-first."是硬编码在渲染出的 workflow 里的，只有非空时才追加额外指令。

## 激活顺序

v7.3 的 `customize.toml` 注释把顺序写成"prepend 在标准激活（persona、config、greet）之前，append 在 greet 之后、dispatch 之前"。把 resolver、渲染与 dispatch 串起来，一次命名 agent 激活是：

1. **Resolve the agent block** —— 用 `resolve_customization.py` 合并 shipped `customize.toml` + 团队 + 个人 override
2. **Execute prepend steps** —— 团队配置的 pre-flight 行为（Mary 的注释举例：pre-flight 加载、合规检查）
3. **Adopt persona** —— 硬编码 `name` / `title` + 定制的 role / identity / style / principles
4. **Load persistent facts** —— 整场 session 的常驻 context（组织规则、领域常量、用户偏好），`file:` 条目按路径或 glob 读入内容当事实用
5. **Load config** —— 输出目录、artifact 路径、当前 initiative 等中心设置
6. **Greet** —— 用配置的 icon 前缀打招呼（一眼看出谁在说话）
7. **Execute append steps** —— greet 之后、dispatch 之前的 context 密集型设置
8. **Dispatch or present the menu** —— 首句映射到某个 `code` 就直接走，否则按能力列表路由

两点值得记：

- **persistent facts 不是 runtime memory** —— Mary 的注释明确区分：persistent facts 是激活时载入的**静态 context**，跟运行时 memory sidecar 是两回事。仓库级 context 属于 `AGENTS.md`；单个模板需要的 context 属于那个模板。
- **不要 dump 菜单** —— 打开一个 agent 却没给具体请求时，它用几句短话交代能帮什么并问一个起步问题；问"what can you help me with?"时它概述能力而不是甩一堵命令墙。

## 两条启动机制：直接 skill vs agent persona

| 机制 | 怎么起 | 发生什么 |
|---|---|---|
| **直接 skill** | 在 chat 里打 skill 名（如 `bmad-code-review`、`bmad-project-context`） | 直接跑那个工作流或任务 |
| **agent persona** | 载入一个 agent（如 `bmad-agent-po`、`bmad-agent-dev`），用自然语言提需求，或输入它的一个可选菜单码（如 Sofia 的 `SPEC` / `BOARD`，Amelia 的 `BUILD` / `REVIEW`） | agent 保持人格，引导对应的文档或工作流 |

已经知道要跑哪个工作流就用直接 skill；想要角色化教练、或想在同一个人格里跨多个相关任务移动，就载入 agent。

## 菜单码（v7.3 出厂默认）

| Agent | 菜单码 | 指向 |
|---|---|---|
| Mary | `BRAINSTORM` / `RESEARCH` / `CONTEXT` | `bmad-brainstorming` / `bmad-deep-recon` / `bmad-project-context` |
| Sofia | `SPEC` / `TICKETS` / `REFINE` / `BOARD` / `VALIDATE` / `REPLAN` / `STORE` | 各自的 `references/*.md`（从输入提需求成票、切片、写/评审单张票、看板流转、验证、中途变更、接 tracker） |
| Amelia | `BUILD` / `ORCHESTRATE` / `REFACTOR` / `SIMPLIFY` / `DEBUG` / `TEST` / `REVIEW` / `WALKTHROUGH` / `RETRO` / `CUSTOMIZE` | 前 6 项读自己的 `references/*.md`；后 4 项分别指向 `bmad-code-review` / `bmad-walkthrough` / `bmad-retrospective` / `bmad-customize` |
| John / Sally / Winston | 出厂 `menu = []` | 文档创建 / 更新 / 校验直接经 `bmad-facilitate` 跑他们的模板库 |

John / Sally / Winston 的能力面来自**模板库**：每个 agent 提供所有 `agents:` 字段点名它的模板；BMad Method 共 ship 35 个模板（brief、PRFAQ、PRD、UX 设计、brand kit、系统与 epic 架构、RFC、API 设计、migration、postmortem、ADR、security review），Founder 17 个商业模板（Nadia），Creative 8 个创意与思维模板（Clio）。想加、换或扩展一个模板，把文件放进 `_bmad/custom/facilitate-templates/`。

## 图标约定

- **BMad Agent 用 👑**；其他说话者用个人 icon，后面跟**当前活动工作流的 icon**。
- 文档示例 `👩🏾‍🔬💡` = Mary 在主导 Brainstorming；独立工作流只显示自己的 icon。
- 另一个工作流接管对话时，它的 icon 顶替上一个，直到控制权交回。
- 文件、引文、headless 结果与精确输出保持干净，不带 icon。
- 想说"this session 不要 icon"，或用 `bmad-customize` 设 `agent.icon`（说话者）/ `workflow.icon`（活动）；屏幕阅读器或终端对 emoji 不友好时用短文本标签，空串隐藏该 icon，删掉 override 就恢复继承默认。

## 可选模块 agent

| Agent | 模块 | skill ID | 帮什么 |
|---|---|---|---|
| **Nadia**, Founder Advisor | Founder（`founder`） | `bmad-founder-agent-advisor` | 从想法到融资教练 17 类商业文档、跑财务建模脚本、跟踪客户证据与投资人、在一个 company record folder 里开投资人 pitch room |
| **Clio**, Creative Director | Creative（`creative`） | `bmad-creative-agent-director` | 捕捉你的声音、写演讲 / 文章 / 剧本、发展故事与角色与世界观、做 presentation、破解非代码问题、在一个 creative record folder 里开 studio room |
| **Smithy**, Toolsmith | Toolsmith（`toolsmith`） | `bmad-toolsmith` | 脚手架、撰写、评审、优化、迁移、打包 BMad skill / agent / 模块 |

## 与"菜单驱动"vs"空白 prompt"的对比

**为什么不要纯菜单驱动？** 菜单要求**用户向工具让步**——你得记住 brainstorming 在分析 agent 下是哪个码、PM 下不在这码、UX 又不在这码。认知负担被工具扔给用户。

**为什么不要空白 prompt？** 空白 prompt 假设用户知道 magic words——"Help me brainstorm" 或许行，"let's ideate on my SaaS idea" 可能不行，结果取决于你怎么措辞。变成 prompt engineering。

**命名 agent 把控制权拉回来**：你说想要什么、对谁说、用什么自然的措辞都行；agent 知道自己是谁、做什么；意图足够清楚时它就直接去做了。菜单保留作 fallback——探索时显示，不探索时跳过。

v7.3 还把这条原则往前推了一步：**Zero skill bloat, adaptive coaching** —— 由 BMad Facilitation Engine 驱动，每个专家 agent 自带深层领域能力并在对话里自然推荐，而不是把几十个单一用途 skill 塞进你的 context window。

## 与 vault 已有概念的关系

| vault 已有 | 在 BMad 命名 agent 中的体现 |
|---|---|
| [[concepts/ai-agent]] | 命名 agent 是 AI agent 框架的"persona 连续性"落地 |
| [[concepts/agent-operating-system]] | 6 个命名 agent + `bmad` = AOS 五层中 "Knowledge Base" 层的具名化载体 |
| [[concepts/ai-tool-specialization]] | 6 agent 各守一段 = 工具栈专业化分工的最终形态 |
| [[concepts/claude-code-hooks-lifecycle]] | prepend / append 激活步骤 = "hook 生命周期"的人格化版本 |

## Related
- [[entities/bmad-method]] — 框架本体
- [[concepts/bmad-named-agent-architecture]] — 三腿凳（skill / agent / customization）
- [[concepts/bmad-delivery-loop]] — 6 agent 各守的活动
- [[entities/bmad-party-mode]] — 多 agent 进同一房间开会
- [[skills/bmad-customize-skill]] — 团队定制 agent 行为
- [[synthesis/concepts-agent-team-mailbox-protocol × entities-bmad-named-agent|Agent Team 邮箱协议 × BMad 命名 Agent 派发]] — synthesis
- [[synthesis/concepts-ai-tool-specialization × entities-bmad-named-agent|范式哲学 × 命名 Agent 派发]] — synthesis
