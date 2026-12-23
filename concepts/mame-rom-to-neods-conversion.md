---
title: MAME ROM → NeoDS 转换
category: concepts
tags:
  - retro-gaming
  - nds
  - rom-conversion
sources:
  - "https://gbatemp.net/threads/neods-a-guide-to-using-one-of-the-greatest-ds-emulators.291225/"
  - "https://gbatemp.net/threads/neods-names-compatibility-list.102177/"
created: 2026-08-12T03:55:00Z
updated: 2026-12-23T10:00:35Z
summary: "NeoDS 模拟器把 MAME 街机 ROM 集转换为 NDS 可读的 .neo 单文件格式：转换流程（GUI / CLI 两条路径、neodsconvert -bios8）、BIOS 嵌入机制（每个 .neo 自带 BIOS）、uni-bios 菜单键位 remap（A+B+X vs 桌面 MAME 的 A+B+C）、Mame .118 命名兼容性清单与 64 ROM 菜单上限、部署目录争议（0.2.0 仅根目录 vs 0.21+ 的 _NeoDs.ini）与 Fork 链（0.2.0 主线 → 0.21.b 社区现行版）"
base_confidence: 0.85
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "对照 GBAtemp 291225 主帖+回复、102177 兼容性清单帖（全部页）核实重写；删掉无源断言（MAME 0.106~0.120 区间、Smoker1 是清单作者、2016 年后才有的清单、microSD 仅根目录的绝对化说法），补入 neodsconvert -bios8 CLI、64 ROM 上限、文件名点号陷阱、Another World 清单的 bios 编号体系"
provenance:
  extracted: 0.85
  inferred: 0.11
  ambiguous: 0.04
tier: supporting
relationships:
  - target: "[[entities/neogeo-mame]]"
    type: extends
  - target: "[[entities/nds-flashcard]]"
    type: related_to
  - target: "[[misc/web-gbatemp-net-threads-neods-a-guide-to-using-one-of-the-greatest-ds-emulators-291225]]"
    type: derived_from
  - target: "[[skills/neods-bios-menu-access]]"
    type: related_to
  - target: "[[misc/web-gbatemp-net-threads-help-wanted-how-to-access-the-bios-menu-of-neods-neogeo-for-ds-612585]]"
    type: derived_from
  - target: "[[concepts/dstwo-plugin-system]]"
    type: related_to
---

# MAME ROM → NeoDS 转换

## 概念

NeoDS 是 NeoGeo AES/MVS 模拟器（DS / DS Lite / DSi homebrew），**不直接吃 MAME ROM**——MAME 街机 ROM 集必须先打包成 NDS 端易于单次读取的 `.neo` 单文件格式。这是 NDS 存储/带宽限制下的工程取舍，与桌面 MAME 直接跑 zip 完全不同。

GBAtemp 主帖（[291225](https://gbatemp.net/threads/neods-a-guide-to-using-one-of-the-greatest-ds-emulators.291225/)，作者 Nathan Drake，2011-05-03 发帖、2011-05-26 更新，截至 2026-12-23 抓取为 135,473 次浏览 / 57 条回复）的原话：

> NeoDS uses the MAME ROM set. Any game that works with MAME will work with NeoDS after conversion.

但「转换后能跑」≠「任意 MAME 版本都能转」——实际受命名兼容性约束，见下文「兼容性陷阱」。

## 转换原理

### 输入：MAME ROM 集

桌面 MAME 用三种格式打包 NeoGeo 游戏（vault [[entities/neogeo-mame]] 已记录）：merged / split / non-merged。NeoDS 侧的关键事实：

- **必须自带 `neogeo.zip`**（NeoGeo BIOS 文件集）。主帖明确 "Without this file, you can not begin the converting process"，且作者因版规不能给链接。
- **ROM 保持 zip 压缩态**参与转换（主帖 Step 2："Leave the ROM file in a zipped format"）。
- **split 集的父子依赖会被转换器检查**。102177 帖 #24（BasedKiliK，2012-05-12）解释报错 `Failed to open parent: (file name)` 的含义：该游戏还依赖另一个相似游戏的文件，例如 `mslug3.zip` 与 `mslug3b6.zip` 必须同时存在，b6 才能跑。#25（Another World，2012-05-13）补充 split 集结构：父 zip 含所有共享文件，子 zip 只含子集独有文件；多数人用 split。
- **文件缺失报错**：`Opening ***** file: 270-p1.bin / Missing file`（102177 #21，2012-05-11）→ 换一个不缺的 zip。612585 帖 #24（Nikokaro，2023-11-24）给的是另一条路：如果 zip 里的文件名与工具要求不符，直接改扩展名对齐后重跑转换器。

### 输出：.neo 单文件

主帖 Step 3 的可复现描述：双击 `NeoDsConvert`（**不要误点 `.sln` 解决方案文件**），命令行窗口滚过一堆小进程后产出 **2 个 `.neo` 文件**——一个与原 ROM zip 同名的正式游戏，另一个是转换副产物。

副产物的用途主帖作者自己也没搞清：

> At this present time, I can't find a use for the side file. The Metal Slug game used for testing worked well with and without the file being present on the MicroSD card.

### 两条转换路径

主帖说明有两种方式，命令行方式写在下载包自带 readme 里，作者不在帖中展开。命令行路径的实际用法由社区补齐：

```bash
# 612585 帖 #47（Indy13，2023-12-10）与 102177 帖 #21 均给出同一形态
neodsconvert -bios8 fatfury3
```

`-bios8` 即「用 Universe BIOS 转换」（bios 编号体系见下文兼容性清单）。GameBrew 的安装说明则描述了 GUI/批量语义：把要转的 ROM 与 BIOS 一起放进同一目录，把 `NeoDsConvert.exe` 拷进该目录，运行后**该目录内所有 NeoGeo ROM 都会被转换**成 `*.neo`。

## 必依赖：`neogeo.zip` BIOS 与 BIOS 嵌入机制

转换必须自带 `neogeo.zip`（BIOS 著作权属 SNK，仓库规则禁止链接）。但 NeoDS 与桌面 MAME 在 BIOS 处理上**根本不同**：

| 维度 | 桌面 MAME | NeoDS |
|------|-----------|-------|
| BIOS 文件位置 | `neogeo.zip` 独立放 ROM 目录 | **嵌入到每个 .neo 游戏文件**里 |
| 切换 BIOS 版本 | 替换 `neogeo.zip` 即可 | **重新转换所有 ROM** |
| 用户手动配置 | MAME config（`bios unibios40`） | 无（每个游戏自带） |

612585 帖 #11（Nikokaro，2022-11-10）的原话：

> NG BIOS has to be inserted into the neo geo game you are interested in at the time of conversion, and the tool to do this only works on Windows. There's no other way, sorry.

同帖 #13 进一步强调「BIOS 不单独使用，必须插进每一个游戏里，连用 cheat 也要」——他判断提问者那张能跑 Waku Waku 7 的卡，正是因为 `.neo` 里已经带了 BIOS。

**独立佐证**：102177 帖 #36（AI-BOT-T1000-and-1，2017-01-12）拿到一批别人转好的 153 个 `.neo`，发现「转换时用的是旧 BIOS，导致无法进 dip switch 设置，Metal Slug 没有血」——于是自己拿 uni-bios 写批处理把每个游戏重转一遍。这从反面证实 BIOS 是在转换时固化进 `.neo` 的。

### 手工注入 uni-bios 的完整配方（612585 帖 #47，Indy13）

遇到「别人转好的 .neo 画面异常」（他点名 Fatal Fury 3）时，重转步骤：

1. 准备三样东西：目标游戏的 MAME 版 ROM、一个 MAME 兼容的 `neogeo.zip`、以及 `uni-bios.rom`
2. 转换前把 `uni-bios.rom` **各放一份进游戏 zip 和 `neogeo.zip`**
3. 把游戏与 BIOS 里的 `sfix.sfix` 改名成 `sfix.sfx`（去掉扩展名里的 `i`）
4. 全部放进 `NeoDS/NeoDSConvert` 目录，命令行进该目录执行 `neodsconvert -bios8 <游戏名>`（可写成 `.bat` 批处理）

## NeoDS 端 uni-bios 菜单触发（与桌面 MAME 键位 remap）

NeoDS 把 NeoGeo 的 A/B/C/D 映射到 NDS 的 A/B/X/Y（GameBrew Controls 表），所以触发 uni-bios 通用 BIOS 菜单的组合从 `A+B+C`（NeoGeo 实体 / 桌面 MAME）变成 **`A+B+X`**。

两个独立来源确认：

- 612585 帖 #3（DaRk_ViVi，2022-05-23）："if you are using Uni-Bios you should get the menu by pressing A+B+X while it's loading the rom." 同帖 #5 提问者 Nikokaro 回 "It works! It is exactly what I was looking for."；#22（2023-11-24）他再次复述 "press A+B+X while loading the game"。
- 102177 兼容性清单里 `neobombe` 条目的问题备注："default language was spanish? hold B+A+X (A+B+C neogeo) at start for unvbios options, select USA as region for full English."

详细操作见 [[skills/neods-bios-menu-access]]。

| 菜单 | 桌面 MAME | NeoDS |
|------|-----------|-------|
| uni-bios 通用菜单 | `A+B+C` 启动瞬间 | **`A+B+X`** ROM 加载瞬间 |
| cheat 菜单 | `START+A+B+C`（或 `START+COIN` / `START+SELECT`） | `R+Start`（游戏中） |

## 部署目录结构（关键陷阱，且有版本差异）

主帖（针对 v0.2.0）的说法是硬约束：

> **Do not place these files into the NeoGeo folder anywhere.** This emulator searches the root of the MicroSD card for ROM files. Placement anywhere else will render them undetectable.

布局：模拟器本体（`NeoDS.nds` 等）放 microSD 根下新建的 `/NeoGeo/` 文件夹，`.neo` ROM 放 **microSD 根目录**。测试环境是 Original R4 + Wood v1.27 固件。

但这条约束**只对 Ingramb 主线 0.2.0 成立**，社区后续给出了反例：

- 291225 帖 #14（Smoker1，2016-03-10）："Actually any location on your Card will do for the Roms. Just make sure you place the neogeo.zip in the App Directory (NeoDS Folder) and with the Roms just to be safe. Also, the NeoDS Folder can be in the Root of the Card SDCard:/NeoDS"。
- nitendo fork 引入 `_NeoDs.ini`。291225 帖 #13（miskatonic77，2016-03-10）引用的安装说明：在卡根建 `data` 目录 → 其中建 `neoDS` 目录 → 在其中建文本文件 `_NeoDs.ini` → 在文件里写明存放 `*.neo` 的目录 → 文件只能有这一行、不能有换行。
- 612585 帖 #58（c2soft，2026-07-04）给出 2026 年仍在跑通的实测布局：SD 卡根下 `data/_NeoDs.ini` 内容为 `fat:/Roms/neods`；根下另有 `Roms` 目录，内含 `NeoDs.nds` 与存放 ROM 的 `neods` 子目录；SD 卡 32GB、FAT32、簇大小 32KB。

**结论**：0.2.0 只能扫根目录；0.21 及以后用 `_NeoDs.ini` 指定任意目录（配置目录 `fat:/data/neoDS/`）。

## 兼容性陷阱与版本漂移

### 兼容性清单的作者与年代（硬修正）

[NeoDS Names Compatibility List](https://gbatemp.net/threads/neods-names-compatibility-list.102177/) 由 **Another World**（GBAtemp Former Staff）建立，**开帖日期 2008-08-25**，截至 2026-12-23 抓取为 55,866 次浏览 / 35 条回复 / 1 个赞。他的自述：

> I compiled this list to keep myself straight while messing with NeoDS... It is based off of the **Mame .118 set** and names pulled from **Mame32UI**. ... For the most part this list is 99% complete. ... Games with "The" in the title are in the "T" section.

清单规模（按 2026-12-23 抓取的主帖正文统计）：约 162 条游戏条目，其中 74 条标注 `-bios8`（Universe BIOS），16 条带 `*`（有问题），**没有任何一条标注 bios0–bios7**——即作者实测记录里只有 Universe BIOS 被确认可用。

### 清单的 bios 编号体系

作者后来给每条游戏追加了「用哪个 BIOS 跑通」的标注，编号含义：

| 编号 | BIOS |
|------|------|
| `-bios0` | Europe MVS (Ver. 2) |
| `-bios1` | Europe MVS (Ver. 1) |
| `-bios2` | US MVS (Ver. 2?) |
| `-bios3` | US MVS (Ver. 1) |
| `-bios4` | Asia MVS (Ver. 3) |
| `-bios5` | Japan MVS (Ver. 3) |
| `-bios6` | Japan MVS (Ver. 2) |
| `-bios7` | Japan MVS (Ver. 1) |
| `-bios8` | Universe BIOS |

标注语法：`gamename (mame name) -bios#` = 有可用 BIOS；`gamename (mame name) * -bios#` = 某个 BIOS 能跑但有 glitch；`gamename (mame name) *` = 可能能玩但所有 BIOS 都不同程度失败。

作者的测试环境：**ak2.1 绿色 PCB + 2GB 日版 Kingston microSD + akaio beta 1.3c1**，使用 **universe bios v2.3**。选 universe bios 的理由是「它允许设置 dip switch 以及其他普通游戏里没有的调整」。

### 清单里的已知问题游戏（节选）

| MAME 名 | 问题 |
|----------|------|
| `3countb` | 首次测试正常，一天后同一个 rom 再也加载不了，重转也不行 |
| `bstars` | 所有 BIOS 下背景图形都不显示，但游戏可玩 |
| `irrmaze` | 声音问题；该游戏需要未模拟的轨迹球 |
| `jockeygp` | 所有 BIOS 都失败 |
| `neobombe` | 默认语言是西班牙语；开机按住 B+A+X 进 uni-bios 选 USA 区域才是全英文 |
| `neodrift` | 图形跳动，看起来是当前 NeoDS 构建的限制而非 BIOS 问题 |
| `pspikes2` | 能正常玩但游戏内无音频 |
| `sonicwi2` | 选角后声音崩成刺耳高音 |
| `sonicwi3` | 游戏过程中完全无声 |
| `spinmast` | 图形跳动，判定为 NeoDS 构建限制而非 BIOS |
| `tpgolf` | 轻微图形跳动，可玩性很高 |
| `trally` | 每次车「跳起」时都有图形 glitch，但仍高度可玩 |
| `turfmast` | Ozzy 赛道有「移动」图形 |
| `viewpoin` | 加载失败 |

### 64 ROM 菜单上限与文件名点号陷阱

同一主帖的 observations（作者在读到开发者说明后更新）：

- **ROM 菜单硬上限 64 个**，超出后菜单会「选择性移除」一些；开发者确认就是这么定的。
- **NeoDS 靠 `.neo` 后缀找文件**，所以**文件名里任何位置出现点号都会把搜索搞乱**。
- 早期观察：`cyberlip` / `eightman` / `goalx3` / `gururin` 总是以全大写出现在列表里，改名无效；在文件名前加空格（如 `cyber lip`、`eight man`、`goal x3`、`guru rin`）才能正确字母排序。作者在只放 64 个 ROM 的新环境里发现排序恢复正常，怀疑此前是环境问题。
- 软复位（soft-reset）NDS ROM 一段时间后再启动 NeoDS 会出现背景不显示的图形问题，**重启 NDS 即可恢复**。

### MAME ROM 版本：.118 / .119，不是宽区间

- 291225 帖 #11（ArugulaZ，2016-03-09）："this guide is kind of outdated... it rejects the ones I have. Any chance someone could explain which version of MAME will have compatible Neo-Geo ROMs?"
- 同帖 #12（Smoker1，2016-03-09）直接回答："This details what Roms work and which do not. **Need Mame .118 Romset**" + 指向 102177。
- GameBrew 的 NeoDS 页写 "NeoDS uses MAME 0.119 rom sets"，并说明 NeoDS 基于 **FinalBurn Alpha 0.2.97.29（2008-02）与 MAME 0.119（2007-11）**。

**推荐策略**：用 MAME .118 / .119 时代的 ROM 集，配合 102177 清单里的 MAME 命名对照；不要直接喂最新版 MAME ROM 集（大概率因重命名被 reject）。ROM 来源社区提到 Planetemu，按单个游戏取而非整套（612585 帖 #31）。

## 与桌面 MAME 的功能差异

| 功能 | 桌面 MAME | NeoDS |
|------|-----------|-------|
| 直接读 .zip | ✓ | ✗（必须转换） |
| uni-bios 菜单 | ✓ | ✓（键位 remap 到 A+B+X） |
| BIOS 切换 | 换 `neogeo.zip` | 重新转换 |
| 联机/多人 | 部分 NeoGeo 游戏支持 | ✗（GameBrew「Known issues」列明 Multiplayer 未模拟） |
| 存档 | per-game `statename` | GUI 的 Save 写配置与 SRAM 到烧录卡 |
| FM 音频 / Raster 特效 | ✓ | ✗（GameBrew「Known issues」明确未模拟） |
| 帧率 | 依赖主机 | 可关音频换帧率（关音频后只能重载才能恢复声音，部分游戏关音频会死机） |

## 工具链

- **`NeoDsConvert.exe`** —— 官方转换工具，仅 Windows；GUI 双击或 CLI `neodsconvert -bios8 <名>`
- **MAME .118 / .119 ROM 集** —— 兼容窗口
- **`neogeo.zip`** —— BIOS 文件（不链接，需自备）
- **`uni-bios.rom`** —— 想在 `.neo` 里固化 uni-bios 时手工注入
- **DLDI patch** —— GameBrew 安装说明要求给 `NeoDS.nds` 打 [DLDI](https://www.gamebrew.org/wiki/DLDI) 补丁（并注明「不是所有烧录卡都需要」）；612585 帖 #36（Nikokaro，2023-12-08）则认为「除非是极老的烧录卡，否则没必要，直接试能不能跑」
- **GBA 卡槽扩展 RAM**（可选）—— 有 slot-2 扩展内存的烧录卡会被 NeoDS 用来缓存更多数据，提升部分游戏速度；主界面会显示 `test SLOT2` 表示该特性生效（GameBrew）

## NeoDS 版本与 Fork 链（GameBrew infobox，2026-12-13 最后修改）

GameBrew infobox（vault 蒸馏页 [[misc/web-gamebrew-org-wiki-neods]]）当前标注：Author = Ben Ingram (Ingramb)，updated by j03lpr86 / nitendo / indy13；**Version 0.2.1.b**；License Mixed；Last Updated 2020/08/26。

| 版本 | 作者 | 日期 | 状态 |
|------|------|------|------|
| 0.1.0 | Ingramb | 2008-04-29 | 初始发布（项目始于 2007 年夏） |
| 0.1.1 / 0.1.1a | Ingramb | 2008-05-06 | 修 Metal Slug 1/2、Last Blade 2 GUI、KOF98；修 `-bios` 选项 |
| **0.2.0** | Ingramb | 2008-06-19 | 主线最终版本（键位配置、Pause 键、合盖休眠、SRAM 存档） |
| **0.2.0 EZ flash 3in1** | j03lpr86 | 2012-05-29 | 291225 帖 #9：自己重编译并更新 RAM API 以支持 EZ 3in1 |
| **0.21 / 0.21.b** | nitendo | 2017-01-06 自述 | ROM 菜单 64→256；D-Pad 左右 = pageUp/pageDown；配置目录 `fat:/data/neoDS/`；`_NeoDs.ini` 指定 ROM 目录；`021b_scaled` 默认全屏缩放 |
| **0.21 mod** | indy13 | 2017-01 | 改 ROM 路径 + 法/英双语 readme |
| **NeoDS TWL** | Universal-Team | — | 整合进 Twilight Menu++，基于 2.0 源码更新 |
| **NeoDS GBMacro (wip)** | xonn83 | — | GameBoy Macro 专用，基于 0.2.0 |

**关键修正**：

- **Ingramb 主线 0.2.0** 自 2008-06 未更新——这才是「NeoDS 跟不上 MAME ROM 重命名」的真实含义。
- **nitendo fork 0.21 / 0.21.b** 才是社区实际可用版本；102177 帖 #34（nitendo，2017-01-06）自述 "I actually modified the source of neoDS into v0.2.1"，签名 `/dACE (nitendo)`，指向 gbatemp thread 374204。#33（elBenyo，2016-12-31）实测：新版「允许超过 64 个游戏」「256 rom 上限」，并可在 3DS 上用 TWLoader 引导 `NeoDS021.nds`。
- **j03lpr86 的 EZ 3in1 版**在 291225 主帖里就有记录（2012-05-29），不是 2010+ 的模糊日期。
- **DLDI patch** 是 GameBrew 显式列出的步骤，但 GBAtemp 主帖没提；社区实测认为多数现代烧录卡不需要。
- Indy13 同时是 [[misc/web-gbatemp-net-threads-dstwo-not-making-proper-contact-with-my-ds-lite-634036]] DSTWO 接触不良主贴的贡献者之一，也是 612585 帖里给出 uni-bios 重转配方的人——跨项目活跃的 homebrew 玩家。

## NeoDS 同时也是 DSTWO 烧录卡 plugin 之一

GBAtemp WikiTemp 的 [DSTwo Plugin](https://wiki.gbatemp.net/wiki/DSTwo_Plugin) 索引页（vault 蒸馏页 [[misc/web-wiki-gbatemp-net-wiki-dstwo-plugin]]）把 NeoDS 列入 Emulators 分类（Plugin 链接指向 mediafire，Program 链接指向 filetrip 的 NeoDS 0.2.0）。这意味着 **DSTWO 用户可绕开「先转 .neo 单文件 → microSD 根」流程**，改用 DSTWO 的 plugin 协议（vault [[concepts/dstwo-plugin-system]]）：microSD `/_dstwoplug/` 目录放 BMP + INI + NeoDS.nds 三件套，由 DSTWO 菜单扫描显示。

**两条路径对比**：

| 路径 | DSTWO 烧录卡用户 | R4 / 普通烧录卡用户 |
|------|-----------------|---------------------|
| NeoDS 部署方式 | DSTWO plugin（3 文件协议） | .neo 单文件 |
| 步骤 | 解压 zip → 3 文件复制到 `/_dstwoplug/` | NeoDsConvert 转 → 复制 .neo |
| 目录陷阱 | `/_dstwoplug/` 固定目录 | 0.2.0 只能 microSD 根；0.21+ 用 `_NeoDs.ini` |
| 图标 | 16bit BMP 40x42（plugin 协议强制） | 无（纯文件名列表） |

291225 帖 #16（Smoker1，2016-05-12）另给一条实测限制：**用 DSTwo 卡时无法调整 NeoDS 的 Input / Video 设置**（下屏设置页失灵），Gateway Blue Card 则可以。

**vault 整合点**：本概念页聚焦 .neo 单文件流程；DSTWO plugin 部署走 [[concepts/dstwo-plugin-system]] 的协议规范。

## 源未覆盖（勿当结论用）

以下断言在本次核实的两个上游源（GBAtemp 291225 全部 3 页、102177 全部 2 页）中找不到依据，或与源冲突，已从正文移出：

- **「MAME 0.106 ~ 0.120 是 NeoDS 时代主流」** —— 源只给出具体点：102177 清单基于 **Mame .118**，Smoker1 答「Need Mame .118 Romset」，GameBrew 写 **MAME 0.119**。区间是凭空外推。
- **「Smoker1 提供第三方 NeoDS Names Compatibility List」** —— 清单作者是 **Another World**（2008-08-25 开帖）；Smoker1 只是 2016 年在 291225 帖里给出了链接。
- **「2016 年后唯一可靠的兼容性命名映射」** —— 清单 2008 年就存在，2011 年 Another World 本人就在 291225 帖 #8 推荐过它。
- **「microSD 根目录是唯一可行位置（Placement anywhere else will render them undetectable）」作为普适结论** —— 该句是主帖对 0.2.0 的描述；291225 #14 与 612585 #58 都给出了非根目录的可工作布局。
- **「NeoDS v0.2.0 发布于 2008 年，此后未跟进 MAME 的命名变更」中的 2008 年推断标记** —— 源支持，但发布日 2008-06-19 来自 GameBrew 而非两个 GBAtemp 源。
- **「副产物 .neo 用途未明」之外的一切副产物解释** —— 源只说「找不到用途」且带不带都能跑。
- **「原版 BIOS 没有菜单，按键无效」** —— 源未直接讨论 SNK 原版 BIOS 下的按键行为。
- **「NeoDS 是否在 2026 年仍有维护 / Filetrip 链接活跃」** —— 两个源均未提及 Filetrip 当前可用性。

## 相关页面

- [[entities/neogeo-mame]] — 桌面 MAME 端 NeoGeo 配置主条目（BIOS/配置文件层级/MAMEPlus 对比）
- [[entities/nds-flashcard]] — NDS 烧录卡知识簇（R4 Wood v1.27 是 NeoDS 测试环境）
- [[misc/web-gbatemp-net-threads-neods-a-guide-to-using-one-of-the-greatest-ds-emulators-291225]] — 本概念的事实来源（Nathan Drake 主贴）

## Related

- [[entities/neogeo-mame]] — vault 中所有 NeoGeo 知识的桌面 MAME 锚点
- [NeoDS Names Compatibility List (GBAtemp thread 102177)](https://gbatemp.net/threads/neods-names-compatibility-list.102177/) — Another World 2008-08-25 建立的 Mame .118 命名与 bios 兼容性清单
- [[synthesis/concepts-dstwo-plugin-system × concepts-mame-rom-to-neods-conversion]] — synthesis：DSTWO plugin 路径 vs 通用 .neo 路径，在 DS 上玩 NeoGeo 的两条方案对比
