---
title: >-
  OpenCode V2 自动批准：autoaccept 与 --dangerously-skip-permissions
category: skills
tags:
  - opencode
  - settings
  - security
  - cli
  - ai-agents
sources:
  - conversation:2026-11-17
  - https://opencode.ai/docs/permissions
  - https://opencode.ai/docs/cli/config
created: 2026-11-17T06:28:54Z
updated: 2026-11-17T06:28:54Z
summary: >-
  OpenCode V2 用有序 permissions 规则控制工具授权；TUI 设 session.permissions=autoaccept，CLI 用 --auto（--yolo / --dangerously-skip-permissions 是等价隐藏别名）。它只自动批准 ask，显式 deny 与 policies 仍强制生效。
base_confidence: 0.9
provenance:
  extracted: 0.8
  inferred: 0.18
  ambiguous: 0.02
lifecycle: draft
lifecycle_changed: "2026-11-17"
tier: supporting
relationships:
  - target: "[[skills/codex-full-access-permissions]]"
    type: related_to
  - target: "[[concepts/ai-agent-sandbox]]"
    type: related_to
  - target: "[[concepts/opencode-skill-vs-command]]"
    type: related_to
---

# OpenCode V2 自动批准：autoaccept 与 `--dangerously-skip-permissions`

> [!WARNING]
> OpenCode 的「自动批准」不是权限系统的旁路。它只把 `ask` 自动回答为 `allow`；配置里的 `deny`、`policies`、managed 配置和 Console 下发的策略**仍然强制生效**。真正的失控风险来自把 deny 规则也删掉。

## 和 Claude Code 的对应关系

| 需求 | OpenCode V2 |
|---|---|
| Claude Code 的 auto-accept edits（Shift+Tab） | `~/.config/opencode/cli.json` → `session.permissions = "autoaccept"` |
| `--dangerously-skip-permissions` 一次性使用 | `opencode --auto`；`--yolo` 和 `--dangerously-skip-permissions` 是**隐藏等价别名** |
| 细粒度白名单 | `opencode.json(c)` 的 `permissions` 有序规则 |
| 纯编辑放行、shell 仍问 | `edit allow` + `shell ask` |

v2.2.7 的实现里，三个 flag 在进入 TUI/`run` 前被合并成同一个布尔值：

```js
auto: e.auto || e.yolo || e.dangerouslySkipPermissions
```

所以三者行为完全一致，帮助文本只列 `--auto`（“Auto-approve permissions that are not explicitly denied”），另外两个是有意隐藏的别名兼容。没有对应的环境变量。

## 持久配置

CLI 设置与项目配置分属两个文件。终端 UI 的默认值放在 `cli.json`：

```json
{
  "$schema": "https://opencode.ai/v2/cli.json",
  "session": {
    "permissions": "autoaccept"
  }
}
```

- 取值只有 `prompt`（默认）和 `autoaccept`。
- 可在 TUI 内 `Ctrl+P` → **Open settings** 修改，热生效，无需重启。
- 该设置会反映在内建 footer 上：`autoaccept` 时输入框上方显示 `Build auto · …`，`prompt` 时只剩 `Build · …`。

一次性/脚本场景直接加 flag：

```sh
opencode --auto
opencode run --auto "任务"
```

## 权限规则

项目或全局 `opencode.json(c)` 用有序规则描述授权。**最后一条匹配的规则生效**，所以宽规则在前、例外在后：

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "permissions": [
    { "action": "edit", "resource": "*", "effect": "allow" },
    { "action": "shell", "resource": "*", "effect": "ask" },
    { "action": "shell", "resource": "git status *", "effect": "allow" },
    { "action": "shell", "resource": "git push *", "effect": "deny" }
  ]
}
```

关键语义：

- `effect` 只有 `allow` / `deny` / `ask`；没有规则匹配时默认 `ask`。
- 每个 agent 都继承同一份基础策略：`*/* → allow`，只有读 `*.env`、`*.env.*` 需要 `ask`（`*.env.example` 放行）。因此 OpenCode 默认已比 Claude Code 宽松，多数场景不需要额外 allow 规则。
- `edit` 同时覆盖 `edit`、`write`、`patch` 三个工具。
- shell 规则以 ` *` 结尾时同时匹配无参数形式：`git status *` 命中 `git status` 和 `git status --short`。
- V2 名称是 `permissions`、`shell`、`subagent`；V1 的 `permission`、`bash`、`task` 已废弃。
- 多资源操作（如一次 patch 多个文件）按「任一 deny → deny；否则任一 ask → ask；否则 allow」聚合。

## 为什么它仍然"安全"：三道不可绕过的闸

1. **显式 deny 永远生效。** `permissions` 的 `deny`、以及 `policies`（`tool.use` / `provider.use` / `mcp.use` / `skill.use` 等）优先级高于 flag；策略在规则与「Allow always」保存的批准之后运行，只能收紧、不能放宽。Console 工作区和 macOS managed plist 还可再覆盖项目配置。
2. **shell scanner 的硬失败不是权限问题。** 语法畸形或含静态分析不出来的动态执行时，scanner 直接报错，`--auto` 也不会执行。
3. **自动批准只覆盖待决请求。** `autoaccept` 的实际动作是对挂起的 permission 请求回复 `once`，不会改写配置、也不会删除已保存的 deny。

因此最接近 Claude Code `--dangerously-skip-permissions` 的做法是：确认所有加载层级（全局、项目、祖先目录、Console）里没有 deny/policies，然后：

```sh
opencode --dangerously-skip-permissions
# 或持久化
# cli.json: session.permissions = "autoaccept"
```

## 相关

- [[skills/codex-full-access-permissions]] — Codex 侧对应概念（关闭审批 + 关闭沙箱）
- [[concepts/ai-agent-sandbox]] — 审批与沙箱是两个独立边界
- [[concepts/opencode-skill-vs-command]] — OpenCode 的 skill / command 注册表
- [[skills/opencode-tui-statusline]] — 权限模式如何显示在 footer 上
