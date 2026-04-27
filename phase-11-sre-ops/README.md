# Phase 11 — SRE & Operations Excellence (Days 116–130)

> **Senior path** | 15 days | Prerequisite: Phase 10

---

## 🎯 Outcome cuối phase

Mentee có thể:
- Define **SLI / SLO / Error Budget** cho service production-ready.
- Run **chaos engineering** experiments với LitmusChaos.
- Manage infra qua **Infrastructure as Code** (Terraform / Pulumi).
- Plan **disaster recovery** với measurable RPO / RTO.
- Apply **FinOps** thinking — measure + optimize cost.
- **On-call ready** với runbooks, alerts, post-mortems.

---

## 📅 Day-by-day Outline

### Tuần 1: SRE Fundamentals (Days 116–122)

**Day 116 — SRE Principles + Error Budgets**
- Google SRE book essentials
- SLI vs SLO vs SLA
- Error budget = 100% – SLO
- Error budget policy: when to slow down feature work
- Toil identification + reduction
- Embracing risk
- 🧪 EX: Define 5 SLIs + 3 SLO targets cho TaskFlow

**Day 117 — SLI/SLO Implementation**
- SLI types: availability, latency, throughput, freshness, correctness, durability
- Defining good SLIs (user-impact aligned)
- Multi-window multi-burn alerts (Google's pattern)
- Sloth, OpenSLO, Prometheus rules
- Dashboard design for SLO tracking
- 🧪 EX: Implement Sloth-based SLO definitions cho TaskFlow

**Day 118 — Incident Management**
- Severity levels (SEV-1 to SEV-4)
- Incident commander role (single owner)
- Communication templates (status page, customer email, internal)
- Stakeholder updates cadence
- Tools: PagerDuty, Opsgenie, Statuspage
- War room etiquette
- 🧪 EX: Run mock incident — be IC

**Day 119 — Post-mortems + Blameless Culture**
- Why post-mortem (organizational learning, not blame)
- Template: timeline, impact, root cause(s), contributing factors, action items
- 5 Whys (and limitations)
- Cognitive biases in retro (hindsight, fundamental attribution error)
- Action item discipline (must have owner + deadline)
- 🧪 EX: Write post-mortem cho mock incident from Day 118

**Day 120 — Runbooks + Automation**
- Runbook anatomy: trigger, symptoms, diagnosis, mitigation, escalation
- Living docs (versioned, tested)
- ChatOps (Slack bot to run runbook actions)
- Auto-remediation (when safe — restart pod on OOM, scale on queue depth)
- 🧪 EX: Write 3 runbooks for TaskFlow scenarios

**Day 121 — Chaos Engineering**
- Principles: hypothesis-driven, blast radius, abort condition
- Chaos Monkey legacy → modern tools
- LitmusChaos (CNCF, k8s-native)
- Chaos Mesh (alternative)
- Experiment types: pod kill, network partition, latency injection, CPU/memory stress
- Game days
- 🧪 EX: Run 3 chaos experiments against TaskFlow

**Day 122 — Disaster Recovery**
- RPO (Recovery Point Objective): max acceptable data loss
- RTO (Recovery Time Objective): max acceptable downtime
- Backup strategies: full, incremental, snapshot
- 3-2-1 rule (3 copies, 2 media, 1 offsite)
- Postgres PITR (Point-in-Time Recovery)
- Multi-region failover patterns
- DR testing (must actually test, not just plan)
- 🧪 EX: Design + test DR plan cho TaskFlow

### Tuần 2: IaC + FinOps + Capstone (Days 123–130)

**Day 123 — Multi-Region Deployment**
- Active-passive vs active-active
- DNS failover (Route53, Cloudflare)
- Database replication strategies
- Stateful vs stateless multi-region
- Latency-based routing
- Cross-region cost considerations
- 🧪 EX: Design multi-region architecture cho TaskFlow

**Day 124 — Database Backups + PITR**
- Postgres: pg_basebackup + WAL archiving
- Logical vs physical backups
- pgBackRest, WAL-G tools
- Verifying backups (restore test!)
- Encryption of backups
- Retention policy
- 🧪 EX: Set up automated backups + monthly restore drill

**Day 125 — Capacity Planning**
- Forecasting (linear, seasonal, growth-based)
- Lead time for scaling (cloud is fast, but humans are bottleneck)
- Capacity buffer (typically 30-50% headroom)
- Reserved capacity vs on-demand cost trade-off
- Tools: forecasting from Prometheus data
- 🧪 EX: Build capacity model for TaskFlow next 12 months

**Day 126 — FinOps Basics**
- Cloud cost categories: compute, storage, egress, services
- Tagging strategy (cost allocation)
- Reserved instances / Savings plans
- Spot instances (when safe)
- Right-sizing (overprovisioning audit)
- Egress cost traps (cross-AZ, cross-region)
- Storage tier optimization
- 🧪 EX: Audit cloud bill, identify 3 savings (target 20%+ reduction)

**Day 127 — Terraform Deep Dive**
- HCL syntax mastery
- Modules + composition patterns
- State management (remote state, locking)
- Workspaces + environments
- Drift detection
- Terragrunt for DRY
- Atlantis / Spacelift / Env0 (collab)
- 🧪 EX: Migrate TaskFlow infra to Terraform from manual setup

**Day 128 — Pulumi (alternative IaC)**
- TypeScript/Python cho infra (vs HCL)
- Pulumi vs Terraform trade-offs
- When to choose which
- Component resources (custom abstractions)
- 🧪 EX: Rewrite 1 module in Pulumi, compare DX

**Day 129 — Production Debugging Without Prod Access**
- Structured logging discipline (correlation IDs!)
- Distributed traces as the new debugger
- Sampling strategies (head, tail, error-biased)
- Continuous profiling (Pyroscope, Datadog)
- Replay debugging (Honeycomb's Refinery, AWS X-Ray)
- "Print statement debugging" → metrics + traces
- 🧪 EX: Debug a production issue using only logs/traces (no SSH)

**Day 130 — Capstone: SRE Practices Applied to TaskFlow**
- Define + implement 5 SLIs + 3 SLO targets
- Build SLO dashboard (Grafana)
- Set up multi-window alerts (Sloth or PromQL)
- Run 3 chaos experiments + document
- Conduct DR drill (restore from backup)
- Write 5 runbooks for top scenarios
- IaC cho 100% of infra (Terraform)
- Cost audit + 20% reduction
- **Deliverable**: SRE handbook PDF + dashboards + runbooks repo + IaC repo

---

## 🛠️ Tools & Resources

📘 **Books**:
- *Site Reliability Engineering* — Google (free online, must-read)
- *The Site Reliability Workbook* — Google (practical companion)
- *Seeking SRE* — David Blank-Edelman
- *Implementing Service Level Objectives* — Alex Hidalgo
- *Chaos Engineering* — Casey Rosenthal & Nora Jones (free O'Reilly)

🛠️ **Tools**:
- Prometheus + Grafana + Alertmanager
- Sloth (SLO generator)
- LitmusChaos / Chaos Mesh
- Terraform + Terragrunt
- Pulumi
- Backstage (developer portal)
- PagerDuty / Opsgenie
- Statuspage / Cachet
- pgBackRest / WAL-G

🌐 **Sites**:
- [sre.google](https://sre.google/) — Google's SRE materials
- [principles of chaos engineering](https://principlesofchaos.org/)
- [openslo.com](https://openslo.com/)
- [finops.org](https://finops.org/)

---

## 🎯 Phase 11 Self-Assessment

- [ ] Define meaningful SLIs + realistic SLO targets
- [ ] Build SLO dashboard + multi-window burn alerts
- [ ] Run chaos experiments safely + learn from them
- [ ] Write production-grade runbooks
- [ ] Lead incident as Incident Commander
- [ ] Write blameless post-mortem
- [ ] Manage infra fully via IaC (no clicking)
- [ ] Identify + execute 20%+ cost reduction
- [ ] On-call ready (responds to alerts confidently)

---

## ➡️ Next: Phase 12 — Advanced Frontend (Days 131–145)
