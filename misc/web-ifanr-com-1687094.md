---
title: 卡帕西用 Claude 两小时重做 YouTube — 爱范儿
category: misc
tags:
  - claude-code
  - ai-agents
  - media
  - algorithm
  - open-source
sources:
  - https://www.ifanr.com/1687094
source_url: https://www.ifanr.com/1687094
created: 2026-11-09T07:56:28Z
updated: 2026-11-09T07:56:28Z
summary: Karpathy 用 Claude Code(桌面版,Opus 5.5,Medium 强度)约两小时做出 HackerTube——复刻 YouTube 界面但用 Hacker News 历年推荐作为筛选排序信号,收录 6454 个视频;它是策展层而非视频平台重建。
valid_from: 2026-11-02
provenance:
  extracted: 0.82
  inferred: 0.11
  ambiguous: 0.07
base_confidence: 0.45
lifecycle: draft
lifecycle_changed: 2026-11-09
tier: peripheral
affinity: {}

---

# 卡帕西用 Claude 两小时重做 YouTube

## Source

- URL: <https://www.ifanr.com/1687094>
- 媒体:爱范儿(ifanr)
- 作者:张子豪
- 发布:2026-11-02 16:03

## 概览

2026-11 上旬 [Andrej Karpathy](https://x.com/karpathy) 用 [[entities/claude-code|Claude Code]] 桌面版(模型 Opus 5.5,推理强度 Medium)在约两小时内做出 **HackerTube**(hackertube.org):界面完整复刻 YouTube 网页布局——左侧导航栏(点赞、历史、稍后再看)、右侧推荐流、同样的封面尺寸与播放量显示——但**内容筛选与排序信号换成 Hacker News 上近二十年的用户主动推荐**,收录 6454 个来自 YouTube 的视频。

起点是一句口语化的提示词:「帮我建一个 YouTube 风格的网站,但只限于多年来在 HN 上被反复推荐的视频。别犯任何错误。」

## 关键事实

- **人工只做三件事**:申请 Google Cloud API Key、开 VPS、买域名。编码、数据处理、部署、安全加固与优化全部交给 Claude ^[inferred]。
- **分类浏览**:艺术、软件工程、历史、思想、商业、游戏等多个主题。
- **详情页**展示该视频在 Hacker News 的评论、推荐人数、被推荐的时间段。
- **面向「去算法操纵」的设计**:不要求登录,观看状态保存在本地浏览器;封面不用上传者精心优化的图,而是从视频中间截一帧。
- **数据可导出**,交给使用者自己的 AI agent 重新生成一个版本。
- **衍生项目**:Hacker Papers(从 HN 帖子整理出 1000+ 篇 arXiv 论文)、一个书籍推荐站(识别出 1.5 万余本 HN 推荐过的书)、社区做的 Android TV 版 hackertube.tv。

## 核心机制:把排序信号换成人

YouTube 的推荐系统以点击率、观看时长、留存、互动等指标决定什么被看见,服务对象是平台增长。HackerTube 的冷启动信号是一个人**主动把链接贴给另一个人**——即 HN 用户多年积累的推荐行为。

一个可观察的旁证:站内播放量 Top 榜几乎全是十多年前的病毒视频(《鲨鱼宝宝》《江南 Style》、Rickroll 类梗视频),说明排序反映的是长期社区记忆而非当下热度 ^[inferred]。

详见 [[concepts/human-curated-recommendation]]。

## 局限与反方意见

- **没有重建平台**:不含视频托管、上传、版权管理、创作者分成、全球 CDN。它依赖 YouTube 的内容与元数据,也依赖 HN 的语料,本质是**建立在现有平台之上的个性化策展与推荐层**。
- **HN 品味 ≠ 普遍质量**:技术社区的口味不等于通用意义上的「好」,评论推荐还受年代、圈层、社区偏好影响。
- **实际试用反馈**:搜索结果仍会混入不相关内容,最后仍需人工挑选。
- **维护成本**:Karpathy 提到自己怀念早年的论文工具 arxiv-sanity,但当年维护太费工夫只能关掉;他认为放到今天会容易得多。

## 一处不一致

报道同时提到:有用户反映 Claude 近期限流严格、逆向软件常撞安全围栏;一位港科大博士生称自己只是让 Claude 提交任务和跑分析,就被标记为「训练竞争对手」,Opus 5.5 被降级到 Opus 5。而 Karpathy 能用同一模型完成界面复刻。是能力差异、账号权重还是风控边界,报道未给出答案 ^[ambiguous]。

## Concepts

- [[concepts/human-curated-recommendation]] — 用人类推荐信号替代平台参与度指标
- [[concepts/product-level-reverse-engineering]] — 逆向的是产品形态与信息组织,而非代码
- [[concepts/ai-agent]] — agent 承担完整工程链路的现实样本

## Entities

- [[entities/andrej-karpathy]] — 作者本人;此前也做过 arxiv-sanity
- [[entities/claude-code]] — 本次使用的工具与模型入口

## Open Questions

- 这类「策展层」产品的长期维护成本由谁承担?Karpathy 自己的前例(arxiv-sanity)是放弃。
- 当每个人都用 agent 重建自己的信息入口,公共推荐信号(HN、Reddit)本身会不会被个性化再切割,退化成新的小圈子?
- 报道提到的「Claude 逆向能力」与「风控围栏」的矛盾,是产品策略还是账号差异?^[ambiguous]

## Related

- [[concepts/agent-operating-system]] — agent 从「补全代码」到「执行完整工程链路」的定位变化
- [[skills/claude-code-token-optimization]] — 同为 Claude Code 能力边界的实践记录

## Sources

- [卡帕西用Claude两小时重做了YouTube，每个人都能拥有一个自己的互联网 — 爱范儿](https://www.ifanr.com/1687094)
