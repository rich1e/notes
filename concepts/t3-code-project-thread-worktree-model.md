---
title: T3 Code 的项目 / 线程 / worktree 模型
category: concepts
tags: [t3-code, ai-agents, cli, workflow]
sources:
  - "https://github.com/pingdotgg/t3code/blob/main/docs/user/install.md"
  - "https://github.com/pingdotgg/t3code/blob/main/docs/user/source-control.md"
  - "https://github.com/pingdotgg/t3code/blob/main/docs/user/thread-sidebar.md"
created: 2026-11-23T09:41:41Z
updated: 2026-11-23T09:41:41Z
summary: >-
  T3 Code 的三层组织：project 是工作区根、thread 是会话与运行单位、worktree 是 thread 的隔离工作副本；
  一个 server 支撑多客户端，模型可在 thread 内切换。
provenance:
  extracted: 0.85
  inferred: 0.12
  ambiguous: 0.03
base_confidence: 0.85
lifecycle: draft
lifecycle_changed: 2026-11-23
tier: supporting
---

# T3 Code 的项目 / 线程 / worktree 模型

## 三层结构

| 层 | 是什么 | 关键行为 |
|---|---|---|
| **Project** | 一个工作区根目录（可含多个 git 仓库） | 拖目录进侧边栏即可添加；`t3 project add <path>` |
| **Thread** | 一次会话 / 一次 agent 运行 | 可切模型；有独立权限模式；有标题、分支、PR、worktree |
| **Worktree** | thread 的可选隔离工作副本 | 基于指定分支/tag/commit 新建；可自动清理 |

一个 **server** 支撑所有客户端（桌面、web、手机），各端看到同一批 thread。这是「控制平面」的实际含义：状态在 server，客户端只是视图。

## Thread 的生命周期

- 新 thread 进入 **Active**；**Settle** 移出 Active 但不删除；**Archive** 隐藏且禁止再发消息；**Snooze** 到指定时间或事件
- 侧边栏分组：Pinned / Active / Settled / Snoozed，另有 beta 的 Working（运行、等待、监控中）
- 拖拽可改顺序、置顶、settle；顺序保存在 server
- 可以开**无项目** thread，落在 `~/.t3/scratch`

## 多仓项目

- thread 详情面板逐个仓库列出改动、分支、未提交变更
- **Other repositories…** 可临时把别的项目仓库拉进本 thread（直到重载）
- 多仓 worktree thread 里，该选项改为「加一个该仓库的 worktree」；单仓 worktree thread 没有它

## 模型与 provider

- 同一个 thread 内可切模型；`--provider` + `--model` 可在 CLI 指定，`--option effort=high` 传模型选项
- 切换 provider 在模型选择器里用 `mod+shift+↑/↓`
- provider 是「server 上安装并登录的 CLI」，不是 T3 内建的账号体系

## 为什么这样设计

把「会话」和「工作副本」解耦：thread 记录意图与对话，worktree 承载可丢弃的实验。代价是磁盘；官方 FAQ 明确提醒 worktree 不清理会占大量空间。

## 关联

- [[concepts/t3-code-worktree-pr-workflow]]
- [[concepts/t3-code-composer-keybindings-and-sidebar]]
- [[sources/t3-code-docs-install]]
- [[sources/t3-code-docs-source-control]]
- [[synthesis/Research: T3 Code]]
