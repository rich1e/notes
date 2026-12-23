---
title: "BMad 交付闭环（Clarify → Plan → Build and verify → Learn and adjust）"
category: concepts
tags:
  - bmad-method
  - workflow
  - agile
  - concept
summary: "BMad Method v7.3 的 4 个活动：Clarify 澄清 → Plan 计划 → Build and verify 构建验证 → Learn and adjust 学习调整。活动不是序列，任何规模的工作都走同一套活动，只在深度上不同；ticket 是每一层的 spec。"
sources:
  - "https://github.com/bmad-code-org/bmad-method"
  - https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.3.0 (2026-12-23)
  - https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/start/how-bmad-works.md (v7.3)
  - https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/learn/learn-and-adjust.md (v7.3)
  - https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/reference/skills-and-agents.md (v7.3)
  - https://github.com/bmad-code-org/BMAD-METHOD/blob/main/README.md (v7.3)
created: "2026-08-05T07:00:00Z"
updated: 2026-12-23T07:04:42Z
provenance:
  extracted: 0.92
  inferred: 0.06
  ambiguous: 0.02
base_confidence: 0.85
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "2026-12-23 按上游 v7.3.0 docs（how-bmad-works / learn-and-adjust / skills-and-agents）与 README 复核并改写：4 活动改名、6 命名 agent、ticket 层级、skills 目录结构"
tier: supporting
relationships:
  - target: "[[concepts/bmad-build-workflow]]"
    type: related_to
  - target: "[[entities/bmad-method]]"
    type: related_to
  - target: "[[entities/bmad-named-agent]]"
    type: related_to
  - target: [[concepts-agent-operating-system × concepts-deterministic-agent-memory]]
    type: related_to
snapshots:
  - "[[_raw/_archived/github-bmad-code-org-bmad-method.md|github-bmad-code-org-bmad-method]]"
---

# BMad 交付闭环（Clarify → Plan → Build and verify → Learn and adjust）

> v7.3 把交付拆成 4 个活动：**Clarify 澄清 → Plan 计划 → Build and verify 构建验证 → Learn and adjust 学习调整**。上游原话是"活动不是序列"——小 fix 从 Build and verify 起，模糊想法从 Clarify 起，飞行中的变更从 Learn and adjust 起。

## 4 个活动

| 活动 | 回答什么问题 | 结束于 | 主要 skill / agent |
|---|---|---|---|
| **Clarify** 澄清 | 为什么做，值不值得做 | 一份清晰 intent：该为真什么、什么不能变、什么超出范围 | Mary（`bmad-agent-analyst`）写 brief / business case / PRFAQ；`bmad-brainstorming`、`bmad-deep-recon`，另有 `bmad-distill`、`bmad-forge-idea` |
| **Plan** 计划 | 到底做什么、怎么做、按什么顺序 | ticket 里的需求、共享 UX / 技术决策、可构建的 story | John（`bmad-agent-pm`）、Sofia（`bmad-agent-po`）、Sally（`bmad-agent-ux-designer`）、Winston（`bmad-agent-architect`） |
| **Build and verify** 构建验证 | 是否按预期工作 | 已 review、已测试、已提交，且**被人标记 done** 的代码 | Amelia（`bmad-agent-dev`）、`bmad-code-review`、`bmad-walkthrough` |
| **Learn and adjust** 学习调整 | 该改什么 | 每个完成的 epic 带 verdict 并关闭；飞行中的变更被路由回计划 | Amelia 跑 `bmad-retrospective`，再由 Sofia（`bmad-agent-po`）验证并关闭或重排 |

活动**不是序列**：可以在任何层级回到任一活动并重复，多数工作根本用不到全部 skill。

## 两条 lane 与"从哪儿进"

v7.3 README 的总览图把同一套活动画成两条 lane：

- **Fast Lane** —— 小改动直接给 Amelia 做 Build and verify。
- **Full Depth** —— Mary 澄清 → John / Sally / Winston 计划与设计 → Sofia 切片 → Amelia 构建验证。

README 的核心承诺（v7.3 措辞）：

> "Small changes go straight to `bmad-agent-dev` in one step; larger initiatives scale into shared specs, UX, architecture, and tickets when the work needs them."

| 你手上有什么 | 从哪儿进 |
|---|---|
| 明显低风险编辑（typo / 改标签 / 格式化） | 不用任何 BMad skill，直接问 coding agent |
| 一个清晰自洽的改动或小新应用 | 直接 Build and verify（`bmad-agent-dev`） |
| 清晰想法但有多块相连、还没计划 | Sofia 定规模并写 initiative / epic |
| 已经在对话里拍板的决定 | 直接从对话构建 |
| 已验证的 prototype | 把 prototype 转成产品 |
| 需要多人先达成一致的功能 | 按团队流程 Plan |
| 跨多个相关 initiative 的大项目 | 在组织内 Plan（program 容器） |
| 能跑但没有书面决策的老代码 | 走"改既有 codebase"路线 |
| 原始笔记 / 模糊想法 / 怀疑值不值得做 | Clarify |
| 已写好的 initiative | 问 Sofia "what's next?" |
| story 都建完的 epic，或飞行中的变更 | Learn and adjust |

## 命名 Agent × 活动映射

v7.3 的 BMad Method 模块有 **6 个命名专家 agent**，外加 Core Tools 里的 **BMad Agent（`bmad`）** 做总入口：

| Agent | skill ID | 主活动 |
|---|---|---|
| 📊 **Mary**, Business Analyst | `bmad-agent-analyst` | Clarify |
| 📋 **John**, Product Manager | `bmad-agent-pm` | Plan |
| 🗂️ **Sofia**, Product Owner | `bmad-agent-po` | Plan（切片 / 票据树 / 关闭 epic） |
| 🎨 **Sally**, UX Designer | `bmad-agent-ux-designer` | Plan |
| 🏗️ **Winston**, System Architect | `bmad-agent-architect` | Plan |
| 💻 **Amelia**, Developer | `bmad-agent-dev` | Build and verify / Learn and adjust |
| 👑 **BMad Agent** | `bmad` | 跨全模块的总顾问：下一步建议、setup / 更新 / 模块 / initiative 切换 |

v6 的 5 个命名 agent 少了 Sofia；v7 把 PO 独立出来，是因为 ticket 树成了每一层的 spec。

## ticket 是每一层的 spec

日常跟踪的工作住在一棵 ticket 树里，默认落在 `_bmad-output/`：

| 层级 | 是什么 | 装什么 |
|---|---|---|
| **Program**（可选） | 共享 portfolio 成果或跨领域规则的若干 initiative | 按构建顺序排的子 initiative |
| **Initiative** | 朝一个成果的若干 capability（新产品 / 功能集） | 按构建顺序排的 epic（小 initiative 可直接放 story） |
| **Epic** | 一个能单独看到效果的内聚 capability（也可独立在顶层） | 按构建顺序排的 story |
| **Story** | 一件人能端到端验证的完整 capability；也可以是 spike（研究任务）或 bug | 不装子项；状态与验证证据记在本地 result file |

- 每个 initiative / epic 文件是**该层唯一真源**：编号需求、约束、done 的定义、超出范围、以及 coding session 需要的共享 UX / 技术文档链接。
- 每个在 ticket 上工作的 skill **先读 ticket 并信任它**，后续 session 不必重读原始 transcript。
- **Epic inception** —— 真正开始建某个 epic 前的那一次 just-in-time 计划：Sofia 展开该 epic 的 outline，按需提供 epic 级 PRD / UX / 技术设计，写出已批准的 story，而**后面的 epic 保持薄**。
- story 标 `hitl`（human-in-the-loop）表示有一部分工作由人在代码外完成；`after` 箭头表示谁必须先建。
- **构建永远停在 `built`**——只有你（或你明确指派的脚本 / agent session）能把 story 标成 done。组织内流程有 5 道正式 sign-off。

## 规模与赌注

**范围与耦合**决定要拆多少 story / epic；**赌注**（hobby 项目到受监管 / 合同软件）决定前期要多少计划与签核。大的 hobby 项目可以计划很轻，而受监管系统里的小改动可能需要正式 review。高风险、需求不清、共享技术契约、多方干系人，都会把工作拉进 Plan，即使代码改动看起来很小。

| 单位 | 尺寸 | 过大 / 过小的判据 |
|---|---|---|
| Build session | 一个聚焦目标（改动约 500 行、不含测试、落在少数几个文件里），在**新 chat** 里开 | 每次 build session 只做一个目标；独立目标拆成独立 ticket 或 session |
| Story | 一件能端到端验证的完整 capability；一个 epic 通常装 1 到几个 story | Sofia 会合并无法单独验证的切片；setup 与部署属于需要它的那条 story，不单独成 story；内部编码步骤不进 ticket |
| Epic | 一个能单独看到效果的内聚 capability | epic 描述里用"and"粘两个独立 capability 就拆成两个；单 story 的 epic 在大 initiative 里是正常的 |
| Initiative | 朝一个成果的若干 epic | 跨多个有界 initiative 的工作用 program 容器装子 initiative，**不要 epic 套 epic** |

**每个规模都一样构建**：一条 story 一次 build（或用 `ORCHESTRATE` 在一个 epic 的多条 story 上协调全新的 depth-1 worker），跨多少个 coding session 都行。Epic 按"用户可见 capability 与部署边界"切，不按"谁来建"切。更大的工作是在每次 build 外面加共享 context 并**重复这个环**，而不是换一套交付流程。

story 实际比预期大时，`bmad-agent-dev` 保持它是一条 ticket，用同一份 story spec 与 result file 跨 session 完成。

## 随时可用的命令

这些可以在当前 chat 里用，包括在另一个 skill 中途：

| 你想要 | 试什么 |
|---|---|
| 看看答案漏了什么 | 说 `AE`——AE 演一小段场景并提出改进 |
| 不要对话只要修订版 | `AE direct` |
| 用几种方式挑战同一个答案 | `AE 3`——试三种方法并给一个推荐 |
| 跟 agent 一起权衡取舍 | `Party Mode, should we ship this week or wait for the import fix?` |
| 知道下一步跑什么 | `bmad, what's next?` |
| 让 agent 遵守仓库约定 | `bmad-project-context` |
| 让某个 skill 为团队表现不同 | `bmad-customize` |
| BMad 没覆盖的工作流 | Toolsmith 模块里的 Smithy |

## Learn and adjust 不是终点

它**回环到 Plan**，并且是"单条 story 的 review 查不到"的那道检查：

- **关闭 epic**：确认该 epic 的 story / bug / spike 都已结束（停在 `built` 的 story 对 retrospective 来说已算结束），然后在新 chat 跑 `bmad-retrospective`，再让 Sofia 关闭 epic。Sofia 会对该 epic 的需求与完成标准跑一次 closure check 并等你确认；如果你想跳过 retrospective 直接关，她会先提议跑一次。想在合并前逐块看 diff，可以对 epic 的 PR 或 commit 跑 `bmad-walkthrough`。
- **retrospective 的输入与产出**：它挖真实 session log、result file、spec、遗留 build plan、`## Review` / `## Code Review` 块、`Ruling:` 行、`NOT VERIFIED` 的 AC 证据行、`deferred-work.md`、blocker 与 VCS 历史，提出**需你批准**的环境改进（自动化检查、`REVIEW.md`、`CONTRIBUTING.md`、`TESTING.md`、`GLOSSARY.md`、剪掉过期规则、更瘦的 `AGENTS.md`、导航与工具），并在 epic 目录里写一份紧凑的 `epic-<slug>-retrospective.md`，带 verdict（`accepted` / `accepted-with-open-items` / `rejected`），**不改 ticket 状态**。
- **关闭父级**：所有子 epic 完成**不会**自动关闭父 initiative / program；Sofia 会对父级整体成果跑 closure check 并问你。
- **飞行中的变更**：告诉 Sofia "this changed, what now"。她读受影响的 spec、它的历史、它的 story、关联的 PRD / UX / 架构文件与已完成的工作，说明变的是底层需求还是只是交付方式，点名要暂停的 build 与已失效的文档，并给出选项：调整剩余 story、加一条 follow-up story、回滚已建代码、或砍范围——**由你拍板**。
- **变更纪律**：需求就地更新但**需求 ID 保持稳定**；已完成的 story **永不被静默重写**（留作历史记录，由新 story 承载变更）；不再属于范围的工作标 dropped 并记原因，依赖它的 story 随之解封；每次调整都作为**带日期的决定**记进被触及的 ticket。
- **上游文档先改**：变更使 PRD / UX 设计 / 共享架构失效时，Sofia 停下来列出需要的新 chat，顺序是 John（`bmad-agent-pm`）→ Sally（`bmad-agent-ux-designer`）→ Winston（`bmad-agent-architect`），给每人一页 brief，等他们的更新落地再完成重排；**她从不自己改他们的文件**。

## v7 的 skills 目录结构

v6 的 phase 编号文件夹（`1-analysis` / `2-planning` / `3-solutioning` / `4-implementation`）与 v6.10 的两条 lane（`skills/agents` / `skills/plan` / `skills/ship`）在 v7 都已不存在。v7.3 的源码树按**模块**分：

```
skills/core-tools/   # 11 个 skill：bmad、bmad-advanced-elicitation、bmad-review、
                     # bmad-customize、bmad-brainstorming、bmad-deep-recon、
                     # bmad-forge-idea、bmad-facilitate、bmad-party-mode、
                     # bmad-shard-pro、bmad-distill
skills/method/       # 6 个命名 agent + bmad-project-context、bmad-code-review、
                     # bmad-walkthrough、bmad-retrospective
                     # + 两个 deprecated 别名 bmad-build / bmad-build-auto
skills/toolsmith/    # bmad-toolsmith、bmad-eval
skills/founder/      # bmad-founder-agent-advisor
skills/creative/     # bmad-creative-agent-director
```

每个 skill 一个目录，里面是 `SKILL.md`；**目录名就是 skill id**。装到哪取决于 coding 工具：Claude Code 用 `.claude/skills/`，Cursor / Windsurf / Codex / Auggie / Amp 等用 `.agents/skills/`，Cline 用 `.cline/skills/`，IBM Bob 用 `.bob/skills/`，Antigravity 用 `.agent/skills/`，AdaL 用 `.adal/skills/`。安装用 `npx skills add`，配置用 `bmad setup`。

已退役 / 改名的旧名（`bmad-create-prd`、`bmad-edit-prd`、`bmad-prd`、`bmad-product-brief`、`bmad-ux`、`bmad-architecture`、`bmad-market-research`、`bmad-document-project`、`bmad-generate-project-context`、`bmad-checkpoint-preview` 等）由 `bmad setup` 提议删除，并为改名的 skill 迁移 customization 文件。

## 与 vault 已有概念的关系

| vault 已有 | 在 BMad 闭环中的体现 |
|---|---|
| [[concepts/ai-agent]] | 每个活动由 AI agent 主推；`bmad` 是跨模块的总入口 |
| [[concepts/agent-operating-system]] | 4 活动对应"事件驱动更新"；ticket 树 + result file 是跨会话 context 载体 |
| [[concepts/deterministic-agent-memory]] | v6 的 `sprint_planning.py` 把 epic 解析 / status 合并做成 deterministic 步骤；v7 该技能已由 Sofia 取代 |
| [[concepts/ai-tool-specialization]] | 6 个命名 agent 各守一段 = 工具栈专业化分工 |

## Related

- [[entities/bmad-method]] — 框架本体
- [[synthesis/concepts-bmad-delivery-loop × entities-bmad-party-mode|4 活动时序主轴 × Party 决策并发]] — synthesis
- [[concepts/bmad-build-workflow]] — Build and verify 详解
- [[entities/bmad-named-agent]] — 各活动的主人
- [[concepts/bmad-advanced-elicitation]] — 随时可用的结构化二次审视
- [[concepts/bmad-preventing-agent-conflicts]] — 多 agent 实施时的架构护栏
- [[synthesis/concepts-bmad-delivery-loop × concepts-agent-operating-system]] — synthesis：BMad 4 活动节奏 vs AOS 5 层跨会话 memory 架构
- [[synthesis/ai-tool-specialization × bmad-delivery-loop × claude-code-three-modes|专业化的三个轴：领域 × 阶段 × 会话拓扑]] — synthesis：阶段轴在三条拆分轴中的位置
