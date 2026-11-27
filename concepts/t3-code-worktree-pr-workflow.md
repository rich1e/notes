---
title: T3 Code 的 worktree → diff → PR 工作流
category: concepts
tags: [t3-code, github, workflow, ai-agents]
sources:
  - "https://github.com/pingdotgg/t3code/blob/main/docs/user/source-control.md"
  - "https://github.com/pingdotgg/t3code/blob/main/docs/user/faq.md"
created: 2026-11-23T09:41:41Z
updated: 2026-11-23T09:41:41Z
summary: >-
  每条 thread 可选独立 worktree，一个 turn 的 diff 只算该 turn 的改动，commit/push/PR 一键完成；
  stacked PR 支持整栈合并与自底向上 rebase，合并权限被限制在「最后读过的 commit」。
provenance:
  extracted: 0.87
  inferred: 0.1
  ambiguous: 0.03
base_confidence: 0.87
lifecycle: draft
lifecycle_changed: 2026-11-23
tier: supporting
---

# T3 Code 的 worktree → diff → PR 工作流

## 完整链路

1. 开 thread 时选 **workspace**（`mod+shift+x`）：项目文件夹或基于某分支/tag/commit 的新 worktree
2. agent 在隔离副本里改代码
3. 看 diff：默认只看**本 turn**的改动；要看全貌切到 branch comparison
4. 一键 commit / push / 开 PR（提交信息与 PR 描述可由改动生成）
5. 在 PR 页面处理 review、stack、merge

## diff 口径是最容易误解的点

「一个 turn 的 diff」会**排除** pull / merge / rebase 带进来的文件，除非该 turn 自己编辑、提交或解决过冲突。所以：

- 想确认「agent 到底改了什么」→ turn diff
- 想确认「这个分支相对 base 有什么」→ branch comparison
- 两者不等价，别互相替代

## Stacked PR

- PR 页面显示在 stack 中的层位，可跳转
- **Merge stack**：选中层 + 下方所有未合并层一起合，遵守分支保护与合并队列
- **Rebase stack**：自底向上改远端分支，不动本地 checkout；会改写历史并可能重启 CI
- 某层失败时，更早（下方）的层保留更新 —— 失败是局部的

## 合并的收敛设计

agent 只能用 T3 的 PR 工具合并**它最后读过的那次 commit**。这防止「读的时候是 A，合的时候已经是 B」的 TOCTOU 问题，是 vault 里 [[concepts/deterministic-agent-memory]] 同类的「以可验证引用代替模糊意图」思路。

## 平台差异

GitHub（`gh` 2.81+）、GitLab（`glab`）、Forgejo/Gitea（`fj`/`tea`）、Azure DevOps（`az` + 扩展）、GitCafe（`cafe`）、Cursor Origin（`origin`）；Bitbucket 无 CLI，靠 token / 环境变量。

## 代价

- worktree 占磁盘，必须开自动清理
- rebase stack 会改写远端历史，团队协作时需协调
- 多仓项目的 diff 按仓库分组，同名文件不会混

## 关联

- [[concepts/t3-code-project-thread-worktree-model]]
- [[sources/t3-code-docs-source-control]]
- [[concepts/deterministic-agent-memory]]
- [[synthesis/Research: T3 Code]]
