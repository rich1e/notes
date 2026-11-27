---
title: T3 Code GitHub README
category: sources
tags: [t3-code, ai-agents, open-source, github]
sources:
  - "https://github.com/pingdotgg/t3code"
source_url: "https://github.com/pingdotgg/t3code"
created: 2026-11-23T09:41:41Z
updated: 2026-11-23T09:41:41Z
summary: >-
  pingdotgg/t3code 的 README：agent 支持矩阵（11 类）、跨平台安装命令、远程访问与文档目录，
  是比官网更新的一手来源。
provenance:
  extracted: 0.88
  inferred: 0.09
  ambiguous: 0.03
base_confidence: 0.88
lifecycle: draft
lifecycle_changed: 2026-11-23
tier: supporting
---

# T3 Code GitHub README

## URL

https://github.com/pingdotgg/t3code

## 核心陈述

MIT 开源的 agent 控制平面：agent 在**本机**运行，T3 Code 提供统一界面，从桌面、网页或手机控制。不自售 token，只驱动你已登录的 agent。

## 支持的 agent（README 版，比官网全）

Claude Code、Codex、Cursor、OpenCode、Grok Build、Antigravity、Kiro、Pi、Muse Code、fx，以及**任意 ACP 兼容 agent**。至少要有其中一个已安装并登录（如 `claude auth login`、`codex login`）。

## 核心概念（README 隐含）

- 会话叫 **thread**，可在同一 thread 内切换模型
- 一个 **server** 支撑所有客户端，各端看到同一批 thread
- 每个 thread 可跑在**独立 git worktree** 里；review diff 后可一键 commit / push / 开 PR

## 安装矩阵

- 桌面：t3.codes 下载，或 macOS `brew install --cask t3-code`、Windows `winget install T3Tools.T3Code` / `scoop install extras/t3code`、Arch `yay -S t3code-bin`、Nix、Debian/Ubuntu `.deb`
- CLI：`curl -fsSL https://t3.codes/install.sh | sh`
- Windows PowerShell：`irm https://t3.codes/install.ps1 | iex`
- 免安装：`npx t3@latest`
- 手机：App Store / Google Play

## 远程访问

三种路径：本机局域网、Tailscale、T3 Connect。详见 `docs/user/remote-access.md`（本 vault 摘录见 [[sources/t3-code-docs-remote-access]]）。

## README 给出的文档目录

`docs/README.md` 为索引，用户向文档包括：install、providers-acp、remote-access、permission-modes、source-control、outside-agents、faq；运维向包括 development runbook 与 architecture overview。

## 与官网的差异

| 项 | 官网 | README |
|---|---|---|
| agent 数量 | 6 | 11 + ACP |
| Grok 名称 | Grok CLI | Grok Build |
| 文档指引 | 无 | 完整 docs/ 目录 |

这类不一致说明官网更新滞后于仓库 ^[inferred]。

## 关联

- [[sources/t3-code-official-site]]
- [[sources/t3-code-docs-install]]
- [[entities/t3-code]]
- [[synthesis/Research: T3 Code]]
