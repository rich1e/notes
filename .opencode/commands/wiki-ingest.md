---
description: 把 URL、文件、目录或 _raw 草稿摄入 wiki
---

调用 `wiki-ingest` skill 摄入下面这个来源（URL / 文件路径 / 目录 / `_raw/` 里的草稿）：

$ARGUMENTS

若上面为空，先问我要摄入什么。写入完成后记得刷新 `index.md`、`log.md`、`hot.md`、`.manifest.json`，并跑 `qmd update && qmd embed`。
