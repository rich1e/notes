---
title: "lazy.nvim README — 特性、要求与启动序列"
category: sources
tags:
  - neovim
  - plugin-manager
  - lua
  - source
sources:
  - "https://github.com/folke/lazy.nvim"
source_url: "https://github.com/folke/lazy.nvim"
created: "2026-11-09T09:08:52Z"
updated: "2026-11-09T09:08:52Z"
summary: "folke 的 Neovim 插件管理器官方 README：17 项特性（自动缓存/惰性加载/lockfile/半克隆）、要求 Nvim>=0.8 + Git>=2.19，以及它接管整个启动序列、禁用 Neovim 原生包加载的事实。"
provenance:
  extracted: 0.94
  inferred: 0.04
  ambiguous: 0.02
base_confidence: 0.55
lifecycle: draft
lifecycle_changed: "2026-11-09"
tier: supporting
---

# lazy.nvim README

- URL: <https://github.com/folke/lazy.nvim>
- 文档站: <https://lazy.folke.io/>
- 作者: folke（folke/tokyonight、trouble.nvim、LazyVim 同一作者）

## 定位

「A modern plugin manager for Neovim」——不是发行版，是插件管理器。LazyVim 建在它之上。

## 要求（extracted）

| 项 | 要求 | 说明 |
|---|---|---|
| Neovim | **>= 0.8.0** | 必须用 LuaJIT 构建 |
| Git | **>= 2.19.0** | 半克隆（partial clone）依赖它 |
| Nerd Font | 可选 | 只影响图标显示 |
| luarocks | 可选 | 装 rockspec 用；删掉 `opts.pkg.sources` 里的 `rockspec` 可禁用 |

**注意这个下限是 0.8**，但现代插件（treesitter main 分支要 0.12、LazyVim 要 0.11.2）会把实际门槛抬得更高。

## 核心特性（extracted）

- 自动缓存 + Lua 模块字节码编译 → 快启动
- **半克隆**而非浅克隆
- 惰性加载四种触发：Lua 模块引用、`event`、`cmd`、`ft`、键位映射
- 启动前自动安装缺失插件
- 异步执行
- 多文件配置（`spec` 可分目录）
- 自动为没有 vimdoc 的插件生成 helptags
- `lazy-lock.json` lockfile
- 自动检查更新
- 支持 commit / branch / tag / 完整 Semver
- 状态栏组件显示待更新数
- 自动惰性加载 colorscheme

## 关键机制：接管启动序列（extracted）

lazy.nvim **不使用 Neovim 的 packages 机制**，并且直接**关闭**原生插件加载：

```lua
vim.go.loadplugins = false
```

它自己执行 Neovim 初始化流程的第 10 步（`starting.txt` 的 Initialization）：

1. 执行所有插件的 `init()`
2. 加载 `lazy = false` 的插件（source `/plugin` 与 `/ftdetect`，`/after` 暂不处理）
3. source rtp 里所有 `/plugin` 和 `/ftdetect`（排除 `/after`）
4. source 所有 `/after/plugin`（含插件的 `/after`）

runtime 目录内一律按字母序 source。

> **推论**：`vim.pack` 与 lazy.nvim 不能共存——前者写 `pack/*/opt`，后者把原生加载整个关掉。选了 lazy 就意味着原生包机制不参与 ^[inferred]。

## 常用命令（extracted）

| 命令 | 作用 |
|---|---|
| `:Lazy` | 打开管理界面，`<?>` 看键位 |
| `:Lazy sync` | install + clean + update |
| `:Lazy update` | 更新并写 lockfile |
| `:Lazy restore` | 回滚到 lockfile 状态 |
| `:Lazy profile` | 启动耗时分析 |
| `:Lazy debug` | 调试信息 |
| `:Lazy health` | 等价 `:checkhealth lazy` |

命令行批量操作：`nvim --headless "+Lazy! sync" +qa`（所有子命令都支持 `!` 表示等待完成）。

## 局限

- 接管启动过程意味着它和任何依赖 Neovim 原生 `packadd` 的插件/配置存在耦合风险 ^[inferred]。
- README 不解释 `spec` 的具体写法，需要另看 lazy.folke.io。

## Related

- [[entities/lazy-nvim]]
- [[concepts/neovim-config-layout]]
- [[sources/kickstart-nvim-readme]] — 用 lazy.nvim 写的单文件教学配置
