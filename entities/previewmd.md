---
title: PreviewMD
category: entities
tags: [macos, swift, markdown, entity, open-source]
aliases: [PreviewMD app, previewmd]
sources:
  - "repo:github.com/ashtree74/PreviewMD"
summary: >-
  Adam Jesionkiewicz 的 Apache-2.0 macOS 原生 Markdown 阅读/编辑应用：SwiftUI 外壳 + 内置 WebKit 离线渲染器，支持源码/预览/分屏、Quick Look、PDF/DOCX 导出，macOS 14+。
valid_from: 2026-12-02
provenance:
  extracted: 0.90
  inferred: 0.08
  ambiguous: 0.02
base_confidence: 0.54
lifecycle: draft
lifecycle_changed: 2026-12-02
tier: supporting
created: 2026-12-02T10:41:14Z
updated: 2026-12-02T10:41:14Z
relationships:
  - target: "[[concepts/native-shell-bundled-renderer]]"
    type: implements
  - target: "[[references/previewmd-architecture]]"
    type: related_to
  - target: "[[skills/swift-text-editor-performance]]"
    type: uses
---

# PreviewMD

PreviewMD 是一个**原生 macOS Markdown 阅读与编辑应用**，由 Adam Jesionkiewicz 创立、Apache-2.0 开源。它把 Markdown 当成“值得完成的文档”而不是“渲染结果”：原生窗口、标签页、文件夹、Quick Look、打印与导出，配合一个**完全离线、随包内置**的 WebKit 渲染器。

- 仓库：<https://github.com/ashtree74/PreviewMD>
- 许可：Apache-2.0（官方构建由 Astrography Sp. z o.o. 的开发者账号签名/公证，但版权与治理归作者）
- 平台：macOS 14+；Swift 6.1；Universal 2（arm64 + x86_64）
- Bundle ID：`pl.jesion.previewmd`
- 最近发布：**1.9 (13)**（仓库内 `docs/releases/PreviewMD-1.9-13.json`）

## 功能面

| 类别 | 能力 |
|---|---|
| 阅读 | GFM、表格、任务列表、alerts、脚注、badges；阅读宽度/主题/深色模式；focus mode |
| 编辑 | 直接在渲染文档中富文本编辑；源码编辑；源码/预览/分屏同步 |
| 渲染 | Mermaid 图、KaTeX 数学、代码高亮、本地图片、相对链接，全部离线 |
| 工作区 | 标签页、最近文件、置顶、文件夹树、全文搜索、拖放 |
| 系统集成 | 沙盒 Quick Look 扩展、打印、PDF 导出、富文本复制、DOCX 导出 |
| 落地页 | 无依赖 Python 服务 + SQLite 邮件列表；下载点击只做聚合计数，不存 IP |

## 架构一句话

**Swift 拥有文档、窗口、文件访问、原生编辑与导出；一个随包内置的 HTML/CSS/JS 渲染器拥有 Markdown 呈现。** 这条边界让应用保持深度原生，同时给未来 Windows/Linux 端口留下可复用的渲染层。详见 [[references/previewmd-architecture]]。

## 关键产品不变量（来自 AGENTS.md）

- 干净启动进入空状态，不打开 README 或 demo；关闭最后一个标签回到空状态。
- Finder/Dock 打开的文件进入现有主窗口的标签，不新建窗口。
- 文件夹加载不阻塞主线程；打开文件夹不自动打开任何文档。
- 侧边栏/检查器默认折叠，展开约 200 pt。
- 表格、Mermaid、KaTeX、代码高亮、本地图片、相对链接必须继续离线可用。
- Quick Look 扩展随应用打包，复制到 Applications 并打开一次即可注册，不需要用户跑 `pluginkit`。
- Focus mode 隐藏 chrome 但不重建 web view，保留阅读位置。
- 渲染器名称只出现在 About 窗口（许可证要求），不在任何用户界面宣传。

## 边界

- **仅 macOS**。项目鼓励端口，但 Quick Look、签名、统一工具栏、Universal 2 都是 macOS 专属；`docs/PORTING.md` 给出可移植契约的假设，而不是承诺。
- 渲染依赖仍是 WebKit：系统 WebKit 的行为变化会影响呈现，尽管资源是 pinned 的。
- 原生源码编辑器是 `NSTextView`，不是 SwiftUI `TextEditor`；跨平台端口需要替换这一层。^[inferred]

## Related

- [[concepts/native-shell-bundled-renderer]] — 从本项目抽象出的架构模式
- [[references/previewmd-architecture]] — Swift ↔ JS 桥、离线渲染与 Quick Look 细节
- [[skills/swift-text-editor-performance]] — issue #24 的原生编辑性能优化
- [[entities/textual]] — SwiftUI 文本渲染引擎，另一条技术路线
- [[entities/markdownview]] — SwiftUI Markdown 渲染库
- [[entities/swift-markdown]] — Apple 的 Markdown 解析库

## Sources

- <https://github.com/ashtree74/PreviewMD> — README、AGENTS.md、CLAUDE.md、docs/（2026-12-02 克隆读取，v1.9-13；无本地快照）
