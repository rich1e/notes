---
title: Neovim 配置目录布局与 lazy.nvim 引导流程
category: concepts
tags:
  - neovim
  - config
  - lua
  - tooling
sources:
  - "sources/lazy-nvim-readme"
  - "sources/kickstart-nvim-readme"
created: "2026-11-09T09:08:52Z"
updated: "2026-12-21T07:51:47Z"
summary: 一套可维护的 lazy.nvim 配置长什么样：init.lua 只做引导，插件声明拆到 lua/plugins/*.lua，leader 必须在 lazy.setup 之前设置；配置在 stdpath('config')，插件在 stdpath('data')。
valid_from: 2026-11-09
provenance:
  extracted: 0.8
  inferred: 0.16
  ambiguous: 0.04
base_confidence: 0.75
lifecycle: draft
lifecycle_changed: "2026-11-09"
tier: core
relationships:
  - target: "[[entities/lazy-nvim]]"
    type: related_to
  - target: "[[concepts/neovim-plugin-manager-landscape]]"
    type: related_to
  - target: "[[synthesis/Research: Neovim 新手配置与使用]]"
    type: related_to

---

# Neovim 配置目录布局

## 两个基础路径

```lua
:echo stdpath('config')   -- 配置：~/.config/nvim（XDG_CONFIG_HOME 下）
:echo stdpath('data')     -- 数据：~/.local/share/nvim（插件装在这里）
```

- **配置目录**进版本控制（`init.lua` + `lua/`）
- **数据目录**不进版本控制，删掉只会重装插件，不会丢配置

## init.lua 只做三件事

```lua
-- 1) 引导：懒装 lazy.nvim 自身
local lazypath = vim.fn.stdpath("data") .. "/lazy/lazy.nvim"
if not (vim.uv or vim.loop).fs_stat(lazypath) then
  local repo = "https://github.com/folke/lazy.nvim.git"
  local out = vim.fn.system({ "git", "clone", "--filter=blob:none",
                              "--branch=stable", repo, lazypath })
  if vim.v.shell_error ~= 0 then
    vim.api.nvim_echo({ { "Failed to clone lazy.nvim:\n", "ErrorMsg" },
                        { out, "WarningMsg" } }, true, {})
    vim.fn.getchar()
    os.exit(1)
  end
end
vim.opt.rtp:prepend(lazypath)

-- 2) 设置 leader —— 必须在 lazy.setup 之前
vim.g.mapleader = " "
vim.g.maplocalleader = "\\"

-- 3) 交给子模块
require("config.lazy")
```

关键点：

- **半克隆**（`--filter=blob:none`）是 lazy.nvim 推荐的克隆方式，配合它的按需取用
- 引导逻辑写成「文件不存在才 clone」，所以第一次启动会自动装好，之后是空转
- `vim.uv` 与 `vim.loop` 二选一是为了兼容新旧 Neovim

## leader 的顺序陷阱

> Make sure to setup `mapleader` and `maplocalleader` **before** loading lazy.nvim so that mappings are correct.

如果 leader 在 `require("lazy").setup()` 之后才设置，所有插件里用 `<leader>` 定义的键位会按**旧 leader**（默认 `\`）解析，表现为「键位莫名其妙不生效」^[inferred]。

## 推荐目录结构

```
~/.config/nvim/
├── init.lua                  # 引导 + leader + require("config.lazy")
├── lua/
│   ├── config/
│   │   ├── lazy.lua          # require("lazy").setup({...})
│   │   ├── options.lua       # vim.opt.*
│   │   ├── keymaps.lua       # 全局键位
│   │   └── autocmds.lua
│   └── plugins/
│       ├── lsp.lua           # 每个文件 = 一组相关插件
│       ├── ui.lua
│       └── editor.lua
└── lazy-lock.json            # 提交进 git
```

`lua/config/lazy.lua`：

```lua
require("lazy").setup({
  spec = {
    { import = "plugins" },   -- 自动加载 lua/plugins/ 下所有文件
  },
  install = { colorscheme = { "habamax" } },
})
```

`import = "plugins"` 是 lazy 的约定：`lua/plugins/` 里每个 `.lua` 文件返回一个 spec（或 spec 列表），无需手动 require。

## 插件的两种写法

```lua
-- 最简：只要装
{ "nvim-lua/plenary.nvim" }

-- 带配置：opts 会被传给插件自己的 setup()
{
  "nvim-telescope/telescope.nvim",
  dependencies = { "nvim-lua/plenary.nvim" },
  cmd = "Telescope",              -- 惰性加载触发条件
  opts = { defaults = { layout_strategy = "vertical" } },
}
```

`opts` 是 lazy.nvim 的核心约定：它会自动 `require(plugin).setup(opts)`，所以绝大多数插件不需要你写 `config = function()`。

**例外**：插件没有 `setup()`（如 nvim-treesitter main 分支），或需要执行命令式逻辑时，才用 `config = function()` ^[inferred]。

## 坑清单

1. **leader 顺序** — 见上，最高频的「键位不生效」原因
2. **`lazy = false` 是必须的** — nvim-treesitter 明确不支持惰性加载
3. **`build = ':TSUpdate'`** — treesitter 升级插件时必须同步升级解析器，交给 build 钩子自动化
4. **lockfile 要提交** — `lazy-lock.json` 是复现环境的唯一依据
5. **`opts` 与 `config` 不要同时写** — 同时写时 `config` 优先，`opts` 被忽略 ^[inferred]

## Related

- [[entities/lazy-nvim]]
- [[concepts/neovim-plugin-manager-landscape]]
- [[sources/kickstart-nvim-readme]] — 单文件版本，先把这套结构拆掉再理解
- [[synthesis/Research: Neovim 新手配置与使用]] — 两轮研究的合成：起步路径与决策点
