---
title: Neovim 插件管理器选型 — lazy.nvim / vim.pack / 发行版
category: concepts
tags:
  - neovim
  - plugin-manager
  - lua
  - tooling
sources:
  - "sources/lazy-nvim-readme"
  - "sources/neovim-0-12-runtime-docs"
  - "sources/kickstart-nvim-readme"
created: "2026-11-09T09:08:52Z"
updated: "2026-12-21T07:51:47Z"
summary: 2026 年 Neovim 新手的三个实际选项：内置实验性的 vim.pack、生态默认的 lazy.nvim、开箱即用的发行版（LazyVim）；三者互斥且不能混用，选择取决于想要控制权还是想要成品。
valid_from: 2026-11-09
provenance:
  extracted: 0.72
  inferred: 0.24
  ambiguous: 0.04
base_confidence: 0.78
lifecycle: draft
lifecycle_changed: "2026-11-09"
tier: core
relationships:
  - target: "[[entities/lazy-nvim]]"
    type: related_to
  - target: "[[concepts/neovim-config-layout]]"
    type: related_to
  - target: "[[synthesis/Research: Neovim 新手配置与使用]]"
    type: related_to
---

# Neovim 插件管理器选型

## 问题的变化

2024 年及以前问「用哪个插件管理器」，答案是 packer / vim-plug / lazy.nvim 的比较。到 Neovim **0.12**，`vim.pack` 作为**内置**插件管理器进入主线，问题变成了三个层次：

```
要不要插件管理器？
  ├─ 不装：原生 packages（pack/*/start,pack/*/opt + :packadd）
  ├─ 内置：vim.pack（0.12+，实验性）
  └─ 第三方：lazy.nvim（生态默认）
要不要成品？
  ├─ 要：发行版 LazyVim（预装并配置好一套）
  └─ 不要：kickstart.nvim（单文件起步模板）
```

## 三者对照

| | `vim.pack` | `lazy.nvim` | LazyVim |
|---|---|---|---|
| 性质 | Neovim 内置 | 第三方插件管理器 | 发行版（建在 lazy.nvim 上） |
| 版本要求 | **0.12+** | **0.8+**（实际受插件抬到 0.12） | **0.11.2+** |
| 成熟度 | 官方标注 **experimental** | 生产使用多年 | 生产使用多年 |
| 惰性加载 | 无 ^[inferred] | event / cmd / ft / keys / module 五种 | 继承 lazy |
| lockfile | `nvim-pack-lock.json` | `lazy-lock.json` | 同 lazy |
| 管理 UI | 仅更新确认缓冲 | `:Lazy` 全功能界面 | 同 lazy |
| Obsidian 式「开箱可用」 | 否 | 否 | **是** |

## 选择建议

**新手想要尽快能用 → LazyVim。** 它把 LSP、补全、treesitter、文件浏览、git 全部配好，代价是先接受一套别人的约定，之后再学怎么覆盖。

**新手想边学边建 → kickstart.nvim + lazy.nvim。** 单文件、全注释，改一行看一行效果。这是我们更推荐的路径：出问题时你知道配置长什么样 ^[inferred]。

**想要最少依赖 → vim.pack。** 适合插件数量不多、愿意读文档、接受实验性接口的场景。它的 lockfile 设计其实比 lazy 更简单直白。

**不建议混用。** lazy.nvim 会设置 `vim.go.loadplugins = false` 接管整个启动序列，`vim.pack` 依赖的 `pack/*/opt` 原生加载机制因此不再参与。两者共存的结果是行为不确定 ^[inferred]。

## 一个容易忽略的前置条件

插件管理器本身不决定能装什么。**实际门槛由插件抬起来**：

- nvim-treesitter（main 分支）要 **Neovim 0.12+** 和 `tree-sitter` CLI 0.26.1+
- LazyVim 要 **0.11.2+**
- 补全引擎 blink.cmp 要 `curl`

所以「lazy.nvim 说支持 0.8」不代表你的配置能在 0.8 上跑起来。写笔记时最新 stable 是 **v0.12.6**，直接用它起步最省事。

## Related

- [[entities/lazy-nvim]] — 第三方路线的核心工具
- [[concepts/neovim-config-layout]] — 选定之后目录怎么摆
- [[sources/neovim-0-12-runtime-docs]] — vim.pack 的官方定义
- [[synthesis/Research: Neovim 新手配置与使用]] — 两轮研究的合成：插件管理器三选一 / leader 顺序 / treesitter 现状
