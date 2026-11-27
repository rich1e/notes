---
title: T3 Code 官方文档 — 源码管理（worktree / diff / PR）
category: sources
tags: [t3-code, ai-agents, github, workflow]
sources:
  - "https://github.com/pingdotgg/t3code/blob/main/docs/user/source-control.md"
source_url: "https://raw.githubusercontent.com/pingdotgg/t3code/main/docs/user/source-control.md"
created: 2026-11-23T09:41:41Z
updated: 2026-11-23T09:41:41Z
summary: >-
  worktree 与分支的组织方式、单 turn diff 的口径、commit/push/PR 按钮与生成规则、stacked PR 的
  merge/rebase，以及各代码托管平台所需的 CLI。
provenance:
  extracted: 0.92
  inferred: 0.05
  ambiguous: 0.03
base_confidence: 0.92
lifecycle: draft
lifecycle_changed: 2026-11-23
tier: supporting
---

# T3 Code 官方文档 — 源码管理

## URL

https://github.com/pingdotgg/t3code/blob/main/docs/user/source-control.md

## worktree 与分支

- 多仓项目：thread 详情面板按仓库列出改动（最新在前），带分支名与未提交变更
- **Other repositories…** 可把别的项目仓库临时拉进本 thread（直到重载）；多仓 worktree thread 里它改成「加一个该仓库的 worktree」
- 单仓 worktree thread 不提供该选项
- 新项目的 thread 在出现第一个 thread 之前直接用项目文件夹，即使默认是新 worktree

## diff 口径

- 一个 turn 的 diff **只显示这个 turn 的工作**；由 pull / merge / rebase 带进来的文件不算，除非该 turn 编辑、提交或解决过冲突
- 要看全貌，用「branch comparison against base branch」
- 改动按仓库分组，路径从 thread 文件夹算起，避免不同仓库同名文件混淆
- **Commits** 视图一次显示一个本地提交（最新 100 个）；merge commit 与第一父比较

## commit / push / PR

- thread 的 Git 操作可直接 commit、push、开 PR；提交信息、标题、描述可由改动和 thread 工作生成
- 生成风格可在 Settings 里选约定或写自定义指令
- **Publish Repository**：创建托管仓库、设为 origin 并推送；本地仓库需先有至少一个 commit
- clone 时可直接贴 GitHub / GitLab / GitCafe / Codeberg / Bitbucket 的页面 URL，默认拉默认分支
- agent 用 `gh pr create` / `glab mr create` 开的 PR 会自动关联；新建 PR 自动关联 thread，其余可手动关联
- agent 也可用 T3 的 PR 工具读取、更新、回复、合并；**只合并它最后读过的那个 commit**

## Stacked PR

- PR 页面显示它在 GitHub stack 中的位置，点 stack 徽章切换层级
- **Merge stack**：提交选中 PR 及其下方所有未合并层，遵守分支规则与队列；GitHub 随后 rebase 其余层
- **Rebase stack**：自底向上更新远端分支，不动本地 checkout；会改写历史、可能重启检查；某层失败时更早的层保留更新
- GitCafe stack 走 GitCafe 合并；更新一个分支会重构其上各层

## 各平台 CLI

| 平台 | 前提 |
|---|---|
| GitHub | `gh` 2.81.0+（`gh auth login`），或保存的 token / `GH_TOKEN` |
| Forgejo/Gitea | `fj`（优先）或 `tea` 0.16+ |
| GitLab | `glab auth login` |
| Azure DevOps | `az login` + `azure-devops` 扩展 |
| GitCafe | `bun install -g @gitcafe/cli`，再 `cafe auth login`（或 token / `CAFE_TOKEN`） |
| Cursor Origin | `origin auth login`；`origin auth setup-git` 让 git 用该凭据 |
| Bitbucket | 无 CLI；用设置、token 或 `T3CODE_BITBUCKET_*` 环境变量 |

## 关联

- [[concepts/t3-code-worktree-pr-workflow]]
- [[concepts/t3-code-project-thread-worktree-model]]
- [[sources/t3-code-github-readme]]
- [[synthesis/Research: T3 Code]]
