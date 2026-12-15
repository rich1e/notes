---
title: LunarCore Swift API 用法
category: skills
tags: [swift, ios, skill]
aliases: [LunarCore usage, Swift lunar calendar API]
sources:
  - "repo:github.com/wbx1-Ltd/LunarCore-Swift"
summary: >-
  LunarCore 的常用调用：公历/农历互转、24 节气、干支生肖、农历生日与闰月回退、Formatter、Date 互操作；含可选值处理与 UTC+8 默认时区。
valid_from: 2026-12-03
provenance:
  extracted: 0.90
  inferred: 0.08
  ambiguous: 0.02
base_confidence: 0.54
lifecycle: draft
lifecycle_changed: 2026-12-03
tier: supporting
created: 2026-12-03T06:48:15Z
updated: 2026-12-03T06:48:15Z
relationships:
  - target: "[[entities/lunarcore-swift]]"
    type: related_to
  - target: "[[concepts/chinese-lunar-calendar-rules]]"
    type: related_to
---

# LunarCore Swift API 用法

```swift
import LunarCore

let calendar = LunarCalendar.shared
let fmt = LunarFormatter(locale: .chinese)
```

## 公历 ↔ 农历

```swift
let lunar = calendar.lunarDate(from: SolarDate(year: 2025, month: 1, day: 29)!)!
print(fmt.string(from: lunar))                  // 二〇二五年正月初一
print(fmt.string(from: lunar, useGanZhi: true)) // 乙巳年正月初一

let mid = calendar.solarDate(from: LunarDate(year: 2025, month: 8, day: 15)!)!
print(mid)  // 2025-10-06（中秋）
```

`SolarDate` / `LunarDate` 是带校验的值类型；构造失败返回 nil，转换结果也是可选值，必须先解包。

## 24 节气

```swift
let qm = calendar.solarTermDate(.qingMing, in: 2025)!   // 2025-04-04
let terms = calendar.solarTerms(in: 2025)               // [(term, date)]
if let term = calendar.solarTerm(on: SolarDate(year: 2025, month: 4, day: 4)!) {
    print(term.chineseName)  // 清明
}
```

## 干支与生肖

```swift
print(calendar.yearGanZhi(for: 2025).chinese)   // 乙巳
print(calendar.zodiac(for: 2025).emoji)          // 🐍

let today = SolarDate(year: 2025, month: 6, day: 15)!
print(calendar.dayGanZhi(for: today).chinese)    // 壬午
print(calendar.monthGanZhi(for: today).chinese)  // 壬午
```

注意边界：**干支年以立春为界，生肖以正月初一为界**；跨春节/立春的日期两者可能不同步。

## 农历生日与闰月回退

```swift
let birthdays = calendar.lunarBirthdays(month: 8, day: 15, years: 10)

// 生日是闰四月十五，但 2026 没有闰四月 → 自动回退到平四月十五
let next = calendar.nextLunarBirthday(month: 4, day: 15, isLeapMonth: true)!
```

回退规则是产品决策：闰月生日在没有对应闰月时落到平月同日；是否需要保留“闰月”语义由调用方决定。

## 年份信息

```swift
calendar.leapMonth(in: 2025)                         // 6（闰六月）
calendar.daysInMonth(1, isLeap: false, year: 2025)   // 29 或 30
calendar.daysInYear(2025)                            // 384（有闰月）
calendar.lunarNewYear(in: 2025)                       // 2025-01-29
calendar.supportedYearRange                            // 1900...2100
```

## Foundation.Date 互操作

```swift
let today = calendar.lunarDate(from: Date())!   // 默认时区 Asia/Shanghai

let date = SolarDate(year: 2025, month: 6, day: 15)!
let foundationDate = date.toDate(in: TimeZone(identifier: "Asia/Shanghai")!)!
let back = SolarDate.from(foundationDate, in: TimeZone(identifier: "Asia/Shanghai")!)!
```

库内部按 UTC+8 判定农历日期归属；传入 `Date` 时默认也是 `Asia/Shanghai`。跨时区展示要显式处理，不能假设用户本地时区等于北京时间。

## 格式化

```swift
fmt.string(from: lunar)                  // 二〇二五年正月初一
fmt.shortString(from: lunar)             // 正月初一
fmt.monthName(6, isLeap: true)           // 闰六月
fmt.dayName(15)                          // 十五
fmt.chineseYear(2025)                    // 二〇二五
```

## 并发

`LunarCalendar` 与模型类型满足 `Sendable`；`shared` 可跨线程使用。节气表外年份的实时计算有内部锁与缓存，不需要调用方额外加锁。

## 常见坑

- 忘记解包可选值，或把非法 `LunarDate(year:month:day:)` 当成有效。
- 用本地时区构造 `Date` 后直接转农历；应先统一到 `Asia/Shanghai`。
- 把“春节”当作干支年边界；干支年看立春。
- 认为闰月生日每年都有；必须调用 `nextLunarBirthday` 的回退逻辑。

## Related

- [[entities/lunarcore-swift]] — 库能力与精度
- [[concepts/chinese-lunar-calendar-rules]] — 规则与边界案例
- [[references/lunarcore-swift-astronomical-engine]] — 算法与索引
- [[concepts/swift-fundamentals]] — 值类型、可选值、协议

## Sources

- <https://github.com/wbx1-Ltd/LunarCore-Swift> — README.en.md / README.md 的 Usage 与 API Overview（2026-12-03 克隆读取）
