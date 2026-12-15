---
title: PreviewMD 架构：Swift 外壳与离线渲染桥
category: references
tags: [macos, swift, markdown, codebase-structure, reference]
aliases: [PreviewMD architecture, PreviewMD bridge]
sources:
  - "repo:github.com/ashtree74/PreviewMD"
summary: >-
  PreviewMD 的分层与桥接：AppState 单一状态源、MarkdownWebView 的 JSON payload 桥、全量与增量渲染分工、文档相对 baseURL、自定义图片 scheme、双份 outline 与 Quick Look 沙盒约束。
valid_from: 2026-12-02
provenance:
  extracted: 0.88
  inferred: 0.10
  ambiguous: 0.02
base_confidence: 0.54
lifecycle: draft
lifecycle_changed: 2026-12-02
tier: supporting
created: 2026-12-02T10:41:14Z
updated: 2026-12-02T10:41:14Z
relationships:
  - target: "[[entities/previewmd]]"
    type: derived_from
  - target: "[[concepts/native-shell-bundled-renderer]]"
    type: related_to
---

# PreviewMD 架构：Swift 外壳与离线渲染桥

> 源码约 11k 行 Swift（42 个 Swift 文件）+ 内置 JS 渲染器；SPM 工程，无 `.xcodeproj`。

## 模块地图

| 文件 | 职责 |
|---|---|
| `AppState.swift` | 唯一 `@MainActor ObservableObject`：打开文档/标签、选中项、外观设置、最近文件（上限 18，按 `standardizedFileURL` 去重）；持有 `RendererController` |
| `MarkdownWebView.swift`（2072 行） | `NSViewRepresentable` 包 `WKWebView`；`RenderPayload` 编解码；全量/增量渲染；JS 消息通道；PDF 导出入口 |
| `MarkdownSourceEditor.swift` | 原生 `NSTextView` 源码编辑器；高亮、选区、隐藏列延迟 |
| `WorkspaceView.swift`（2833 行） | 主窗口：`NavigationSplitView` + `.inspector`、标签栏、三种显示模式、阅读宽度尺、状态栏、空状态与拖放 |
| `Models.swift` | `MarkdownOutline`（ATX 标题扫描 + 代码围栏状态）、文档模型 |
| `FolderWorkspace.swift` / `FolderSearch.swift` | 文件夹树发现与全文搜索 |
| `ExternalChanges.swift` | 外部文件变更检测与冲突处理 |
| `DocumentIO.swift` | 读写 Markdown、编码/换行归一 |
| `DOCXDocumentWriter.swift` | DOCX 导出（763 行） |
| `PortableRichTextClipboard.swift` | HTML/RTFD/RTF 富文本复制，RTF 无损时优先 |
| `LocalImageSchemeHandler.swift` | 自定义 scheme 提供本地图片，避免给 Web 进程宽泛文件访问 |
| `PreviewMDQuickLook/PreviewViewController.swift` | 沙盒 Quick Look 扩展，独立渲染 |

## 渲染桥

- **自包含 HTML shell**：`RendererAssets.shellHTML(...)` 把 `markdown-it`、`markdown-it-footnote`、`highlight.js`、`katex`、`mermaid` 与 CSS **内联**进 `<script>`/`<style>`，不发起任何网络请求。
- **Swift → JS**：所有状态打包成一个 `RenderPayload`（Codable → JSON），通过 `evaluateJavaScript` 调用 `window.previewmd*`。
- **JS → Swift**：窄消息通道——`copyText`（代码块纯文本）、`copyRichText`（可移植 HTML/RTFD）、编辑器、图片、分屏同步。
- **全量 vs 增量**：`RenderPayload.requiresFullRender` 只在 `markdown`、`theme`、`systemDark` 变化时触发 `previewmdRender`；阅读宽度、纸张画布、搜索文本、outline 目标分别走 `previewmdSetLayout` / `previewmdFind` / `previewmdScrollTo`，不重新解析。`renderVersion` 防止过期的异步图表渲染回写。

### baseURL 与链接

`WKWebView.baseURL` 指向**文档父目录**（showcase 用 bundle 资源目录），相对图片与链接因此可解析。改 baseURL 会强制整壳重载；只改 payload 字段不会。`decidePolicyFor` 拦截点击：本地 Markdown 在新标签打开，http/https/mailto 交给系统浏览器。

### KaTeX 字体

内置 KaTeX CSS 里的 web-font URL 在加载时被重写为 `Bundle.module` 的绝对字体 URL（`rewrittenKaTeXCSS`），保证数学字体离线可用。

## 双份 outline 的同步风险

`MarkdownOutline.headings`（Swift）扫描源码 ATX 标题、跟踪代码围栏状态，按文档顺序分配 `heading-0`、`heading-1`…；`renderer.js` 独立给渲染后的 `<h*>` 分配**相同** ID。检查器的 outline 按钮设置 `state.outlineTarget = "heading-<n>"`，由渲染器滚动过去。**改任一侧的编号规则都必须同步改另一侧，否则导航断裂。** 这是全项目最明确的“双实现必须一致”契约。

## 本地图片：自定义 scheme

WebKit 的内容进程默认不能读用户目录。`LocalImageSchemeHandler` 注册 `previewmd-local-image://resource?source=<relative-path>`：

1. 只接受该 scheme + host `resource` + 非空 `source`；
2. 相对 `baseURL` 解析成 file URL；
3. 必须是 regular file、UTType 为 image、≤ 100 MB；
4. `Data(contentsOf:options:.mappedIfSafe)` 读取，支持任务取消。

这样渲染器保持离线，又不把整个文件系统暴露给 Web 进程。

## Quick Look 扩展

- 独立 `PreviewMDQuickLook.appex`，随应用打包，无需单独安装。
- `WKWebViewConfiguration.websiteDataStore = .nonPersistent()`；`javaScriptCanOpenWindowsAutomatically = false`。
- 用 security-scoped URL 读取文件，`loadHTMLString(html, baseURL: 父目录)`。
- Finder 沙盒下文档相对图片不可达——扩展必须显示“在 PreviewMD 中打开”的提示，而不是破图；主应用的本地图片能力不受影响。
- Quick Look 可执行文件同样必须是 Universal 2。

## 导出与剪贴板

- **PDF**：`RendererController.exportPDF` 走 PDFKit；打印操作在 `run()` 返回后仍可能被 Quartz 使用，因此保留 `PDFDocument` 与 `NSPrintOperation` 直到下一次打印。
- **DOCX**：`DOCXDocumentWriter` 生成可编辑 Word 文档。
- **富文本复制**：`PortableRichTextClipboard` 提供 HTML/RTFD，RTF 仅在无损时使用。

## 测试面

`Tests/PreviewMDTests/` 覆盖 AppState 不变量、窗口布局、文件夹工作区、外部变更、split 同步、编辑器序列化、渲染器审计、PDF 导出、DOCX、Quick Look、性能（opt-in）。另有 `site/` 的 Python 与 Node 测试。性能优化见 [[skills/swift-text-editor-performance]]。

## Related

- [[entities/previewmd]] — 产品与功能面
- [[concepts/native-shell-bundled-renderer]] — 由此架构抽象出的模式
- [[skills/swift-text-editor-performance]] — 原生编辑性能
- [[concepts/swiftui-framework]] — SwiftUI 外壳基础
- [[skills/uiviewrepresentable-uitextview-rich-text]] — 另一条原生文本编辑路线

## Sources

- <https://github.com/ashtree74/PreviewMD> — CLAUDE.md、AGENTS.md、docs/PORTING.md、源码（2026-12-02 克隆读取）
