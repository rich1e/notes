---
title: PTP BMCA — 最佳主时钟选举算法
category: concepts
tags: [ptp, ieee-1588, distributed-systems, algorithm]
sources: ["https://github.com/Lularible/ptp-book"]
created: 2026-07-03T09:00:00Z
updated: 2026-12-23T07:39:29Z
summary: "BMCA 是 PTP 的分布式主时钟选举算法：按 priority1/clockClass/clockAccuracy/offsetScaledLogVariance/priority2/stepsRemoved/clockIdentity 排序，再用 M1/M2/M3/S1/P1/P2 决策码决定每个端口状态"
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
  - target: "[[concepts/ptp-port-state-machine]]"
    type: related_to
  - target: "[[entities/linuxptp]]"
    type: related_to
  - target: "[[concepts/ptp-message-types]]"
    type: related_to
  - target: "[[synthesis/ptp-ieee1588 × linuxptp]]"
    type: related_to
  - target: "[[references/ptp-book-overview]]"
    type: derived_from
---

# PTP BMCA — 最佳主时钟选举算法

BMCA（Best Master Clock Algorithm）是 [[concepts/ptp-ieee1588|PTP]] 协议中用于自动选举 Grandmaster 的分布式算法。每个设备独立运行，不需要中央控制器，相同输入必然产生相同输出（确定性）。

## 选举流程

所有设备定期广播 **[[concepts/ptp-message-types|Announce 报文]]**，携带自己的"时钟简历"。每个设备收集所有 Announce 报文后，独立运行 BMCA，得出相同的结论：谁是最好的时钟。

```
设备 A 发送 Announce（priority1=10, clockClass=6）
设备 B 发送 Announce（priority1=128, clockClass=248）
设备 C 发送 Announce（priority1=128, clockClass=248）

每台设备独立比较：A 最优 → A 成为 Grandmaster
```

## 比较属性（优先级由高到低）

### 1. priority1（第一优先级）

- 类型：UInteger8（0-255），**越小越优先**
- 管理员手动设置，用于强制指定主时钟

**推荐配置**：

| 角色 | 建议值 |
|------|--------|
| 核心主时钟（高精度 GPS+铷钟） | 10-50 |
| 一级备份 | 51-100 |
| 二级备份 | 101-150 |
| 普通设备（默认） | 128 |
| 仅从时钟 | 200-255 |

### 2. clockClass（时钟等级）

越小越优先，标识时钟的精度和状态：

| 值 | 含义 |
|----|------|
| **6** | 直连 GPS/原子钟，PTP 时间尺度，永不成为从时钟 |
| **7** | 原 class 6，失去 GPS 但原子钟保持，仍高精度 |
| **13** | 应用特定时间源，ARB 时间尺度 |
| **14** | 原 class 13，失去外部信号，本地保持 |
| **52** | 降级替代 A（class 7 降级）：holdover 超出 Profile 规定；按默认 BMCA 不会成为从时钟，只是让位给 class 6/7 |
| **58** | 降级替代 A（class 14 降级）：同上，不会成为从时钟 |
| **187** | 降级替代 B（class 7 降级，可从）：失去同步，可以成为从时钟 |
| **193** | 降级替代 B（class 14 降级，可从）：失去同步，可以成为从时钟 |
| **248** | 默认值（大多数普通设备） |
| **255** | 仅从时钟，永远不成为主时钟 |

**关键规则**：clockClass < 128 的设备不应成为从时钟；clockClass ≥ 128 的设备可以做从时钟。

### 3. clockAccuracy（时钟精度）

越小越精确：

| 值（十六进制） | 精度 | 典型设备 |
|--------------|------|---------|
| 0x17 | ≤ 1ps | 光钟、实验室设备 |
| 0x1B | ≤ 100ps | 高端科学仪器 |
| 0x1E | ≤ 2.5ns | [[entities/white-rabbit|White Rabbit]] |
| 0x20 | ≤ 25ns | 电信级主时钟（GPS+铷钟） |
| 0x21 | ≤ 100ns | 带 GNSS 的基站设备 |
| 0x22 | ≤ 250ns | 工业级主时钟 |
| 0x23 | ≤ 1μs | 普通 GPS 时钟 |
| 0x24 | ≤ 2.5μs | 恒温晶振（OCXO） |
| 0x25 | ≤ 10μs | 普通晶振（XO） |
| 0x26 | ≤ 25μs | 标准晶振 |
| 0x27 | ≤ 100μs | 低端晶振 |
| 0x28 | ≤ 250μs | 未补偿晶振 |
| 0x29 | ≤ 1ms | 内部振荡器 |
| 0x2A–0x2F | ≤ 2.5ms / 10ms / 25ms / 100ms / 250ms / 1s | 内部振荡器（0x2D–0x2F 为长期自由运行） |
| 0x30 | ≤ 10s | 人工对时、无自动同步 |
| 0x31 | > 10s | 时间基准已不可信 |
| 0xFE | 未知 | 无法确定精度 |
| 0xFF | 保留 | 无 |

### 4. offsetScaledLogVariance（稳定性）

基于 Allan 方差，越小越稳定。反映时钟频率的长期稳定性。

标准真正缩放的不是 Allan 方差 σy² 本身，而是 PTP 方差 σ²PTP(τ) = (τ²/3) × σy²(τ)；默认 Profile 规定 τ = 1.0 秒。编码步骤：取以 2 为底的对数 → 乘 256 → 加 0x8000 转无符号整数。

### 5. priority2（第二优先级）

类型 UInteger8（0-255），越小越优先。priority1/clockClass/clockAccuracy/offsetScaledLogVariance 四项全相同时用它决胜。默认值 128。

### 6. clockIdentity（唯一标识）

8 字节（64 位）标识符，三种取值方式：

- 由 EUI-48 MAC 地址派生：中间插入 `FF-FE` 变成 EUI-64
- 直接使用 EUI-64
- 其他能保证全局唯一的标识

BMCA 平局时比较 clockIdentity，**值小的获胜**（最终决胜项）。

### 7. stepsRemoved（穿越的通信路径条数）

- 类型 UInteger16，值越小离 Grandmaster 越近
- Grandmaster 自己为 0，直连 Grandmaster 的从时钟为 1，每经一个边界时钟再生 Announce 再 +1
- **只在两个候选的 grandmasterIdentity 相同时才比较**；不相同则跳过这一项

**防环门限**：BMCA 给 stepsRemoved 设了上限，默认 255；也可用 `defaultDS.maxStepsRemoved` 调低，实际门限取 min(255, maxStepsRemoved)。收到 Announce 时若 stepsRemoved 不低于门限，该报文不纳入 BMCA 比较。

## 比较顺序（数据集比较算法）

```
priority1 → clockClass → clockAccuracy → offsetScaledLogVariance → priority2
          → stepsRemoved（仅 grandmasterIdentity 相同时）→ clockIdentity
```

先胜出者获胜，某一项分出胜负后后续项不再比较。

## 候选者合格门限（foreignMasterList）

端口收到 Announce 后要过一道"合格"检查才纳入比较：

- 报文有效（不是自己发的、stepsRemoved 低于防环门限）
- 在最近 **4 个 announceInterval** 的时间窗内，收到同一主时钟至少 **2 条 sequenceId 不同的 Announce**（`FOREIGN_MASTER_TIME_WINDOW = 4`、`FOREIGN_MASTER_THRESHOLD = 2`）

这条"至少 2 条"只约束**外部主时钟（foreign master）**；发送方是当前父时钟（Parent PTP Instance）时不受此限，所以稳态下收到一条更好的 Announce 就能立刻重选。

## 状态决策码

标准定义 6 种状态决策码：

| 代码 | 含义 | 说明 |
|------|------|------|
| **M1** | 成为 MASTER | 本设备是 Grandmaster，clockClass 1-127 |
| **M2** | 成为 MASTER | 本设备是 Grandmaster，clockClass ≥ 128 |
| **M3** | 成为 MASTER | 本设备不是 Grandmaster，但此端口需向下游提供时间 |
| **S1** | 成为 SLAVE | 从最佳主时钟同步 |
| **P1** | 成为 PASSIVE | clockClass 1-127 上的被动端口（剪枝） |
| **P2** | 成为 PASSIVE | clockClass ≥ 128 上的被动端口（剪枝） |

## 故障案例：12 个主时钟的混战

2019 年某电信运营商 5G 网络，12 个核心交换机都接了 GPS，priority1、clockClass 等属性全是默认值。^[extracted]

**现象**：运行一段时间后某些基站时间突然跳变，同步精度从亚微秒级跌到毫秒级，且跳变随机无规律。

**根因**：三个因素叠加，BMCA 本身没问题。

1. **没有人工 priority1 层级**：12 台设备同等竞争
2. **GPS 信号间歇丢失**：天线装在楼顶，雷雨季节信号时断时续，clockClass 在 6 ↔ 7 之间来回跳
3. **announceReceiptTimeout 设为 2**：连续 2 个 Announce 周期收不到报文就重新选举，正常丢包也会触发切换

结果是一台设备 GPS 短暂丢失降到 class 7，BMCA 立刻切到另一台 class 6；那台也丢了，又切回来。12 台轮流坐庄，下游基站时间跟着反复跳变。

**修复**：为核心主时钟设低 priority1（如 10-50），备份设 51-100，其余保持 128；并按网络可靠性重设 announceReceiptTimeout（可靠有线 2-3，一般 3-5，无线 5-10）。

## Announce 报文超时

如果设备在 `announceReceiptTimeout × announceInterval` 时间内收不到 Announce 报文，认为主时钟失效，重新触发 BMCA——这是 PTP 的自愈机制。

**默认值**：announceInterval = 2 秒（logAnnounceInterval = 1）、announceReceiptTimeout = 3，超时时间 3 × 2 = 6 秒。主时钟故障后最多 6 秒网络完成切换。

**收敛时间的两种情况**：

- **稳态重选**：当前父时钟不受"至少两条"门限约束，收到一条更好的 Announce 就能立刻重选
- **冷启动 / 新主时钟冒头**：此前沉默的实例要先"合格"，往往要等上好几个 announceInterval；中间丢包还得再等一轮

## LinuxPTP 实现

[[entities/linuxptp]] 中 BMCA 的比较与状态决策在 `bmc.c`，**共 175 行、4 个函数**（编排则在 `clock.c` / `port.c`）：

| 函数 | 行号 | 作用 |
|------|------|------|
| `portid_cmp()` | `bmc.c:24-33` | 比较 PortIdentity（先 clockIdentity，再 portNumber），static |
| `dscmp2()` | `bmc.c:35-81` | 第二阶段拓扑比较（两个数据集 clockIdentity 相同时） |
| `dscmp()` | `bmc.c:83-127` | 主比较函数，按 IEEE 1588 规则比较数据集 |
| `bmc_state_decision()` | `bmc.c:129-175` | 按 BMCA 结果决定端口状态，第 3 个参数是 `c->dscmp`（`dscmp` 或 `telecom_dscmp`） |

## 相关

- [[synthesis/ptp-ieee1588 × linuxptp]] — PTP 协议文本规定的是协议行为的最少集合，LinuxPTP 揭示了协议必须解决的工程空白：PI 伺服、PHC 桥接、硬件时间戳三级精度分层。
- [[references/ptp-book-overview]] — Lularible 的开源 PTP 技术书，41节从时间本质到 LinuxPTP 源码再到手写 ptp-lite 实现
