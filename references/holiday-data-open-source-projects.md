---
title: >-
  节日数据与规则的开源项目参考
category: references
tags:
  - open-source
  - github
  - programming
sources:
  - "_raw/_archived/Dayfold 全球节日日历技术方案.md"
summary: >-
  date-holidays、python-holidays、Nager.Date、Workalendar、holiday-calculator 五个开源项目在节日规则与法定节假日数据上的分工；许可证、数据来源与商业使用限制均未核查。
provenance:
  extracted: 0.88
  inferred: 0.10
  ambiguous: 0.02
base_confidence: 0.37
lifecycle: draft
lifecycle_changed: 2026-12-17
tier: supporting
created: 2026-12-17T11:14:05Z
updated: 2026-12-17T11:14:05Z
relationships:
  - target: "[[projects/dayfold/references/dayfold-global-holiday-calendar]]"
    type: related_to
  - target: "[[concepts/holiday-date-rule-engine]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/Dayfold 全球节日日历技术方案|Dayfold 全球节日日历技术方案]]"
---

# 节日数据与规则的开源项目参考

[[projects/dayfold/references/dayfold-global-holiday-calendar|Dayfold 节日日历方案]] 把下列项目列为节日数据与计算规则的参考来源，并建议**优先借鉴 date-holidays 的规则模型**，用其他项目补充节日数据。

| 项目 | GitHub | 方案中的用途 |
|---|---|---|
| date-holidays | <https://github.com/commenthol/date-holidays> | 全球节日规则参考（规则模型首选） |
| python-holidays | <https://github.com/vacanza/holidays> | 国家法定节日数据参考 |
| Nager.Date | <https://github.com/nager/Nager.Date> | 全球法定节假日参考 |
| Workalendar | <https://github.com/workalendar/workalendar> | 工作日及节日规则参考 |
| holiday-calculator | <https://github.com/itsallcode/holiday-calculator> | 节日规则引擎设计参考 |

## 许可证与数据来源必须先核查

来源明确写了：这些项目的**覆盖范围、规则完整度和许可证各不相同**，正式使用前需要检查各项目的 LICENSE、数据来源及商业使用限制。

本页没有核查任何一个项目的许可证条款——落地前必须逐个确认，不能直接照搬数据。^[inferred]

## 移植到 iOS 的隐含成本

这些项目主要不是 Swift 生态，方案选择的是"借鉴规则模型 + 自建 JSON 数据"，而不是引入运行时依赖（方案明确排除运行时依赖 Python、Node.js 或第三方 HTTP API）。因此规则模型要靠人读源码后重写，不是包依赖。^[inferred]

## Open Questions

- 五个项目各自的 LICENSE 是什么，是否允许商业闭源分发？数据来源是否要求署名？
- date-holidays 的规则模型是否覆盖农历与伊斯兰历？
- 各项目的数据更新频率如何，Dayfold 的"节日数据版本更新"（Phase 4）是否需要跟上游同步？
- 法定节假日数据在不同国家由谁维护，方案里的"国家法定节假日"口径是否与各国官方口径一致？

## Sources

- [[_raw/_archived/Dayfold 全球节日日历技术方案.md]] — 第 3 节"开源项目参考"
