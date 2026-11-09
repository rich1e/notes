---
title: mason.nvim — Neovim 外部工具包管理器
category: entities
tags:
  - neovim
  - lsp
  - tooling
  - open-source
sources:
  - "https://github.com/mason-org/mason.nvim"
created: "2026-11-09T09:08:52Z"
updated: "2026-11-09T09:08:52Z"
summary: 可移植的 Neovim 包管理器，统一安装 LSP / DAP / linter / formatter 二进制；包装在 Neovim data 目录，可执行文件软链到单一 bin/ 并自动加入 PATH。
valid_from: 2026-11-09
provenance:
  extracted: 0.9
  inferred: 0.08
  ambiguous: 0.02
base_confidence: 0.55
lifecycle: draft
lifecycle_changed: "2026-11-09"
tier: supporting
relationships:
  - target: "[[concepts/neovim-lsp-and-treesitter-setup]]"
    type: related_to
---

# mason.nvim

- 仓库: <https://github.com/mason-org/mason.nvim>
- 包清单: <https://mason-registry.dev/registry/list>
- 当前版本: v2.3.1

## 一句话

「Portable package manager for Neovim that runs everywhere Neovim runs」——装的是**外部工具**（LSP server、DAP server、linter、formatter），不是 Neovim 插件。

## 机制

1. 包安装在 Neovim 的 data 目录（`stdpath('data')`）
2. 可执行文件**软链到单一 `bin/` 目录**
3. setup 时把这个 `bin/` 加进 Neovim 的 PATH
4. 于是内置 LSP 客户端、shell、`:!` 命令、其他插件都能直接调用

**它不管配置**。server 装好了，还得有 `vim.lsp.config` 或 `nvim-lspconfig` 告诉 Neovim 怎么启动它。

## 跨平台

Linux / macOS / Windows 一套接口，这是它相对「各平台用自己的包管理器」的主要优势。外部依赖很少。

## 与 lspconfig 的连接

mason 知道「装了什么」，lspconfig 知道「怎么配」，两边需要 `mason-lspconfig.nvim` 做桥接，把已安装的 server 自动 enable。

## Related

- [[concepts/neovim-lsp-and-treesitter-setup]]
- [[entities/lazy-nvim]]
