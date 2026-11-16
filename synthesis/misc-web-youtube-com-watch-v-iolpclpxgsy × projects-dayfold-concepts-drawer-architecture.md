---
title: "Kavsoft Onboarding × dayfold 抽屉架构 —— 几何测量驱动的动态视觉（视差/渐变的推广路径）"
category: synthesis
tags:
  - swiftui
  - animation
  - ios
  - dayfold
  - synthesis
sources:
  - misc/web-youtube-com-watch-v-iolpclpxgsy.md
  - projects/dayfold/concepts/drawer-architecture.md
  - concepts/swiftui-scrollposition-paging-pattern.md
created: "2026-10-30T00:00:00Z"
updated: "2026-11-13T04:27:55Z"
summary: "两个独立实现共享同一隐藏模式：GeometryReader 提供归一化几何，视觉参数 = f(几何测量, 状态)。沿此外推可得 Onboarding 视差/动态渐变的构造路径；但 vault 无视差专页，连续滚动驱动的部分属未验证外推。"
provenance:
  extracted: 0.2
  inferred: 0.7
  ambiguous: 0.1
base_confidence: 0.62
lifecycle: draft
lifecycle_changed: "2026-10-30"
tier: supporting
relationships:
  - target: "[[projects/dayfold/dayfold]]"
    type: related_to
---

# Kavsoft Onboarding × dayfold 抽屉架构 —— 几何测量驱动的动态视觉

## The Connection

[[misc/web-youtube-com-watch-v-iolpclpxgsy]]（Kavsoft Onboarding）与 [[projects/dayfold/concepts/drawer-architecture]]（dayfold 抽屉导航）是两个作者、两个场景、两个时间的实现，却共享同一个未被任何一方明说的模式：**GeometryReader 不直接做动画，它提供归一化坐标系；动画参数 = f(几何测量, 状态)**。^[inferred]

| | Kavsoft Onboarding | dayfold 抽屉 |
|---|---|---|
| 几何测量 | 文本页宽 = 容器宽；`onGeometryChange` 测截图显示尺寸 | `geo.size.width * 0.85` 得抽屉宽 |
| 归一化 | `ratio = 显示高 / 原图高` | 屏宽的固定比例（0.85） |
| 派生视觉参数 | `deviceCornerRadius = 190 * ratio` | `offset = drawerOpen ? drawerWidth : 0` |
| 状态输入 | `currentIndex`（+ 每页 zoomScale/zoomAnchor） | `drawerOpen` |

## Where They Co-occur

"用 GeometryReader 做炫酷 Onboarding"这一问题域。vault 该域现有材料：Kavsoft 的截图圆角缩放与每页 zoom、dayfold 的几何比例位移、[[concepts/swiftui-scrollposition-paging-pattern]] 的分页状态机。**视差（parallax）与动态渐变在 vault 中没有专门页面**——本页是从既有材料向该问题的外推，而非已有实现的转录。^[ambiguous]

## Cross-cutting Insight

把两个实现的模式合并，"视差/动态渐变 Onboarding"拆解为三个已有件的组装，而不是新技术：^[inferred]

1. **归一化进度**：离散场景用 `currentIndex / (count - 1)`；连续场景把滚动偏移读成进度——`scrollPosition` 改双向绑定，或对页视图用 `onGeometryChange` 读 `frame.minX / 容器宽`，得到 -1…0…1 的页内进度。
2. **参数映射（视差 = 各层进度系数不同）**：背景层 `offset.x = progress * width * 0.3`、截图层 `* 0.6`、文案层 `* 1.0`——与抽屉 `offset = f(状态, drawerWidth)` 是同一个公式，只是状态从布尔变成连续进度。Kavsoft 的 `cornerRadius = f(ratio)` 同理：任何视觉量（圆角、blur、scale、透明度、渐变色标位置）都可挂在归一化进度上。
3. **动态渐变**：`LinearGradient` 的 stops/opacity/`startPoint` 由同一进度驱动，翻页时随 `withAnimation` 插值；离散版可直接用 `currentIndex` 索引每页配色（与每页 zoomScale 的数据驱动方式一致——把渐变参数放进 Item 模型）。

要点：**"炫酷"的来源不是某个专用 API，而是"一个进度，多个不同系数的消费者"**。两个来源实现各自只演示了一个消费者（圆角 / offset），把它们看作同一公式的实例后，推广是直接的。^[inferred]

## Tensions and Trade-offs

- **离散状态 vs 连续进度**：Kavsoft 路径刻意 `scrollDisabled + 只读绑定` 抛弃连续进度（换取同步与可跳转，见 [[synthesis/concepts-swiftui-scrollposition-paging-pattern × concepts-animation-easing-functions]]）；视差恰恰需要连续进度。两者在同一只 ScrollView 上不可兼得——要么按钮翻页 + 页级动效，要么手滑 + 连续视差，或用两个容器分别承担。^[inferred]
- **测量频率与性能**：两个来源的几何读取都是低频（布局时/尺寸变化时）。逐帧读 GeometryReader 做视差会推高布局 pass 频率，与 [[concepts/swiftui-animatablemodifier-pattern]] 记录的"layout-affecting 改动走 layout pass"性能告诫冲突；连续场景宜优先 `scrollPosition` 或 iOS 18+ `onScrollGeometryChange` 等滚动专用通道，而非逐帧 GeometryReader。^[inferred]
- **compositingGroup 的成本**：Kavsoft 用它换模糊质量，多层视差叠加时离屏合成层数增加，需实测。

## Strongest Objection

"两个来源的 GeometryReader 都只是**一次性布局测量**，把它们当作视差模式的证据是高估"——批评成立：本页的"连续进度"半段没有任何 vault 内实现背书，是从"低频测量"向"逐帧驱动"的外推，性能与 API 适配均未验证。本页价值在于给出可组装的构造假设，而非成熟配方。^[ambiguous]

> test: 用 `onGeometryChange` 逐帧读取页视图 `frame.minX` 驱动三层视差，在 120Hz 设备上滚动时测量布局 pass 占比与掉帧；对照 `scrollPosition` 双向绑定版本，验证"低频测量模式可外推到逐帧"是否成立。

## Open Questions

- iOS 18+ `onScrollGeometryChange` 与 `scrollPosition` 双向绑定，哪条通道做连续视差的开销更低？vault 暂无实测。^[ambiguous]
- 每页独立渐变配色若进入 Item 模型（同 zoomScale 的数据驱动方式），切页中间态的色标插值是否需要 `animatableData` 辅助？^[ambiguous]

## Related

- [[misc/web-youtube-com-watch-v-iolpclpxgsy]] — 圆角比例缩放与每页 zoom 的来源实现
- [[projects/dayfold/concepts/drawer-architecture]] — 几何比例 + 状态位移的来源实现
- [[projects/dayfold/dayfold]] — Dayfold 项目总览与架构索引
- [[concepts/swiftui-scrollposition-paging-pattern]] — 进度供给的分页状态机
- [[synthesis/concepts-swiftui-scrollposition-paging-pattern × concepts-animation-easing-functions]] — 离散/连续与曲线质感的姊妹分析
- [[concepts/swiftui-animatablemodifier-pattern]] — 连续插值与渲染性能告诫
