---
title: Dayfold 应用图标资源布局
category: project
tags:
  - ios
  - swift
  - swiftui
  - app-icon
relationships:
  - target: "[[projects/dayfold/dayfold]]"
    type: related_to
sources: [projects/dayfold]
summary: >-
  Dayfold 5 个图标的资源分布：1 主 + 4 alternate（IconPixel / IconClassic1-3）；
  每个 alternate 由 .appiconset + *Preview.imageset + Info.plist CFBundleAlternateIcons 三处共同注册，
  切换通过 UIApplication.setAlternateIconName 触发。
provenance:
  extracted: 0.85
  inferred: 0.13
  ambiguous: 0.02
base_confidence: 0.80
lifecycle: reviewed
lifecycle_changed: "2026-10-20"
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.7"
tier: peripheral
created: 2026-09-13T07:31:35Z
updated: 2026-11-17T09:49:54Z
---

# [[projects/dayfold/dayfold|Dayfold]] 应用图标资源布局

## Context

Dayfold 在设置页提供 5 个可选应用图标（1 主 + 4 alternate），由用户手动切换；本文梳理图标资源的实际落点与加载/切换链路。

## 图标清单

| id | 显示名 | 风格 | 资源路径 |
|---|---|---|---|
| `nil`（主） | Default | 经典皮革棕 | `Assets.xcassets/AppIcon.appiconset/` |
| `IconPixel` | Pixel 像素 | 像素风 | `Assets.xcassets/IconPixel.appiconset/` |
| `IconClassic1` | 暗黑 | 经典皮革（深背景） | `Assets.xcassets/IconClassic1.appiconset/` |
| `IconClassic2` | Ghibli | 经典皮革 | `Assets.xcassets/IconClassic2.appiconset/` |
| `IconClassic3` | Pixel Art | 经典皮革 | `Assets.xcassets/IconClassic3.appiconset/` |

定义见 `Views/AppIconPickerView.swift` 的 `icons: [AppIconItem]` 数组（line 24–35）。

## 资源落点

每个 alternate icon 在文件系统中**分布在三处**，三处必须保持一致才能正确切换：

### 1. `.appiconset/` — iOS 系统读取的真实图标

```
dayfold/dayfold/Assets.xcassets/
├── AppIcon.appiconset/AppIcon.png              # 1024×1024
├── IconPixel.appiconset/{20..1024}.png         # 18 个尺寸，scale 1x/2x/3x 命名
├── IconClassic1.appiconset/icon-{N}@{Nx}.png   # 16 个尺寸，wuruihong 风格
├── IconClassic2.appiconset/...
└── IconClassic3.appiconset/...
```

`.appiconset` 是 AppIcon 专用类型，**`SwiftUI.Image(_:String)` 不能加载**（这是 AppIconPickerView 注释里明确强调的坑）。

### 2. `*Preview.imageset/` — UI 选择页预览图

```
AppIconPreview.imageset/icon.png
IconPixelPreview.imageset/icon.png
IconClassic1Preview.imageset/icon.png
IconClassic2Preview.imageset/icon.png
IconClassic3Preview.imageset/icon.png
```

每个仅含一张 `icon.png`，专供 SwiftUI 渲染选择页缩略图。绕开 `.appiconset` 加载限制。

### 3. `Info.plist` 的 `CFBundleAlternateIcons` — 系统注册表

```xml
<key>CFBundleIcons</key>
<dict>
  <key>CFBundlePrimaryIcon</key>
  <dict>...</dict>
  <key>CFBundleAlternateIcons</key>
  <dict>
    <key>IconPixel</key>     → <string>IconPixel</string>
    <key>IconClassic1</key>  → <string>IconClassic1</string>
    <key>IconClassic2</key>  → <string>IconClassic2</string>
    <key>IconClassic3</key>  → <string>IconClassic3</string>
  </dict>
</dict>
```

**key 必须与 `.appiconset` 目录名严格一致**（即 `AppIconPickerView.icons[].id`）。

## 切换机制

文件：`Views/AppIconPickerView.swift`

- 加载预览：`UIImage(named: previewName)` 穿透 `*.imageset` 渲染（line 159–171）
- 切换调用：`UIApplication.shared.setAlternateIconName(item.id)`（line 180）
- 乐观更新：先更新 `@State currentIconName`，失败回滚到 `previous`（line 175–192）
- 失败诊断：`print` error code，常见为 PNG 的 **CgBI 编码**（iOS 不再接受该格式）

## 遗留目录

`dayfold/dayfold/AlternateIcons/` 下仍有 `IconPixel.png`、`IconClassic{1-3}.png` 及 `@2x`/`@3x` 版本，是早期 `CFBundleIconFiles` 查找目标；当前切换逻辑已走 `.appiconset`，该目录可能为备份/源文件，未参与运行时加载。

## Implications

- 新增 alternate icon 需同时改三处（`.appiconset` + `*.imageset` + `Info.plist` + 代码数组），缺一会导致 `setAlternateIconName` 失败
- 准备 PNG 时**必须用 ImageMagick 等工具导出非 CgBI 编码**（PNG 8-bit/24-bit/32-bit RGB/RGBA），否则系统弹"图标不可读"且不更新
- 不要尝试用 `Image(_:String)` 直接渲染 `.appiconset`，运行时不会 fatal 但会得到空图

## Related

- [[projects/dayfold/dayfold|Dayfold]]
- [[projects/dayfold/references/source-tree.md|source-tree]]
- [[projects/dayfold/concepts/swiftui-context-propagation]] — fullScreenCover/sheet 内需重新注入 context
- [[concepts/app-store-asset-storytelling]] — 从 Apple 官方素材指南提炼的图标、截屏与预览叙事模型
