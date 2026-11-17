---
description: 把当前对话中的发现提炼成 wiki 页面
---

调用 `wiki-capture` skill，把本次会话里值得长期留存的内容写入 vault（要提炼，不要贴对话原文）。

参数：$ARGUMENTS

参数为空走完整模式；传 `--quick` 则快速落一份 `_raw/` 草稿，等下次 ingest 再正式成页。
