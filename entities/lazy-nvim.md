---
title: lazy.nvim — Neovim 插件管理器
category: entities
tags:
  - neovim
  - plugin-manager
  - lua
  - open-source
sources:
  - "https://github.com/folke/lazy.nvim"
  - "https://lazy.folke.io/usage"
created: "2026-11-09T09:08:52Z"
updated: "2026-11-09T09:08:52Z"
summary: folke 写的 Neovim 插件管理器，以半克隆、惰性加载、lockfile 和接管启动序列为核心设计；LazyVim 发行版建在它之上，是 2026 年第三方路线的默认选择。
valid_from: 2026-11-09
provenance:
  extracted: 0.85
  inferred: 0.12
  ambiguous: 0.03
base_confidence: 0.55
lifecycle: draft
lifecycle_changed: "2026-11-09"
tier: supporting
relationships:
  - target: "[[concepts/neovim-plugin-manager-landscape]]"
    type: related_to
  - target: "[[concepts/neovim-config-layout]]"
    type: related_to
---

# lazy.nvim

- 仓库: <https://github.com/folke/lazy.nvim>
- 文档: <https://lazy.folke.io/>
- 作者: folke（同时也是 tokyonight、trouble.nvim、LazyVim 的作者）

## 一句话

「A modern plugin manager for Neovim」——管插件，不管编辑器体验；后者是 LazyVim 的事。

## 设计选择

| 选择 | 含义 |
|---|---|
| **不用 Neovim packages** | 直接设 `vim.go.loadplugins = false`，自己接管启动第 10 步 |
| **半克隆** | `--filter=blob:none`，按需取对象，安装快、磁盘省 |
| **lockfile** | `lazy-lock.json`，提交进 git 才能复现环境 |
| **惰性加载** | `event` / `cmd` / `ft` / `keys` / `module` 五种触发 |
| **`opts` 约定** | 自动 `require(p).setup(opts)`，省掉大量样板 |

## 要求

Neovim **>= 0.8.0**（LuaJIT 构建）、Git **>= 2.19.0**。Nerd Font 与 luarocks 可选。

数字上的下限没有实际意义：现代插件会把真实门槛抬到 0.12。

## 生态位置

```
Neovim 内置 vim.pack ──── 实验性，无惰性加载
lazy.nvim ──────────────── 第三方管理器（本体）
   └─ LazyVim ──────────── 发行版：预装并配置好一整套
   └─ kickstart.nvim ───── 起步模板：单文件、全注释
```

## 常用操作

```
:Lazy            打开界面
:Lazy sync       装 + 清 + 更新
:Lazy restore    回滚到 lockfile
:Lazy profile    启动耗时
```

批量：`nvim --headless "+Lazy! sync" +qa`

## Related

- [[concepts/neovim-plugin-manager-landscape]]
- [[concepts/neovim-config-layout]]
- [[sources/lazy-nvim-readme]]
