---
title: "obsidian-wiki memory surface 运维陷阱 — doctor 漂移误报与 hot.md 数据丢失"
category: skills
tags:
  - vault-health
  - cli
  - debugging
  - tools
sources:
  - _raw/_archived/2026-10-20-obsidian-wiki-doctor-and-memory-gotchas.md
  - obsidian_wiki/memory.py (rebuild_index, L599-623)
  - obsidian_wiki/cli.py (doctor memory-surface check, L858-901)
created: 2026-10-20T00:00:00Z
updated: 2026-10-20T00:00:00Z
summary: "doctor 报的 index drift 对嵌套页是永不收敛的误报(比的是链接文本而非规范路径,判据应看 changed);memory sync 会清空迁移前 hot.md 的手写 Active Threads 且不承接进 todos.md。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-10-20"
base_confidence: 0.78
provenance:
  extracted: 0.8
  inferred: 0.18
  ambiguous: 0.02
relationships:
  - target: "[[skills/wiki-token-threshold-mechanics]]"
    type: related_to
  - target: "[[concepts/obsidian-wiki-vault-structure]]"
    type: related_to
  - target: "[[entities/obsidian-wiki-framework]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/2026-10-20-obsidian-wiki-doctor-and-memory-gotchas|2026-10-20-obsidian-wiki-doctor-and-memory-gotchas]]"
---

# obsidian-wiki memory surface 运维陷阱

> `doctor` 报的 `index drift` 在含嵌套页的 vault 上是**永不收敛的误报** —— 它每次都会重现,而 `sync` 已经无事可做。同时,首次跑 `memory sync` 会**静默丢弃**迁移前 `hot.md` 里的手写线索。

两条陷阱同属 `memory surface`(`index.md` / `log.md` / `hot.md` / `_meta/` 表)这一层,都由一次 `doctor` 暴露。已安装版本 `obsidian-wiki 2026.10.2` 实测于一个 1429 文件的 vault。

## doctor 的 `index drift` 对嵌套页是结构性误报

**行为:** `obsidian-wiki doctor` 报 `⚠️ memory-surface: index drift +0/-5` 并提示跑 `memory sync`。但 sync 跑完是**零 diff**,再跑 doctor 警告原样重现。

**机制:** 漂移度量用了两套互不兼容的标识做集合差(`memory.py:599-613`):

```python
listed = set()                                  # index.md 里"写出来的"链接文本
for heading, body in sections.items():
    listed.add(match.group(1).strip())          # ← 链接文本,如 "RxJS"

current = {page.path[:-3] for page in pages}    # 扫描出的规范相对路径
removed = tuple(sorted(listed - current))       # ← 嵌套页必然对不上
```

`index.md` 对嵌套页使用 **Obsidian 最短路径 wikilink**(裸名 `RxJS`),而 `current` 是规范相对路径(`buckets/work-experience/max-optics/RxJS`)。两者对**任何嵌套页**都不相等,于是每次都被算进 `removed`。实测的 5 条误报中 4 条来自 `buckets/work-experience/max-optics/` 下的嵌套页,第 5 条是图片 embed 路径少一个下划线(`2023-07-26Wednesday`)—— Obsidian 按 basename 解析,仍能显示,不构成真坏链 `^[inferred]`。

"index 是否需要重写"的权威信号是 `changed`,不是 `added` / `removed`:

```python
changed = text != existing   # ← 这个才是判据
```

实测该 vault `changed = False`,即 `index.md` 已是生成器会写出的样子。`cli.py:866-870` 的 doctor 判据用了 drift 而非 `changed`,所以警告恒定触发。

**做法:** 判断 index 是否真需要修,不要信 doctor 的 drift 数字,直接问 `changed`:

```python
from pathlib import Path
from obsidian_wiki import memory as m
v = Path("/path/to/vault")
r = m.rebuild_index(v, write=False, lock=False, force=True)
r.changed        # False = index 已是最新,drift 数字是噪声
r.removed        # 具体条目:按 basename 找得到 .md = 最短路径误报,找不到 = 真断链
```

旁证:`sync` 之后 `git diff --stat index.md` 为空。

这与 [[skills/wiki-token-threshold-mechanics]] 是同一类误报 —— 那里是 token footprint 拿全量总和比阈值,这里是 drift 拿链接文本比规范路径。**两者都是"指标口径"而非"实际损坏"的问题,不要重复排查。**

---

## `memory sync` 会清空迁移前 hot.md 的手写 Active Threads

**问题:** 对**迁移前格式**的 vault 跑 `memory sync`,新版 memory surface 会重建 `hot.md`。手写的 `## Active Threads` 段被整体丢弃,替换成 `*No open threads.*`,而新建的 `_meta/todos.md` 是**空表** —— 旧线索没有被承接过去。

**机制:** 新版 `hot.md` 是**生成物**,`## Recent Activity` / `## Active Threads` / `## Flagged Contradictions` 三段每次 rebuild 覆写。手写内容只有 `## Key Takeaways` 一段能存活(生成器明确保留它)。迁移逻辑把旧 `hot.md` 整体当作可覆写生成物,**没有"把手写线索搬到 `todos.md`"的迁移步骤**。

丢失面是**部分**的:`## Recent Activity` 的细节不丢,它们都还在 `log.md` 里,新 `hot.md` 只是自动摘取最近几条。真正丢的只有**手写的 Active Threads**。

**做法:** 同步前用 git 留底(它是唯一可靠的还原点),同步后把线索逐条搬进 `todos.md`:

```bash
# 同步前留底
git -C "$OBSIDIAN_VAULT_PATH" diff hot.md

# 逐条恢复,带 origin 标注来源
obsidian-wiki memory todo add "<线索原文>" --origin "hot.md <日期> <事件>"
```

恢复后 `hot.md` 的 `## Active Threads` 会自动显示这些条目(带 ID / status / touched),且 30 天不动会被报 stale,不会静默烂掉。

**实测:** `hot.md` 从 12778 bytes 缩到 1128 bytes,`git diff` 显示 21 行删除 / 13 行新增,被删的含 4 条手写线索。`_meta/profile.md` 与 `_meta/todos.md` 迁移后均为仅含表头的空表。用 `memory todo add` 恢复后 `hot.md` 正确重现。

**恢复后必须核对线索是否已被完成** —— 手写线索记录的是"当时的下一步",而 vault 在那之后可能已经做掉了。恢复前先查 synthesis 目录里对应的 `A × B` 页是否已存在,否则会把已完成的事重新挂成待办。

> [!warning] 危险信号
> `_meta/.memory-adopted`(带 `adopted:` 时间戳)的存在说明迁移**已经发生过**。对已采用的 vault 再跑 sync 不会二次丢失,**只有首次迁移有风险**。若该文件存在而 `hot.md` 仍是旧格式,说明迁移被跳过了 —— 此时手工跑 sync **才是危险动作**,应先把旧 `hot.md` 的手写段落抄进 `todos.md`。

## Related
- [[skills/vault-audit-pitfalls|审计本 vault 的三个陷阱]] — 同类:指标口径错了而数字看着精确
- [[skills/obsidian-wiki-trust-ledger|信任账本]] — 漂移基线 vs 晋级闸门

- [[skills/wiki-token-threshold-mechanics]] —— 同类"指标口径误报",假警报的识别方法可直接借用
- [[concepts/obsidian-wiki-vault-structure]] —— `hot.md` / `_meta/todos.md` 在结构中的位置与职责边界
- [[entities/obsidian-wiki-framework]] —— 框架本体
- [[skills/wiki-lint]] —— 同一维护层的另一个 skill

## Sources

- [[_raw/_archived/2026-10-20-obsidian-wiki-doctor-and-memory-gotchas|本次会话捕获的原始发现]]