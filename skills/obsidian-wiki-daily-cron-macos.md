---
title: >-
  Obsidian Wiki daily cron 安装（macOS launchd）
category: skills
tags: [obsidian-wiki, launchd, workflow, claude-code]
sources:
  - conversation:2026-08-05
  - obsidian_wiki/_data/scripts/daily-update.sh (VAULT_ID L59-62, MANIFEST L68, stale 计数 L70-120)
  - obsidian_wiki/_data/hooks/wiki-session-recap.sh (WIKI_RECAP_MAX_WORDS L19)
created: 2026-08-05T02:40:00Z
updated: 2026-10-22T03:10:00Z
summary: >-
  用 launchd 给 obsidian-wiki 装每日维护定时任务的完整流程与关键机制：改 LaunchAgents 副本而非 repo 模板、RunAtLoad 补跑语义、bootstrap 取代废弃的 load、幂等 zshrc 提醒、改时间需 bootout+bootstrap 重载。另含两个实测坑：state id 按路径字符串 hash 会产生重复目录，OBSIDIAN_VAULT_PATH 必须是绝对路径否则 launchd 下探测器永远读不到 manifest。
provenance:
  extracted: 0.9
  inferred: 0.1
  ambiguous: 0.0
base_confidence: 0.92
lifecycle: reviewed
lifecycle_changed: "2026-10-22"
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.7"
relationships:
  - target: "[[skills/obsidian-wiki-memory-surface-gotchas]]"
    type: related_to
  - target: "[[skills/hybrid-vault-lint-metric-interpretation]]"
    type: related_to
---

# Obsidian Wiki daily cron 安装（macOS launchd）

给 [[concepts/obsidian-wiki-vault-structure|obsidian-wiki]] 装 `/daily-update` 定时任务用的是 **macOS launchd（LaunchAgent）**，不是 crontab。`daily-update` skill 的 Setup Mode 已封装大部分步骤，本页记录实机跑通时的关键机制与易错点。

## 完整流程（Setup Mode）

1. **验证三脚本存在**（在 `$OBSIDIAN_WIKI_REPO/scripts/`）：`daily-update.sh`、`com.obsidian-wiki.daily-update.plist`、`wiki-notify.sh`。repo 由 pipx 装在 `.../site-packages/obsidian_wiki/_data`。
2. **生成 plist 到 `~/Library/LaunchAgents/`**：用 `sed` 把模板里的 `OBSIDIAN_WIKI_REPO` 占位符替换成真实 repo 绝对路径，写到 LaunchAgents。
3. **加载**：`launchctl bootstrap gui/$(id -u) <plist>`。
4. **（可选）终端提醒**：把 `source .../wiki-notify.sh` 追加进 `~/.zshrc`。
5. **手动跑一次** `daily-update.sh` 初始化 state。

## 关键机制与易错点

### 1. 改的是 LaunchAgents 副本，不是 repo 模板 ^[inferred]

plist 模板在 pipx 装的 repo 里（只读心态对待，且升级会被覆盖）。安装时 `sed` 出一份**独立副本**放 `~/Library/LaunchAgents/`。**后续任何修改（改时间、翻 flag）都改这份副本**，不动 repo 模板——launchd 只认 LaunchAgents 里的这份。

### 2. `RunAtLoad` 决定错过的运行是否补跑

模板默认 `RunAtLoad` 为 `<false/>`——严格只在 `StartCalendarInterval` 指定的时刻（笔记本必须醒着）运行。改成 `<true/>` 后，**每次 load/登录时若上次错过就补跑一次**。对笔记本用户更实用（睡眠错过 9AM 不会白等一天）。

代价：`RunAtLoad=true` 时，**每次 `bootstrap`（加载/重载）都会立即触发一次脚本运行**。这不是 bug——脚本内部判断 wiki 新鲜就直接 up-to-date 退出，无副作用。

### 3. 用 `bootstrap` / `bootout`，别用废弃的 `load` / `unload`

现代 launchctl 语法：

```bash
UID_NUM=$(id -u)
# 加载
launchctl bootstrap "gui/$UID_NUM" ~/Library/LaunchAgents/com.obsidian-wiki.daily-update.plist
# 卸载
launchctl bootout "gui/$UID_NUM/com.obsidian-wiki.daily-update"
```

旧的 `launchctl load/unload` 已废弃、在新版 macOS 上时有静默失败。脚本里可以「先 bootstrap，失败再 fallback 到 legacy load」保险。

### 4. 改时间 = 编辑 plist + bootout 后 bootstrap 重载

launchd **不会热重载**磁盘上的 plist；改完必须卸了再装：

```bash
PLIST=~/Library/LaunchAgents/com.obsidian-wiki.daily-update.plist
# 改 StartCalendarInterval 里的 Hour/Minute（例：9:00 → 10:30）
perl -0pi -e 's{(<key>Hour</key>\s*<integer>)9(</integer>\s*<key>Minute</key>\s*<integer>)0(</integer>)}{${1}10${2}30${3}}' "$PLIST"
plutil -lint "$PLIST"                                    # 改完必 lint，plist 语法错会静默不跑
launchctl bootout "gui/$(id -u)/com.obsidian-wiki.daily-update" 2>/dev/null
launchctl bootstrap "gui/$(id -u)" "$PLIST"
```

`Hour`/`Minute` 都是 `<integer>`，`StartCalendarInterval` 只给 Hour+Minute 就是「每天该时刻」。

### 5. zshrc 提醒钩子要幂等、只读、静默

`wiki-notify.sh` 每次开终端都执行，所以设计成：**只读 state**、**>20h（72000s）陈旧才打印**、否则静默 `return`。追加进 `~/.zshrc` 前**先 `grep -qF "wiki-notify.sh"` 判重**，避免重复 source。

### 6. state 按 vault 路径 hash 隔离 —— 但 hash 的是**字符串本身**

state 存 `~/.obsidian-wiki/state/<vault-id>/`，`vault-id` 是 vault 路径的 md5 前 8 位（本 vault = `3fc31535`）。三个文件：`.last_update`（epoch）、`.pending_delta`（stale 源数）、`.vault_path`。多 vault 各自独立，提醒钩子遍历所有 state 目录。

**坑：hash 的是路径字符串，不是规范化后的绝对路径。**

```bash
VAULT_ID=$(echo "$OBSIDIAN_VAULT_PATH" | md5sum | cut -c1-8)   # 注意 echo 会补一个换行
```

于是同一台机器上同一个 vault 可以有**多个** state 目录 —— 本机实测攒了 3 个：

| id | `.vault_path` | 说明 |
|---|---|---|
| `3fc31535` | `/Users/rich1e/workspace/code/notes` | 绝对路径（脚本 `echo` 补换行后的哈希） |
| `b3a5b32c` | `/Users/rich1e/workspace/code/notes` | 同一路径但哈希不同 —— 字符串少了个换行 |
| `8cf8463b` | `.` | 配置里写的是相对路径 |

**后果：** 装了 `wiki-notify.sh` 终端提醒后，它会对着早已废弃的 state 目录报「陈旧」；而 `.pending_delta` 的连续性也断了。

**做法：** 全局 config 的 `OBSIDIAN_VAULT_PATH` **必须写绝对路径**，并清掉同一 vault 的历史 state 目录。

### 7. `OBSIDIAN_VAULT_PATH` 写相对路径 → launchd 下探测器永远读不到 manifest

**行为：** 日志里天天是 `[wiki-daily] Wiki is up to date`，但实际上 manifest 根本没被打开过 —— 探测器从未工作。

**机制：** `daily-update.sh` 里

```bash
MANIFEST="$OBSIDIAN_VAULT_PATH/.manifest.json"
if [ -f "$MANIFEST" ]; then ... fi     # ← 相对路径
```

> [!note] 这里刻意用 POSIX 单括号 `[ ]`，脚本里其实是 bash 的双括号写法
> `lint.py:255` 的 wikilink 正则**不剥离代码块**，bash 的双括号写法会被当成 wikilink 报成断链（本次实测 39 条 wiki 层"断链"里有 17 条是这类假阳性）。写进 wiki 的 shell 片段请用单括号形式，详见 [[skills/hybrid-vault-lint-metric-interpretation]]。

launchd 启动的 job **没有 WorkingDirectory**，CWD 是 `/`。配置里 `OBSIDIAN_VAULT_PATH="."` 时，`MANIFEST` 解析成 `./.manifest.json`，在 `/` 下不存在 → `if` 不成立 → `stale_count` 恒为 0 → 永远 "up to date"。

**做法：** config 里写绝对路径。

**实测（2026-10-22 修复后）：**

```
$ cd / && bash .../daily-update.sh
[wiki-daily] Wiki is up to date. State: /Users/rich1e/.obsidian-wiki/state/3fc31535
```

探测器对 `last_updated` 的回拨**确实敏感**（用同一段逻辑模拟）：

| `manifest.last_updated` | 报出的 stale 源数 |
|---|---|
| 当前值 | 0 |
| 回拨 30 天 | 13 |
| 回拨 300 天 | 62 |

### 8. `manifest.last_updated` 没有任何代码写 —— 探测器基准会漂

**机制：** `daily-update.sh` 的 stale 计数以 `manifest.last_updated` 为基准（mtime 晚于它就算 stale）。但**全包内没有任何代码写这个字段** —— `cache-update` / `memory sync` 都不碰它，只有手写 manifest 的 ingest 步骤会顺手更新。

**后果：** 每次 ingest 后，所有刚摄入的源因为 mtime 晚于 `last_updated` 而被误报成 stale。

**做法：** 每次 ingest 后手工推进该字段（或等上游修）。本 vault 2026-10-22 已推进到 `2026-10-22T03:03:51Z`，并在 `.manifest.json` 的 `notes` 里记了原因。

### 9. cron 只做「探测」，不做任何维护

`daily-update.sh` 的全部行为是：算 id → 写 state → 数 stale 源 → 打印一行。**它不刷新 `index.md`、不更新 `hot.md`、不跑 `wiki-lint`、不碰任何页面。**

完整的 7 步维护（index 刷新、hot.md 更新、每周 lint、impl-validator、log、报告）在 **`/daily-update` skill** 里，需要 agent 驱动。判据：state 目录里**有没有 `.last_lint`** —— 本机 2026-10-22 之前一直没有，说明那条路从未跑过，`log.md` 里的 lint 记录全是手工跑的。

## 验证

- `launchctl list | grep obsidian` → 第二列 `0` = 上次运行成功
- 日志：`/tmp/obsidian-wiki-daily.log`（stdout）+ `.err`（stderr）
- 模拟开终端确认提醒静默：`(source .../wiki-notify.sh)` 在 wiki 新鲜时应无输出
- **确认探测器真的在工作**（而不是被 §7 的路径问题短路掉）：`cd / && bash .../daily-update.sh` —— launchd 的 CWD 就是 `/`，从这里跑能出 "up to date" 才说明 manifest 被读到了
- **确认 state id 唯一**：`ls ~/.obsidian-wiki/state/` —— 同一个 vault 只应有一个目录
- **确认 lint 周期真的跑过**：`ls ~/.obsidian-wiki/state/*/.last_lint` —— 存在才说明 `/daily-update` 的 Step 4a 执行过

## 卸载

```bash
launchctl bootout "gui/$(id -u)/com.obsidian-wiki.daily-update"
rm ~/Library/LaunchAgents/com.obsidian-wiki.daily-update.plist
# 再从 ~/.zshrc 删掉 wiki-notify.sh 那两行
```

## Related

- [[concepts/obsidian-wiki-vault-structure]] — 被维护的 vault 结构与系统文件
- [[skills/claude-code-settings]] — macOS 下 launchd/托管配置的同类部署思路
- [[skills/wiki-token-threshold-mechanics]] — 另一条 wiki 运维洞察（同属框架运维类 skill）
- [[skills/obsidian-wiki-memory-surface-gotchas]] — memory surface 的另外几条陷阱（doctor drift / hot.md 数据丢失 / 线程只取前 7 条）
- [[skills/hybrid-vault-lint-metric-interpretation]] — 读 lint 与 cron 指标前先分层
