---
title: T3 Code 官网与下载页（t3.codes）
category: sources
tags: [t3-code, ai-agents, open-source, cli]
sources:
  - "https://t3.codes"
  - "https://t3.codes/download"
source_url: "https://t3.codes"
created: 2026-11-23T09:41:41Z
updated: 2026-11-23T09:41:41Z
summary: >-
  T3 Code 官网与下载页：MIT 开源的「coding agents 控制平面」，不自售 token、复用已有 agent 订阅，
  支持桌面 / 网页 / 手机三端与跨平台安装方式。
provenance:
  extracted: 0.85
  inferred: 0.10
  ambiguous: 0.05
base_confidence: 0.85
lifecycle: draft
lifecycle_changed: 2026-11-23
tier: supporting
---

# T3 Code 官网与下载页（t3.codes）

## URL

- 首页：https://t3.codes
- 下载页：https://t3.codes/download

## 产品定位

官网自称 **"The open-source control plane for coding agents"**（编码 agent 的开源控制平面）。核心主张是：不卖模型、不转售 token、不设配额，而是把你已经付费的 agent 订阅（Claude Code、Codex 等）统一编排到一个界面里。

- MIT 许可证，可 fork、可自托管 ^[extracted]
- 官网展示 71k+ GitHub stars、"Tolerated by over 500,000 devs" —— 这是营销口径，无第三方核验 ^[ambiguous]
- 维护方：T3 Tools Inc. / pingdotgg

## 官网列出的 agent

Claude Code（`claude auth login`）、Codex CLI（`codex login`）、OpenCode（`opencode auth`）、Cursor（`@cursor/sdk`）、Grok CLI（`grok login`）、Antigravity（Google 登录）。

> 注意：GitHub README 列出的 agent 更多（Kiro、Pi、Muse Code、fx 及任意 ACP agent），官网未同步。见 [[sources/t3-code-github-readme]]。

## 官网强调的能力

1. **PR 工作流**：每个 agent 线程跑在自己的分支上，一键 commit / push / 开 PR，支持行内 diff 复核与 draft / stacked / amended PR。
2. **远程访问**：不依赖 Tailscale 也能连远程 VM，并可用普通浏览器访问。
3. **可定制**：fork 仓库改界面、加自己的 agent 或工具、自托管。

## 平台与安装

| 平台 | 方式 |
|---|---|
| macOS | `.dmg`（Apple Silicon 默认，Intel 需选 x64）或 `brew install --cask t3-code` |
| Windows | `.exe`、`winget install T3Tools.T3Code`、`scoop install extras/t3code` |
| Linux | `.deb`、AppImage（x86_64 / arm64）；Arch 用 `yay -S t3code-bin` |
| Nix | `nix profile add github:NixOS/nixpkgs/nixos-unstable#t3code` |
| CLI（macOS/Linux） | `curl -fsSL https://t3.codes/install.sh \| sh` |
| CLI（Windows） | `irm https://t3.codes/install.ps1 \| iex` |
| 免安装试用 | `npx t3@latest` |
| 手机 | App Store / Google Play（T3 Code - Remote Claude & more） |

稳定版与 nightly 双通道：`T3CODE_CHANNEL=nightly`（安装时）或 `npx t3@nightly`。

## 定价与账号

- **T3 Code 本身免费且开源**，不转售 token，不需要账号即可本地使用 ^[extracted]
- **T3 Connect**（跨网络访问）免费版支持最多 3 台机器；T3 Chat Pro 提升到 10 台，Premier 100 台 ^[extracted]

## 局限

- 官网无独立文档站，文档在 GitHub 仓库 `docs/` 下
- 营销数字（stars、devs）不可复核
- 无本地模型支持（见 [[sources/t3-code-docs-faq]]）

## 关联

- [[sources/t3-code-github-readme]]
- [[sources/t3-code-docs-install]]
- [[entities/t3-code]]
- [[synthesis/Research: T3 Code]]
