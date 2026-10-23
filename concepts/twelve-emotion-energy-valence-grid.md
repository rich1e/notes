---
title: 12 情绪 Energy × Valence 二维坐标系
category: concepts
tags:
  - emotion
  - energy
  - valence
  - dimensional-model
  - concept
summary: "把 12 种日常情绪映射到 Energy(唤醒度)× Valence(正负性)二维坐标系的语义模型,Energy 0-100 表征强度、Valence -100~+100 表征好坏,用作 Emotion Wave 与 Emotion Map 的语义骨架。"
sources:
  - "_raw/Emotion-Wave.md"
created: "2026-09-09T03:30:00Z"
updated: "2026-09-09T03:30:00Z"
provenance:
  extracted: 0.82
  inferred: 0.15
  ambiguous: 0.03
base_confidence: 0.75
lifecycle: reviewed
lifecycle_changed: "2026-10-20"
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.7"
tier: supporting
relationships:
  - target: "[[concepts/emotion-wave-visualization]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/Emotion-Wave|Emotion-Wave]]"
---

# 12 情绪 Energy × Valence 二维坐标系

## 为什么需要二维

只用一维(Energy / 唤醒度)虽然能撑起 Emotion Wave 的 Y 轴,但**不能区分**:

- 😡 愤怒:高能量 90,但**负向** — 不能说它"更好"
- 😄 喜悦:中高能量 70,但**正向**
- 😌 冷静:低能量 30,且**正向**
- 😢 悲哀:低能量 20,且**负向**

补上第二维 **Valence(正负性)** 后:

| 维度 | 取值范围 | 语义 |
|---|---|---|
| **Energy** | 0–100 | 情绪唤醒度(高=激动,低=平静/疲惫) |
| **Valence** | -100 ~ +100 | 情绪正负(高=正向,低=负向) |

## 12 情绪的二维坐标

| 情绪 | Emoji | Energy | Valence |
|---|---|---:|---:|
| 兴奋 | 🤩 | 95 | +85 |
| 喜悦 | 😄 | 70 | +90 |
| 感恩 | 🥰 | 55 | +75 |
| 平静 | 🙂 | 35 | +55 |
| 冷静 | 😌 | 30 | +35 |
| 累了 | 😴 | 10 | -10 |
| 紧张 | 😬 | 75 | -35 |
| 焦虑 | 😟 | 80 | -65 |
| 不知所措 | 😵‍💫 | 85 | -55 |
| 愤怒 | 😡 | 90 | -75 |
| 悲哀 | 😢 | 20 | -70 |
| 孤独 | 🥺 | 25 | -55 |

## Emotion Map 二维可视化

```
                High Energy
                     ↑
                     │
          😡         │       🤩
                     │
             😵‍💫    │   😄
        😟           │
                     │
Negative ────────────┼──────────────── Positive
                     │
              😢     │   🥰
         🥺         │  😌 🙂
                     │
              😴     │
                     ↓
                Low Energy
```

把 Emotion Wave(只看 Energy 时间序列)和 Emotion Map(看二维分布)结合,可同时回答:

- **趋势问题**(Emotion Wave):"最近 2 周我情绪如何起伏?"
- **画像问题**(Emotion Map):"我 30 天最常驻留的情绪在哪个象限?"

## 4 类辅助分类

二维坐标系也可归出 4 类,作为导航/筛选的语义标签:

| 类别 | 情绪 |
|---|---|
| **Positive / 正向** | 🤩 兴奋 · 😄 喜悦 · 🥰 感恩 · 🙂 平静 · 😌 冷静 |
| **High Energy / 高能量** | 🤩 兴奋 · 😡 愤怒 · 😵‍💫 不知所措 · 😟 焦虑 · 😬 紧张 |
| **Low Energy / 低能量** | 😌 冷静 · 🙂 平静 · 🥺 孤独 · 😢 悲哀 · 😴 累了 |
| **Negative / 负向** | 😡 愤怒 · 😵‍💫 不知所措 · 😟 焦虑 · 😬 紧张 · 🥺 孤独 · 😢 悲哀 |

注意:这些分类**不**直接等同于"好/坏",仅辅助理解情绪在二维空间的位置。

## 默认值 vs 实际值

12 情绪的 Energy / Valence 是**默认**值(用户开始时使用),用户实际记录时允许:

- 同样"兴奋",能量可能在 60-95 之间波动
- MoodEntry 应保存实际值,而不是 enum 默认

数据模型建议见 [[projects/dayfold/concepts/emotion-wave-data-model]],由 [[projects/dayfold/dayfold]] 项目使用。

## Related

- [[concepts/emotion-wave-visualization]] — Energy 作为 Wave 的 Y 轴
- [[projects/dayfold/concepts/emotion-wave-data-model]] — Swift `Emotion` + `MoodEntry` 实现