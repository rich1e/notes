---
title: Day One 风格照片库多选与预热加载
category: project
tags: [ios, swiftui, photos, performance, app-architecture]
relationships:
  - target: "[[projects/dayfold/skills/entry-editor-image-dirty-tracking]]"
    type: related_to
  - target: "[[projects/dayfold/concepts/architecture-overview]]"
    type: uses
sources: [projects/dayfold, docs/subsystems/media.md]
summary: >-
  自研 Photos 框架深色多选选择器：PHCachingImageManager 组级视口预热、
  .opportunistic 二次回调、≤2048px 选择器内统一降采样回传，配合照片
  EXIF 时间/坐标锚点采纳与代际校验反向地理编码。
provenance:
  extracted: 0.85
  inferred: 0.13
  ambiguous: 0.02
base_confidence: 0.90
lifecycle: reviewed
lifecycle_changed: 2026-09-02
created: 2026-08-05T10:00:00Z
updated: 2026-12-25T03:26:14Z
---

# Day One 风格照片库多选与预热加载

## Context
系统提供的 `PHPickerViewController` 在需要复杂自定义展示（如深色主题、按日分组带时间区间、序号角标连续多选）时受限于系统 UI 且大图加载响应较慢。使用 `Photos` 框架自建图片库选择器，需要在滚动流畅度、内存占用、异步加载时序以及照片元数据与日记条目时间的联动上做精细控制。

## Architecture & Implementation

### 1. 视口预热与轻量模型解耦
- **轻量模型持有**：UI 层与列表仅持有包含 `PHAsset` 的轻量结构体 `LibraryPhoto`，不直接在模型层常驻位图。
- **分组与区间计算**：按 `Calendar.current.startOfDay(for: creationDate)` 归类为 `PhotoDayGroup`，组内倒序；提取该组最早与最晚拍摄时间拼接为「HH:mm–HH:mm」或单张「HH:mm」。
- **区间顺序与未知日期组**：区间按「晚–早」（`latest–earliest`）拼接，与组内倒序一致；无拍摄时间的照片归入置底的「未知日期」组（`dayStart = .distantPast`），天与天之间同样倒序。
- **组级视口预热**：在 `LazyVStack` 的 `Section.header` 挂载 `.onAppear` 与 `.onDisappear`，调用 `PHCachingImageManager.startCachingImages` 与 `stopCachingImages`，按当前单元格点阵尺寸（`side × UIScreen.main.scale`）批量预热。

### 2. Opportunistic 缩略图请求与生命周期管理
- **请求策略**：使用 `.opportunistic` 交付模式配合 `isNetworkAccessAllowed = false`。
- **二次回调处理**：同一 `requestID` 会先快速返回本地低清/缓存位图，随后返回高清位图；View 层的 `@State image` 直接接收回调即可实现平滑的从模糊到清晰过渡。
- **滚动取消**：单元格 `.onDisappear` 调 `service.cancelThumbnail(requestID)`（内部 `imageManager.cancelImageRequest`）并把 `requestID` 置 nil，快速滑动时及时释放无效渲染算力。

### 3. 选择器内统一解码（降采样 ≤2048px）
- **避免原图内存爆炸**：用户点击「完成」后，在选择器内部异步调 `service.loadPickedPhotos(ids:)`，逐个 `requestImage(for:targetSize:contentMode:options:)`，`targetSize = maxPickDimension(2048) × UIScreen.main.scale`、contentMode `.aspectFit`、`deliveryMode = .highQualityFormat`、`isNetworkAccessAllowed = true`（允许 iCloud 下载），跳过 `PHImageResultIsDegradedKey` 的降级回调，拿到 `UIImage` 后包成 `PickedPhoto` 经 `onDone` 一次性回传。
- **逐张落盘 + 逐张脏标记**：编辑器 ViewModel 的 `addPickedPhotos(_:)` 逐张 `await MediaService.shared.saveImage(photo.image)` 立即落盘拿真实 filename，再逐张 `insertSavedImage(filename:image:)` → `imagesMap[filename] = image`（每张都触发一次 `didSet` 置 `imagesChanged`）并把 `![](filename)` 插入正文；插入未生效则回滚 `content` / `imagesMap` 并 `deleteImage`（配合 [[projects/dayfold/skills/entry-editor-image-dirty-tracking]]）。

### 4. 附件拍摄时间与位置采纳
- **Anchor 选择**：多选照片中取带拍摄时间且时间最早的照片作为 `anchor`。
- **合并策略**：连续多批选图时与已有 `pendingMetadata` 比较，仅当新批次包含更早时间时才更新 anchor 时间，旧有已解析或解析中的坐标/地名保留。
- **代际作废机制（Generation Check）**：反向地理编码 `CLGeocoder.reverseGeocodeLocation` 为异步操作，维护 `placeResolveGeneration: Int`。当用户取消选图、重新选图或放弃采纳时递增代际，在途网络回调到达后校验代际，防止失效地名覆盖最新状态。
- **Alert 时序保护**：SwiftUI 中弹窗关闭时会先触发绑定值的 `set(false)` 再执行按钮 action。使用 `metadataConfirmConsumed` 状态标志位，确保点击「是，使用」时不会被关闭流程的默认 `decline` 逻辑覆盖。

### 5. 权限分级与降级兜底
- `.authorized` / `.limited`：展示自定义深色分组网格；`.limited` 状态顶部追加横条引导「选择更多照片」，调用系统 `PHPickerViewController`（可免额外权限访问全部照片）补选。
- `.denied`：展示深色引导页，提供「前往设置」跳转 URL 与「从系统相册选择」（PHPicker 兜底）双入口。
- `.restricted`：只展示深色引导页与「无法访问照片」文案，两个入口都不提供（`onOpenSettings` / `onUseSystemPicker` 均为 nil）。

## Key Code Reference

```swift
// PhotoLibraryService.swift - 预热与缩略图获取
func requestThumbnail(
    _ photo: LibraryPhoto,
    cellSize: CGSize,
    onImage: @escaping (UIImage) -> Void,
) -> PHImageRequestID {
    let options = PHImageRequestOptions()
    options.deliveryMode = .opportunistic
    options.isNetworkAccessAllowed = false
    options.isSynchronous = false
    let scale = UIScreen.main.scale
    let targetSize = CGSize(width: cellSize.width * scale, height: cellSize.height * scale)
    return imageManager.requestImage(for: photo.asset, targetSize: targetSize, contentMode: .aspectFill, options: options) { image, _ in
        // opportunistic：先回调 degraded 低清再回调 final，后到覆盖先到即可
        guard let image else { return }
        onImage(image)
    }
}
```

## Related
- [[projects/dayfold/skills/entry-editor-image-dirty-tracking]] — 图片保存脏标记与延迟删除机制
- [[projects/dayfold/concepts/architecture-overview]] — Dayfold 架构概览与状态流转
- [[projects/dayfold/dayfold]] — Dayfold 项目主索引

## 复核记录（2026-12-25，对照 dayfold 仓库 HEAD cf93476e）
- 源：`dayfold/dayfold/Services/PhotoLibraryService.swift:69,91-115,188-214,243-286` · `dayfold/dayfold/Views/Entry/Components/PhotoLibraryPickerView.swift:44-45,209-214,362-376,471-476` · `dayfold/dayfold/Services/ViewModels/EntryEditorViewModel.swift:775-812,814-830,865,1244`
- 修正 6 条：
  - 「`requestThumbnail(…completion: @escaping (UIImage?) -> Void)` + `resizeMode = .fast` + `DispatchQueue.main.async`」→「`onImage: @escaping (UIImage) -> Void`（非可选、`guard let image`）；无 `resizeMode`；无 `DispatchQueue.main.async`；多 `isSynchronous = false`」
  - 「单元格 `.onDisappear` 触发 `cancelImageRequest(requestID)`」→「`service.cancelThumbnail(requestID)`（内部 `imageManager.cancelImageRequest`）并置 nil」
  - 「`.denied` / `.restricted` 都提供『前往设置』+『从系统相册选择』双入口」→「只有 `.denied` 有双入口；`.restricted` 两个入口均为 nil」
  - 「选择器内解码：长边 2048px、aspectRatio .fit、允许 iCloud 下载」→「补 `deliveryMode = .highQualityFormat`（非 `.opportunistic`）、`targetSize = 2048 × scale`、跳过 degraded 回调、包成 `PickedPhoto`」
  - 「ViewModel 收到回调后单次 `images.append(contentsOf:)`，仅触发一次 `imagesChanged`」→「`addPickedPhotos(_:)` 逐张 `saveImage` 落盘 + 逐张 `insertSavedImage` 写 `imagesMap`（每张触发一次 `didSet`）」
  - 「区间拼接为「HH:mm–HH:mm」」→ 明确顺序为「晚–早」，并补「未知日期」置底组与天间倒序
- 无法核实 3 条：
  - 「代际作废机制：用户取消选图、重新选图或放弃采纳时递增代际」— 代码只在 `declineApplyPhotoMetadata()`（`:865`）与 `resolvePhotoPlaceName()`（`:1244`）递增，「取消选图」路径未见递增（保留原句）
  - 「`.opportunistic` 二次回调让 View 层实现从模糊到清晰过渡」— 服务侧注释一致（`PhotoLibraryService.swift:206`），视图层过渡效果无法从源码判定（保留原句）
  - 「`PHPickerViewController` 大图加载响应较慢」— 动机性判断（保留原句）
