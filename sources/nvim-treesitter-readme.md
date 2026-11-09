---
title: "nvim-treesitter README — main 分支重写与安装要求"
category: sources
tags:
  - neovim
  - treesitter
  - syntax
  - source
sources:
  - "https://github.com/nvim-treesitter/nvim-treesitter"
source_url: "https://github.com/nvim-treesitter/nvim-treesitter"
created: "2026-11-09T09:08:52Z"
updated: "2026-11-09T09:08:52Z"
summary: "main 分支是一次不兼容重写，要求 Neovim 0.12+、tree-sitter-cli 0.26.1+（非 npm 安装）、tar/curl 与 C 编译器；master 分支已锁定仅供 Nvim 0.11 兼容，且该插件不支持惰性加载。"
provenance:
  extracted: 0.94
  inferred: 0.04
  ambiguous: 0.02
base_confidence: 0.55
lifecycle: draft
lifecycle_changed: "2026-11-09"
tier: supporting
---

# nvim-treesitter README

- URL: <https://github.com/nvim-treesitter/nvim-treesitter>

## 定位（extracted）

插件提供三件事：

1. 安装 / 更新 / 移除 **tree-sitter 解析器**的函数
2. 一套 **queries**，用来开启 Neovim 内置的 tree-sitter 能力
3. 新特性的**试验场**——先把成熟特性养在这里，再往上游 Neovim 推

## 最重要的警告（extracted）

> This is a **full, incompatible, rewrite**: Treat this as a different plugin you need to set up from scratch.

- **main 分支**：重写版，要求 **Neovim 0.12.0+**
- **master 分支**：已锁定，只为兼容 **Nvim 0.11** 保留

绝大多数 2025 年之前的教程教的是 master 的配置方式，照抄到 main 上不会工作 ^[inferred]。

## 环境要求（extracted）

| 依赖 | 要求 |
|---|---|
| Neovim | **0.12.0+** |
| `tar`、`curl` | 必须在 PATH 里 |
| `tree-sitter` CLI | **0.26.1+**，用系统包管理器装，**不要用 npm** |
| C 编译器 | 编译解析器用 |

支持策略：只保证 **最新 stable** 与 **最新 nightly**。

## 版本同步约束（extracted）

> This plugin is only guaranteed to work with specific versions of language parsers (as specified in the `parser.lua` table).

**升级插件时必须同步把所有解析器升到最新**（`:TSUpdate`），否则解析器与插件版本不匹配。README 明确建议自动化这一步：

```lua
{
  'nvim-treesitter/nvim-treesitter',
  lazy = false,
  build = ':TSUpdate',
}
```

## 关键限制（extracted）

> **This plugin does not support lazy-loading.**

必须 `lazy = false`。这与 "装什么都要惰性加载" 的直觉冲突，是新手常踩的坑。

## Related

- [[concepts/neovim-lsp-and-treesitter-setup]]
- [[sources/neovim-0-12-runtime-docs]]
- [[entities/lazy-nvim]]
