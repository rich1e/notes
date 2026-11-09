---
title: "kickstart.nvim README — 单文件起步配置"
category: sources
tags:
  - neovim
  - config
  - tutorial
  - source
sources:
  - "https://github.com/nvim-lua/kickstart.nvim"
source_url: "https://github.com/nvim-lua/kickstart.nvim"
created: "2026-11-09T09:08:52Z"
updated: "2026-11-09T09:08:52Z"
summary: "官方定位为 starting point 而非 distribution：单文件、全注释、只支持最新 stable/nightly；列出 git/make/ripgrep/fd/tree-sitter CLI/剪贴板等外部依赖与各平台配置路径。"
provenance:
  extracted: 0.93
  inferred: 0.05
  ambiguous: 0.02
base_confidence: 0.55
lifecycle: draft
lifecycle_changed: "2026-11-09"
tier: supporting
---

# kickstart.nvim README

- URL: <https://github.com/nvim-lua/kickstart.nvim>
- 组织: nvim-lua（Neovim 官方 GitHub 组织）

## 定位（extracted）

自我描述三词：**Small · Single-file · Completely Documented**。

> **NOT** a Neovim distribution, but instead a starting point for your configuration.

这句是它与 LazyVim 的分界线：kickstart 给你一份读得懂、可以整个改掉的配置；LazyVim 给你一套预装好的体系。

## 版本策略（extracted）

只针对 **latest stable** 与 **latest nightly**。README 明确要求先跑 `nvim --version` 确认版本不低于最新 stable。

写这份笔记时（2026-11-09）最新 stable 是 **v0.12.6**（2026-10-09 发布）^[inferred]。

## 外部依赖（extracted）

| 类别 | 依赖 |
|---|---|
| 基础工具 | `git`、`make`、`unzip`、C 编译器（`gcc`） |
| 搜索 | `ripgrep`、`fd-find` |
| 语法 | `tree-sitter` CLI |
| 剪贴板 | xclip / xsel / win32yank（按平台） |
| 字体 | Nerd Font（可选，设 `vim.g.have_nerd_font = true`） |
| 语言 | 按需：TypeScript 要 `npm`、Go 要 `go` 等 |

## 配置路径（extracted）

| 系统 | 路径 |
|---|---|
| Linux / macOS | `$XDG_CONFIG_HOME/nvim`、`~/.config/nvim` |
| Windows (cmd) | `%localappdata%\nvim\` |
| Windows (PowerShell) | `$env:LOCALAPPDATA\nvim\` |

## 安装方式（extracted）

推荐两种：

1. **Use this template** — 生成自己的仓库副本，自由修改
2. **Fork** — 便于从上游 fast-forward（配置放单独分支，`master` 跟随上游）

两种方式在 issue #1740 里有取舍讨论。

## 局限

- 单文件意味着所有配置集中在一个 `init.lua`，规模一大就该拆分 ^[inferred]。
- 只保证最新 stable/nightly，跟旧版本 Neovim 的兼容性不作承诺。

## Related

- [[concepts/neovim-config-layout]]
- [[entities/lazy-nvim]]
- [[sources/lazy-nvim-readme]]
