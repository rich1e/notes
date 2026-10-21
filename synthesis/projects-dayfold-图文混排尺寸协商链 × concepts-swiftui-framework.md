---
title: "图文混排尺寸协商链 × SwiftUI 布局系统"
category: synthesis
tags:
  - swiftui
  - uikit
  - app-architecture
  - debugging
sources:
  - "[[projects/dayfold/skills/uitextview-intrinsic-width-overflow]]"
  - "[[projects/dayfold/skills/nstextattachment-bounds-overflow]]"
  - "[[projects/dayfold/skills/swiftui-editor-scrollview-vs-attachment]]"
  - "[[projects/dayfold/skills/auto-expanding-texteditor-scroll]]"
  - "[[references/uikit-nstextattachment-vs-appkit]]"
  - "[[concepts/swiftui-framework]]"
  - "[[references/ios-design-patterns]]"
created: 2026-10-20T00:00:00Z
updated: 2026-10-20T00:00:00Z
summary: "dayfold 的 5 个图文混排页面不是 5 个独立 bug,而是一条尺寸协商链上的 5 个观察层:UITextView 同时向上汇报 intrinsicContentSize、向下接收 lineFragmentWidth,而 TextKit 遇溢出只会撑大容器不会裁剪。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-10-20"
base_confidence: 0.75
provenance:
  extracted: 0.30
  inferred: 0.63
  ambiguous: 0.07
relationships:
  - target: "[[projects/dayfold/skills/uitextview-intrinsic-width-overflow]]"
    type: derived_from
  - target: "[[projects/dayfold/skills/nstextattachment-bounds-overflow]]"
    type: derived_from
  - target: "[[concepts/swiftui-framework]]"
    type: related_to
---

# 图文混排尺寸协商链 × SwiftUI 布局系统

> dayfold 编辑器有 5 个页面记录图文混排相关的排查结果,[[projects/dayfold/skills/auto-expanding-texteditor-scroll]] 自己就把其中三个称作「同一 bug 的不同面孔」。本页给出更紧的版本:**不是同一 bug 的三个面貌,而是一条尺寸协商链上的 5 个观察层** —— 每页记录的溢出都发生在链条的不同环节,前一环的增长是后一环的输入 ^[inferred]。

## 贯穿性洞察:两个方向同时进行的尺寸协商,加上一个只会增长的解算器

一个内嵌 SwiftUI 的 UITextView 同时参与两场方向相反的协商:

- **向上汇报** —— 非滚动时把 `contentSize` 当作 `intrinsicContentSize` 报给 SwiftUI 父容器
- **向下接收** —— 它的 `lineFragmentWidth` 决定每个 `NSTextAttachment` 能否单行容纳

而 TextKit 的布局解算器在遇到超宽内容时,**唯一的行为是撑大容器,不是裁剪**。链路上没有任何一环可以钳制数值。五个症状是同一个「增长」在不同层的投影 ^[inferred]。

## 因果链:按发生顺序,而非发现顺序

### 1 · 缺失的止动点 —— [[references/uikit-nstextattachment-vs-appkit]]

AppKit 的 `NSTextAttachment` 提供参数化 override `imageBounds(for:contentMode:containerSize:imageSize:)`,可在渲染时依据容器尺寸约束 attachment 的显示尺寸。**UIKit 没有等价入口**(SDK 头文件可证)。这意味着在 iOS 上,你**无法在增长发生前把它掐住** ^[extracted]。

这是全链唯一一个理论上可以阻止后续一切的环节,而它在 iOS 上不存在。

### 2 · 增长的起点 —— [[projects/dayfold/skills/nstextattachment-bounds-overflow]]

`attachment.bounds.width`(393pt)> `lineFragmentWidth`(实测 ≈361pt,因为原代码传了 `bounds.width` 而没扣 `textContainerInset` 32pt + `lineFragmentPadding`)→ UIKit 把 attachment 拆到下一行 → 新行宽自动扩到 attachment 宽度 → textContainer 被撑大 → layoutManager 用撑大的宽度重算整页 → 预渲染的 393×294 变成 393×710 ^[extracted]。

**增长在 TextKit 内部就已经发生了**,此时还没人看见。

### 3 · 增长被上报 —— [[projects/dayfold/skills/uitextview-intrinsic-width-overflow]]

撑大的 container 宽度沿协商链**向上传导**:非滚动 UITextView 把 `contentSize.width` 报成 `intrinsicContentSize.width`,SwiftUI 的 `VStack` 照单采纳。实测 iPhone 16 Pro(正确宽 402pt):

```
第1次 layoutSubviews: bounds=402.0  container=370.0  intrinsic=32.0
第2次 layoutSubviews: bounds=454.7  container=422.7  intrinsic=454.7
```

`intrinsic` 从 32 跃到 454.7 并与 `contentSize` 完全同步。整个视图层级被横向撑宽,日期、标题、「完毕」按钮被推出屏幕 ^[extracted]。

### 4 · 增长被响应 —— [[projects/dayfold/skills/swiftui-editor-scrollview-vs-attachment]]

纵向同理:每插入一张图 → `textHeight` 增大 → `onChange` 触发 `scrollTo("editorAnchor", anchor: .bottom)` → ScrollView 内 VStack 的**所有**元素(标题、历史图片)被推出屏幕顶部 ^[extracted]。

### 5 · 让前三环可见的架构 —— [[projects/dayfold/skills/auto-expanding-texteditor-scroll]]

`isScrollEnabled = false` + `onHeightChange` 回报真实高度,是让 UITextView 参与外层滚动的标准做法。**这条架构没有引入 bug,它只是忠实地传递了 TextKit 算出的任何尺寸 —— 包括溢出** ^[inferred]。

阶段 H 移除了 `scrollTo` 与独立图片流、修正了 inset 算术,是**逐环截断**,不是消除链条。

## 框架层的一般化

[[concepts/swiftui-framework]] 的「与 UIKit 互操作」一节讲了 `UIViewRepresentable` 如何桥接,但没讲桥接的代价:

> **`sizeThatFits` / `intrinsicContentSize` 是 UIKit–SwiftUI 互操作的标准桥,而它没有钳制步骤。** SwiftUI 向子视图询问理想尺寸并照单全收;当子视图的理想尺寸派生自一个被过度约束的输入时,误差**带放大地向上传播**,链路上没有任何一点可以截断它。

这个结论超出富文本场景:**任何 intrinsic size 由「可能超出容器的内容」计算出来的 UIKit 视图,嵌入 SwiftUI 后都有这个行为**。第 1 环(缺失的 AppKit API)之所以比它看起来更重要,正是因为它是这条链上**唯一**一个本可以在增长开始前设限的位置 —— 而 iOS 不给这个位置。

[[references/ios-design-patterns]] 的「iOS 常见反模式」清单里目前没有这一条;它符合反模式的定义(违反框架契约、后果隐蔽、跨版本稳定复现),值得考虑补入 ^[inferred]。

## 张力与权衡

**复合滚动架构是必需的,所以它同时是下一轮问题的前提。** [[projects/dayfold/skills/auto-expanding-texteditor-scroll]] 记录了原因:UITextView 若保持自身滚动,图片流只能放在滚动容器之外,超过 1–2 张大图必然溢出且无法滚动查看。**修「图片放不下」的办法,创造了「图片撑大编辑器」的前提。** 这条链上没有局部解 —— 唯一能阻止它的位置在 iOS 上不存在 ^[extracted]。

## 最强的反对意见

**这个统一叙事可能只是发现顺序的产物。** 四页是在同一次调试会话里**先后**发现的,按定义就会形成一条因果链 —— 「一个不变量被五处违反」与「五个独立 bug 被一个 session 连着修」在证据上无法区分。本页的因果方向(1→2→3→4)是从代码机制的因果性推断的,不是从时间顺序读出来的,但这个推断本身没有独立验证 ^[ambiguous]。

可检验的查询:

> test: 用**不含 NSTextAttachment、也不含 UITextView** 的普通 `UILabel`,文本中放一个比容器更宽的不可断词,观察它是裁剪、换行还是撑大父视图。若撑大 → 「只会增长不会裁剪」是 TextKit/UIKit 通用行为;若裁剪 → 本页的统一叙事应收窄为「仅限 attachment + line-fragment 路径」。

## 开放问题

- **在 representable 边界钳制能否止血?** 即在 `UIViewRepresentable` 里把 `intrinsicContentSize.width` 封顶到容器宽度。若可行,则第 3、4 环的后果可以隔离,而不必修第 2 环的 inset 算术 —— 但图片本身仍会纵向变形。
- **inset 算术是个多宽的隐患面?** 第 2 环的根因是把 `bounds.width` 传给了期望 `lineFragmentWidth` 的参数。全库还有多少处这样的调用点?
- **这套链条在 SwiftUI 原生的 `Text`/`AttributedString` 上是否消失?** 若消失,迁移代价与收益需要重新评估。

## Related

- [[projects/dayfold/skills/uitextview-intrinsic-width-overflow]] — 增长向上传导的实测
- [[projects/dayfold/skills/nstextattachment-bounds-overflow]] — 回行放大机制与 inset 阈值
- [[projects/dayfold/skills/swiftui-editor-scrollview-vs-attachment]] — 增长被 scrollTo 放大
- [[projects/dayfold/skills/auto-expanding-texteditor-scroll]] — 复合滚动架构与阶段 H 修正
- [[references/uikit-nstextattachment-vs-appkit]] — 缺失的参数化 override
- [[concepts/swiftui-framework]] — UIKit 互操作桥
- [[references/ios-design-patterns]] — 反模式清单(候选补充点)