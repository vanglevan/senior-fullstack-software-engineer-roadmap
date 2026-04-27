# ✅ Pull Request Checklist

> Copy nội dung dưới vào PR description. Tick từng mục **trước khi** request review.

---

## Summary

<!-- 1–3 câu: PR này làm gì, tại sao -->

**Type**: <!-- feat / fix / refactor / docs / test / chore / perf / build -->
**Issue / Ticket**: <!-- e.g., Closes #42 -->

---

## What changed

<!-- Bullet 3–7 dòng — cụ thể, không chung chung -->
- 
- 
- 

---

## Screenshots / Videos (UI changes)

<!-- Nếu có thay đổi UI — đính kèm screenshot before/after, hoặc 30s screen recording -->

| Before | After |
|---|---|
|  |  |

---

## Author Self-Check ✅

### Code quality
- [ ] Code chạy được local (backend + frontend)
- [ ] Không có `console.log`, `System.out.println`, debug code sót lại
- [ ] Không có `TODO` / `FIXME` thiếu issue link
- [ ] Naming rõ ràng, không viết tắt khó hiểu
- [ ] Không có duplicate code lớn (DRY)
- [ ] Không có hard-coded value (số magic, URL, secret)

### Tests
- [ ] Có **unit test** cho mọi public method mới
- [ ] Có **integration test** cho endpoint mới
- [ ] Có **E2E test** nếu là user-facing feature lớn
- [ ] Edge cases: null, empty, error, unauthorized → có test
- [ ] Test chạy xanh local (backend + frontend)
- [ ] Coverage không giảm hơn **1%** (xem CI report)

### Docs & API
- [ ] Đã update **OpenAPI spec** (nếu thay đổi REST API)
- [ ] Đã update `README.md` (nếu thay đổi setup/run)
- [ ] Đã update `CLAUDE.md` (nếu đổi convention/folder structure)
- [ ] Đã thêm **ADR** (nếu là architectural decision lớn)
- [ ] Javadoc / TSDoc cho public API mới

### Security
- [ ] Không commit **secret, API key, password, JWT**
- [ ] Input mới: có **validation** (Bean Validation / Angular forms)
- [ ] Endpoint mới: có **authorization check** (Spring Security / route guard)
- [ ] Không log PII (email, password, token, full credit card…)
- [ ] SQL: dùng JPA params hoặc PreparedStatement (no string concat)

### Database
- [ ] Migration là **idempotent** (chạy lại không lỗi)
- [ ] Migration **không sửa file V cũ** — tạo file mới
- [ ] Index cho cột query thường xuyên / `WHERE` / `JOIN`
- [ ] Migration đã test trên DB sạch local
- [ ] Có rollback plan (đổi tên cột → migration revert được không?)

### Performance
- [ ] Query không có **N+1** (kiểm tra Hibernate log)
- [ ] Không load entity quá lớn không cần (dùng projection / DTO query)
- [ ] Frontend: không re-render lặp lại không cần (`OnPush` + signals)
- [ ] Bundle size không tăng > 50KB (nếu tăng — giải thích)

### Conventions
- [ ] Conventional Commits: `feat: ...`, `fix: ...`
- [ ] Branch name: `feature/<ticket>-<desc>` hoặc `fix/<ticket>-<desc>`
- [ ] Linter sạch (`./mvnw verify`, `pnpm lint`)
- [ ] Code formatter chạy (`./mvnw spotless:apply`, `pnpm format`)

### CI / CD
- [ ] **Tất cả checks GitHub Actions xanh**
- [ ] Coverage report attached (link CI artifact)
- [ ] Không có warning mới trong build log

---

## Reviewer Checklist (cho người review)

### Architecture & Design
- [ ] Code đặt đúng layer (controller → service → repository)?
- [ ] Tách concern hợp lý (single responsibility)?
- [ ] Dùng đúng pattern dự án đang follow?
- [ ] Không over-engineer (YAGNI) hay under-engineer?

### Logic
- [ ] Logic chính xác, không edge case bị bỏ
- [ ] Race condition / concurrency: có rủi ro không?
- [ ] Error handling: thông báo lỗi user-friendly, log đủ context

### Test
- [ ] Test thật sự test logic, không phải fake assertion (`assertThat(true).isTrue()`)
- [ ] Test name mô tả rõ scenario (`shouldReturnEmptyListWhenUserHasNoWorkspaces`)
- [ ] Test dễ đọc (Arrange-Act-Assert rõ ràng)

### Security & Privacy
- [ ] Không lộ data nhạy cảm
- [ ] Authorization đúng (admin-only endpoint không bị user thường gọi được)
- [ ] CORS / CSP / headers vẫn đúng

### Documentation
- [ ] Comment giải thích **tại sao**, không phải **cái gì**
- [ ] PR description đủ context để hiểu mà không cần hỏi

---

## AI Pair Programming Disclosure

<!-- Tuỳ chọn nhưng khuyến khích: -->
- [ ] PR này có **AI-generated code** (Claude/Cursor/Copilot)
- [ ] Tôi đã **review từng dòng**, không copy-paste mù
- [ ] Tôi đã **chạy & test** code đó, không tin vào output AI một mình
- [ ] Tôi đã verify AI **không hallucinate API/dependency**

---

## Risk & Rollback

**Risk level**: 🟢 Low / 🟡 Medium / 🔴 High

**Rollback plan**:
<!-- Nếu PR này deploy lên prod gây bug, rollback thế nào? -->
- 
- 

---

## Out of scope (cho PR này)

<!-- Liệt kê thứ liên quan nhưng KHÔNG làm trong PR này — tránh scope creep -->
- 
- 

---

> 🚦 **Status**: Draft → Ready for review → Changes requested → Approved → Merged
