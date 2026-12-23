---
title: "NeoDS BIOS / Cheat 菜单访问"
category: skills
tags:
  - retro-gaming
  - nds
  - handheld
  - keybinding
summary: "NeoDS 上进入 uni-bios 通用 BIOS 菜单（切地区/模式）与内置 cheat 菜单的键位组合：ROM 加载瞬间 A+B+X 触发 BIOS，游戏中 R+Start 触发 cheat，与桌面 MAME/NeoGeo 实体的 A+B+C 不同；含 Nikokaro 2022 开帖的原始问答链、Indy13 的 uni-bios 重转配方与 GameBrew 官方 Controls 表交叉验证。"
sources:
  - "https://gbatemp.net/threads/help-wanted-how-to-access-the-bios-menu-of-neods-neogeo-for-ds.612585/"
created: 2026-08-12T12:55:00Z
updated: 2026-12-23T10:00:35Z
base_confidence: 0.86
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "对照 GBAtemp 612585 全部 3 页（58 帖）逐条核实重写；删掉无源断言（R4iSDHC cheat 机制对比、按 C 退出 NeoDS 菜单、原版 BIOS 无菜单导致按键无效、设置直接生效无需重设），补入 2022 开帖原始动机、uni-bios 设置不持久化、Indy13 重转配方、133MHz/60fps 实测与 3DS fatinit 排障"
provenance:
  extracted: 0.88
  inferred: 0.08
  ambiguous: 0.04
tier: supporting
relationships:
  - target: "[[entities/neogeo-mame]]"
    type: extends
  - target: "[[concepts/mame-rom-to-neods-conversion]]"
    type: extends
  - target: "[[entities/nds-flashcard]]"
    type: related_to
  - target: "[[misc/web-gbatemp-net-threads-help-wanted-how-to-access-the-bios-menu-of-neods-neogeo-for-ds-612585]]"
    type: derived_from
  - target: "[[misc/web-gamebrew-org-wiki-neods]]"
    type: extends
---

# NeoDS BIOS / Cheat 菜单访问

## 来源与线程状态

[GBAtemp 612585](https://gbatemp.net/threads/help-wanted-how-to-access-the-bios-menu-of-neods-neogeo-for-ds.612585/)：**Nikokaro** 开帖，**2022-05-21**；截至 2026-12-23 抓取为 **14,129 次浏览 / 57 条回复 / 2 个赞**，共 3 页 58 帖。

开帖动机（POST 1）：他要把游戏从 console mode 切到 arcade mode，理由是 *"In console mode the continues are limited, in arcade mode they are unlimited (if you possess enough coins in your purse, of course...)"*；并说明自己所有 ROM 都已用 universal bios（**bios 8**）转好，不打算换 BIOS 重转。

## 前置条件

- 烧录卡上跑 **NeoDS**（NDS / DS Lite / DSi 模拟器；非桌面 MAME）
- 目标游戏已用 `NeoDsConvert` 转换过，且**转换时嵌入了 uni-bios**——BIOS 不是独立文件，而是插进每个 `.neo` 里（POST 11 / POST 13）
- 转换工具只支持 Windows：「the tool to do this only works on Windows. There's no other way, sorry.」（POST 11，2022-11-10）

## 两个菜单的进入方式

| 菜单 | 时机 | 键位 | 来源 |
|------|------|------|------|
| **uni-bios 通用 BIOS 菜单** | **ROM 加载过程中**（loading the rom / loading the game） | **`A + B + X` 三键同按** | POST 3（DaRk_ViVi）+ POST 5（Nikokaro 验证）+ POST 22（Nikokaro 复述） |
| **NeoDS 内置 cheat 菜单** | 游戏中 | **`R + Start` 同按** | POST 2（Nikokaro 偶然发现） |

**注意**：`A+B+X` 是 **NDS 三键**，不是 NeoGeo 实体 / 桌面 MAME 用的 `A+B+C`（见下方对照表）。

### 问答链原文

POST 3（DaRk_ViVi，2022-05-23）—— 他并不认识这个模拟器，是搜索得来的：

> I don't really know this emulator, but searching online I've found that if you are using Uni-Bios you should get the menu by pressing A+B+X while it's loading the rom.

POST 5（Nikokaro，2022-05-23）验证：

> It works! It is exactly what I was looking for.

POST 22（Nikokaro，2023-11-24）对另一位提问者复述：

> to access the bios menu press A+B+X while loading the game.

POST 2（Nikokaro，2022-05-23）关于 cheat 菜单的发现过程：

> by randomly pressing buttons during gameplay I discovered, if anyone else is interested, the cheat menu (R+start), which is already a great help.

### 独立佐证（GBAtemp 102177 兼容性清单）

Another World 的兼容性清单里 `neobombe` 条目备注：

> default language was spanish? hold B+A+X (A+B+C neogeo) at start for unvbios options, select USA as region for full English.

即清单作者用 NeoGeo 的 `A+B+C` 标注法对照 NeoDS 的 `B+A+X`，两处独立来源一致。

## 为什么键位不一样

### NeoGeo 实体 / 桌面 MAME 的 A+B+C

NeoGeo 街机/家用机的 1P 摇杆只有 **A/B/C/D 四个动作键**（不是手柄上的 X/Y），开机瞬间按住 A+B+C = uni-bios 菜单，A+B+C+D = 记忆卡管理器（vault [[entities/neogeo-mame]] 已详述）。

### NeoDS 的 A+B+X

NDS 手柄布局不同。GameBrew 官方 Controls 表（[[misc/web-gamebrew-org-wiki-neods]]）：

| NDS 键 | NeoGeo 映射 | 备注 |
|---------|------------|------|
| D-Pad | 方向键 | |
| A / B / X / Y | A / B / C / D | **C → NDS X** |
| L | Pause | |
| R | Select | 用新版 uni-bios 时充当 **coin**（投币） |
| Start | Start | |
| Select | Coin | |
| Stylus | NeoDS GUI | |

**NeoDS 模拟器把 NeoGeo 的 C 键映射到 NDS 的 X 键**（不是 Y），所以 uni-bios 触发组合从 `A+B+C` 变成 `A+B+X`。这是 NeoDS 的输入层 remap 决策，详见 [[concepts/mame-rom-to-neods-conversion]] 的对照章节。

GameBrew 官方只列单键映射，**`A+B+X` / `R+Start` 这两个组合键都不在官方表里** —— 它们是社区（DaRk_ViVi + Nikokaro）在 2022 年补上的。

## 实操步骤（切地区 / 模式）

1. DS 开机 → 进 NeoDS 所在目录 → 启动 `.nds`
2. 模拟器显示游戏列表 → 选中目标游戏
3. **按住 A+B+X 三键**，在 ROM 加载过程中保持（源的原话是 "while it's loading the rom" / "while loading the game"）
4. uni-bios 菜单出现后释放按键
5. 用方向键 + A 选择；菜单里的 Region Setup → Region（A=日 / B=美 / C=欧）、Mode（A=Arcade / B=Console AES）

**关键限制（POST 29，Nikokaro，2023-12-04）**：被问到「bios 设置会不会保存」时，他答：

> I don't know. It's been a long time since I've tried it. ... Anyway, I don't think you can save those settings.

即**不要假设 uni-bios 设置在 NeoDS 上会持久化**——很可能每次启动都要重设一遍（他本人觉得「每次改一下也就几秒钟」）。

POST 27 补充：他自己**从未**把 console mode 设为默认，偏好 arcade mode，理由是「往街机里投虚拟币（通过 select 键）的感觉很好」，并认为两种模式「除此之外没有实质差别」。

## 实操步骤（启用 cheat）

1. 进游戏后任意时刻按 **`R + Start`**
2. NeoDS 内置 cheat 菜单弹出（与 uni-bios 菜单不同，是 NeoDS 自己的）
3. 选择金手指码 → 启用 / 关闭

**注意**：POST 13（Nikokaro，2022-11-10）强调 BIOS 必须嵌进每个游戏，**「even to take advantage of cheats」**——用 cheat 也依赖转换时嵌入的 BIOS。

## 与 GameBrew 官方 Controls 表的差异

[[misc/web-gamebrew-org-wiki-neods]] 官方 Controls 表只列单键（见上表）。本 skill 额外记录 `A+B+X`（ROM 加载瞬间）与 `R+Start`（游戏中）两个组合键 —— 这是社区对官方键位表的补充。GameBrew 页面同时注明该表的 R 键「用新版 uni-bios 时充当 coin 输入」。

## 常见踩坑

### 1. 按键时机

源只给出一个时机描述：**"while it's loading the rom" / "while loading the game"**。没有更细的帧级或秒级说明，实操上就是启动游戏后立刻按住三键直到菜单出现。

### 2. 主机选择影响摇杆（POST 2，Nikokaro 实测）

> the Dpad on the DS lite responds exceptionally well especially for fighting games, while sadly the one on the DSi is too stiff and the diagonals don't work.

- **DS Lite 优先**：D-pad 对格斗游戏响应极好
- **DSi 摇杆太硬 + 对角方向失灵** —— 玩 KOF / MVS 类不要用 DSi

### 3. 已知画面/声音问题（POST 2 + POST 37）

Nikokaro 在 NeoDS 上试过的 Neo Geo 游戏里，**只有两个系列有问题**：

- **Super Sidekicks 系列** —— 背景滚动 glitch（POST 37 明确为 background scrolling glitches）
- **Sonic Wings 系列** —— 无背景音乐（no bgms）

其余如 Fatal Fury / Fatal Fury 3（POST 43、POST 45）在他机器上「完美无缺陷」。他另提到 **SNK vs. Capcom Plus** 可玩性很好，**唯一缺陷是背景太暗淡、扁平、静止**，体积近 80MB。

### 4. 性能与内存（POST 40 / POST 43）

- POST 40（Trevor_2012，2023-12-08）：*"This is the best emulator for ds, it runs at 60fps on the dsi with a clock of 133mhz, unfortunately it has graphical flaws with a clock of 133mhz."* —— DSi 133MHz 下 60fps，但**同频下有图形缺陷**（权衡点）。
- POST 43（Nikokaro）：他 DS Lite 的 slot-2 插了一块 **Supercard SD（额外 32MB RAM）**；POST 45 补充：Fatal Fury 3 在**不插**这块卡时「似乎也同样跑得好」。

### 5. 不能跑 CPS2

POST 14（yoooblls，2022-11-11）：想玩 Capcom vs Marvel 之类，被告知「因为是 cps2 游戏所以跑不了」；POST 15（Nikokaro）回应「Neo Geo 侧有 SNK vs. Capcom Plus 可用」。即 NeoDS 只能跑 NeoGeo（68000 + Z80）平台。

### 6. 3DS 上 `fatinit failed`（POST 58，c2soft，2026-07-04）

在老 Nintendo 2DS 上从 HBMenu DevKITpro 启动 NeoDS 报 `fatinit failed`。他的处理与最终可用布局：

- 当时卸载 Twilight Menu 后 NeoDS 就能从 HBMenu 启动；2026-07 重测时**两者可共存**（hbmenu 与 Twilight Menu 都能跑）
- 布局：SD 卡根下 `data/` 目录，内含 `_NeoDs.ini`，内容一行 `fat:/Roms/neods`；根下另有 `Roms/` 目录，内含 `NeoDs.nds` 与存放 ROM 的 `neods/` 子目录
- SD 卡 32GB、FAT32、簇大小 32KB
- 建议：把 FBI 里的 hbmenu devKITpro 卸载后装最新版；或换一张 SD 卡排除损坏

POST 50（yoooblls，2023-12-11）另报：他转好的 Fatal Fury 3（bios 8）**只在 Twilight Menu 上能跑**，ysmenu 或内核方式不工作。

## 当 .neo 画面异常时：uni-bios 重转配方（POST 47，Indy13，2023-12-10）

Indy13 遇到与提问者相同的显示问题（点名 Fatal Fury 3），发现「别人转好的 .neo」有显示缺陷，解法是带 uni-bios 重转：

1. 准备三样：目标游戏的 MAME 版 ROM、一个 MAME 兼容的 `neogeo.zip`、`uni-bios.rom`
2. 转换前把 `uni-bios.rom` **各放一份进游戏 zip 和 `neogeo.zip`**
3. 把游戏与 BIOS 里的 `sfix.sfix` 改名成 `sfix.sfx`（去掉扩展名里的 `i`）
4. 全部放进 `NeoDS/NeoDSConvert` 目录，命令行（或放进该目录的 `.bat`）执行：

```bash
neodsconvert -bios8 fatfury3
```

## 与桌面 MAME uni-bios 菜单的完整对照

| 功能 | 桌面 MAME | NeoDS (NDS) |
|------|-----------|-------------|
| 触发键 | `A+B+C`（NeoGeo 实体/桌面模拟器） | **`A+B+X`**（NDS 手柄 remap） |
| 时机 | splash 画面显示时，或 splash 禁用时启动瞬间 | ROM 加载过程中 |
| 地区选择 | Region Setup → A=日 / B=美 / C=欧 | 同（uni-bios 菜单本身相同） |
| 模式选择 | A=Arcade / B=Console AES | 同；console 续关有限、arcade 续关无限 |
| 设置持久化 | 取决于 BIOS / 存档 | **很可能不保存**（POST 29） |
| cheat 菜单 | `START + A+B+C` / `START+COIN` / `START+SELECT` | **`R + Start`**（不同路径） |

uni-bios 全部按键组合的权威清单见 <http://unibios.free.fr/howitworks.html>（POST 51，DCaedus，2025-07-23 指出该页对应最新 uni-bios 4.0，更早版本组合键可能不同）。

## Open Questions

- (O1) `R + Start` cheat 菜单的 cheat 码来源 —— 是 NeoDS 内置通用码库还是读取烧录卡内核的 `usrcheat.dat`？源未讨论 ^[ambiguous]
- (O2) 不同 uni-bios 版本（3.x / 4.0）的菜单键位是否完全一致？POST 51 只说 4.0 的组合键列表在官网，更早版本未知 ^[inferred]
- (O3) cheat 菜单是否每游戏都有内容？还是只对部分游戏预置 ^[ambiguous]
- (O4) uni-bios 设置在 NeoDS 上到底能否持久化 —— POST 29 只是「I don't think」，没有确定结论

## 源未覆盖（勿当结论用）

以下断言在本次核实的上游源（GBAtemp 612585 全部 3 页）中找不到依据，已从正文移出：

- **「R4iSDHC 内核 cheat 菜单是两套机制（R4 用 B 键、NeoDS 用 R+Start）」** —— 源未讨论 R4 内核的 cheat 机制。
- **「按 C 退出菜单进入游戏（C 在 NeoDS 上仍是 cheat/退出键）」** —— `按 C 退出` 是 uni-bios / 桌面 MAME 侧的行为（jjui 源），612585 帖未确认 NeoDS 上退出菜单的按键。
- **「BIOS 菜单不出现 = ROM 是 SNK 原版 BIOS 转换，原版 BIOS 没有菜单，按键无效」** —— 源未直接讨论 SNK 原版 BIOS 在 NeoDS 上的按键行为。
- **「切换后直接生效，无需重新转换 ROM（这是 uni-bios 优于 SNK 原版 BIOS 的点）」** —— 与 POST 29「I don't think you can save those settings」冲突；「无需重新转换」成立（BIOS 已在 .neo 内），但「设置直接生效且无需重设」无源。
- **「按键释放过早 / 时机晚于游戏首帧」等帧级时机描述** —— 源只有 "while it's loading the rom" 这一句。
- **「gamebrew 2020 fork 没继承 R+Start cheat 菜单的官方文档化」** —— GameBrew 页面未讨论该组合键，缺失本身不能证明 fork 未继承。

## Related

- [[entities/neogeo-mame]] — 桌面 MAME 端 uni-bios 菜单完整键位表（A+B+C 锚点）
- [[concepts/mame-rom-to-neods-conversion]] — NeoDS 输入层 remap 与 BIOS 嵌入机制
- [[entities/nds-flashcard]] — DS Lite / DSi 摇杆硬件差异 + R4i cheat 机制对照
- [[misc/web-gbatemp-net-threads-help-wanted-how-to-access-the-bios-menu-of-neods-neogeo-for-ds-612585]] — 本 skill 的事实来源
