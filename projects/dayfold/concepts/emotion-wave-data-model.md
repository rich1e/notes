---
title: EmotionWave 数据模型(MoodEntry + Emotion)
category: projects/dayfold/concepts
tags:
  - dayfold
  - emotion-wave
  - data-model
  - swift
  - swiftui
summary: "dayfold 项目的情绪记录数据模型:MoodEntry(date, emotion, energy, note, tags) + Emotion enum 提供 12 情绪默认 Energy/Valence,数据层显式区分默认与实际值。"
sources:
  - "_raw/Emotion-Wave.md"
created: "2026-09-09T03:30:00Z"
updated: "2026-09-09T03:30:00Z"
provenance:
  extracted: 0.90
  inferred: 0.08
  ambiguous: 0.02
base_confidence: 0.82
lifecycle: reviewed
lifecycle_changed: "2026-10-20"
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.7"
tier: supporting
relationships:
  - target: "[[concepts/twelve-emotion-energy-valence-grid]]"
    type: related_to
  - target: "[[projects/dayfold/dayfold]]"
    type: extends
snapshots:
  - "[[_raw/_archived/Emotion-Wave|Emotion-Wave]]"
---

# EmotionWave 数据模型

## 为什么不用 `[Date: Int]`

```swift
// 反例:不要这样设计
[Date: Int]
```

问题:

- Int 既代表情绪类型又代表强度,语义不清
- 无法扩展(没有 note / tags)
- 不能表达"同一天多次情绪"

## 推荐数据模型

```swift
struct MoodEntry {
    let date: Date
    let emotion: Emotion
    let energy: Double   // 0...100,实际能量
    let note: String?    // 当天备注 / 日记
    let tags: [MoodTag]  // 活动 / 人物 / 场景标签
}
```

### 字段语义

| 字段 | 类型 | 含义 |
|---|---|---|
| `date` | `Date` | 记录日期(一天对应一个 entry,允许多次记录合并) |
| `emotion` | `Emotion` | 12 种情绪之一(enum case) |
| `energy` | `Double` | 实际情绪能量 0...100,**用户实际输入**,不是 enum 默认 |
| `note` | `String?` | 当天备注 / 日记 |
| `tags` | `[MoodTag]` | 活动、人物、场景等标签 |

## 最小可用集

如果项目初期不需要 `note` / `tags`,可缩减为:

```swift
struct MoodEntry {
    let date: Date
    let emotion: Emotion
    let energy: Double  // 0...100
}
```

## Emotion enum(默认 Energy + Valence)

```swift
enum Emotion {
    case excited      // 🤩 95 / +85
    case angry        // 😡 90 / -75
    case overwhelmed  // 😵‍💫 85 / -55
    case anxious      // 😟 80 / -65
    case tense        // 😬 75 / -35
    case joyful       // 😄 70 / +90
    case grateful     // 🥰 55 / +75
    case peaceful     // 🙂 35 / +55
    case calm         // 😌 30 / +35
    case lonely       // 🥺 25 / -55
    case sad          // 😢 20 / -70
    case tired        // 😴 10 / -10
}
```

每个 case 携带**两个**属性:

- **Energy**(0-100):默认唤醒度,作为选择 emotion 时的初始填入
- **Valence**(-100 ~ +100):用于 Emotion Map / 高级分析

## 默认值 vs 实际值分离

**关键设计原则**:`Emotion` 提供**默认** Energy,但 MoodEntry 保存**实际** Energy。两者解耦意味着:

- 用户从 12 情绪中选一个(如"兴奋"),系统自动填入默认 Energy 95
- 用户可拖动滑块调整到 72(同一天兴奋但更温和)
- 历史记录按实际 energy 显示波形

```swift
let entry = MoodEntry(
    date: Date(),
    emotion: .excited,
    energy: 72   // 实际值,不是 excited 的默认 95
)
```

## 与既有 dayfold 存储的关系

dayfold 当前用 Core Data + CloudKit 落地,MoodEntry 适配建议:

- Core Data entity: `MoodEntryEntity { date, emotionRaw, energy, note, tagsJSON }`
- `emotionRaw` 存 enum 字符串
- `tags` 序列化到 JSON 字符串(JSONTransformable 协议)

不需要新设计存储架构 — 直接复用既有 CoreDataStack 单例 + CloudKit 134400 fallback(见 `[[projects/dayfold/concepts/core-data-cloudkit-fallback]]`)。

## Related

- [[concepts/twelve-emotion-energy-valence-grid]] — 12 情绪的 Energy / Valence 默认值表
- [[concepts/emotion-wave-visualization]] — 用本数据模型驱动可视化
- [[projects/dayfold/skills/emotion-wave-component-design]] — SwiftUI 组件实现
- [[projects/dayfold/dayfold]] — 项目主入口