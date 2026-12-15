---
title: 原生外壳 + 内置 Web 渲染器
category: concepts
tags: [macos, swift, design-patterns, markdown, concept]
aliases: [native shell bundled renderer, 原生外壳渲染器模式]
sources:
  - "repo:github.com/ashtree74/PreviewMD"
summary: >-
  让原生代码拥有文档、窗口与文件系统，让随包内置的 Web 渲染器拥有排版与富内容；两者用窄 JSON 契约通信、资源完全离线，兼顾原生体验与 Web 排版生态。
valid_from: 2026-12-02
provenance:
  extracted: 0.35
  inferred: 0.62
  ambiguous: 0.03
base_confidence: 0.54
lifecycle: draft
lifecycle_changed: 2026-12-02
tier: supporting
created: 2026-12-02T10:41:14Z
updated: 2026-12-02T10:41:14Z
relationships:
  - target: "[[entities/previewmd]]"
    type: derived_from
  - target: "[[references/previewmd-architecture]]"
    type: related_to
---

# 原生外壳 + 内置 Web 渲染器

## 模式

```text
原生外壳（窗口 / 文件 / 编辑 / 导出 / 系统集成）
        │  JSON state ↓      narrow events ↑
内置渲染器（HTML/CSS/JS，随应用打包，零网络）
```

[[entities/previewmd]] 是这一模式的完整实现：Swift/SwiftUI 拥有文档状态、标签、文件夹、Quick Look、打印与 PDF/DOCX 导出；一个内联了 markdown-it、highlight.js、KaTeX、Mermaid 的 `WKWebView` 拥有全部 Markdown 呈现。桥只有两条方向：一个 `RenderPayload` 进，几个窄消息通道出。^[inferred]

## 为什么成立

- **原生体验来自外壳**：真实窗口、菜单、标签、拖放、Quick Look、辅助功能，这些是 Web 应用最难做好的部分。
- **排版与富内容来自 Web 生态**：Markdown、数学、图表、代码高亮、表格的成熟实现都在 JS 侧；用 Swift 重写等于重造轮子。
- **离线是硬约束，不是优化**：所有依赖内联进 HTML shell，字体改写成 bundle URL，资源不发起网络请求。这样文档不离开本机，渲染结果也可复现。^[inferred]

## 契约设计要点

| 要点 | 做法 | 失败模式 |
|---|---|---|
| 状态传递 | 单一 Codable payload → JSON → `evaluateJavaScript` | 字段爆炸、序列化成本 |
| 增量更新 | 只有 markdown/theme 变化才全量重渲染；布局/搜索/滚动走增量函数 | 每次编辑全量重解析，输入延迟 |
| 资源解析 | `baseURL` = 文档父目录；本地图片走自定义 scheme | 给 Web 进程过宽文件权限 |
| 事件回传 | 窄消息通道（复制、编辑器、分屏同步） | 双向通道过多，难以推断状态 |
| 双实现一致性 | outline 等派生数据两侧独立计算 | 编号漂移导致导航断裂 |
| 安全 | 只暴露必要资源；链接按 scheme 分流 | 本地文件被渲染内容读取 |

## 代价

- **两套运行时**：Swift + WebKit，调试跨进程，性能分析要区分原生/JS/IPC。
- **双份解析**：像 outline 这种数据，Swift 与 JS 各算一次；必须靠测试或契约保持同步。
- **包体与升级**：vendored 渲染库增加应用体积；升级一个库要同步资源、许可证与测试。
- **平台耦合**：模式可移植，但外壳适配（WebKit、Quick Look、签名）不可移植；端口应替换适配层，而不是复制 macOS chrome。^[inferred]

## 何时用

适合：文档阅读器、Markdown 编辑器、报表/预览工具——**排版复杂、需要原生文件与系统集成、且必须离线**。  
不适合：纯文本或简单列表（原生控件足够）、必须与宿主 UI 完全同构的界面、无法接受 WebKit 体积/行为变化的场景。^[inferred]

## 可移植性

[[references/previewmd-architecture]] 的端口指南给出的原则是：**先从两个可工作的实现里抽取契约，而不是为想象中的平台设计契约**。渲染器与其 fixtures 是候选共享层；窗口、文件权限、签名、Quick Look 属于宿主适配。^[inferred]

## Related

- [[entities/previewmd]] — 参考实现
- [[references/previewmd-architecture]] — 桥、离线资源与 Quick Look 细节
- [[entities/textual]] — 纯 SwiftUI 文本渲染的另一条路线
- [[entities/markdownview]] — SwiftUI Markdown 渲染库
- [[concepts/swiftui-framework]] — 原生外壳基础
- [[skills/uiviewrepresentable-uitextview-rich-text]] — 原生富文本编辑的对照方案

## Sources

- <https://github.com/ashtree74/PreviewMD> — README、CLAUDE.md、docs/PORTING.md（2026-12-02 克隆读取）
