---
title: Emotion Wave 可视化范式
category: concepts
tags:
  - emotion-wave
  - visualization
  - mood-tracking
  - timeline-chart
  - concept
summary: "Emotion Wave 是把每日情绪记录转成一条平滑波形曲线的可视化范式:Emoji 节点 + Energy Y 轴 + Catmull-Rom 平滑曲线 + 节点可点开详情,GitHub Contribution Graph 的情绪化变体但有独立产品识别度。"
sources:
  - "_raw/Emotion-Wave.md"
created: "2026-09-09T03:30:00Z"
updated: "2026-11-09T08:19:33Z"
provenance:
  extracted: 0.85
  inferred: 0.12
  ambiguous: 0.03
base_confidence: 0.32
lifecycle: reviewed
lifecycle_changed: "2026-10-20"
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.7"
tier: supporting
relationships:
  - target: "[[concepts/twelve-emotion-energy-valence-grid]]"
    type: related_to
  - target: "[[projects/dayfold/dayfold]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/Emotion-Wave|Emotion-Wave]]"
---

# Emotion Wave 可视化范式

## 是什么

Emotion Wave 是一种把用户每日情绪记录转成**连续波形**的可视化范式。它不是简单复制 GitHub Contribution Graph,而是有自己的产品识别度:

- 每一天对应一个**情绪节点**
- **Emoji** 表示具体情绪类型
- **Y 轴表示情绪能量**(Energy / Emotional Arousal)
- 一条**平滑曲线**连接每日情绪,形成具有高低起伏的 Emotion Wave
- 点击节点可以进入当天的情绪详情、活动和日记

> Emoji 是节点,Energy 是 Y 轴,一条柔和的连续曲线连接每天的情绪。
> — Your emotions, written in a wave.

## 三层嵌套结构

产品可设计成三层,各司其职:

| Layer | 形态 | 作用 |
|---|---|---|
| **1. Mood Contribution Graph** | 一天 = 一个情绪方格/节点 | 快速浏览 → "发现什么时候情绪发生变化" |
| **2. Emotion Wave** | Emoji + Energy + 平滑曲线 | 观察趋势 → "理解一段时间内情绪如何起伏" |
| **3. Emotion Detail** | 点击某一天的 Sheet | 进入日记 → "理解为什么这一天会产生这种情绪" |

## 核心可视化公式

```
Emotion Type    → Emoji
Emotion Energy  → Y Position
Date            → X Position
Emotion         → Node Style (圆形背景 + glow)
Adjacent Nodes  → Smooth Wave (Catmull-Rom / Bezier)
```

## 与 Contribution Graph 的关键差异

| 维度 | Contribution Graph | Emotion Wave |
|---|---|---|
| 节点语义 | 提交次数(单一标量) | 情绪类型(12 类离散)+ Energy(连续) |
| 节点样式 | 颜色块 | 圆形 Emoji 节点 + 轻微 glow / shadow |
| 连接 | 无 | 平滑曲线穿过每个节点 |
| 交互 | hover tooltip | 点击展开详情 Sheet |
| Y 轴语义 | 提交密度(无 Y 轴) | Energy / 情绪唤醒度(显式 Y 轴) |

## 实现要点

- **节点**:32×32 normal,40×40 selected,hover scale 1.08~1.12
- **曲线**:Catmull-Rom / Bezier 平滑,**不**用折线
- **节点位置**:固定在 Energy Y 轴对应高度,曲线穿过
- **曲线颜色**:可按相邻情绪渐变(根据情绪类型调色)
- **选中态**:放大 + 显示 Emotion Detail Sheet

## Y 轴命名陷阱

Y 轴**不**应叫 `Mood Score`(暗示好坏),因为高能量≠"更好":

- 😡 愤怒:高能量(90),但**不是**"更好"
- 😴 累了:低能量(10)
- 😄 喜悦:中高能量(70)
- 😌 冷静:低到中等能量(30)

推荐命名:

- `Energy`
- `Emotional Energy`
- `情绪能量`
- `情绪唤醒度`

## 0–100 vs 1–12

推荐 **0–100 连续刻度**而非 1–12 离散:

1. 可表达同一情绪的不同强度(兴奋默认 95,实际可能 72)
2. 曲线变化更自然
3. 后续可支持用户自定义强度
4. 适合数据分析(平均 / 趋势 / 峰值 / 最低点)
5. Emotion 提供**默认** Energy,MoodEntry 保存**实际** Energy

## Related

- [[concepts/twelve-emotion-energy-valence-grid]] — 12 情绪的 Energy × Valence 二维坐标系,可与本 Wave 组合成 Emotion Map
- [[projects/dayfold/dayfold]] — dayfold 项目使用本范式作为情绪可视化主屏候选
- [[projects/dayfold/skills/emotion-wave-component-design]] — SwiftUI 组件完整实现 spec