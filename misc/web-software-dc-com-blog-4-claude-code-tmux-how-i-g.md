---
title: "Claude Code × tmux 通知 — 用 hook + bell 转发绕开输出缓冲"
category: misc
tags:
  - tmux
  - claude-code
  - shell
  - automation
sources:
  - "https://software-dc.com/blog/4-claude-code-tmux-how-i-got-notifications-working"
source_url: "https://software-dc.com/blog/4-claude-code-tmux-how-i-got-notifications-working"
created: 2026-10-21T00:00:00Z
updated: 2026-10-21T00:00:00Z
summary: "Claude Code 内置的 iTerm2 通知在 tmux 下失效(后台 pane 输出被缓冲、hook 输出不进终端);解法是 Stop/PermissionRequest hook 里 printf '\\a' > /dev/tty,配合 tmux 的 bell-action any + allow-passthrough 转发到终端。"
affinity: {}
promotion_status: misc
stub: false
provenance:
  extracted: 0.75
  inferred: 0.2
  ambiguous: 0.05
base_confidence: 0.45
lifecycle: draft
lifecycle_changed: "2026-10-21"
---

# Claude Code × tmux 通知 — 用 hook + bell 转发绕开输出缓冲

> 多路 Claude Code session 跑在不同 tmux pane 里,常错过「跑完了」和「要授权」两个时刻。
> 这篇给出**事件驱动**的解法,与 [[entities/tmux-notify]] 的**外观轮询**是两条不同的路。

## Overview

Claude Code 自带 iTerm2 通知支持,但在 tmux 下开了没反应。作者查出两个原因:tmux 会**缓冲后台 pane 的输出**,通知转义序列因此到不了 iTerm2;以及 hook 的输出**不会自动送到终端**。解法是绕开通知转义序列,改用 **bell 字符 + tmux 的 bell 转发**。

## 为什么默认设置无效

| # | 原因 |
|---|---|
| 1 | tmux 缓冲后台 pane 的输出,通知 escape sequence 永远到不了 iTerm2 |
| 2 | hook 的输出不会自动进终端 |

第 2 条决定了 hook 里**必须显式重定向到 tty**,否则 hook 跑了但 bell 不在任何地方。

## 三步配置

**① tmux**(`~/.tmux.conf`)

```bash
set -g allow-passthrough on   # 允许 escape sequence 透传
set -g bell-action any         # 把 bell 从所有 pane 转发,不只是当前活跃的
set -g monitor-bell on         # 开启 bell 监控
```

**② Claude Code hooks**(`~/.claude/settings.json`)

```json
{
  "hooks": {
    "Stop": [
      { "hooks": [{ "type": "command", "command": "printf '\\a' > /dev/tty" }] }
    ],
    "PermissionRequest": [
      { "hooks": [{ "type": "command", "command": "printf '\\a' > /dev/tty" }] }
    ]
  }
}
```

> **关键细节是 `> /dev/tty`。** 少了这个重定向,bell 字符不会到达终端 —— 作者在这里卡了最久。

`Stop` 在 Claude 结束、等待下一步指令时触发;`PermissionRequest` 在需要授权运行命令或改文件时触发。

**③ iTerm2** —— Preferences → Profiles → Terminal → 勾选 bell 事件告警。

## 完整链路

```
Claude Code(后台 pane)
  └─> Hook 触发 printf '\a' > /dev/tty
      └─> bell 到达 pane 的 TTY
          └─> tmux(bell-action any)转发给 iTerm2
              └─> iTerm2 发 macOS 通知
```

## 排障对照表

| 症状 | 查什么 |
|---|---|
| 完全没声音 | 任意 pane 里跑 `printf '\a'`;确认 iTerm2 没静音 |
| 手动有声音、hook 没声音 | `> /dev/tty` 漏了;或 `settings.json` JSON 语法错 |
| 只有当前活跃 pane 有声音 | `tmux show-options -g bell-action` 应为 `any` |

## 与外观式检测的路线对比

这是本页最值得记的一点 —— 它与 [[concepts/appearance-based-process-completion-detection]] 构成一对:

| | 本篇(hook + bell) | [[entities/tmux-notify]] |
|---|---|---|
| 触发源 | Claude Code 的**生命周期事件** | 轮询 pane **渲染内容** |
| 延迟 | 事件驱动,近乎即时 | 最多一个轮询周期(默认 10s) |
| 误报/漏报 | 无 —— 事件本身就是事实 | 依赖提示符后缀匹配,有假阴性 |
| 适用范围 | **仅限 Claude Code** | 任意 shell 命令 |
| 需要配置 | `settings.json` + tmux 三项 | `set -g @plugin` |
| 通知形态 | 终端 bell(可配 iTerm2 视觉告警) | OS 通知 / Telegram / Pushover |

**两者不是替代关系,而是分工**:Claude Code 这类有结构化生命周期的工具,订阅事件([[concepts/claude-code-hooks-lifecycle]])是严格更优的解;而 tmux-notify 覆盖的是「无法在执行前插桩」的场景(已在跑的命令、容器内、ssh 场景)—— 那正是外观式检测唯一不可替代的地方 ^[inferred]。

顺带回答了该概念页留下的开放问题:「tmux 的 `#{pane_dead}` 能不能替代轮询?」—— **不需要 tmux 事件,宿主工具自己就发事件**。

## Open Questions

- **`PermissionRequest` 是否覆盖所有授权场景?** 自动模式、或工具内部触发的确认是否也走这个 hook,文中未说明 ^[ambiguous]
- **非 iTerm2 终端**(如 Ghostty、WezTerm、终端复用器套娃)下 bell 转发行为是否一致,文中只覆盖 iTerm2 ^[ambiguous]
- **`bell-action any` 在多 session 场景下的语义**:同一 tmux server 下多个 session 是否会重复转发,未提及

## Related
- [[misc/web-zhangjoto-github-io-tmuxzhuo-mian-tong-zhi-ji|tmux set-hook 机制]] — tmux 原生的窗口活动/静默事件(零依赖,但判定比插件宽松)

- [[concepts/appearance-based-process-completion-detection]] —— 外观式完成检测的机制与失败模式(本篇是其更优替代)
- [[entities/tmux-notify]] —— 另一条路线:任意命令的轮询通知
- [[concepts/claude-code-hooks-lifecycle]] —— Stop / PermissionRequest 等挂载点的语义
- [[skills/claude-code-settings]] —— `settings.json` 的配置位置与结构
- [[skills/tmux]] —— `bell-action` / `monitor-bell` / `allow-passthrough` 等 tmux 选项
- [[concepts/deterministic-agent-memory]] —— 同源主张:订阅显式事件优于运行时推断

## Sources

- [Claude Code × tmux: how I got notifications working](https://software-dc.com/blog/4-claude-code-tmux-how-i-got-notifications-working) —— 2026-10-21 抓取(defuddle 抽取,4.3KB)