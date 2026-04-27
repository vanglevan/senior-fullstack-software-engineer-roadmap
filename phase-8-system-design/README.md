# Phase 8 — System Design & Architecture (Days 71–85)

> **Senior path** | 15 days | Prerequisite: Phase 7 hoàn thành (hoặc tương đương Middle+ kinh nghiệm)

---

## 🎯 Outcome cuối phase

Mentee có thể:
- **Thiết kế hệ thống 1M–100M users** end-to-end trong 45–60 phút interview.
- Áp dụng **Hexagonal Architecture** + **CQRS** + **Event Sourcing** đúng chỗ.
- Viết **ADR** + **RFC** chất lượng review-được trong cross-team.
- Quyết định database scaling (sharding, replication, partitioning).
- Estimate capacity (back-of-envelope) cho bất kỳ feature nào.

---

## 📅 Day-by-day Outline

### Tuần 1: Fundamentals & Patterns (Days 71–77)

**Day 71 — System Design Fundamentals + Estimation**
- Back-of-envelope math (numbers every engineer should know)
- Latency hierarchy (L1 cache → memory → disk → network)
- Throughput vs Latency vs Availability trade-offs
- Functional vs Non-functional requirements
- Templating: 4-step framework (Requirements → API → Data → Scale)
- 🧪 EX: Estimate read/write QPS for Twitter timeline

**Day 72 — Scalability Patterns**
- Vertical vs Horizontal scaling
- Stateless services + sticky sessions anti-pattern
- Load balancing algorithms (round-robin, least-conn, consistent hashing)
- Auto-scaling triggers (CPU, RPS, queue depth)
- Read replicas, read-your-writes consistency
- Geographic distribution + GeoDNS
- 🧪 EX: Design auto-scaling policy cho TaskFlow

**Day 73 — Caching Strategies Deep Dive**
- Cache layers: browser, CDN, reverse proxy, app, DB
- Cache patterns: Cache-Aside, Write-Through, Write-Behind, Refresh-Ahead
- Eviction policies: LRU, LFU, ARC, TinyLFU
- Cache invalidation strategies (the hardest problem)
- Cache stampede + thundering herd → solutions (request coalescing, probabilistic early expiry)
- Redis patterns: distributed lock, leaderboard, rate limit, pub/sub
- 🧪 EX: Implement cache layer cho TaskFlow `/api/workspaces` với Caffeine + Redis 2-tier

**Day 74 — Database Scaling**
- Read replicas + replication lag handling
- Vertical partitioning (split tables by feature)
- Horizontal partitioning / Sharding (by ID, geo, tenant)
- Consistent hashing for shard routing
- Cross-shard joins (avoid!) + alternatives
- Multi-master vs single-master
- Distributed transactions (XA, Saga, Outbox)
- 🧪 EX: Design sharding strategy cho 100M users TaskFlow

**Day 75 — Hexagonal Architecture (Ports & Adapters)**
- Why: testability, swappable infra, domain-first thinking
- Domain core: pure Java, no Spring, no JPA
- Ports (interfaces) + Adapters (impl)
- Application services (use cases)
- Refactor anti-pattern (services full of infra calls)
- Spring Boot 4 + Hexagonal practical mapping
- 🧪 EX: Refactor 1 module of TaskFlow to Hexagonal, demonstrate swap JPA → in-memory

**Day 76 — CQRS + Event Sourcing**
- CQRS: separate read & write models
- When to use (and when NOT to — most cases)
- Read model rebuild + projection
- Event Sourcing fundamentals: store events, not state
- Snapshots, replay, time-travel debugging
- Axon Framework / EventStoreDB / hand-rolled with Kafka
- Eventual consistency UX patterns
- 🧪 EX: Implement event-sourced "Task" aggregate

**Day 77 — Multi-tenancy Patterns**
- Models: pool (shared DB), silo (DB-per-tenant), bridge (schema-per-tenant)
- Trade-offs: cost, isolation, blast radius, compliance
- Row-Level Security (Postgres RLS)
- Tenant context propagation (header → MDC → DataSource routing)
- Hibernate multi-tenancy (DATABASE / SCHEMA / DISCRIMINATOR)
- 🧪 EX: Add multi-tenancy support to TaskFlow (schema-per-tenant)

### Tuần 2: Real-world Design (Days 78–85)

**Day 78 — API Design at Scale**
- REST evolution: HATEOAS, JSON:API, problem+JSON
- API versioning strategies (URL, header, content-type)
- Deprecation policy + sunset headers (RFC 8594)
- GraphQL Federation (Apollo, Hasura)
- Rate limiting strategies (token bucket, sliding window, distributed)
- Idempotency keys design
- Pagination patterns (offset, cursor, keyset)
- 🧪 EX: Design v2 API for TaskFlow with deprecation plan for v1

**Day 79 — Case Study: Design Slack-like Chat (1M users)**
- Walkthrough: Requirements → API → Data → Scale
- Real-time delivery (WebSocket vs SSE)
- Message ordering + deduplication
- Read receipts + typing indicators (firehose)
- File uploads at scale (S3 multipart, presigned URLs)
- Channel sharding strategy
- 🧪 EX: Write 4-page design doc

**Day 80 — Case Study: Design Twitter-like Feed (100M users)**
- Push vs Pull vs Hybrid timeline
- Fan-out on write (celebrity problem)
- Heavy hitters detection
- Trending topics (Count-Min Sketch)
- Recommendation pipeline integration
- 🧪 EX: Design timeline algorithm with cache strategy

**Day 81 — Distributed Coordination**
- Distributed locks (Redis Redlock, ZooKeeper, etcd)
- Leader election (Raft basics, ShedLock for simple cases)
- Consensus: Raft vs Paxos (high level)
- Distributed counters (Redis HyperLogLog for unique counts)
- Use cases: rate limit global, cron singleton, distributed scheduler
- 🧪 EX: Implement distributed rate limiter cho TaskFlow API gateway

**Day 82 — Eventual Consistency Deep Dive**
- CAP theorem (and why it's overrated)
- PACELC theorem (more useful)
- Consistency models: strong, sequential, causal, eventual
- CRDTs (Conflict-free Replicated Data Types)
- Vector clocks
- Anti-entropy (Merkle trees, gossip)
- UX patterns for eventual consistency (optimistic UI, undo, "loading...")
- 🧪 EX: Implement CRDT counter (G-Counter, PN-Counter) in Java

**Day 83 — Search Systems**
- Elasticsearch / OpenSearch architecture
- Inverted index basics
- Indexing pipeline (ingest, transform, denormalize)
- Query DSL essentials
- Relevance tuning (BM25, boosting, function_score)
- Faceted search + autocomplete
- Sync DB → search index (CDC with Debezium, dual-write antipattern)
- 🧪 EX: Add full-text search to TaskFlow tasks with Elasticsearch

**Day 84 — ADR + RFC Writing Workshop**
- ADR template revisited (with examples from real teams)
- RFC structure (problem, proposal, alternatives, trade-offs, rollout)
- Writing for skeptical reviewers
- Decision matrices
- Reading RFCs from Stripe, Cloudflare, Discord (open RFCs)
- 🧪 EX: Write 1 RFC for proposed architecture change in TaskFlow

**Day 85 — Capstone: System Design Doc**
- Pick a product (Uber, Instagram, GitHub Actions, Notion, ...)
- Write **complete design doc** (10–15 pages):
  - Requirements (functional + non-functional + assumptions)
  - High-level architecture (components + diagram)
  - Data model + storage choices
  - API design (key endpoints + schemas)
  - Scaling plan (where bottlenecks, how to scale)
  - Trade-offs + alternatives considered
  - Deployment + rollout plan
- Present to mentor / peer for feedback
- **Deliverable**: PDF + diagram + presentation slides

---

## 🛠️ Tooling & Resources

📘 **Books**:
- *Designing Data-Intensive Applications* — Martin Kleppmann ⭐ (must-read)
- *System Design Interview, Vol 1 & 2* — Alex Xu (visual + practical)
- *Building Evolutionary Architectures* — Neal Ford
- *Software Architecture: The Hard Parts* — Mark Richards & Neal Ford
- *Patterns of Enterprise Application Architecture* — Martin Fowler

🌐 **Sites**:
- [highscalability.com](http://highscalability.com/) — case studies
- [github.com/donnemartin/system-design-primer](https://github.com/donnemartin/system-design-primer)
- [bytebytego.com](https://bytebytego.com/) — newsletters + diagrams
- [stripe.com/blog/engineering](https://stripe.com/blog/engineering)
- [discord.com/category/engineering](https://discord.com/category/engineering)

🎥 **Channels**:
- ByteByteGo (Alex Xu) — YouTube
- System Design Interview (Mikhail Smarshchok)
- ThePrimeagen — pragmatic takes
- Hussein Nasser — DB internals

🛠️ **Tools**:
- [excalidraw.com](https://excalidraw.com/) — diagrams
- [structurizr.com](https://structurizr.com/) — C4 model
- [drawsql.app](https://drawsql.app/) — DB schemas

---

## 🎯 Phase 8 Self-Assessment

After Day 85, mentee should be able to:

- [ ] Estimate QPS, storage, bandwidth for any feature in 5 minutes
- [ ] Choose between SQL and NoSQL with clear reasoning
- [ ] Design a sharding strategy + handle hot shards
- [ ] Apply CQRS or Event Sourcing to a real problem (and explain why)
- [ ] Write a system design doc that a Staff Engineer would approve
- [ ] Identify cache invalidation as the source of bugs in 3 minutes
- [ ] Refactor a service to Hexagonal Architecture
- [ ] Pass a mock 1-hour system design interview

---

## ➡️ Next: Phase 9 — Performance Engineering (Days 86–100)
