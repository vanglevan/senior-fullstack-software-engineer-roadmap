# Day 85 — Capstone: System Design Doc (full deliverable)

## 🎯 Mục tiêu hôm nay

Cuối Phase 8: deliver **complete system design doc 10–15 trang** cho 1 product chosen — chứng minh skill của Senior architect.

**Effective time**: 6–8h (có thể chia 2 ngày).

---

## 📋 Chọn product

Pick 1 trong các option (mức khó tăng dần):

| Tier | Product | Lý do |
|---|---|---|
| 🟢 Easy | Pastebin / URL shortener | Đơn giản, dễ scope |
| 🟢 Easy | E-commerce checkout | Familiar domain |
| 🟡 Medium | Notion-like collaborative docs | Real-time + storage |
| 🟡 Medium | Slack-like chat (1M users) | WebSocket scale |
| 🟡 Medium | GitHub Actions / CI runner | Job queue + isolation |
| 🔴 Hard | Uber's matching system | Geo + real-time |
| 🔴 Hard | Twitter timeline (100M users) | Fan-out problem |
| 🔴 Hard | Dropbox file sync | Conflict resolution |
| 🔴 Hard | YouTube video upload + stream | Storage + CDN + transcoding |

**Khuyến nghị**: chọn **Slack-like chat** (vừa với Senior interview, phong phú technical depth).

---

## 📐 Doc Template (sections required)

### 1. Executive Summary (½ page)
- 1 đoạn: product là gì, scale dự kiến, key technical challenges.

### 2. Requirements (1 page)
**Functional** (5–8 items, MoSCoW prioritized):
- Must have: …
- Should have: …
- Could have: …
- Won't have (out of scope): …

**Non-functional**:
- Scale: # users, DAU/MAU, request rate, data growth
- Latency targets: p50, p99 cho mỗi key operation
- Availability: SLA (99.9%? 99.99%?)
- Consistency: per feature
- Security/Compliance: PCI? GDPR? HIPAA?
- Cost target: $X/month at Y users

**Assumptions**:
- 3–5 assumptions clearly stated.

### 3. Capacity Estimation (1 page)
Show your math:
```
Users: 10M MAU, 3M DAU
Sessions/day: 3 per DAU = 9M sessions/day
Messages sent/session: 30
→ Writes: 9M × 30 / 86400 = 3,125 writes/sec avg, peak 5x = ~16K/sec

Reads:
- Initial channel load: 9M × 3 channels × 50 msgs = 1.35B reads/day = 16K/sec avg
- Real-time push: 9M × 30 outgoing = 270M deliveries/day across N recipients × 5 = 1.35B deliveries
→ Push bandwidth: 1.35B × 500B = 7.8 GB/sec peak → need fanout

Storage:
- Messages: 30 × 9M × 365 days × 200B = 19.7 TB/year
- Files: 5% messages have files × 1MB avg = 5% × 30 × 9M × 365 × 1MB = 4.9 PB/year (CDN/S3)
```

### 4. High-Level Architecture (2–3 pages)
- **Diagram** (must have): boxes + arrows + protocol labels
- Component descriptions: mỗi component 2–3 dòng (purpose, responsibility, scaling)
- Request flow walkthroughs:
  - "User sends message" — step 1 → 8
  - "User loads channel" — step 1 → N

### 5. Data Model (2 pages)
- **Schema** (SQL hoặc document):
  ```sql
  CREATE TABLE channels (...);
  CREATE TABLE messages (...);
  ```
- Indexes + reasoning
- Sharding key + reasoning ("by channel_id because reads cluster by channel")
- Storage choice per entity (Postgres / Cassandra / S3 / Redis) + reasoning

### 6. API Design (1–2 pages)
- 5–10 key endpoints
- Request/response shape
- Auth scheme
- Rate limiting policy
- Versioning strategy

### 7. Detailed Components (3–5 pages)
Pick **3 deepest components** to detail:

Example for chat:
- **Real-time delivery** (WebSocket gateway + presence + fan-out logic)
- **Message storage** (Cassandra schema + partitioning + TTL)
- **Search** (Elasticsearch ingestion via CDC + relevance tuning)

For each:
- Sub-architecture diagram
- Algorithms (e.g., "fan-out worker uses consistent hashing for channel→partition")
- Edge cases handled (duplicate delivery, late ack, etc.)
- Failure modes + recovery

### 8. Scaling Strategy (1 page)
Where will it break first as you grow?
- Bottleneck #1: identify → mitigation
- Bottleneck #2: …
- Bottleneck #3: …

Phased scale plan:
- Year 1 (10K users): single region, 3 servers, 1 DB
- Year 2 (1M): multi-AZ, read replicas, Redis cache, CDN
- Year 3 (10M): sharded DB, multi-region active-passive
- Year 4 (100M): active-active, edge compute, dedicated search cluster

### 9. Security & Compliance (½ page)
- Auth flow
- Data encryption (at rest, in transit)
- PII handling
- Audit logs
- Threat model summary (top 5 threats + mitigations)

### 10. Observability (½ page)
- Key SLIs + SLO targets
- Critical alerts
- Dashboards needed
- Logging strategy + retention

### 11. Deployment & Rollout (½ page)
- Stack (k8s / serverless / bare metal)
- CI/CD pipeline
- Canary / blue-green strategy
- DR plan (RPO, RTO)

### 12. Trade-offs & Alternatives (1 page)
For 3–5 major decisions, document:
- Decision: chose X
- Alternatives: Y, Z
- Why X: pros, fits requirement A
- Why not Y: cons (cost / complexity / immaturity)
- When to revisit: trigger conditions

Example:
```
Decision: Cassandra for message storage (over Postgres or DynamoDB)
Why: write-heavy workload, time-series friendly, predictable scale
Why not Postgres: write throughput ceiling at 50K/sec single instance
Why not DynamoDB: vendor lock-in, cost at our scale ~30% higher
Revisit if: write rate drops below 10K/sec OR team operational expertise shifts
```

### 13. Open Questions / Future Work (½ page)
- 3–5 unresolved items
- Suggested experiments / spikes

### 14. References (½ page)
- Papers, blog posts, books cited.

---

## 🎨 Diagram quality bar

| Standard | Use case |
|---|---|
| **C4 Model** (Context, Container, Component, Code) | Layered architecture description |
| **Sequence diagram** | Request flow walkthroughs |
| **ER diagram** | Data model |
| **Deployment diagram** | Infra layout |

Tools: Excalidraw, Mermaid (in markdown), draw.io, Structurizr, PlantUML.

→ **Mọi diagram phải readable** ở zoom-out (no tiny text, có legend).

---

## 🔴 Workflow gợi ý

### Day 84 (preparation): research (3h)
- Đọc 3 case studies similar (highscalability.com, official engineering blogs).
- Liệt kê questions chưa rõ.
- Lập outline.

### Day 85 morning: write (4h)
- Sections 1–7 (requirements → API).
- Vẽ 2–3 main diagrams.

### Day 85 afternoon: deepen (3h)
- Sections 8–14.
- 1 deep-dive component fully detailed.

### Day 86 (optional): review (2h)
- Self-review with checklist below.
- Ask AI to review.
- Schedule mentor / peer review.

---

## ✅ Quality checklist (self-grade trước khi nộp)

### Substance
- [ ] Requirements section có cả MoSCoW + assumptions
- [ ] Capacity numbers có **math shown** (không chỉ kết luận)
- [ ] Data model có schema + index + sharding key
- [ ] Có ít nhất 1 sequence diagram chi tiết
- [ ] Có 3+ trade-offs documented với alternatives

### Architecture quality
- [ ] Trả lời được "where will it break first?"
- [ ] Có phased scale plan (Year 1 → Year 4)
- [ ] Identify được 5+ failure modes + recovery
- [ ] Security + observability covered (không bỏ qua)

### Form
- [ ] Diagrams clear, có legend, có labels
- [ ] Tone formal nhưng readable (không jargon-heavy không cần thiết)
- [ ] Headings / TOC navigable
- [ ] References cited

### Senior-level signals
- [ ] **Trade-off thinking**: không có "best", chỉ có "best-for-context"
- [ ] **Concrete numbers**: tránh từ "fast", "scalable" — dùng "p99 < 200ms", "10K writes/sec"
- [ ] **Failure-aware**: design assume things will break
- [ ] **Phased rollout**: không "build everything day 1"

---

## 🤖 AI Pair Programming Task

### Reviewer prompt

```
Tôi vừa hoàn thành system design doc cho [product]. Đính kèm.

Đóng vai một Staff Engineer reviewing system design ở interview / design review.

Đánh giá theo 6 tiêu chí (mỗi 1-5 điểm):

1. Clarity of requirements & assumptions
2. Capacity math correctness
3. Architecture coherence (components fit together)
4. Trade-off thinking depth
5. Failure mode handling
6. Production readiness (security, observability, deployment)

Output:
- Score per criterion + reason
- Top 5 issues / weaknesses
- Top 3 strengths
- 5 follow-up questions Senior interview thường hỏi sau khi đọc doc này

Be honest and rigorous. Không dễ tính.
```

### Improvement prompt (after review)

```
Reviewer feedback (paste).

Update doc:
1. Address top 5 issues priority order.
2. Add follow-up answers to 3 most likely interview questions.
3. Strengthen weakest section.

Show me diff (what changed) — không paste lại full doc.
```

---

## ✅ Phase 8 Self-Assessment (final)

After this capstone, mentee should be able to:

- [ ] Estimate QPS, storage, bandwidth in 5 minutes for any feature
- [ ] Choose between SQL/NoSQL/KV store với clear reasoning
- [ ] Design sharding strategy + handle hot shards
- [ ] Apply Hexagonal Architecture to refactor real code
- [ ] Apply CQRS or Event Sourcing where it fits (and reject where it doesn't)
- [ ] Write a 10-page system design doc that holds up to Staff review
- [ ] Pass mock 1-hour system design interview

---

## 📎 References (final)

- 📘 *Designing Data-Intensive Applications* — Kleppmann (full read by end of Phase 9)
- 📘 *System Design Interview, Vol 1 & 2* — Alex Xu
- 🌐 [highscalability.com](http://highscalability.com/) — case studies
- 🌐 [github.com/donnemartin/system-design-primer](https://github.com/donnemartin/system-design-primer)
- 📝 Engineering blogs: Stripe, Discord, Uber, Netflix, Cloudflare, Figma

---

## 📝 Final journal prompt — end of Phase 8

> Trong 15 ngày Phase 8, **3 concept** thay đổi cách bạn nghĩ về system design nhất là gì? Apply 1 concept vào project hiện tại tuần sau — kế hoạch cụ thể?
