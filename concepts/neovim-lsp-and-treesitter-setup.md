---
title: Neovim LSP 与 tree-sitter 的三层结构
category: concepts
tags:
  - neovim
  - lsp
  - treesitter
  - tooling
sources:
  - "sources/neovim-0-12-runtime-docs"
  - "sources/nvim-treesitter-readme"
created: "2026-11-09T09:08:52Z"
updated: "2026-12-21T07:51:47Z"
summary: LSP 在 Neovim 里是三件独立的事——内置客户端负责协议、nvim-lspconfig 提供各语言服务器配置、mason 负责装二进制；tree-sitter 提供语法高亮与结构化编辑，但 main 分支是重写版且不支持惰性加载。
valid_from: 2026-11-09
provenance:
  extracted: 0.78
  inferred: 0.18
  ambiguous: 0.04
base_confidence: 0.75
lifecycle: draft
lifecycle_changed: "2026-11-09"
tier: core
relationships:
  - target: "[[entities/mason-nvim]]"
    type: related_to
  - target: "[[concepts/neovim-config-layout]]"
    type: related_to
  - target: "[[synthesis/Research: Neovim 新手配置与使用]]"
    type: related_to

---

# Neovim LSP 与 tree-sitter 的三层结构

## LSP 不是一件事，是三件

新手最常见的误解：以为装了 `nvim-lspconfig` 就有补全和跳转。实际上三者职责不同：

| 层 | 谁 | 干什么 | 缺了会怎样 |
|---|---|---|---|
| **协议客户端** | Neovim 内置 `vim.lsp` | 与 server 通信、发诊断 | 完全没有 LSP |
| **配置库** | `nvim-lspconfig` | 各语言 server 的默认启动参数、文件类型映射 | 要自己写每个 server 的 `cmd`/`root_dir` |
| **二进制安装器** | `mason.nvim` | 下载 server 本体（lua-language-server、pyright…） | 要手动用系统包管理器装 |

装好三层之后，链路是：**mason 装二进制 → lspconfig 提供配置 → 内置客户端启动它**。

## 0.11+ 的内置配置 API

```lua
vim.lsp.config['lua_ls'] = {
  settings = { Lua = { diagnostics = { globals = { 'vim' } } } },
}
vim.lsp.enable('lua_ls')
```

- `vim.lsp.config()` 定义/修改配置，支持 `'*'` 做全局默认
- `vim.lsp.enable()` 为当前和未来 buffer 激活
- 0.12 起 LSP 消息里的 JSON `null` 用 `vim.NIL` 表示，缺字段才是 `nil` —— 判空写法会和旧教程不同

`nvim-lspconfig` 在 0.11 之后已经转成「提供 `lsp/*.lua` 配置文件」的形态，由内置的 `vim.lsp.enable()` 消费 ^[inferred]。所以「还要不要装 lspconfig」的答案是要，但用法从 `require('lspconfig').xxx.setup{}` 变成了配置数据的来源。

## mason 的接线方式

mason 把自己管理的 `bin/` 目录加进 Neovim 的 PATH，所以 LSP server、linter、formatter 装完即可被内置客户端和其他插件直接调用。

它与 lspconfig 的连接需要一层胶水（`mason-lspconfig.nvim`），负责「mason 里装了哪些 → 自动 enable 哪些」。没有这层，两边各装各的、互不知道 ^[inferred]。

## tree-sitter：另一个维度

tree-sitter 不提供 LSP 功能，它提供**语法树**：更准的高亮、更可靠的选择与折叠、结构化文本对象。

2026 年的关键事实：

| 项 | 状态 |
|---|---|
| `main` 分支 | **完整重写**，要求 Neovim **0.12+** |
| `master` 分支 | 已锁定，仅为 Nvim **0.11** 兼容保留 |
| `tree-sitter` CLI | **0.26.1+**，必须用系统包管理器装，**不能用 npm** |
| 其他依赖 | `tar`、`curl`、C 编译器 |
| 惰性加载 | **不支持**，必须 `lazy = false` |
| 升级 | 插件升级后要 `:TSUpdate` 同步所有解析器 |

推荐的声明方式：

```lua
{
  'nvim-treesitter/nvim-treesitter',
  lazy = false,
  build = ':TSUpdate',
}
```

## 新手最容易踩的五件事

1. **照着 2024 年的教程配 treesitter** — 教的是 master，装到 main 上不工作
2. **以为装了 lspconfig 就有 server** — 缺 mason，`:LspInfo` 会显示零个 client
3. **把 treesitter 设成惰性加载** — 官方明说不支持，会出现「打开文件没高亮」
4. **升级插件不跑 `:TSUpdate`** — 解析器与插件版本不匹配，报错指向解析器而非配置
5. **照抄旧版 diagnostic 配置** — 0.12 移除了 `vim.diagnostic.disable()`，`Opts.Status.format` 也不再接受 severity 映射表

## Related

- [[entities/mason-nvim]]
- [[concepts/neovim-config-layout]]
- [[sources/nvim-treesitter-readme]]
- [[sources/neovim-0-12-runtime-docs]]
- [[synthesis/Research: Neovim 新手配置与使用]] — 两轮研究的合成：treesitter main 分支重写的现状判断
