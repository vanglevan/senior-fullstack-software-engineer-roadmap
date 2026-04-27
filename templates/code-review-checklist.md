# 🔍 Code Review Checklist (cho Reviewer)

> Dùng khi review PR của người khác — hoặc tự review PR của mình trước khi gửi.
> **Mục tiêu**: review **tốt hơn** chứ không phải **lâu hơn**. 30 phút review chất lượng > 2 giờ review hời hợt.

---

## 0. Mindset trước khi review

- 🤝 Review code, **không review người**.
- 🎯 Tìm cách giúp tác giả ship được, không phải để "khoe biết".
- 💬 Comment với **lý do**: `// nit:`, `// suggest:`, `// blocking:`.
- ✅ Approve nếu **tốt enough cho prod**, không phải "perfect".

---

## 1. First pass — 5 phút (Big picture)

- [ ] PR description **đủ context** (mục đích, what changed, screenshots)?
- [ ] **Scope đúng** — không quá lớn (>500 LOC nên chia)?
- [ ] **Title rõ ràng**, theo Conventional Commits?
- [ ] CI **xanh**?
- [ ] **Đủ tests**? (xem coverage diff nếu có)

> ⛔ **Stop nếu**: PR > 1000 LOC không có lý do chính đáng → request split.

---

## 2. Architecture & Design

- [ ] Code đặt **đúng layer**?
  - Controller: nhận HTTP, validate, call service, trả response.
  - Service: business logic, transactional boundary.
  - Repository: data access only.
  - Domain: pure logic, no Spring annotation.
- [ ] **Single Responsibility** — class/method làm 1 việc?
- [ ] **DRY** — có duplication có thể extract?
- [ ] **YAGNI** — có abstraction sớm không cần thiết không?
- [ ] **SOLID** — đặc biệt là **Dependency Inversion**: service phụ thuộc interface, không impl.
- [ ] Có **leaky abstraction**? (e.g., entity expose ra controller)

---

## 3. Logic & Correctness

- [ ] **Edge cases**:
  - [ ] `null` / empty input
  - [ ] Empty list, empty string
  - [ ] Out of range (negative, zero, max int)
  - [ ] Concurrent access / race condition
  - [ ] Network failure, timeout
- [ ] **Error handling**:
  - [ ] Catch đúng exception (không `catch (Exception e)` rỗng)
  - [ ] Log đủ context để debug (không chỉ log message, log cả ID/userId)
  - [ ] User thấy error message thân thiện
- [ ] **Off-by-one** errors (loop, range, slice)
- [ ] **Date/time**:
  - [ ] Dùng `Instant` / `OffsetDateTime` (UTC), không `Date`
  - [ ] Frontend hiển thị theo timezone user
- [ ] **Money**: `BigDecimal`, không `double`!

---

## 4. Tests

- [ ] **Unit tests**:
  - [ ] Test **public behavior**, không test private method
  - [ ] AAA pattern rõ (Arrange / Act / Assert)
  - [ ] Một test = một assertion logic chính
  - [ ] Test name: `should<Behavior>When<Condition>` hoặc plain English
  - [ ] Mock vừa đủ, không over-mock
- [ ] **Integration tests**:
  - [ ] Có cho mọi endpoint mới
  - [ ] Test với **real database** (Testcontainers)
  - [ ] Test 200, 400, 401, 403, 404, 422, 500 paths
- [ ] **E2E tests** (Playwright):
  - [ ] Cho critical user journey (auth, checkout, …)
- [ ] **Test data**:
  - [ ] Builder / factory, không inline 50 dòng setup
  - [ ] Cleanup giữa tests (no flaky)
- [ ] **Coverage**: không giảm > 1%

---

## 5. Security

- [ ] **Authentication**: endpoint mới có `@PreAuthorize` / route guard?
- [ ] **Authorization**: user A có truy cập được data của user B không? (IDOR)
- [ ] **Input validation**: `@Valid` + `@NotNull`, `@Size`, …
- [ ] **Output sanitization**: không return password hash / token / PII
- [ ] **SQL**: JPA params, không string concat
- [ ] **XSS**: Angular sanitize default; nếu dùng `[innerHTML]` → có `DomSanitizer`
- [ ] **CSRF**: REST stateless dùng JWT → OK; nếu cookie session → cần CSRF token
- [ ] **Logs**: không log password, token, full email, full credit card
- [ ] **Secrets**: không hardcode, dùng env / config server
- [ ] **File upload**: validate MIME type, size, không cho upload `.jsp`, `.html`, `.exe`
- [ ] **Open redirect**: validate URL đích trước khi `redirect:`
- [ ] **CORS**: whitelist origin, không `*` trên prod

---

## 6. Performance

- [ ] **Database**:
  - [ ] Query không có **N+1** (check Hibernate log với `spring.jpa.show-sql=true`)
  - [ ] Có **index** cho cột query/`WHERE`/`JOIN`?
  - [ ] Pagination cho list endpoint (không return 100k record)
  - [ ] Dùng **projection / DTO query** thay vì load full entity nếu chỉ cần vài field
- [ ] **Caching**:
  - [ ] Có cache cho data ít đổi? (`@Cacheable`)
  - [ ] Cache invalidation đúng?
- [ ] **Frontend**:
  - [ ] `OnPush` change detection
  - [ ] `trackBy` trong `@for`
  - [ ] Lazy load module / image
  - [ ] Bundle size không tăng đột biến
- [ ] **Async/concurrency**:
  - [ ] Long task → async (`@Async`, virtual thread, message queue)?
  - [ ] Không block thread (sleep, busy wait)

---

## 7. Readability

- [ ] **Naming**:
  - [ ] Variable/method name **mô tả ý nghĩa**, không viết tắt khó hiểu
  - [ ] Boolean: `isXxx`, `hasXxx`, `canXxx`
  - [ ] Method: verb (`getUser`, `saveTask`, `validate`)
- [ ] **Function size**:
  - [ ] Method < 30 dòng (lý tưởng)
  - [ ] Class < 300 dòng
- [ ] **Comments**:
  - [ ] Giải thích **tại sao**, không phải **cái gì**
  - [ ] Không có comment lỗi thời (code đã đổi, comment cũ)
  - [ ] Javadoc cho public API
- [ ] **Magic numbers / strings**: extract thành constant
- [ ] **Indentation / formatting**: theo style project (Spotless / Prettier)

---

## 8. Database / Migrations

- [ ] Migration **không sửa V cũ** — tạo V mới
- [ ] Migration **idempotent** (rerun không lỗi)
- [ ] **Reversible** (có cách rollback)
- [ ] **Index** cho cột mới được query thường xuyên
- [ ] **NOT NULL** với default value cho cột mới (tránh fail trên data cũ)
- [ ] Test migration trên **DB sạch + DB có data thật** (clone prod, anonymized)

---

## 9. API Contract

- [ ] **OpenAPI spec** đã update?
- [ ] **Backward compatible**? (không break client cũ)
  - Thêm field optional → OK
  - Đổi tên / xóa field → cần versioning
- [ ] **HTTP status codes** đúng:
  - 200 OK cho GET/PUT thành công
  - 201 Created cho POST tạo mới + `Location` header
  - 204 No Content cho DELETE thành công
  - 400 Bad Request cho client error
  - 401 Unauthorized (chưa login)
  - 403 Forbidden (login rồi nhưng không có quyền)
  - 404 Not Found (resource không tồn tại)
  - 409 Conflict (duplicate, version mismatch)
  - 422 Unprocessable Entity (validation fail)
- [ ] **Error response** theo RFC 7807 (Problem Details)
- [ ] **Pagination**: theo convention dự án (page/size hoặc cursor)

---

## 10. AI-Generated Code Specific Checks

> Trong 2026 nhiều code do AI sinh — cần check kỹ hơn.

- [ ] **API có thật không**? (Spring Boot có method/class này không?)
- [ ] **Version đúng không**? (Code dùng API Spring Boot 2 nhưng project là 4)
- [ ] **Pattern phù hợp với project**? (AI có thể generate pattern khác — không sai nhưng không nhất quán)
- [ ] **Edge case AI thường bỏ**:
  - Null safety
  - Empty collection
  - Concurrent modification
  - Resource cleanup (try-with-resources)
- [ ] **Test do AI viết**: có test thật sự logic, hay chỉ test "method không throw"?
- [ ] **Comments do AI viết**: thường thừa, redundant — clean up

---

## 11. Communication when reviewing

### Comment prefixes (giúp tác giả prioritize)

| Prefix | Meaning | Block merge? |
|---|---|---|
| `nit:` | Nitpick — sửa thì tốt, không sửa cũng OK | ❌ |
| `question:` | Hỏi để hiểu, không nhất thiết là vấn đề | ❌ |
| `suggest:` | Suggestion, tác giả cân nhắc | ❌ |
| `issue:` | Vấn đề thật — nên sửa | ⚠️ |
| `blocking:` | Phải sửa trước khi merge | ✅ |
| `praise:` | Khen — đoạn này hay! | ❌ |

### Tone

✅ **Tốt**:
- "blocking: hàm này có N+1 ở dòng 42. Fix bằng `@EntityGraph` hoặc fetch join, ví dụ: …"
- "suggest: extract const cho 86400 thành `SECONDS_PER_DAY` để dễ đọc hơn."
- "praise: cách bạn split signal computed ở đây đẹp ghê!"

❌ **Tránh**:
- "Code này tệ" (không cụ thể)
- "Sao lại làm thế này?" (passive aggressive)
- "Tôi sẽ làm khác" (không nói cách khác là gì)

---

## 12. Approval criteria

✅ **Approve khi**:
- Code đúng, đủ test, đủ doc.
- Không còn `blocking:` comment.
- Còn `nit:` / `suggest:` — tác giả có thể fix sau hoặc bỏ qua.

🔄 **Request changes khi**:
- Có `blocking:` issue.
- Logic sai, security hole, performance regression rõ.

💬 **Comment (no approval) khi**:
- Cần thêm context / thảo luận trước khi quyết.

---

## 13. Time guidelines

| PR size | Review time |
|---|---|
| < 100 LOC | 15 min |
| 100–300 LOC | 30 min |
| 300–500 LOC | 45–60 min |
| > 500 LOC | Request split, hoặc spread 2 sessions |

---

> 🎯 **Mục tiêu cuối**: code merge vào main không phải "perfect", mà là **safe, tested, maintainable, có thể rollback**.
