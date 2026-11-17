---
title: "OpenCode 的 skill 与 slash command 是两层接口 — 前者模型侧，后者用户侧"
category: concepts
tags: [skill, opencode, cli, workflow, concept]
sources:
  - conversation:2026-11-17
  - https://opencode.ai/docs/commands
created: 2026-11-17
updated: 2026-11-17T06:54:00Z
summary: >-
  OpenCode 里 skill 由模型按 description 匹配加载（~/.agents/skills/ 用户级、<proj>/.agents/skills/ 项目级），slash command 由用户敲 / 触发（~/.config/opencode/commands/ 全局、<proj>/.opencode/commands/ 项目级）。两套注册表不互通，obsidian-wiki 只装 skill 不装 command。
base_confidence: 0.85
provenance:
  extracted: 0.85
  inferred: 0.15
  ambiguous: 0.0
lifecycle: draft
lifecycle_changed: 2026-11-17
tier: supporting
relationships:
  - target: "[[concepts/skill-progressive-disclosure]]"
    type: related_to
  - target: "[[entities/obsidian-wiki-framework]]"
    type: related_to
  - target: "[[concepts/multi-vault-routing]]"
    type: related_to
---

# OpenCode 的 skill 与 slash command 是两层接口

skill 是**模型侧**接口——按 `description` 语义匹配后由 agent 自行加载；slash command 是**用户侧**接口——用户敲 `/` 显式选择。两者是不同的注册表、不同的目录，互不自动转换。

## What It Is

| 维度 | skill | slash command |
|---|---|---|
| 谁发起 | 模型按 description 匹配 | 用户敲 `/名字` |
| 用户级目录 | `~/.agents/skills/<name>/SKILL.md` | `~/.config/opencode/commands/<name>.md` |
| 项目级目录 | `<proj>/.agents/skills/` | `<proj>/.opencode/commands/` |
| 参数 | 无占位符，靠自然语言 | `$ARGUMENTS` / `$1` `$2` |
| 正文作用 | 加载后成为 agent 指令 | 展开成一条 user prompt |

同一句话在两个层里表现完全不同：说「把这个项目同步进 wiki」会命中 `wiki-update` skill；敲 `/wiki-update` 只会在存在对应 md 文件时才有反应。

## How It Works

**一、obsidian-wiki 只安装 skill，从不安装 command。** 包内 `_data/` 只有 `skills/`、`hooks/`、`scripts/`、`bootstrap/`、`extension/`，没有 command 模板。40 个 skill 以 symlink 落到 12 个 agent 目录（[[entities/obsidian-wiki-framework]] 记录了这套布局），其中用户级那份让 skill **在任意 cwd 生效**——这正是 `wiki-update` 能跨项目可用的原因。

**二、`/wiki-*` 是文档层的约定式标记。** 仓库 README 与 `AGENTS.md` 路由表通篇写 `/wiki-ingest`、`/wiki-update`，那是 Claude Code 时代「用哪个 skill」的简写，不是可执行入口。在 OpenCode 的 `/` 菜单里查不到它们，属于预期行为而非安装失败。

**三、命令要调 skill，正文必须显式写「调用 xxx skill」。** command 的 body 只是一段 prompt 模板，不会自动挂载同名 skill；不写清楚，模型拿到的就是一句自由发挥的指令。

**四、优先级是「项目覆盖全局、近的覆盖远的」，且保存即热加载**，不需要重启 OpenCode。

**五、验证命令是否真的注册，别靠肉眼。** 用运行时注册表查：

```bash
opencode api get '/api/command?location[directory]=<绝对路径>'
```

`location` 是 deepObject 参数，**必须写成 `?location[directory]=...`**；写成 `?directory=...` 会被静默忽略，返回服务默认 cwd 的命令表，从而把「装好了但没查对目录」误判成「没装」。

## When to Use

- **只在跨目录有意义时才放全局。** `wiki-update` 是典型：任何项目都能把当前工作同步进 wiki，所以全局命令合理。
- **查询类、lint 类留在项目级。** `wiki-query` / `wiki-lint` 在非 vault 目录没有语义，放到 `~/.config/opencode/commands/` 只会污染菜单。
- **新命令先在项目级验证，再考虑提升全局。** 本 vault 的 5 个 `/wiki-*` 就放在 `<vault>/.opencode/commands/`，随仓库版本化。
- 想让 skill 跨项目可用，装到用户级目录即可，不必造 slash 命令。

## Related

- [[concepts/skill-progressive-disclosure]] —— skill 为什么按需加载，以及 1536 字符 description 上限的由来
- [[concepts/multi-vault-routing]] —— `wiki-update @personal` 这类 `@name` 路由，与命令层正交
- [[entities/obsidian-wiki-framework]] —— 40 个 skill 的 symlink 布局与 12 个 agent 安装现状
- [[concepts/codex-skill-invocation]] —— Codex 的同类分层：用 `$name` / `/skills`，普通 skill 不自动注册 `/name`
