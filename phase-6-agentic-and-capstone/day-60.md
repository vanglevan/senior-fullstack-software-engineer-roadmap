# Day 60: Capstone Demo + Retrospective - Tốt nghiệp

## 🎯 Mục tiêu cuối cùng

- Demo capstone TaskFlow trước team / mentor
- Receive feedback, integrate constructive criticism
- Run 60-day retrospective: what worked, what didn't, what's next
- Plan 90-day post-mentorship growth
- Celebrate (đáng có!)

**Time budget**: 6 hours

---

## ⏱️ Schedule

```
09:00-09:30  Final pre-flight check
09:30-10:30  Demo presentation (with audience)
10:30-11:00  Q&A
11:00-12:00  Lunch break
13:00-14:30  Code walkthrough deep-dive (optional, with mentor)
14:30-15:30  60-day retrospective (solo or pair)
15:30-16:30  90-day forward plan
16:30-17:00  Celebrate 🎉
```

---

## ✅ Pre-flight check (09:00-09:30)

```bash
# 1. Staging is up
curl -I https://taskflow-staging.example.com/api/v1/health
# → 200 OK

# 2. Test users work
curl -X POST https://taskflow-staging.example.com/api/v1/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"demo@example.com","password":"DemoPass123!"}'
# → returns accessToken

# 3. WebSocket works
wscat -c "wss://taskflow-staging.example.com/ws?token=..."

# 4. Demo browser tabs pre-open
# - Tab 1: app login page
# - Tab 2: incognito (second user)
# - Tab 3: Grafana dashboard
# - Tab 4: GitHub repo
# - Tab 5: slides

# 5. Recording fallback ready
# - 5-min screencast saved locally + uploaded
```

---

## 🎤 Demo (09:30-10:30)

### Hook (0:00-0:30)

> "Mỗi team mình từng work đều có chung một pattern: dùng spreadsheet làm task tracking, rồi message Slack hỏi 'task X xong chưa?'. Async, lossy, không real-time.
>
> Trong 60 ngày qua, mình build TaskFlow — task management với real-time sync, file attachments, role-based access. Stack mới: Java 25, Spring Boot 4, Angular 21 với Signals, deploy trên cloud với CI/CD đầy đủ."

### Live demo (0:30-2:00)

**Đi theo demo script Day 59**. Quan trọng:
- Mở 2 cửa sổ trình duyệt cạnh nhau (visible cho audience)
- Action ở browser 1 → chỉ ngay update ở browser 2 (wow moment)
- Nếu fail: switch sang recording, không panic

### Architecture (2:00-3:00)

Slide architecture diagram. Highlight:
- **Stateless API** → horizontal scale
- **WebSocket + Redis pub/sub** → real-time across instances
- **JWT + refresh rotation** → stateless auth, theft detection
- **Caching layer** → P95 latency 80ms

### Engineering rigor (3:00-4:00)

Show numbers, không hype:
- Test coverage: line ___%, mutation score ___%
- Load test results: ___ RPS @ P95 ___ms (k6 chart)
- CI pipeline: PR → staging deploy in ___ min
- Bundle size FE: ___ KB (gzipped)
- Lighthouse: Performance ___, Accessibility ___

### Lessons (4:00-4:30)

3 things only:
1. **Hardest**: WebSocket multi-instance scaling — solved bằng Redis pub/sub
2. **AI helped most**: spec-driven test generation cut test time 50%
3. **Wouldn't trust AI**: security-critical code (JWT validation, authz check) — manual review essential

### Closing (4:30-5:00)

> "TaskFlow's demo today, but real win is the workflow underneath: spec-driven dev, AI as sparring partner, mutation-tested code, observability from day 1. Sẵn sàng nhận feedback."

---

## 🗣️ Q&A (10:30-11:00)

### Listen mode

- Note every question (ngay cả khi answer được)
- Khi không biết: "Câu hay. Mình chưa investigate, sẽ follow up tuần này."
- Đừng defend / argue — feedback là gift

### Common questions to expect

- "Why Spring Boot thay vì Quarkus / Micronaut?" → trade-offs
- "JWT vs session — bạn weigh thế nào?" → reference ADR
- "Scale lên 100k users thì sao?" → identified bottlenecks (DB, WS)
- "Cost monthly?" → break down infra
- "Có thể demo failure scenario không?" → kill 1 pod, show recovery
- "AI giúp gì? Hại gì?" → concrete examples (Day 56-57 stories)

### Hard questions = gold

Nếu ai hỏi câu khó bạn không trả lời ngay được → ghi xuống, follow up:
- "Mình note câu này, gửi answer trong 24h."
- Sau demo: thực sự research + reply.

---

## 🔄 60-day retrospective (14:30-15:30)

### Format: Start / Stop / Continue / More-of / Less-of

Solo (hoặc với mentor) — viết Markdown:

```markdown
# 60-day Retrospective

## What went well (Continue)
- ...
- ...

## What didn't (Stop)
- ...
- ...

## What I'll do differently (Start)
- ...

## More of
- ...

## Less of
- ...
```

### Reflection prompts

Trả lời thật, không sugarcoat:

1. **Skill jump**: kỹ năng nào tăng nhiều nhất? Đo bằng gì? (vd: "trước phải Google `Optional.map` syntax mỗi lần, giờ không")

2. **AI relationship**: phase 0 vs phase 6, cách dùng AI khác nhau ra sao?

3. **Ngược lại**: kỹ năng nào không tăng / giảm? Tại sao? (vd: "Java I/O, không touch nhiều")

4. **Theory vs practice**: phần nào học theory mà không apply? Phần nào practice mà không hiểu sâu?

5. **Time spent**: đã chi ___ giờ. Nhìn lại, phân bổ optimal không? (vd: "phase 4 quá lâu, phase 5 vội")

6. **Imposter syndrome**: lúc nào fake nhất? Lúc nào real confidence?

7. **Energy**: ngày nào burnout nhất? Pattern gì nhận ra?

8. **Mentor / community**: ai support nhiều nhất? Cảm ơn họ.

### Quantified outcomes

- Files committed: ___
- LOC written: ___
- Tests: ___
- PRs merged: ___
- Mini-projects shipped: ___
- Days streak (consistent practice): ___

### Self-eval delta

So sánh self-eval Day 59 với baseline Day 0 (prerequisites self-assessment):

| Skill | Day 0 | Day 60 | Delta |
|---|---|---|---|
| Java | 2/4 | 3/4 | +1 |
| Spring Boot | 1/4 | 3/4 | +2 |
| Angular | 1/4 | 3/4 | +2 |
| ... | ... | ... | ... |

---

## 🎯 90-day forward plan (15:30-16:30)

### Career level: middle → senior trajectory

Trong 6-12 tháng tới, focus 3-4 areas thay vì 10:

#### 1. Depth in 1 area (pick 1)
- **Backend systems**: distributed systems patterns, event-driven, data pipelines
- **Frontend platform**: design systems, perf optimization, frontend architecture
- **Infra/DevOps**: Kubernetes deep, IaC, SRE
- **AI engineering**: agents at scale, evaluation, prompt platforms

→ Pick **one**. Stop being "fullstack of all trades, master of none".

#### 2. Production experience
- Ship 1-2 features at workplace where YOU own end-to-end
- On-call rotation: handle 1 P1 incident
- Lead 1 design review
- Mentor 1 junior

#### 3. Public output
- 1 blog post / month về what you learned
- Speak at meetup once
- Contribute 3 PRs to open source

#### 4. Stay sharp on AI
- Follow Anthropic / OpenAI / model releases
- Try new tools (every 2 weeks: 1 hour exploration)
- Build 1 personal AI tool / quarter

### 90-day SMART goals

```
By [Date + 30 days]:
- [ ] Ship feature X end-to-end at work
- [ ] Write blog post about lesson Y from capstone
- [ ] Read book Z

By [Date + 60 days]:
- [ ] Lead design review for project P
- [ ] Speak at internal tech talk
- [ ] Contribute first PR to OSS project Q

By [Date + 90 days]:
- [ ] Mentor junior J on first feature
- [ ] Write second blog post
- [ ] Take feedback from manager about scope expansion → middle/senior promo conversation
```

### What to drop

Cũng important: list những thứ STOP doing:
- [ ] Stop reading every newsletter — pick 3 cao chất lượng
- [ ] Stop tutorial-hopping — finish 1 deep dive trước khi pick next
- [ ] Stop quá tự critical về code AI-generated — calibrate by mutation tests, not gut

---

## 📚 Resources cho tương lai

### Books to read next 6 months
1. *Designing Data-Intensive Applications* — Kleppmann (always)
2. *Software Engineering at Google* — Winters et al.
3. *The Pragmatic Programmer* (re-read with fresh eyes)
4. *Staff Engineer's Path* — Reilly (nếu định senior+)
5. 1 book ngoài tech (philosophy / fiction / history) — perspective.

### Newsletters / blogs
- [Pragmatic Engineer](https://newsletter.pragmaticengineer.com/) — Gergely Orosz
- [High Scalability](http://highscalability.com/)
- [InfoQ](https://www.infoq.com/) — architecture trends
- Anthropic blog
- Spring blog
- Angular blog

### Conferences (live or recordings)
- Spring I/O
- AngularConnect
- KubeCon
- QCon
- Local meetups: Vietnam JUG, Vietnam Web Summit

### Communities
- r/java, r/Angular2, r/ExperiencedDevs
- Vietnam Developer Community (Telegram, Discord)
- LinkedIn — connect mentor + classmates

---

## 🤖 Final AI Pair Programming Task

**Generate forward learning plan** với Claude:

> "Đây là retrospective 60 ngày của tôi (paste). Self-eval scores (paste). Career goal: middle → senior trong 12 tháng. Generate detailed 90-day plan:
> - Weekly themes
> - Books / courses
> - Projects to build
> - Skills to deepen
> - How to measure progress
>
> Make it realistic — tôi work full-time, có ~10h/week cho self-study."

Save plan tại `forward-plan.md`. Review monthly.

---

## 🎉 Celebrate (16:30-17:00)

Seriously. 60 ngày là dài. Bạn đã ship:
- ___ files of code
- ___ tests
- 8 mini-projects
- 1 capstone production-deployed
- ___ pull requests
- ___ PRs reviewed (tự + AI + mentor)

**Things to do today**:
- Tell someone you're proud of (call mom, partner, friend)
- Treat yourself — meal, book, day off
- Update LinkedIn / CV với new skills
- Post about it (if comfortable) — share key learning

---

## 📝 Final journal entry

Viết 500-1000 từ trên paper / journal. Prompt:

> Hôm nay là Day 60. Một năm trước, tôi ở đâu so với bây giờ? Một năm sau, tôi muốn ở đâu? Lời nhắn cho self-Day-1 nếu được gửi ngược: bạn nói gì?

Lưu lại. Đọc 3 tháng nữa. Đọc 1 năm nữa.

---

## ✅ Final self-check

- [ ] Capstone demo đã thực hiện
- [ ] Feedback ghi nhận
- [ ] Retrospective viết xong
- [ ] 90-day plan có
- [ ] Update LinkedIn / portfolio
- [ ] Cảm ơn mentor + community
- [ ] Celebrate đúng nghĩa

## 📎 References

- [Charity Majors — The Engineer / Manager Pendulum](https://charity.wtf/2017/05/11/the-engineer-manager-pendulum/)
- [Lara Hogan — Career Conversations](https://larahogan.me/career-cold-storage/)
- Tanya Reilly — *The Staff Engineer's Path*
- [12-week Year](https://12weekyear.com/) — quarterly planning

## 🎓 Mentor's note

Hai năm nữa nhìn lại 60 ngày này, bạn sẽ thấy:
- Code bạn write hôm nay → "trẻ con"
- Decisions hôm nay → có cái sai
- Knowledge hôm nay → outdated 50%

Đó **không phải** vấn đề. Đó là dấu hiệu **bạn đã grow**.

Cái stay là:
- Mindset: spec trước, code sau
- Habit: write tests, write docs, observe production
- Discipline: AI là tool, không phải replacement
- Curiosity: học thứ mới mỗi tuần

Chúc lên đường. Đi xa.

— *Senior engineer mentor*
