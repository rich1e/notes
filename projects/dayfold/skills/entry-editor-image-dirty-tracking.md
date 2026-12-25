---
title: EntryEditor 图片脏标记
category: project
tags: [ios, swiftui, core-data, media, app-architecture]
relationships:
  - target: "[[concepts/swiftui-framework]]"
    type: uses
sources: [projects/dayfold, docs/subsystems/media.md]
summary: >-
  以正文里出现的图片文件名（MarkdownImageReferences）为唯一真相做 reconcile：
  auto-save 只增量补建缺失 MediaAsset、绝不删除；完成路径无条件全量对齐并删旧
  文件。imagesChanged 退化为 loadExistingImages 的加载竞态闸，不再门控 IO。
provenance:
  extracted: 0.80
  inferred: 0.18
  ambiguous: 0.02
base_confidence: 0.85
lifecycle: reviewed
lifecycle_changed: 2026-08-03
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.7"
tier: supporting
created: 2026-06-29T00:00:00Z
updated: 2026-12-25T03:26:14Z
---

# EntryEditor 图片脏标记

文件：`dayfold/dayfold/Services/ViewModels/EntryEditorViewModel.swift`

## 问题

`EntryEditorView` 编辑已有日记时：

1. `loadExistingImages` 异步读盘 → 拿到后写回 `self.images`。
2. 2 秒 auto-save 触发 `save()` → 若直接用当前 `images` 全量重建 `MediaAsset`，
   会把"刚加载还没编辑"的旧图全删了重建一遍（每次 auto-save 一次，磁盘抖动）。

## 解法：正文即真相的增量 / 无条件 reconcile

`save(isAutoSave:)` 不由脏标记门控，而是以**正文里出现的图片文件名**为唯一真相：
`presentFilenames = MarkdownImageReferences.filenames(in: content)`（与渲染同一个
swift-markdown 解析器，**禁止自写正则** —— `![](a.jpg "说明")` 的 title 一旦被并进
文件名，`presentSet` 就再也匹配不上真实资产），再与 `entryToSave.mediaAssetsArray` 求差。

```swift
@Published var imagesMap = [String: UIImage]() {
    didSet {
        if !isLoadingImages { imagesChanged = true }
    }
}
private var isLoadingImages = false
private var imagesChanged = false

/// 兼容已有逻辑的图片数组计算属性
var images: [UIImage] { Array(imagesMap.values) }
```

- `loadExistingImages` 把 `isLoadingImages` 置 true 期间，`didSet` 不会把
  `imagesChanged` 置 true；赋值完后再置 false。
- 用户**手动**增删图片时 `didSet` 触发，`imagesChanged = true`。
- `save()` 中分两条路径：

  ```swift
  let presentFilenames = MarkdownImageReferences.filenames(in: content)
  let presentSet = Set(presentFilenames)
  let existingFilenames = Set(entryToSave.mediaAssetsArray.map { $0.wrappedFilename })
  let projectedOnlyFilenames = ConflictMediaProjection.projectedOnlyFilenames(for: entryToSave)

  if isAutoSave {
      // 1. 只增量补建缺失的 MediaAsset、更新已有 order；绝不删除
      for (index, filename) in presentFilenames.enumerated() {
          if let existing = entryToSave.mediaAssetsArray.first(where: { $0.wrappedFilename == filename }) {
              existing.order = Int32(index)
          } else if let image = imagesMap[filename], !projectedOnlyFilenames.contains(filename) {
              let asset = MediaAsset.create(type: .photo, filename: filename, in: viewContext)
              asset.order = Int32(index)
              asset.width = Int32(image.size.width)
              asset.height = Int32(image.size.height)
              asset.thumbnailData = MediaService.shared.generateThumbnail(from: image)
              await storeImageData(for: asset, image: image, notebook: entryToSave.notebook)
              asset.uploadState = "pending"
              asset.entry = entryToSave
          }
      }
  } else {
      // 2. 完成路径：无条件按正文顺序全量 reconcile，删除不在正文里的旧资产
      //    ⚠️ 不能用 imagesChanged 守卫：用户手删正文 ![](...) 标记（跨会话）不会置位该标记，
      //       守卫下 MediaAsset 记录与物理文件会残留（Info 面板图片数虚报 + 占空间）
      let assetsToDelete = entryToSave.mediaAssetsArray.filter { asset in
          let filename = asset.wrappedFilename
          guard !presentSet.contains(filename) else { return false }
          return filename.isEmpty || !content.contains(filename)   // 文件名仍字面出现就不删
      }
      // 按正文顺序建 / 同步 MediaAsset（同上）→ 过取消闸 → 转交投影方或 viewContext.delete
      imagesChanged = false
  }
  ```

- auto-save 路径**只增量补建、绝不删除**（避免回收进行中的图，防数据丢失）；完成路径
  **无条件** reconcile，源码注释明确写「不能用 `imagesChanged` 守卫」。
- 物理文件删除只在完成路径做，且必须先过 `MediaReferenceGuard.deletableFilenames`
  （跨 Entry / 冲突投影引用裁决），再 `Task { await MediaService.shared.deleteImage(...) }`。
- 加载竞态保护：`loadExistingImages` 完成时若 `imagesChanged` 已被用户操作置 true，
  不覆盖用户操作结果（`guard !self.imagesChanged else { return }`）。

## 为什么不用更"现代"的方案 ^[inferred]

- 增量 diff（`[MediaAsset.filename]` 对比 `images`）也能做，但 `UIImage` 不可哈希，
  难以直接比对"内容是否变化"，且图片重编码不可逆（jpeg 0.8 → 解码 → 编码 → 0.8），
  即使是同一张图字节也不同。
- 现状：reconcile 的判据是**文件名集合**（`presentSet` / `existingFilenames`）而非位图内容，
  auto-save 只补建、完成时全量对齐，逻辑直白可读；`imagesChanged` 退化为
  `loadExistingImages` 的加载竞态闸与完成路径的收尾复位，不再门控 IO。

## 关键细节

- `MediaAsset.thumbnailData` 由 `MediaService.shared.generateThumbnail(from:)` 生成
  （默认 100×100pt），避免列表回显时再读盘解码；图片本体走
  `storeImageData(for:image:notebook:)`，按笔记本加密状态分通道：加密本且已解锁 → 写
  `Documents/Attachments/<attachmentID>.dfblob` 密文并回写 `ciphertextHash` /
  `encryptedSize` / `fileSize` / `encryptionVersion` / `keyVersion` / `nonce`（**不写**
  `imageData`）；加密本未解锁或 `.dfblob` 落盘失败 → 兜底写 `asset.imageData` 仅作本地
  缓存；非加密本 → `imageData` 明文直写。
- 选图时 `addPickedPhotos(_:)` 已用 `MediaService.shared.saveImage` 把每张图立即落盘到
  `Documents/Media/<UUID>.jpg` 并拿到真实 filename，因此 `save()` 不再调 `saveImage`。
- 旧文件删除是 fire-and-forget `Task { await MediaService.shared.deleteImage(...) }`，
  不阻塞保存主流程；孤儿文件由启动期 `MediaOrphanScanner` 回收（默认 dry-run，只统计 +
  写报告 + 打日志；自动删除需显式打开 `media.orphanScan.autoDeleteEnabled`，且只处理
  修改时间早于 24h 的文件）。
- `imagesChanged = false` 只在完成路径末尾、媒体写入与取消闸全部通过之后才清。

## 相关

- [[concepts/swiftui-framework]] — SwiftUI 声明式 UI 框架核心：View 协议、ViewBuilder tuple 组合、`some View` 不透明类型、布局容器、状态管理、修饰符

## 复核记录（2026-12-25，对照 dayfold 仓库 HEAD cf93476e）
- 源：`dayfold/dayfold/Services/ViewModels/EntryEditorViewModel.swift:199-211,464-585,1005-1006,1150,1167,1203-1241` · `dayfold/dayfold/Services/Media/MediaOrphanScanner.swift:1-38` · `dayfold/dayfold/Services/MediaService.swift:203-214` · `docs/subsystems/media.md:26-29`
- 修正 10 条：
  - 「文件：`dayfold/dayfold/ViewModels/EntryEditorViewModel.swift`」→「`dayfold/dayfold/Services/ViewModels/EntryEditorViewModel.swift`」
  - frontmatter `summary`「`images` 的 didSet 维护 `imagesChanged`，保存时仅在 true 时全量重建」→「正文文件名即真相的增量 / 无条件 reconcile；`imagesChanged` 退化为加载竞态闸」
  - 「`@Published var images: [UIImage] = []`」→「`@Published var imagesMap = [String: UIImage]()`，`images` 退化为计算属性」
  - 「`save()` 中 `if imagesChanged { 删旧 + 按 images 顺序重建 }`」→「按 `MarkdownImageReferences.filenames(in: content)` reconcile：auto-save 只增量补建、完成路径无条件全量对齐，注释明确「不能用 `imagesChanged` 守卫」」
  - 「跳过 `imagesChanged == false` 分支，整段 IO 与重建都不执行」→ 删除（已无此分支）
  - 「`MediaService.saveImage` 返回 `(filename, thumbnail)`，文件名用 `UUID().uuidString`」→「`save()` 不再调 `saveImage`；缩略图走 `generateThumbnail`（100pt），本体走 `storeImageData` 分通道写 `.dfblob` / `imageData`」
  - 「旧文件删除是 fire-and-forget」→ 补「删除前必须过 `MediaReferenceGuard.deletableFilenames` 引用裁决」
  - 「孤儿 jpg 由后续清理任务回收（目前未实现）」→「`MediaOrphanScanner` 启动期扫描（默认 dry-run，需显式开 `media.orphanScan.autoDeleteEnabled`）」
  - 「`imagesChanged = false` 在 await 之后才清，保证 await 期间用户改图被下一次 save 感知」→「只在完成路径末尾、媒体写入与取消闸全通过后清；完成路径已无条件 reconcile」
  - 「为什么不用增量 diff」→ 现状判据已是文件名集合（`presentSet` / `existingFilenames`），只是不再由 `imagesChanged` 门控
- 无法核实 2 条：
  - 「问题 段：`loadExistingImages` 异步读盘 → 写回 `self.images` → 2 秒 auto-save 全量重建导致磁盘抖动」— 原始动机无法从源码回溯（整段原样保留）
  - 「图片重编码不可逆（jpeg 0.8 → 解码 → 编码 → 0.8）」— 推理性论断（原句保留）
