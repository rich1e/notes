---
title: "BMad 三腿凳：Skill / 命名 Agent / Customization"
category: concepts
tags:
  - bmad-method
  - design-patterns
  - persona
  - concept
summary: "BMad v7.3 的 agent 模型由三个原语组成：Skill（能力）/ Named Agent（persona 连续性）/ Customization（个性化）。抽掉任一条腿体验就崩；Customization 是 5 层 override 栈 + 4 层中心配置的一等公民。"
sources:
  - "https://github.com/bmad-code-org/bmad-method"
  - https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.3.0 (2026-12-23)
  - https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/reference/configuration.md (v7.3)
  - https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/reference/skills-and-agents.md (v7.3)
  - https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/customize/customize-bmad.md (v7.3)
created: "2026-08-05T07:00:00Z"
updated: 2026-12-23T07:04:42Z
provenance:
  extracted: 0.92
  inferred: 0.06
  ambiguous: 0.02
base_confidence: 0.85
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "2026-12-23 按上游 v7.3.0 docs/reference/configuration.md 与 customize-bmad.md 复核：skill 安装目录、5 层 override 栈、合并语义、两条硬边界"
tier: supporting
relationships:
  - target: "[[entities/bmad-named-agent]]"
    type: related_to
  - target: "[[entities/bmad-method]]"
    type: related_to
  - target: "[[skills/bmad-customize-skill]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/github-bmad-code-org-bmad-method.md|github-bmad-code-org-bmad-method]]"
---

# BMad 三腿凳：Skill / 命名 Agent / Customization

> BMad 的 agent 模型建立在三个原语之上，**三者组合**才让"用 AI 写代码"变成"用 AI 交付软件"。抽掉任何一条腿，体验就崩。

## 三腿

| 原语 | 提供什么 | 住哪里 |
|---|---|---|
| **Skill** | **能力** —— 一件 assistant 能做的具体事（brainstorm / 起草 PRD / 实现 story / 跑 code review） | 每个 skill 一个目录，内含 `SKILL.md`；**目录名就是 skill id** |
| **Named Agent** | **Persona 连续性** —— 一个可识别的身份，把一组相关 skills 装进一致 voice / principles / 视觉 | 目录以 `bmad-agent-*` 开头的 skills（`bmad` 是总入口） |
| **Customization** | **变你的** —— 重塑 agent 行为、叠加组织约定、换模板、调工作流默认值 | `_bmad/custom/` 下的团队 committed 文件与个人 gitignored 文件 |

**Skill 装在哪**取决于 coding 工具（`npx skills add` 装、`bmad setup` 配置）：

| 工具 | skills 目录 |
|---|---|
| Claude Code | `.claude/skills/` |
| Cursor / Windsurf / Codex / Auggie / Amp 等多数 | `.agents/skills/` |
| Cline | `.cline/skills/` |
| IBM Bob | `.bob/skills/` |
| Antigravity | `.agent/skills/` |
| AdaL | `.adal/skills/` |

全局安装则落在用户级目录，CLI 输出会打印实际路径。**你已装的目录就是权威目录**——想看装了什么，直接看 skills 文件夹，或在 chat 里问 `bmad`。

每个 skill 只做三类事之一：载入一个 agent persona、跑一个多步工作流、或跑一个聚焦任务。

## 抽掉每条腿的后果

> "Pull any leg away and the experience collapses:"

- **没 agent 的 skills** —— 用户得按名字 / 代码导航能力列表
- **没 skills 的 agents** —— 有 persona 但啥也做不了
- **没 customization** —— 每个用户拿到的开箱行为一致，org 特有需求都得 fork

## 三腿在激活顺序里的协作

1. **Resolve the agent block** —— 合并 shipped `customize.toml` + 团队 + 个人 override（**Customization** 腿）
2. **Execute prepend steps** —— 团队配置的 pre-flight 行为（**Customization** 腿）
3. **Adopt persona** —— 硬编码 `name` / `title` + 定制 role / identity / style / principles（**Named Agent** 腿）
4. **Load persistent facts** —— 整场 session 的常驻 context，字面句子或 `file:` 路径 / glob（**Customization** 腿）
5. **Load config** —— 输出目录、artifact 路径、当前 initiative 等中心设置（**Customization** 腿）
6. **Greet** —— 用配置的 icon 前缀打招呼（**Named Agent** 腿）
7. **Execute append steps** —— greet 之后、dispatch 之前的设置（**Customization** 腿）
8. **Dispatch or present the menu** —— 首句映射到某个 `code` 就直接走，否则按能力列表路由（**Skill** 腿）

## Customization 是 5 层栈，不只两层

v6 口径是"团队 + 个人两层"。v7.3 的 per-skill / cross-skill override 是**五层**，优先级从高到低：

```
Priority 1 (wins): _bmad/custom/<skill>.user.toml   (个人 skill override, gitignored)
Priority 2:        _bmad/custom/rules.user.toml     (个人 cross-skill 规则, gitignored)
Priority 3:        _bmad/custom/<skill>.toml        (团队 skill override, committed)
Priority 4:        _bmad/custom/rules.toml          (团队 cross-skill 规则, committed)
Priority 5 (base): <skill-dir>/customize.toml       (出厂默认)
```

中心配置是**另外四层**（同键冲突时高层胜）：

```
Priority 1 (wins): _bmad/custom/config.user.toml    (项目个人 override, gitignored)
Priority 2:        _bmad/custom/config.toml         (团队 override, committed)
Priority 3:        _bmad/config.toml                (setup 拥有的项目默认, committed)
Priority 4 (base): <module>/bmod.toml [bmod.config_defaults]  (出厂未问的模块默认)
```

当仓库外面还挂着一层 workspace `_bmad/` 时，`resolve_config.py` / `render_skill.py` / `tickets.py` 会合并**七层**：repo 个人 > workspace 个人 > repo 团队 > repo setup > workspace 团队 > workspace setup > 模块默认（最多叠一层外层 workspace）。

`rules.toml` / `rules.user.toml` 里每条 `[[rules]]` 用 `match` glob（可加 `id` 或 `surface`）点名已装 skill 目录，给出 `[rules.agent]` 或 `[rules.workflow]` 表。**被点名 skill 的 `customize.toml` 没声明的 key 会在加载时被干净跳过**，除非它落在开放 `{}` 表里（如 `[workflow.harnesses]`）。

### 合并语义

| 值形状 | 合并行为 |
|---|---|
| 标量（文本 / 数字 / 布尔） | 高优先级层替换低优先级层 |
| 表（`[section]`） | 逐 key 递归合并 |
| 带 `code` 或 `id` 的表数组 | 匹配 key 原地替换；新 key 追加 |
| 其他列表（`persistent_facts`、`activation_steps_*`、`principles`） | 按优先级顺序追加：base → `rules.toml` → `<skill>.toml` → `rules.user.toml` → `<skill>.user.toml` |

### 两条硬边界

- **override 文件删不掉 base 列表里的项**。想让某个 keyed shortcut 闭嘴，就按它的 `code` override 成一条 no-op 指令；想要更深的结构改动，用 Toolsmith 另建一个 skill。
- **agent 的 `name` 与 `title` 永远固定**，这样按名字叫 agent 才可预测。全新具名 persona 属于 custom agent skill 或 custom party mode cast。

**保持 override 稀疏**：只写你真要改的设置。把整份 `customize.toml` 抄进 `_bmad/custom/` 会把旧默认锁死，让未来 skill 的改进失效。

## 与 vault 已有概念的关系

| vault 已有 | 三腿凳映射 |
|---|---|
| [[concepts/ai-agent]] | "感知-规划-行动"循环对应 Skill 腿（行动能力） |
| [[concepts/agent-operating-system]] | 三腿 = AOS 的 5 层 memory 在"agent 产品化"上的简化 |
| [[concepts/ai-tool-specialization]] | Named Agent 腿是工具栈专业化的"具名化" |
| [[skills/claude-code-settings]] | Customization 腿的 TOML resolver 与 Claude Code settings 多级作用域是同源设计 |
| [[concepts/mcp-server-protocol-quirks]] | 中心配置的 `knowledge_sources` / `artifact_destinations` 走 `mcp` / `cli` / `path` / `url` / `host`——和 Claude Code MCP 的坑同源 |

## Customization 是"first-class citizen"

三腿凳的**关键差异化**——Customization 不仅是配置，是**一等公民**：`_bmad/custom/` 就在 BMad 默认值旁边，所以**更新永不覆盖你的改动，你也永不手改已安装的 skill 文件**。

入口有两条，底层同一套：

- 直接 `bmad-customize`；
- 或让 BMad Agent（`bmad`）路由过去替你应用——它检查你已装的 skill、挑对 override 文件或文档模板、**写之前先把改动给你看**，然后**验证合并后的配置确实包含你的编辑**（`resolve_customization.py --check`）。

两条"做不到"的边界要记住：

- **没有 `customize.toml` 的 skill 吃不到 per-skill TOML override**（仍可看它是否暴露中心 `[modules.<code>]` 设置）。
- **`customize.toml` 里没暴露的工作流步骤逻辑改不了**——那要用 `bmad-toolsmith` 另建 custom skill；缺字段时 `bmad-customize` 会直说"没暴露"，不会凭空发明字段。

改之前先测：让 `bmad-eval` 把你的生效设置与团队默认或一条待议改动做对比。纯检查就能解释 masking 与重复指令，不必跑模型；要行为对比就带上"必须变好的用例"和"必须不变的邻近用例"，看完配对结果再让 `bmad-customize` 落盘。

## 抽掉 customization 的真实代价

不让你改 agent——每个团队 fork 一份改版的 Mary 与 John。命名冲突、upstream 升级接不上、培训文档爆炸。Customization 让**单源 + 多变体**可能。

## Related

- [[entities/bmad-named-agent]] — 6 命名 agent + `bmad` 是 Named Agent 腿的实例
- [[entities/bmad-method]] — 框架本体
- [[skills/bmad-customize-skill]] — Customization 腿的操作指南
- [[concepts/bmad-delivery-loop]] — 三腿凳如何支持 4 个活动
- [[synthesis/concepts-bmad-named-agent-architecture × concepts-omo-discipline-agents]] — synthesis：BMad persona 三腿凳 vs omo 专家分工的设计哲学对比
