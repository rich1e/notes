---
title: NDS 世代烧录卡回忆录
category: journal
tags:
  - game
  - retro-gaming
  - nds
  - personal
summary: 错过 NDS 世代后补票的烧录卡折腾经历：DS Two、R4 COM 卡、SuperCard Mini SD、ChisFlash 的横向对比与使用体验。
sources:
  - https://www.omega.im/866/
  - "Clippings/电波的电玩记忆-NDS世代 – 电波万事屋"
  - "Clippings/nds折腾"
created: 2026-06-29
updated: 2026-12-23T05:34:30Z
tier: peripheral
lifecycle: draft
lifecycle_changed: "2026-12-23"
lifecycle_reason: "refreshed against Clippings/电波的电玩记忆-NDS世代 – 电波万事屋.md + Clippings/nds折腾.md on 2026-12-23"
base_confidence: 0.55
provenance:
  extracted: 0.87
  inferred: 0.10
  ambiguous: 0.03
relationships:
  - target: "[[entities/nds-flashcard]]"
    type: related_to
  - target: "[[entities/neogeo-mame]]"
    type: related_to
---

# NDS 世代烧录卡回忆录

> 整个 NDS 世代完全错过，3DS 发售后才入手 NDSL，以折腾烧录卡为主要乐趣。

## NDS 烧录卡横评

NDSL 具备 Slot-1（NDS 插槽）和 Slot-2（GBA 插槽），折腾价值丰富。

### DS Two（SuperCard 出品）— 公认第一

- 即时存档功能远超 R4 COM 卡
- TempGBA 模拟器兼容性优于 GBA Runner 2
- 已停售，二手价 ¥200+

### R4 COM 卡（山寨）— 3DS 附赠、知名度最高

- 作者当年买的 3DS 就附赠了一张 COM 卡；R4 这个名字本身很有名（2009 年起的 R4 案件）
- 实为 DSTTi 山寨 + 时间炸弹（图标炸弹人 = 有倒计时，到期要刷固件）
- 原版 R4 团队早已跑路，市面现存全为山寨

### R4 系列分裂史 — HK / COM / CN 区别

> 整个 R4 名号的来源：2013 年经销与开发团队内部分裂，一部分人另起门户成立 HK 版本。

- **r4.com**（原版）→ 13 年分裂 →
- **r4isdhc.com HK 版** — 海绵宝宝图标；源只说「com 版兼容性比 hk 略差」，即 HK 兼容性更好
- **r4isdhc.com COM 版** — 炸弹人图标，兼容性比 HK 略差但量大便宜，可用第三方内核破解倒计时
- **r4isdhc.com.cn** — 山寨卡 + Wood 内核，淘宝俗称「新 HK 卡」，图标一般是两把剑，兼容性还行但功能略差、**不支持即时存档**
- **DSOne** — 另一公司产品，家族关系简单

**结论**：源里没有给出横向排序，只说 DS One 与 R4 HK 银卡「测下来实际上感觉也差不多」。原页的 `r4hk > dsone > r4com > r4cn` 无源，已删。

### DS One / R4 HK 银卡 — 第二梯队

- 功能与 DS Two 接近，无 TempGBA
- 体验差距不大

> 源里「拷上 TT 内核 / Wood 内核 / YS 内核」说的是**其他还算常见的 NDS 烧录卡**的普遍情况，不是这两张卡的专属特征。

### Hyper-R4i — 收藏品

- 内核号称是**部分**原版 R4 团队参与开发的
- 即时存档功能不好用
- 疑为 AceKard 或 EZ-Flash Vi 山寨（PCB 未拆验证）

## GBA 烧录卡（Slot-2）

### SuperCard Mini SD + SuperFW 固件

- 远古产品，David GF 开源固件使其焕发新生
- 除时钟功能需模拟外基本无短板
- 标准 GBA 卡带尺寸，插在 NDSL 凸出，适合 GBA SP
- 2025-05 市场现状：网上能买到的大多数都是抄板山寨版（贴纸模糊、号称 Mini SD 实则用 TF 卡），但能用

### ChisFlash（开源）

- 近年流行，**开源硬件**，二手制卡大佬有售
- PCB 画工精良
- 作者**还没实际用过**；只说「或许之后会买一张**时钟卡**重温一下绿宝石」——ChisFlash 本身是否带时钟源里没写

## 印象最深的 NDS 游戏

- **极限脱出999**（玩完善人死亡后再玩的）
- **苍月十字架**（魔封阵画得真要疯）
- 语言障碍下以汉化版为主，收藏卡带但通常不直接玩

## 核对说明（2026-12-23）

- 本地源只有 2 份：`Clippings/电波的电玩记忆-NDS世代 – 电波万事屋.md`（其 `source:` 就是 frontmatter 里的 `https://www.omega.im/866/`，两者是同一份材料）与 `Clippings/nds折腾.md`（R4i-SDHC 内核 / 版本区分 / FAQ）
- 本轮修正：删掉无源的「DS Two 自带缓存、模拟 GBA 不卡」；「3DS 附赠标配」改为「作者当年买的 3DS 附赠」；HK 版删掉无源的「内核最优秀 / 可刷 bl2ck 内核 / 2017-18 停产 / 市面基本是假的 ¥40+」；补 cn 版图标「两把剑」；删掉无源的横向排序 `r4hk > dsone > r4com > r4cn`（源说 DS One 与 R4 HK 银卡「差不多」）；TT/Wood/YS 内核的说法改挂到「其他常见卡」；Hyper-R4i 补「部分」；ChisFlash 的「带时钟」是误读（源里是「或许之后买一张时钟卡」）
- 仍无本地源支撑的说法已全部删除或改写；本页保持 `lifecycle: draft`（个人回忆录，`base_confidence: 0.55`）

## 相关页面

- [[entities/nds-flashcard]] — NDS 烧录卡技术详情与使用指南

## Related

- [[entities/neogeo-mame]] — NEOGEO / MAME 模拟器配置
