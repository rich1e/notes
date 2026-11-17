---
title: >-
  Codex 的 skill 不是 slash command：用 `$name` 或 `/skills` 调用
category: concepts
tags: [ai-agents, ai-coding, cli, skill, concept]
sources:
  - conversation:2026-11-17
  - https://learn.chatgpt.com/docs/build-skills
  - https://learn.chatgpt.com/docs/custom-prompts
created: 2026-11-17T06:54:00Z
updated: 2026-11-17T06:54:00Z
summary: >-
  Codex 从用户级 ~/.agents/skills 和仓库 .agents/skills 发现 SKILL.md，显式调用用 $name 或 /skills；普通 skill 不会注册为 /name。技能过多时初始目录受 2% 上下文预算截断，可提高 skills.max_context_tokens。
base_confidence: 0.95
provenance:
  extracted: 0.93
  inferred: 0.07
  ambiguous: 0.0
lifecycle: draft
lifecycle_changed: 2026-11-17
valid_from: 2026-11-17
tier: supporting
relationships:
  - target: "[[concepts/opencode-skill-vs-command]]"
    type: related_to
  - target: "[[entities/obsidian-wiki-framework]]"
    type: related_to
  - target: "[[concepts/skill-progressive-disclosure]]"
    type: related_to
---

# Codex 的 skill 不是 slash command

Codex 的 skill 是模型可加载的工作流，不是自动注册到 `/` 菜单的命令；用户应通过 `$name`、`/skills` 或自然语言触发。

## What It Is

| 维度 | skill | slash command |
|---|---|---|
| 本质 | `SKILL.md` 承载的可复用工作流 | Codex 内建动作或注册的自定义命令 |
| 发现方式 | 扫描用户级和仓库级 `.agents/skills` | 内建命令注册表；可选 custom prompt |
| 显式调用 | `$wiki-update` 或 `/skills` 选择 | `/model`、`/clear`、`/skills` 等 |
| 隐式调用 | 模型按 `description` 匹配 | 不适用 |
| `/wiki-update` | **不是**普通 skill 的自动入口 | 只有对应 custom prompt 才可能注册类似命令 |

Obsidian Wiki 的 `AGENTS.md` 路由表里写的是 `/wiki-update`，那里是“执行哪个 skill”的意图标记，不应直接当成 Codex 的可执行命令。

## How It Works

### Skill discovery

Codex 的个人 skill 标准位置是：

```text
~/.agents/skills/<name>/SKILL.md
```

仓库级 skill 放在 `.agents/skills`，Codex 会从当前工作目录沿仓库层级向上扫描。它同时支持符号链接目录，因此 obsidian-wiki 可以把 pipx 安装目录中的 skill 链接到 `~/.agents/skills`。

Codex 会自动检测新增或修改的 skill；如果当前会话仍未刷新，重启 Codex 或新建会话。

### Catalog budget

初始技能目录只加载每个 skill 的 `name`、缩短后的 `description` 和文件路径。默认预算约为模型上下文的 **2%**；上下文未知时约 8,000 字符。技能很多时，部分条目可能从初始目录中省略。

个人配置可以提高到最多 10,000 tokens：

```toml
[skills]
max_context_tokens = 10000
```

这个预算只影响初始技能目录，不影响模型真正选中 skill 后读取完整 `SKILL.md`。

### Explicit invocation

在 Codex CLI 或 IDE 扩展中：

```text
$wiki-update
```

也可以输入 `/skills`，搜索并选择 `wiki-update`。自然语言会按 skill 的 `description` 做隐式匹配，例如“把当前项目同步到 Obsidian wiki”。

### Slash command compatibility

Custom prompts 是 Codex 的旧机制，已弃用。若在 `~/.codex/prompts/wiki-update.md` 创建同名 prompt，实际入口是：

```text
/prompts:wiki-update
```

而不是 `/wiki-update`。因此为了保留斜杠手感而复制整套 skill，会增加双重维护成本，通常没有必要。

## Local Verification

本机验证结果：

- Codex CLI 版本为 `0.169.0`。
- `~/.agents/skills/wiki-update` 存在，并指向 pipx 的 `obsidian_wiki/_data/skills/wiki-update`。
- `~/.agents/skills` 下约有 100 个可解析 skill 目录，其中约 37 个与 obsidian-wiki 相关。
- 没有发现通过 `skills.config` 禁用这些 skill 的配置。

因此“`/` 菜单里没有 `wiki-update`”不是安装失败；普通 skill 本来就不会出现在 slash command 列表中。若 `/skills` 中也看不到，再检查技能目录预算，并重启或新建会话。

## When to Use

- 直接调用 `$wiki-update`、`$wiki-query`、`$wiki-capture`，避免依赖 `/name`。
- 使用 `/skills` 浏览和搜索已安装 skill。
- 安装很多 skill 时提高 `skills.max_context_tokens`，减少初始目录截断。
- 先怀疑调用语法或会话刷新，再怀疑安装位置；Codex 会跟随 `~/.agents/skills` 下的符号链接。

## Related

- [[concepts/opencode-skill-vs-command]] —— OpenCode 也有 skill 与 command 两层接口，但目录和调用语法不同
- [[entities/obsidian-wiki-framework]] —— 本 vault 的 skill 安装与多 agent 布局
- [[concepts/skill-progressive-disclosure]] —— skill 目录按需加载与上下文预算的上位模式

## Sources

- [Build skills](https://learn.chatgpt.com/docs/build-skills) —— Codex skill 路径、符号链接、调用方式、目录预算
- [Custom Prompts](https://learn.chatgpt.com/docs/custom-prompts) —— custom prompt 的弃用状态与 `/prompts:<name>` 入口
- conversation:2026-11-17 —— 本机 Codex 0.169.0 与 `~/.agents/skills` 安装状态验证
