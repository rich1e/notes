---
title: PTP 延迟测量 — E2E 与 P2P 四时间戳法
category: concepts
tags: [ptp, ieee-1588, algorithm, network-protocol]
sources: ["https://github.com/Lularible/ptp-book"]
created: 2026-07-03T09:00:00Z
updated: 2026-12-23T07:39:29Z
summary: "PTP 用四个时间戳算 meanPathDelay 与 offsetFromMaster：E2E 测端到端路径，P2P 逐链路测量；实际计算必须扣掉 correctionField 与 delayAsymmetry"
base_confidence: 0.85
lifecycle: reviewed
lifecycle_changed: 2026-12-23
lifecycle_reason: "refreshed against ptp-book upstream HEAD 4bb6763 (2026-12-13)"
tier: core
provenance:
  extracted: 0.92
  inferred: 0.06
  ambiguous: 0.02
relationships:
  - target: "[[concepts/ptp-ieee1588]]"
    type: related_to
  - target: "[[concepts/ptp-clock-types]]"
    type: related_to
  - target: "[[concepts/ptp-message-types]]"
    type: uses
  - target: "[[concepts/ptp-tlv-extension]]"
    type: related_to
  - target: "[[synthesis/ptp-ieee1588 × linuxptp]]"
    type: related_to
  - target: "[[references/ptp-book-overview]]"
    type: derived_from
---

# PTP 延迟测量 — E2E 与 P2P 四时间戳法

[[concepts/ptp-ieee1588|PTP]] 必须精确知道**单程网络延迟**，才能从"传输时差"中分离出"时钟偏移"。

## 核心数学

```
主时钟                          从时钟
  │ t1: 发送 Sync               │
  │ ──────────────────────────► │ t2: 收到 Sync
  │                             │
  │ t3: 收到 Delay_Req          │ (t3内部): 发送 Delay_Req
  │ ◄────────────────────────── │
  │                             │ t4: 收到 Delay_Resp
  │ ──Delay_Resp(t3)──────────► │
```

设主→从单程延迟为 `d₁`，从→主单程延迟为 `d₂`：

```
t2 - t1 = offset + d₁
t4 - t3 = -offset + d₂

联立（假设链路对称，d₁ = d₂ = delay）：
delay  = [(t2 - t1) + (t4 - t3)] / 2
offset = (t2 - t1) - delay
       = [(t2 - t1) - (t4 - t3)] / 2
```

**对称性假设**是 PTP 精度的关键限制。非对称链路（光纤上下行不同、不同方向走不同路由）会引入系统性误差。

以上两式是标准所说的**名义值**：既没有透明时钟，也没有不对称校正。实际计算见下文「考虑 correctionField」。

## 不对称误差的量化

设主→从延迟 `t_ms`、从→主延迟 `t_sm`，定义 `delayAsymmetry = (t_ms - t_sm) / 2`：

- **meanPathDelay 不受影响**：它等于 (t_ms + t_sm) / 2，仍然正确
- **offsetFromMaster 会引入误差**：`计算出的 offset = 真实 offset + delayAsymmetry`

例：真实 offset = +50ns、t_ms = 100ns、t_sm = 150ns，则 delayAsymmetry = −25ns，从时钟算出 25ns，以为自己只快了 25ns，实际快了 50ns。

**三种应对方式**：

1. **配置 `portDS.delayAsymmetry`**：已知链路不对称（如光纤长度差）时通过管理接口写入，PTP 计算时补偿。标准只说该值"例如基于外部测量（超出标准范围）并通过管理机制配置"，不规定用哪种仪器
2. **改用 P2P 机制**：逐链路测量，各段不对称可独立处理
3. **外部校准**：用示波器、时间间隔计数器等实测后配置进设备（工程实践，非标准条款）

## E2E 延迟测量机制

### 流程

```
主时钟                          从时钟
  │ Sync（t1）                   │
  │ ──────────────────────────► │ t2 记录
  │ Follow_Up（携带 t1 精确值）  │
  │ ──────────────────────────► │ 得到精确 t1
  │                             │ 发送 Delay_Req（t3）
  │ ◄────────────────────────── │
  │ 记录 t4                     │
  │ Delay_Resp（携带 t4）        │
  │ ──────────────────────────► │ 得到 t4
  │                             │ 计算 offset 和 delay
```

### Follow_Up 报文的意义

硬件时间戳在报文发出后才能读取，无法提前写入 Sync 报文。因此：

- **单步模式（One-step）**：硬件在报文传输时实时修改 [[concepts/ptp-message-types|Sync]] 的 `originTimestamp` 字段，无需 Follow_Up
- **两步模式（Two-step）**：先发 Sync（时间戳为 0），硬件记录精确发出时间，随后软件发送 Follow_Up 携带该时间

两步模式对硬件要求低，更常见。

### E2E 的局限

中间经过的普通交换机（非 TC）会引入不确定的排队延迟，导致测量的 delay 包含交换机延迟，误差增大。

### 考虑 correctionField 的完整公式

**meanPathDelay（one-step）**：

```
meanPathDelay = [(t2 - t1) + (t4 - t3)
                 - correctedSyncCorrectionField
                 - Delay_Resp.correctionField] / 2
```

**meanPathDelay（two-step）**：还要再减 `Follow_Up.correctionField`，并用 Follow_Up 的 `preciseOriginTimestamp` 代替 Sync 的 `originTimestamp`：

```
meanPathDelay = [(t2 - t1) + (t4 - t3)
                 - correctedSyncCorrectionField
                 - Follow_Up.correctionField
                 - Delay_Resp.correctionField] / 2
```

**offsetFromMaster（one-step）**：

```
offsetFromMaster = t2 - originTimestamp - meanPathDelay - correctedSyncCorrectionField
```

**offsetFromMaster（two-step）**：

```
offsetFromMaster = t2 - preciseOriginTimestamp - meanPathDelay
                   - correctedSyncCorrectionField - Follow_Up.correctionField
```

其中 `correctedSyncCorrectionField = Sync.correctionField + ingressDelayAsymmetry`。

各字段承载的内容：

| 字段 | 内容 |
|------|------|
| `Sync.correctionField` | 主时钟的小数纳秒部分 + 所有透明时钟的驻留时间 + 入口不对称校正值 |
| `Follow_Up.correctionField` | two-step 下的精确时间戳补充 + 透明时钟累加的校正值 |
| `Delay_Resp.correctionField` | Delay_Req 路径上透明时钟的驻留时间 + 出口不对称校正值 |

### Delay_Req 的发送时机

标准把相邻 Delay_Req 的发送时刻规定为二选一：**随机分布发送**（平均间隔受控、相邻间隔取自随机分布）或**收到 Sync 后尽快发送**（组播模型下默认不允许）。

硬性要求：

- 发送间隔的**算术平均值**应 ≥ 0.9 × 2^(logMinDelayReqInterval)
- 单次间隔默认在 [0, 2^(logMinDelayReqInterval+1)) 秒内均匀分布，因此单次间隔可以接近 0
- `logMinDelayReqInterval` 不来自 Announce 通告，而取自**最近收到的 Delay_Resp 的 logMessageInterval** 字段

## P2P 延迟测量机制（Pdelay）

### 核心思想

不测量端到端路径，而是**逐链路独立测量**：每条链路**两端的端口各自**测量一次自己到对端的链路延迟，与端口是主是从无关。链路两端各持有一份 `<meanLinkDelay>`，网络重配置后可以立即做路径延迟校正，不必再等一轮端到端测量。

### 流程（每对相邻节点之间）

```
节点 A                         节点 B
  │ Pdelay_Req（t1）            │
  │ ─────────────────────────► │ t2 记录
  │                             │ Pdelay_Resp（t3, 携带 t2）
  │ ◄───────────────────────── │
  │ t4 记录                    │
  │ Pdelay_Resp_Follow_Up（携带 t3）
  │ ◄───────────────────────── │
  │ 计算链路延迟                 │

链路延迟 = [(t4 - t1) - (t3 - t2)] / 2
```

`Pdelay_Resp_Follow_Up` **只在响应端口是 two-step 端口时才发送**，由响应端口自身决定，并通过 `Pdelay_Resp` 头部的 `twoStepFlag` 告知请求者。

### two-step 的两种填法

标准对 t2 / t3 放进报文给了两种可选实现：

- **Option A**：`Pdelay_Resp.requestReceiptTimestamp` 与 `Pdelay_Resp_Follow_Up.responseOriginTimestamp` 都置 0，周转时间 (t3 − t2) 加到 `Pdelay_Resp_Follow_Up.correctionField`
- **Option B**：`Pdelay_Resp` 携带 t2，`Pdelay_Resp_Follow_Up` 携带 t3

[[entities/linuxptp]] 实现的是 **Option B**。IEEE 1588 不规定实现者该选哪一种。

### 完整式（含 correctionField）

```
meanLinkDelay = [(t4 - t1)
                 - (responseOriginTimestamp - requestReceiptTimestamp)
                 - correctedPdelayRespCorrectionField
                 - Pdelay_Resp_Follow_Up.correctionField] / 2
```

其中 `correctedPdelayRespCorrectionField = Pdelay_Resp.correctionField + ingressDelayAsymmetry`（two-step 下 `Pdelay_Resp.correctionField` 本身置 0）。当入口/出口 delayAsymmetry 均为 0、链路上没有透明时钟累加时，后两项消失，退化为教科书写法 `[(t4 - t1) - (t3 - t2)] / 2`。

### TC 补偿机制

每个 P2P TC 设备：

1. 持续测量与上游端口的链路延迟（`peerDelay`）
2. 当转发 Sync 报文时，将 `驻留时间 + 入口链路延迟 + ingressDelayAsymmetry` 累加到 `correctionField`

```
Sync.correctionField（出口）= Sync.correctionField（入口）
                               + residenceTime
                               + meanLinkDelay（入口链路）
                               + ingressDelayAsymmetry
```

注意累加的是**入口链路**的延迟（主时钟→本 TC），不是出口链路。从时钟收到 Sync 后仍要按 `offsetFromMaster = t2 - originTimestamp - meanDelay - correctedSyncCorrectionField` 计算，`correctionField` 只是把驻留时间和入口链路延迟从测量里扣掉。

### 容易被忽略的前提：两端频率必须接近

`[(t2 - t1) + (t4 - t3)] / 2` 里 t1、t4 来自请求者，t2、t3 来自响应者，是**两套时钟**。把往返时间"对半分"隐含假设两套时钟走得一样快。标准明确提醒：当 PTP 端口使用的时间戳时钟**不是**本地 PTP 时钟时（例如**未做频率同步的透明时钟**端口），`<meanLinkDelay>` 会因同步化误差（syntonization error）偏离期望值。

标准为此定义两个频率比值：

| 字段 | 定义 |
|------|------|
| `<neighborRateRatio>` | 链路上游 PTP 实例的本地时钟频率 ÷ 本端本地时钟频率；从测量角度等价于**响应端口时间戳时钟频率 ÷ 请求端口时间戳时钟频率**。P2P 端口必须（shall）在算 `<meanLinkDelay>` 的同时算它 |
| `<cumulativeRateRatio>` | Grandmaster 时钟频率 ÷ 本端本地时钟频率 |

`neighborRateRatio` 的示例估计式（相隔 N 次测量的两组时间戳求增量之比）：

```
neighborRateRatio = [(t3)_N − (t3)_0] / [(t4)_N − (t4)_0]
```

这是 P2P 的软肋：P2P 要求链路上每一台设备（含透明时钟）都参与测量，而透明时钟往往只做时间透传、不做频率同步。E2E 也有同样问题，但只有主、从两端，面窄一些。

### E2E vs P2P 对比

| 特性 | E2E | P2P |
|------|-----|-----|
| 测量范围 | 从主时钟到从时钟的全路径 | 逐链路独立测量 |
| 依赖 TC | E2E TC（可选） | P2P TC（必须） |
| 精度 | 受中间设备排队延迟影响大 | 逐链路补偿，精度更高 |
| 延迟测量报文量 | 2 × 从时钟数（Delay_Req + Delay_Resp） | 4 × 链路数（one-step）或 6 × 链路数（two-step） |
| 负载分布 | 全部 Delay_Req 汇聚到主时钟，负载重 | 每端口各自收发，负载分散 |
| 典型应用 | 简单网络、电信场景 | 高精度工业网络、PROFINET |

100 台设备树状拓扑（99 从时钟 / 99 条链路）：E2E 约 198 个报文，P2P 约 396（one-step）或 594（two-step）。P2P 报文总数是 E2E 的两三倍，但负载分散到全网。

## 硬件时间戳的必要性

软件时间戳受 CPU 调度、中断延迟影响：应用层路径总延迟**几百微秒到 1 毫秒**、抖动大；内核/驱动路径几十微秒到几百微秒、精度微秒级。

硬件时间戳在网卡物理层或 MAC 层打戳，精度达纳秒级。

Linux 通过 `SO_TIMESTAMPING` socket 选项启用硬件时间戳，详见 [[entities/linuxptp]]。

## 相关

- [[synthesis/ptp-ieee1588 × linuxptp]] — PTP 协议文本规定的是协议行为的最少集合，LinuxPTP 揭示了协议必须解决的工程空白：PI 伺服、PHC 桥接、硬件时间戳三级精度分层。
- [[references/ptp-book-overview]] — Lularible 的开源 PTP 技术书，41节从时间本质到 LinuxPTP 源码再到手写 ptp-lite 实现
