# 00 — Prerequisites: Yêu cầu trước khi bắt đầu

> **Đọc kỹ file này. Nếu chưa đạt → dành 3-5 ngày bù trước khi vào Day 1.**

---

## 🎯 Mục tiêu

Plan 60 ngày này được thiết kế cho người **đã biết lập trình cơ bản**, không phải zero-to-hero. Nếu mentee thiếu nền tảng dưới đây, sẽ bị "ngộp" rất nhanh ở Phase 1-2.

---

## ✅ Yêu cầu Bắt buộc (Required)

### Programming fundamentals
- [ ] Hiểu biến, kiểu dữ liệu, control flow (if/else, loop)
- [ ] Hiểu function, parameters, return values, scope
- [ ] Hiểu array, list, map (collection)
- [ ] Đã code ít nhất **300 dòng code** một ngôn ngữ bất kỳ (Java, JS, Python, C#, ...)

### OOP basics
- [ ] Hiểu class, object, instance
- [ ] Hiểu inheritance, polymorphism, encapsulation, abstraction
- [ ] Đã từng viết class có method và properties

### Git basics
- [ ] Biết `git init`, `clone`, `add`, `commit`, `push`, `pull`
- [ ] Biết tạo branch, merge, resolve conflict cơ bản
- [ ] Có account GitHub và đã push ít nhất 1 repo

### HTTP & Web basics
- [ ] Hiểu request/response cycle
- [ ] Hiểu HTTP methods (GET/POST/PUT/DELETE/PATCH)
- [ ] Hiểu status codes (2xx, 3xx, 4xx, 5xx)
- [ ] Biết JSON là gì, đọc/viết được JSON

### SQL basics
- [ ] Biết viết SELECT, INSERT, UPDATE, DELETE
- [ ] Hiểu JOIN cơ bản (INNER, LEFT)
- [ ] Hiểu khái niệm primary key, foreign key

### Tiếng Anh đọc hiểu
- [ ] Đọc được documentation tiếng Anh ở mức cơ bản
- [ ] Biết tra Google + đọc Stack Overflow

---

## 🟡 Yêu cầu Khuyến nghị (Recommended)

Nếu có thì học sẽ nhanh hơn **đáng kể**:

- [ ] Đã code Java (hoặc C#/Kotlin) cơ bản — biết đến `class`, `interface`, `static`, `final`
- [ ] Đã code JavaScript hoặc TypeScript — biết đến `let/const`, arrow function, async/await
- [ ] Hiểu khái niệm REST API và đã từng gọi API
- [ ] Hiểu khái niệm async/Promise
- [ ] Biết cách đọc stack trace để debug
- [ ] Đã dùng IDE như VS Code hoặc IntelliJ

---

## 🔴 Yêu cầu về Hardware & Environment

### Máy tính
- **RAM tối thiểu**: 16GB (8GB sẽ rất chật vật khi chạy IntelliJ + Docker + Chrome)
- **Disk trống**: ≥ 50GB (Docker images + node_modules ăn nhiều)
- **OS**: macOS, Linux, hoặc Windows 11 với WSL2

### Internet
- Tốc độ ổn định để download dependencies, xem video, dùng AI tools (cloud-based)
- Không bị firewall chặn các domain: `repo1.maven.org`, `registry.npmjs.org`, `github.com`, `api.anthropic.com`

### Tài khoản cần tạo (miễn phí)
- [ ] GitHub account
- [ ] Anthropic / Claude account (cho Claude Code)
- [ ] Docker Hub account (optional)

---

## 📊 Self-assessment Quiz

Tự kiểm tra trước Day 1. Nếu **trả lời được ≥ 80% câu** → ready. Nếu < 60% → cần ôn thêm.

**Java / OOP:**
1. Sự khác nhau giữa `class` và `object`?
2. `private`, `protected`, `public` khác nhau ở đâu?
3. Interface và abstract class khác nhau thế nào?
4. ArrayList và LinkedList khác nhau ra sao?

**JavaScript / TypeScript:**
5. `var`, `let`, `const` khác nhau ở đâu?
6. Arrow function khác function thường ở chỗ nào (về `this`)?
7. Promise là gì? `await` làm gì?
8. `==` và `===` khác nhau thế nào?

**Web / HTTP:**
9. CORS là gì? Khi nào gặp lỗi CORS?
10. Status code 401 và 403 khác nhau ra sao?
11. Cookie và LocalStorage khác nhau thế nào?

**Git:**
12. Khi `git pull` bị conflict, bạn xử lý sao?
13. `git rebase` và `git merge` khác nhau ở đâu?

**SQL:**
14. Viết câu SQL: lấy 10 user mới đăng ký nhất từ bảng `users`.
15. Khi nào dùng INNER JOIN, khi nào dùng LEFT JOIN?

> 💡 Đáp án trong `references/glossary.md` (dạng ngắn gọn). Nếu không trả lời được → đọc 1 trong các tài liệu refresh ở dưới.

---

## 📚 Tài liệu Refresh (nếu thiếu)

### Java/OOP cơ bản
- 📺 [Java Brains YouTube channel](https://www.youtube.com/@Java.Brains)
- 📖 [Head First Java, 3rd Edition](https://www.oreilly.com/library/view/head-first-java/9781492091646/) (sách)
- 🎓 [Java Programming MOOC by University of Helsinki](https://java-programming.mooc.fi/) — miễn phí, chất lượng cực tốt

### JavaScript/TypeScript cơ bản
- 📺 [Net Ninja - Modern JavaScript](https://www.youtube.com/@NetNinja)
- 📖 [JavaScript.info](https://javascript.info/) — best free resource
- 📖 [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)

### Git
- 📺 [Atlassian Git Tutorials](https://www.atlassian.com/git/tutorials)
- 🎮 [Learn Git Branching](https://learngitbranching.js.org/) — interactive game

### HTTP / Web fundamentals
- 📖 [MDN Web Docs - HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP)
- 📖 [HTTP/3 Explained](https://http3-explained.haxx.se/)

### SQL
- 🎮 [SQLZoo](https://sqlzoo.net/) — interactive
- 📖 [PostgreSQL Tutorial](https://www.postgresqltutorial.com/)

---

## ⏱️ Time Budget Realistic

Plan 60 ngày này yêu cầu **5-7 tiếng/ngày** (bao gồm theory + practice + journal).

| Schedule | Hours/day | Suitable for |
|---|---|---|
| Full-time learner | 7-8h | Bootcamp style, làm full-time |
| Working junior | 5-6h | Sau giờ làm + cuối tuần |
| Part-time | 3-4h | → Cần extend lên 90 ngày |

---

## 🚦 Quyết định: Sẵn sàng hay chưa?

✅ **Sẵn sàng vào Day 1 nếu:**
- Đạt ≥ 80% checklist Required
- Trả lời được ≥ 80% quiz
- Có đủ máy tính + thời gian
- Có động lực rõ ràng (lý do bạn muốn thành middle fullstack)

⚠️ **Cần delay 1-2 tuần nếu:**
- Chỉ đạt 60-80% checklist
- Quiz đúng 60-80%
- → Dành 1-2 tuần ôn lại fundamentals trước

❌ **Chưa nên vào plan này nếu:**
- < 60% checklist hoặc quiz
- Chưa từng code project nào hoàn chỉnh
- → Học cơ bản 1-2 tháng trước, sau đó quay lại

---

## 📝 Bài tập trước Day 1

Để mentee "warm up" và mentor đánh giá level:

**Bài tập 1: Tạo 1 project Java console**
- Class `Person` với name, age, email
- Class `PersonService` với methods: `addPerson`, `findByName`, `listAll`
- Lưu trong `ArrayList`
- Có main method demo

**Bài tập 2: Tạo 1 trang HTML + JS đơn giản**
- Form nhập tên, email
- Khi submit, hiển thị danh sách bên dưới
- Lưu trong array trong memory (không cần backend)

**Bài tập 3: Push cả 2 lên GitHub**
- 2 repo riêng
- README có mô tả
- Có ít nhất 3 commit có ý nghĩa

> ⏰ **Deadline**: hoàn thành trước Day 1.
> Mentor sẽ review để biết level thực tế của mentee.

---

**Tiếp theo**: `01-roadmap-overview.md` để xem tổng quan toàn bộ plan.
