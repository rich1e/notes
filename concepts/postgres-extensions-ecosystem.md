---
title: PostgreSQL 扩展生态全景
category: concepts
tags:
  - postgresql
  - extensions
  - database
  - ecosystem
summary: >-
  PostgreSQL 核心扩展生态总览（2026-12-23 对照上游源刷新）：pgvector（HNSW/IVFFlat + 6 种距离算子）、pgai（Timescale/Tiger Data 出品的 AI 扩展）、TimescaleDB（超表 + columnstore + 连续聚合）、Apache AGE（openCypher 图）、LTREE（层次树）、pg_textsearch 与 ParadeDB/pg_search（BM25 全文检索）——把一个 RDBMS 扩展成多模型数据平台。
sources:
  - "https://www.raphaelbauer.com/posts/postgresql-everything/"
  - "https://github.com/pgvector/pgvector"
  - "https://github.com/timescale/timescaledb"
  - "https://github.com/apache/age"
created: 2026-08-26T00:00:00Z
updated: 2026-12-23T10:00:35Z
tier: reference
lifecycle: verified
lifecycle_changed: "2026-12-23"
lifecycle_reason: "对照 raphaelbauer 文章与 pgvector / timescaledb / age 三个仓库 README 逐条刷新；删除 PostGIS 行、Supabase/Neon 标配、1 亿向量阈值、ParadeDB BM25 SQL、LTREE 操作符示例等无源断言并移入源未覆盖小节"
base_confidence: 0.86
provenance:
  extracted: 0.90
  inferred: 0.08
  ambiguous: 0.02
relationships:
  - target: "[[entities/postgresql]]"
    type: extends
  - target: "[[concepts/database-as-platform]]"
    type: uses
---

# PostgreSQL 扩展生态全景

> PostgreSQL 的护城河不只是核心功能，而是**扩展生态**：通过 `CREATE EXTENSION` 按需加载能力，把一个 RDBMS 变成多模型数据平台。本页每条断言都对照四个上游源核实过（2026-12-23）。

## 快速对照表

| 扩展 | 场景 | 源里点名的替代对象 | 源里的状态描述 |
|---|---|---|---|
| **pgvector** | 向量 / 相似度检索 | 独立向量数据库（AI LLM 工作流） | 支持 Postgres 15+，README 版本 v1.0.0 |
| **pgai** | 索引数据 + 调用 LLM 模型 + 相似度检索 | 独立 AI 中间层 | Timescale / Tiger Data 出品，文章称「最近发布」 |
| **TimescaleDB** | 时序 / 实时分析 | ClickHouse | 仓库最新 release 2.32.3（2026-12-10） |
| **Apache AGE** | 图数据库 / openCypher | Neo4j | Apache 顶级项目，release v1.8.0（PG18） |
| **LTREE** | 层次 / 树形标签 | 递归 CTE（文章称其难读难维护） | PostgreSQL 自带数据类型 |
| **pg_textsearch** | 全文检索 BM25 排名 | 原生 `tsvector` 之外的排名需求 | Timescale / Tiger Data 出品 |
| **ParadeDB / pg_search** | Elasticsearch 级全文检索 | Elasticsearch | 基于 Tantivy |

## 各扩展详解

### pgvector — 向量检索

```sql
-- 每个数据库启用一次
CREATE EXTENSION vector;

-- 向量列（示例用 3 维；README 的 Getting Started 用 vector(3)）
CREATE TABLE items (id bigserial PRIMARY KEY, embedding vector(3));

-- 按 L2 距离取最近邻
SELECT * FROM items ORDER BY embedding <-> '[3,1,2]' LIMIT 5;

-- 余弦相似度 = 1 - 余弦距离
SELECT 1 - (embedding <=> '[3,1,2]') AS cosine_similarity FROM items;
```

**距离算子（README 明确列出 6 个）**

| 算子 | 含义 |
|---|---|
| `<->` | L2 距离 |
| `<#>` | 内积（返回**负**内积，因为 Postgres 只支持 ASC 索引扫描） |
| `<=>` | 余弦距离 |
| `<+>` | L1 距离 |
| `<~>` | Hamming 距离（二进制向量） |
| `<%>` | Jaccard 距离（二进制向量） |

**索引**：默认做**精确**最近邻搜索（完美 recall）。加索引后变成近似最近邻（ANN），用 recall 换速度，且加索引后同一查询的结果会变。

- **HNSW**：多层图，查询性能更好，但构建更慢、更吃内存。
- **IVFFlat**：把向量分进若干 list，只搜最接近的子集；构建更快、更省内存，查询的 speed-recall 权衡更差。

```sql
-- 余弦距离的 IVFFlat 索引
CREATE INDEX ON items USING ivfflat (embedding vector_cosine_ops) WITH (lists = 100);
```

IVFFlat 的三条 recall 经验（README 原话）：① 先灌数据再建索引；② lists 取 `rows / 1000`（≤100 万行）或 `sqrt(rows)`（>100 万行）；③ 查询时设 probes（默认 `sqrt(lists)`，越大 recall 越好、越慢）。

**维度上限**：`vector` 索引最多 2,000 维，`halfvec` 4,000 维，`bit` 64,000 维；存储层面 `vector` 最多 16,000 维，每个向量占 `4 * dimensions + 8` 字节。

**性能要点**

- 向量已归一化（README 举例 OpenAI embeddings）时，用内积 `<#>` 性能最好。
- 批量导入用 `COPY ... WITH (FORMAT BINARY)`，**先导数据后建索引**。
- 生产环境用 `CREATE INDEX CONCURRENTLY` 避免阻塞写入。
- Hybrid search：与 Postgres 原生全文检索组合，用 Reciprocal Rank Fusion 或 cross-encoder 融合结果。
- 缩放：小工作集用 `halfvec` + binary quantization（配 re-ranking）；纵向加内存 / CPU / 存储；横向用只读副本，或 Citus / PgDog 做分片。

**仓库事实（2026-12-23 实测）**：24,098 stars / 1,444 forks，默认分支 `master`，最近推送 2026-12-23，许可证字段为 NOASSERTION。

### pgai — AI 工作流集成

- Timescale（现 Tiger Data）出品；文章称其「包含 pgvector，另外还有一批扩展」，让索引数据、调用 LLM 模型、按相似度检索都变简单。
- TimescaleDB 仓库 README 的 Tiger Cloud 能力清单里写明：向量能力由 `pgvector` + `pgvectorscale` 提供，`pgai` 负责「在你的数据上创建向量嵌入并执行 LLM 推理」。
- 文章把它放在「PostgreSQL 作为 AI 工作流的向量数据库」一节，定位是让已有 Postgres 直接承担 AI 工作流，不必单上向量数据库。

### TimescaleDB — 时序与实时分析

```sql
-- 当前 README 的写法：建表时直接声明为 hypertable
CREATE TABLE sensor_data (
    time TIMESTAMPTZ NOT NULL,
    sensor_id TEXT NOT NULL,
    temperature DOUBLE PRECISION
) WITH (
    tsdb.hypertable
);

-- 连续聚合（与普通物化视图的区别：可增量刷新）
CREATE MATERIALIZED VIEW sensor_data_hourly
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 hour', time) AS hour,
    sensor_id,
    AVG(temperature) AS avg_temp
FROM sensor_data
GROUP BY hour, sensor_id;

-- 刷新策略：只处理新增/变更数据
SELECT add_continuous_aggregate_policy(
    'sensor_data_hourly',
    start_offset => INTERVAL '3 hours',
    end_offset   => INTERVAL '1 hour',
    schedule_interval => INTERVAL '1 hour'
);
```

**机制（README 原文要点）**

- 自动按时间把数据切成 **chunks**，查询只扫相关时间范围与列。
- **columnstore**：列式存储，README 称典型压缩率 90%+，并带来向量化查询；插入时可用 `SET timescaledb.enable_direct_compress_insert = on` 直接写 columnstore，再用 `convert_to_columnstore(ch, recompress := true)` 整理顺序。
- `time_bucket()` 是时序聚合的基础函数。
- 连续聚合与普通 PostgreSQL 物化视图的差别：普通物化视图无法增量物化，每次刷新都要从头重建。
- 其他能力：数据保留策略、bottomless 分层存储到 Amazon S3、Skipscan（README 示例中把「每传感器最新一条」的查询从 5 秒以上降到 100ms 以内）。

**仓库事实（2026-12-23 实测）**：24,001 stars / 1,200 forks，默认分支 `main`，最近推送 2026-12-20；最新 release `2.32.3`（2026-12-10）。品牌已改为 **Tiger Data**（云服务为 Tiger Cloud）。

### Apache AGE — 图数据库

```sql
-- 每个连接都要加载
CREATE EXTENSION age;
LOAD 'age';
SET search_path = ag_catalog, "$user", public;

-- 建图（会写 ag_graph 并建一个 schema，需要提交才对其他会话可见）
SELECT create_graph('my_graph');

-- openCypher 查询
SELECT *
FROM cypher('graph_name', $$
    MATCH (a:label), (b:label)
    WHERE a.property = 'Node A' AND b.property = 'Node B'
    CREATE (a)-[e:RELTYPE {property:a.property + '<->' + b.property}]->(b)
    RETURN e
$$) as (e agtype);
```

**定位与特性（README 原话）**

- AGE = **A Graph Extension**，灵感来自 Bitnine 的 AgensGraph（PostgreSQL 的多模型分支）。
- 目标是一个存储同时承载关系模型与图模型：标准 ANSI SQL 与 openCypher 并存。
- 特性清单：Cypher 查询、Hybrid Querying（SQL 与/或 Cypher）、多图查询、图标签的层次化组织、顶点与边上的属性索引、完整 PostgreSQL 能力。
- README 点名的应用面：欺诈检测、主数据管理、商品推荐、身份与关系管理、体验个性化、知识管理。

**安装与使用注意**

- 当前支持 PostgreSQL **11–18**；release 为 v1.8.0（`PG18/v1.8.0-rc0`，2026-07-09 发布）。
- 所有对象装在 `ag_catalog` schema；应在给其他角色授予数据库 `CREATE` 权限**之前**先 `CREATE EXTENSION age`，否则别人抢先建了 `ag_catalog` 会导致安装被拒。
- 非 autocommit 客户端（psycopg v3、JDBC 等）要注意：`LOAD` / `SET search_path` 是会话级，无需提交；`create_graph()` 与 `cypher()` 写数据必须提交后才对其他会话可见。

**仓库事实（2026-12-23 实测）**：4,984 stars / 555 forks，默认分支 `master`，最近推送 2026-11-23，许可证 Apache-2.0。

### LTREE — 层次树数据类型

文章对 LTREE 的判断（无 SQL 示例）：层次数据用递归 CTE 能做，但**极难读、难维护、难调试**，性能也不好；LTREE 数据类型「不止一次帮我实现层次标签结构」，易读、易维护、极快。同一节给出的替代建议是：只需要层次结构时用 LTREE，需要真图（节点、边、属性、任意方向遍历）时才上 AGE。

### pg_textsearch / ParadeDB（pg_search）— 增强全文检索

文章的原文定位：原生 `tsvector` / `tsquery` 是「极好的起点」，属于 vanilla PostgreSQL、无额外活动部件、对绝大多数场景够用——**先从这里开始**。真正撑不住时（典型原因是需要更好的相关性排名 BM25，或更高扩展性），仍然不必离开 PostgreSQL：

- **pg_textsearch**（Timescale / Tiger Data 出品）——把 BM25 排名做成 PostgreSQL 扩展。
- **ParadeDB / pg_search**——PostgreSQL 内的 Elasticsearch 级检索，基于 **Tantivy** 构建。

## 扩展选择决策（源里的统一口径）

文章在队列、图数据库两节重复同一条建议：**先用 PostgreSQL + 对应扩展，只有真的撞到能力边界才引入专用系统**。据此可以整理成：

```
需要向量检索？      → pgvector（先用原生 + 索引，撑不住再谈专用向量库）
需要时序 / 分析？    → TimescaleDB（先用；文章称高量数据也能继续用 Postgres）
需要层次树？        → LTREE（比递归 CTE 可读、可维护、快）
需要真图？          → Apache AGE + openCypher；只有真的超出能力才上专用图数据库
需要全文检索？      → 原生 tsvector → 需要 BM25 就 pg_textsearch → 需要 ES 级能力就 ParadeDB/pg_search
```

## 安装模式

```sql
CREATE EXTENSION vector;        -- pgvector（每库一次）
CREATE EXTENSION age;           -- Apache AGE（之后每个连接还要 LOAD 'age' + SET search_path）
```

pgvector README 说明：除了源码编译，还可用 Docker / Homebrew / PGXN / APT / Yum / pkg / pacman / APK / conda-forge 安装，并且**随 Postgres.app 预装、在许多托管 Postgres 服务上可用**。升级用 `ALTER EXTENSION vector UPDATE;`，版本可用 `SELECT extversion FROM pg_extension WHERE extname = 'vector';` 查。

## 源未覆盖（勿当结论用）

以下内容在本次核实的四个源里**找不到依据**，已从正文删除，仅在此留档：

- **PostGIS / 地理空间**：四个源都没有提到 PostGIS，「最成熟的 Postgres 扩展之一」无源。
- **「Supabase / Neon 标配 pgvector」**：pgvector README 只说「随 Postgres.app 预装、在许多托管 Postgres 服务上可用」，并把具体厂商清单指向一个 issue 链接；没有点名 Supabase / Neon。
- **「超 1 亿向量高并发实时检索不适合 pgvector，此时考虑 Qdrant/Pinecone」**：README 只给量化 / 纵向 / 横向（副本、Citus、PgDog）路径，没有这个规模阈值，也没点名 Qdrant / Pinecone。
- **`create_hypertable('metrics', 'time')` 这类函数式建超表**：当前 TimescaleDB README 全篇用 `WITH (tsdb.hypertable)`，未出现 `create_hypertable`。
- **ParadeDB 的 BM25 索引 SQL**（`USING bm25`、`paradedb.score(id)`、`@@@`）：文章只给了定位与「基于 Tantivy」，没有 SQL；Tantivy 是 Rust 写的 Lucene 级引擎这一点也来自 Tantivy 自身文档，不在本次四个源内。
- **LTREE 的具体 SQL**（`path <@ '...'`、`path @> '...'`、`USING gist(path)`）与「内置扩展 / 通常预装」：文章只给了定位与优劣判断。
- **pgai「2024 年发布」「生产使用需评估」**：文章只说 Timescale「最近发布」，没有年份，也没有成熟度判断。
- **AGE 的变长路径遍历示例**（`[:KNOWS*1..3]`）与「与 Neo4j 相比功能仍有差距 / 社区规模较小」：README 只给了 `MATCH (V)-[R]-(V2)` 这类示例和特性清单，没有与 Neo4j 的对比结论。
- **Apache AGE 是「Apache 顶级项目」**：这一点来自 raphaelbauer 文章的原话（"It’s an Apache Software Foundation top-level project"），AGE README 本身没有这句；仓库事实层面可核实的是它在 apache 组织下、许可证 Apache-2.0。

## Related

- [[entities/postgresql]]
- [[concepts/database-as-platform]]
- [[skills/postgres-queue-pattern]]
- [[references/postgresql-for-everything]]
