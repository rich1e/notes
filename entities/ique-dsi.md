---

title: iQue DSi（神游 DSi）
category: entities
tags: [nintendo, handheld, game, ique]
sources: ["buckets/books/DSiSoftware.pdf"]
created: 2026-07-01T00:00:00Z
updated: 2026-10-27T00:00:00Z
summary: 神游科技（iQue）发行的中国版 Nintendo DSi，型号 TWL-001(CHN)，双摄像头、触摸屏、Wi-Fi、内置软件齐全。
base_confidence: 0.67
lifecycle: draft
lifecycle_changed: "2026-07-01"
tier: core
provenance:
  extracted: 0.85
  inferred: 0.10
  ambiguous: 0.05
relationships:
  - target: "[[skills/ique-ds-download-play]]"
    type: related_to
---

# iQue DSi（神游 DSi）

iQue DSi 是 Nintendo DSi 的中国本地化版本，由**神游科技（中国）有限公司**生产和销售，型号 **TWL-001(CHN)**，品牌名 **iQue**，©2009 Nintendo。

## 基本信息

| 项目 | 内容 |
|---|---|
| 厂商 | 神游科技（中国）有限公司 |
| 总部 | 苏州工业园区金鸡湖大道1355号国际科技园B203 |
| 客服热线 | 86-512-62883599 |
| 官网 | www.iQue.com |
| 型号 | TWL-001(CHN) |
| 对应品牌 | iQue |

## 硬件特性

- **双屏幕**：上屏幕（显示相册、信息）+ 下触摸屏（主操作界面）
- **触摸屏操作**：点触（轻点）、滑动
- **双摄像头**：内置相机（对着自己）/ 外置相机（对外）切换，按 ✕ 键
- **麦克风**：内置，可录音最多 10 秒每条；支持声音变换效果
- **无线连接**：支持 802.11b/g，可开关；飞机上须关闭
- **SD 卡槽**：支持 SD 卡存储照片、音乐（AAC 格式）、软件数据
- **手写笔**：可收入主机内置槽

## 主要按键

| 按键 | 功能 |
|---|---|
| L + R + START | 开机时进入触摸屏校准 |
| SELECT + 音量 | 游戏中调节屏幕亮度 |
| POWER（长按）| 关机 |
| L/R 键（相机模式）| 拍照 |
| ✕ 键 | 内外相机切换 |
| ① 键 | 返回 DSi 菜单 |
| ✓ 键 | 操作键显示/隐藏 |

## 内置软件

详见 [[references/ique-dsi-menu-software]]。

| 软件 | 说明 |
|---|---|
| [[entities/nintendo-wansui|任天狗狗]] | 电子宠物互动，最多5只 |
| [[skills/ique-dsi-camera|iQue DSi趣照]] | 11种趣味相机 + 相册管理 |
| [[skills/ique-dsi-sound|iQue DSi趣音]] | 麦克风录音 + SD 卡 AAC 播放 |
| [[references/ique-dsi-shop|iQue DSi商店]] | 在线购买软件，使用 iQue 点数 |
| iQue DS下载游戏 | 1台 DS 对多台 DSi 无线广播游戏 |
| [[skills/pictochat|PictoChat（涂鸦聊天）]] | 最多16人无线绘图聊天 |

## 主机设置结构

见 [[references/ique-dsi-system-settings]]。设置分4页：
- 设置1：软件管理、无线连接、亮度调节
- 设置2：用户信息、日期、时间、闹钟
- 设置3：亲子管理（见 [[skills/ique-dsi-parental-control]]）、触摸屏校准、麦克风测试、互联网
- 设置4：主机更新、主机初始化

## Wi-Fi 连接

见 [[skills/ique-dsi-wifi-setup]]。支持：
- AOSS 一键自动设置（Buffalo 路由器）
- 搜索无线接入点手动配置
- Nintendo Wi-Fi USB Connector
- WPS 按键/PIN 码连接（高级设置，连接4~6）
- 手动设置（SSID/密码/IP/DNS 等）

网络名词解释见 [[references/ique-dsi-wifi-glossary]]。

## 照片数据说明

- iQue DSi 相机拍摄的照片带有**缩略图**，传输给第三方后缩略图可能被编辑
- SD 卡存储时，PC 编辑或移动文件后，照片将无法在 iQue DSi 中显示或玩转
- SD 卡最多保存 3000 张照片

## 主机初始化警告

初始化将删除：已购软件数据、录制声音数据、音乐文件喜爱设置、鹦鹉记住的声音。**一旦初始化，数据无法恢复。**

## Related

- [[skills/ique-ds-download-play]] — iQue DS 下载游戏操作指南

## Sources

- `buckets/books/DSiSoftware.pdf`（个人层文件，不在知识层扫描范围）
