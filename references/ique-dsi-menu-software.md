---
title: iQue DSi 内置软件一览
category: references
tags: [nintendo, ique, programming, nds]
sources: ["buckets/books/DSiSoftware.pdf"]
created: 2026-07-01T00:00:00Z
updated: 2026-12-23T03:47:33Z
summary: iQue DSi 菜单中内置软件、卡式软件图标及软件位置移动方法的参考。
base_confidence: 0.83
lifecycle: reviewed
lifecycle_changed: 2026-12-23
lifecycle_reason: "refreshed against buckets/books/DSiSoftware.pdf on 2026-12-23"
tier: supporting
provenance:
  extracted: 0.90
  inferred: 0.10
  ambiguous: 0.00
relationships:
  - target: "[[skills/pictochat]]"
    type: related_to

---

# iQue DSi 内置软件一览

开启 [[entities/ique-dsi|iQue DSi]] 主机电源后会显示 **iQue DSi 菜单**：这里排列着插在 DS 卡槽中的卡式软件以及主机内置软件等图标，点触这些图标就能开始游戏或进行主机设置。

## 菜单界面元素

手册「画面说明」列出的元素（方位来自插图，文字层未给方位）：

| 元素 | 说明 |
|---|---|
| 用户名 | 图示标注在画面上方 ^[inferred] |
| 日期·时间 | 图示标注在画面上方 ^[inferred] |
| 音量显示 | 图示标注在画面左侧 ^[inferred] |
| 电池电量显示 | 四种状态：多 / 少 / 只剩微量（闪烁）/ 正在充电 |
| 拍摄的相片 | 显示在 iQue DSi 菜单的上屏幕 |
| 软件的介绍 | 当前选中软件的介绍 ^[inferred] |
| 开始光标 | 点触此处的软件，就能将其启动 |

### 上屏幕相片

- 在照相机模式中拍摄的相片会显示在 iQue DSi 菜单的上屏幕
- 若拍摄了多张相片，启动 iQue DSi 菜单或翻开／合上主机时所显示的相片会**随机转换**
- 可在 [[skills/ique-dsi-camera|iQue DSi 趣照]] 的相册里更改要显示的相片（手册 18 页）

## 内置软件图标

| 软件 | 页码 |
|---|---|
| 主机设置 | p.42 |
| [[skills/ique-dsi-camera|iQue DSi趣照]] | p.07 |
| [[skills/ique-dsi-sound|iQue DSi趣音]] | p.25 |
| [[references/ique-dsi-shop|iQue DSi商店]] | p.35 |
| iQue DS下载游戏 | p.38 |
| [[skills/pictochat|PictoChat（涂鸦聊天）]] | p.39 |
| [[entities/nintendo-wansui|任天狗狗]] | p.06 |

## 卡式软件图标

| 状态 | 图标 |
|---|---|
| DS 卡槽中没有插入游戏卡 | 显示空白卡槽图标 |
| DS 卡槽中插入了游戏卡 | 显示此游戏的图标；手册插图左侧图标为「NEW 超级马力欧兄弟」 |

## 其他图标

| 图标 | 说明 |
|---|---|
| 剩余盒子图标 | 未装入软件时的图标；只可添加与此图标数量相同的软件 |
| 礼盒图标 | 在 iQue DSi 商店通过购买等操作添加软件后会显示为此状态，点触后便会变为该款软件的对应图标 |

## 软件一览的滚动与移动

滚动：点住软件一览并左右滑动，或按十字键的左右键。

移动步骤：

1. 点触并向上滑动想要移动的软件
2. 滚动软件一览，直至想要移动到的位置
3. 点触软件，滑动至想要移动到的位置
4. 移动完毕

## 照相机模式

- **进入**：在 iQue DSi 菜单画面中按两个按键图标之一便能切换至照相机模式 ^[ambiguous]（手册此处印的是按键图标，文字层取不到键名）
- **保存位置**：拍摄的相片会保存至主机内存
- **画面**：显示「可以拍摄的剩余张数」，并可从此启动 iQue DSi 趣照（手册 07 页）
- **模式内操作**：拍摄 / 内外照相机的切换 / 返回 iQue DSi 菜单 / 拍摄键等 / 操作键的显示·不显示；手册注明「使用（）内的键也能进行相同操作」 ^[ambiguous]（按键同为图标，文字层取不到键名）

## 玩卡式软件

开始游戏时：

1. 将游戏卡插入 DS 卡槽（感觉很难插入时先取出，确认卡的插入方向）
2. 按电源／重启键
3. 点触卡式软件的图标
4. 之后的操作方法请查看各游戏的使用说明书

结束游戏时：

1. 长按电源／重启键
2. 将游戏卡按进去后取出（在用力按入的状态下松开手指，游戏卡可能被迅速弹出）
3. 收起手写笔

## 核对说明（2026-12-23）

- 手册身份：《iQue DSi 操作篇 使用说明书》，神游科技（中国）有限公司，©2009 Nintendo，`TWL-CHN(B)`，型号 TWL-001(CHN)
- 页码为手册自身页码（p.02–p.72）；PDF 每张物理页含 2 页手册内容，物理页码与手册页码不一致
- 方位、按键名等只出现在插图图标里的信息已标 ^[inferred] / ^[ambiguous]
- 本轮修正：卡式软件图标「超级力欢兄弟」→「NEW 超级马力欧兄弟」；「剩余盒子数量与软件数量相同」→「只可添加与此图标数量相同的软件」；删掉礼盒图标「短暂显示」；「按 [内] 或 [外] 键切换至照相机模式」拆成「进入照相机模式」与「模式内内外照相机切换」两件事

## Related

- [[skills/pictochat]] — PictoChat（涂鸦聊天）操作指南
