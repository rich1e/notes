---
title: Photo Album Mobile UI 项目
category: project
tags: [figma, react, codesign, mobile-ui, journal]
sources:
  - store/project for X/figma/App.jsx
  - store/project for X/figma/DESIGN.md
  - store/project for X/figma/SCREEN08_PATCH_NOTE.md
  - store/project for X/figma/MEMORY.md
created: 2026-08-23T16:15:00Z
updated: 2026-12-25T03:26:14Z
base_confidence: 0.85
lifecycle: reviewed
lifecycle_changed: "2026-10-20"
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.7"
summary: iOS 移动端相册 UI 项目,八屏 React artifact 在 CoDesign 客户端内渲染,iPhone 14/15 Pro/Max 三机型并列预览,七屏+屏8(手账 · 相册墙)已验证
---

# Photo Album Mobile UI 项目

iOS 移动端相册应用的多设备预览原型 — 自包含 React artifact 在 CoDesign desktop 客户端内渲染,每屏同时显示在 iPhone 14 Pro / 15 Pro / 15 Pro Max 三个机型框中。^[extracted:DESIGN.md 项目定位]

## 项目元信息

- **路径**:`/Users/rich1e/store/project for X/figma/`
- **设计 ID**:`482ad7d4-a010-43d3-8517-078c4701af91`(`MEMORY.md` 记为 Design id;CoDesign session 这一归属来自 [[entities/open-codesign]],项目文件本身未出现 CoDesign 字样)
- **运行时**:CoDesign desktop plugin host(自包含 JSX,不依赖外部资源;项目文件只记「Babel 编译的 script-tag 上下文」,CoDesign 这一归属见 [[entities/open-codesign]])
- **本地调试**:Vite scaffold 放在临时目录 `/tmp/figma-scaffold/`(已随 `/tmp` 清理消失,重建步骤见 [[projects/figma/skills/codesign-artifact-vite-scaffold]])
- **MEMORY.md**:项目内的结构化状态追踪(workspace scope,本项目独有)
- **SCREEN08_PATCH_NOTE.md**:历史参考,已过时 —— 描述的是 App.jsx 解析失败状态(duplicate `function App()` / 9 处已知 bug),屏8 现已集成并验证;`MEMORY.md` 明确标注该 patch note obsolete

## 八屏架构

| # | 屏幕 | 中文 | 设计 token |
|---|---|---|---|
| 01 | Inner Album | UNTITLED 封面 | `surface.card.cover #58a89f` + `surface.card.spine #c7502a`(TWEAK_DEFAULTS 里是 `coverColor` / `spineColor`) |
| 02 | Album Library | 我的相册 | 6 个 thumb variant |
| 03 | Photo Viewer | 单张照片详情 | coastal landscape 调色 |
| 04 | Settings | 设置 / 关于 | cyan-on-cream icons |
| 05 | Memories | 回忆 / 时刻 | 5 种 `mem.palette.*` 风景 |
| 06 | Memories Map | 回忆地图 | `map.continent #58a89f` + 5 cluster pins |
| 07 | Journal Entry | 手账 · 日记详情 | journal.* + cursive stack |
| 08 | Photo Wall | 手账 · 相册墙 | 复用屏7 原语 + PaperClip/ThumbPin |

## 关键约束(代码以外的隐性知识)

- **TWEAK_DEFAULTS** 是 CoDesign 编辑器的注入点,值保留在源文件头部,改了会被插件覆盖还原
- **JOURNAL_PALETTE 是扁平结构**:`washiMint`/`washiRose`/`washiPink`/`washiCream` 等平铺,**没有**嵌套的 `washi.*` 子对象(屏8 探索早期版本踩过这个坑)
- **手账 cursive stack**:`Snell Roundhand, Bradley Hand, Segoe Script, Comic Sans MS, cursive` — 只用于手写感标题/正文/极坐标,UI chrome 仍用 SF Pro
- **纯内联 SVG**:无外部字体/图片/图标 URL,所有插画(Sun/Cloud/Rain/Sprout/Character/Polaroid/Washi/PaperClip/ThumbPin)都是 inline `<svg>`

## 项目本地知识

- [[projects/figma/concepts/screen-08-photo-wall]] — 屏8 三段分区 + 4 原语的结构与已知坑
- [[projects/figma/skills/codesign-session-jsonl-recovery]] — 当 artifact.jsx 被破坏时,从 CoDesign session JSONL 完整恢复
- [[projects/figma/skills/codesign-artifact-vite-scaffold]] — artifact.jsx 在本地 Vite 上跑起来的两处改造 + 最小脚手架

## 相关通用概念

- [[projects/figwright/figwright]] — 与本项目无关的另一套 Figma 集成方案(MCP server)
- [[concepts/atomic-state-recovery]] — 类似思路:状态被破坏时的二次证据路径
- [[concepts/design-md-format-spec]] — 项目用 DESIGN.md 做设计系统说明书,符合此规范

## 复核记录（2026-12-25）
- 源：`~/store/project for X/figma/App.jsx:1-7,3-4,921,1620-1634`（`TWEAK_DEFAULTS` 的 `/*EDITMODE-BEGIN*/` 注入点与 `coverColor #58a89f` / `spineColor #c7502a`、cursive font stack、八个 `title="Screen 0X · …"`）；`~/store/project for X/figma/DESIGN.md:11,14,17,19,30-31,102-106,111,114-118,160,258-264`（six thumbnails、5 cluster pins、Screen 08、no external URL、`surface.card.cover/spine`、5 个 `mem.palette.*`、`map.continent` + 5 个 `map.pin.*`、`journal.handwriting`、TWEAK_DEFAULTS 段）；`~/store/project for X/figma/MEMORY.md:11,17,22-23,32-38,52,54-55`（设计 ID、三机型、patch note obsolete、`JOURNAL_PALETTE` 扁平、Babel script-tag 契约、纯内联 SVG）；`~/store/project for X/figma/SCREEN08_PATCH_NOTE.md:5-10,42-47`（解析失败现场与 5 处 `washi.*` → `washi*` 修正）
- 修正 4 条：屏 01 的 token 名改为源内实际名 `surface.card.cover` / `surface.card.spine`(hex 值不变);`/tmp/figma-scaffold/` 标注为已消失的临时目录并指向兄弟页;`SCREEN08_PATCH_NOTE.md` 标注为已过时的历史参考;CoDesign 归属标注为来自 [[entities/open-codesign]] 而非项目文件(4 个项目文件 `codesign` 零命中)
- 无法核实 2 条：「TWEAK_DEFAULTS 改了会被插件覆盖还原」— `App.jsx:1` 的 `/*EDITMODE-BEGIN*/` 只能证实是编辑器注入点且值在文件头部,覆盖还原行为 4 个文件均未记录；「MEMORY.md 为本项目独有」— 无其他项目可比对
