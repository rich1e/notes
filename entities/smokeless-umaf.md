---

title: Smokeless_UMAF
category: entity
tags: [smokeless-umaf, bios, uefi, alienware, undervolt-protection]
relationships:
  - target: "[[synthesis/research-throttlestop-alienware-thermals]]"
    type: related_to

summary: UEFI 启动工具：从 U 盘引导后用自带 FormBrowser 替换 BIOS 原生 FormBrowser，暴露被 OEM 砍掉的隐藏 BIOS 菜单（主打 AMD PBS / AMD CBS 与 AMD Overclocking，Intel 支持程度较低）；菜单只在从 U 盘启动的那一次开机里可访问。
sources:
  - https://notebooktalk.net/topic/2310-m16r1m18r1-smokeless-umaf-bios-options
  - https://www.techpowerup.com/forums/threads/how-to-unlock-alienware-m16-r1-undervolt-for-throttlestop.319229/
created: 2026-08-23
updated: 2026-12-23T09:26:09Z
base_confidence: 0.72
lifecycle: reviewed
lifecycle_reason: "以 Smokeless_UMAF 上游 README（2026-12-23 读取）与仓库数字事实为主干重写；社区用法取 notebooktalk 线程（2024-05-15）与 techpowerup 线程 Wayback 2024-11-05 快照；删除源不支持的 Project UMAF / Secure Boot / Backup dump / setup var 断言"
lifecycle_changed: "2026-12-23"
provenance:
  extracted: 0.85
  inferred: 0.1
  ambiguous: 0.05

---
# Smokeless_UMAF

## 身份（上游 README，2026-12-23 读取）

- **类型**：UEFI 启动工具（Loader + UI 两个组件，UI 基于标准 edk2 package 构建）
- **能做什么**：访问并修改隐藏 BIOS 设置 —— 覆盖**大多数 AMD 笔记本、掌机（含 Steam Deck）、BIOS 菜单被精简的 OEM 预装机**，以及**程度较低的 Intel 设备**（原文 "to a lesser degree intel devices"）
- **主打菜单**：AMD PBS / AMD CBS，以及可能存在的 AMD Overclocking 子菜单（Aod_Setup）
- **原理**：AMD PBS / CBS 与 AMD Overclocking 无论厂商都会导出自己的 HII 数据库，加载后即可访问这些菜单
- **机制**：从 U 盘启动时 Loader 会 unregister 现有的 BIOS FormBrowser 并加载自定义的，**为这一次开机**提供新界面
- **代价**：这些菜单**只在从 U 盘启动的那一次开机里可访问**（README："The only drawback of this method is that you need to boot from USB to accessed these menus"）
- **下载**：仓库内 `UniversalAMDFormBrowser.zip`（README 的 Download 段）
- **仓库状态**：仓库名 `Smokeless_UMAF`（GitHub repo id 514438596），2509★ / 165 forks / 1 open issue / 默认分支 `main` / 创建于 2022-07-16 / 最近推送 2026-11-29（as of 2026-12-23）
- **许可**：仓库无 license 声明（GitHub API `license: None`，as of 2026-12-23）
- **上游自述**：README 写明「this is a backup of the original project」
- **支持渠道**：Isle of Zen Discord（README 给出，#help-n-support）

## 用法（上游 README）

1. 解压到 FAT32 U 盘根目录
2. 从 U 盘启动 → 加载自定义 BIOS UI
3. 进 **Device Manager** → AMD PBS / CBS 出现在那里
4. 改完一路按 esc 直到提示保存

AMI BIOS 上除 AMD PBS / CBS 外还会显示 **"Setup"**（常规 BIOS），README 提示这里的修改可能不会被保存。

README 点名的可用选项：

- **RAM 超频 + 时序**：Picasso / Renoir "U" / Lucienne "U" APU 到 3200 MHz，Renoir "H" 到 4400 MHz，Steam Deck 也可用；Rembrandt 或 CZN HX/HS 可能通过 AMD Overclocking 菜单实现，但预期会失败
- **UMA buffer size**：所有 APU，可改 "Vram" 容量
- **FCLK Control**：Renoir "H" 可用，Steam Deck / CZN / Rembrandt 可能可用
- **AMD Overclocking menu**：菜单出现时里面多数设置应可用

## 风险与已知问题（上游 README）

- **免责声明**：作者不承担任何损坏责任；「Think twice before committing any change」「These are real bios settings treat them as such」「Not Every option visible works or should be used」，BETA 版尤其
- **变砖风险**：改设置可能导致设备变砖；多数选项 BIOS clear 可恢复，部分 dangerous settings 需要正经 reflash —— 「Be sure to have a method to recover your device if things go wrong」
- **Dangerous settings**：P0State Vid；某些 APU（常见于解锁的 5000 系列）的 Curve Optimizer（README 说这些在 Windows 下用 UXTU 也能做）
- **Dell 已知问题**：有 Dell 用户报告用完后原生 BIOS 不再加载。修复：启动工具 → BootManager → 删除 **Misc Option**（bug 产生的多余项）；README 说正式修复待推送
- **不支持**：Onexplayer / AOKZOE / AYANEO 的 6000 系列（Rembrandt）版本

## 在 Alienware HX 上的社区实测（2024）

- notebooktalk 线程「M16R1/M18R1 Smokeless UMAF Bios Options」（Naberius，2024-05-15）：用 Smokeless UMAF 打开 M16 R1 / M18 R1 的 Intel 隐藏菜单并逐项记录路径与建议值，详见 [[alienware-bios-undervolt-unlock]]
- UnderVolt Protection 选项只在 BIOS **1.12.1 及更早**的菜单里出现，之后菜单项消失；作者称「We probably need to use grubx64 from here out to change this value」^[ambiguous]
- techpowerup 线程（2024-02，Wayback 2024-11-05 快照）：unclewebb 确认「视频里那个 advanced menu 就是你要进的」，禁掉 UnderVolt Protection 后开机 FIVR 里不再出现该项

## 源未覆盖（勿当结论用）

- 「基于 AMD Project UMAF（Universal Motherboard Access Framework）、由社区移植 Intel 平台」——上游 README 没有这个说法；README 只说 Intel 设备支持程度较低，下载包名为 `UniversalAMDFormBrowser`
- 「Secure Boot 必须关闭」「解锁属官方允许的 OEM 维护操作 / TPM 风险」——两个源均无
- 「Backup 功能可把原 dump 存到 U 盘」——README 无 backup / dump 功能描述
- 「仅修改 setup var，不动 boot block、不动 ME」——README 无此表述
- grubx64 + setup_var 绕过菜单：只有 notebooktalk 一句 "probably"，无操作细节 ^[ambiguous]

## 相关 wiki 页面

- [[throttlestop-alienware-thermals]]
- [[alienware-bios-undervolt-unlock]]
- [[throttlestop]]

## Related

- [[synthesis/research-throttlestop-alienware-thermals|Research Throttlestop Alienware Thermals]] — shares #alienware (synthesis)
