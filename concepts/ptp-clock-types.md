---
title: PTP 时钟类型 — OC、BC、TC（附指挥家 GM）
category: concepts
tags: [ptp, ieee-1588, network-protocol]
sources: ["https://github.com/Lularible/ptp-book"]
created: 2026-07-03T09:00:00Z
updated: 2026-12-23T07:39:29Z
summary: "PTP 网络有三种时钟类型：普通时钟 OC（1 端口）、边界时钟 BC（多端口）、透明时钟 TC（不调钟、不参与 BMCA）；Grandmaster 是时间源头，不属于这三种类型"
base_confidence: 0.85
lifecycle: reviewed
lifecycle_changed: 2026-12-23
lifecycle_reason: "refreshed against ptp-book upstream HEAD 4bb6763 (2026-12-13)"
tier: supporting
provenance:
  extracted: 0.90
  inferred: 0.08
  ambiguous: 0.02
relationships:
  - target: "[[concepts/ptp-ieee1588]]"
    type: related_to
  - target: "[[concepts/ptp-bmca]]"
    type: related_to
  - target: "[[concepts/ptp-delay-measurement]]"
    type: related_to
  - target: "[[concepts/ptp-port-state-machine]]"
    type: related_to
  - target: "[[entities/linuxptp]]"
    type: related_to
  - target: "[[synthesis/ptp-ieee1588 × linuxptp]]"
    type: related_to
  - target: "[[references/ptp-book-overview]]"
    type: derived_from
---

# PTP 时钟类型 — OC、BC、TC（附指挥家 GM）

[[concepts/ptp-ieee1588|PTP]] 网络里有**三种时钟类型**：普通时钟（OC）、边界时钟（BC）、透明时钟（TC）。

Grandmaster（GM）不是第四种类型——它是"指挥家"，是整个网络的时间源头；它本身通常就是一个处于 MASTER 状态的普通时钟。

## 三种时钟类型对照表

| 特性 | 普通时钟 OC | 边界时钟 BC | 透明时钟 TC |
|------|------------|------------|------------|
| **PTP 端口数** | 1 个 | ≥ 2 个 | 标准未规定下限（作为中继通常 ≥ 2） |
| **时钟调整** | 是（跟随主时钟） | 是（跟随主时钟） | **否**（自由运行） |
| **参与 BMCA** | 是 | 是 | **否** |
| **报文处理** | 终结 / 发起 | 终结 / 发起 / 再生 | 透传（加时间戳） |
| **状态机** | 有（9 种状态） | 每端口独立状态机 | 无 |
| **典型设备** | 终端设备、基站 | PTP 交换机 | 普通交换机 |
| **成本** | 低 | 中高 | 中 |

比喻：OC 是舞台上的**乐手**，BC 是**分区指挥**，TC 是幕后的**舞台监督**，GM 是总**指挥家**。

## Grandmaster Clock（GM，主参考时钟）— 指挥家

网络中时间的最终来源，连接外部高精度时间源：

- GPS 接收机（PPS 信号 + ToD）
- 铷原子钟 / 铯原子钟
- 氢脉泽（科研场景）

GM 通过 [[concepts/ptp-bmca|BMCA]] 自动选举产生；也可以给候选设备设一个明显更低的 priority1（如 10）来人工指定。

clockClass=6 表示直连 GPS/原子钟，不会降格为从时钟。

## Boundary Clock（BC，边界时钟）— 分区指挥

**定义**：具有多个 PTP 端口的 PTP 实例。端口角色由 BMCA 逐端口决定——上游一侧的端口进 SLAVE，下游一侧的端口进 MASTER，其余进 PASSIVE（剪枝）。

```
上游 GM
   │ Sync（含硬件时间戳）
   ▼
BC 从端口（同步到上游）
BC 主端口（重新生成 Sync，用自己的本地时间戳）
   │
   ▼
下游从时钟
```

**关键特性**：BC 对每个端口独立运行 PTP，消除上游累积的延迟误差。大型网络中，BC 形成时间分发层级树。

**优点**：可以隔离误差累积、可以连接不同网络。

**代价**：需要高精度的本地时钟（成本高）、需要参与 BMCA（复杂）、会成为新的"主时钟"使层级增加。

**典型设备**：支持 PTP 的二层交换机、路由器。

## Transparent Clock（TC，透明时钟）— 舞台监督

**定义**：测量 PTP 事件报文通过该实例的时间，并把该信息提供给接收方。

**三条关键特性**：

1. **不调整自己的时钟**——Local Clock 自由运行
2. **不改变报文的源地址与目的地址**
3. **不参与 BMCA**——不关心谁是主时钟，只忠实记录时间

### 问题背景

普通交换机在转发 Sync 报文时会产生**不确定的队列延迟**（数微秒到数毫秒），导致时间同步误差。

### TC 的解决方案

TC 测量 [[concepts/ptp-message-types|Sync 报文]]在自身内部的驻留时间（ingress 时间戳 → egress 时间戳），将该时间累加到报文的 `correctionField` 字段，补偿掉这段延迟。详见 [[concepts/ptp-delay-measurement]]。

```
从时钟收到 Sync 时：
实际单程延迟 = 网络传输延迟 + 各 TC 的驻留时间总和（已补偿到 correctionField）
```

### TC 的两种类型

| 类型 | 特点 |
|------|------|
| E2E TC | 转发 Delay_Req / Delay_Resp，**只测驻留时间、不测链路延迟**；从时钟负责测整条路径 |
| P2P TC | **应当（should）丢弃** Delay_Req / Delay_Resp；除驻留时间外还测链路延迟，转发 Sync 时把「驻留时间 + 入口链路延迟」一起写入 `correctionField` |

**优势**：不需要高精度本地时钟（成本低）、不参与 BMCA（简单）、不增加层级，适合网络规模大、设备层级多的场景。

**局限**：**不能隔离误差累积**、不能连接不同网络。

**残余误差来源**：时间戳测量误差（通常 < 10ns），以及透明时钟与主时钟的 Timestamping Clock 速率不同带来的残余误差——标准举例提醒，用 100ppm 级时钟时两边速率可差 0.02%，这部分误差可达实测驻留时间的 0.02%。

**选择建议**：

| 场景 | 推荐 |
|------|------|
| 网络规模小、成本低 | 透明时钟 |
| 需要隔离误差累积 | 边界时钟 |
| 需要连接不同网络 | 边界时钟 |
| 已有普通交换机，升级 PTP | 透明时钟 |
| 电信级高精度网络 | 边界时钟 + 透明时钟 |

## Ordinary Clock（OC，普通时钟）— 乐手

只有一个 PTP 端口的终端设备，只做主时钟或从时钟之一：

- **主模式（Master OC）**：提供时间，但不向上同步（通常是 GM 本身）
- **从模式（Slave OC）**：向主时钟同步，不再向下分发

**典型设备**：5G 基站、服务器网卡（需 PTP 硬件时间戳支持）、工业控制器。参见 [[entities/linuxptp]] 中如何配置 OC 从时钟。

## 域与时间尺度

### 域（Domain）

域用来隔离同一物理网络上的多套 PTP，报文头里由 `domainNumber`(1 字节) + `sdoId`(12 位，高 4 位 `majorSdoId` + 低 8 位 `minorSdoId`) 共同标识，**不匹配直接丢弃**。

| sdoId | 归属 |
|-------|------|
| `0x000` | 默认（无特殊 Profile） |
| `0x100` | IEEE 802.1 Profile（如 802.1AS） |
| `0x200` | 公共平均链路延迟服务 |
| `0x300-0xFFC` | QSDO 注册的 Profile（向 IEEE RA 申请） |
| `0xFFD` / `0xFFE` | 实验性 |
| `0xFFF` | IEEE 1588 工作组保留 |

`sdoId` 的 `0x001-0x0FF` 与 `0x101-0x1FF` 两段为向后兼容**不允许使用**。

**domainNumber 允许范围随 sdoId 变化**：sdoId = 0 时二层与三层都只允许 0-127（128-255 保留）；sdoId = `0x100` 时二层允许 0-239，非二层只允许 128-239。

**典型用途**：一网多应用（1μs 生产线与 1ms 装配线同网）、冗余备份网络防止交叉同步。

### 时间尺度（Timescale）

| 时间尺度 | 纪元 | 秒长 | 特点 |
|---------|------|------|------|
| **PTP timescale** | 1970-01-01 00:00:00 TAI | TAI 秒 | PTP = UTC + 闰秒累积，**自 2017 年起 PTP 比 UTC 快 37 秒** |
| **ARB timescale** | 由管理过程设置 | 由主时钟定 | 应用自定义，不溯源到国际标准 |

### clockIdentity 与 portIdentity

**clockIdentity**（8 字节 / 64 位），三种取值方式：

1. 由 EUI-48 MAC 地址派生：中间插入 `FF-FE` 变成 EUI-64
2. 直接使用 EUI-64
3. 其他能保证全局唯一的标识

BMCA 平局时比较 clockIdentity，**小的获胜**。`PATH_TRACE` TLV 记录报文经过的 clockIdentity 列表，收到时发现自己已在列表中即判定环路并丢弃。

**portIdentity** = clockIdentity(8 字节) + portNumber(2 字节)：

- `portNumber` 有效范围 1-65534
- `65535`（`0xFFFF`）表示所有端口（用于管理报文）
- `0` 表示无效 / 未初始化

## 时间分发链路示例

```
GPS/铷钟
   │
   ▼
GM（OC，clockClass=6）
   │ Announce/Sync/Follow_Up
   ▼
BC（汇聚层交换机）—— 隔离上下游延迟误差
   │
   ├── TC（接入层交换机）—— 补偿交换机驻留延迟
   │      │
   │      ▼
   │   Slave OC（5G 基站）
   │
   └── TC（另一台接入层交换机）
          │
          ▼
       Slave OC（服务器）
```

**误差累积方向正好相反**：BC **会隔离**上游误差（它终结并再生报文，自己成为新的主时钟），代价是需要高精度本地时钟；TC **不隔离**误差累积，但它把普通交换机数微秒到数毫秒的不确定排队延迟压缩成可标定的驻留时间，让从时钟能把它从测量里扣掉。

## 相关

- [[synthesis/ptp-ieee1588 × linuxptp]] — PTP 协议文本规定的是协议行为的最少集合，LinuxPTP 揭示了协议必须解决的工程空白：PI 伺服、PHC 桥接、硬件时间戳三级精度分层。
- [[references/ptp-book-overview]] — Lularible 的开源 PTP 技术书，41节从时间本质到 LinuxPTP 源码再到手写 ptp-lite 实现

## 相关页面

- [[synthesis/concepts-ptp-clock-types × entities-white-rabbit]] — synthesis
