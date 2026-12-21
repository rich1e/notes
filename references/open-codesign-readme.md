---
title: "OpenCoworkAI/open-codesign README — 项目总览"
category: references
tags: [open-codesign, electron, react, vite, tailwind]
sources:
  - "https://github.com/OpenCoworkAI/open-codesign"
source_url: "https://github.com/OpenCoworkAI/open-codesign"
created: 2026-08-24
updated: 2026-12-21T09:19:17Z
summary: Open CoDesign(仓库名 open-codesign)v0.2.0 README:Electron+React 19+Vite 6+Tailwind v4 monorepo(pnpm workspace + turbo + biome),AI 基于 @earendil-works/pi-ai + pi-coding-agent,20+ 模型 BYOK 或 ChatGPT 订阅登录,五格式导出。
base_confidence: 0.85
provenance:
  extracted: 0.85
  inferred: 0.10
  ambiguous: 0.05
lifecycle: reviewed
lifecycle_changed: "2026-12-21"
lifecycle_reason: "refreshed against upstream README + package.json (v0.2.0) on 2026-12-21"
tier: supporting
relationships:
  - target: "[[entities/opencoworkai]]"
    type: related_to
  - target: "[[entities/open-codesign]]"
    type: derived_from
---

# OpenCoworkAI/open-codesign README

## 项目定位

MIT 开源桌面应用(Electron),作为 Claude Design / v0 / Lovable / Bolt.new / **Figma AI** 的替代品。BYOK(自带 Key)或 **ChatGPT 订阅登录**,local-first,MIT 协议。

**2026-12-21 修正 —— 产品名已改**:仓库名仍是 `open-codesign`,但**产品名现在是 `Open CoDesign`**。macOS 应用包在 0.2.0 是 `/Applications/Open CoDesign.app`(0.1.x 是 `/Applications/open-codesign.app`)。README 自称 "Your prompts. Your model. Your laptop."

**当前版本 v0.2.0(2026-05-09)**,主题 **Agentic Design** —— 从一次性生成器变成有真实 workspace 的本地设计 agent。

## 技术栈

| 层 | 技术 |
|---|---|
| 桌面壳 | Electron |
| UI | React 19 + Vite 6 + Tailwind v4 |
| 打包 | electron-builder |
| 包管理 | pnpm workspace(**pnpm@10.33.4**)+ **turbo ^2.9.14** 编排 |
| Lint / 格式 | **Biome**(`biome check .` / `biome format --write .`)—— 不是 ESLint/Prettier |
| 版本发布 | **Changesets**(`changeset` / `changeset version` / `changeset publish`) |
| AI 基础 | **`@earendil-works/pi-ai` + `pi-coding-agent`** |
| 预览沙箱 | **vendored React 18 + Babel on-device**(注意:app UI 是 React 19,预览 vendor 是 React 18) |
| root engines | `node >=22.19.0` |
| root devDeps | `typescript ^6.0.3` / `tsx ^4.22.3` / `turbo ^2.9.14` / `@biomejs/biome ^2.4.15` / `@changesets/cli ^2.31.1` / `husky ^9.1.7` / `acorn ^8.14.0` / `@iarna/toml ^2.2.5` |
| workspace 包 | `@open-codesign/core`、`@open-codesign/shared` |

> **2026-12-21 修正**:旧版页写 AI 基础是 `@mariozechner/pi-ai`。**包名已换成 `@earendil-works/pi-ai`** —— root `package.json` 的 `patchedDependencies` 里明确钉着 `@earendil-works/pi-ai@0.79.10`。

## 仓库结构

pnpm workspace:

```
apps/                  # 桌面应用
packages/              # 共享包(pi 集成、core 工具、skills)
docs/                  # 文档
examples/              # 示例设计
scripts/               # 构建/发布脚本
website/               # 官网源
packaging/             # brew/scoop/winget manifest
```

隐藏根目录配置: `.Codex/` / `.claude/` / `.changeset/` / `.husky/` / `.vscode/` / `.github/`。

## 关键声明(原文摘录)

> Each design is a pi session with JSONL history and a workspace folder on disk.

> Built-in tools gated by Open CoDesign's permission UI: read, write, edit, bash, grep, find, ls.

> On-demand design tools: ask, scaffold, skill, preview, gen_image, tweaks, todos, done.

> **Fifteen built-in demos + twelve design skill modules** —— ready-to-edit starting points for common design briefs.

> Custom taste: add a SKILL.md to any project to teach the model your own taste.

> Brand tokens and design-system decisions become editable files, not model memory.

**v0.2.0 的四条主线**(README Roadmap「Now — v0.2.0 shipped」):

- **Design as session** —— 每个 design 是一个 pi session,带 JSONL 历史 + 磁盘上的 workspace 目录
- **Permissioned agent loop** —— pi 内置的 read / write / edit / bash / grep / find / ls,全部经 Open CoDesign 的权限 UI 把关
- **Design tools on demand** —— `ask`、`scaffold`、`skill`、`preview`、`gen_image`、`tweaks`、`todos`、`done`
- **`DESIGN.md` 作为共享记忆** —— brand token 与设计系统决策变成可编辑文件,而不是模型记忆
- **v0.1 迁移路径** —— 旧的 SQLite designs 迁移进 workspace 与 session 历史

## 模型与 provider(2026-12-21)

- **统一 provider 模型,20+ 模型**:Anthropic、OpenAI、Atlas Cloud、LLMTR、Gemini、DeepSeek、OpenRouter、SiliconFlow、本地 Ollama,或任何 OpenAI 兼容 relay;**支持 keyless(IP 白名单)代理**
- **一键导入与登录**:把 Claude Code / Codex 的 API-key provider 配置一键带过来;或用 **ChatGPT 订阅(Plus / Pro / Team)登录**用 Codex 模型,不用贴 API key
- **动态模型选择器**:每个 provider 暴露它真实的模型目录,不是硬编码的短名单
- **自定义 endpoint**:选 **No API key required**,挑 wire protocol(含 **OpenAI Responses**),填 base URL 与默认模型,key 留空。自动模型发现**从不发送 API key**
- **凭据落盘**:`~/.config/open-codesign/config.toml` + app config 目录下的 ChatGPT OAuth token store

### Linux 安全存储选择

在 Electron 识别不了的桌面环境上,装好的 Secret Service / KWallet 可能被漏掉,Electron 会选不安全的 `basic_text` 后端 —— **Open CoDesign 拒绝用该后端保存新 API key**。

要在 app config 目录(通常 `${XDG_CONFIG_HOME:-$HOME/.config}/open-codesign`)写 `linux-password-store.json`:

```json
{"schemaVersion": 1, "passwordStore": "gnome-libsecret"}
```

`passwordStore` 取 `gnome-libsecret` / `kwallet` / `kwallet5` / `kwallet6`,然后**完全退出并重启 app**。显式 `--password-store` 启动参数优先;删掉该文件恢复 Electron 的桌面探测。该偏好**不安装也不解锁** secret service,**绝不启用明文回退**。

## 安装

```bash
# macOS
brew install --cask opencoworkai/tap/open-codesign

# Windows
scoop bucket add opencoworkai https://github.com/OpenCoworkAI/scoop-bucket
scoop install opencoworkai/open-codesign
```

> **2026-12-21 修正**:旧版页写的 `scoop install open-codesign/open-codesign` **bucket 名错了** —— bucket 是 `opencoworkai`,正确命令是 `scoop install opencoworkai/open-codesign`。

**直接下载**(v0.2.0 GitHub Release):

| 平台 | 文件 |
|---|---|
| macOS(Apple Silicon) | `open-codesign-*-arm64.dmg` |
| Windows(x64) | `open-codesign-*-x64-setup.exe` |
| Windows(ARM64) | `open-codesign-*-arm64-setup.exe` |
| Linux(x64, AppImage) | `open-codesign-*-x64.AppImage` |
| Linux(x64, Debian/Ubuntu) | `open-codesign-*-x64.deb` |
| Linux(x64, Fedora/RHEL) | `open-codesign-*-x64.rpm` |

每个 release 都带 `SHA256SUMS.txt` 和 CycloneDX SBOM(`*-sbom.cdx.json`)供校验。

**运行要求**:macOS 12+(Monterey 及以上,Apple Silicon)、Windows 10+、Linux(glibc ≥ 2.31)。

**其他包管理器**:

| 管理器 | 命令 | 状态 |
|---|---|---|
| Homebrew Cask(macOS) | `brew install --cask opencoworkai/tap/open-codesign` | 🟢 Live |
| Scoop(Windows) | `scoop bucket add opencoworkai https://github.com/OpenCoworkAI/scoop-bucket && scoop install opencoworkai/open-codesign` | 🟢 Live |
| **winget**(Windows) | `winget install OpenCoworkAI.OpenCoDesign` | 🟡 **PR 已提交,等 Microsoft review**(README 已不再给 issue 号,旧版页的 `microsoft/winget-pkgs#372310` 无从核实) |
| Flathub(Linux) | `flatpak install flathub ai.opencowork.codesign` | ⏸ Deferred(需要签名构建 + AppStream metadata) |
| Snap(Linux) | `snap install --dangerous open-codesign-*.snap` | 🟡 best-effort 挂在 release 上,Snap Store 发布未接线 |

**安装包未签名**(重要):

- **macOS Sequoia 15+**:右键 → Open 已不能绕过 Gatekeeper,System Settings 里的 "Open Anyway" 也常常失败。可靠做法:

  ```sh
  xattr -cr "/Applications/Open CoDesign.app"
  ```

- **Windows**:SmartScreen → More info → Run anyway
- **代码签名计划在 v0.5 落地**,同时带 opt-in 自动更新

## 导出与产物

**五种导出格式**:HTML(内联本地资源)、PDF(本地 Chrome)、PPTX、ZIP、Markdown。JSX/TSX 里字面量的本地图片与 CSS URL 引用会在运行时编码前解析;ZIP 额外保留原始可编辑源码。**动态计算的资产路径不会被静态收集**。

**slides 的 opt-in 网络研究**:Tavily 搜索、公开页面读取、保存证据与独立的 Markdown sources,随导出一起给。见 `WEB_SEARCH.md`。

## 生成与编辑(2026-12-21 新增能力)

- **Prompt → HTML 或 JSX/React 组件** 原型,渲染在 sandboxed iframe(vendored React 18 + Babel on-device)
- **Live agent panel** —— 工具调用实时流式可见
- **AI 图片生成** —— opt-in 位图资产(hero、产品图、背景、插画),走 OpenAI / OpenRouter / 已登录的 ChatGPT 订阅
- **AI 生成的 sliders** —— 模型自己吐出值得调的参数(颜色、间距、字体)
- **Comment mode** —— 在预览里点任意元素钉一个 pin,让模型只重写那一块
- **Generation cancellation** —— 中途停止且不丢之前的轮次
- **Decompose to UI Kit**(分支 `feat/decompose-to-ui-kit`,refs #225) —— 聊天侧栏一键产出 `ui_kits/<slug>/`(`index.html` + `components/*.tsx` + `tokens.css` + `manifest.json` + `README.md`),形状适合交给 coding agent。内置确定性 + 视觉 verifier 用 **12 题布尔 rubric** 自检 parity(不用浮点任意分数),有缺口就重新迭代。`parityScore = passCount / totalChecks`。每次 decompose 的成本以 toast 内联显示。见 `BENCHMARKS.md`

## 预览与工作流

- **Source-backed tweaks** —— Tweaks 面板读**当前预览文件**,不是无关 starter 或旧工具结果里的声明。`/*EDITMODE-BEGIN*/` 与 `/*EDITMODE-END*/` 之间的扁平 JSON 对象暴露可调值;可选 `TWEAK_SCHEMA` 选控件类型。要把值绑到设计上(例如 CSS 里的 `--ocd-tweak-card-radius`);**用 `tweaks()` 发现一个声明并不会自动创建绑定**。保存只合并改动过的 key,并拒绝冲突的源码编辑
- **有界交互自检** —— `preview` 最多执行 **16 个声明式步骤**(动作**和**断言都计数),报告最终屏幕与逐步失败。超过 16 会在渲染或执行前**整调用拒绝**,agent 收到可恢复的校验错误可改正重试。已有 **2 秒单步预算**与 **20 秒交互预算**,值上限 2000 字符。**不验证未测路由,也不验证 preview 调用之间的持久性**
- **Phone / tablet / desktop 预览** —— 真响应式框架,一键切换
- **Fullscreen preview** —— 在 app 窗口内展开可运行的 JSX/HTML 预览,不用手动调侧栏。Esc 或 Exit fullscreen 恢复,**不重载预览的表单与导航状态**
- **Files panel** —— 导出前检视多文件产物(HTML / CSS / JS)
- **Instant design switching** —— 最近 5 个 design 保持预览 iframe 存活,Hub ↔ Workspace 与侧栏导航零延迟
- **Connection diagnostic panel** —— 任意 provider 一键测试,给可操作的错误
- **Per-generation token counter** —— 侧栏显示每次运行消耗的 token
- **Settings 四个 tab**:Models、Appearance、Storage、Advanced
- **浅色 + 深色主题**,**EN + 简体中文 UI** 实时切换
- **字体**:JSX 预览与独立导出默认用 `system-ui`,不下载字体;只有 artifact 显式引用时才加载受支持的 Google Fonts 家族(Fraunces / DM Serif Display / DM Sans / JetBrains Mono)。离线设计请用本地/系统字体

## 生成期的排队与转向

- **Queue follow-up**(Enter)—— 在 agent 本该结束时追加一条文本请求
- **Steer next step** —— 在当前 assistant 响应与工具批次结束后送达;**不打断**文件写入、流式 token、权限决定或未回答的 agent 提问
- 排队请求显式标为 pending,直到 agent 收到。Stop、报错或重启 app 后**未送达的请求可恢复,但绝不自动重发**
- 活跃运行的消息**只支持文本**:发送前要移除附件、引用 URL 与排队评论,这些草稿既不会静默包含也不会静默丢弃
- 投递回执用现有的本地 pi session JSONL,**不另建数据库**

## 路线图(README Roadmap)

**Later — v0.2.x 及以后**:

- 新的 `ask` / `preview` / tweaks / 进程管理界面的 renderer 打磨
- **成本透明** —— 生成前预估 + 周预算(per-generation token 计数已上线)
- 版本快照 + 并排 diff
- 三风格并行探索
- Codebase → design system(token 抽取)
- **代码签名(Apple ID + Authenticode)+ opt-in 自动更新 —— v0.5**
- **Figma layer 导出 —— post-1.0**

## 开发与验证

- **Agent-native CLI**(`apps/cli`)—— 无桌面窗口时的诊断、workspace 检视与 HTML 导出。源码 checkout 里跑 `pnpm --silent cli --help`
- **`debug ui`** —— 在隔离的 offscreen Electron 实例里验证 Open CoDesign 自己的界面:截图、跑页面交互、收集错误、检查 Windows 窗口/焦点/输入
- **`debug session`** —— 同一隔离实例里连续的 agent 截图/决策/动作循环,JSONL 请求,关闭或超时自动清理
- PR 前跑 `pnpm lint && pnpm typecheck && pnpm test`。**Windows 上桌面测试最多两个 worker**,避免并发 Chromium 与文件系统集成套件把宿主吃满
- 引用该项目请用仓库根的 `CITATION.cff`(`@misc{open_codesign_github, title = {Open CoDesign: An Open-Source Desktop AI Design Tool}, year = {2026}}`)

## 社群

- **LINUX DO**(主要社群,项目最早在这里发布)
- GitHub Discussions(Show & Tell / Q&A / Ideas)、GitHub Issues
- 微信群(二维码**每 7 天轮换**)
- 姊妹项目 **Open Cowork**(`OpenCoworkAI/open-cowork`)—— Windows / macOS 上的开源 AI agent 桌面应用,一键安装、多模型、沙箱隔离、内置 skills

## 与 vault 已有 figma 项目的关系

vault 中 [[projects/figma/figma]] 是用户本地的 figma 项目(使用 open-codesign 渲染)。open-codesign 是该项目运行所在的桌面客户端本身。本研究补全了 [[projects/figma/figma]] 之外的运行时知识(AI loop、skill 系统、JSONL session 结构)。

## 相关

- [[entities/open-codesign]] — open-codesign 项目实体
- [[synthesis/Research: open-codesign]] — 综合分析
- [[projects/figma/figma]] — 本机 figma 项目,运行于 open-codesign 客户端
