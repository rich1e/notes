---
title: "CPU 降压的物理模型 × FIVR Offset 的实际语义"
category: synthesis
tags:
  - hardware
sources:
  - "[[concepts/cpu-undervolting]]"
  - "[[concepts/throttlestop-fivr-undervolting]]"
  - "[[entities/throttlestop]]"
  - "[[entities/kevin-glynn]]"
created: 2026-10-20T00:00:00Z
updated: 2026-10-20T00:00:00Z
summary: "offset 的收益在高频(turbo)实现,风险却在低频(800MHz-2GHz)暴露 —— 一个频率无关的标量参数耦合了两件发生在不同频率的事。mV Boost 的存在本身就是「Intel offset 频率无关」这一设计事实的直接推论。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-10-20"
base_confidence: 0.85
provenance:
  extracted: 0.32
  inferred: 0.60
  ambiguous: 0.08
relationships:
  - target: "[[concepts/cpu-undervolting]]"
    type: derived_from
  - target: "[[concepts/throttlestop-fivr-undervolting]]"
    type: derived_from
  - target: "[[entities/throttlestop]]"
    type: related_to
---

# CPU 降压的物理模型 × FIVR Offset 的实际语义

> [[concepts/cpu-undervolting]] 讲的是**为什么**降压有用: $P = C \times V^2 \times f$,1.2V → 1.1V 约省 16%。[[concepts/throttlestop-fivr-undervolting]] 讲的是**怎么做**:写 MSR 0x150 的负 offset。两页读起来是「原理 + 实现」的关系,但合起来看时,那个 offset **不是物理页隐含假设中的那个电压降** ^[inferred]。

## 一个标量,两个频率,两件相反的事

物理页的计算隐含一个均匀假设:降 100 mV,功率大致按 $(1.1/1.2)^2$ 降。工具页给出的是 offset 的真实语义 —— **对全频率段统一加 −100 mV 的减法**:

| 频段 | 原电压 | −100 mV 后 | 结果 |
|---|---|---|---|
| 高频 turbo 4–5 GHz | 1.0–1.2 V | 0.9–1.1 V | 仍然稳定 —— **收益在这里** |
| 低频 800 MHz–2 GHz | 0.7–0.9 V | 0.6–0.8 V | 可能跌到 0.6V 触发电气不稳定 —— **风险在这里** |

**收益在高频兑现,风险在低频暴露。** 而低频恰恰是:功耗本来就低(省不下什么)、但 CPU 停留时间最长(含全部 idle 与唤醒)。

风险页给的症状印证了这一点 —— 稳定性崩塌的signature 不是「跑满载崩」,而是:

> 黑屏唤醒 / 低负载崩溃 → 抬升 mV Boost(mV Boost @ 800 MHz 机制)

**你在为 4 GHz 的收益承担 800 MHz 的风险。** 一个标量参数把两件发生在不同频率、且方向相反的事耦合在了一起 ^[extracted]。

## 「安全 −100 mV 模板」的本质:用形状补标量

社区流传的稳定模板 = **−100 mV 全频 + mV Boost @ 800 MHz 加回 100 mV**。第二项的语义是:

> 在 800 MHz 频率点上加 100 mV 补偿,把对应那段曲线拉回安全区 —— 整条 V/F 曲线只在高频段有完整 −100 mV 收益,低频不受影响。

所以这个模板**本质是一条频率形状的补偿曲线,用来修补一个频率无关的标量参数**。参数形状(常数)与现象形状(随 V/F 曲线变化)不匹配,补偿项就是把这个不匹配手工填平 ^[inferred]。

## 跨厂商对照:mV Boost 为什么会存在

物理页的「AMD 实现路径」给出对照:

> Ryzen Controller / Curve Optimizer:在 PBO 里给每核一个 negative value,**通过 V/F 曲线整体下移**。**Ryzen 不支持 FIVR Offset 概念**,但目标效果一样。

关键差别在"整体下移"四个字 —— AMD 的原语**天生就是频率形状的**(直接编辑 V/F 曲线),Intel 的 FIVR offset 是**一个标量减法**。于是:

> **mV Boost 这个功能的存在本身,就是「Intel 的主降压旋钮是频率无关的」这一设计事实的直接推论。** 它不是一个独立的便利特性,而是 Intel 方案为补齐 AMD 方案免费获得的频率形状而必须存在的第二级旋钮 ^[inferred]。

这解释了为什么在 ThrottleStop 里这两个选项总是一起出现 —— 它们是一个方案的两半。

## 张力与权衡

**这个"缺陷"其实是粗略近似的必然结果。** 理想的降压是**频率形状的**:只在高电压高频段移动,低电压低频段不动。统一 offset 是对一个理想 V/F 平移的标量近似。**同一份频率形状性既制造了风险,也正是收益想要的形态** —— 把收益精确集中在 turbo,正是降压的目的。

所以问题不在于参数是标量,而在于**这个近似被当作一个无默认补偿的裸标量暴露给用户**。用户必须自己知道要配 mV Boost,否则默认值就是不安全的 —— 而没有任何机制提示这一点 ^[inferred]。

## 最强的反对意见

**本页的分析完全建立在文档与单个社区线程之上,没有跨硅片世代的实测支撑。** "稳定性悬崖位于 0.7–0.9V 电压带"是 FIVR 页从 V/F 曲线推出的结论,来源是 m16 R1 一个社区线程。实际行为受 VID 表质量、load-line、AVX offset domain 影响很大 —— 悬崖可能跟着 VID / 负载线走,而不是跟着绝对电压走。此外本页把 V/F 曲线当作平滑单调处理,而真实曲线在过渡频段并不如此 ^[ambiguous]。

可检验的查询:

> test: 在同一颗 CPU 上把 offset 从 0 扫到 −150 mV(步进 5 mV),同时记录 WHEA 事件并做 idle/wake 循环 —— 稳定性悬崖真的落在 0.7–0.9V 预测带,还是跟着 VID / load-line 走?若跟着后者走,本页的「频率耦合」框架需要改为「电压-负载线耦合」。

## 开放问题

- **低频段的 offset 收益实际是多少?** 若接近 0,那"统一 offset"的代价就是**在零收益区间上承担全部风险** —— 这把问题从"如何补偿"变成"为何不默认只对高频段生效"。需要测量,推理给不出答案
- **AVX offset(domain)是否引入了第三个维度?** 重负载下额外降压,与本文的频率维度是正交还是耦合
- **OEM 的 TCC Offset 是否真是更优路径?** 工具栈页称它与降压"正交"(温度天花板而非电压)。若正交,存在一条不碰 V/F 曲线的降温路径 —— 但代价是撞上限而非省电,两者的实际取舍本页未涉及

## Related

- [[concepts/cpu-undervolting]] — $P=C V^2 f$、Intel/AMD 实现路径、风险与稳定化
- [[concepts/throttlestop-fivr-undervolting]] — MSR 0x150 写入流程、mV Boost 机制
- [[entities/throttlestop]] — 工具本体的功能与限制
- [[entities/kevin-glynn]] — 作者
- [[references/techpowerup-m16-r1-undervolt-thread]] — 社区验证「安全模板」的来源
- [[references/ultrabookreview-throttlestop-guide-2026]] — 教程层来源