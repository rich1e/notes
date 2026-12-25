---

title: Dayfold 架构概览
category: project
tags:
  - ios
  - swiftui
  - core-data
  - app-architecture
relationships:
  - target: "[[projects/dayfold/dayfold]]"
    type: related_to
sources: [projects/dayfold, docs/PROJECT_OVERVIEW.md]
summary: >-
  抽屉式根容器 + MVVM + 共享 CoreDataStack 单例：App 注入 viewContext，
  View 全部通过 @Environment 取 context，ViewModel 用 @StateObject 持有并保存。
provenance:
  extracted: 0.70
  inferred: 0.25
  ambiguous: 0.05
base_confidence: 0.80
lifecycle: reviewed
lifecycle_changed: 2026-08-03
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.7"
tier: core
created: 2026-06-29T00:00:00Z
updated: 2026-12-25T03:26:14Z
---

# [[projects/dayfold/dayfold|Dayfold]] 架构概览

## 三层结构

```
App (dayfoldApp)
  └─ WindowGroup
     ├─ securityManager.isLocked ? LockScreenView : MainView
     └─ .environment(\.managedObjectContext, coreDataStack.viewContext)
        + .environmentObject(securityManager / coreDataStack / reminderManager / syncEngine)
        .onAppear { coreDataStack.createPresetTags() }

MainView (根容器)
  ├─ DrawerView (DrawerTab 枚举, 85% 屏宽抽屉, ZStack 底层)
  │    └─ 抽屉二级页 DrawerDetailContainer { DrawerDetailRouter(tab:) }
  └─ DrawerDragLayer 内容区 (上层, 承载拖动位移)
     ├─ HomeView (封面墙 / 列表模式, isListMode 切换)
     └─ 顶部按钮浮层 (menucard 开合抽屉 + 列表模式切换)
```

- 抽屉分三组：`ACCOUNT & DATA`（icloud / memories / emotion / stats）、`PREFERENCES`
  （notifications / settings / security / trash）、`ABOUT`（about）。
- 抽屉行点击后不切主内容区，而是在抽屉内滑出二级页：`DrawerDetailContainer` 提供页头与
  右滑返回，内容由 `DrawerDetailRouter` 按 `DrawerTab` 分发（`TrashView` / `SettingsView` /
  `SecuritySettingsView` / `StatsView` / `OnThisDayView` / `EmotionWaveView` /
  `NotificationsSettingsView` / `iCloudSyncDetailView` / `AboutView`）。
- 日历 / 照片墙 / 地图不在抽屉里，由 `NotebookDetailView` 的 `sheetMode` 枚举按需弹出
  `CalendarView` / `PhotoWallView` / `MapView`。
- 内容区只有 `HomeView`；抽屉开合由 `drawerOpen` + `DrawerDragState`（`@Observable`）驱动，
  位移渲染下沉到 `DrawerDragLayer`，避免每帧重算带 `@FetchRequest` 的 `HomeView`。

## 数据流

1. `dayfoldApp` 用 `@StateObject private var coreDataStack = CoreDataStack.shared` 拿到单例，
   把 `viewContext` 注入 SwiftUI 环境，同时注入 `securityManager` / `coreDataStack` /
   `reminderManager` / `syncEngine` 四个 `environmentObject`。
2. View 侧 context 有两条来源：容器型 View（`HomeView` / `DrawerView` / `MapView` 等）由父层
   以 `context:` 参数显式传入；叶子 View 用 `@Environment(\.managedObjectContext)` 取。
   sheet / cover 内必须再显式 `.environment(\.managedObjectContext, …)`
   （见 [[projects/dayfold/concepts/swiftui-context-propagation]]）。
3. 列表型 View 走 `@FetchRequest`（自动响应增删）。
4. 编辑/操作型 View 持有 `@StateObject EntryEditorViewModel(context:)`，VM 改完用
   **自己的** `viewContext.save()` 落盘（生产即 `CoreDataStack.shared.viewContext`），再经
   `SyncEngine.shared.recordSaveAndEnqueueUpload` 入 outbox 触发同步。

## MVVM 边界

- ViewModel 多数是 `@MainActor ObservableObject`，发布 `@Published` 字段给 View；
  `EntryListViewModel` / `TagManagerViewModel` / `TimelineViewModel` 未标 `@MainActor`。
- View 不直接写 Core Data，写操作经 ViewModel → `viewContext.save()`。`CoreDataStack` 的
  写入主路径是 `backgroundContext` / `saveInBackground(_:completion:)`，`save()` 是
  `throws` 的主线程兜底路径。
- `EntryEditorViewModel` 同时承担：表单状态、auto-save 定时器（2s）、位置/天气拉取、
  图片脏标记。
- `TimelineViewModel` 负责月历圆点 Map、月份导航、选中日期条目查询。

## 服务层（`Services/`）

| 服务 | 职责 | 线程 |
| --- | --- | --- |
| `CoreDataStack` | 单例；lazy 本地 `NSPersistentContainer`（CloudKit 镜像已移除，同步由自建 `SyncEngine` 负责）；只开 `NSPersistentHistoryTrackingKey`；写主路径 `backgroundContext` | Main + 私有队列 |
| `MediaService` | 明文通道 `Documents/Media/*.jpg` + 密文通道 `Documents/Attachments/*.dfblob`（按笔记本加密状态分通道）；`isValidFilename` 防路径穿越；100pt 缩略图生成 | 私有 `fileQueue` |
| `LocationService` | `@MainActor` 包装 `CLLocationManager`，反向地理编码 `placeName` / `placeAddress` | Main |
| `DayfoldWeatherService` | `actor` 统一天气门面（仅 WeatherKit）；落库路径 `realSnapshot` 绝不返回 mock，展示路径 `currentSnapshot` 允许兜底；返回 `WeatherSnapshot?` | async |
| `SecurityManager` | `@MainActor`；已设定应用密码（hash + salt）+ Face ID + 4 档锁屏宽限（马上 / 1 / 5 / 15 分钟）；启动是否锁屏只由「是否已设定应用密码」决定 | Main + async |
| `CardExporter` | `@MainActor struct` + 静态方法：把任意 SwiftUI 视图渲染为 UIImage（3x）并存系统相册 | Main |

## 已知设计权衡 ^[inferred]

- **不用 TabBar 用抽屉**：项目刻意"温暖文艺"，避免 iOS 通用 TabBar 的工具感。代价是
  内容区被 85% 屏宽抽屉遮挡（`MainView.swift` 里 `drawerWidth = geo.size.width * 0.85`），
  需要靠 `drawerOpen` toggle 控制可见性；抽屉另挂左缘右滑打开 / 全屏左滑收起两个
  `EdgePanGesture`，位移与开合状态分离以保持跟手。
- **CoreDataStack 只保留持久化历史跟踪**：开启 `NSPersistentHistoryTrackingKey` 供
  `SyncEngine` 的 change scanner 消费；`NSPersistentStoreRemoteChangeNotificationPostOptionKey`
  与 `.NSPersistentStoreRemoteChange` 监听随 CloudKit 镜像一并移除。视图刷新靠
  `viewContext.automaticallyMergesChangesFromParent` + 显式 `viewContext.save()`。
- **ViewModel 不持有 `viewContext` 为单例**：`EntryEditorView.init` 接收外部 context 构造 VM，
  编辑时再次 `.environment(\.managedObjectContext, context)` 注入 sheet 内容。Bug 历史上
  多次出现 sheet/cover 内写入不刷新列表（见 commit `54c75ce`）。

## 复核记录（2026-12-25，对照 dayfold 仓库 HEAD cf93476e）
- 源：`dayfold/dayfold/Views/MainView.swift:51,57,84-88` · `dayfold/dayfold/Views/Drawer/DrawerView.swift:9-29` + `DrawerDetailRouter.swift:27-64` · `dayfold/dayfold/Services/CoreDataStack.swift:3-9,33-46,89-111` · `dayfold/dayfold/Services/Weather/DayfoldWeatherService.swift:16-33,117,128`
- 修正 15 条：
  - 「MainTabView 根容器」→「MainView（commit `15e33b95` 改名）」
  - 「SidebarTab 枚举」→「DrawerTab 枚举（9 个 case，三组）」
  - 「ZStack 内容区 selectedTab 切换 5 个页面」→「内容区只有 HomeView，其余走抽屉二级页」
  - 「trash 用 sheet 弹出 + selectedTab 复位」→「`.trash` 由 DrawerDetailRouter 分发为抽屉二级页」
  - 「抽屉分两组：日记 / 更多」→「三组 ACCOUNT & DATA / PREFERENCES / ABOUT；日历 / 照片墙 / 地图改由 `NotebookDetailView.sheetMode` 弹出」
  - 「CloudKit 134400 降级本地」→「本地 `NSPersistentContainer`，CloudKit 镜像已移除，全仓无 134400」
  - 「双层历史跟踪 + 监听 `.NSPersistentStoreRemoteChange` 为 CloudKit 镜像刷新」→「只保留 `NSPersistentHistoryTrackingKey` 供 SyncEngine change scanner」
  - 「VM 用 `CoreDataStack.shared.save()` 触发 DidSave」→「VM 用自身 `viewContext.save()`；CoreDataStack 主写路径为 `backgroundContext`，`save()` 为 `throws` 兜底」
  - 「全部 ViewModel 都是 `@MainActor`」→「EntryList / TagManager / Timeline 三个 VM 未标 `@MainActor`」
  - 「`WeatherService` 返回 `WeatherData?`」→「`DayfoldWeatherService`（actor）返回 `WeatherSnapshot?`」
  - 「MediaService 读写 `Documents/Media/`」→「明文 `Documents/Media/*.jpg` + 密文 `Documents/Attachments/*.dfblob` 双通道」
  - 「CardExporter 单条日记渲染为分享卡图片」→「`@MainActor struct` 静态方法，渲染任意 SwiftUI 视图并存相册」
  - 「SecurityManager `LAContext` 锁屏，认证失败保持 `isLocked`」→「已设定应用密码 + Face ID + 4 档锁屏宽限；启动锁屏只由是否已设定应用密码决定」
  - 「所有 View 不在 init 里取 context，全部用 `@Environment`」→「容器型 View 由父层显式传 `context:`，叶子 View 用 `@Environment`」
  - 「`MainTabView.swift:20` 注释『整体向右滑动』」→「`MainView.swift` 的 `drawerWidth = geo.size.width * 0.85` + 两个 `EdgePanGesture`」
- 无法核实 3 条：
  - 「ViewModel 不持有 `viewContext` 为单例」— 命名与现状不对应，历史叙述源码无法否证（保留原句）
  - 「`EntryEditorView` 编辑时再次 `.environment` 注入 sheet 内容」— 当前 `EntryEditorView` 无对应写法（保留原句）
  - 「`TimelineViewModel` 负责月历圆点 Map」— 现有 `viewMode` / `selectedDate` / `currentMonth`，未见圆点 Map（保留原句）
