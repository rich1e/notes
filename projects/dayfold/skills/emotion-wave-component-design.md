---
title: EmotionWave SwiftUI 组件设计
category: projects/dayfold/skills
tags:
  - dayfold
  - emotion-wave
  - swiftui
  - chart-component
  - skill
summary: "EmotionWave SwiftUI 组件完整设计 spec:5 段式组件树(Header/Summary/WaveChart/EmotionLegend/DetailSheet)+ 核心 API + 三层可视化嵌套 + 12 emoji 节点规范 + 视觉风格与 dayfold 暖色系协调方案。"
sources:
  - "_raw/Emotion-Wave.md"
created: "2026-09-09T03:30:00Z"
updated: "2026-09-09T03:30:00Z"
provenance:
  extracted: 0.88
  inferred: 0.10
  ambiguous: 0.02
base_confidence: 0.80
lifecycle: reviewed
lifecycle_changed: "2026-10-20"
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.7"
tier: supporting
relationships:
  - target: "[[projects/dayfold/concepts/emotion-wave-data-model]]"
    type: uses
  - target: "[[projects/dayfold/skills/warm-theme-tokens]]"
    type: uses
snapshots:
  - "[[_raw/_archived/Emotion-Wave|Emotion-Wave]]"
---

# EmotionWave SwiftUI 组件设计

## 5 段式组件树

```text
EmotionWave
│
├── Header
│   ├── Title
│   ├── DateRangePicker
│   └── PeriodPicker
│
├── Summary
│   ├── AverageEnergy
│   ├── MostFrequentEmotion
│   └── HighestLowestDay
│
├── WaveChart
│   ├── EnergyAxis
│   ├── WavePath
│   ├── EmotionNode
│   └── DateLabels
│
├── EmotionLegend
│   └── EmotionItem
│
└── EmotionDetailSheet
```

## 核心 API

最小可用:

```swift
EmotionWave(
    entries: moodEntries,
    range: .month
)
```

进阶配置:

```swift
EmotionWave(
    entries: moodEntries,
    range: .year,
    cellSize: 12,
    animation: .smooth
)
```

## Header 段

- **Title**: "Emotion Wave" 或本地化
- **DateRangePicker**: 起止日期范围选择(默认当前月)
- **PeriodPicker**: 14D / Month / Quarter / Year 切换

## Summary 段

```text
Average Energy
56 / 100

Most Frequent
😌 平静
3 days

Highest Energy
🤩 兴奋
95

Lowest Energy
😴 累了
8

Current Streak
🔥 5 days
```

附加可计算:

- 最近 7 天平均能量
- 最近 30 天平均能量
- 正向情绪占比
- 高能量情绪占比
- 工作日 vs 周末
- 情绪与运动的关联
- 情绪与睡眠的关联

## WaveChart 段

```text
Energy
100 ┤             🤩
    │            ╱  ╲
 90 ┤       😡  ╱    ╲
    │      ╱           ╲
 80 ┤ 😟 ╱               😬
 70 ┤                      😄
 60 ┤
 50 ┤                 🥰
 40 ┤           🙂
 30 ┤      😌
 20 ┤                        😢
 10 ┤                             😴
  0 └──────────────────────────────────
       Mon Tue Wed Thu Fri Sat Sun
```

实现要点:

- **曲线**:Catmull-Rom / Bezier 平滑,**不**用 `Path.line` 折线
- **节点位置**:固定在 Energy Y 轴对应高度,曲线穿过每个节点
- **Y 轴标签**:`Energy` 或 `情绪能量`,**不**叫 Mood Score
- **日期**:曲线底部,等距或按真实时间分布
- **曲线颜色**:可按相邻情绪渐变(暖色系根据 emotion 类型调色)

## EmotionNode 三层结构

```text
      ✨ glow
       ┌───┐
       │ 😄 │
       └───┘
          ●
       wave line
```

实现模板:

```swift
Circle()
    .fill(emotion.background)
    .shadow(...)
    .overlay {
        Text(emotion.emoji)
    }
```

尺寸:

- Normal: 32 × 32
- Selected: 40 × 40
- Hover / Press: scale 1.08 ~ 1.12

## EmotionLegend 段

12 情绪 Emoji + 名称列表,顶部或底部呈现。每项显示:

- Emoji
- 情绪名
- (可选)本月出现次数

## EmotionDetailSheet

点击节点弹出的 Sheet:

```text
┌─────────────────────────┐
│ Sunday, August 24       │
│                         │
│           😄            │
│         喜悦             │
│        Energy 68        │
│                         │
│ 🏃 Exercise              │
│ ☀️ Sunny                 │
│ 👨‍👩‍👧 Family             │
│                         │
│ "Today felt peaceful."  │
└─────────────────────────┘
```

- 顶部日期 + 情绪 emoji + 名称 + 实际能量
- 中部当日活动 / 天气 / 人物 tag 列表
- 底部用户备注(可选)

## 三层嵌套可视化

| Layer | 组件 | 入口 |
|---|---|---|
| **1. Mood Contribution Graph** | `EmotionContributionView` | 主屏默认 |
| **2. Emotion Wave** | `EmotionWave` (本组件) | 用户展开 / 点 Wave 图标 |
| **3. Emotion Detail** | `EmotionDetailSheet` | 点 Wave 上的某节点 |

## 与 dayfold 暖色系协调

dayfold 设计系统是"暖灰深夜阅读室"风格(`Color.warmPaper` / `Font.warmHeadline` / `.warmCard()`,见 `[[projects/dayfold/skills/warm-theme-tokens]]`)。本组件配色建议:

- 曲线:用 `Color.warmAccent`(暖橙 #E05A3A)的低 alpha 0.4-0.6 渐变
- 节点背景:每个 emotion 一个柔和 fill(emotion.background 由 enum 提供)
- 节点 emoji:全彩无滤镜
- Y 轴 / 日期标签:warmPaper 次级文字色

避免:

- 冷色(蓝/绿渐变)— 与 dayfold 调性冲突
- 高饱和度彩虹曲线 — 喧宾夺主

## Streak 扩展

借鉴 GitHub Contribution streak:

```text
🔥 7 day positive streak

Mon   Tue   Wed   Thu   Fri   Sat   Sun
😄    😊    🥰    😌    😄    🙂    🤩
```

可拓展 streak 类型:

- 😊 Positive streak — N 天连续正向情绪
- 🧘 Calm streak — N 天连续冷静/平静
- 📖 Journaling streak — N 天连续写日记

## Open Questions

- 12 emoji 节点用 SF Symbols emoji 还是 Unicode?Unicode 跨平台一致性更好,但 emoji 字体由系统决定,可能与品牌定制冲突
- 曲线颜色按相邻情绪渐变,需要 SwiftUI `Gradient` API 还是用 SwiftUI Charts(若 macOS 13+ / iOS 16+)
- 节点 glow 在深色模式下效果差异大,需要单独 token
- iOS 26 Liquid Glass 与本组件的视觉融合方案未确认

## Related

- [[projects/dayfold/concepts/emotion-wave-data-model]] — Swift 数据模型
- [[projects/dayfold/skills/warm-theme-tokens]] — 暖色 token 体系
- [[concepts/emotion-wave-visualization]] — 抽象范式
- [[concepts/twelve-emotion-energy-valence-grid]] — 12 情绪坐标
- [[projects/dayfold/dayfold]] — 项目主入口