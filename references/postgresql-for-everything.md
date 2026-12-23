---
title: "PostgreSQL for Everything — Raphael Bauer"
category: references
tags:
  - postgresql
  - database
  - reference
summary: >-
  Raphael Bauer 的文章，论证 PostgreSQL 凭借稳定、易装易扩、以及可替代 Solr/Elasticsearch/MongoDB/Kafka/RabbitMQ/ClickHouse/Redis/文件系统/图数据库/中间件的 11 个场景，是简化基础设施的默认选择；统一口径是「先问 PostgreSQL 能不能做，撞到边界再上专用系统」。
sources:
  - "https://www.raphaelbauer.com/posts/postgresql-everything/"
created: 2026-08-26T00:00:00Z
updated: 2026-12-23T10:00:35Z
tier: supporting
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "对照 raphaelbauer 原文全文逐节刷新；修正两处作者归属错误与一处引语归属错误，删除无源的 30 年打磨与 RAG 表述，移入源未覆盖小节"
base_confidence: 0.86
provenance:
  extracted: 0.92
  inferred: 0.06
  ambiguous: 0.02
relationships:
  - target: "[[entities/postgresql]]"
    type: derived_from
  - target: "[[concepts/database-as-platform]]"
    type: derived_from
  - target: "[[concepts/postgres-extensions-ecosystem]]"
    type: derived_from
---

# PostgreSQL for Everything — Raphael Bauer

> 作者核心论点（结论节原话）：遇到新需求时**永远先问「PostgreSQL 能不能做到？真的需要那个闪亮的新技术 X 吗？」**——PostgreSQL 未必是一切的答案，但能回答的比你想的多得多。

本文在 Hacker News 上被讨论过，作者称帖子里有大量补充链接、实战经验和批判性意见，「非常值得一读」。

## 作者背景

- 约 **2003 年**为一个叫 **ColumbaDB** 的研究项目开始用 PostgreSQL（"Columba is no more, but PostgreSQL is still alive and kicking more than ever"）。
- 当时 MySQL 用得比 PostgreSQL 广得多，也可能更快（因为它没有实现 SQL 标准的全部特性）；但 MySQL 缺他们需要的很多能力：**全文检索、强大的索引、SQL 标准合规**。
- PostgreSQL 相比之下更像一个「真正的」数据库——像**披着开源外衣的迷你版 Oracle**。
- 那个项目里一个重要用例就是全文检索：本来可以 MySQL + Lucene / Solr 组合，但那就意味着**运行并维护两套系统**、还要同步数据；PostgreSQL 允许用全文检索插件在一个系统里做完，"It just worked and made us smile (after some tweaks of course). Simplicity."

## 三大支柱论点

### 1. Rock Solid & Stable

- 第一版 PostgreSQL 发布于 **1996 年**；数据库系统的 bug 打磨需要时间，PostgreSQL 有这个时间。
- 社区非常活跃，持续加功能**而不破坏任何旧部分**；近年加入的新能力包括 **json 文档存储、分区支持、公共表表达式（CTE）**。
- 作者的判断：PostgreSQL 老，但特性非常现代，而且每个版本都在变好。

### 2. 安装、运行、扩展都容易

| 场景 | 方案（原文） |
|---|---|
| 本地安装 | 所有主流 Linux 发行版自带；Mac 可用 brew；也可用 **PostgresApp** |
| 跑测试 | **Testcontainers**——对着与生产 100% 一致的真实 PostgreSQL 跑测试 |
| 服务器 | `apt-get install` 即可，或跑 docker 容器 |
| 云托管 | Amazon AWS / Google GCP / Microsoft Azure / ElephantSQL / CrunchyData / Timescale 等，「一键运行（并可扩展）」 |

### 3. 极简化基础设施

PostgreSQL 不只是 RDBMS，还是全文检索引擎、文档存储等，可以替掉一堆本来要单独跑的系统。

## 11 个使用场景

原文目录共 11 个替代小节，逐节核实如下。

### 场景 1：全文检索（替代 Solr / Elastic）

- 内置 `tsvector` / `tsquery` 机制是**非常好的起点**：属于 vanilla PostgreSQL、没有额外活动部件、对绝大多数场景极其好用——**从这里开始**。
- 语言无关（language agnostic），且数据与全文检索系统之间**永远不会出现同步问题**。
- 真实案例：**Contentful** 用 PostgreSQL 为用户启用全文检索；**Instacart** 同样在 Postgres 上建了现代搜索基础设施，而不是另跑一套搜索集群。
- 撑不住时（典型原因：需要更好的相关性排名 BM25，或更高扩展性）也不必离开 PostgreSQL：
  - **pg_textsearch**（Timescale / TigerData）——把 BM25 排名做成 PostgreSQL 扩展。
  - **ParadeDB / pg_search**——基于 **Tantivy** 的 Elasticsearch 级检索。
- 作者建议：先 vanilla，真正需要时再无缝切到高级技术与第三方扩展。

### 场景 2：JSON 文档存储（替代 MongoDB）

- PostgreSQL 对**存储与查询** JSON 都有出色支持，并提供 **GIN 索引**让这些操作极快。
- 真实案例：**The Guardian** 写了篇文章讲他们如何从 Mongo 切到 PostgreSQL（2018-11-30，"Bye bye Mongo, Hello Postgres"）。
- 文中链接的 jsonb 短文里有一节的标题就叫 **`jsonb is a sharp knife`**（原文锚点），即 jsonb 是一把锋利的刀，用的时候要留意——**注意这句出自那篇 jsonb 短文，不是本文作者的原话**。

### 场景 3：消息队列（替代 Kafka / RabbitMQ / SQS）

关键 SQL 特性：

```sql
SELECT .. FOR UPDATE
SELECT .. SKIP LOCKED
```

- 用这两个特性就能把一张表当队列使：既可以是**持久化**模式（cursor + 多个消费者），也可以是 **read-once** 模式。
- CrunchyData 有文章把这个概念讲得很好。
- 建议：先用 PostgreSQL 做队列系统，只有当它不再跑得动时才切到 Kafka / RabbitMQ / SQS。

### 场景 4：时序 / 分析（替代 ClickHouse）

- 扩展：**Timescale**（原文链接指向 timescaledb 仓库），让 PostgreSQL 能做（近乎）同样的事。
- 作者亲身用过并推荐；最近一次是用它存**极大量 web 分析时序数据**，落地产品是 **Privatracker**。
- 好处是可以继续用 PostgreSQL，即使高量数据也不必学、不必维护新系统。

### 场景 5：向量数据库（AI / LLM 场景）

- 原文表述：「Timescale lately released the pgvector extension, that turns your PostgreSQL into a vector database.」
- 价值在于可以继续用你已会的技术做索引与相关数据检索——这是 AI LLM 工作流的关键一环。
- Timescale 还发布了 **pgai**：包含 pgvector，另外还有一批扩展，让**索引数据、调用 LLM 模型、按相似度检索数据**变得非常简单。

### 场景 6：缓存（替代 Redis）

- 章节标题原文是 **Non-Persistent High Performance Caching**：缓存按定义可以丢数据、可从源重建。
- 秘诀是使用 **UNLOGGED 表**；甚至可以用**触发器**模拟 Redis 的自动过期。

### 场景 7：二进制 / 原始数据（替代文件系统）

- 某个客户项目要读写**大量小块二进制编码信息**，最初以为走文件系统最快；性能实测后发现**在这个用例上 PostgreSQL 比读文件系统还快**。
- 原因：PostgreSQL 非常高效地使用文件系统，并叠加了大量缓存与高效的读写策略，可以超过对文件系统的裸读写。
- 作者方案：数据用 **Flatbuffers** 序列化后存进 **blob 列**，在客户端反序列化。

### 场景 8：层次 / 树形数据（替代图数据库的树形场景）

- 层次数据可以用 SQL 递归查询管理，但**极难读、难维护、难调试**，性能也差。
- 更好的方式是 PostgreSQL 的 **LTREE 数据类型**——「不止一次帮我实现层次标签结构」，易读、易维护、极快。

### 场景 9：完整图数据库（替代 Neo4j）

- 需要真图（节点、边、属性、任意方向遍历）时，通常就有人建议加 Neo4j，随之而来的是**又一套系统、又一套备份策略、又一层数据同步**。
- **Apache AGE**（"A Graph Extension"）把 PostgreSQL 变成图数据库：它是 **Apache 软件基金会顶级项目**，实现 **openCypher**——和 Neo4j 用的是同一种查询语言。最大的好处是图查询与普通 SQL 住在同一个数据库里，可以在一条语句里组合。

```sql
SELECT * FROM cypher('my_graph', $$
 MATCH (a:Person)-[:WORKS_AT]->(c:Company)
 RETURN a.name, c.name
$$) AS (person agtype, company agtype);
```

- 建议与队列相同：先用 PostgreSQL，用 AGE 建模图（如果只是层次结构就用 LTREE），**只有真的撞到极限**才去找专用图数据库；数据留在原地，事务性、与应用其余部分一致。

### 场景 10：中间件 / 微服务替代

- 当下大多数「微服务」无非是：模型 + 从数据库取数据 + 返回 json 给客户端。
- PostgreSQL 可以**把任意查询变成 JSON 结果**，这实质上替代了你的 server middleware。
- 作者承认有 pros and cons，但认为这展示了 PostgreSQL 的能力边界；并推荐了 Lukas Eder 写的一篇非 PostgreSQL 专用、但所述做法在 PostgreSQL 上都可行的文章。

### 场景 11：游戏机（趣味）

- 有爱好者用**纯 SQL 的公共表表达式**实现了俄罗斯方块。原文态度："Crazy. And maybe not to be taken too seriously."

## 关键技术对照表

| 技术 | 用途 |
|---|---|
| `tsvector` / `tsquery` | 全文检索原语（vanilla 起点） |
| `SELECT ... FOR UPDATE` / `SKIP LOCKED` | 用表当队列 |
| `UNLOGGED` 表 | 非持久化高速缓存 |
| GIN 索引 | 让 JSON / 全文检索操作极快 |
| LTREE | 层次标签树 |
| openCypher | 图查询语言（via Apache AGE） |
| Flatbuffers | 二进制序列化（配 blob 列） |
| Timescale | 时序 / 高量分析 |
| pgvector / pgai | 向量检索 / AI 工作流 |

## 推荐延伸阅读（原文给出的链接）

- "SQL is Agile" — lucumr.pocoo.org，2012-12-29
- Stephan Schmidt on "Using SQL for Everything" — amazingcto.com/postgres-for-everything
- Hazel Bachrach，"What I Wish Someone Told Me About Postgres" — challahscript.com
- Lukas Eder，"Stop mapping stuff in your middleware, use SQL's XML or JSON operators instead" — blog.jooq.org
- CrunchyData，"Message Queuing using native PostgreSQL"
- Contentful / Instacart 两篇全文检索工程文章
- The Guardian，"Bye bye Mongo, Hello Postgres"（2018-11-30）
- Hacker News 讨论帖：news.ycombinator.com/item?id=49361279
- LinkedIn 上关于「在 PostgreSQL 上做全文检索的 pros and cons」的讨论（作者建议决定前先读）

## 源未覆盖（勿当结论用）

以下内容在原文里**找不到依据**，已从正文删除或改写，仅在此留档：

- **「Bug 被 30 年社区打磨掉」**：原文只说 "Ironing out bugs - especially in database systems - takes time. PostgreSQL had that time."，没有「30 年」这个数字。
- **「SQL is Agile — Armin Ronacher」**：原文只给了标题与链接（lucumr.pocoo.org），没有点名作者。
- **「Lukas Eder：通过 SQL JSON 运算符消除中间件」**：原文只以占位作者名 + 标题 + blog.jooq.org 链接的形式给出，未点名。
- **「What I Wish Someone Told Me About Postgres — Hazel Bachrach」**：原文以占位作者名给出，文中另一处只用了「Hazel」这个短称呼指代同站点的 jsonb 短文；全名无源。
- **「jsonb 是一把锋利的刀」是本文作者的说法**：原文只是链接到那篇 jsonb 短文的同名章节锚点。
- **「可实现 RAG 工作流，无需单独向量数据库」**：原文没有用 RAG 这个词，只说 pgai 让索引数据、调用 LLM 模型、按相似度检索变简单。
- **场景 1 的「pg_search / ParadeDB（基于 Tantivy，Elasticsearch 级）」之外的具体能力清单**（facets、snippet 等）：原文只给了定位一句话。
- **场景 6「适合 session 等临时数据」**：原文举例只说 "information like sessions and more"，未展开。

## Related

- [[entities/postgresql]]
- [[concepts/database-as-platform]]
- [[concepts/postgres-extensions-ecosystem]]
- [[skills/postgres-queue-pattern]]
