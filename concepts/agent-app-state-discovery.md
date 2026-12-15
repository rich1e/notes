---
title: 编码 agent 桌面应用的状态发现机制
category: concepts
tags: [ai-agents, claude-code, mcp, cli]
aliases: [agent app state discovery, 状态发现, 残留半径]
sources:
  - "https://yardlet.app/blog/what-agent-apps-add.html"
summary: >-
  同时跑多个编码 agent 的桌面应用如何知道 agent 在 working/waiting/done：全局 hooks、进程级包装、终端 OSC 7501、agent 自有协议四条路线，以及各自的「残留半径」与保真度取舍。
valid_from: 2026-11-13
provenance:
  extracted: 0.55
  inferred: 0.40
  ambiguous: 0.05
base_confidence: 0.45
lifecycle: draft
lifecycle_changed: 2026-12-02
tier: supporting
created: 2026-12-02T09:14:35Z
updated: 2026-12-02T09:14:35Z
relationships:
  - target: "[[misc/web-yardlet-app-blog-what-agent-apps-add]]"
    type: derived_from
  - target: "[[concepts/claude-code-hooks-lifecycle]]"
    type: related_to
  - target: "[[entities/t3-code]]"
    type: related_to
---

# 编码 agent 桌面应用的状态发现机制

一个同时运行 Claude Code、Codex 等多个 agent 的桌面应用，首先要回答一个工程问题：**怎么知道每个 agent 现在是在干活、在等我审批，还是已经结束？** 这些 agent 原本是给终端直接使用的，没有为「被外部应用观察」设计统一接口，于是每款应用各自选路。选路结果不仅影响实现难度，还决定了应用会在用户机器上留下什么。^[inferred]

## 四条路线

| 路线 | 实现 | 状态保真度 | agent 覆盖 | 安装痕迹 |
|---|---|---|---|---|
| **全局 hooks** | 写 `~/.claude/settings.json`、`~/.codex/hooks.json` 等 | 高：turn 结束、权限请求都能精确捕获 | 任何支持 hooks 的 agent | 最大：全局生效、跨会话、应用删除后可能残留 |
| **进程级包装** | 在自家终端里用 shell function / PATH 前置包装 `claude`、`codex`，用 `--settings` / `-c` 注入 | 高 | 支持对应 CLI 参数的 agent | 中：只影响自家终端，但改变实际执行的命令 |
| **终端信号（OSC 7501）** | agent 主动向终端发送 Program Status Protocol 转义序列 | 中：只有状态，Claude 附一行说明，Codex 仅状态 | 较新版本的 agent | 无：终端读取即可，不安装任何东西 |
| **agent 自有协议** | Claude Code stream-json、Codex App Server JSON-RPC、ACP | 最高：turns、tool calls、审批请求都是结构化数据 | 仅有协议的 agent | 无：一切按会话传递 |

## 残留半径（residue radius）

把「应用不再运行后还留下什么」作为一等指标，四条路线可以排成一条半径递增的轴：**协议 ≈ OSC 7501 < 进程级包装 < 全局 hooks**。

- **全局 hooks 的半径最大。** 它们不仅在该应用运行时生效，也会在用户用 Terminal 直接启动 agent 时执行；应用被拖进废纸篓后仍会留下，除非应用主动清理。防范方式是让 hook 检查一个只有自家终端才设置的变量，发现不在自家环境就立刻退出。
- **进程级包装的半径中等。** 它只影响应用自己打开的 shell，但会让「用户输入的命令」与「实际执行的命令」不一致；包装器注入的 flag 一旦有副作用，会直接改变 agent 的默认行为。
- **OSC 与协议路线的半径接近零。** 没有全局写入，应用退出即结束。代价转移到别处：OSC 需要较新的 agent 版本且信息量少；协议要求应用自己绘制对话，并且只能覆盖实现了协议的 agent。

**选择原则**：在满足状态保真度需求的前提下，选残留半径最小的路线；如果必须写全局配置，就同时提供可逆开关与环境守卫。^[inferred]

## 另一个维度：谁拥有对话界面

- **hook / OSC 路线**保留 agent 自己的终端 UI——用户看到的仍是 Claude Code / Codex 的界面，应用只做状态面板或外层管理。
- **协议路线**由应用自己渲染对话。它能做更丰富的 UI 与跨 agent 统一视图，但会与 agent 官方 UI 产生差异，并且必须等待协议补齐能力。

因此「状态发现机制」实际上同时决定了**应用是观察者还是宿主**。^[inferred]

## 失败模式

- **为了一个按钮而全局放宽权限。** 例如给每次启动都加 `--allow-dangerously-skip-permissions`，本意只是让用户之后能切到 bypass；该 flag 本身不开 bypass，却可能把普通启动引向危险模式路径。cmux 在 2026-05 的一次发布中出现此问题，用户约一小时后报告，当天修复。
- **全局写入没有撤销机制。** 写 hooks / skills / trust 条目的应用，通常在用户报告「在普通终端里也跑了」之后才补开关与守卫。
- **协议覆盖不全时静默降级。** 不支持按会话注入 MCP 的 agent，其任务会悄悄失去应用提供的工具。

## 自查清单

在 Mac 上检查已安装应用留下的痕迹：

```bash
grep -n '"command"' ~/.claude/settings.json
cat ~/.codex/hooks.json
grep -n -A3 '^\[hooks' ~/.codex/config.toml
ls ~/.claude/skills ~/.agents/skills
type claude codex
ps -o args= -p "$(pgrep -nx claude)"
```

注意：找到 hook 不等于它会生效——多数应用用环境变量做了守卫；移除时优先使用应用自己的开关。

## Related

- [[misc/web-yardlet-app-blog-what-agent-apps-add]] — 九款应用的实测对照与内存数据
- [[concepts/claude-code-hooks-lifecycle]] — Claude Code hook 的具体生命周期事件
- [[concepts/codex-app-server-daemon-auth]] — Codex App Server 作为协议路线的一端
- [[concepts/t3-code-outside-agent-mcp-bridge]] — T3 Code 反向对外暴露 MCP server
- [[entities/t3-code]] — 协议路线代表应用
- [[entities/herdr]] — vault 中的 Herdr TUI；与原文的「Herdr app」是不同产品

## Sources

- <https://yardlet.app/blog/what-agent-apps-add.html> — 四条路线、九款应用对照与事件细节的出处（2026-11-13）
