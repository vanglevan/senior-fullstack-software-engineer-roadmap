# Phase 9 — Performance Engineering (Days 86–100)

> **Senior path** | 15 days | Prerequisite: Phase 8

---

## 🎯 Outcome cuối phase

Mentee có thể:
- **Profile** Java app + Web frontend → identify bottleneck.
- **Tune JVM** (G1, ZGC, heap, threads) cho specific workload.
- **Optimize Postgres** queries, indexes, plans 10x.
- **Hit Core Web Vitals** target: LCP < 2.5s, INP < 200ms, CLS < 0.1.
- Run **rigorous load tests** với k6 / Gatling, interpret results.
- Lead a **performance audit** end-to-end với report + fixes.

---

## 📅 Day-by-day Outline

### Tuần 1: Backend Performance (Days 86–93)

**Day 86 — JVM Internals + GC Deep Dive**
- HotSpot JVM architecture (interpreter, C1, C2)
- Memory areas: heap (eden, survivor, old), metaspace, code cache, stack
- GC algorithms: Serial, Parallel, G1, ZGC, Shenandoah
- GC tuning by workload (low-latency vs throughput)
- JVM flags every Senior should know
- 🧪 EX: Tune Spring Boot service for p99 < 50ms

**Day 87 — Profiling Tools**
- async-profiler (CPU + alloc + lock + wall)
- Java Flight Recorder (JFR) + Mission Control
- VisualVM, JConsole
- Flame graphs reading
- Continuous profiling (Pyroscope, Datadog)
- 🧪 EX: Profile TaskFlow, generate flame graph, identify hot path

**Day 88 — Memory Leaks + Heap Dump Analysis**
- Heap dump tools: jmap, jcmd, MAT (Eclipse Memory Analyzer)
- Common leak patterns (ThreadLocal, listeners, caches without bounds)
- Dominator tree analysis
- OOM debugging + post-mortem
- 🧪 EX: Inject memory leak, take heap dump, find root cause with MAT

**Day 89 — Concurrency Deep Dive (2026)**
- Virtual Threads (Project Loom) deep dive
- Structured Concurrency (Java 25)
- CompletableFuture pitfalls
- Reactive vs Virtual Threads decision
- Thread pool sizing (Little's Law)
- Lock contention detection
- 🧪 EX: Benchmark virtual threads vs platform threads vs reactive trên 1 endpoint

**Day 90 — PostgreSQL Deep Dive**
- EXPLAIN, EXPLAIN ANALYZE, BUFFERS
- Index types: B-tree, Hash, GiST, GIN, BRIN, partial, expression
- Index usage patterns (covering index, INCLUDE, multi-column order)
- Statistics + ANALYZE + autovacuum
- Connection pooling (PgBouncer)
- pg_stat_statements
- 🧪 EX: Take 5 slow queries, optimize each 10x

**Day 91 — Slow Query Hunting + N+1 Detection**
- Spring Boot integration: Hibernate stats, p6spy, datasource-proxy
- Detect N+1 in test (assertSelectCount)
- Solutions: JOIN FETCH, EntityGraph, batch fetching, projections
- Subquery vs JOIN performance
- DTO projections (avoid load full entity)
- 🧪 EX: Add automated N+1 detection to TaskFlow CI

**Day 92 — Connection Pooling & Transactions**
- HikariCP tuning (pool size, timeouts)
- Transaction isolation levels (read uncommitted → serializable)
- Optimistic vs Pessimistic locking
- Long-running transactions = bad (idle in transaction)
- Read-only transaction optimization
- Distributed deadlock prevention
- 🧪 EX: Stress test pool sizing, find optimal for workload

**Day 93 — Spring Boot Performance**
- Lazy initialization, conditional beans
- Spring Boot AOT + GraalVM native image
- Virtual threads: Spring 6.1+ support
- Tomcat vs Undertow vs Netty trade-offs
- HTTP/2, HTTP/3 (QUIC) configuration
- 🧪 EX: Build native image of TaskFlow, measure cold start improvement

### Tuần 2: Frontend & End-to-End Perf (Days 94–100)

**Day 94 — Core Web Vitals Deep Dive**
- LCP, INP (replaced FID in 2024), CLS
- Field data vs Lab data (CrUX vs Lighthouse)
- Real User Monitoring (RUM): SpeedCurve, Datadog, web-vitals.js
- LCP optimization: preload, fetchpriority, image optimization
- INP: long task detection, scheduler.yield, breaking up work
- CLS: aspect-ratio, font-display, reserve space
- 🧪 EX: Get TaskFlow Angular app to all-green CWV

**Day 95 — Bundle Optimization**
- Bundle analysis: webpack-bundle-analyzer, source-map-explorer
- Code splitting (route-based, component-based)
- Tree shaking checklist
- Dynamic imports + lazy loading
- Module federation considerations
- Critical CSS extraction
- Angular esbuild + zone.js → zoneless future
- 🧪 EX: Reduce TaskFlow initial bundle 50%

**Day 96 — Service Worker + PWA**
- Service Worker lifecycle
- Caching strategies: cache-first, network-first, stale-while-revalidate
- Workbox patterns
- Background sync + offline queue
- Push notifications
- App install + manifest
- 🧪 EX: Make TaskFlow offline-capable cho task list view

**Day 97 — Load Testing Methodology**
- Test types: smoke, load, stress, spike, soak
- k6 advanced: scenarios, thresholds, custom metrics
- Distributed load tests (k6 cloud, locust)
- Realistic data + think time
- Test interpretation: percentiles, not averages
- Capacity planning from load tests
- 🧪 EX: Build comprehensive k6 test suite cho TaskFlow

**Day 98 — Performance Budgets + Lighthouse CI**
- Define budgets: bundle size, LCP, INP, request count
- Lighthouse CI in pipelines
- Bundle size CI checks (bundlesize, size-limit)
- Backend perf budgets (e.g., p99 < 200ms must hold)
- Fail builds if budget exceeded
- 🧪 EX: Add perf budget gates to TaskFlow CI/CD

**Day 99 — Real-World Perf Debugging Session**
- Given a "slow app" (provided codebase or simulated):
  - Find bottleneck #1 (10 min)
  - Fix it
  - Find bottleneck #2
  - Fix it
  - Until p99 < target
- Document each step with evidence
- 🧪 EX: 4-hour debugging marathon

**Day 100 — Capstone: TaskFlow Performance Audit**
- Run full audit:
  - Backend: profile, slow queries, connection pool
  - Frontend: CWV, bundle, runtime
  - Infrastructure: container limits, GC pauses
- Report (5–10 pages):
  - Baseline metrics (before)
  - Issues found (top 10 ranked)
  - Fixes applied
  - Result metrics (after)
  - ROI per fix (effort vs impact)
- **Target**: 5–10x improvement on at least 1 key metric
- Deliverable: PR + report + before/after charts

---

## 🛠️ Tools & Resources

📘 **Books**:
- *Java Performance, 2nd Ed.* — Scott Oaks (the bible for JVM perf)
- *PostgreSQL Query Optimization* — Henrietta Dombrovskaya
- *High Performance Browser Networking* — Ilya Grigorik (free online)
- *Web Performance in Action* — Jeremy Wagner

🛠️ **Tools**:
- async-profiler, JFR + JMC, Pyroscope
- pgBadger, pg_stat_statements, pgAdmin
- k6, Gatling, JMeter, locust
- Chrome DevTools (Performance tab mastery)
- WebPageTest, Lighthouse, web-vitals.js
- Datadog APM / New Relic / Dynatrace (commercial)

🌐 **Sites**:
- [web.dev/performance](https://web.dev/performance/) — Google's perf hub
- [postgres.fm](https://postgres.fm/) — podcast
- [jvm-performance-engineering](https://github.com/AlekseiPivkin/awesome-java-performance)

🎥 **Channels**:
- "Mostly performance" by Aleksey Shipilëv
- Hussein Nasser (DB internals)
- Performance Conf videos (JCrete, JFokus, JavaOne)

---

## 🎯 Phase 9 Self-Assessment

After Day 100:
- [ ] Read flame graph, identify hottest 5 frames
- [ ] Tune G1 / ZGC for specific workload
- [ ] Optimize 5 slow queries 10x with EXPLAIN
- [ ] Detect & fix N+1 automatically in CI
- [ ] Get a webapp all-green Core Web Vitals
- [ ] Build comprehensive k6 load test suite
- [ ] Lead a perf audit + present results to non-tech stakeholder

---

## ➡️ Next: Phase 10 — Security Engineering (Days 101–115)
