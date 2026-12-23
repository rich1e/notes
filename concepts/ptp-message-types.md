---
title: PTP 报文类型
category: concepts
tags: [ptp, ieee-1588, network-protocol, message-format]
sources: ["https://github.com/Lularible/ptp-book"]
created: 2026-07-03T09:00:00Z
updated: 2026-12-23T07:39:29Z
summary: "PTP 定义 10 种报文，按 messageType 最高位分成事件报文（0x0-0x7，需时间戳）和通用报文（0x8-0xF）；所有报文共享 34 字节公共头部"
base_confidence: 0.85
lifecycle: reviewed
lifecycle_changed: 2026-12-23
lifecycle_reason: "refreshed against ptp-book upstream HEAD 4bb6763 (2026-12-13)"
tier: supporting
provenance:
  extracted: 0.88
  inferred: 0.10
  ambiguous: 0.02
relationships:
  - target: "[[concepts/ptp-ieee1588]]"
    type: related_to
  - target: "[[concepts/ptp-delay-measurement]]"
    type: related_to
  - target: "[[concepts/ptp-tlv-extension]]"
    type: related_to
  - target: "[[synthesis/ptp-ieee1588 × linuxptp]]"
    type: related_to
  - target: "[[references/ptp-book-overview]]"
    type: derived_from
---

# PTP 报文类型

[[concepts/ptp-ieee1588|PTP]] 定义了 10 种报文，分为两类：**事件报文**（Event Messages）和**通用报文**（General Messages）。

## 两类报文的本质区别

- **事件报文**：在发送和接收时需要**硬件时间戳**，精度直接影响同步精度
- **通用报文**：携带信息，不需要精确时间戳，软件处理即可

**为什么正好以 0x8 为界**：`messageType` 只占 4 位，标准规定其最高位把取值空间对半分——最高位是 0 的（`0x0`–`0x7`）归事件报文，是 1 的（`0x8`–`0xF`）归通用报文；其中 **`0x4`–`0x7` 与 `0xE`–`0xF` 是保留值**。这个分类不只决定要不要打时间戳，还决定 `messageTypeSpecific` 字段能不能用。

## 事件报文（4种）

| 报文 | messageType | 方向 | 用途 |
|------|-------------|------|------|
| `Sync` | `0x0` | 主→从 | 携带主时钟的 originTimestamp，触发从时钟记录接收时间戳 t2 |
| `Delay_Req` | `0x1` | 从→主（E2E） | 从时钟发起，用于测量从→主方向的延迟 |
| `Pdelay_Req` | `0x2` | 任意→邻居（P2P） | 点对点延迟测量，发起方记录发送时间戳 t1 |
| `Pdelay_Resp` | `0x3` | 邻居→发起方（P2P） | 携带接收时间戳 t2，响应方记录发送时间戳 t3 |

## 通用报文（6种）

| 报文 | messageType | 方向 | 用途 |
|------|-------------|------|------|
| `Follow_Up` | `0x8` | 主→从 | 两步模式下，携带 Sync 的精确发送时间戳（`preciseOriginTimestamp`） |
| `Delay_Resp` | `0x9` | 主→从（E2E） | 携带主时钟收到 Delay_Req 的时间戳 t4 |
| `Pdelay_Resp_Follow_Up` | `0xA` | 邻居→发起方（P2P） | 两步模式下，携带 Pdelay_Resp 的精确发送时间戳 t3 |
| `Announce` | `0xB` | 主→所有 | 广播时钟质量属性（clockClass/clockAccuracy 等），供 [[concepts/ptp-bmca|BMCA]] 使用 |
| `Signaling` | `0xC` | 任意 | 协商单播传输参数，携带 TLV |
| `Management` | `0xD` | 管理→设备（双向）| 查询/设置 PTP 设备的数据集，携带[[concepts/ptp-tlv-extension|TLV]] |

## 报文头公共字段

所有 PTP 报文共享 **34 字节**的公共头部（Offset 0–33，0 基字节序号）：

| 字段 | 字节数 | Offset | 含义 |
|------|-------|--------|------|
| `majorSdoId` + `messageType` | 1 | 0 | 高 4 位：sdoId 高位；低 4 位：报文类型 |
| `minorVersionPTP` + `versionPTP` | 1 | 1 | 高 4 位：次版本号；低 4 位：主版本号 |
| `messageLength` | 2 | 2 | 整个报文的字节数 |
| `domainNumber` | 1 | 4 | 域编号 |
| `minorSdoId` | 1 | 5 | sdoId 低位 |
| `flagField` | 2 | 6 | 标志位 |
| `correctionField` | 8 | 8 | 校正值 |
| `messageTypeSpecific` | 4 | 16 | **通用报文 = 保留**；**事件报文可用于内部实现**，上线时必须全 0 |
| `sourcePortIdentity` | 10 | 20 | `clockIdentity`(8) + `portNumber`(2) |
| `sequenceId` | 2 | 30 | 序列号 |
| `controlField` | 1 | 32 | 控制字段（已过时） |
| `logMessageInterval` | 1 | 33 | 消息间隔（log₂ 秒） |

**域标识** = `domainNumber`(1 字节) + `majorSdoId`(高 4 位) + `minorSdoId`(1 字节)，见 [[concepts/ptp-clock-types]] 的域与时间尺度一节。

### flagField：绝大多数位只适用于特定报文

| 字节 | 位 | 名称 | 适用报文 | 含义 |
|------|----|------|---------|------|
| 0 | 0 | `alternateMasterFlag` | 仅 Announce、Sync、Follow_Up、Delay_Resp | 发送端口在 MASTER 状态时为 FALSE |
| 0 | 1 | `twoStepFlag` | 仅 Sync、Pdelay_Resp | 有关联 Follow_Up / Pdelay_Resp_Follow_Up 时为 TRUE |
| 0 | 2 | `unicastFlag` | ALL（十种报文都用） | 传输地址是单播则 TRUE，组播则 FALSE |
| 0 | 5-6 | `profileSpecific1/2` | ALL | 由适用的 PTP Profile 定义，否则 FALSE |
| 1 | 0 | `leap61` | 仅 Announce | 当天最后一分钟为 61 秒 |
| 1 | 1 | `leap59` | 仅 Announce | 当天最后一分钟为 59 秒 |
| 1 | 2 | `currentUtcOffsetValid` | 仅 Announce | UTC 偏移有效 |
| 1 | 3 | `ptpTimescale` | 仅 Announce | TRUE 表示 PTP 时间尺度 |
| 1 | 4 | `timeTraceable` | 仅 Announce | 时间可溯源 |
| 1 | 5 | `frequencyTraceable` | 仅 Announce | 频率可溯源 |
| 1 | 6 | `synchronizationUncertain`（**可选标志**） | 仅 Announce | 若实现了该选项，其值为 `currentDS.synchronizationUncertain` |

未分配的 `flagField` 位一律保留。在不适用的报文里读到这些位是没有意义的。

### correctionField 的单位

8 字节**有符号**整数，单位是 `2⁻¹⁶` 纳秒（1/65536 纳秒 ≈ 0.01526 皮秒）。

```
seconds     = correctionField / (65536 × 10⁹)
nanoseconds = correctionField / 65536
```

例：`correctionField = 163840`（`0x28000`）→ 163840 / 65536 = **2.5 纳秒**。

用途：携带小数纳秒部分、透明时钟累加驻留时间、路径不对称校正值。

## 报文长度汇总

| 报文 | 基础长度 | 备注 |
|------|---------|------|
| `Sync` / `Follow_Up` / `Delay_Req` | 44 | 公共头部 34 + 一个 Timestamp 10，可加 TLV |
| `Delay_Resp` | 54 | 多一个 10 字节 `requestingPortIdentity` |
| `Pdelay_Req` | 54 | 含 10 字节保留字段 |
| `Pdelay_Resp` / `Pdelay_Resp_Follow_Up` | 54 | 含 `requestingPortIdentity` |
| `Announce` | 64 | 公共头部 34 + body 30，含 1 字节保留 |
| `Signaling` | 44+ | 头部 + `targetPortIdentity`，其后必接 TLV 序列 |
| `Management` | 48+ | 头部 + `targetPortIdentity` + `startingBoundaryHops` + `boundaryHops` + `actionField` + 保留，其后必接一个管理 TLV |

**`Pdelay_Req` 为什么要空 10 字节**：标准给的理由是让 `Pdelay_Req` 与 `Pdelay_Resp` 严格等长——「长度不等的报文在网络和网桥里会有不同的传输时延，从而引入不对称误差」。

**`Management` 的 `actionField`**：0 = GET、1 = SET、2 = RESPONSE、3 = COMMAND、4 = ACKNOWLEDGE，5–F 为保留值。

**报文关联**：通过 `sequenceId` 关联相关报文（Sync ↔ Follow_Up、Delay_Req ↔ Delay_Resp），通过 `sourcePortIdentity` 标识发送者。

## 传输方式

PTP 支持多种传输层：

| 传输方式 | 特点 |
|---------|------|
| UDP/IPv4（L3）| 最常见，目标 IP 224.0.1.129（多播）或单播 |
| UDP/IPv6（L3）| IPv6 网络 |
| IEEE 802.3（L2）| 直接以太帧，目标 MAC 01:1B:19:00:00:00，延迟最低 |

**IPv4 组播地址分两个**：

| 地址 | 用途 | 范围 |
|------|------|------|
| `224.0.1.129` | PTP 主组播地址，用于 E2E 延迟测量 | `224.0.1.0-224.0.1.255` 可跨子网转发的控制块 |
| `224.0.0.107` | PTP peer 组播地址，用于 P2P 延迟测量 | `224.0.0.0-224.0.0.255` 本地网络控制块，不转发 |

P2P 只测相邻节点，不需要跨子网；E2E 可能跨多个节点，所以要可转发。

[[entities/linuxptp]] 通过 `network_transport` 选择传输类型，合法值只有 `L2` / `UDPv4` / `UDPv6` 三种；仓库样例配置用 `UDPv4`，组播地址即上面两个（`ptp_dst_ipv4` / `p2p_dst_ipv4`），L2 需显式指定。

## 相关

- [[synthesis/ptp-ieee1588 × linuxptp]] — PTP 协议文本规定的是协议行为的最少集合，LinuxPTP 揭示了协议必须解决的工程空白：PI 伺服、PHC 桥接、硬件时间戳三级精度分层。
- [[references/ptp-book-overview]] — Lularible 的开源 PTP 技术书，41节从时间本质到 LinuxPTP 源码再到手写 ptp-lite 实现
