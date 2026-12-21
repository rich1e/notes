---
title: "sebastienrousseau/dotfiles — Trusted Shell Platform"
aliases:
  - "Trusted Shell Platform"
category: entities
tags: [dotfiles, cli, chezmoi, zsh, tools]
sources:
  - "https://github.com/sebastienrousseau/dotfiles.github.io"
  - "https://dotfiles.io"
created: 2026-07-27T06:20:00Z
updated: 2026-12-21T07:51:47Z
summary: "Sebastien Rousseau 的跨平台 shell 分发版 Trusted Shell Platform，基于 chezmoi 管理，集成 Zsh/Neovim/tmux，提供 53 条 dot CLI 命令和 1250+ 别名。"
provenance:
  extracted: 0.89
  inferred: 0.09
  ambiguous: 0.02
base_confidence: 0.62
lifecycle: draft
lifecycle_reason: "merged from entities/trusted-shell-platform; pending human review"
lifecycle_changed: 2026-11-13
tier: supporting
relationships:
  - target: "[[entities/chezmoi]]"
    type: uses
  - target: "[[concepts/dotfile-manager]]"
    type: implements
  - target: "[[entities/trusted-shell-platform]]"
    type: related_to
---

# sebastienrousseau/dotfiles — Trusted Shell Platform

**Trusted Shell Platform** 是该项目使用的官方品牌名。

- **官网**: https://dotfiles.io
- **文档仓库**: https://github.com/sebastienrousseau/dotfiles.github.io
- **主仓库**: https://github.com/sebastienrousseau/dotfiles
- **作者**: Sebastien Rousseau（伦敦）
- **版本**: v0.2.495
- **许可证**: MIT

## 定位

面向开发者的"开箱即用" shell 分发版，核心理念是：

> "Your Shell, Everywhere" — 一套配置，所有设备保持同步

以 [[entities/chezmoi]] 为底层状态管理，提供 **幂等安装**（运行一次或一百次结果相同）。

## 核心设计原则

1. **幂等性**：安装脚本无论执行多少次，结果一致。
2. **声明式状态**：目标环境通过配置声明，而非命令序列描述。
3. **单一配置源**：一套配置驱动 macOS、Linux、WSL 三平台。
4. **零投机策略（Zero Speculation）**：文档内容严格镜像源代码，不记录不存在的参数。^[extracted]

## 架构层次

```text
Trusted Shell Platform
├── chezmoi（状态管理层）
│   ├── 模板引擎
│   ├── 加密集成
│   └── 脚本钩子
├── dot CLI（用户接口层）
│   └── 53 条命令
├── Shell 环境层
│   ├── Zsh 配置
│   ├── 1250+ 别名
│   └── Shell 函数
└── 工具集成层
    ├── Neovim
    ├── tmux / Zellij
    ├── Atuin（历史）
    └── Yazi（文件浏览）
```

## 技术栈

| 组件 | 工具 |
|------|------|
| Shell | Zsh |
| 编辑器配置 | Neovim |
| 终端复用 | tmux / [[skills/zellij-terminal-multiplexer|Zellij]] |
| 文件管理 | Yazi |
| 历史管理 | Atuin |
| 终端模拟器 | Ghostty |
| 配置管理 | [[entities/chezmoi]] |

所有工具组件均为 Rust 生态工具（Atuin、Yazi、Zellij、Ghostty），重视现代化替代品。^[inferred]

## 与竞品对比

| 特性 | Trusted Shell Platform | 纯 chezmoi | GNU Stow |
|------|----------------------|------------|----------|
| CLI 管理命令 | 53 条 dot 命令 | chezmoi 子命令 | 无 |
| 别名预设 | 1250+ | 无 | 无 |
| AI 集成 | 内建 | 无 | 无 |
| 诊断工具 | 14 条命令 | 有限 | 无 |

对比数据基于各工具文档推断。^[inferred]

## dot CLI

提供 53 条统一命令，分 8 大类管理 dotfiles 生命周期。详见 [[references/dot-cli-commands]]。

核心分类：Core（11）、Diagnostics（14）、Appearance（4）、Security（7）、Secrets（5）、AI（3+）、Tools（5）、Meta（3）。

## 别名体系

1,250+ shell 别名，覆盖 48 个分类。详见 [[concepts/shell-alias-taxonomy]]。

类别包括：AI、Docker、Git、Kubernetes、Terraform、tmux、Python、Rust、Go、macOS 等。

- 旧品牌页 [[entities/trusted-shell-platform]] 已合并到本页（重定向存根）。

## 支持平台

- macOS
- Linux
- WSL（Windows Subsystem for Linux）

## 文档站

文档站 [dotfiles.io](https://dotfiles.io) 以 VitePress 构建，支持 **22 种语言**。详见 [[skills/vitepress-multilingual-docs]]。

## 安全特性

- SSH 原生签名（Git commit signing via SSH key）
- XDG 基础目录规范合规
- 无私有依赖
- `dot encrypt-check`、`dot firewall`、`dot dns-doh` 等安全命令

## Sources

- https://github.com/sebastienrousseau/dotfiles.github.io
- https://dotfiles.io
