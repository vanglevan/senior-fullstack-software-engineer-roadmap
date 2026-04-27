# Phase 13 — Data Engineering for Backend Engineers (Days 146–160)

> **Senior path** | 15 days | Prerequisite: Phase 12

---

## 🎯 Outcome cuối phase

Mentee có thể:
- Master **advanced SQL**: window functions, CTEs, recursive queries.
- Use **Postgres extensions** (pgvector, TimescaleDB, pg_trgm) productively.
- Choose between **NoSQL** options (Mongo, DynamoDB, Cassandra) với reasoning.
- Build **vector search** for RAG/semantic search.
- Design **OLAP** vs OLTP separation (ClickHouse, dbt).
- Implement **Change Data Capture** (Debezium).
- Tune **Elasticsearch** relevance.
- Build **basic recommendation** engine.
- Lead **data architecture** decisions.

---

## 📅 Day-by-day Outline

### Tuần 1: Database Mastery (Days 146–152)

**Day 146 — Advanced SQL Mastery**
- Window functions (ROW_NUMBER, LAG/LEAD, RANK, NTILE)
- CTEs + recursive (org charts, graphs in SQL)
- LATERAL joins
- Conditional aggregates (FILTER clause)
- GROUPING SETS, ROLLUP, CUBE
- Set-returning functions (generate_series)
- 🧪 EX: Solve 10 SQL puzzles with window functions

**Day 147 — PostgreSQL Extensions**
- pg_trgm: fuzzy text search
- pgvector: vector search (embeddings)
- TimescaleDB: time-series optimization
- PostGIS: geospatial
- pg_partman: partitioning automation
- pg_stat_statements: query analysis
- hstore, jsonb deep dive
- 🧪 EX: Add pg_trgm fuzzy search to TaskFlow

**Day 148 — NoSQL Choices**
- Document (MongoDB, DocumentDB) — flexible schema
- Key-Value (Redis, DynamoDB) — fast lookup
- Column-family (Cassandra, ScyllaDB) — write-heavy time-series
- Graph (Neo4j, ArangoDB) — relationships
- Search (Elasticsearch, OpenSearch) — full-text
- When SQL still wins (most cases!)
- Decision matrix
- 🧪 EX: Design data layer mixing SQL + Redis + Elasticsearch

**Day 149 — Vector Databases for AI**
- Embeddings 101 (text → vector)
- Similarity metrics (cosine, dot product, L2)
- HNSW vs IVF index types
- pgvector deep dive (when sufficient)
- Dedicated: Qdrant, Weaviate, Pinecone, Milvus
- Hybrid search (vector + keyword)
- 🧪 EX: Add semantic search to TaskFlow tasks (pgvector)

**Day 150 — Data Modeling for Analytics**
- OLTP vs OLAP differences
- Star schema, Snowflake schema
- Slowly Changing Dimensions (SCD types 1, 2, 3, 6)
- Fact tables vs dimension tables
- Conformed dimensions
- Data Vault 2.0 brief intro
- 🧪 EX: Design star schema for TaskFlow analytics

**Day 151 — ETL/ELT Pipelines**
- ETL vs ELT (modern: ELT wins)
- Spring Batch for scheduled jobs
- Kafka Connect for streaming ingestion
- Idempotency + replay
- Schema evolution
- Data quality checks (Great Expectations)
- Dead letter queues
- 🧪 EX: Build ETL pipeline TaskFlow → analytics DB

**Day 152 — Stream Processing (Kafka Streams)**
- Stream-table duality
- KStream, KTable, GlobalKTable
- Windowed aggregations (tumbling, hopping, session)
- Joins (stream-stream, stream-table)
- Exactly-once semantics
- State stores
- Alternative: Apache Flink, ksqlDB
- 🧪 EX: Build real-time activity stream with Kafka Streams

### Tuần 2: OLAP + Search + Capstone (Days 153–160)

**Day 153 — ClickHouse / OLAP Databases**
- Column store basics (vs row store)
- ClickHouse architecture
- Materialized views
- Aggregating engines (SummingMergeTree)
- When to use ClickHouse vs Postgres OLAP
- Alternatives: Druid, Pinot, DuckDB
- 🧪 EX: Set up ClickHouse + load TaskFlow events for analytics

**Day 154 — Data Lake Basics**
- S3 + Parquet file format
- Apache Iceberg (table format)
- Partitioning strategies
- Time travel queries
- Schema evolution
- Athena / Trino / Presto query engines
- 🧪 EX: Export TaskFlow events to Parquet on S3, query with Trino

**Day 155 — dbt (data build tool)**
- Why dbt (SQL + Git + tests = analytics engineering)
- Models, sources, refs
- Tests (uniqueness, not_null, custom)
- Documentation
- Incremental models
- Snapshots (SCD Type 2 made easy)
- 🧪 EX: Build dbt project for TaskFlow analytics

**Day 156 — Change Data Capture (Debezium)**
- Why CDC (decouple OLTP from downstream)
- Debezium architecture
- Postgres logical replication
- Schema changes handling
- Transactions + ordering guarantees
- Outbox pattern (already in Phase 7) vs CDC trade-offs
- 🧪 EX: Set up Debezium TaskFlow Postgres → Kafka → ClickHouse

**Day 157 — Search Relevance with Elasticsearch**
- BM25 ranking
- Boost queries (function_score)
- Relevance tuning workflow
- Synonyms, stemming, language analyzers
- Personalized search (user preferences)
- Search-as-you-type
- A/B testing search results
- 🧪 EX: Tune TaskFlow search relevance with synonyms + boosts

**Day 158 — Recommendation Engines**
- Collaborative filtering (user-based, item-based)
- Content-based recommendations
- Matrix factorization basics
- Hybrid approaches
- Cold start problem
- ML pipelines for rec (offline batch + online serving)
- Modern: vector embeddings + similarity
- 🧪 EX: Build "people you should follow" rec for TaskFlow

**Day 159 — Privacy-Preserving Data**
- PII identification
- Tokenization vs encryption vs masking
- Differential privacy basics
- k-anonymity
- Data retention + right-to-deletion (GDPR)
- Pseudonymization for analytics
- 🧪 EX: Build PII handling layer for TaskFlow analytics

**Day 160 — Capstone: Analytics Dashboard**

Build full data feature for TaskFlow:

**Feature**: "Workspace Analytics Dashboard"
- Total tasks created/completed (by day, week, month)
- Top contributors (leaderboard)
- Time-to-completion distribution (p50, p95)
- Active hours heatmap
- "Tasks similar to this one" (vector search)
- Real-time updates (last 5 min)

**Stack**:
- TaskFlow Postgres (OLTP) → Debezium → Kafka → ClickHouse (OLAP)
- dbt models for transformations
- pgvector for similarity
- API endpoint serving analytics
- Angular dashboard with Recharts/D3

**Deliverables**:
- Architecture doc (with data flow diagram)
- dbt project + tests + docs
- Working dashboard
- Performance: < 500ms p95 query latency on 1M events
- Cost analysis: $/month for current scale + projection

---

## 🛠️ Tools & Resources

📘 **Books**:
- *Designing Data-Intensive Applications* — Kleppmann (revisit chapters 10-12)
- *The Data Warehouse Toolkit* — Ralph Kimball (the bible)
- *Fundamentals of Data Engineering* — Joe Reis & Matt Housley
- *SQL Antipatterns, 2nd Ed.* — Bill Karwin
- *PostgreSQL Query Optimization* — Henrietta Dombrovskaya

🛠️ **Tools**:
- ClickHouse, DuckDB
- Debezium
- dbt (Cloud or Core)
- Apache Iceberg
- Trino / Presto
- Great Expectations (data quality)
- Airflow / Dagster / Prefect (orchestration)

🌐 **Sites**:
- [postgres.fm](https://postgres.fm/) — podcast
- [datafuel.dev](https://datafuel.dev/)
- [seattledataguy.substack.com](https://seattledataguy.substack.com/)

---

## 🎯 Phase 13 Self-Assessment

- [ ] Solve advanced SQL puzzles with window functions
- [ ] Use 3+ Postgres extensions productively
- [ ] Choose NoSQL with reasoned justification
- [ ] Build vector search with embeddings
- [ ] Design star schema for analytics
- [ ] Set up CDC pipeline
- [ ] Tune Elasticsearch relevance
- [ ] Build dbt project with tests
- [ ] Lead data architecture decision

---

## ➡️ Next: Phase 14 — AI Engineering for Products (Days 161–175)
