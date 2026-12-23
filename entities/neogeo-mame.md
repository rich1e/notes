---
title: NEOGEO / MAME 模拟器配置
category: entities
tags:
  - game
  - retro-gaming
summary: MAME 模拟器中运行 NEOGEO 街机及 AES 家用机游戏的配置要点，包括 BIOS、ROM 管理、uni-bios 菜单按键组合、地区与模式选择以及配置文件层级；附 NDS 端 NeoDS homebrew 模拟器差异。
sources:
  - https://jjui.readthedocs.io/mame/mame_configure/neogeo.html
  - "https://gbatemp.net/threads/neods-a-guide-to-using-one-of-the-greatest-ds-emulators.291225/"
created: 2026-06-29
updated: 2026-12-23T10:00:35Z
lifecycle_changed: "2026-12-23"
lifecycle_reason: "对照 jjui.readthedocs.io NEOGEO 页与 GBAtemp 291225 主帖+回复逐条核实；桌面 MAME 部分全部保留并补细节（MAME 0.260 的 bios 选择框、炸弹人机皇版、街机默认欧版 bios），NeoDS 部分删掉无源断言（MAME 0.106~0.120 区间、microSD 仅根目录的绝对化说法）并补 BIOS 嵌入与 64 ROM 上限"
tier: peripheral
lifecycle: reviewed
base_confidence: 0.84
provenance:
  extracted: 0.88
  inferred: 0.09
  ambiguous: 0.03
relationships:
  - target: "[[entities/nds-flashcard]]"
    type: related_to
  - target: "[[journal/nds-flashcard-memories]]"
    type: related_to
  - target: "[[concepts/mame-rom-to-neods-conversion]]"
    type: extends
  - target: "[[misc/web-gbatemp-net-threads-neods-a-guide-to-using-one-of-the-greatest-ds-emulators-291225]]"
    type: related_to
  - target: "[[skills/neods-bios-menu-access]]"
    type: related_to
  - target: "[[misc/web-gbatemp-net-threads-help-wanted-how-to-access-the-bios-menu-of-neods-neogeo-for-ds-612585]]"
    type: related_to
---

# NEOGEO / MAME 模拟器配置

## NEOGEO 平台概览

NEOGEO 是 SNK 开发的街机/家用游戏平台，代表作（源列举）：

- 拳皇系列（KOF）
- 合金弹头系列（Metal Slug）
- 侍魂系列（Samurai Shodown）
- 月华剑士系列
- 炸弹人机皇版
- 双截龙格斗

在 MAME 0.260 里，这一类游戏的源代码分类是 `neogeo/neogeo.cpp`（其它版本可能略有差异，可以在游戏列表里把这一类找出来看）。这类游戏当年在街机厅里很常见。

## MAME 中的 NEOGEO 类型

### 街机版（neogeo）

标准街机 ROM，需要 `neogeo.zip`（BIOS）。

### AES 家用机版

- 可能需要额外下载一个游戏文件：`aes.zip`
- AES 中的游戏与街机 `neogeo` 一类**大量重复**，几乎不用另外下载别的游戏文件就能体验 AES
- 只有少量几个游戏可能不一样；同样的游戏在家用机 AES 中可能有些不同：
  - 拳皇97：VS 对战模式比较方便两人 PK
  - 拳皇98：有练习模式

在 MAME 游戏列表中找到 `Neo-Geo AES (NTSC)`（缩写 `aes`），进入子游戏列表即可选择具体游戏（如 `kof97`）。官方原版 MAME 下「简单体验一下家用机 AES」是很容易的。

## BIOS 版本

NEOGEO 通常有多个 BIOS 版本：

- 欧版、美版、亚洲版、日版
- **uni-bios 加强版**：第三方增强版，功能最丰富（推荐）

这一类不管是街机还是家用机 AES **都可以切换 BIOS**。街机可选的 BIOS 版本多一些，家用机 AES 可选的要少一些。**街机默认选的是欧版 BIOS**。

### MAME 0.260 的 bios 选择框

官方原版 MAME 0.260 进入街机 `kof97` 时会弹出一个 **bios 选择框**，方便选择不同 bios 版本（以前的版本不是这样）。嫌碍事可以关掉。第三方版本的 MAME 设置方式可能不同。

### 不同 BIOS 的体验差异

- **日版 bios**：游戏中可能有更多日文元素（如侍魂、月华剑士）；懂日语的会更喜欢。另外日语中会使用汉字，汉字元素多的游戏即便不懂日语也可能喜欢。
- **美版 bios**：街机 `kof97` 用默认 bios 时不方便游戏一开始就在玩家 2 的方向玩；用美版 bios，`kof97` 玩家 2 单独投币可以一开始就站在玩家 2 方向。

### 地区与模式选择（uni-bios 4.0 菜单）

启动画面（splash screen）显示时，或 splash 禁用时启动瞬间按住组合键，玩家 1 的 1up 控制器：

| 组合键 | 功能 |
|--------|------|
| **A + B + C** | UNIVERSE BIOS 菜单 |
| **A + B + C + D** | 记忆卡管理器（Memory Card Manager） |
| **B + C + D** | 测试模式（仅 MVS 街机） / 硬件测试（仅 AES 家用机） |

> 注：B+C+D 在街机和家用机表现不同——街机为 Test Mode，家用机为 Hardware Test。

玩家 2（2up 控制器）：

- **A + B + C + D** → 控制器测试（仅 AES）

> A / B / C / D 表示第一个、第二个、第三个、第四个按键。启动时同时按 ABC 弹出菜单；如果错过了刚启动那段时间，把游戏关闭重新打开一次即可。

进入 uni-bios 4.0 菜单后选 **Region Setup**（地区设置），菜单进入下一层：

- **Region 地区**：A = 日 / B = 美 / C = 欧
- **Mode 模式**：A = Arcade 街机 / B = Console AES 家用机

选完后回到主菜单，按 **C** 退出菜单进入游戏。

### 游戏内菜单按键

游戏中（如未在 bios 常规设置中禁用）：

| 组合键 | 功能 |
|--------|------|
| **START + SELECT** | 游戏内菜单 |
| **START + COIN** | 游戏内菜单 |
| **START + A + B + C** | 游戏内菜单 |

进入后按 **C** 退出菜单。菜单第一项是**作弊功能**（可与 MAME 自带作弊码对比两边的选项）。

## uni-bios 来源与使用

- 官方说明：[http://unibios.free.fr/](http://unibios.free.fr/) 和 [http://unibios.free.fr/howitworks.html](http://unibios.free.fr/howitworks.html)
- UNIVERSE BIOS 是原始 SNK BIOS 的**修补版本（patched）**，多数代码与原 BIOS 相同，只是把新代码嵌入进去；要访问其功能需要使用按钮代码
- 更多说明见 UNIVERSE BIOS 附带的手册或映像里的 `readme.txt`

## 配置文件层级（kof97.ini / neogeo.ini / mame.ini）

查询可用 BIOS 名称（`euro` / `us` / `japan` / `unibios40` 等）：

```bash
mame.exe kof97 -listbios      # 推荐（新版才支持）
mame.exe kof97 -listxml       # 内容太多，不光有 bios 信息
```

> MAME 版本不同，BIOS 名称可能不一致。

配置层级（**优先级从高到低**，越具体覆盖越通用）：

| 配置文件 | 作用域 | 用途 |
|----------|--------|------|
| `<game>.ini`（如 `kof97.ini`） | 单个游戏 | 最具体，单独游戏覆盖 |
| `neogeo.ini` | 同 BIOS 类型的所有游戏 | 按 BIOS 类型聚合 |
| `mame.ini` | 全局 | 默认值兜底 |

**实践要点**：

- 配置文件中 `bios` 项默认未设置
- 在 `kof97.ini` 中设置示例：`bios unibios40`
- **不要把 BIOS 等选项设置到全局配置文件 `mame.ini`**，因为不同游戏的最优值可能不同
- 注意：**仅保留与上层不同的选项**。比如 `neogeo.ini` 中只设了 `bios`，其它与 `mame.ini` 同名的选项全删

### MamePlus vs 官方原版 MAME

- **官方原版 MAME**：没有家用机 bios（家用机 AES 需单独 `aes.zip`，并用 uni-bios 切换到 AES）
- **MamePlus**：bios 中既有 uni-bios 也有家用机 bios
  - 早期 MamePlus：家用机 bios 无 bug，两个都能用
  - 后期 MamePlus：家用机 bios 有 bug（**游戏没有声音**），遇到此 bug 改用 uni-bios 切换到 AES

## ROM 管理

MAME 使用 merged/split/non-merged 三种 ROM 集格式，NEOGEO 游戏通常依赖 `neogeo.zip` 作为父集。另一种「使用家用机 AES」的路径是：街机侧用 uni-bios，并在游戏启动时切换为家用机 AES。

## 存档注意事项

家用机游戏若使用模拟器存档功能，需设置独立存档位置，否则同一机型所有游戏共用同一存档槽——容易互相覆盖。查看 MAME 说明文件中的 `statename` 选项进行配置。

## NDS 端 NeoDS homebrew（区别于桌面 MAME）

NDS 上有 **NeoDS**（DS homebrew，非桌面模拟器）能跑 NeoGeo 街机游戏。原始作者 Ben Ingram (Ingramb)，[[misc/web-gamebrew-org-wiki-neods]] infobox 显示**社区当前版本 0.2.1.b**（nitendo fork，Last Updated 2020/08/26），原始 Ingramb 主线停留在 0.2.0 / 2008-06-19。

GBAtemp 主帖（[291225](https://gbatemp.net/threads/neods-a-guide-to-using-one-of-the-greatest-ds-emulators.291225/)，Nathan Drake，2011-05-03）把它称为 "arguably one of the greatest emulators to ever emerge onto the DS homebrew scene"；612585 帖里 Nikokaro 则称其为 "the best and most amazing emulator on DS (with jEnesisDS in second place)"，并强调它 "running on just 4mb of RAM"。

| 维度 | 桌面 MAME | NeoDS (NDS) |
|------|-----------|-------------|
| 输入格式 | 直接 .zip | 必须先 `NeoDsConvert` 转 `.neo` 单文件 |
| BIOS | `neogeo.zip` 自备 | 同左必须自备，且**转换时嵌入每个 .neo** |
| 部署目录 | ROM 路径灵活 | 0.2.0 只扫 microSD 根；0.21+ 用 `_NeoDs.ini` 指定任意目录 |
| 模拟器本体 | OS 原生文件系统 | microSD `/NeoGeo/` 文件夹（主帖布局） |
| 兼容性 | 跟随 MAME ROM 重命名 | 第三方 [NeoDS Names Compatibility List (thread 102177)](https://gbatemp.net/threads/neods-names-compatibility-list.102177/) 单独维护 |
| 测试平台 | 全平台 | Original R4 + Wood v1.27 firmware（主帖作者） |

### NeoDS 上 uni-bios 菜单触发（与桌面不同）

NeoDS **remap 了 NeoGeo 的 C 键到 NDS 的 X 键**（GameBrew Controls 表：A/B/X/Y → A/B/C/D），所以触发键位从 `A+B+C` 变成 **`A+B+X`**（ROM 加载瞬间按住）。完整对照见 [[skills/neods-bios-menu-access]]。

| 触发键 | 桌面 MAME / NeoGeo 实体 | NeoDS (NDS) |
|--------|--------------------------|-------------|
| uni-bios 菜单 | `A + B + C`（启动瞬间） | **`A + B + X`**（ROM 加载瞬间） |
| cheat 菜单 | `START + A + B + C` | **`R + Start`**（游戏中） |
| 退出 BIOS 菜单 | C | C |

**关键限制**：NeoDS 上 BIOS 不是独立文件，而是用 `NeoDsConvert` 转换时**嵌入到每个 .neo 游戏文件**里（GBAtemp 612585 POST 11 / POST 13 Nikokaro）—— 想换 BIOS 版本必须重新转换 ROM 集。102177 帖 #36 的独立佐证：有人拿到一批别人转好的 `.neo`，因转换时用的是旧 BIOS 而进不了 dip switch 设置（"metal slug without blood"），只能拿 uni-bios 全部重转。

### NeoDS 版本状态修正

- **Ingramb 主线 v0.2.0**（2008-06-19）**未跟进** MAME ROM 命名变更 —— 这是 2016 年起用户反馈「过时」的真实原因（291225 帖 #11 ArugulaZ）
- **nitendo fork 0.21 / 0.21.b** 是社区**实际可用版本**，扩展了 ROM 菜单（64→256）、加入 `_NeoDs.ini` 分目录、`fat:/data/neoDS/` 配置目录；102177 帖 #34 nitendo 本人自述 "I actually modified the source of neoDS into v0.2.1"
- **Universal-Team TWL fork** 整合进 Twilight Menu++
- **indy13 0.21 mod** 提供法/英双语 readme
- **j03lpr86 EZ flash 3in1 版**（291225 帖 #9，2012-05-29）
- 完整 fork 链见 [[concepts/mame-rom-to-neods-conversion]] 的「Fork 链」段

目前可靠工作流是用 **MAME .118 / .119 时代 ROM 集** + 102177 清单的命名映射（清单作者 Another World 明确「based off of the Mame .118 set」，Smoker1 在 291225 帖 #12 答「Need Mame .118 Romset」），或换用 nitendo fork。详细流程见 [[concepts/mame-rom-to-neods-conversion]]。

## 源未覆盖（勿当结论用）

以下断言在本次核实的两个上游源（jjui.readthedocs.io NEOGEO 页、GBAtemp 291225 全部 3 页）中找不到依据，已从正文移出：

- **「MAME 0.106~0.120 ROM 集是历史兼容窗口」** —— 源只给具体点：102177 清单基于 Mame .118，Smoker1 答「Need Mame .118 Romset」，GameBrew 写 MAME 0.119。区间是外推。
- **「microSD 根目录才扫（子目录不识别）」作为普适结论** —— 该句是主帖对 0.2.0 的描述；291225 帖 #14（Smoker1）与 612585 帖 #58（c2soft，2026-07-04）都给出非根目录的可工作布局。
- **「NeoDS 已被原教程作者评为 DS homebrew 史上最强模拟器之一」的具体措辞** —— 主帖原话是 "arguably one of the greatest emulators to ever emerge onto the DS homebrew scene"；「史上最强之一」是转译时的加码。
- **「NeoDS 与 R4iSDHC 等普通烧录卡目录行为相反」** —— 源未做这种横向对比。
- **「所有 NeoGeo 游戏在 MAME 里都支持联网对战」** —— 源未讨论 MAME 侧联机能力。

## 相关页面

- [[entities/nds-flashcard]] — NDS 烧录卡，同为复古游戏主题
- [[concepts/mame-rom-to-neods-conversion]] — NeoDS 转换原理与兼容性版本概念
- [[misc/web-gbatemp-net-threads-neods-a-guide-to-using-one-of-the-greatest-ds-emulators-291225]] — 完整主贴蒸馏

## Related

- [[journal/nds-flashcard-memories]] — NDS 世代烧录卡回忆录
