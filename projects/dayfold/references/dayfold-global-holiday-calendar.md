---
title: >-
  Dayfold 全球节日日历技术方案
category: project
tags:
  - dayfold
  - ios
  - swift
  - swiftui
  - app-architecture
sources:
  - "_raw/_archived/Dayfold 全球节日日历技术方案.md"
summary: >-
  Dayfold 离线全球节日日历的方案设计：Swift 规则引擎 + JSON 节日数据 + Foundation Calendar，四类日期规则、七国首期覆盖、四阶段落地；目前仍是计划，尚未实现。
provenance:
  extracted: 0.85
  inferred: 0.13
  ambiguous: 0.02
base_confidence: 0.37
lifecycle: draft
lifecycle_changed: 2026-12-17
tier: supporting
created: 2026-12-17T11:14:05Z
updated: 2026-12-17T11:14:05Z
relationships:
  - target: "[[projects/dayfold/dayfold]]"
    type: related_to
  - target: "[[concepts/holiday-date-rule-engine]]"
    type: uses
  - target: "[[concepts/holiday-date-timezone-safety]]"
    type: uses
  - target: "[[references/holiday-data-open-source-projects]]"
    type: derived_from
snapshots:
  - "[[_raw/_archived/Dayfold 全球节日日历技术方案|Dayfold 全球节日日历技术方案]]"
---

# Dayfold 全球节日日历技术方案

面向全球用户的 [[projects/dayfold/dayfold|Dayfold]] 日记 App 计划增加节日识别：浏览日历、创建日记或查看某天记录时，按日期自动识别节日并展示名称与信息。硬约束是**完全离线**、覆盖中国与欧美主流国家、支持固定与动态日期、后续可扩展自定义节日。**本方案尚未实现**，本页记录的是设计决策与落地分期。

## 技术选型

Swift 节日计算引擎 + JSON 节日数据 + Foundation Calendar（Swift / SwiftUI / Codable / JSON）。明确排除在 iOS 运行时依赖 Python、Node.js 或第三方 HTTP API。

## 架构分层

数据与计算逻辑分离，调用链：

`Dayfold App → HolidayService → HolidayCalculator → (FixedDateRule | DynamicDateRule: Easter / NthWeekday / EasterOffset) → HolidayStore → Holiday JSON → Holiday Model → SwiftUI`

| 模块 | 职责 |
|---|---|
| HolidayService | 对外提供节日查询服务 |
| HolidayCalculator | 计算节日具体日期 |
| HolidayRule | 定义节日计算规则 |
| HolidayStore | 加载及管理节日数据 |
| HolidayProvider | 提供指定国家的节日数据 |
| HolidayFormatter | 处理节日名称和本地化 |

规则细节见 [[concepts/holiday-date-rule-engine]]，日期与时区原则见 [[concepts/holiday-date-timezone-safety]]。

## 数据模型

- `Holiday`：`id` / `name` / `englishName` / `countryCodes` / `category` / `calculation`，外加 `isPublicHoliday` / `isReligious` / `description`。
- `HolidayCategory`：traditional / cultural / relationship / national / lifestyle 五类。
- `HolidayCalculation`：带 `type` 标识的 Codable 结构（fixed / nthWeekday / easter / relative），各规则只填对应字段——刻意避免关联值枚举带来的 JSON 编码复杂度。
- `HolidayCountry`：国家代码用 ISO 3166-1 Alpha-2（CN / US / GB / DE / FR / CA / AU）。
- **节日分类与法定假日是两个独立维度**：分类回答"这是哪一类节日"，`isPublicHoliday` / `isReligious` 等属性回答"是否法定、是否宗教、是否公共纪念、是否商业或文化活动"。

## JSON 数据组织

按国家拆分，避免单文件过大。`Resources/Holidays/` 下放 `countries.json`（国家及地区）、`common.json`（全球通用节日）与 `CN.json` / `US.json` / `GB.json` / `DE.json` / `FR.json` / `CA.json` / `AU.json`。

单条示例（情人节）：`countryCodes: ["US","GB","DE","FR","CN"]`、`category: relationship`、`calculation: {type: fixed, month: 2, day: 14}`、`isPublicHoliday: false`、`isReligious: false`。

## 覆盖范围分期

| 阶段 | 国家 | 重点节日 |
|---|---|---|
| 一 | CN / US / GB / CA / AU / DE / FR | 春节、清明、端午、中秋；感恩节、独立日、劳动节；圣诞节、节礼日、复活节；加拿大国庆日；澳大利亚日；德国统一日；巴士底日 |
| 二 | 意大利、西班牙、荷兰、瑞士、瑞典、挪威、丹麦、爱尔兰 | 扩展欧洲 |
| 三 | 日本、韩国、印度、巴西、墨西哥、新加坡、阿联酋 | 全球扩展 |

## Service API

`HolidayServiceProtocol` 提供三个查询入口：指定日期 + 国家码 → `[Holiday]`；指定年份 + 国家码 → `[HolidayOccurrence]`；指定年月 + 国家码 → `[HolidayOccurrence]`。`HolidayOccurrence` 表示节日及其实际发生日期。

Service 层统一负责六件事：国家节日与全球节日合并、按年份计算动态日期、按日期过滤、同一天多节日合并、日期排序、年度结果缓存。

## 性能与缓存

节日数量少，首期不需要数据库：JSON 在应用启动时按需加载，每年计算一次，按国家 + 年份做内存缓存（key `holiday_{countryCode}_{year}`，如 `holiday_US_2026`），日历切月直接读缓存，不每次重算。

## UI 三处落点

- **日历页**：日期下方展示节日标识；普通节日用轻量标签，重要节日用图标；同一天多节日只展示一个主要标识，其余通过详情展开。
- **日记编辑页**：当天有节日时自动展示（如 `🎄 Christmas Day`），但**不强制写入日记正文**。
- **节日详情**：名称、英文名、介绍、所属国家、分类、是否法定假日。

## 测试方案

固定日期（元旦 / 圣诞 / 情人节）、动态日期（母亲节 / 感恩节）、复活节跨年份、相对日期（Good Friday / Easter Monday）、跨年（12-31 ↔ 1-1）、闰年（2-29 及相关日期）、时区（美 / 欧 / 中）、多国家同日、缓存重复查询一致、离线可用；建议补 2025—2035 年的节日计算基准数据。

## 落地分期

1. **Phase 1 基础能力**：数据模型、HolidayCalculator、固定日期、NthWeekday、西方复活节、相对日期、HolidayService。
2. **Phase 2 节日数据**：全球通用 + CN / US / GB / DE / FR / CA / AU 数据与校验。
3. **Phase 3 UI 集成**：日历标识、编辑页提示、详情页、按用户地区过滤。
4. **Phase 4 扩展能力**：农历节日、伊斯兰历节日、更多国家、自定义节日、节日数据版本更新。

## 验收标准

离线可查；首期国家与地区覆盖；固定 / 动态 / 复活节及衍生节日计算准确；同一天允许多个节日；多国家节日展示；时区切换不造成日期偏移；数据与计算逻辑独立；新增节日不需要修改核心计算引擎。

## 最终技术决策

| 项目 | 决策 |
|---|---|
| 开发语言 / UI 框架 | Swift / SwiftUI |
| 日期处理 | Foundation Calendar |
| 数据格式 / 数据模型 | JSON / Codable |
| 节日计算 | 本地规则引擎 |
| 数据来源 | date-holidays、python-holidays 等开源项目（见 [[references/holiday-data-open-source-projects]]） |
| 网络依赖 / 数据库 | 无 / 首期不需要 |
| 缓存 | 内存缓存 |
| 首期国家 | CN、US、GB、DE、FR、CA、AU |

核心原则：**节日数据与计算引擎分离、国家与节日分类分离、日期计算与 UI 展示分离**。

## 未决问题

- 农历节日（春节 / 端午 / 中秋）需要独立的 `LunarCalendarCalculator`，方案把它放在 Phase 4；vault 已有 [[concepts/chinese-lunar-calendar-rules]] 与 [[skills/swift-lunar-calendar-usage]] 可作起点。^[inferred]
- 伊斯兰历节日（斋月、开斋节）需考虑历法与地区差异，方案未给算法。
- 五个开源数据源的 LICENSE、数据来源与商业使用限制**均未核查**，正式使用前必须逐个确认。
- 节日数据版本更新机制（Phase 4）没有设计细节。

## Sources

- [[_raw/_archived/Dayfold 全球节日日历技术方案.md]] — 本页蒸馏自该方案草稿（17 节 / 628 行）
