---
title: "cli-loaders（cbmongithub）"
category: entities
tags:
  - cli
  - typescript
  - open-source
  - entity
sources:
  - "https://github.com/cbmongithub/cli-loaders"
created: 2026-11-12T08:56:06Z
updated: 2026-12-18T02:12:02Z
summary: "TypeScript 终端 loader 集合：78 个 loader / 10 类，导出 {speed,keyframes} 数据与 initCliLoader；v3.0.0 用常量时间查表 + tree shaking，MIT，配套 cliloaders.com。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-11-12"
base_confidence: 0.75
provenance:
  extracted: 0.88
  inferred: 0.1
  ambiguous: 0.02
relationships:
  - target: "[[concepts/cli-loader-keyframe-model]]"
    type: uses
  - target: "[[references/cli-loaders-api]]"
    type: related_to
  - target: "[[concepts/cli-loader-preset-vs-framework]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/github-cbmongithub-cli-loaders.md|github-cbmongithub-cli-loaders.md]]"
---

# cli-loaders（cbmongithub）

> 一个把「终端加载动画」做成**数据集合**的 TypeScript 包：78 个 loader、10 个类别，配一个约 20 行的播放器和一个可复制帧的网站。

## 是什么

`cli-loaders` 是 Christian Martinez 维护的 npm 包，定位是「A collection of cli loaders for your command-line applications」[[entities/cli-loaders]] ^[原文出自 README]。仓库由 `cbm-sh/cli-loaders` 301 跳转到 `cbmongithub/cli-loaders`，默认分支 `main`，MIT 许可 [[entities/cli-loaders]]。

核心导出有两层：`src/cli-loaders.ts` 里 78 个命名 loader（每个是 `{ speed, keyframes }` 对象），以及 `src/init-cli-loader.ts` 里的 `initCliLoader` 播放器；`src/index.ts` 再把它们聚合导出 [[references/cli-loaders-api]]。配套网站 `cliloaders.com` 用于预览与复制 keyframes [[entities/cli-loaders]]。

## 关键事实

| 项 | 值 |
|---|---|
| 包版本 | 3.0.0 |
| 语言 | TypeScript |
| 许可 | MIT |
| loader 数 | 78（10 类：arrows 5 / bars 5 / circles 6 / dots 17 / emojis 9 / lines 4 / numbers 5 / squares 9 / symbols 4 / togglers 14） |
| 仓库文件 | 67 个 tracked 文件（gitingest 分析 58 个） |
| 网站 | Next.js，独立 `website/` 子包 |

来源：仓库 `package.json`、`src/cli-loaders.ts` 与 gitingest 快照 [[references/cli-loaders-api]]。

## 版本线索

- **2.2.0** 删除 loader 名里的 `variant` 关键字，统一成 `{category}_{n}`；同时加入 Changelog 页面与网站性能优化 [[concepts/loader-naming-taxonomy]]。
- **2.3.0** 新增 `initCliLoader`，支持按名称、速度、keyframes 定制；数据结构为 tree shaking 调整 [[references/cli-loaders-api]]。
- **3.0.0** 重写 `initCliLoader` 为常量时间查表 + tree shaking，并返回 `intervalId` 供 `clearInterval` 停止 [[references/cli-loaders-api]]。

## 设计脉络

README 的 Special Thanks 明确写着：部分 loader 的 JSON 来自 `cli-spinners` 与 sindresorhus [[entities/cli-loaders]]。这解释了它的定位——不是 `ora` 那样的**运行时框架**，而是**帧数据 + 最小播放器**，把生命周期（start / succeed / fail / TTY 检测）留给调用方 [[concepts/cli-loader-preset-vs-framework]]。

一个值得注意的实现细节：网站 `website/lib/config/loaders.ts` 里复制了一份 loader 数据，并额外带 `category` 字段；npm 包的数据没有 `category` [[references/cli-loaders-api]] ^[inferred]。两处数据需要手工同步，存在漂移风险 ^[inferred]。

## Open Questions

- 网站数据与包数据是否有生成脚本保证同步？仓库里没有看到相关脚本 [[references/cli-loaders-api]]。
- 78 个 loader 的 keyframes 是否有宽度一致性校验？渲染残留宽度的问题在数据层没有约束 [[concepts/terminal-carriage-return-animation]]。
- `initCliLoader` 的错误路径只 `console.error` 并返回 `undefined`，调用方如何区分「失败」与「正常但无 interval」？[[references/cli-loaders-api]]

## Related

- [[concepts/cli-loader-keyframe-model]] — 数据模型
- [[references/cli-loaders-api]] — API 与导出结构
- [[concepts/loader-naming-taxonomy]] — 命名法
- [[concepts/cli-loader-preset-vs-framework]] — 与 spinner 框架的分工
- [[skills/cli-loaders-usage]] — 在项目里使用
- [[entities/rattles]] — 同源的 Rust 实现：把时钟与输出都交给调用方
- [[concepts/spinner-library-design-space]] — 两个库的设计空间对照
- [[synthesis/entities-cli-loaders × concepts-terminal-carriage-return-animation]] — synthesis：素材库 API 表达不了回车符动画的三条隐含假设

## Sources

- `_raw/_archived/github-cbmongithub-cli-loaders.md` — gitingest 抓取（58 文件 / 约 149k tokens，2026-11-12；存档快照）
- https://github.com/cbmongithub/cli-loaders
