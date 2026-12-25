---
title: SwiftUI 上下文注入与 FetchRequest 响应
category: project
tags: [ios, swiftui, core-data, debugging]
relationships:
  - target: "[[concepts/swiftui-framework]]"
    type: uses
sources: [projects/dayfold, docs/subsystems/ENTRY_DETAIL_NAVIGATION.md]
summary: >-
  sheet / fullScreenCover 不会自动继承父视图的 managedObjectContext，
  必须显式 .environment(\.managedObjectContext, context) 否则子视图写入不刷新 @FetchRequest。
provenance:
  extracted: 0.75
  inferred: 0.20
  ambiguous: 0.05
base_confidence: 0.82
lifecycle: reviewed
lifecycle_changed: 2026-08-03
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.7"
tier: supporting
created: 2026-06-29T00:00:00Z
updated: 2026-12-25T03:26:14Z
---

# SwiftUI 上下文注入与 FetchRequest 响应

## 坑点

SwiftUI 的 `sheet(item:)` / `fullScreenCover(item:)` 默认**不会**继承父视图的
`\.managedObjectContext`，子视图若用 `@Environment(\.managedObjectContext)` 拿到的会是
SwiftUI 的占位空 context。

表现：在 sheet / cover 内的 `EntryEditorView` 保存成功（VM 用自身 `viewContext.save()`
落盘；`CoreDataStack.save()` 是 `throws` 的兜底路径），但关闭 sheet 后**外层**
`@FetchRequest` 列表不刷新。

## 修复模式

弹 sheet / cover 时显式注入。这条纪律不是无例外的：编辑器自身在部分入口
（`EntryDetailPager` / `EntryContainer`）没有注入 `managedObjectContext`，那里的子 sheet
必须改用 `viewModel.context` 注入，否则 `NotebookPickerSheet` 的 `@FetchRequest` 会拉到空
context、选本列表整个变空。sheet / cover 内不只缺 `managedObjectContext`，`theme` 与
`feedbackService` 同样要显式重注入：

```swift
.sheet(item: $newEntryDate) { item in
    EntryEditorView(
        entry: nil,
        context: viewContext,
        prefillDate: item.date,
        notebook: notebook,
    )
        .environment(\.managedObjectContext, viewContext)  // ← 必须
    .environment(\.feedbackService, FeedbackService.shared)  // ← 同理
}

.fullScreenCover(isPresented: $showingNotebook) { notebook in
    NotebookDetailView(
        notebook: notebook,
        onNewEntry: { ... },
        isPresented: $showingNotebook
    )
    .environment(\.managedObjectContext, viewContext)  // ← 必须
    .environment(\.feedbackService, FeedbackService.shared)  // ← 同理
}
```

## 历史 bug

- `54c75ce fix: fullScreenCover 和 sheet 缺少 managedObjectContext 注入，导致新增日记后列表不更新`
- `73ca97e fix: NotebookDetailView 改用 @Environment context，修复 @FetchRequest 不响应新增日记的问题`

第二个 fix 把 `NotebookDetailView` 内原来通过 `CoreDataStack.shared.viewContext` 硬取
context 的方式改为 `@Environment(\.managedObjectContext) private var context` —— 这样
一旦父视图正确注入环境，子视图就能共享同一实例。

## 验证方法

打开 sheet → 创建/编辑日记 → 关闭 sheet → 外层列表应自动出现新条目。如果不出现：
1. 检查 sheet 修饰符链上有没有 `.environment(\.managedObjectContext, ...)`。
2. 检查 sheet 内容是否在内部又用 `CoreDataStack.shared.viewContext` 重新创建了一个独立
   context（应统一从环境拿）。
3. 用 `print(context === CoreDataStack.shared.viewContext)` 在子视图内确认是同一对象。

## 关联

- `CalendarView` 内 `newEntryDate` 用 `.sheet(item:)` 而非 `.sheet(isPresented:)` +
  独立 `@State` 日期，避免 SwiftUI 同帧捕获旧 `date` 值导致 `prefillDate` 失效。
- `sheetMode` 枚举（`SheetMode?`）统一承载 `NotebookDetailView` 的多路 sheet / cover，
  避免同屏双 sheet 冲突（commit `280a4f7` 首次引入时落在 `EntryDetailView`，现仅
  `NotebookDetailView` 持有；见 [[projects/dayfold/concepts/architecture-overview]]）。

## 相关

- [[concepts/swiftui-framework]] — SwiftUI 声明式 UI 框架核心：View 协议、ViewBuilder tuple 组合、`some View` 不透明类型、布局容器、状态管理、修饰符

## 复核记录（2026-12-25，对照 dayfold 仓库 HEAD cf93476e）
- 源：`dayfold/dayfold/Views/Timeline/CalendarView.swift:115-124` · `dayfold/dayfold/Views/Home/HomeView.swift:35-59` · `dayfold/dayfold/Services/ViewModels/EntryEditorViewModel.swift:217-221` · `dayfold/dayfold/Views/Home/NotebookDetailView.swift:140,150,451`
- 修正 4 条：
  - 「`CoreDataStack.shared.save()` 返回 OK」→「VM 用自身 `viewContext.save()` 落盘，`save()` 为 `throws` 兜底路径」
  - 「sheet 样例只注入 `managedObjectContext`」→「补 `notebook:` 参数与 `.environment(\.feedbackService, FeedbackService.shared)`，并注明 theme / feedbackService 同样要重注入」
  - 「每次弹 sheet / cover 时都显式注入」→「补例外：`EntryDetailPager` / `EntryContainer` 入口的子 sheet 必须用 `viewModel.context` 注入」
  - 「`EntryDetailView` 双 sheet 冲突由 `sheetMode` 解决」→「`sheetMode` 现仅 `NotebookDetailView` 持有，`EntryDetailView` 已无该枚举」
- 无法核实 3 条：
  - 「sheet / fullScreenCover 默认不继承 `\.managedObjectContext`，子视图拿到占位空 context」— 仓库注释一致（`MainView.swift:78-80` 称「系统默认空 context」），但属运行时行为，源码无法自证（保留原句）
  - 「用 `print(context === CoreDataStack.shared.viewContext)` 确认同一对象」— 验证手法，仓库无对应代码（保留原句）
  - 「`.sheet(item:)` 避免同帧捕获旧 `date` 值」— `.sheet(item: $newEntryDate)` 成立（`CalendarView.swift:115,149`），理由无源码注释支撑（保留原句）
