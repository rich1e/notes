---
title: T3 Code 的 composer、快捷键与侧边栏
category: concepts
tags: [t3-code, cli, workflow]
sources:
  - "https://github.com/pingdotgg/t3code/blob/main/docs/user/keybindings.md"
  - "https://github.com/pingdotgg/t3code/blob/main/docs/user/thread-sidebar.md"
  - "https://github.com/pingdotgg/t3code/blob/main/docs/user/composer.md"
created: 2026-11-23T09:41:41Z
updated: 2026-11-23T09:41:41Z
summary: >-
  每日操作面：composer 的五个选择器（模型/主机/effort/权限/workspace）各有一个 mod+shift 快捷键，
  侧边栏用 Pinned/Active/Settled/Snoozed 管理线程，Cmd+K 跨环境搜索。
provenance:
  extracted: 0.85
  inferred: 0.12
  ambiguous: 0.03
base_confidence: 0.85
lifecycle: draft
lifecycle_changed: 2026-11-23
tier: supporting
---

# T3 Code 的 composer、快捷键与侧边栏

## Composer 的五个选择器

| 选择器 | 快捷键 |
|---|---|
| 模型 | `mod+shift+m` |
| 主机（环境） | `mod+shift+h` |
| Effort | `mod+shift+e` |
| 权限模式 | `mod+shift+a` |
| Workspace（含 worktree） | `mod+shift+x` |
| Git 分支 | `mod+shift+g` |

`mod` = macOS 的 Cmd、其他平台的 Ctrl。另有 `mod+shift+l` 复用上一个 worktree。

## 发送语义

- 发送键跟随设置；`Shift+Enter` 换行
- `mod+Enter` 是「相反的后续动作」；新 thread 里用它=后台启动
- `mod+Alt+Enter` 发送并把当前内容另起新 thread
- `mod+Shift+Enter` 发送队列里的第一条
- 忙碌 thread 收到消息会作为**下一 turn**，不打断当前 turn

## 侧边栏

- 分组：Pinned / Active / Settled / Snoozed；beta 的 Working 显示运行/等待/监控中
- Settle 只是移出 Active，Archive 才禁止新消息
- 拖拽可排序、置顶、settle；顺序存在 server 端
- `Cmd/Ctrl+K` 跨环境搜标题、分支、PR、项目；已打开的 thread 排前
- 消息内搜索要求词长 ≥3（CJK ≥2）

## 其他常用键

`mod+1..9` 跳 thread、`mod+w` 关当前终端/右栏、`mod+shift+t` 重开、`mod+t` 右栏新标签、`mod+shift+c` 复制 PR 链接、`mod+shift+k` 复制 PR 编号、`mod+z` 撤销侧边栏操作。

自定义：Settings → Keybindings，或直接编辑 `~/.t3/userdata/keybindings.json`（`{key, command, when}` 数组，后匹配规则优先）。

## 容易踩的坑

- 自定义键位若与默认重叠，**规则顺序**决定谁生效，不是「自定义优先」
- 终端焦点相关规则要保留 `!terminalFocus`，否则会劫持终端输入
- `Cmd+Q` 默认是「按住 1.2 秒或 500ms 内按两次」，可在 Settings → General → Confirmations 改

## 关联

- [[concepts/t3-code-project-thread-worktree-model]]
- [[entities/t3-cli]]
- [[sources/t3-code-docs-install]]
- [[synthesis/Research: T3 Code]]
