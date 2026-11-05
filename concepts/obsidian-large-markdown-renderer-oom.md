---
title: >-
  Obsidian 超大 markdown 触发渲染进程 OOM
category: concepts
tags: [debugging, markdown, performance, vault-health]
sources:
  - conversation:2026-11-05
created: 2026-11-05T07:25:00Z
updated: 2026-11-05T07:25:00Z
summary: >-
  vault 内单个 markdown ≳2MB 时，Obsidian 渲染进程会把正文以 UTF-16 字符串切片反复驻留，JS 堆涨到 3.4–3.6GB 后渲染帧被销毁，表现为启动白屏。
provenance:
  extracted: 0.85
  inferred: 0.13
  ambiguous: 0.02
base_confidence: 0.62
lifecycle: draft
lifecycle_changed: 2026-11-05
---

# Obsidian 超大 markdown 触发渲染进程 OOM

vault 里只要存在一个 ≳2MB 的 `.md`，Obsidian 启动加载该 vault 时就可能渲染进程内存耗尽，窗口全白且不恢复。

## What It Is

**现象**：Obsidian 启动后窗口只剩一个空白标题栏——没有文件树、没有标签页、没有正文，也不会自行恢复。等价表现是渲染进程直接消失（进程表里只剩主进程和辅助进程）。

主进程日志会留下两组信号：

```
Mark-Compact (reduce) 3594.9 (3602.6) -> 3594.9 (3601.4) MB ... last resort; GC in old space requested
Error sending from webFrameMain: Error: Render frame was disposed before WebFrameMain could be accessed
```

`last resort` 说明 V8 已经在堆上限做最后一搏，`Render frame was disposed` 说明渲染帧随即被销毁。

## How It Works

**内存去向**。用 V8 的 `--trace-gc-object-stats` 抓单次启动的对象统计，最后一次 GC 时堆总量 3557.5MB，其中：

| 对象类型 | 占用 | 对象数 |
|---|---|---|
| `SEQ_TWO_BYTE_STRING_TYPE` | **3511.8 MB** | 4454 |
| 其中 ≥1MB 的字符串 | ~3.4 GB | **481** |
| 其余所有类型合计 | < 30 MB | — |

即：几乎全部内存是几百个 **UTF-16 大字符串**（非 Latin1，中文/多字节内容才会以两字节存储）。抽样快照里的内容就是 vault 内超大 md 的正文——某 gitingest 抓取的仓库转储、某个 14MB 的项目代码树。

**为什么会累积**。这些大字符串被 `sliced string`（V8 的子串视图）持有。对一个大字符串做 `slice` / `substring` / 正则匹配 / 按行切分时，V8 不会复制内容，而是创建一个指向父串的切片；只要切片活着，**整个父串就无法回收**。于是「读大文件 → 反复切分 → 保留切片」在初始化阶段线性堆高。

**阈值实测**（同一 vault，90 秒观察窗口）：

| 条件 | 结果 |
|---|---|
| 含 5 个 ≥2MB 的 md（最大 14.4MB） | 堆涨到 3.4–3.6GB，渲染帧销毁 |
| 移出这 5 个后（最大 md 降到 892KB） | **0 次 last-resort**，2-byte 字符串回到 41MB 基线 |
| 只移出最大的那一个（14.4MB） | 仍崩 → 不是单文件，是「存在任一超大文件」 |

安全上限落在 **892KB（安全）–2.08MB（必爆）** 之间，实务上按 **单 md ≤ 1MB** 把握。

**排除项**（都实测过，避免重复踩坑）：

- **不是 Obsidian 版本回归**。回退到 1.14.5 的 asar 复测，同样冲到 3.47GB。
- **不是插件**。社区插件全关、核心插件全关，仍然崩。
- **`userIgnoreFilters` 无效**。它只影响文件树与图谱的*显示*，不阻止 Obsidian 读取文件内容——把 `_raw/` 加进忽略列表并不能避免这个 OOM。
- **`.obsidian/` 里的 Git 冲突标记与崩溃无关**。那批标记在首次提交前就在磁盘上，早于本次问题存在。

**诊断手法**（可复现）：

```bash
# 1. 看对象类型分布
Obsidian <vault> --js-flags="--trace-gc-object-stats"

# 2. 堆上限附近抓快照（V8 13.8 已移除 --heapsnapshot-near-heap-limit）
Obsidian <vault> --js-flags="--max-old-space-size=900 --heap-snapshot-on-oom --heap-snapshot-string-limit=3000"

# 3. 判定必须长跑
#    短跑（20–30s）会把「还没爆」误判成「已修复」，用 90s + grep 'last resort' 计数
```

注意 `--js-flags` 会作用于所有 V8 进程，所以换 `--max-old-space-size` 能验证「是不是 OOM」，但不能定位分配者。

## When to Use

按「存量 / 源头 / 产出」三层处理，优先级从高到低：

1. **存量清理（立刻生效）**——把超限 md 原文 gzip 成同名 `.md.gz`（Obsidian 不解析二进制），原位留一个保留 frontmatter 的小 stub。这样 wikilink 不断链、`.manifest.json` 引用仍有效，原文也可随时 `gunzip -c` 取回。实测 29.3MB → 7.1MB。
2. **源头规避（对新内容）**——抓取类源文件保存为 `.txt` 而非 `.md`。Obsidian 把 `.txt` 当作 unsupported file：即使 `showUnsupportedFiles: true` 让它在文件树里出现，也不会读内容、不进搜索索引、不进链接解析。实测 8 个 ≥1MB 的 txt 放进 vault，90 秒 0 次 last-resort。
3. **产出约束（对 ingest）**——让 `wiki-ingest` 在写页面阶段就控制体积：单页硬上限 1MB、目标 ≤100KB，超限时**按主题拆成多个独立页**（而不是 `part-1`/`part-2` 机械切片），并保留一个枢纽页用 wikilink 串联分片。

判断依据可以复用：现有知识页最大只有 19KB、均值 4–7KB，**一个 >1MB 的页面本身就是「该拆成主题页」的信号**，而不是一个正常页面。

## Related

- [[concepts/obsidian-wiki-vault-structure]] — vault 的目录与文件约定，`_raw/` 的定位
- [[entities/obsidian-wiki-framework]] — 本 vault 使用的框架本体
- [[skills/wiki-ingest]] — 产出侧约束要改的对象
