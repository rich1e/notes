---
title: Kevin Glynn (UncleWebb)
category: entity
tags: [throttlestop, unclewebb, kevin-glynn, intel, fivr]
relationships:
  - target: "[[references/techpowerup-m16-r1-undervolt-thread]]"
    type: related_to

summary: ThrottleStop 作者 Kevin "UncleWebb" Glynn，活跃于 TechPowerUp 与 NotebookReview 论坛，独立维护 Windows 笔记本 Intel CPU 调参工具 16+ 年（自 2009 起）。是 FIVR / TPL / Speed Shift 调参生态最关键的第一手资料源。
sources:
  - https://www.techpowerup.com/forums/members/unclewebb.html
  - https://www.techpowerup.com/forums/threads/throttlestop-official-thread.255311/
  - https://www.techpowerup.com/forums/threads/how-to-unlock-alienware-m16-r1-undervolt-for-throttlestop.319229/
  - https://www.techpowerup.com/download/techpowerup-throttlestop/
  - https://ultrabookreview.com/31385-the-throttlestop-guide
  - https://throttlestop.en.lo4d.com/windows
created: 2026-08-23
updated: 2026-12-23T10:00:35Z
base_confidence: 0.68
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "2026-12-23 对照 UltrabookReview 指南全文、lo4d 页面与 TechPowerUp m16 R1 线程 Wayback 快照刷新；修正论坛注册年份与帖数、checksum 说法、Notebookcheck 署名等硬错误，删掉 2009 初始发布 / CVE / AV 误报 / OEM 协作等无源断言并移入源未覆盖小节"
provenance:
  extracted: 0.55
  inferred: 0.25
  ambiguous: 0.20
---

# Kevin Glynn (UncleWebb)

## 源可达性（2026-12-23 实测）

| 源 | 结果 |
|---|---|
| `ultrabookreview.com/31385-the-throttlestop-guide` | ✅ 全文（`r.jina.ai`，27.1 KB） |
| `throttlestop.en.lo4d.com/windows` | ✅ 页面全文（10.5 KB） |
| `techpowerup.com/forums/members/unclewebb.html` | ❌ live 被 bot check 拦；Wayback CDX 无快照 |
| `techpowerup.com/forums/threads/throttlestop-official-thread.255311/` | ❌ live 被 bot check 拦；Wayback CDX 无快照 |
| 替代：TechPowerUp 线程 `how-to-unlock-alienware-m16-r1-undervolt-for-throttlestop.319229` | ✅ Wayback `20241105224526` 快照（含 unclewebb 6 条回帖 + 用户名片） |
| 替代：TechPowerUp 下载页 `download/techpowerup-throttlestop/`（UBR 指南指定的分发渠道，本轮已补进 sources） | ✅ Wayback `20261212012116` 快照（26 个版本条目） |

## 身份

- **真名**：Kevin Glynn ^[extracted] —— UltrabookReview 指南原文「ThrottleStop is an original program by Kevin Glynn, a.k.a. "UncleWebb"」；lo4d 页面「developed by Kevin Glynn for Windows」与 `Developer: Kevin Glynn` 字段
- **化名**：UncleWebb
- **TechPowerUp Forums 账号**（Wayback 2024-11-05 快照，帖子日期 2024-02）：
  - 用户头衔：**`ThrottleStop & RealTemp Author`** → 他同时是 **RealTemp** 的作者（本页此前未记录）
  - **Joined: Jun 1, 2008**
  - **Messages: 7,910（1.32/day，2024-11-05 快照值）**
- **活跃场域**：
  - TechPowerUp Forums（m16 R1 线程里 2024-02 有连续回帖，一手判读）
  - NotebookReview 官方线程 —— UltrabookReview 指南结尾称其为「the archive of the NotebookReview (**now defunct**) official thread」
- **角色**：ThrottleStop 的原创作者（UBR 原文 "an original program by"）；「唯一活跃维护者」属推断

## 影响

### 工程层：ThrottleStop 是什么

- 设计目标：counteract 现代计算机上三种主要 CPU throttling —— **Thermal / Power Limit / VRM**（UBR 指南与 lo4d 页面表述一致）
- 演进（UBR 指南）：最初只是「抵消老笔记本的某些 throttling 机制、查温度、改 CPU 时钟速度」，比 Intel XTU 更简单更受限；多年发展后可用于 undervolting、"set-and-forget" 温度/时钟 profile、benchmarking、SST tweaking、温度监控
- 与 Intel XTU 的对比（UBR 指南作者立场）：XTU 的主要优势是 PL 限制与 undervolt 设置可自动保持、不需要程序常驻托盘；但 XTU 有不少 bug（丢设置、从睡眠恢复时频繁硬崩溃），指南作者本人已弃用 XTU 改用 TS
- **切换警告**（UBR 指南加粗）：从 XTU 切到 TS 前必须把 XTU 设置重置为默认、卸载并重启 PC，否则 ThrottleStop 会把 XTU 改过的 CPU 寄存器设置读成默认值
- UBR 指南的免责口径：「There has never been a CPU damaged by this software to my knowledge.」

### 版本与分发（TechPowerUp 下载页，Wayback 2026-12-12 快照）

页面共列出 26 个版本，最新与最旧两端如下：

| 版本 | 日期 | flag |
|---|---|---|
| ThrottleStop 9.7.3 | April 2nd, 2025 | Beta（当前最新条目） |
| ThrottleStop 9.7.2 | January 16th, 2025 | Beta |
| **ThrottleStop 9.7** | **December 26th, 2024** | **Latest Stable** |
| ThrottleStop 9.6 | May 25th, 2023 | — |
| ThrottleStop 9.5 | June 27th, 2022 | — |
| ThrottleStop 9.4 | August 17th, 2021 | — |
| ThrottleStop 9.0 | June 19th, 2020 | — |
| ThrottleStop 8.70 | September 11th, 2018 | — |
| ThrottleStop 8.30 | October 11th, 2016 | — |
| ThrottleStop 6.00 | October 22nd, 2013 | — |
| **ThrottleStop 4.00** | **January 16th, 2012** | 页面列出的最旧版本 |

- 页面 JSON-LD：`datePublished 2016-10-11T16:09:00+00:00`、`dateModified 2025-04-02T15:52:22+00:00`、`aggregateRating 5.0 / 1028`、`offers.price 0.00 USD`
- 每个版本条目都公开 **MD5 / SHA1 / SHA256** 三种 checksum
- 9.7.3 及以后的包体 1.7 MB，OS 标注 `Win 11, 10, 8, 7 (32-bit & 64-bit)`

### lo4d 页面字段（2026-12-23 抓取）

- 「ThrottleStop is a freeware CPU benchmarking app and benchmarker, developed by Kevin Glynn for Windows.」
- 许可：freeware license on Windows，「no restrictions on usage」
- `Version: 9.7 Latest Version 2024`、`Updated: Dec 28, 2024`、`App Size: 1.71 MB`
- `Operating System: Windows 11 10 8 7`、`PC Type: 32-bit, 64-bit · x86_x64`
- `User Rating: 3.9 / 5 ( 83 )`（2026-12-23 页面值）
- 被测文件 `ThrottleStop_9.7.zip`（ZIP Archive, portable；描述「Monitor, change and control CPU throttling」），**公开 SHA256 `d83d3edbd037a926d9319c6f4db62f84657a39d47bd4fae5fa26f692790e800d` / MD5 `35d63ffb0f3fe7ece63c829a65ab3fab`**
- lo4d 列的 15 项功能：Benchmark Tools / Cache Control / Clock Control / Core Parking / FIVR Control / Multi-Core Support / Multiplier Control / Power Limits / Speed Shift / Stress Test / Temperature Monitor / TjMax Control / Turbo Boost / Undervolt-Overclock / Voltage Control

### unclewebb 本人的一手技术表态（m16 R1 线程，Wayback 2024-11-05）

- **Undervolt Protection**：「When ThrottleStop reports that Undervolt Protection is enabled, you cannot use ThrottleStop to undervolt your CPU. Undervolt Protection has to be disabled before you boot up.」并指出视频里的 advanced menu 正是要进的地方；关掉后重启，FIVR 窗口里就不该再出现 Undervolt Protection
- **验证 ThrottleStop 是否工作的技巧**：不做 undervolt，改做一个小幅 **overvolt** —— 把 offset voltage 设为 `+5 mV` 按 Apply，「this should show up in the FIVR monitoring table immediately whether Undervolt Protection is enabled or not」
- **该降哪些电压**：「You have a Nvidia GPU so in most situations, the Intel GPU is not going to be consuming a lot of power. Most people do not bother undervolting this. If you do decide to try and undervolt the Intel GPU, undervolt both the Intel GPU and the iGPU Unslice.」「Most people do not undervolt the System Agent. Some users have reported that undervolting the CPU E Cache does not accomplish too much. **The Core and P Cache are the two most important voltages to adjust.**」
- **散热上限**：「An Alienware that can pull almost 160W is probably about as good as it gets... 160W might be close to the limit of what your heatsink is capable of. I think some of the Lenovo Legion series have a little better cooling but not much. There is only so much heat that something the size of a laptop can dissipate.」
- 提问习惯：会要求对方「Can you post a screenshot of the entire FIVR window (without cropping)?」

### 生态位

- TechPowerUp 是 ThrottleStop 的主要分发渠道（UBR 指南：「The latest current stable version of ThrottleStop can always be found at TechPowerup」）
- 通过论坛线程直接答疑，跨 OEM 平台（Alienware / Asus / Lenovo 等）的情况由他一手判读
- UltrabookReview 指南把「Task Scheduler 开机自启」的分步教程归于 ThrottleStop 作者本人（原文 "written by ... himself"），但正文未给出可核对的署名

## 此前被误归给 unclewebb、实际出自 UltrabookReview 指南作者的内容

UltrabookReview 指南的 Author's Note 明确是第一人称自述：「I wrote the first edition of this ThrottleStop guide for UltrabookReview as part of a short undervolting/tweaking guide several years ago. I previously published a ThrottleStop guide for Notebookcheck back in 2017.」——**该指南不是 unclewebb 写的**，以下几条都应归给指南作者：

- 「CPU core and CPU cache should almost always be set to the same value」/「CPU Core and CPU Cache should generally have the same undervolt」
- 「On some Skylake machines (such as the DelL XPS 15 9560), this feature was never enabled via BIOS/firmware, despite that the chipset supported it」（Speed Shift / EPP）
- 「TPL is mostly useful for enabling Speed Shift on supported notebooks that don't have it enabled in a BIOS update (i.e. the XPS 9550 and 9560)」
- iGPU `-50mV` undervolt「leads to stability issues waking from Standby」——指南作者转述社区说法
- **Notebookcheck 2017 年那篇 ThrottleStop 指南的作者是这位 UltrabookReview 作者**，与 unclewebb 无关

## 风格与社区声誉

- 长期在公开论坛高强度技术作答；m16 R1 线程里 2024-02 一个月内多次回帖，账号头衔直接写 `ThrottleStop & RealTemp Author`
- 回答风格：先给判断（Undervolt Protection 必须关掉），再给可验证的操作（+5 mV overvolt 自检），最后要完整截图
- 工具闭源，但**分发渠道公开 checksum**（TechPowerUp 每个版本给 MD5/SHA1/SHA256，lo4d 给 9.7 的 SHA256/MD5）——「无 checksum 公开比较」的说法不成立

## 局限 / 未解问题

- **职业背景不明**：多源只称其为程序作者，无雇主信息 ^[ambiguous]
- **地理位置不明**：TechPowerUp 个人资料页抓不到（live bot check + Wayback 无快照）^[ambiguous]
- **维护活跃度**：可核实的最新信号是 TechPowerUp 下载页 `dateModified 2025-04-02` 与 9.7.3 Beta（April 2nd, 2025）；lo4d 页面 `Updated: Dec 28, 2024`。2025-04 之后是否有新版本，本次无法确认 ^[ambiguous]
- **源代码状态**：完全闭源，社区无审计 ^[inferred]
- **官方线程 255311 与个人资料页本次都抓不到** —— 该线程里的版本公告 / bug fix 记录无法核实

## 源未覆盖（勿当结论用）

以下断言在本页 4 个 source + 2026-12-23 可达的替代快照中**找不到依据**：

- 「自 2009 年起持续维护 ThrottleStop，至今已 16+ 年（lo4d 列出 "Initial Release" 为 2009 年）」——**lo4d 页面没有 Initial Release 字段**（只有 `Updated: Dec 28, 2024` 与 `Version: 9.7 Latest Version 2024`）；TechPowerUp 下载页列出的最旧版本是 **4.00（2012-01-16）**，页面本身 `datePublished 2016-10-11`。2009 这个年份在四个源里都查不到。
- 「TechPowerUp Forums：账户自 2010 注册，累积数千帖」——快照显示 **Joined Jun 1, 2008**、**Messages 7,910**。
- 「在 m16 R1 / **m15 R7** 等热门 Alienware 型号讨论里亲自提示『CPU Core / Cache 必须同步』『E-Cache 别动』『mV Boost @ 800 MHz』」——m16 R1 线程里他说的是「The Core and P Cache are the two most important voltages to adjust」，没有「必须同步」；「E-Cache 别动」实际是「undervolting the CPU E Cache does not accomplish too much」；「mV Boost @ 800 MHz」在 m16 R1 线程与 UBR 指南里都搜不到；m15 R7 未出现在可达快照里。
- 「Notebookcheck 2017 首发 ThrottleStop 指南的撰稿人之一（原指南由 "Unwinder" = David Lee 出面；unclewebb 提供技术输入但署名关系未独立确认）」——UBR 指南自述该 2017 指南是**指南作者本人**发的；"Unwinder" / David Lee 在四个源里都查不到。
- 「UltrabookReview：作为撰稿人发表过 ThrottleStop 教程」——指南是 UBR 作者写的，unclewebb 不是撰稿人。
- 「与 Dell XPS 15 系列 BIOS 长期适配（9550/9560 默认关闭 Speed Shift EPP，是 unclewebb 报告的）」——该观察出自 UBR 指南作者，不是 unclewebb。
- 「Intel XTU 限制的非官方破冰者：Intel XTU 在很多 OEM 修改过的 SKU 上读不到 MSR 0x150，ThrottleStop 绕开这些限制」——四个源里没有 MSR 0x150 的任何表述。
- 「NotebookReview 长篇支持串：600+ 页历史累积」——无源。
- 「WinRing0 / AV 误报事件：Avast / Norton / Kaspersky 等安全软件曾把 ThrottleStop 配套的 WinRing0.sys 标记为可疑……主流 AV 已加白」——四个源里没有 WinRing0 或 AV 误报的任何内容。
- 「CVE-2025-7771：Kaspersky 报告过 ThrottleStop.sys 的一个漏洞，被 MedusaLocker 勒索软件团伙在巴西的攻击中利用作 Living-off-the-Land 工具」——四个源里没有 CVE / Kaspersky / MedusaLocker 的任何内容；本页 sources 里也没有 kaspersky.co.uk 公告。
- 「与硬件 OEM 关系：直接与 ASUS / Dell / HP 工程组邮件协作，部分 BIOS 解锁路径反过来影响 OEM」——无源。
- 「工具闭源但二进制可重现（无 checksum 公开比较）」——TechPowerUp 与 lo4d 都公开了 checksum。

## 相关 wiki 页面

- [[throttlestop]]
- [[throttlestop-options]]
- [[throttlestop-fivr-undervolting]]
- [[cpu-undervolting]]
- [[throttlestop-alienware-thermals]]
- [[ultrabookreview-throttlestop-guide-2026]]
- [[research-throttlestop-alienware-thermals]]

## Related

- [[references/techpowerup-m16-r1-undervolt-thread|Techpowerup M16 R1 Undervolt Thread]] — shares #throttlestop (references)
