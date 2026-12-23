---
title: "DSTwo Plugin 系统（3 文件协议）"
category: concepts
tags:
  - retro-gaming
  - nds
  - flashcard
  - launcher-protocol
summary: "SuperCard DSTWO 烧录卡的 plugin 启动协议：3 个文件（16bit BMP 40x42 + 3 行 INI + .nds/.plg）放 microSD /_dstwoplug/ 目录，由 DSTWO 菜单扫描显示；NDS 文件名必须与 INI 同名。含 wiki 实际收录的 4 大类 plugin 计数与 Credits。"
sources:
  - "https://wiki.gbatemp.net/wiki/DSTwo_Plugin"
created: 2026-08-12T13:15:00Z
updated: 2026-12-23T10:00:35Z
base_confidence: 0.82
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "对照 wiki.gbatemp.net/wiki/DSTwo_Plugin 2026-12-23 抓取版核实重写；删掉无源断言（3 种故障模式 No INI/NOT 16bit/No BMP——wiki 的 Common Plugin Problems 小节当前为空；16bit 硬件根因 RGB565 推演；DSTWO 唯一应用市场 launcher 与价格对比），补入 INI 第 2 行为图标路径、.plg 的 DS2 额外 CPU/Memory 定位、4 大类实际条目计数与 Credits"
provenance:
  extracted: 0.86
  inferred: 0.10
  ambiguous: 0.04
tier: supporting
relationships:
  - target: "[[entities/nds-flashcard]]"
    type: extends
  - target: "[[concepts/dstwo-contact-fix]]"
    type: related_to
  - target: "[[concepts/mame-rom-to-neods-conversion]]"
    type: related_to
  - target: "[[misc/web-wiki-gbatemp-net-wiki-dstwo-plugin]]"
    type: derived_from
---

# DSTTwo Plugin 系统（3 文件协议）

## 概念

**DSTWO Plugin 协议**是 SuperCard DSTWO 烧录卡的「microSD 内嵌 launcher 协议」——烧录卡 firmware 扫描 microSD 上一个固定目录 `/_dstwoplug/`，读里面的「3 个文件」（图标 + 配置 + 程序），在主菜单显示为带图标的 launcher 入口。这与 R4 内核的「扁平 .nds 扫描」（vault [[entities/nds-flashcard]]）或 NeoDS 的「`.neo` 单文件」（vault [[concepts/mame-rom-to-neods-conversion]]）都不同。

来源：[WikiTemp — DSTwo Plugin](https://wiki.gbatemp.net/wiki/DSTwo_Plugin)（2026-12-23 抓取）。该 wiki 页明确自己收录的是**非官方（unofficial）plugin 的一个选集**，完整来源是 GBAtemp 帖 [t229551](https://gbatemp.net/t229551-supercard-dstwo-plug-ins?)；官方 plugin 在 `eng.supercard.sc/manual/dstwo/plugin.htm`。

## 3 文件协议

wiki 原文（Information 小节）：

> A DSTwo 'Plugin' consists of 3 files stored in the '/_dstwoplug/' folder on the DSTwo flashcard
> - A picture (16bit BMP 40x42 pixels in size)
> - A ini file (contains 3 lines of info: 2 are used for 'Display Name' & Icon graphic location/name)
> - A Homebrew *.nds file (or *.plg - a program specially developed to use the extra CPU/Memory of the DS2)

| 文件 | 扩展名 | 格式约束 | 作用 |
|------|--------|---------|------|
| **图标** | `.bmp` | **16bit 色深 BMP，40×42 像素** | DSTWO 菜单显示的 launcher 入口图 |
| **配置** | `.ini` | **3 行文本，其中 2 行实际使用** | 第 1 行 = Display Name；第 2 行 = 图标图形的位置/文件名 |
| **程序** | `.nds` 或 `.plg` | DS homebrew binary | `.nds` = 通用 DS homebrew；`.plg` = 专为利用 **DS2 额外 CPU/Memory** 开发的程序 |

**命名约束（wiki 的原文只给了这一条）**：

> Make sure that the NDS file has the same name as the INI file - if the file is named differently, rename it

即 **NDS 文件名必须与 INI 文件名一致**。wiki 自己的表格里就有两个真实改名案例：

- `iMenu` —— "Copy 'dstwo.nds' into plugin folder and rename to imenu.nds"
- `Virus DS`（3 个图标变体）—— "Rename '08_Virus_Ds_adult (DLDI).nds' to 'Virus_Ds.nds'"

示例布局：

```
/_dstwoplug/
├── NeoDS.bmp          ← 图标（16bit, 40x42）
├── NeoDS.ini          ← 配置（3 行：Display Name + 图标路径等）
└── NeoDS.nds          ← 程序
```

## 安装流程（wiki「How to add a Plugin」原文）

1. 点 wiki 表格里的 'Plugin' 链接下载 plugin 文件
2. 解压，把 **BMP 图标和 INI 文件**复制到 microSD 的 `/_dstwoplug/`
3. 点同一行的 'Program' 链接下载程序文件
4. 解压，把 **NDS 文件**也放进 `/_dstwoplug/`
5. **确保 NDS 文件名与 INI 文件名相同**——不同就改名
6. 部分 homebrew 需要额外文件夹/文件放在特定位置（读随附的 `readme.txt`）

wiki 另注：有些行的 'Program' 链接为空、Notes 写着 "NDS supplied in Plugin" / "NDS file included in plugin download"——即程序已打包在 plugin 压缩包里。

## 图标制作工具链（wiki 列出）

- **Icon Templates**：Slot-1 与 Slot-2 各一套（mediafire 链接）
- **16-bit converting Tool**：filetrip `f11539`（DSTwo Icon Saver 1.0），用来制作兼容的 plugin 图
- **替代图标包**：由 VatoLoco 制作（filetrip `f11558`）
- **完整 plugin 包**：由 alidsl 维护（filetrip `f12844`），wiki 标注 **UPDATE 10/29/13：filetrip 与 supercard 官方论坛上的链接均已失效**

## 已知 plugin 生态（2026-12-23 wiki 快照）

wiki 把 plugin 分 4 类（导航：All / Emulators / Utilities / Multimedia / Games）。按 2026-12-23 抓取统计（同一 plugin 常有多个图标变体，故「行数 > 唯一 plugin 数」）：

| 分类 | 表格行数（含图标变体） | 唯一 plugin 名 |
|------|------------------------|----------------|
| Emulators | 37 | 30 |
| Utilities | 29 | 26 |
| Multimedia & Readers | 41 | 33 |
| Games | 43 | 39 |
| **合计** | **150** | **128** |

详见 [[misc/web-wiki-gbatemp-net-wiki-dstwo-plugin]] 主页蒸馏。表中条目横跨 2006~2013 年的 NDS homebrew 长尾社区，例如：

- `DualSwan`（Wonderswan 模拟器）备注："Can only play ROMs <4Meg, has low FPS rate & not updated by developer since ~Oct 2006. 'Program Link' goes to a modified DLDI version that works"
- `DSCovered`（homebrew launcher）备注："Unable to actually launch anything - needs loader made for it"
- `DSorganize` 备注："When using on a DSi (or DSiXL) make sure the WiFi is turned OFF"
- `WiFi Chat` 备注："Not tested program"
- `NDSGBA` / `NDSSFC` 的 Notes 分别是 "Alternative Plugin Icon for Official SD2 Emulator" / "Alternative Plugin Icon for Official SD2 Super Nintendo Emulator" —— 说明官方 GBA / SNES 模拟器是以 plugin 形式提供的
- `NeoDS - Neo Geo Emulator`：Plugin 链接 mediafire `?bf6b1e49hpaq3lp`，Program 链接 filetrip `f2398-NeoDS-0-2-0`

## 协议对比：DSTWO vs 其他 NDS 烧录卡

| 维度 | R4 内核 | NeoDS | DSTWO Plugin |
|------|---------|-------|--------------|
| 扫描入口 | microSD 根或一层子目录 | 0.2.0 只扫 microSD 根；0.21+ 用 `_NeoDs.ini` | 固定目录 `/_dstwoplug/` |
| 文件类型 | `.nds` 单文件 | `.neo` 单文件（转换后） | `.bmp + .ini + .nds/.plg` 三件套 |
| 命名一致性 | 自由 | 自由 | **NDS 与 INI 必须同名** |
| 图标 | 无（纯文件名列表） | 无 | 16bit BMP 40×42 |
| 菜单显示 | 文本列表 | 文本列表 | 图标列表 |
| 额外资源 | 无 | 无 | 部分 plugin 需额外文件夹/文件 |

> 表中 R4 与 NeoDS 两列来自 vault 其他页面（[[entities/nds-flashcard]] / [[concepts/mame-rom-to-neods-conversion]]），非本 wiki 源。

## .plg vs .nds

wiki 的定义只有一句：`.plg` 是 *"a program specially developed to use the extra CPU/Memory of the DS2"* ——即 `.plg` 是专门利用 DSTWO 内置 DS2 协处理器额外 CPU/内存的程序；`.nds` 是普通 DS homebrew。wiki 未进一步展开 .plg 的技术细节或列举「典型 .plg 应用」清单。

## Credits（wiki 页脚）

- **alidsl** —— 发起原始 GBATemp 帖
- **CannonFoddr** —— 发起这个 Wiki
- **tj_cool** —— Wiki 模板/布局
- **Traitor** —— psd 模板
- **spinal_cord** —— Bmp 转换器（即上文 16-bit converting Tool 的作者）
- **VatoLoco** —— 通用帮助
- **ron975** —— 提供 plugins 备份
- **SuperCard Team**、所有非官方 plugin 贡献者、所有测试者

外部链接另给了一个 plugin 「镜像」站 `scarabaeusscds2.sourceforge.net/plugindb/_dstwoplug/`（注明这些下载**同时包含 NDS 文件**），以及 alidsl 包的替代下载链接（mediafire，标注「可能不如 alidsl 包新」）。

## Open Questions

- **(O1)** DSTWO 菜单的 plugin 扫描是否限制单层目录？子目录是否支持？wiki 未说明。
- **(O2)** 16bit BMP 之外的图标格式（PNG/Icon）是否在固件升级后支持？wiki 未说明。
- **(O3)** supercard 官方域名（`eng.supercard.sc`）当前可访问性？wiki 未标注失效（只标了 filetrip 的 alidsl 包 2013-10-29 失效）。
- **(O4)** wiki 收录的 128 个唯一 plugin 中，2026 年实测能跑的比例？wiki 未做时效标注。
- **(O5)** wiki 的 **Common Plugin Problems 小节当前是空的**（只有一个分隔线），历史版本是否曾有内容、3 种故障提示是否来自旧版页面，本次无法核实。

## 源未覆盖（勿当结论用）

以下断言在本次核实的上游源（wiki.gbatemp.net/wiki/DSTwo_Plugin，2026-12-23 抓取）中找不到依据，已从正文移出：

- **3 种故障模式 `No 'INI'` / `NOT 16bit` / `No 'BMP'` 及其根因/修复** —— wiki 的 `### Common Plugin Problems` 小节**当前为空**（正文里只有一个 `* * *` 分隔线），没有任何故障提示文本。
- **「16bit BMP 约束的硬件根因：DS 的 GBA slot 渲染管线只支持 16bit 色深（RGB565 = 65536 色），无法直接渲染 24bit/32bit BMP」** —— wiki 只给规格（16bit BMP 40×42），未解释硬件原因，也未提 RGB565。
- **「任何命名错位 → plugin 不显示或显示为 3 种已知故障之一」** —— wiki 只说 NDS 要与 INI 同名，未描述「不显示」的具体表现。
- **「DSTWO 是唯一带『应用市场风格 launcher』的 NDS 烧录卡，是它价格高（R4 约 ¥40，DSTWO 高于 R4 数倍）的核心功能溢价来源」** —— wiki 完全未涉及价格或与其他烧录卡的定位对比。
- **「典型 .plg 应用：官方 GBA 模拟器、官方 SNES 模拟器、利用 DSTWO 协处理器的多媒体解码等」** —— wiki 未把具体 plugin 标注为 `.plg`，只把 NDSGBA / NDSSFC 标为「官方 SD2 模拟器的替代图标」。
- **「3 文件 basename 必须完全一致」的绝对表述** —— wiki 原文只要求 NDS 与 INI 同名；BMP 是否必须与 INI 同名，wiki 未明说（INI 第 2 行声明图标位置/文件名，隐含可指向别的文件名）。
- **「100+ 个 plugin 跨 4 类（Emulators 28 / Utilities 20+ / Multimedia 25+ / Games 30+）」** —— 已替换为实测计数（37/29/41/43 行，128 个唯一 plugin）。

## Related

- [[entities/nds-flashcard]] — DSTWO 是 vault 中「最高级烧录卡」的核心事实来源
- [[concepts/dstwo-contact-fix]] — DSTWO 接触不良 4 路径修复（同烧录卡不同问题）
- [[concepts/mame-rom-to-neods-conversion]] — NeoDS 是 DSTWO plugin 列表中的具体一项
- [[misc/web-gbatemp-net-threads-dstwo-not-making-proper-contact-with-my-ds-lite-634036]] — DSTWO 接触不良主贴蒸馏
- [[misc/web-wiki-gbatemp-net-wiki-dstwo-plugin]] — 本概念的事实来源（wiki 主页蒸馏）
- [[synthesis/concepts-dstwo-plugin-system × concepts-mame-rom-to-neods-conversion]] — synthesis：DSTWO plugin 路径 vs 通用 .neo 路径，在 DS 上玩 NeoGeo 的两条方案对比
