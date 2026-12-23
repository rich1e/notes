---
title: PTP 端口状态机
category: concepts
tags: [ptp, ieee-1588, state-management, protocol-design]
sources: ["https://github.com/Lularible/ptp-book"]
created: 2026-07-03T09:00:00Z
updated: 2026-12-23T07:39:29Z
summary: "PTP 端口有 9 种状态（4 种必备 + 5 种按需），由 BMCA 推荐状态和链路事件驱动转换；announceReceiptTimeout 超时直接升级为 MASTER，从时钟必须经 UNCALIBRATED 中转"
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
  - target: "[[concepts/ptp-bmca]]"
    type: related_to
  - target: "[[concepts/ptp-ieee1588]]"
    type: related_to
  - target: "[[entities/linuxptp]]"
    type: related_to
  - target: "[[synthesis/ptp-ieee1588 × linuxptp]]"
    type: related_to
  - target: "[[references/ptp-book-overview]]"
    type: derived_from
---

# PTP 端口状态机

[[concepts/ptp-ieee1588|PTP]] 每个端口都有独立的状态机，状态由 [[concepts/ptp-bmca|BMCA]] 结果和链路事件驱动转换。

## 9 种端口状态

**9 种状态并非全都必备**：`INITIALIZING` / `MASTER` / `PASSIVE` / `SLAVE` 四种始终存在，另外五种按需存在。

| 状态 | 说明 |
|------|------|
| `INITIALIZING` | 初始化中，配置端口参数，不发送任何 PTP 报文 |
| `FAULTY` | 故障状态，只响应管理报文 |
| `DISABLED` | 被管理接口禁用，**除管理响应外不发送任何 PTP 报文** |
| `LISTENING` | 监听 Announce 报文，等待足够信息运行 BMCA；可发 Pdelay |
| `PRE_MASTER` | 准主状态，即将成为主时钟（qualificationTimeout 过渡期），不发送定时报文 |
| `MASTER` | 主状态，发送 Sync/Follow_Up/Announce 等全部报文 |
| `PASSIVE` | 被动状态，**可发 Pdelay / Signaling / 管理响应**，不发 Sync、不调整本地时钟同步 |
| `UNCALIBRATED` | 已选定主时钟但伺服尚未锁定，可发 Delay_Req |
| `SLAVE` | 从状态，向主时钟同步，发送 Delay_Req |

### 各状态能发送什么报文

| 状态 | 可发送的报文 |
|------|-------------|
| `INITIALIZING` | 不发 |
| `FAULTY` | 只响应管理报文 |
| `DISABLED` | 只响应管理报文 |
| `LISTENING` | Pdelay |
| `PRE_MASTER` | 不发定时报文 |
| `MASTER` | 全部 |
| `PASSIVE` | Pdelay / Signaling / 管理响应 |
| `UNCALIBRATED` | Delay_Req |
| `SLAVE` | Delay_Req |

### PASSIVE 的两个关键点

1. **不发送 Sync、不调整本地时钟做同步**；Sync 照收但**直接丢弃、不参与同步**——标准要求接收 Sync 的端口若不处于 SLAVE / UNCALIBRATED 就 shall 丢弃
2. 收到的 Announce 仍用于 BMCA；它的主要作用是**打破环路**

## 状态转换要点

### 完整状态转换图

```
INITIALIZING
     ├── INITIALIZATION_COMPLETE ──→ LISTENING
     ├── FAULT_DETECTED ───────────→ FAULTY
     └── DESIGNATED_DISABLED ──────→ DISABLED

LISTENING  ← STATE_DECISION_EVENT：BMCA 给出推荐状态
     ├── 推荐 BMC_MASTER（决策 M1/M2/M3）──→ PRE_MASTER
     ├── 推荐 BMC_SLAVE（决策 S1）─────────→ UNCALIBRATED
     ├── 推荐 BMC_PASSIVE（决策 P1/P2）────→ PASSIVE
     └── ANNOUNCE_RECEIPT_TIMEOUT_EXPIRES → MASTER（直接升级，不经 PRE_MASTER）

PRE_MASTER  ← 进入本状态时 announceReceiptTimeout 定时器被停止且不重启
     ├── QUALIFICATION_TIMEOUT_EXPIRES ──→ MASTER
     ├── 推荐 BMC_SLAVE ────────────────→ UNCALIBRATED
     └── 推荐 BMC_PASSIVE ──────────────→ PASSIVE

UNCALIBRATED
     ├── MASTER_CLOCK_SELECTED ─────────→ SLAVE
     ├── ANNOUNCE_RECEIPT_TIMEOUT_EXPIRES → MASTER
     ├── 推荐 BMC_MASTER ───────────────→ PRE_MASTER
     └── 推荐 BMC_PASSIVE ──────────────→ PASSIVE

PASSIVE
     ├── ANNOUNCE_RECEIPT_TIMEOUT_EXPIRES → MASTER
     ├── 推荐 BMC_SLAVE ────────────────→ UNCALIBRATED（校准稳定后才进 SLAVE）
     └── 推荐 BMC_MASTER ───────────────→ PRE_MASTER

SLAVE
     ├── ANNOUNCE_RECEIPT_TIMEOUT_EXPIRES → MASTER（slaveOnly 端口则回到 LISTENING）
     ├── SYNCHRONIZATION_FAULT ────────→ UNCALIBRATED
     ├── 推荐 BMC_SLAVE 且新旧主时钟不同 → UNCALIBRATED
     └── 推荐 BMC_PASSIVE ──────────────→ PASSIVE

MASTER
     ├── 推荐 BMC_SLAVE ────────────────→ UNCALIBRATED
     └── 推荐 BMC_PASSIVE ──────────────→ PASSIVE

── 可从「任意状态」触发的两条边 ──
DESIGNATED_DISABLED ──→ DISABLED
FAULT_DETECTED ───────→ FAULTY
── 两个「死胡同」状态的出口 ──
DISABLED ──DESIGNATED_ENABLED──→ INITIALIZING
FAULTY ───FAULT_CLEARED────────→ INITIALIZING
```

### INITIALIZING 的三条退出

- `INITIALIZATION_COMPLETE` → LISTENING
- `FAULT_DETECTED` → FAULTY
- `DESIGNATED_DISABLED`（管理接口把 `portEnable` 写 FALSE）→ DISABLED

注意第三条**不是"初始化完成"的一条分支**：标准里 DISABLED 可由任意状态经该事件进入。[[entities/linuxptp]] 的 `ptp_fsm()` 在 INITIALIZING 分支只处理 `EV_FAULT_DETECTED` 与 `EV_INIT_COMPLETE`。

### LISTENING：超时直接升级为 MASTER

进入 LISTENING 的常见原因是**因 BMCA 重新决策或角色撤销，从其他状态回退**。

**关键更正**：announceReceiptTimeout 超时后端口**直接进 MASTER，不经过 PRE_MASTER**。PRE_MASTER 只出现在端口主动竞争主时钟的场景——BMCA 推荐为 `EV_RS_MASTER`（标准"推荐状态 = BMC_MASTER"，决策 M1/M2/M3）时，才先走 PRE_MASTER 等 qualificationTimeout 确认。

### PRE_MASTER 与 qualificationTimeout

`qualificationTimeout = N × announceInterval`，N 由决策码决定：

| 决策 | N |
|------|---|
| M1 / M2（本设备就是 Grandmaster） | **0**（超时为 0） |
| M3（本设备不是 GM，但此端口要向下游供时） | **stepsRemoved + 1** |

`PRE_MASTER` 过渡期的意义：避免刚上线的设备立即成为主时钟，让网络有时间收到它的 Announce 报文并更新 BMCA 结果。

### 从时钟必须经 UNCALIBRATED 中转

MASTER / PASSIVE / PRE_MASTER 在 BMCA 改推荐为从时钟时**一律先进入 UNCALIBRATED**，伺服锁定后才到 SLAVE——**不再直接进 SLAVE**。

`UNCALIBRATED` 阶段给应用层一个信号：**"时间还未稳定，不要依赖"**。

`UNCALIBRATED` 的退出：主时钟被选定（`EV_MASTER_CLOCK_SELECTED`）且伺服锁定 → SLAVE。

**完整状态机里 UNCALIBRATED 没有通往 LISTENING 的分支**，标准的状态转移图也没有；[[entities/linuxptp]] 的 `ptp_fsm()` 在 UNCALIBRATED 分支下只可能走到 DISABLED、FAULTY、MASTER、SLAVE、PRE_MASTER、PASSIVE（外加 linuxptp 私有的第十个非标准状态 `GRAND_MASTER`），或原地不动。只有 `defaultDS.slaveOnly = TRUE` 的简化状态机 `ptp_slave_fsm()` 才会在 announce 超时或被推荐为主/被动时把 UNCALIBRATED 退回 LISTENING。

### 主时钟故障切换：约 6 秒

```
SLAVE 端口收到 EV_ANNOUNCE_RECEIPT_TIMEOUT_EXPIRES
  ↓
ptp_fsm：SLAVE 直接进入 MASTER（主时钟丢失，自己接管）
  ↓
开始发送 Announce，成为新的主时钟
  ↓
（若之后网络中出现更优的主时钟，会通过 UNCALIBRATED 重新退回 SLAVE）
```

**切换时间 ≈ announceReceiptTimeout ≈ 6 秒**（默认 announceInterval 2 秒 × announceReceiptTimeout 3）。

标准把 **LISTENING / PASSIVE / UNCALIBRATED / SLAVE 四种状态并列**为"announceReceiptTimeout 超时即升级为 MASTER"。

### 故障与恢复

```
任何状态 → FAULTY（检测到端口故障）
FAULTY → INITIALIZING（故障恢复后重新初始化）
任何状态 → DISABLED（管理接口 portEnable 写 FALSE）
DISABLED → INITIALIZING（portEnable 写 TRUE）
```

### 环路检测与剪枝：剪的是端口，不是链路两端

边界时钟（BC）有多个端口，BMCA 为每个端口独立决策：连接上游最优主时钟的端口 → `SLAVE`；向下游分发时间的端口 → `MASTER`；连接到比自己更优时钟但不是最优路径的端口 → `PASSIVE`。

**常见误解**：以为冗余链路两端都进 PASSIVE。实际不会：

- **剪枝发生在端口上**，一条链路的两端不会同时 PASSIVE
- 稳态是**一端 MASTER（该链路的指定端口）、另一端 PASSIVE**
- 若两端都沉默（都 PASSIVE），announceReceiptTimeout 一到，标准就会让它们升级为 MASTER

以 A 为根、B 与 C 之间有冗余链路为例（假设比较到端口标识时 B 胜出成为该链路的指定端口）：

| 端口 | 状态 | 原因 |
|------|------|------|
| B 连接 C 的端口 | `MASTER` | 仍以 root = A 的名义发 Announce/Sync |
| C 连接 B 的端口 | `PASSIVE` | C 的最佳 Announce（Ebest）来自 A 且不走这个端口；B 在这条链路上发来的 Announce 多了一跳、比 Ebest 差 → 决策码 P1 或 P2 |

如果 A→C 的链路断了，落在 PASSIVE 那侧的 C 端口可以快速**经 UNCALIBRATED** 转到 SLAVE，改从 B 同步。

### 三条设计原则

1. **确定性**：给定当前状态和事件，下一个状态唯一
2. **避免抢占**：PRE_MASTER 过渡期防止"抢先发言"导致频繁主时钟切换
3. **原子性**：BMCA 算出所有端口的推荐状态后，**一次性**更新所有端口状态，不会逐个更新

## LinuxPTP 实现

[[entities/linuxptp]] 中，端口状态机实现在 **`fsm.c`**（不是 `port.c`）：`fsm.c` 共 **337 行**，其中 `ptp_fsm()` **200 行**处理了 9 种状态之间的全部合法转换路径。

`fsm.h` 里定义了 10 个 `PS_*` 枚举值——9 个标准状态外加 **`PS_GRAND_MASTER`**（`fsm.h:34`，源码行尾注释直接写着 non-standard extension），是 linuxptp 私有的第十个状态：

- `PS_MASTER`：端口在某条路径上当主时钟（BMCA 的 **M3** 判定）
- `PS_GRAND_MASTER`：本时钟就是整个时钟域的根（BMCA 的 **M1/M2** 判定）

每个端口的当前状态可以通过 pmc 工具查询：

```bash
pmc -u -b 0 'GET PORT_DATA_SET'
# 输出包含 portState 字段
```

## 相关

- [[synthesis/ptp-ieee1588 × linuxptp]] — PTP 协议文本规定的是协议行为的最少集合，LinuxPTP 揭示了协议必须解决的工程空白：PI 伺服、PHC 桥接、硬件时间戳三级精度分层。
- [[references/ptp-book-overview]] — Lularible 的开源 PTP 技术书，41节从时间本质到 LinuxPTP 源码再到手写 ptp-lite 实现
