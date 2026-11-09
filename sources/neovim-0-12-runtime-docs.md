---
title: "Neovim 0.12 运行时文档 — vim.pack / vim.lsp / :Tutor"
category: sources
tags:
  - neovim
  - lua
  - plugin-manager
  - lsp
  - source
sources:
  - "https://github.com/neovim/neovim/blob/release-0.12/runtime/doc/pack.txt"
  - "https://github.com/neovim/neovim/blob/release-0.12/runtime/doc/news.txt"
  - "https://github.com/neovim/neovim/blob/release-0.12/runtime/doc/usr_01.txt"
source_url: "https://neovim.io/doc/user/"
created: "2026-11-09T09:08:52Z"
updated: "2026-11-09T09:08:52Z"
summary: "Neovim 0.12 官方运行时文档摘录：内置插件管理器 vim.pack（实验性、git 驱动、lockfile）、内置 LSP 配置 API vim.lsp.config/enable、以及 :Tutor 30 分钟交互教程的入口。"
provenance:
  extracted: 0.95
  inferred: 0.03
  ambiguous: 0.02
base_confidence: 0.62
lifecycle: draft
lifecycle_changed: "2026-11-09"
tier: core
---

# Neovim 0.12 运行时文档

来源：`runtime/doc/pack.txt`、`news.txt`、`usr_01.txt`（`release-0.12` 分支）。
版本基线：**v0.12.6**（2026-10-09 发布的最新 stable）。

## vim.pack — 内置插件管理器

`news.txt` 的 Notable changes 明确列出：「**Built-in plugin manager: |vim.pack|**」。文档原文：

> Install, update, and delete external plugins. **WARNING: It is still considered experimental**, yet should be stable enough for daily use.

### 工作方式（extracted）

- 只管理专用目录 `site/pack/core/opt`（data 标准路径下），该目录必须属于 `packpath`
- **用 Git 管理**，要求系统有 `git` 可执行文件
- 插件必须是 Git 仓库，版本按 semver 命名标签（`v1.2.0` 或 `1.2.0`，**不接受** `1.2` / `v1`）；也可以用分支名或 commit hash
- lockfile 在 `$XDG_CONFIG_HOME/nvim/nvim-pack-lock.json`，建议纳入版本控制；**不要手改**
- 假设该目录下的插件全部由 `vim.pack` 独占管理

### API（extracted）

```lua
vim.pack.add({
  'https://github.com/user/plugin1',
  { src = 'https://github.com/user/generic-name', name = 'plugin2' },
  { src = 'https://github.com/user/plugin3', version = vim.version.range('1.0') },
  { src = 'https://github.com/user/plugin4', version = 'main' },
})
-- add() 之后就可以直接 require
```

- `vim.pack.update()` 下载更新后在独立 tabpage 展示确认缓冲，`:write` 接受、丢弃则放弃
- 首次调用 `add()` 时会按 lockfile 把插件同步到指定 revision

### 它没有的东西 ^[inferred]

文档里没有出现 event/cmd/ft 级别的惰性加载、没有插件管理 UI（只有更新确认缓冲）、没有依赖解析。与 [[entities/lazy-nvim]] 的能力集差距主要在这里。

## vim.lsp.config / vim.lsp.enable

`lsp.txt` 给出的内置配置路径（0.11 起，0.12 延续）：

```lua
vim.lsp.config['lua_ls'] = { ... }
vim.lsp.enable('lua_ls')
```

- `vim.lsp.config()` 定义或修改配置，支持通配符 `'*'` 作为全局默认
- `vim.lsp.enable()` 为当前与未来的 buffer 激活
- 配置可以是静态的，也可以沿用运行时默认

## :Tutor

`usr_01.txt` 原文：

> Instead of reading the text (boring!) you can use `:Tutor` to learn your first Vim commands. This is a **30-minute tutorial** that teaches the most basic Vim functionality hands-on.

附带的两条导航习惯：
- `CTRL-]` 跳到光标下的帮助主题，`CTRL-O` 跳回
- `:set conceallevel=0` 可以显示帮助里被隐藏的 `|bars|` 标记

Vim 文档分两套：**User manual**（按任务组织，可通读）与 **Reference manual**（精确描述），两者用超链接互相跳转。

## 0.12 相对 0.11 的破坏性变更（节选，extracted）

与新手配置直接相关的：

- **诊断**：`vim.diagnostic.disable()` / `is_disabled()` 已移除；`vim.diagnostic.enable()` 的旧签名不再支持；`Opts.Status.format` 不再接受 severity→text 映射表
- **UI 事件**：`msg_show.bufwrite` / `msg_show.completion` 合并为 `msg_show.progress`；`msg_show.return_prompt` 不再发出
- **LSP**：JSON `null` 用 `vim.NIL` 表示，缺字段才是 `nil`

老教程里贴的 diagnostic 配置在新版本下会直接报错。

## Related

- [[concepts/neovim-plugin-manager-landscape]]
- [[concepts/neovim-lsp-and-treesitter-setup]]
- [[sources/nvim-treesitter-readme]]
