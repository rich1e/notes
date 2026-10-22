---
title: "obsidian-wiki memory surface 运维陷阱 — doctor 漂移误报、hot.md 数据丢失、线程只取前 7 条"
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
  - obsidian_wiki/memory.py (render_hot L1043 / build_recap L1120-1190)
  - obsidian_wiki/_data/hooks/wiki-session-recap.sh (RECAP_MAX_WORDS L19)
created: 2026-10-20T00:00:00Z
updated: 2026-10-22T03:10:00Z
summary: "doctor 报的 index drift 对嵌套页是永不收敛的误报(比的是链接文本而非规范路径,判据应看 changed);memory sync 会清空迁移前 hot.md 的手写 Active Threads 且不承接进 todos.md;memory hot 的 Active Threads 永远取 ID 最小的 7 条 open todo,新线程被饿死;recap 超 350 词会截塌 markdown 结构并优先杀掉「最近活动」段。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-10-22"
base_confidence: 0.85
provenance:
  extracted: 0.85
  inferred: 0.13
  ambiguous: 0.02
relationships:
  - target: "[[skills/wiki-token-threshold-mechanics]]"
    type: related_to
  - target: "[[concepts/obsidian-wiki-vault-structure]]"
    type: related_to
  - target: "[[entities/obsidian-wiki-framework]]"
    type: related_to
  - target: "[[skills/hybrid-vault-lint-metric-interpretation]]"
    type: related_to
  - target: "[[skills/obsidian-wiki-daily-cron-macos]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/2026-10-20-obsidian-wiki-doctor-and-memory-gotchas|2026-10-20-obsidian-wiki-doctor-and-memory-gotchas]]"
---

# obsidian-wiki memory surface 运维陷阱

> `doctor` 报的 `index drift` 在含嵌套页的 vault 上是**永不收敛的误报** —— 它每次都会重现,而 `sync` 已经无事可做。同时,首次跑 `memory sync` 会**静默丢弃**迁移前 `hot.md` 里的手写线索。另有两处发生在更下游:生成的 `hot.md` 里「当前在做什么」永远停在最老的 7 条线程,以及 hook 注入的 recap 一超预算就把结构截塌。

四条陷阱同属 `memory surface`(`index.md` / `log.md` / `hot.md` / `_meta/` 表)这一层。已安装版本 `obsidian-wiki 2026.10.2` 实测于本 vault(约 1460 文件)。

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

## 3 · `memory hot` 的 Active Threads 永远只显示最老的 7 条

**行为:** `hot.md` 的 `## Active Threads` 段固定只有 7 行,且永远是 **ID 最小的 7 条** open todo。本 vault open 的 11 条(t5–t15)里,t12 之后永远不出现 —— 包括刚开的最新线程。

**机制:** 三步叠加成一个语义错配。

1. `load_todos()`(`memory.py:807`)解析 `_meta/todos.md` 的 markdown 表格,**按文件行序**返回,不排序。
2. `render_todos()`(`memory.py:828`)写回时 `sorted(key=(status 顺序, 数字 ID))`;而 `_next_todo_id()`(`memory.py:838`)永远发 `max+1`,所以**新 todo 必然追加在表尾**。
3. `render_hot()`(`memory.py:1043`)取前 N:

```python
threads = [t for t in load_todos(vault) if t.status == "open"][:thread_limit]
# thread_limit = DEFAULT_ACTIVE_THREADS = 7
```

行序 = ID 升序 = 创建时间升序,于是「取前 7 个」取到的是**最老的 7 条**,新加的永远排在第 8 位以后被切掉。

> **关键观察:** 新鲜度信息就在旁边 —— `todos.md` 有 `Touched` 列,记录线程最后一次被触碰的时间,而**没有任何一处读它来排序**。错配的本质是「拿行序冒充优先级」。

**做法:**

- **治本**(要动 pipx 包,升级即丢):`memory.py:1043` 与 `build_recap` **两处同时**改成 `sorted(key=lambda t: t.touched, reverse=True)`。只改前者不够 —— recap 的尾部截断(见下一节)照样先杀新线程。
- **零改动的泄压阀**:`memory todo done` 关掉旧线程,open 集合变小,新的自然落进窗口。代价是丢掉可能仍然有效的线程 —— 本 vault 的 t5–t11 全是 2026-10-20/21 的未完成验证项。
- **不要**手改 `_meta/todos.md` 插队:`render_todos()` 下次被调用就重排回 ID 升序。

**实测:** 2026-10-22,open = t5…t15(11 条),hot.md 的 Active Threads 恒为 t5–t11,`memory hot` 报 `7 thread(s)`。

---

## 4 · recap 超 350 词会把 markdown 结构截塌,并优先杀掉「最近活动」段

**行为:** hook 注入的 recap 一旦超过 350 词,输出塌成**一整行无格式文本**,`## Open threads` / `## Recent vault activity` 的标题消失,而且「最近活动」段整个不见。

**机制:** 两处独立。

**(a) 截断方式会摧毁 markdown 结构。** `wiki-session-recap.sh:19` 用 `RECAP_MAX_WORDS="${WIKI_RECAP_MAX_WORDS:-350}"`;`build_recap` 的截断是:

```python
if word_count(text) > max_words:
    words = text.split()
    text = " ".join(words[:max_words]) + " …\n"
```

`" ".join(...)` **把换行全换成空格** —— 标题、列表结构一起没了。

**(b) 截断从尾部开始 = 先杀「最新」。** 段落顺序是「profile 事实 → open threads → recent activity」,activity 在**最后**,所以它第一个被砍;threads 按 ID 升序(上一节),尾部就是 ID 最大的、最新鲜的那些。

**实测**(本 vault,2026-10-22,`memory recap --project notes`):

| cap | 可见线程 | activity 段 | 输出形态 |
|---|---|---|---|
| **350(现状)** | t5–t15 全在 | ✅ | 正常多行 |
| 300 | 全在 | ❌ 整段消失 | **塌成一行** |
| 250 | 丢 t14/t15 | ❌ | 塌成一行 |
| 200 | 丢 t11–t15 | ❌ | 塌成一行 |

**做法:**

- **治本**(改 pipx 包):截断改成**按段丢弃**而不是 join 切片,保住 markdown 结构;线程顺序按 `touched` 倒序。
- **零改动的配置杠杆**:hook 命令行加 `WIKI_RECAP_MAX_WORDS=600` 环境变量即可 —— hook 直接读这个变量,不必改框架。代价是每次 session 注入多约 250 词。
- **日常自律:线程文本别写太长。** 本 vault 11 条线程占 220 词,而 3 条 profile 事实 + 5 条 activity 只占约 118 词 —— **threads 才是预算的大头**。

**已缓解(2026-10-22):** 把 t13/t14/t15 三条从 56 词压到 28 词,recap 从 338 词降到 **307 词**,余量 43 词。

---

## Related
- [[skills/vault-audit-pitfalls|审计本 vault 的三个陷阱]] — 同类:指标口径错了而数字看着精确
- [[skills/obsidian-wiki-trust-ledger|信任账本]] — 漂移基线 vs 晋级闸门

- [[skills/hybrid-vault-lint-metric-interpretation]] —— 同一根因的另一半:指标必须先对齐到正确的页面集
- [[skills/manifest-delta-accounting-traps]] —— 同属"框架契约与直觉不一致",字段语义要先查源码
- [[skills/obsidian-wiki-daily-cron-macos]] —— cron 侧的同类问题:state id 与「有新源了吗」探测器
- [[skills/wiki-token-threshold-mechanics]] —— 同类"指标口径误报",假警报的识别方法可直接借用
- [[concepts/obsidian-wiki-vault-structure]] —— `hot.md` / `_meta/todos.md` 在结构中的位置与职责边界
- [[entities/obsidian-wiki-framework]] —— 框架本体
- [[skills/wiki-lint]] —— 同一维护层的另一个 skill

## Sources

- [[_raw/_archived/2026-10-20-obsidian-wiki-doctor-and-memory-gotchas|本次会话捕获的原始发现]]