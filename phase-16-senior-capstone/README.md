# Phase 16 — Senior Capstone & Career (Days 186–200)

> **Senior path** | 15 days | Final phase
>
> **Outcome**: Job-ready Senior Fullstack engineer with portfolio piece, public profile, and clear path forward.

---

## 🎯 Outcome cuối phase

After Day 200:
- ✅ **Senior portfolio piece** shipped + documented
- ✅ **Public technical profile** (GitHub + blog + tech talk recording)
- ✅ **Open source contribution** (1+ meaningful PR)
- ✅ **Clear next-step plan**: target role / company / path
- ✅ Pass full **Senior interview loop** (mock or real)

---

## 📅 Day-by-day Outline

### Days 186–195: Senior Capstone (10 days)

**Build a complete production-ready application** demonstrating ALL phase learnings.

#### Project options

**Option A: ResolveAI** (recommended)
> AI-augmented support ticket system: customer submits tickets, AI auto-categorizes + drafts responses + finds similar past tickets, agents review/approve. Multi-tenant SaaS.

**Option B: ScaleStream**
> Real-time analytics + observability platform for SMB SaaS — collect events, aggregate, visualize, alert. Multi-tenant.

**Option C: Your own**
> Pick something **you'd use** + has Senior-level scope. Get mentor approval first.

#### Required scope

**Architecture**:
- ✅ Microservices (3+ services, well-bounded)
- ✅ Multi-tenant from day 1
- ✅ Event-driven (Kafka + Outbox)
- ✅ One service uses Hexagonal architecture properly
- ✅ Service mesh (Istio mTLS)
- ✅ Deployed on K8s (GKE/EKS) with Helm + ArgoCD

**Data**:
- ✅ Postgres OLTP + ClickHouse OLAP
- ✅ Vector search for relevant feature
- ✅ Redis caching with proper invalidation
- ✅ CDC for analytics pipeline

**AI**:
- ✅ Production AI feature with all 7 controls (cost, latency, quality, safety, observability, fallback, privacy)
- ✅ RAG over your own data
- ✅ Eval suite running in CI

**Frontend**:
- ✅ Angular 21 with Signals + zoneless
- ✅ Real-time features (WebSocket)
- ✅ WCAG 2.2 AA compliant
- ✅ i18n (2+ languages)
- ✅ PWA installable
- ✅ All-green Lighthouse

**Quality**:
- ✅ > 70% test coverage (BE + FE)
- ✅ E2E Playwright suite
- ✅ Performance: SLOs defined + measured
- ✅ Security: threat model + fixes + SAST/DAST in CI
- ✅ All security gates green

**Operations**:
- ✅ SRE: SLOs + dashboards + multi-window alerts
- ✅ Runbooks for top 5 scenarios
- ✅ DR plan + tested
- ✅ Cost: < $200/month at MVP scale (with model)
- ✅ IaC: 100% Terraform

**Documentation**:
- ✅ README at every level
- ✅ Architecture doc (15+ pages)
- ✅ ADRs for 5+ key decisions
- ✅ Runbooks
- ✅ API docs (OpenAPI)
- ✅ Storybook for FE

**Deployment**:
- ✅ Public URL (cost-conscious — small infra)
- ✅ Demo data seeded
- ✅ Demo accounts available

#### Day-by-day breakdown

| Day | Focus |
|---|---|
| 186 | Spec + architecture decision + repo setup + CI/CD bootstrap |
| 187 | Domain model + first service skeleton + DB schema |
| 188 | Auth + multi-tenancy + first 3 endpoints |
| 189 | Frontend bootstrap + auth flow + basic CRUD UI |
| 190 | 2nd service + Kafka events + Outbox |
| 191 | AI feature: RAG + agent + tools |
| 192 | Real-time feature (WebSocket) + collaboration |
| 193 | Analytics: CDC + ClickHouse + dashboard |
| 194 | Observability: SLOs + dashboards + alerts |
| 195 | Polish: a11y + i18n + PWA + perf budget pass |

→ This is intentionally aggressive. **Cut scope ruthlessly** if needed — better complete-but-smaller than incomplete-but-grand.

### Days 196–200: Career & Public Profile (5 days)

**Day 196 — Technical Writing**
- Why writing accelerates career (visibility, depth, network)
- Choosing topics (lessons from your work, surprising discoveries, deep dives)
- Structure: hook → context → meat → takeaway
- Editing brutally
- Where to publish: personal blog, dev.to, Medium, company eng blog
- 🧪 EX: Write 1 technical blog post (1500–2500 words) about Phase 16 capstone

**Day 197 — Tech Talk / Speaking**
- Why speak (10x of writing's reach)
- Choose topic (something you've LIVED, not researched)
- Structure: 30-min talk has 3-4 main points
- Slides: low text, big visuals
- Demo > slides whenever possible
- Practice 5+ times solo, 2x with audience
- Recording quality (audio matters more than video)
- Where to start: meetups (local, virtual), then conferences
- 🧪 EX: Record 20-min talk on Phase 16 capstone, publish to YouTube

**Day 198 — Open Source Contribution**
- Why OSS (signal, learning, network)
- Where to contribute: tools you use daily
- Process: read CONTRIBUTING, find "good first issue"
- Quality > quantity (1 meaningful PR > 10 docs typo fixes)
- Sustaining contribution (maintainer track)
- 🧪 EX: Submit 1 substantive PR to OSS project (Spring AI, Angular CDK, your favorite library)

**Day 199 — Personal Brand + Portfolio**
- LinkedIn optimization (headline, about, featured)
- Personal site (Astro / Next.js minimal)
- GitHub README profile
- Twitter/X / Bluesky / LinkedIn presence
- Avoid being annoying: substance > self-promotion
- Network: re-connect with 5 ex-colleagues
- 🧪 EX: Update all profiles + reach out to 5 people

**Day 200 — Final Retro + 1-Year Plan**

#### Reflection (2h)

Write a personal retro:
- What worked in this 200-day journey?
- What didn't?
- 3 biggest "ah-ha" moments
- 3 things you'd do differently
- 3 things you're proud of
- Confidence level on Senior interview now (1-10)?

#### 1-Year Plan (3h)

**90 days**:
- Goal: land Senior role (if not already in one) OR get promoted (if internal path)
- Concrete actions: applications, internal promo conversation, etc.
- Skills to deepen further

**6 months**:
- Goal: reach proficiency at new role; identify next stretch goal
- Domains to explore (see "Post-Phase-16 paths" below)

**1 year**:
- Goal: clear specialization OR broaden to Staff
- Scoping: what kind of Senior do you want to be?

#### Post-Phase-16 paths (which next?)

After Senior, common paths:

| Path | Focus | Skills to develop |
|---|---|---|
| **Staff Engineer** | Cross-team technical leadership | Influence, RFC, technical strategy, mentoring at scale |
| **Engineering Manager** | People leadership | 1-on-1s, hiring, performance management, strategy |
| **Platform Engineering** | Internal developer platforms | Backstage, Crossplane, IDP, golden paths |
| **SRE Specialist** | Reliability + scale | Deeper SRE, capacity, large-scale ops |
| **Security Specialist** | AppSec / DevSecOps | Pentest, threat modeling, compliance |
| **AI/ML Engineer** | AI products + infra | ML pipelines, fine-tuning, model serving |
| **Distributed Systems Engineer** | Hard CS problems | Consensus, theory, papers, OSS contribution |
| **Founding Engineer** | Startup zero-to-one | Speed, full-stack autonomy, product sense |

→ Pick 1 within next 6 months. Don't try all.

---

## 🛠️ Tools & Resources

📘 **Books for "after"**:
- *Staff Engineer* — Will Larson
- *The Software Engineer's Guidebook* — Gergely Orosz
- *The Pragmatic Programmer, 20th Anniversary* — Hunt & Thomas (re-read)

🌐 **Sites**:
- [staffeng.com](https://staffeng.com/) — career stories
- [pragmaticengineer.com](https://www.pragmaticengineer.com/)
- [https://newsletter.eng-leadership.com/](https://newsletter.eng-leadership.com/)

🛠️ **Personal site templates**:
- [astro.build](https://astro.build/) — minimal static
- [Next.js + Vercel](https://vercel.com/templates/portfolio)
- [Hugo](https://gohugo.io/) — markdown-driven

---

## 🎯 Phase 16 Self-Assessment (FINAL)

After Day 200:
- [ ] **Senior capstone shipped** with all required scope
- [ ] **Architecture doc** (15+ pages) + ADRs + runbooks
- [ ] **Public URL** accessible with demo
- [ ] **Blog post** published (1500+ words technical content)
- [ ] **Tech talk** recorded + published (20+ min)
- [ ] **OSS contribution** merged
- [ ] **CV / LinkedIn / GitHub** polished + public
- [ ] **1-year plan** written with concrete next steps
- [ ] Confident in Senior interview loop (≥ 7/10)

---

## 🏆 200-Day Path Complete

You've now built:
- 16 phases of structured skill development
- Capstone projects: TaskFlow (Phase 6), TaskFlow microservices (Phase 7), and your Senior capstone (Phase 16)
- Portfolio: GitHub + blog + tech talk + OSS contribution
- Network: peers + mentors + OSS community
- Mindset: production-grade, AI-augmented, business-aware

→ This is **a journey, not a destination**. Senior is the start, not the finish line.

---

## 📝 Final Daily Journal Prompt

> Looking back at Day 1 vs Day 200: **3 biggest changes** in how you think about software engineering? **3 areas** you still feel weak — what's the plan?
>
> What advice would Day-200-you give to Day-1-you?

---

## 🎉 Congratulations

You've completed **200 days = ~6.5 months** of focused, intentional learning. The work doesn't stop here, but the foundation is solid.

**Now go build things that matter.**

---

> 🚀 *"Be the engineer you needed when you were starting out."*
