# Emotion Wave

## 1. 产品概念

**Emotion Wave** 是一种将用户每日情绪记录转化为连续波形的可视化组件。

核心概念：

- 每一天对应一个情绪节点
- Emoji 表示具体情绪类型
- Y 轴表示情绪能量（Energy / Emotional Arousal）
- 一条平滑曲线连接每日情绪，形成具有高低起伏的 Emotion Wave
- 点击节点可以进入当天的情绪详情、活动和日记

核心体验：

> Emoji 是节点，Energy 是 Y 轴，一条柔和的连续曲线连接每天的情绪。

它不是简单复制 GitHub Contribution Graph，而是形成自己的产品识别度。

---

## 2. 视觉结构

推荐整体结构：

```text
┌─────────────────────────────────────────────────────────────┐
│  〰  Emotion Wave                         2026    14D       │
│     Your emotions, written in a wave.                      │
│                                                             │
│  High Energy                                                │
│       🤩                                                     │
│      ╱  ╲                                                    │
│ 😄 ╱    ╲ 😡                                                 │
│    ╲      ╲                                                  │
│     😌     😟                                                │
│       ╲   ╱                                                  │
│        😴                                                     │
│  Low Energy                                                  │
│                                                             │
│  06/01  06/02  06/03  06/04  ...  06/14  06/15             │
│                                                             │
│  Emotions                                                    │
│  🤩  😡  😵‍💫  😟  😬  😄  🥰  🙂  😌  🥺  😢  😴           │
└─────────────────────────────────────────────────────────────┘
```

设计原则：

1. 移除五线谱
2. 移除音符
3. 使用 12 个情绪 Emoji 作为曲线节点
4. 用一根平滑曲线将所有节点串联
5. 曲线随情绪能量上下波动
6. 节点可以带有轻微 glow / shadow
7. 不同情绪使用对应的视觉色彩
8. 日期位于曲线底部
9. Emoji Legend 位于顶部或底部
10. 保持整体轻量、柔和、现代

---

## 3. 12 个情绪

推荐使用以下 12 个情绪：

| 情绪 | Emoji | 英文 | 默认 Energy |
|---|---|---|---:|
| 兴奋 | 🤩 | Excited | 95 |
| 愤怒 | 😡 | Angry | 90 |
| 不知所措 | 😵‍💫 | Overwhelmed | 85 |
| 焦虑 | 😟 | Anxious | 80 |
| 紧张 | 😬 | Tense | 75 |
| 喜悦 | 😄 | Joyful | 70 |
| 感恩 | 🥰 | Grateful | 55 |
| 平静 | 🙂 | Peaceful | 35 |
| 冷静 | 😌 | Calm | 30 |
| 孤独 | 🥺 | Lonely | 25 |
| 悲哀 | 😢 | Sad | 20 |
| 累了 | 😴 | Tired | 10 |

从高能量到低能量：

```text
100  🤩 兴奋
 90  😡 愤怒
 85  😵‍💫 不知所措
 80  😟 焦虑
 75  😬 紧张
 70  😄 喜悦
 55  🥰 感恩
 35  🙂 平静
 30  😌 冷静
 25  🥺 孤独
 20  😢 悲哀
 10  😴 累了
  0
```

### 注意

Energy 表示的是**情绪能量 / 唤醒度**，不是好坏。

例如：

- 😡 愤怒：高能量，但不是“更好”
- 😴 累了：低能量
- 😄 喜悦：中高能量
- 😌 冷静：低到中等能量

因此 Y 轴不应该命名为 `Mood Score`，推荐：

- Energy
- Emotional Energy
- 情绪能量
- 情绪唤醒度

---

## 4. 为什么使用 0～100

推荐使用 0～100，而不是 1～12。

```text
0 ───────────────────────────── 100
低能量                         高能量
```

优势：

1. 可以表达同一种情绪的不同强度
2. 曲线变化更加自然
3. 后续可以支持用户自定义强度
4. 更适合数据分析
5. 可以计算平均能量、趋势、峰值和最低点

例如：

```text
默认：

🤩 兴奋 → 95

实际记录：

🤩 兴奋 → 72
```

因此 Emotion 应该提供默认 Energy，但 MoodEntry 应该允许保存实际 Energy。

---

## 5. 数据模型

SwiftUI 推荐不要将数据设计成：

```swift
[Date: Int]
```

而是使用明确的数据模型：

```swift
struct MoodEntry {
    let date: Date
    let emotion: Emotion
    let energy: Double
    let note: String?
    let tags: [MoodTag]
}
```

其中：

- `date`：记录日期
- `emotion`：12 种情绪之一
- `energy`：实际情绪能量，0...100
- `note`：当天备注 / 日记
- `tags`：活动、人物、场景等标签

推荐：

```swift
struct MoodEntry {
    let date: Date
    let emotion: Emotion
    let energy: Double // 0...100
}
```

`Emotion` 提供默认 Energy：

```swift
enum Emotion {
    case excited      // 🤩 95
    case angry        // 😡 90
    case overwhelmed  // 😵‍💫 85
    case anxious      // 😟 80
    case tense        // 😬 75
    case joyful       // 😄 70
    case grateful     // 🥰 55
    case peaceful     // 🙂 35
    case calm         // 😌 30
    case lonely       // 🥺 25
    case sad          // 😢 20
    case tired        // 😴 10
}
```

但这些默认值不应该成为情绪的唯一值。

---

## 6. Emotion Wave

Emotion Wave 的核心可视化：

```text
Energy
100 ┤             🤩
    │            ╱  ╲
 90 ┤       😡  ╱    ╲
    │      ╱           ╲
 80 ┤ 😟 ╱               😬
    │                     ╲
 70 ┤                      😄
    │
 60 ┤
    │
 50 ┤                 🥰
    │
 40 ┤           🙂
    │
 30 ┤      😌
    │
 20 ┤                        😢
    │
 10 ┤                             😴
    │
  0 └──────────────────────────────────
       Mon Tue Wed Thu Fri Sat Sun
```

实现时推荐：

- 使用 Catmull-Rom / Bezier 等平滑曲线
- 不使用折线
- Emoji 节点固定在实际 Energy 高度
- 曲线穿过每个节点
- 节点使用圆形背景 + Emoji
- 节点周围可以添加轻微阴影或 glow
- 当前选中节点可以放大并显示详情
- 曲线颜色可以根据相邻情绪进行渐变

---

## 7. Emoji 节点

每个节点建议由三层组成：

```text
      ✨ glow
       ┌───┐
       │ 😄 │
       └───┘
          ●
       wave line
```

推荐：

```text
Normal:
32 × 32

Selected:
40 × 40

Hover / Press:
scale 1.08 ~ 1.12
```

节点可以使用：

```swift
Circle()
    .fill(emotion.background)
    .shadow(...)
    .overlay {
        Text(emotion.emoji)
    }
```

---

## 8. 12 情绪的视觉分类

可以将情绪分成四类：

### Positive / 正向

```text
🤩 兴奋
😄 喜悦
🥰 感恩
🙂 平静
😌 冷静
```

### High Energy / 高能量

```text
🤩 兴奋
😡 愤怒
😵‍💫 不知所措
😟 焦虑
😬 紧张
```

### Low Energy / 低能量

```text
😌 冷静
🙂 平静
🥺 孤独
😢 悲哀
😴 累了
```

### Negative / 负向

```text
😡 愤怒
😵‍💫 不知所措
😟 焦虑
😬 紧张
🥺 孤独
😢 悲哀
```

注意：这些分类不要直接等同于“好 / 坏”，而是辅助理解情绪。

---

## 9. 二维 Emotion Map

如果后续需要更高级的情绪分析，可以增加第二个维度：

- X = Valence（情绪正负）
- Y = Energy（情绪能量）

大致坐标：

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

概念：

```text
                    High Energy
                         ↑
                         │
              😡         │       🤩
                         │
                 😵‍💫   │   😄
            😟           │
                         │
Negative ────────────────┼──────────────── Positive
                         │
                  😢     │   🥰
             🥺          │  😌 🙂
                         │
                  😴     │
                         ↓
                    Low Energy
```

这样可以将 Emotion Wave 和 Emotion Map 结合起来。

---

## 10. Contribution Graph 与 Emotion Wave 的关系

产品可以设计成三层：

### Layer 1：Mood Contribution Graph

用于快速浏览：

```text
一天 = 一个情绪
```

作用：

> 发现什么时候情绪发生变化。

### Layer 2：Emotion Wave

用于观察趋势：

```text
Emoji + Energy + Wave
```

作用：

> 理解一段时间内情绪如何起伏。

### Layer 3：Emotion Detail

点击某一天：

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
│ “Today felt peaceful.”  │
└─────────────────────────┘
```

作用：

> 理解为什么这一天会产生这种情绪。

---

## 11. Mood Analytics

长期积累数据后，可以增加：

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

还可以分析：

- 最近 7 天平均能量
- 最近 30 天平均能量
- 最高能量日
- 最低能量日
- 最常出现的情绪
- 正向情绪比例
- 高能量情绪比例
- 情绪连续稳定天数
- 工作日 vs 周末
- 情绪与运动的关联
- 情绪与睡眠的关联

---

## 12. Mood Streak

可以借鉴 GitHub Contribution 的 streak 概念：

```text
🔥 7 day positive streak

Mon   Tue   Wed   Thu   Fri   Sat   Sun
😄    😊    🥰    😌    😄    🙂    🤩
```

也可以扩展：

```text
😊 Positive streak     7 days
🧘 Calm streak         4 days
📖 Journaling streak  12 days
```

---

## 13. 推荐的 SwiftUI 组件结构

建议拆成：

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

核心 API 可以设计成：

```swift
EmotionWave(
    entries: moodEntries,
    range: .month
)
```

进一步支持：

```swift
EmotionWave(
    entries: moodEntries,
    range: .year,
    cellSize: 12,
    animation: .smooth
)
```

---

## 14. 推荐的最终产品定位

最终建议将这个组件定义为：

> **Emotion Wave — Your emotions, written in a wave.**

而不是：

> Mood Chart

因为它的核心不是“统计情绪”，而是：

**把一段时间里的情绪变化变成一条可以阅读的“情绪旋律”。**

最终视觉语言：

```text
                🤩
              ╱    ╲
        😄  ╱       ╲ 😡
          ╱           ╲
       😌               😟
        ╲              ╱
         ╲    😴     ╱
          ╲         ╱
           😄──────╯

        Emotion Wave
        May 26 — Jun 8
```

核心设计公式：

```text
Emotion Type  → Emoji
Emotion Energy → Y Position
Date → X Position
Emotion → Node Style
Adjacent Nodes → Smooth Wave
```

这样可以形成一个完整的、可扩展的 SwiftUI 情绪可视化组件。

![[image.png]]
