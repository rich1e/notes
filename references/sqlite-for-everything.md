---
title: "SQLite for Everything — JoeCode"
category: references
tags:
  - persistence
  - database
  - reference
  - infrastructure-simplification
summary: >-
  JoeCode 对《PostgreSQL for Everything》的 SQLite 版平行回应（2026-08-19）：以「数据库不是一个系统，而是一个文件加一次函数调用」为轴，用 10 个替代场景论证 SQLite 在零安装、进程内调用、单文件三点上比 PostgreSQL 更极端，并诚实给出单写者上限。
sources:
  - "https://joecode.com/2026-08-19-sqlite3/"
created: 2026-08-26T00:00:00Z
updated: 2026-12-23T10:00:35Z
tier: supporting
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "对照 joecode 原文全文逐节刷新；修正替代场景数量 11 改为 10，删除几十 GB 与 PB 级等无源规模断言，补入 Litestream/LiteFS/托管方案与 rollup 等源内事实，移入源未覆盖小节"
base_confidence: 0.86
provenance:
  extracted: 0.92
  inferred: 0.06
  ambiguous: 0.02
relationships:
  - target: "[[entities/sqlite]]"
    type: derived_from
  - target: "[[concepts/database-as-platform]]"
    type: derived_from
  - target: "[[references/postgresql-for-everything]]"
    type: related_to
  - target: "[[concepts/postgres-extensions-ecosystem]]"
    type: related_to
---

# SQLite for Everything — JoeCode

> 作者核心论点（结论节原话）：**「数据库不是一个系统，它是一个文件加一次函数调用。」** PostgreSQL 把待运维系统清单砍掉一截，SQLite 把它砍到零。全文基调是自嘲式的回应——开头就声明「我擅自纠正了几处错误，主要是他本该选 SQLite 😊（这基本是个玩笑，我很爱 PostgreSQL）」。

本文是对 [[references/postgresql-for-everything]] 的 SQLite 版本平行回应，用 SQLite 而非 PostgreSQL 回答同一组「多少专用系统可被替代」的议题。

## 三大支柱

### 1. 极度稳定（Rock Solid）

- 首发：**2000 年**。作者称它是「地球上部署最广的数据库引擎，而且差距不是一点」——手机、浏览器、汽车、你坐来的飞机里都有；运行中的 SQLite 副本比其余所有数据库加起来还多。
- 测试套件 **100% branch coverage（MC/DC 标准）**，与航空电子软件同一标准；测试代码量约为库代码的 **500 倍**。
- 项目有明确的支持承诺，延伸到 **2050 年**。
- 授权：**公有领域**（不是开源）——没有 license、没有 CLA、没有署名条款、没有「拿了 C 轮融资后变心」的供应商。
- 仍在持续交付现代特性：window functions、`RETURNING`、strict tables、generated columns、`jsonb`；每个版本都是小而经过充分测试、向后兼容的改进。

### 2. 零成本安装 / 运行

- 已随每个主流 Linux 发行版打包，内置于 Python、Ruby、PHP、Go、Rust、.NET、Android、iOS，并且「此刻就在你的 Mac 上，不管你愿不愿意」。
- 测试数据库是 `:memory:`：每个测试都能在**微秒级**起一个全新库，可并行，无 Docker daemon、无端口冲突；测的和发的**是同一个编译进同一个二进制的库**。
- 想在服务器上「运行」SQLite：你已经在运行了，它随 OS 一起来。
- 缩放这一节作者特意不回避：
  - **纵向**：现代 NVMe 盘 + 128GB 内存的机器，在「数据库往返是一次函数调用而不是一次网络跳转」的前提下能扛住惊人的流量——没有连接池、没有 TLS 握手、没有 pgbouncer，纳秒而不是毫秒。
  - **复制与备份**：**Litestream** 把 WAL 持续流到 S3；**LiteFS** 给分布式读。两者都是小的单二进制。
  - **托管**：Turso、Cloudflare D1、rqlite 等可以卖你一个带控制面板的 SQLite。

### 3. 极简化基础设施（且更极端）

进程内函数调用 vs 网络跳转：

- Redis `GET` 走 localhost：**约 100 微秒**。
- SQLite 对着热页缓存做点查询：**约 1 微秒**。
- 原文的落点：「你不是为了变慢才移除一个依赖，你是移除依赖的同时变快了，因为最快的网络调用就是那次函数调用。」Redis 本身很优秀，但它是一个独立进程、一个独立故障模式、一份独立内存预算、一件要单独加固的东西、一条独立账单。

## 10 个替代场景（对应原文目录）

### 1. 替代 Solr / Elastic：全文检索（FTS5）

内置 **FTS5**：tokenizer、前缀查询、短语查询、`NEAR`、布尔运算符、自定义 **BM25** 排名、`snippet` / `highlight` 结果渲染函数。

两点值得欣赏：

1. **没有同步问题，因为根本没有第二个系统**——搜索索引与数据在同一个事务里更新，「by definition, forever」；你遇到过的每一次「搜索索引为什么过期」事故，根因都是你不需要的架构。
2. **快得让人意外**：Simon Willison 的 **Datasette** 对多 GB 的 SQLite 文件跑带刷选（faceted）的全文搜索，在小 VM 上免费、毫秒返回。

诚实的边界：FTS5 不会做多语言分析链，也不会跨 40 个节点做分布式分片——「你有 40 个节点吗？也没有。」

### 2. 替代 MongoDB：JSON 支持

- JSON 函数内置，`->` 与 `->>` 运算符按预期工作；**3.45 起有 `jsonb`**（二进制表示，省掉每次访问的重新解析）。
- 容易被忽略的一点：**可以索引到 JSON 内部**——从 JSON path 建生成列、给生成列建索引，就得到「schema 里并不存在的字段」的快速查找。schemaless 写入 + 有索引的读取，一个文件。
- 作者还提到有篇文章讲一家大型出版物关掉 Mongo；并补一句「从来没人写过反向的那篇文章」。

### 3. 替代 Kafka / RabbitMQ：队列

```sql
BEGIN IMMEDIATE;
UPDATE jobs SET status = 'running', worker = ?
WHERE id = (SELECT id FROM jobs WHERE status = 'pending'
            ORDER BY id LIMIT 1)
RETURNING *;
COMMIT;
```

- `BEGIN IMMEDIATE` 提前拿写锁，`RETURNING` 把认领到的行交还给你，事务保证**恰好一个 worker** 拿到它。
- WAL 模式下读者永不阻塞，所以查队列深度的仪表盘不会跟 worker 抢。
- **诚实的局限**：SQLite 是单写者；没有 `SKIP LOCKED`，因为「没什么可 skip 的」。并发消费者在写锁上串行化；如果入队速率真的到**每秒数万**，你会感觉到。
- 与 PostgreSQL 版论证的差别：那一版里队列是「你数据库里的一张表」，这一版里队列是「你数据库里的一张表，而且这张表还在你的应用进程里」——消息从不离开这台机器，没有 broker、没有 consumer group rebalance、没有「为什么 deploy 时分区分配变了」。
- 建议：先用 SQLite 做队列，等它跑不动时你手里就有**真实数字**而不是感觉，再去买 Kafka。

### 4. 替代 ClickHouse：时序数据

原文坦承「这里没有 TimescaleDB」，并给出务实替代：

- **按文件分区**：一库 per 天 / 周 / 租户。存档 = `mv`，删旧数据 = `rm`（常量时间，不 vacuum）；跨库查询 = `ATTACH` + `UNION ALL` 视图。「粗糙，但极其有效」。
- **rollup 表**：由触发器或与插入同一段代码路径写入——「你本来也要建连续聚合」。
- **批写**：一事务、一万行 insert、一 fsync；普通硬件上每秒几十万行，因为路径里没有网络协议。
- **需要列式时**：把 **DuckDB** 直接指向你的 SQLite 文件，它原生可读，得到向量化 OLAP，无 ETL。
- 边界：专用系统确实很棒，如果你在每秒摄入一百万个点就该去用它们；多数人说「时序」其实是一天几百万行，「那对 SSD 上的一个文件来说是个星期二」。

### 5. 替代向量数据库（AI 工作流）

**`sqlite-vec`**：单文件、零依赖的扩展，用 C 写，SQLite 能跑的地方它就能跑（包括通过 WASM 在浏览器里），向量存在普通表里。

作者认为这是 SQLite 的**不公平优势**：嵌入向量、源文档、元数据、全文索引都在同一个文件里，于是 hybrid search 是**一条 JOIN**，而不是跨三个服务、三种一致性模型的分布式查询——按租户、按日期、按关键词、按向量相似度过滤可以在一条语句里事务性地完成。更关键的是：**整个 RAG 索引就是一个文件**，可以邮件发、可以打进 Docker 镜像、可以带到离线的笔记本上。

### 6. 替代 Redis：缓存

按愿意牺牲多少持久性来选：

```sql
PRAGMA journal_mode = WAL;
PRAGMA synchronous = OFF;  -- it's a cache, live a little
```

或者干脆不落盘用 `:memory:`，或 `PRAGMA temp_store = MEMORY`，或用 `file:cache?mode=memory&cache=shared` 让多个连接共享一个内存库。

过期就是一列加一个定时 `DELETE ... WHERE expires_at < unixepoch()`——「这本来就是 Redis 在替你做的事，只是更远，而且它还有一套你得去读的淘汰策略」。

### 7. 替代文件系统：小 blob 存储

SQLite 官方基准 **《35% Faster Than The Filesystem》**：大约 100KB 以下的 blob，SQLite 读写比磁盘上的独立文件快，并且额外省约 20% 空间。原因是文件系统对每个条目收一次 `open()`、一次 `close()`、一次目录遍历，SQLite 只收一个已打开的文件句柄加一次 B-tree seek。

附带收益：多 blob 原子更新、崩溃无部分写、无文件名转义 bug、无「目录里 400 万条目」问题、无「rsync 因 inode 数量跑六小时」、备份就是一个文件。SQLite 团队自己说 SQLite 是更好的 `fopen()`，而且「这是设计目标，不是玩笑」。详见 [[concepts/sqlite-as-file-format]]。

### 8. 替代图数据库（层次 / 图）

- 递归 CTE 完整支持，官方文档在这个问题上的技术写作是该领域最好的之一；closure table、materialized path、adjacency list 都好用。
- **没有 LTREE**，所以 materialized path 是「TEXT 列 + GLOB 索引」，没那么优雅但差不多快。
- 真图用 **simple-graph**：几百行 SQL 在普通 SQLite 表上实现属性图（节点、边、遍历）。
- 原则：你的图大概一万个节点，一万个节点放得进 L3 cache。你不需要 Neo4j，你需要的是「一个索引和一杯咖啡」。

### 9. 替代微服务

- `json_object()` + `json_group_array()` 把任意查询变成 JSON，序列化层消失。
- 但 SQLite 比原论证更进一步：因为它跑在你的进程里，微服务不是被存储过程替代，而是**被一次函数调用替代**——没有要部署的服务、没有 health check、没有重试逻辑、没有熔断器、没有要关联的分布式 trace、没有被网络抖动主导的 p99。
- **Datasette** 是这个思路的终点：指向一个 SQLite 文件，就得到 JSON API、Web UI、刷选搜索和插件生态，**无需写代码**；Litestream 负责持久性——「两个二进制加一个文件，就是一个生产级数据服务」。
- 作者承认 pros and cons 都不为零，但「这个行业里纯粹为了在查询前面加一次网络跳转而存在的服务，并不少」。

### 10. 彩蛋：替代 PS5

SQLite 官方文档里有一个用递归公共表表达式写的 **Mandelbrot 集渲染器**，写在手册里，作为查询语法示例，「写得很随意」。此外还有人在纯 SQLite CTE 里实现了 Conway 生命游戏、数独求解器、迷宫生成器；有一个棋类引擎；有人把 Doom 的火焰效果跑在一条查询里。作者态度：「大概不该当真。但你得尊重一个官方文档里含分形的数据库。」

## SQLite vs PostgreSQL 的位置

| 维度 | SQLite | PostgreSQL |
|---|---|---|
| 部署模型 | 嵌入库，进程内函数调用 | 独立 daemon，网络连接 |
| 写并发 | 单写者；WAL 模式下读者不阻塞 | 多并发写者 |
| 扩展生态 | 轻量扩展（sqlite-vec / FTS5） | 丰富扩展（[[concepts/postgres-extensions-ecosystem\|pgvector/AGE/TimescaleDB]]）|
| 测试便利性 | `:memory:`，微秒级，无 Docker | Testcontainers，对着真实 DB |
| 缩放上限 | 单写者、单机（作者原话："One writer, one machine"） | — |
| 迁移路径 | 撞到单写者 / 单机天花板 → 去拿 PostgreSQL | — |

两者不对立，是连续谱：SQLite → PostgreSQL → 专用系统，按真实瓶颈逐步升级。作者的收尾：「是的，有天花板——一个写者、一台机器。撞到时你会知道，然后去拿 PostgreSQL，那会是个好日子，因为它意味着有人在用你的东西。」

## 源未覆盖（勿当结论用）

以下内容在本次核实的源（joecode 原文）里**找不到依据**，已从正文删除或改写，仅在此留档：

- **「11 个替代场景」**：原文目录里是 **10 个**替代小节（全文检索 / JSON / 队列 / 时序 / 向量 / 缓存 / 文件系统 / 图 / 微服务 / PS5），加上 Intro、Rock Solid、Easy to Run、Simplifies Your IT Setup、Conclusion 五个非替代小节。原页把 PS5 拆成「10–11」是错的。
- **「缩放上限：单机，几十 GB 实战」**：原文只说纵向（NVMe + 128GB 内存）「能扛住惊人的流量」，以及天花板是「一个写者、一台机器」，没有给几十 GB 这个量级。
- **「PostgreSQL 多机，PB 级可行」**：原文没有给 PostgreSQL 的规模上限。
- **「遇到单机瓶颈 → 分布式」**：原文只说撞到天花板就去拿 PostgreSQL，没有「分布式」这一层。
- **「SQLite 版队列比 PostgreSQL SKIP LOCKED 模式更简单但并发上限更低」**：原文只对比了「队列在数据库里」与「队列在数据库里且在进程里」，没有与 [[skills/postgres-queue-pattern]] 做复杂度对比。
- **「地球上部署量最大的数据库，没有之一」这个说法原文有，但「没有之一」的绝对化措辞**已按原文改为「by a margin that isn't close」；原页的「26 年工程打磨」是 2000→2026 的算术，原文只给了首发年份。
- **「已预装在 … macOS」**：原文说「sitting on your Mac right now」，未列 macOS 为「预装在每个主流 Linux 发行版」那一串里。

## 相关

- [[entities/sqlite]]
- [[concepts/database-as-platform]]
- [[references/postgresql-for-everything]]
- [[skills/sqlite-queue-pattern]]
- [[concepts/sqlite-as-file-format]]
