---
title: >-
  Stop hook 自动捕获 — 触发机制、kill switch 与它不读 vault 配置
category: skills
tags:
  - claude-code
  - automation
  - cli
sources:
  - "_raw/_archived/2026-10-22-stop-hook-auto-capture-and-kill-switch.md"
created: 2026-10-27T00:00:00Z
updated: 2026-10-27T00:00:00Z
summary: >-
  wiki-capture 的自动执行由 Stop hook 驱动而非 skill 自身；关闭它要设进程环境变量 WIKI_STOP_CAPTURE=false（旧拼写 HIVEMIND_CAPTURE），写进 vault 的 .env 或 ~/.obsidian-wiki/config 完全无效。
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-10-27"
base_confidence: 0.88
provenance:
  extracted: 0.85
  inferred: 0.15
relationships:
  - target: "[[concepts/claude-code-hooks-lifecycle]]"
    type: related_to
  - target: "[[skills/claude-code-settings]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/2026-10-22-stop-hook-auto-capture-and-kill-switch|2026-10-22-stop-hook-auto-capture-and-kill-switch]]"
---

# Stop hook 自动捕获 — 触发机制、kill switch 与它不读 vault 配置

> `/wiki-capture --quick` 在 session 结束时被自动叫起来，不是 skill 自己跑的。本篇记录完整触发链路、关闭方式，以及一个会白忙的坑。

## 1 · 自动执行是 `Stop` hook 驱动的，hook 只是「提议」

**现象：** session 结束时 Claude 收到一句 `Please run /wiki-capture --quick now to preserve any reusable findings before this context closes.`

**机制：** 不是 skill 自触发，是 `~/.claude/settings.json` 里注册的 `Stop` hook：

```
hooks.Stop[0] → bash .../obsidian_wiki/_data/hooks/wiki-stop-capture.sh
```

脚本读 session transcript，发现「有显著工作量」（文件编辑数 / shell 调用数）时，把一句话写进 **stderr** 并 `exit 2` —— Claude Code 把 Stop hook 的 stderr 当用户消息喂回给模型，于是这句话变成了模型收到的指令。

**关键区分：** hook **只提议，不执行**。真正跑不跑 `/wiki-capture` 仍是 skill 自己 SKILL.md 里那道 KEEP / SKIP 门在判。所以关掉 hook ≠ 禁止捕获，只是不再被提醒。

**已验证：** 本机 `hooks.Stop` 有两条 block，第一条是 `wiki-stop-capture.sh`，第二条是 `~/workspace/code/tmux-whistle/hooks/claude-code.sh`（另一个项目）。

## 2 · 关闭方式：环境变量，不是配置文件

三层，按侵入性从低到高。

### ① 单次 session

```bash
WIKI_STOP_CAPTURE=false claude
```

### ② 永久关闭但保留 hook 登记

`~/.claude/settings.json` 的 `env` 块加一行：

```json
"env": { ..., "WIKI_STOP_CAPTURE": "false" }
```

官方文档：settings.json 的 `env` "take effect no matter how `claude` was launched"，作用域 `~/.claude/settings.json` = "You, in every project"；保存文件后运行中的 session 立即生效。

### ③ 彻底摘掉 hook

从 `hooks.Stop` 数组里删掉那条 block。唯一真正不执行脚本的办法，但 `wiki-setup` 重装或框架升级可能又装回来。

**接受的取值**（hook 源码）：

```bash
case "${WIKI_STOP_CAPTURE:-${HIVEMIND_CAPTURE:-}}" in
  false|0|off|no) exit 0 ;;
esac
```

即 `false` / `0` / `off` / `no` 四个值，以及旧拼写 `HIVEMIND_CAPTURE`。

## 3 · ⚠️ 最大的坑：hook 不读 vault 配置

**症状：** 在 `~/.obsidian-wiki/config` 或 vault 的 `.env` 里写 `WIKI_STOP_CAPTURE=false`，没有任何效果。

**根因：** 通读 `wiki-stop-capture.sh` 全文 —— 它**不 `source` 任何配置文件，不读 `OBSIDIAN_VAULT_PATH`**，只用 `${VAR:-}` 直接取进程环境变量。对比同包的 `wiki-session-recap.sh`：那个**确实**读 vault 配置（它要 `OBSIDIAN_VAULT_PATH` 来定位 vault）。两个 hook 一个读配置一个不读，凭直觉会踩。

**做法：** 只能走 `settings.json` 的 `env` 块，或启动 shell 时 export。

## 4 · `HIVEMIND_CAPTURE` 曾经是空承诺

源码注释记着这段历史：

> Per-session kill switch. `wiki-setup` has always documented HIVEMIND_CAPTURE as the opt-out, **but nothing read it**, so the documented escape hatch was a no-op. WIKI_STOP_CAPTURE is the name that matches the other knobs here (WIKI_STOP_REARM_*); HIVEMIND_CAPTURE stays supported so the documented spelling keeps working.

即：`wiki-setup` 一直教用户用 `HIVEMIND_CAPTURE`，但**没有任何代码读它** —— 文档里的逃生舱是死的。后来补上了实现，并把规范名换成与同文件其他开关（`WIKI_STOP_REARM_*`）一致的 `WIKI_STOP_CAPTURE`，旧拼写保留兼容。

> [!note] 这是「文档 ≠ 实现」的典型
> 遇到框架文档里的开关，先 grep 实现里有没有人读它。

## 5 · kill switch 不占用 sentinel，所以可以临时关

**机制：** kill switch 是 `exit 0` 直接退出，**不 claim sentinel**。源码注释：

> Exits without claiming the sentinel, so unsetting it re-arms the nudge for the rest of the session.

sentinel 是一个以 `mkdir` 原子声明的**目录**，按 `session_id` 索引，作用是「一个 session 只提醒一次」，到期后可 re-arm（默认 6h 且累计 10 次新编辑）。

**推论：** 临时 `WIKI_STOP_CAPTURE=false` 关掉一轮后 `unset`，提醒会恢复，不需要重启 session。反过来，如果在 `settings.json` 里加了又删，**官方文档明确说删除不会 unset 已在运行的 session 的环境变量**，得重开 `claude` 才生效。

## 已验证的实测

- 四个取值（`false` / `0` / `off` / `no`）与旧拼写 `HIVEMIND_CAPTURE=false` 全部 exit 0
- hook 在 transcript 解析**之前**就检查 kill switch（源码 L32-43），所以被 kill 时完全不碰磁盘
- `WIKI_STOP_REARM_SECONDS` 默认 21600（6h）、`WIKI_STOP_REARM_EDITS` 默认 10
- 豁免规则：零文件编辑且 shell 命令全为只读的 session 不会被提醒（分类器保守 —— 任何无法证明只读的命令都算变更类）

## Open Questions

- 本机当前把 `WIKI_STOP_CAPTURE=false` 写进了 `settings.json` 的 `env` 块，hook 仍注册但被短路。这意味着**自动捕获已停用**，快速捕获必须手动 `/wiki-capture`。
- 其他 hook（如 `wiki-session-recap.sh`）读 vault 配置、`wiki-stop-capture.sh` 不读 —— 这种不一致是历史遗留还是有意设计，源码未说明。^[ambiguous]

## Related

- [[concepts/claude-code-hooks-lifecycle]] — claude-mem 的 6 个 hook 挂载点（同为 Claude Code hook 机制）
- [[skills/claude-code-settings]] — settings.json 的分层与 override 规则

## Sources

- [[_raw/_archived/2026-10-22-stop-hook-auto-capture-and-kill-switch|stop-hook-auto-capture-and-kill-switch]]（obsidian-wiki session，2026-10-22）
