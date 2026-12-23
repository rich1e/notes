---
title: >-
  Research: chezmoi
category: synthesis
tags: [chezmoi, dotfiles, tools, research, synthesis]
sources:
  - "https://www.chezmoi.io/"
  - "https://www.chezmoi.io/reference/concepts/"
  - "https://www.chezmoi.io/reference/source-state-attributes/"
  - "https://www.chezmoi.io/user-guide/templating/"
  - "https://www.chezmoi.io/reference/commands/diff/"
  - "https://www.chezmoi.io/comparison-table/"
  - "https://www.chezmoi.io/developer-guide/architecture/"
  - "https://github.com/twpayne/chezmoi"
  - "https://github.com/twpayne/chezmoi/discussions/2673"
created: 2026-07-25T02:27:13Z
updated: 2026-12-23T10:00:35Z
summary: >-
  chezmoi 3 轮研究综合：source / target / destination 三态模型 + 18 个属性前缀 + Go 模板（text/template + sprig）差异化 + age/GPG/git-crypt/transcrypt 加密 + run_* 脚本 + 单命令跨机同步。
provenance:
  extracted: 0.85
  inferred: 0.10
  ambiguous: 0.05
base_confidence: 0.85
lifecycle: reviewed
tier: supporting
lifecycle_changed: "2026-12-23"
lifecycle_reason: "对照 chezmoi.io 首页、concepts、source-state-attributes、templating、diff 命令、comparison-table、architecture 与仓库 releases/讨论帖 #2673 重写；修正属性前缀数（17 → 18）、版本（2.71.1 → 2.75.0）、stars 与 commits，并推翻三条「官方缺乏文档」的断言"
---

# Research: chezmoi

## Overview

chezmoi 是一个**中段定位**的 dotfile 管理工具：相比裸 git + symlink（流派 1）和 GNU Stow（流派 2 镜像），它引入三态模型 + 命名作元数据 + 模板化差异化 + 内置加密 + 脚本扩展；相比 Nix home-manager（流派 4 系统声明），它不绑定 OS，单 Go 二进制分发。核心卖点是**一套工具覆盖跨平台 + 多机 + 机密文件**这三大痛点。

仓库由 Tom Payne (twpayne) 维护，2018-11-12 创建，MIT 许可，Go 实现。官网首页写明最新版本是 2.75.0（v2.75.0 于 2026-12-09 发布）；GitHub 显示 22,665 stars、6,076 commits、711 forks（as of 2026-12-23）。分发形态是单个静态链接二进制，无运行时依赖（连 git 和 Python 都不需要），不需要 root，支持所有主流操作系统。

## Key Findings

1. **三态模型是 chezmoi 的核心抽象**——官方术语是 source state / target state / destination state：源目录（默认 `~/.local/share/chezmoi`）里的 source state，加上 config file（默认 `~/.config/chezmoi/chezmoi.toml`）和 destination state，计算出 target state；target state 除了普通文件和目录，还可能包含 symlink、要执行的脚本和要删除的 target。`chezmoi diff` 打印的是 target state 与 destination state 的差异。[[concepts/chezmoi-three-state-model]]
2. **命名即元数据**：18 个属性前缀 + 2 个后缀（as of 2026-12-23）直接编进文件名。前缀是 after_ / before_ / create_ / dot_ / empty_ / encrypted_ / external_ / exact_ / executable_ / literal_ / modify_ / once_ / onchange_ / private_ / readonly_ / remove_ / run_ / symlink_；后缀是 `.literal` 与 `.tmpl`。不同 target type 允许的前缀与顺序不同（Directory：remove_ → external_ → exact_ → private_ → readonly_ → dot_；Regular file：encrypted_ → private_ → readonly_ → empty_ → executable_ → dot_；Script：run_ → once_ 或 onchange_ → before_ 或 after_）。`literal_` 前缀与 `.literal` 后缀会停止属性解析，让本来会冲突的文件名也能表示。[[concepts/chezmoi-attribute-prefixes]] [[references/chezmoi-source-state-attributes]]
3. **Go 模板 + sprig** 是差异化机制的核心——`.tmpl` 后缀触发渲染，变量来自内置 `.chezmoi.*` + `.chezmoidata.*` 文件 + config 的 `data` 段。模板函数除通用工具（glob、jq、fromJson、toToml、shellQuote、includeTemplate 等）外，还有 GitHub 函数、Init 函数与 JSONC 函数（v2.75.0 新增 parseJsonc / patchJsonc / formatJsonc 与 *ValueAtPathJsonc）。[[concepts/chezmoi-templating]] [[references/chezmoi-templating-guide]]
4. **加密与机密是模板的运行时依赖**：密码管理器以模板函数形式查询，覆盖 1Password、AWS Secrets Manager、Azure Key Vault、Bitwarden、Dashlane、Doppler、ejson、gopass、KeePassXC、Keyring、Keeper、LastPass、pass、Passhole、Proton Pass、Vault 以及通用 secret / secretJSON。本地文件加密官方列四种：age、gpg、git-crypt、transcrypt；v2.75.0 起默认使用后量子 age 加密。[[references/chezmoi-official-site]]
5. **四动词工作流**（`add`/`edit`/`diff`/`apply`）+ `update` 封装跨机同步 + `init --apply` 封装新机引导，是大多数用户日常接触面。[[concepts/chezmoi-workflow]] [[references/chezmoi-workflow-discussion]]
6. **架构选择：中段复杂度**——比 Stow 复杂（多了模板/加密/脚本层），但比 Nix home-manager 简单（不绑 OS，不需 Nix 安装）。单二进制静态链接，无运行时依赖。[[concepts/dotfile-manager]]

## Core Concepts

- [[concepts/dotfile-manager]] — 五大流派总览（裸 git / 镜像 / chezmoi 类 / 系统级 / 云同步）
- [[concepts/chezmoi-three-state-model]] — 源态/目标态/实际态三态协调
- [[concepts/chezmoi-attribute-prefixes]] — 命名作元数据的设计哲学
- [[concepts/chezmoi-templating]] — Go 模板 + sprig 差异化
- [[concepts/chezmoi-workflow]] — add/edit/diff/apply 四动词 + update/init 高级封装

## Entities & Tools

- [[entities/chezmoi]] — 主体：Tom Payne 维护，Go 实现，单二进制，MIT
- [[entities/gnu-stow]] — 对照：镜像 + symlink 流派的最简代表
- （隐含对照：Dotbot、YADM、rcm、homeshick、Nix home-manager——本次研究未深入）

## 官方对比表与架构文档（本次刷新新增核实）

- **官方 comparison table 存在**：对比 chezmoi 与 dotbot / rcm / vcsh / yadm / bare git（不含 homeshick），维度覆盖分发形态、Windows 支持、是否需要 root、dotfiles 是文件还是 symlink、私有文件、整文件加密、密码管理器集成、机器间差异（模板）、externals、run once 脚本、archive 导入导出、实现语言（Go / Python / bash / POSIX Shell / Bash / C）
- **官方 architecture 文档存在**：公开 `assets/chezmoi.io/docs/`（文档单一来源，网站与 help text 都由它生成）、`internal/chezmoi/`（核心）、`internal/cmd/`（命令）、`internal/cmd/testdata/scripts/`（testscript 端到端测试）
- **持久状态**：两级 key-value `map[Bucket]map[Key]Value`；`run_once_` 靠 scriptState bucket 里脚本内容的 SHA256 判断是否跑过，`run_onchange_` 靠 entryState bucket 里 target 名 + 内容 SHA256 判断是否重跑
- **抽象层**：加密走 Encryption 接口（AGEEncryption / GPGEncryption）；系统交互走 System 接口，`--debug` 与 `--dry-run` 分别是 RealSystem 外面套 DebugSystem / DryRunSystem
- **CI 覆盖**：Linux、macOS、Windows、FreeBSD

## Contradictions & Open Questions

1. **GPG vs age**：官方同时支持 age / gpg / git-crypt / transcrypt，v2.75.0 把默认切到后量子 age；选哪个取决于密钥管理的心智负担，官方没有「唯一正确」结论
2. **源态 vs 目标态的关系**：chezmoi 用 `chezmoi edit` 改源态后 apply 到目标；Stow 用户习惯直接编辑目标（符号链接）。这是真实的设计差异而非矛盾（Stow 侧本轮未重新取证）
3. **source state 配置碎片化**：v3 讨论帖（#2673）把「把 `.chezmoiexternal` / `.chezmoiignore` / `.chezmoiremove` 合并成单一 config file」列为想法之一，社区另有人提议改成默认全忽略；v3 是否做未定，原文是 may or may not happen
4. **v3 时间尺度**：v1→v2 内部重写（#654）花了近一年日历时间，v2→v3 预计同量级
5. **homeshick 不在官方对比表里**：官方表只覆盖 dotbot / rcm / vcsh / yadm / bare git

## Sources Consulted

- [[references/chezmoi-official-site]] — 官网首页，五大特性（templates / password manager support / importing files from archives / full file encryption / running scripts）+ 单命令引导 + 当前版本 2.75.0
- [[references/chezmoi-templating-guide]] — 模板系统权威说明，Go text/template + sprig + 变量来源
- [[references/chezmoi-source-state-attributes]] — 18 个前缀 + 2 个后缀的完整参考，含每种 target type 允许的前缀顺序
- [[references/chezmoi-workflow-discussion]] — GitHub Discussions #2673：chezmoi v3 general discussion（v3 方向，可能做也可能不做）
