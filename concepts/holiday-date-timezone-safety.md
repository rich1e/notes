---
title: >-
  节日日期的时区安全表示
category: concepts
tags:
  - programming
  - swift
  - ios
  - app-architecture
sources:
  - "_raw/_archived/Dayfold 全球节日日历技术方案.md"
summary: >-
  节日日期应以年月日作为逻辑标识而不是 Unix 时间戳：西方节日用 Gregorian 计算，展示用用户所在地区的 Calendar 与 TimeZone，避免跨时区转换造成日期偏移。
provenance:
  extracted: 0.78
  inferred: 0.20
  ambiguous: 0.02
base_confidence: 0.37
lifecycle: draft
lifecycle_changed: 2026-12-17
tier: supporting
created: 2026-12-17T11:14:05Z
updated: 2026-12-17T11:14:05Z
relationships:
  - target: "[[projects/dayfold/references/dayfold-global-holiday-calendar]]"
    type: derived_from
  - target: "[[concepts/holiday-date-rule-engine]]"
    type: related_to
  - target: "[[concepts/chinese-lunar-calendar-rules]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/Dayfold 全球节日日历技术方案|Dayfold 全球节日日历技术方案]]"
---

# 节日日期的时区安全表示

[[projects/dayfold/references/dayfold-global-holiday-calendar|Dayfold 节日日历方案]] 把日期与时区单列一节，理由是"全球节日日历中非常重要的部分"。核心是：节日是**日历日**概念，不是**时刻**概念，所以不能拿绝对时间戳当它的标识。^[inferred]

## 原则

- 用 Gregorian Calendar 计算西方节日。
- 用用户所在地区的 Calendar 与 TimeZone 处理日期展示。
- **不要用固定的 Unix 时间戳代表节日日期**，用年月日作为逻辑标识。
- 避免跨时区转换导致日期偏移。
- 中国农历节日需要独立的农历转换能力。

## 为什么时间戳会出错

时间戳是绝对时刻，同一时刻在不同时区会落到不同的日历日；把节日存成时间戳，跨时区转换时就会"漂"到相邻日期。年月日三元组没有时刻，因此天然不随时区漂移。^[inferred]

缓存 key 用 `holiday_{countryCode}_{year}`（国家 + 年份）而不是任何时刻值，也是同一思路的延伸：缓存与时区无关，切月直接读缓存。^[inferred]

## 与农历的关系

农历节日的日期归属另有规则——[[concepts/chinese-lunar-calendar-rules]] 记录了农历以 UTC+8 判定朔日与节气归属——这与"用用户所在时区展示"是两件事：历法判定用历法自己的时间标准，展示用用户时区。

## 测试要点

跨年（12-31 ↔ 1-1）、闰年（2-29 及相关日期）、美 / 欧 / 中三地时区、多国家同日节日、缓存重复查询结果一致、离线可用。

## Open Questions

- 用户时区与节日所属国时区不一致时（例如海外用户看春节），以哪个为准？来源未定义。
- 夏令时切换日恰逢节日时，展示层如何避免偏移？
- 节日详情页展示"所属国家"时，是否需要同时展示该国的当地日期？

## Sources

- [[_raw/_archived/Dayfold 全球节日日历技术方案.md]] — 第 11 节"日期与时区处理"与第 14 节"测试方案"
