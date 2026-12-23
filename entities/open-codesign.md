---
title: "Open CoDesign — MIT 开源设计 agent 桌面应用"
category: entities
tags: [open-codesign, opencoworkai, electron, design-agent, byok]
sources:
  - "[[references/open-codesign-readme]]"
  - "[[references/open-codesign-changelog]]"
created: 2026-08-24
updated: 2026-12-23T03:06:00Z
summary: OpenCoworkAI/open-codesign(产品名 Open CoDesign)是 MIT 开源桌面应用,作为 Claude Design / v0 / Lovable / Bolt.new / Figma AI 的替代品。Electron + React 19 + Vite 6 + Tailwind v4 monorepo(pnpm workspace + turbo + Biome),AI 基础是 @earendil-works/pi-ai + pi-coding-agent,20+ 模型 BYOK 或 ChatGPT 订阅登录,基于 workspace-backed agent loop。
base_confidence: 0.90
provenance:
  extracted: 0.85
  inferred: 0.10
  ambiguous: 0.05
lifecycle: reviewed
lifecycle_changed: "2026-10-20"
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.7"
tier: supporting
relationships:
  - target: "[[entities/pi-coding-agent]]"
    type: uses
  - target: "[[concepts/agentic-design]]"
    type: implements
  - target: "[[projects/figma/figma]]"
    type: related_to
  - target: "[[entities/opencoworkai]]"
    type: related_to
---

# Open CoDesign

## 概述

**仓库**: `[[entities/opencoworkai|OpenCoworkAI]]/open-codesign`(GitHub)
**协议**: MIT
**类型**: Electron 桌面应用
**定位**: Claude Design / v0 / Lovable / Bolt.new / **Figma AI** 的开源替代品
**产品名**: 仓库名仍是 `open-codesign`,但**产品名现在是 `Open CoDesign`**(2026-12-21 核对 README)。macOS 应用包在 0.2.0 是 `/Applications/Open CoDesign.app`(0.1.x 是 `/Applications/open-codesign.app`)。README 自称 "Your prompts. Your model. Your laptop."

## 关键属性

| 属性 | 值 |
|---|---|
| 技术栈 | Electron + React 19 + Vite 6 + Tailwind v4;预览沙箱是 **vendored React 18 + Babel on-device**(app UI 是 React 19,预览 vendor 是 React 18) |
| 包管理 / 编排 | pnpm workspace(**pnpm@10.33.4**)+ **turbo ^2.9.14** |
| Lint / 格式 | **Biome**(`biome check .` / `biome format --write .`)—— 不是 ESLint / Prettier |
| 版本发布 | **Changesets**(`changeset` / `changeset version` / `changeset publish`) |
| workspace 包 | `@open-codesign/core`、`@open-codesign/shared` |
| root engines | `node >=22.19.0` |
| AI 基础 | **`@earendil-works/pi-ai` + `pi-coding-agent`** —— root `package.json` 的 `patchedDependencies` 钉着 `@earendil-works/pi-ai@0.79.10` |
| 模型 | 统一 provider 模型,**20+ 模型**:Anthropic、OpenAI、Atlas Cloud、LLMTR、Gemini、DeepSeek、OpenRouter、SiliconFlow、本地 Ollama,或任何 OpenAI 兼容 relay;**支持 keyless(IP 白名单)代理** |
| 登录方式 | BYOK;或 **ChatGPT 订阅(Plus / Pro / Team)登录**用 Codex 模型(不用贴 API key);可一键导入 Claude Code / Codex 的 API-key provider 配置 |
| 模型选择 | **动态模型选择器** —— 每个 provider 暴露真实模型目录,不是硬编码短名单;自定义 endpoint 可选 **No API key required** + wire protocol(含 **OpenAI Responses**),自动模型发现**从不发送 API key** |
| 凭据落盘 | `~/.config/open-codesign/config.toml` + app config 目录下的 ChatGPT OAuth token store |
| 安装 | brew cask `opencoworkai/tap/open-codesign` / scoop bucket `opencoworkai` / 6 个平台的直接下载(带 `SHA256SUMS.txt` + CycloneDX SBOM);winget `OpenCoworkAI.OpenCoDesign` PR 待 Microsoft review;Flathub deferred;Snap best-effort |
| 运行要求 | macOS 12+(Apple Silicon)、Windows 10+、Linux(glibc ≥ 2.31) |
| 签名状态 | **安装包未签名**:macOS Sequoia 15+ 需 `xattr -cr "/Applications/Open CoDesign.app"`;Windows 走 SmartScreen → More info → Run anyway;**代码签名计划在 v0.5** 落地(同时带 opt-in 自动更新) |
| 当前版本 | v0.2.0 "Agentic Design" (2026-05-09) |
| 安全 | SVG option 清洗 + Electron safeStorage 存 secrets + 诊断 redact 加密 secret 行 + 私网探测需显式 opt-in + reference URL 抓取拒绝私网/link-local;Linux 上**拒绝用 Electron 的 `basic_text` 后端**保存新 API key |
| 导出 | 五种格式:HTML(内联本地资源)、PDF(本地 Chrome)、PPTX、ZIP、Markdown;ZIP 额外保留原始可编辑源码 |
| 内置素材 | **15 个 demo + 12 个 design skill module** |

> **包名修正(2026-12-21)**:旧记录写 AI 基础是 `@mariozechner/pi-ai`。**包名已换成 `@earendil-works/pi-ai`**。`pi-coding-agent` 的 scope 在本轮源里只以无 scope 形式出现,`@mariozechner/pi-coding-agent` 这个全名**无法从当前源核实**。

## 仓库结构

```
apps/                  # 桌面应用(另有 apps/cli —— agent-native CLI)
packages/              # 共享包(pi 集成、core 工具、skills)
docs/                  # 文档
examples/              # 示例设计
scripts/               # 构建/发布脚本
website/               # 官网源
packaging/             # brew/scoop/winget manifest
```

隐藏根目录配置: `.Codex/` / `.claude/` / `.changeset/` / `.husky/` / `.vscode/` / `.github/`。

## v0.2.0 的五条主线(README Roadmap「Now — v0.2.0 shipped」)

1. **Design as session** —— 每个 design 是一个 pi session,带 JSONL 历史 + 磁盘上的 workspace 目录
2. **Permissioned agent loop** —— pi 内置的 `read` / `write` / `edit` / `bash` / `grep` / `find` / `ls`,全部经 Open CoDesign 的权限 UI 把关
3. **Design tools on demand** —— `ask`、`scaffold`、`skill`、`preview`、`gen_image`、`tweaks`、`todos`、`done`
4. **`DESIGN.md` 作为共享记忆** —— brand token 与设计系统决策变成可编辑文件,而不是模型记忆
5. **v0.1 迁移路径** —— 旧的 SQLite designs 迁移进 workspace 与 session 历史(带冲突与缺 workspace 状态检测)

## 生成与编辑能力

- **Prompt → HTML 或 JSX/React 组件** 原型,渲染在 sandboxed iframe(vendored React 18 + Babel on-device)
- **Live agent panel** —— 工具调用实时流式可见;**Per-generation token counter** 在侧栏
- **AI 图片生成** —— opt-in 位图资产,走 OpenAI / OpenRouter / 已登录的 ChatGPT 订阅
- **AI 生成的 sliders** —— 模型自己吐出值得调的参数(颜色、间距、字体)
- **Comment mode** —— 在预览里点任意元素钉一个 pin,让模型只重写那一块
- **Generation cancellation** —— 中途停止且不丢之前的轮次
- **Decompose to UI Kit**(分支 `feat/decompose-to-ui-kit`,refs #225)—— 一键产出 `ui_kits/<slug>/`(`index.html` + `components/*.tsx` + `tokens.css` + `manifest.json` + `README.md`);内置确定性 + 视觉 verifier 用 **12 题布尔 rubric** 自检 parity,`parityScore = passCount / totalChecks`,有缺口就重新迭代
- **Source-backed tweaks** —— Tweaks 面板读**当前预览文件**;`/*EDITMODE-BEGIN*/` 与 `/*EDITMODE-END*/` 之间的扁平 JSON 暴露可调值,可选 `TWEAK_SCHEMA` 选控件类型;`tweaks()` 发现声明**不会自动创建绑定**;保存只合并改动过的 key,并拒绝冲突的源码编辑
- **有界交互自检** —— `preview` 最多执行 **16 个声明式步骤**(动作与断言都计数),超过 16 在渲染或执行前**整调用拒绝**;另有 **2 秒单步预算**与 **20 秒交互预算**,值上限 2000 字符;**不验证未测路由,也不验证 preview 调用之间的持久性**
- **Instant design switching** —— 最近 5 个 design 保持预览 iframe 存活;**Fullscreen preview** 不重载表单与导航状态

## 生成期的排队与转向

- **Queue follow-up**(Enter)—— 在 agent 本该结束时追加一条文本请求
- **Steer next step** —— 在当前 assistant 响应与工具批次结束后送达;**不打断**文件写入、流式 token、权限决定或未回答的 agent 提问
- 排队请求显式标为 pending;Stop、报错或重启 app 后**未送达的请求可恢复,但绝不自动重发**
- 活跃运行的消息**只支持文本**:发送前要移除附件、引用 URL 与排队评论
- 投递回执用现有的本地 pi session JSONL,**不另建数据库**

## 开发与验证

- **Agent-native CLI**(`apps/cli`)—— 无桌面窗口时的诊断、workspace 检视与 HTML 导出
- **`debug ui`** —— 在隔离的 offscreen Electron 实例里验证自己的界面:截图、跑页面交互、收集错误、检查 Windows 窗口/焦点/输入
- **`debug session`** —— 同一隔离实例里连续的 agent 截图/决策/动作循环,JSONL 请求,关闭或超时自动清理
- PR 前跑 `pnpm lint && pnpm typecheck && pnpm test`;**Windows 上桌面测试最多两个 worker**
- 引用该项目用仓库根的 `CITATION.cff`(`@misc{open_codesign_github, title = {Open CoDesign: An Open-Source Desktop AI Design Tool}, year = {2026}}`)
- 社群:**LINUX DO**(主要社群,项目最早在这里发布)、GitHub Discussions / Issues、微信群(二维码每 7 天轮换);姊妹项目 **Open Cowork**(`OpenCoworkAI/open-cowork`)

## 演进时间线

- **v0.1.0** (2026-04-18) — 首次公开 release,SQLite + 加密 TOML 一次性生成
- **v0.1.1** — JSX preview 解锁(React UMD 替换)、基于大小的 context 剪枝、interactive-depth prompt mandate、keyless Codex-import proxies
- **v0.1.2 / 0.1.3** — 打包 manifest + SHA256SUMS.txt + CycloneDX SBOM
- **v0.1.4** — AI image generation(gpt-image-2 / OpenRouter image models)、ChatGPT Plus 登录、CLIProxyAPI 一键导入、原生模块修复(macOS arm64 + Intel x64 DMG)
- **v0.2.0** (2026-05-09) — **Agentic Design**:workspace-backed sessions + permissioned tool use + JSONL 历史

**Later(v0.2.x 及以后)**:renderer 打磨、成本透明(生成前预估 + 周预算)、版本快照 + 并排 diff、三风格并行探索、Codebase → design system(token 抽取)、**代码签名 + opt-in 自动更新(v0.5)**、**Figma layer 导出(post-1.0)**。

## 与 vault 已有 figma 项目

[[projects/figma/figma]] 是用户本地运行于 open-codesign 的 figma 项目。open-codesign 提供:
- 自包含 JSX artifact 的渲染宿主
- session JSONL 存于 app userData 下的 `sessions/<designId>/…`(pi 参考页口径;**具体 macOS 前缀本轮无法从源核实**,且产品改名后 bundle 目录可能已从 `@open-codesign/desktop` 变成 `Open CoDesign`)
- 屏 8 等设计可直接 preview

## 与同类产品对比

| 产品 | 类型 | 关系 |
|---|---|---|
| **Anthropic Claude Design** | 闭源 SaaS | open-codesign 的"替代目标" |
| **Figma AI** | 闭源 SaaS | README 明确列为替代目标之一 |
| **Google Stitch** | 闭源 SaaS | 同源(design + AI),不同范式 |
| **v0.dev** | 闭源 SaaS | 同替代目标 |
| **Lovable** | 闭源 SaaS | 同替代目标 |
| **Bolt.new** | 闭源 SaaS | 同替代目标 |

open-codesign 是该领域少数开源且 BYOK 选项,适合不愿锁定 SaaS 厂商的设计师 / 设计团队。

## 相关

- [[references/open-codesign-readme]]
- [[references/open-codesign-changelog]]
- [[entities/opencoworkai]] — 发布此工具的组织
- [[concepts/agentic-design]]
- [[concepts/jsonl-session-tree]]
- [[concepts/skill-progressive-disclosure]]
- [[concepts/design-md-shared-memory]]
- [[entities/pi-coding-agent]]
- [[projects/figma/figma]]
