---
title: "obsidian-wiki 运维陷阱:doctor 漂移误报与 memory sync 的 hot.md 数据丢失"
category: skills
tags:
  - markdown
  - cli
  - tools
summary: "doctor 的 index drift 对嵌套页是永不收敛的误报;memory sync 会清空迁移前 hot.md 的手写 Active Threads 且不承接。"
tier: supporting
related: []
extends: null
contradicts: null
superseded_by: null
capture_source: claude-session
project: "obsidian-wiki"
base_confidence: 0.8
lifecycle: draft
lifecycle_changed: 2026-10-20
provenance:
  extracted: 0.8
  inferred: 0.2
sources:
  - "obsidian-wiki session (2026-10-20)"
---

# obsidian-wiki 运维陷阱

两条在同一个 vault(1429 页)上确认的运维陷阱,都由一次 `obsidian-wiki doctor` 触发。
一条是**永不收敛的误报**(每次 doctor 都会重现),另一条是**真实的数据丢失**。

## doctor 的 `index drift` 对嵌套页是结构性误报

**Behavior:** `obsidian-wiki doctor` 报 `⚠️ memory-surface: index drift +0/-5`,提示跑
`obsidian-wiki memory sync`。但 sync 跑完是**零 diff**,再跑 doctor 警告原样重现,永远
不会消失。

**Explanation:** 漂移度量的口径错了。`memory.py` 的 `rebuild_index()` 用两套不同的
标识做集合差:

```python
# memory.py:599-613
listed = set()                                  # index.md 里"写出来的"链接文本
for heading, body in sections.items():
    ...
    listed.add(match.group(1).strip())          # ← 链接文本,如 "RxJS"

current = {page.path[:-3] for page in pages}    # 扫描出的规范相对路径
added   = tuple(sorted(current - listed))
removed = tuple(sorted(listed - current))       # ← 嵌套页必然对不上
```

`index.md` 对嵌套页用的是 **Obsidian 最短路径 wikilink**(裸名 `RxJS`),而 `current`
是规范相对路径(`buckets/work-experience/max-optics/RxJS`)。两者对**任何嵌套页**都
不相等,于是每次都被算成 `removed`。本例中 4 条误报全部来自
`buckets/work-experience/max-optics/` 下的嵌套页,第 5 条是图片 embed 路径少一个下划线
(`2023-07-26Wednesday`,Obsidian 按 basename 解析仍能显示,不构成真坏链)。

真正的"index 是否需要重写"信号是 `changed`,不是 `added`/`removed`:

```python
changed = text != existing   # ← 这个才是权威判据
```

本例中 `changed = False`,即 `index.md` 已是生成器会写出的样子。`cli.py:866-870` 的
doctor 判据用了 drift 而非 `changed`,所以警告恒定触发。

**Workaround / Pattern:** 判定 index 是否真的需要修,不要信 doctor 的 drift 数字,直接问
`changed`:

```python
from pathlib import Path
from obsidian_wiki import memory as m
v = Path("/path/to/vault")
r = m.rebuild_index(v, write=False, lock=False, force=True)
r.changed        # False = index 已是最新,drift 数字是噪声
r.removed        # 列出具体条目,便于判断是嵌套页误报还是真坏链
```

补充判据:`removed` 里的条目若能在 vault 中按 basename 找到对应 `.md`,就是最短路径
误报;找不到才是真断链。`sync` 之后 `git diff --stat index.md` 为空,同样可作旁证。

**Confirmed by:** 直接读 `memory.py:599-623` 与 `cli.py:858-901` 源码 + 在 1429 页
vault 上跑 `rebuild_index(write=False)` 得到 `changed=False`、`removed` 恰为那 5 条;
连续两次 `memory sync` 后 `diff` 均为空。

**Notes:** 这是已安装版本 `obsidian-wiki 2026.10.2` 的行为。若上游哪天把判据从 drift
换成 `changed`,该警告会自行消失;在此之前每次 doctor 都会看到它,不必重复排查。

---

## `memory sync` 会清空迁移前 hot.md 的手写 Active Threads

**Problem:** 对**迁移前格式**的 vault 跑 `obsidian-wiki memory sync`,新版 memory
surface 会重建 `hot.md`。手写的 `## Active Threads` 段被整体丢弃,替换成
`*No open threads.*`,而新建的 `_meta/todos.md` 是**空表**——旧线索没有被承接过去。

**Root cause:** 新版 `hot.md` 是**生成物**,`## Recent Activity` / `## Active Threads` /
`## Flagged Contradictions` 三段每次 rebuild 覆写。手写内容只有
`## Key Takeaways` 一段能存活(生成器明确保留它)。迁移逻辑把旧 `hot.md` 整体当作可
覆写的生成物,没有任何"把手写线索搬到 `todos.md`"的迁移步骤。

丢失面是**部分**的:`## Recent Activity` 的细节不丢,它们都还在 `log.md` 里(本例
204KB),新 `hot.md` 只是自动摘取最近 3 条。真正丢的只有**手写的 Active Threads**。

**Fix:** 同步前先 `git diff` 看 `hot.md` 会被改什么;同步后把手写线索逐条搬进
`todos.md`:

```bash
# 迁移前先留底(git 是唯一可靠的还原点)
git -C "$OBSIDIAN_VAULT_PATH" diff hot.md

# 逐条恢复,带 origin 标注来源
obsidian-wiki memory todo add "<线索原文>" --origin "hot.md <日期> <事件>"
```

恢复后 `hot.md` 的 `## Active Threads` 会自动显示这些条目(带 ID/status/touched),
且 30 天不动会被报 stale,不会静默烂掉。

**Confirmed by:** 本例 `hot.md` 从 12778 bytes 缩到 1128 bytes,`git diff` 显示 21 行
删除 / 13 行新增;被删的含 4 条手写线索(Agent Teams 簇深化、DESIGN.md 校准回路、
确定性哲学的子系统全集、dayfold 图文混排编辑器 5 页集群)。`_meta/profile.md` 与
`_meta/todos.md` 迁移后均为仅含表头的空表。用 `memory todo add` 恢复为 `t1`–`t4` 后,
`hot.md` 的 Active Threads 段正确重现这 4 条。

**Notes:** 迁移产物还包括 `_meta/.memory-adopted`(带 `adopted:` 时间戳的采用标记)。
它的存在说明迁移**已经发生过**——对已采用的 vault 再跑 sync 不会二次丢失,只有首次
迁移有风险。若 vault 里存在这个文件且 `hot.md` 是旧格式,说明迁移被跳过了,此时手工
跑 sync **才是危险动作**,应先把旧 `hot.md` 的手写段落抄进 `todos.md`。