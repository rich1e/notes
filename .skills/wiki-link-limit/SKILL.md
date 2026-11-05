---
name: wiki-link-limit
description: >
  Check the vault for markdown pages that exceed the size limits that make
  Obsidian's renderer crash. This is a PAGE-SIZE check, not a link check —
  despite the "link" in the name. Use when the user says "/wiki-link-limit",
  "check page size", "are any pages too big", "which pages exceed 1MB",
  "页面太大", "检查页面大小", "有没有超过 1MB 的页面", or after an ingest
  when they want to confirm nothing oversized landed in the vault. Reports
  HARD (>1 MB, will crash Obsidian) and SOFT (>100 KB, worth splitting) pages,
  with repair guidance. Read-only: it never edits or deletes pages.
---

# wiki-link-limit — 页面体积检查

手动触发的只读检查：扫描 vault 中的知识页，报告体积超限的页面。

**这不是链接检查。** 尽管名字里有 `link`，它检查的是**文件字节数**。任何超过 1 MB 的 markdown 都可能让 Obsidian 启动时渲染进程 OOM 白屏（机制见 `concepts/obsidian-large-markdown-renderer-oom.md`）。

## 何时使用

- 用户显式调用 `/wiki-link-limit`
- ingest 之后想确认没有超大页落地
- Obsidian 启动白屏、怀疑 vault 里有大文件
- 定期维护（和 `/wiki-lint` 一起跑）

## 检查

先解析 `OBSIDIAN_VAULT_PATH`（走 `llm-wiki/SKILL.md` 的 Config Resolution Protocol）。

**必须复用框架自己的 `iter_md`**，不要自己写目录遍历 —— 它已经排除了 `_raw` / `_archived` / `_staging` / 隐藏目录 / `.okignore` 命中的路径，手写遍历会让口径和 `wiki-lint` 产生漂移。

```bash
OBS_PY="$HOME/.local/pipx/venvs/obsidian-wiki/bin/python"
[ -x "$OBS_PY" ] || OBS_PY="python3"

"$OBS_PY" - "$OBSIDIAN_VAULT_PATH" <<'PY'
import sys
from pathlib import Path
from obsidian_wiki.vault import iter_md

vault = Path(sys.argv[1]).expanduser()
HARD, SOFT = 1024 * 1024, 100 * 1024
hard, soft = [], []
for p in iter_md(vault):
    size = p.stat().st_size
    rel = p.relative_to(vault).as_posix()
    if size > HARD:
        hard.append((size, rel))
    elif size > SOFT:
        soft.append((size, rel))

for size, rel in sorted(hard, reverse=True):
    print(f"HARD  {size/1048576:7.1f}MB  {rel}")
for size, rel in sorted(soft, reverse=True):
    print(f"SOFT  {size/1024:7.0f}KB  {rel}")
print(f"-- scanned={len(list(iter_md(vault)))} hard={len(hard)} soft={len(soft)}")
PY
```

**如果 `import obsidian_wiki` 失败**（pipx 环境不在预期路径），降级用：

```bash
find "$OBSIDIAN_VAULT_PATH" -name '*.md' -type f -size +100k \
  -not -path '*/_raw/*' -not -path '*/_archived/*' -not -path '*/_staging/*' \
  -not -path '*/_archives/*' -not -path '*/.git/*' -not -path '*/.*/*' \
  -exec wc -c {} + | sort -rn
```

并在输出里注明：降级口径不含 `.okignore` 过滤，结果可能比 `wiki-lint` 略宽。

## 输出分级

| 级别 | 阈值 | 含义 | 该做什么 |
|---|---|---|---|
| **HARD** | `> 1,048,576` 字节 | 会让 Obsidian 渲染进程 OOM、启动白屏 | 必须处理 |
| **SOFT** | `> 102,400` 字节 | 偏大，通常是「该拆成主题页」的信号 | 提示，评估是否可再拆 |

自动生成的文件（`index.md`、`log.md`、`hot.md`、`_insights.md`）命中 SOFT 属正常，注明可忽略即可。

**没有命中时明确报告 pass**，不要只说"检查完了"：

```
wiki-link-limit: PASS
scanned 567 pages — 0 hard, 0 soft
```

## 修复建议（只建议，不执行）

按「存量 / 源头 / 产出」三层：

1. **存量**：原文 gzip 成同名 `.md.gz`（Obsidian 不解析二进制），原位留一个保留 frontmatter 的小 stub —— 这样 wikilink 不断链、`.manifest.json` 引用仍有效，原文可随时 `gunzip -c` 取回。
2. **源头**：抓取类源文件保存为 `.txt` 而非 `.md`。Obsidian 把 `.txt` 当 unsupported file，即使 `showUnsupportedFiles: true` 也不会读内容。
3. **产出**：按主题拆成多个独立页 —— 拆分边界取源文档标题层级 → 源内独立模块（gitingest 的 `## File: …`）→ 概念簇。**禁止** `part-1` / `part-2` 机械切片；拆分后保留一个枢纽页用 `[[wikilink]]` 串联全部分片。

现有知识页最大只有 19 KB、均值 4–7 KB —— **一个 >1 MB 的页面本身就是「该拆成主题页」的信号**，不是正常页面。

## 不做

- **不改、不删、不移动任何页面** —— 这是只读检查。修复要用户确认后交给 `wiki-ingest` 或手工处理。
- **不写入 `index.md` / `log.md` / `hot.md` / `.manifest.json`**
- **不自行跑 `git rm` 或 gzip** —— 只报告和建议
- **不用 `_raw/` 里的体积做判断** —— `iter_md` 已经排除了它，那里的源文件大小与 Obsidian 无关
