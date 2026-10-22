---
title: "SDAutoLayout — UIKit 一行代码链式自动布局"
category: misc
tags:
  - ios
  - autolayout
  - uikit
  - dsl
  - chain-api
  - objc-category
sources:
  - "https://github.com/gsdios/SDAutoLayout"
source_url: "https://github.com/gsdios/SDAutoLayout"
created: "2026-09-09T03:50:00Z"
updated: "2026-09-09T03:50:00Z"
summary: "gsdios/SDAutoLayout 是 iOS UIKit 链式 AutoLayout DSL(2015-2018,v2.1.3,MIT-like):view.sd_layout.leftSpaceToView().topSpaceToView().heightIs() 一行搞定布局,内置 UITableView cell 高度自动管理 + Flow 网格布局。"
affinity:
  dayfold: 3
promotion_status: misc
stub: false
provenance:
  extracted: 0.82
  inferred: 0.15
  ambiguous: 0.03
base_confidence: 0.55
lifecycle: draft
lifecycle_changed: "2026-09-09"
---

# SDAutoLayout — UIKit 一行代码链式自动布局

## Overview

SDAutoLayout(gsdios,2015 立项,v2.1.3)是中文 iOS 社区 2015-2018 时期最流行的 **UIKit AutoLayout 链式 DSL 库**。它通过 UIView ObjC category 把 NSLayoutConstraint 的 4 行样板代码压缩成一行链式调用:

```objc
_view.sd_layout
    .leftSpaceToView(self.view, 10)
    .topSpaceToView(self.view, 80)
    .heightIs(130)
    .widthRatioToView(self.view, 0.4);
```

同位置一行写法(也是合法):

```objc
_view.sd_layout.leftSpaceToView(self.view, 10).topSpaceToView(self.view, 80).heightIs(130).widthRatioToView(self.view, 0.4);
```

Pod 集成:`pod 'SDAutoLayout', '~> 2.1.3'`

## Key Points

### 1. 链式 DSL 范式
核心抽象 `SDAutoLayoutModel` 类 — 每次 `.leftSpaceToView(...)` 调用返回自身,所以可以无限链。每个 setter 内部把约束 `addConstraint` 到 view + 父 view,且**不冲突**(相同约束自动去重)。

支持的常见方法:

| 类别 | 方法 |
|---|---|
| 边距 | `leftSpaceToView` / `rightSpaceToView` / `topSpaceToView` / `bottomSpaceToView` |
| 尺寸 | `widthIs` / `heightIs` / `widthRatioToView` / `heightRatioToView` |
| 等宽/等高 | `equalWidth` / `equalHeight` |
| 自适应内容 | `setupAutoContentSizeWithBottomView` |
| 多参照 | `topSpaceToView(@[view3, view4], 30)` 同时对多个 view 设置同约束 |
| 偏移 | `offset` 在已设约束基础上做增量(2016-05-15 引入) |

### 2. UITableView cell 高度缓存(2016-03-23 重构)
最出名的子模块 `UITableView+SDAutoTableViewCellHeight.m`(537 行):
- 旧 API: `tableViewCellHeightWithIndexPath:model:keyPath:` 两步设置
- 新 API(2016-01-18): `tableView:cellHeightForRowAtIndexPath:model:keyPath:` 一行调用
- 缓存机制:**每个 cell 高度按 indexPath 存 NSCache** — 滑出屏幕的 cell 高度不会重复计算
- 性能提升:滑动流畅度提升 20%+(2016-03-23 release notes 声称)
- 富文本行数控制(2017-11-11): `setMaxNumberOfLinesToShow` + `setSingleLineAutoResizeWithMaxWidth`

### 3. Flow 网格布局
`setupAutoWidthFlowItems:withPerRowItemsCount:verticalMargin:horizontalMargin:verticalEdgeInset:horizontalEdgeInset:` — 等宽网格(类似 UICollectionViewFlowLayout 的水平网格)
`setupAutoMarginFlowItems:withPerRowItemsCount:itemWidth:verticalMargin:verticalEdgeInset:horizontalEdgeInset:` — 等边距网格

零 view-for-indexPath 编码,直接 view array + 网格参数即可。

### 4. 富文本自适应
2016-01-23: `UILabel` 对 `attributedString` 的内容自适应(label.content size 按 attributedString 自动计算)。

### 5. 修复的痛点(全部从 release notes 蒸馏)
- 2018.11.28 — 修复违规调用 `load` super 导致 AutoLayout 失效
- 2018.07.02 — 修复"view 居中布局组合"失效 bug
- 2017.06.26 — 解决"UITableViewCellContentView 拒绝 App Store 审核"问题
- 2016.05.16 — 修复 xib view 部分约束失效
- 2016.04.30 — 修复 button 作为父 view 时内部子控件不能自动布局

每个修复点都对应一个**真实开发者踩坑** — 这是中文 iOS UIKit 时代的集体知识沉淀。

## Concepts

- [[concepts/swiftui-animatablemodifier-pattern]] — SDAutoLayout 是**链式 DSL 简化样板** 的 UIKit 时代版本;SwiftUI AnimatableModifier 是 SwiftUI 时代的同类思路(用 DSL 抽象掉繁琐的 framework 调用)
- [[concepts/deterministic-agent-memory]] — SDAutoLayout 把"约束"显式化,与"显式约束可被静态分析 / 引用追踪"的确定性记忆哲学同源
- [[concepts/agent-team-cost-overhead]] — SDAutoLayout 的核心价值 = **用结构化 DSL 替代样板代码**,减少开发者时间开销 — 与 agent 时代"用结构吸收成本"同思路

## Entities

- **gsdios**(作者) — 同时维护 SDAutoLayout 本库([gsdios/SDAutoLayout](https://github.com/gsdios/SDAutoLayout)) + 完整微信 demo [GSD_WeiXin](https://github.com/gsdios/GSD_WeiXin),中文 iOS 社区 2015-2018 时期的活跃开源作者

## Open Questions

- SwiftUI 时代(value-based layout + declarative)是否还需要类似 SDAutoLayout 的 UIKit 链式 DSL?—— 答案倾向于不需要**,因为 SwiftUI 的 `@State` + `VStack` 已经把约束隐藏了。但** 混合 UIKit + SwiftUI 项目(如老代码 UIKit 容器 + 新 SwiftUI 子树)仍有价值。
- SDAutoLayout 与 Mason(同样是 ObjC 链式 AutoLayout DSL)、SnapKit(Swift 端口版本)的设计哲学差异?
- v2.1.3 是 2018 年最终版本,作者后续是否在 SwiftUI 时代出新版?

## Related

- [[projects/dayfold/dayfold]] — SwiftUI 项目,虽然不直接用 SDAutoLayout,但"链式 DSL 降低样板"思想与 dayfold Emotion Wave 组件设计哲学相关
- [[concepts/ios-app-architecture]] — UIKit 时代架构模式对比

## Distill Insight

SDAutoLayout 的**真正价值**不在"代码少一行",而在:**它把 NSLayoutConstraint 4 行样板压缩成 1 行的同时,把所有约束暴露在 view 上,而不分散到多处** — 当开发者要"看这个 view 的全部约束"时,链式调用一目了然。这是 UIKit 时代"显式约束 > 隐式约定"的代表性工程实践。SwiftUI 的 declarative 革命把这条线推到极致(声明意图,不写约束),但 UIKit 时代这条思路仍是工程典范。

— base_confidence 0.55(GitHub repo,1 个 source;算法/源码详情可进一步深读 `UIView+SDAutoLayout.m` 1849 行核验)