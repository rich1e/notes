---
title: Swift 原生文本编辑性能优化（PreviewMD 实证）
category: skills
tags: [swift, performance, markdown, skill]
aliases: [Swift text editor performance, NSTextView performance]
sources:
  - "repo:github.com/ashtree74/PreviewMD"
summary: >-
  PreviewMD issue #24 的三项优化：文档存储一次性物化 UTF-8（统计 25ms→6.9ms）、隐藏源码列延迟工作、可见更新只替换变化的 UTF-16 区间并增量高亮；附可复现的测量方法。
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
  - target: "[[references/previewmd-architecture]]"
    type: related_to
---

# Swift 原生文本编辑性能优化（PreviewMD 实证）

> 样本：126,669 UTF-8 bytes 的真实 Markdown；环境：同一台 arm64 Mac / macOS 27 (26A428) / Swift 6.4 / release 优化 / SDK 27；16 次单字符编辑，间隔 60 ms（暂停不计入），取中位数。

## 三项有效改动

### 1. 一次性物化连续 UTF-8

`NSTextView.string` 上的阅读统计约 **25 ms**；把文档存储中的文本物化为连续 UTF-8 后降到 **6.7–6.9 ms**（含转换）。重复遍历 foreign string 是主要成本；物化后仍保留 Swift 的单词/字素计数语义。

### 2. 隐藏列延迟工作

源码列隐藏时，富文本编辑仍会更新并重新着色整个源码编辑器。改动后：

- 隐藏列的工作推迟到列被显示时；
- 隐藏编辑器主动 resign focus，避免发布过期的键盘输入；
- 视图与选区在重新显示时保留。

### 3. 可见更新只替换变化的 UTF-16 区间

富文本 → 源码的回显不再全量重写：

- 只替换变化的 UTF-16 range，保留区间外 attributes；
- 增量高亮；
- range 计算保留 surrogate pair；
- 覆盖拆分行的移动后缀，避免富文本回显与 Undo 残留旧语法色；
- 代码围栏编辑与外观变化仍走全量高亮。

## 结果（中位数，ms）

| 模式 | 输入操作 before → after | 文档修订 before → after | 修订 + 强制原生显示 before → after |
|---|---|---|---|
| Markdown | 26.87 → 8.56 | 26.88 → 8.57 | 65.68 → 52.35 |
| Preview | 1.71 → 1.81 | 74.12 → 50.21 | 75.30 → 52.02 |
| Split，Markdown 输入 | 27.43 → 8.93 | 27.44 → 8.94 | 74.60 → 59.44 |
| Split，Preview 输入 | 1.71 → 2.03 | 74.13 → 20.07 | 75.83 → 67.25 |

补充观测：

- 源码-only 编辑触发 **0 次**全量预览渲染；split 源码编辑触发 16 次必要的可见渲染；富文本编辑触发 **0 次**回显渲染。
- 原生输入包含同步 AppKit 回调；富文本输入包含 WebKit IPC，DOM 插入本身不是主要收益来源。

## 测量方法（可复用）

1. 用**同一台机器、同一 SDK、release 优化**跑 baseline 与 patch，顺序执行，避免竞争构建。
2. baseline 用同版本 main 的干净 archive，配合同一个 profiling test。
3. 每次输入后留固定暂停（此例 60 ms），暂停时间从统计中排除。
4. 记录中位数、原始 JSON（before/after），不要只报最好成绩。
5. 明确区分「自动化工作流计时」与「物理按键到像素延迟」；后者包含调度与绘制。
6. 16 个样本时 p95 等于最大值，不要把它当稳定尾延迟。

## 注意事项

- 这些收益主要来自**减少重复遍历与无效工作**，不是把渲染搬到更快的地方。^[inferred]
- 隐藏列延迟要同时处理焦点，否则会留下“看不见但仍在接收输入”的编辑器。
- 增量替换必须保留 surrogate pair 与区间外属性；否则会出现字符损坏或样式丢失。
- CI 没有强制时间阈值；性能测试是 opt-in，需要环境变量才运行。

## 适用清单

- [ ] 文本统计是否在 `NSTextView.string` 上反复遍历？
- [ ] 隐藏的编辑器是否仍在做高亮/布局？
- [ ] 富文本回显是否全量重写源码？
- [ ] 增量替换是否处理 surrogate pair 与移动后缀？
- [ ] 是否有 before/after 原始数据，而不只是结论？

## Related

- [[entities/previewmd]] — 优化所在的应用
- [[references/previewmd-architecture]] — 源码编辑器与渲染桥的关系
- [[concepts/swiftui-framework]] — SwiftUI 外壳
- [[skills/uiviewrepresentable-uitextview-rich-text]] — 另一条原生富文本编辑路线

## Sources

- <https://github.com/ashtree74/PreviewMD/blob/main/docs/EDITING_PERFORMANCE.md> — 原始测量与改动说明（2026-12-02 克隆读取）
