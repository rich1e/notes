---
title: "BMad Build 工作流（bmad-agent-dev：最少人工、最大安全）"
category: concepts
tags:
  - bmad-method
  - build
  - workflow
  - concept
summary: "v7.3 的 canonical 实施工作流是 bmad-agent-dev（Amelia）：新 chat 起手 → recon 与 spec readiness（不做前置代码计划）→ 缺 spec 时起草 quick spec → 垂直切片实施加行为测试 → 按档 review（none / low / medium 默认 / high）→ 写 <slug>-result.md 并本地提交。bmad-build 与 bmad-build-auto 已降级为兼容别名。"
sources:
  - "https://github.com/bmad-code-org/bmad-method"
  - https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.3.0 (2026-12-23)
  - https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/build/build-a-change.md (v7.3)
  - https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/agents/amelia-dev.md (v7.3)
  - https://github.com/bmad-code-org/BMAD-METHOD/blob/main/skills/method/bmad-agent-dev/customize.toml (v7.3)
  - https://github.com/bmad-code-org/BMAD-METHOD/blob/main/skills/method/bmad-build/SKILL.md (v7.3)
created: "2026-08-05T07:00:00Z"
updated: 2026-12-23T07:04:42Z
provenance:
  extracted: 0.92
  inferred: 0.06
  ambiguous: 0.02
base_confidence: 0.85
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "2026-12-23 按上游 v7.3.0 docs/build/build-a-change.md + amelia-dev.md + bmad-agent-dev customize.toml 复核：canonical 技能换成 bmad-agent-dev、6 步流程、review 四档、result file 契约、ORCHESTRATE 与 auto"
tier: supporting
relationships:
  - target: "[[entities/bmad-method]]"
    type: related_to
  - target: "[[concepts/bmad-delivery-loop]]"
    type: related_to
  - target: "[[concepts/bmad-preventing-agent-conflicts]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/github-bmad-code-org-bmad-method.md|github-bmad-code-org-bmad-method]]"
---

# BMad Build 工作流（bmad-agent-dev：最少人工、最大安全）

> v7.3 的 **canonical 实施工作流是 `bmad-agent-dev`（Amelia）**——接任何东西（自由 intent / issue 链接 / 完全 planned story），用**最少人在环回合 + 最大安全**出代码改动。

## 入口：`bmad-build` 已 deprecated

`bmad-build` 与 `bmad-build-auto` 仍装着，但**只是兼容别名**：为既有的按名脚本或遗留 `bmad-loop` harness 保留，两者都会打一行 notice 指向 `bmad-agent-dev`；它们的 `description` 明确写着"Do not auto-select or trigger; use only when explicitly invoked by name"。新 session 一律用 `bmad-agent-dev`——所有 dev 能力（`BUILD` / `ORCHESTRATE` / `SIMPLIFY` / `REFACTOR` / `DEBUG` / `TEST` / `REVIEW` / `WALKTHROUGH` / `RETRO` / `CUSTOMIZE`）都住在那里。

两个别名还保留 v6 的参数词汇：`--set workflow.route=oneshot|full` 与 `--set workflow.review=none|quick|thorough`——跟 `bmad-agent-dev` 的 `low` / `medium` / `high` 不是同一套。

**规模判定**：清晰 fix、已 refined 的 story、单个有界功能 → 直接给 `bmad-agent-dev`。跨多个 capability、多屏 UX 未定、或有重大架构决策 → 她在 recon 阶段就会标出来，并给你一个**新 chat** 里的合适专家（Sofia / Sally / Mary / John / Winston），或者让你直接跟她划一个有界切片。**你自己就能 review 的小编辑（改个 typo）不用任何 skill**，直接问 coding agent。

## 每次运行可用的开关

用自然语言或显式选项都能拧：

| 开关 | 取值 |
|---|---|
| `auto` / `unattended`（或 `interactive=false`） | 无人值守 |
| `orchestrate`（或 `orchestrator=true\|false`） | 父编排器 / 本 session 直接 build |
| `review=` | `none` / `low` / `medium` / `high`，或任何自定义 `review_levels` code |
| `review_model=<target>` | subagent review 档的 reviewer 模型或派发目标 |
| `commit=` | `local`（本地提交不推）/ `none`（留未提交） |

## 6 步跑一次 build

### 1. 开一个新 chat

在 coding 工具里开**新 chat**。复用别的任务留下的长对话会把无关 context 混进来，同时拖垮 spec 起草与 code review。每条 story 一个新 chat。

### 2. 给输入

描述你要什么、贴 issue 链接、指向 `spec-*.md` 或 user intent 文件、给 ticket 引用（`2.3`），或恢复既有的 result / plan 文件。

```text
/bmad-agent-dev Fix the login validation bug that allows empty passwords.
/bmad-agent-dev Fix https://github.com/org/repo/issues/42.
/bmad-agent-dev build 2.3
/bmad-agent-dev auto ticket 2.3 review=high
/bmad-agent-dev orchestrate epic-checkout review=high
```

### 3. Recon 与 spec readiness（不做前置代码计划）

她先读：被点名的 ticket（`tickets.py find <ref>`）、story、`spec-*.md`、既有 `*-result.md` / `*-plan.md`、intent 文件、linked `context:` / `references:` / `companions:` / `sources:`，加上 `TESTING.md` 与相关仓库指南（`ARCHITECTURE.md`、`DESIGN.md`、`GLOSSARY.md`、`docs/adr/`）。输入没带 `context:` / `references:` 链接时，她扫 `{initiative_folder}`（以及 `tickets/` 下的外层 epic 目录）找匹配的 `<folder>/<folder>.md` 主文档，比如 `research-*/` 报告。她先查 `status: done`、追调用方与契约，然后把**spec readiness** 与 **review rigor** 分开判断：

| 输入状态 | 她怎么做 | 写什么文件 |
|---|---|---|
| ticket / story / `spec-*.md` / user intent 文件 | **不做前置代码计划**直接 build；只有代码与 spec 矛盾、或关键需求还开着时才暂停 | 完成时一份紧凑 `<slug>-result.md`（spec / ticket 保持不可变） |
| 纯 prompt，没 ticket 也没 spec（交互式） | 载入 `references/spec.md`：更合适就提议某个专家 skill；已经清楚就跳过 Q&A（还有开放项就问精简的默认值）；写 `spec-<slug>.md` 并等你放行 | `spec-<slug>.md`（输入）+ `spec-<slug>-result.md`（build 后的输出） |
| 清晰无歧义的 prompt（auto） | 不暂停直接实施 | 本地 commit + 摘要（歧义则 `status: blocked`） |

auto 模式下，没 ticket 也没 spec 的无根据 / 歧义 prompt 会干净地 halt，带 `status: blocked` 与 `blocked_reason`。

### 4. 起草 quick spec（仅交互式）

`references/spec.md` 跑起来时，**在你明确说 build 之前她不碰源码与测试文件**：

1. **范围检查与 bug 复现** —— recon 显示需要更深的发现、多 story 切片、UX / 设计、架构或压力测试时，她直说，并让你在"新 chat 找合适专家"与"跟她划一个切片"之间选。给 bug 起草 spec 时，她先确认缺陷怎么表现，并在**最接近真实路径的地方对 `HEAD` 验复现**（期望行为已成立就带着观察到的证据停下；本地复现不了就问你要不要补细节、从间接证据写 spec、还是停）。
2. **基于代码的澄清** —— 没有实质决策悬着就直接写简短 spec；否则只问那些**不被阻塞的前沿决策**，用带代码依据默认值的短编号列表，探相关的边界 / 失败类，并标出与既有 ADR 或可复用 helper 的冲突。
3. **Spec 与 Ready 分叉** —— 决策清空后写一份简洁 `spec-<slug>.md`（`references:` frontmatter 引被拉进来的 recon 文档；`## Intent & Invariants` 含 `Out of scope`；`## Requirements`；`## Verification` 点名公开测试缝与 live runtime 检查——**不要文件级代码作文**），然后给三个显式选择：
   - 继续精修 spec 里的任何部分；
   - **fresh-session handoff**（长讨论后推荐）：打印一条可直接复制的 `/bmad-agent-dev <spec-path>`（续编排 build 时加 `orchestrate`），**不改代码**就停；
   - 现在就在本 session build。

### 5. 实施、验证、review

改之前她查 `git status` 与当前分支（交互式下在 `main` / `master` 上改文件前先问；auto 模式没有显式同意就 halt `blocked`），并把完整 `HEAD` SHA 记成 `baseline_revision`（有 ticket 时调 `tickets.py mark <ref> in-progress --baseline <sha>`；ticket 文件、`spec-*.md` 与用户给的 intent 文件保持**不可变**）。报 bug 时她先确认缺陷表现并在真实症状缝上验复现，再动生产代码。她按**垂直切片**建，迭代时跑 scoped 检查，复用既有缝而不去重构无关的遗留债，把小的本地判断记成 `Ruling: <decision> - <why> - <cost if wrong>`，并对真实代码写独立行为测试且不削弱既有测试。

每一次 `BUILD` / `ORCHESTRATE` / `DEBUG` / `REFACTOR` 都会跑仓库检查 + 一遍 review + 已验证修复：

- **确定性仓库检查与 live runtime 证据** —— 跑配置的 `verify_commands`（设了就替换自动发现）或最后一次编辑后**全新**跑一遍相关验证套件；只要用户可见或跨层行为变了，就加真实运行的边界检查（本地 app / UI / API / CLI，用 seeded 或 demo 数据）；跑不了的检查记成 `NOT VERIFIED`。
- **标准、`review_model` 与 `PLAUSIBLE` 风险** —— 非冷启动 reviewer 会读 `AGENTS.md`、`REVIEW.md`、`CODE_REVIEW_GUIDELINES.md`、`CODING_STANDARDS.md`、`CONTRIBUTING.md`、`.github/copilot-instructions.md`、`GLOSSARY.md`、`docs/adr/`，并且**按 `baseline_revision` 读被改动的规则文件**，让 diff 无法削弱规则；对只能靠运行时确认的 invariant 报 `Cannot verify from diff`；`high` 档上把未解决的实质 `PLAUSIBLE` 风险写进 `## Review`（auto 写进 `unverified_risks`），但只要检查与 `CONFIRMED` 缺陷都干净就**不阻塞**。确认在范围内的 finding 一遍修完，再全新全量验证。
- **未解决的失败** —— 修完之后验证仍在未解决的根因上失败，她就停下并报告（非交互式下记 `status: blocked`，`tickets.py mark <ref> blocked --blocked "<reason>"`）。

### 6. result file、提交、自查

只要是对着 ticket / `spec-*.md` / user intent 文件构建，她就写一份紧凑 `<slug>-result.md`（放在 `{initiative_folder}/` 里 ticket 或 spec 旁边；仓库文档在输出目录外或输入是远程的，也放 `{initiative_folder}/` 下；恢复既有 `*-plan.md` 时就地干净更新那份文件）：

- **frontmatter**：`title`、`ticket`、可选 `source`（无 ticket 时）、`status: built`（或 `blocked` 带 `blocked_reason`）、`interactive`、`review`、可选 `review_model`（用了 subagent reviewer 目标时）、`baseline_revision`
- **`## Verification & AC Proof`**：表格 `| ID | Implementation (file:line) | Executed Test / Command | Observed Result |`，逐条**原样**引用被追踪的 ID 并附编辑后证据（慢的 / 外部的套件没跑就标 `NOT VERIFIED`）
- **`## Review`**：实际执行的 review 档、reviewer 目标（及回退）、verdict、`high` 档上未解决的实质 `PLAUSIBLE` 风险、被拒的 finding 及一行理由（`review != "none"` 时）

她把已验证的 ticket 标 `built`，并按 `workflow.commit` 做本地提交。交互式回复会列出改动文件与 diff 统计；干净的无人值守回复先链到 result 并总结验证，再给 **5 键 JSON 摘要**。两种模式都会 surface 决策、风险、被拒 finding 与 follow-ups。

## review 四档

`workflow.review` 默认 `medium`；所有 active 的 `[[workflow.review_levels]]` 每次运行或 session 中途都可选：

| 档 | 跑什么 | 适合 |
|---|---|---|
| `none` | 跳过内置 review（只跑仓库检查） | 一次性 spike，或外部 review 环 |
| `low` | 对改动、直接依赖与任何暴露行为跑两遍；`ORCHESTRATE` 下她内联 review 或委派给一个 reviewer | 小改动 |
| `medium`（默认） | 一个全新 reviewer **先读代码再读 intent**；改动大时按区域切分并显式跨边界检查 | 日常 story、功能与修复 |
| `high` | 4 个聚焦 reviewer、给未覆盖风险配专家、已验证修复，并对最终 diff 做一次全新检查 | 高风险改动或 pre-merge 检查 |

她检查每一遍覆盖了哪些文件与调用方（`high` 含最终 sweep），缺失的独立工作**重试一次**；独立 review 仍不完整时，交互式暂停、无人值守记 `blocked`。多条目 `high` 下每个条目与整合结果都吃满 review；想省重复工作，就显式要求**每条目 medium、整合时 high**。

档位按 `code` 定制（或加 `xhigh` 之类新档），也可设 `workflow.review_model`（某档自己的 `model` 会覆盖它）。`high`（或 `ORCHESTRATE` 配 `high`）配一个更快的模型，能在砍成本与墙钟时间的同时保住 4 角度 + gap sweep 的召回。

想要独立检查，把 result file、branch 或 PR 交给 `bmad-code-review`——它有自己的深度与修复设置。

## ORCHESTRATE：把父 context 保持小

传 `orchestrate`（或设 `orchestrator = true`），交互式或 `auto` 都行，用于大 story、多 story 序列或 epic，让她当 conductor：

- 把探索、实施与修复委派给**全新的 depth-1 worker**（`interactive=false`、`orchestrator=false`、`review=none`）；
- `commit=local` 时在**隔离的 git worktree** 里并发跑独立 DAG frontier 条目，并配一个 **merger subagent**；紧耦合条目在集成分支上顺序跑；`commit=none` 或 `NO_VCS` 时顺序跑或 soft-reset 已合并的 worktree；
- 多条目下 `low` / `medium` 对集成分支跑一次；`high` 跑每条目 pre-merge gate 加最终整分支 review；
- 在 `<stem>-result.md`（或 `epic-<slug>-result.md`）里跟踪实时进度，做到**压缩安全的续跑**，收尾时写汇总的 AC proof——这份文件留给 `bmad-retrospective` 用。

## auto 模式

给规格良好的 story、prototype 或后台编排器，传 `auto`（或 `unattended` / `interactive=false`）：

- 跳过交互式问候与暂停；强制 `main` / `master` 分支护栏与缺陷复现 gate（不满足就 halt `status: blocked`）；
- 把小的本地判断记成 `Ruling:` 条目；
- 尊重 `Halt after planning.` 与 `plan_checkpoint` / `done_checkpoint`；
- 报告任何单独验证出来的问题，`deferred-work.md` **只在被要求时**才写；
- 跑一遍 review + 已验证修复；
- 干净地停在 `ready-for-dev`（planning checkpoint 上）、`built`、或 `blocked`，并给 5 键 JSON 摘要。

## 关键洞察：control 被 relocate，不是被取消

Build 不消除人在 control——它把 control 挪到少数高价值时刻：

1. **Spec 批准** —— Spec 与 Ready 分叉：确认这份冻结的理解就是要建的东西（长讨论后推荐走 fresh-session handoff）。
2. **最终 review** —— 主要 checkpoint，人决定结果是否可接受。
3. **`built` → `done`** —— 构建永远停在 `built`；只有你（或你明确指派的脚本 / agent session）能把 story 标成 done。

这也是为什么 recurring checkpoint 被压到最少：intent 澄清只在**没给 spec** 时发生（交互式），其余时间 approved spec 就是模型执行的边界。

## 在正确层诊断失败

v6 口径那句仍然成立：实施错**因为 intent 错**时，patching code 是错 fix；code 错**因为 spec 弱**时，patching diff 也是错 fix。v7.3 把它落成了一组可审计的机制：

- **`Ruling: <decision> - <why> - <cost if wrong>`** —— 小的本地判断留痕，让 review 能判断问题来自 intent / spec 生成 / 本地实施；
- **`NOT VERIFIED`** —— 跑不了的检查诚实标注，而不是假装验过；
- **`Cannot verify from diff`** —— reviewer 对只能靠运行时确认的 invariant 显式弃权；
- **`PLAUSIBLE` vs `CONFIRMED`** —— 只有 `CONFIRMED` 的在范围缺陷阻塞；`PLAUSIBLE` 风险记进 `## Review` / `unverified_risks`；
- **`status: blocked` + `blocked_reason`** —— 根因未解决就停，不硬推；
- **规则文件按 `baseline_revision` 读** —— diff 无法削弱规则，所以"改规则来让检查通过"这条路被堵住。

**只有真本地问题才本地 patch**。

## 出错了怎么办

如果某次 commit 造成意外问题，用 `git revert HEAD` 干净撤销，然后**开新 chat** 用修正后的思路重跑 `bmad-agent-dev`。

## 与 vault 已有概念的关系

| vault 已有 | 在 bmad-agent-dev 中的体现 |
|---|---|
| [[skills/claude-code-token-optimization]] | "跑更久更少监督" = token 优化的人力侧；`review_model` 用更快的模型保召回就是成本侧 |
| [[concepts/deterministic-agent-memory]] | "在正确层诊断失败" + `Ruling:` / `NOT VERIFIED` / `blocked` = 失败显式分桶 |
| [[concepts/bmad-preventing-agent-conflicts]] | recon 读 `docs/adr/` 与 `ARCHITECTURE.md`、reviewer 按 `baseline_revision` 读规则 = 上游架构护栏在 build 时的执行点 |
| [[concepts/ai-tool-specialization]] | Build and verify 由 Amelia（`bmad-agent-dev`）主推；`bmad-code-review` / `bmad-walkthrough` / `bmad-retrospective` 是可独立调用的专责 skill |

## Related

- [[entities/bmad-method]] — 框架本体
- [[concepts/bmad-delivery-loop]] — Build and verify 是 4 个活动之一
- [[concepts/bmad-preventing-agent-conflicts]] — 上游架构护栏
- [[concepts/bmad-advanced-elicitation]] — review 之后的二次审视
