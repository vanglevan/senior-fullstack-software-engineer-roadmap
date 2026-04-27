# Day 59: Capstone Work Day - Polish & Deploy TaskFlow

## 🎯 Mục tiêu

- Hoàn thiện capstone TaskFlow để demo được
- Apply checklist Day 58 vào real project
- Setup tracking dashboard, alerts, runbook
- Chuẩn bị slides demo cho Day 60
- Self-eval theo rubric Day 04

**Time budget**: 8 hours (full day)

---

## 🗂️ Pre-flight

Trước khi bắt đầu, check:
- [ ] Capstone code đã merge vào `main` (không còn feature branches dangling)
- [ ] CI pipeline xanh
- [ ] Có ít nhất 1 environment chạy được (staging hoặc prod-like)
- [ ] README updated với latest setup

Nếu thiếu cái nào → **dừng**, fix trước, đừng cố làm hết hôm nay.

---

## ⏱️ Schedule

```
09:00-09:30  Morning standup (with self / mentor)
             → review what's done, what's left
             → priority for today

09:30-12:00  BLOCK 1: Polish core features (2.5h)
12:00-13:00  Lunch + reflection
13:00-15:00  BLOCK 2: Operations (2h)
             → monitoring, alerts, runbook
15:00-15:30  Coffee
15:30-17:00  BLOCK 3: Demo prep (1.5h)
             → slides, recording, cheatsheet
17:00-17:30  End-of-day retro + tomorrow plan
```

---

## 📝 BLOCK 1: Polish core features (09:30-12:00)

### Task 1.1: User flow walkthrough (30 min)

Mở app như end user, ghi lại mọi friction:
- Sign up flow — error messages clear?
- Login → dashboard load < 2s?
- Create task → real-time update khác browser?
- Drag task between columns smooth?
- File attachment upload/download work?
- Logout → cookies cleared?

→ Log "rough edges" vào `polish-list.md`. Không fix vội.

### Task 1.2: Triage rough edges (15 min)

Phân loại:
- **Bug** (functionality broken) → must fix
- **UX wart** (works but ugly) → fix nếu < 30 min
- **Wishlist** (nice to have) → defer to backlog

Pick top 5-7 items must fix.

### Task 1.3: Fix sprint với AI assist (90 min)

Mỗi item:
1. Reproduce bug, capture screenshot
2. Bảo Claude:
   > "Đây là bug: [mô tả + screenshot]. File liên quan: [paste]. Suggest fix với minimum impact. Show diff."
3. Apply fix, test manually
4. Add regression test (unit hoặc E2E)
5. Commit `fix(scope): description`

⚠️ **Anti-pattern**: "AI suggest fix → tôi merge tin tưởng". Mỗi fix phải:
- Hiểu root cause
- Test reproduce + verify
- Có regression test

### Task 1.4: Final smoke test (15 min)

Mở incognito browser, làm full flow:
- Sign up → email verify → login
- Create board, add 5 tasks
- Drag tasks, see real-time on second browser
- Upload attachment, download
- Search tasks
- Logout

Record screen (Loom/OBS) làm reference cho demo.

---

## 📝 BLOCK 2: Operations (13:00-15:00)

### Task 2.1: Health checks verify (15 min)

```bash
curl https://taskflow-staging.example.com/actuator/health/liveness
curl https://taskflow-staging.example.com/actuator/health/readiness

# Stop DB → readiness should fail (503)
# Restart DB → readiness OK (200)
```

### Task 2.2: Monitoring dashboard (45 min)

Setup Grafana dashboard với 6 panels:
1. **RPS** — requests/sec by endpoint
2. **Latency P50/P95/P99** — by endpoint
3. **Error rate** — 4xx vs 5xx
4. **DB** — connection pool, slow queries count
5. **JVM** — heap, GC time
6. **Business** — tasks created/hour, active users

Use Grafana JSON model, save as `monitoring/taskflow-dashboard.json` để version-control.

### Task 2.3: Alerts (30 min)

Configure 5 critical alerts (Prometheus):
- `5xx rate > 1%` → P1
- `P95 latency > 500ms` → P2
- `DB pool > 90%` → P1
- `Disk > 85%` → P2
- `Pod OOMKilled` → P1

Test 1 alert: simulate fail → verify Slack/email notification.

### Task 2.4: Runbooks (30 min)

Write 3 runbooks tại `docs/runbooks/`:
- `high-5xx.md` (template Day 55)
- `db-pool-saturated.md`
- `oom-killed.md`

Mỗi runbook: detection / triage / common causes / fixes / escalation.

---

## 📝 BLOCK 3: Demo prep (15:30-17:00)

### Task 3.1: Demo script (30 min)

5-minute demo structure:
```
[00:00-00:30] Intro
   - Tên project: TaskFlow
   - Problem: team task management cần real-time
   - Stack: Java 25 + Spring Boot 4 + Angular 21

[00:30-01:30] Live demo
   - Sign up new user
   - Create board "Q2 Goals"
   - Add 3 tasks, assign
   - Open second browser → real-time update
   - Upload attachment
   - Search tasks

[01:30-02:30] Architecture walkthrough
   - C4 diagram
   - JWT auth flow
   - WebSocket for real-time
   - Redis caching strategy

[02:30-03:30] Highlights
   - Test coverage (mention mutation score, not just lines)
   - Performance: P95 = ___ms, RPS = ___
   - CI/CD: PR → deploy in __ min

[03:30-04:30] What I learned
   - 1 hardest part + how solved
   - 1 thing AI helped a lot
   - 1 thing I wouldn't trust AI with
   - 1 thing I'd do differently

[04:30-05:00] Q&A invitation
```

### Task 3.2: Slides (45 min)

10-12 slides max:
1. Title — TaskFlow
2. Problem statement
3. Architecture diagram
4. Tech stack
5. Live demo placeholder (or screenshots)
6. Auth flow diagram
7. Real-time architecture (WebSocket + Redis pub/sub)
8. Test strategy + numbers
9. Performance results (load test charts)
10. CI/CD pipeline
11. Lessons learned
12. Q&A / Thanks

**Format**: simple, dark text on light bg, sans-serif. NO walls of text — bullet points 1 line each.

### Task 3.3: Demo cheatsheet (15 min)

`demo-cheatsheet.md`:
- URL staging, accounts to use (test user creds)
- Browser tabs to pre-open
- Steps in order
- Common questions + prepared answers
- Backup plan if live demo fails (record video as fallback)

---

## 🧠 Self-evaluation theo rubric Day 04 (30 min)

Score yourself 1-4 trên các dimensions:

### Technical
- [ ] Java 25 modern features used appropriately ___/4
- [ ] Spring Boot 4 best practices ___/4
- [ ] Angular 21 + Signals proper usage ___/4
- [ ] Database design (schema, indexes, queries) ___/4
- [ ] API design (REST, error handling, pagination) ___/4
- [ ] Security (auth, authz, input validation) ___/4
- [ ] Testing (unit + integration + E2E) ___/4

### AI / Agentic
- [ ] Prompt patterns used effectively ___/4
- [ ] Spec-driven development applied ___/4
- [ ] AI-generated code reviewed (not blindly trusted) ___/4
- [ ] CLAUDE.md / agent context useful ___/4

### Engineering practices
- [ ] Git hygiene (commit messages, branches) ___/4
- [ ] PR quality (descriptions, reviews) ___/4
- [ ] CI/CD setup ___/4
- [ ] Documentation (README, ADRs, runbooks) ___/4
- [ ] Observability (metrics, logs, traces) ___/4

### Soft skills
- [ ] Time management — ship vs polish ___/4
- [ ] Asking right questions ___/4
- [ ] Knowing limits — escalate vs persist ___/4

**Total target**: 50+/68 = "ready for middle-level" tag.

---

## 🤖 AI Pair Programming Task (mandatory)

**Pre-mortem với Claude**:

> "Demo TaskFlow ngày mai. Tôi paste full architecture + code overview. Hãy đóng vai 3 stakeholders:
> 1. Senior engineer reviewer — sẽ hỏi gì khó nhất?
> 2. Product manager — sẽ hỏi gì về user impact / metrics?
> 3. Skeptical CTO — concern lớn nhất là gì? (security? cost? scaling?)
>
> Cho mỗi role: 5 hardest questions. Tôi sẽ prep answers tonight."

Note xuống tất cả questions, viết draft answers.

---

## 📦 End-of-day deliverables

Trước khi nghỉ, check:
- [ ] Demo URL accessible từ public internet
- [ ] Test accounts created và work
- [ ] Slides finalized, exported PDF backup
- [ ] Demo recording (5-min video) làm fallback
- [ ] `polish-list.md` — must-fix items resolved
- [ ] Self-eval scoring done
- [ ] Pre-mortem Q&A draft answered
- [ ] Tomorrow's schedule clear (Day 60 demo)

---

## 🎁 Tip: Brain dump

Trước khi đi ngủ, viết `tomorrow-brain-dump.md`:
- Worry: gì lo nhất về demo?
- Risks: gì có thể fail (network, demo gods, hard question)?
- Mitigations: backup cho mỗi risk

→ Externalize lo lắng = ngủ ngon hơn.

---

## ✅ Self-check

- [ ] Capstone deployed, accessible publicly
- [ ] Top 5-7 polish items fixed
- [ ] Monitoring dashboard live
- [ ] 5 alerts configured + tested
- [ ] 3 runbooks written
- [ ] Demo slides + script + cheatsheet ready
- [ ] Self-eval scoring complete
- [ ] Pre-mortem Q&A prepared

## 📎 References

- [Demo Tips từ DevRel community](https://leerob.io/blog/demo-tips)
- [Cunningham — Effective Postmortems](http://wiki.c2.com/?PostMortem)
- Talks: "Live Demo Best Practices" — search YouTube

## 📝 Daily journal

> Hôm nay khó nhất là gì? Một thứ ship được, một thứ defer. Điều gì bạn proud nhất về capstone? Điều gì bạn wish có thêm 1 tuần để fix?
