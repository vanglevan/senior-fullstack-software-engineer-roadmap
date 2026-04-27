# Day 56: AI-Assisted Migration - Migrate codebase một cách an toàn

## 🎯 Mục tiêu

- Hiểu tại sao migration là use case **đỉnh** cho AI (boring, mechanical, scoped)
- Setup workflow migration multi-step: analyze → plan → execute → verify
- Practice 3 migration: Java 17→25, Spring Boot 3→4, Angular 17→21
- Biết khi nào dùng OpenRewrite/codemod thay vì AI
- Tránh "AI làm 80%, 20% còn lại tốn 80% thời gian"

**Time budget**: 6 hours

---

## 📚 Lý thuyết (75 min)

### 1. Migration types

| Type | Ví dụ | AI fit |
|---|---|---|
| Language version | Java 17 → 25 | ⭐⭐⭐⭐⭐ |
| Framework major | Spring Boot 3 → 4 | ⭐⭐⭐⭐ |
| Library swap | RestTemplate → RestClient | ⭐⭐⭐⭐⭐ |
| Pattern modernize | for-loop → Stream | ⭐⭐⭐⭐ |
| Architecture rewrite | Monolith → Microservices | ⭐⭐ (chỉ giúp pieces) |
| Database migration | MySQL → PostgreSQL | ⭐⭐⭐ |
| Frontend framework | React → Angular | ⭐⭐ (semantics khác) |

### 2. AI vs Codemod (OpenRewrite, jscodeshift, ts-morph)

| Aspect | Codemod | AI |
|---|---|---|
| Determinism | Cao (cùng input → cùng output) | Thấp |
| Speed | Rất nhanh (parse AST) | Chậm (token gen) |
| Coverage | Tốt cho pattern xác định | Tốt cho ambiguous cases |
| Setup cost | Cao (viết recipes) | Thấp (prompt) |
| Quality control | Recipe được test | Output cần verify mỗi lần |

**Quy tắc**:
- Pattern lặp lại 100+ lần, deterministic → **codemod** (OpenRewrite)
- Pattern có context-dependent decisions → **AI**
- One-off fix → AI nhanh hơn
- Hỗn hợp: dùng codemod làm 80%, AI handle edge cases

### 3. Migration workflow chuẩn

```
Phase 1: ANALYZE (1-2 days)
├─ Inventory: bao nhiêu files, modules?
├─ Dependency graph: cái gì phụ thuộc cái gì?
├─ Breaking changes: list từ release notes
└─ Risk assessment: critical paths?

Phase 2: PLAN (1 day)
├─ Order: dependencies first
├─ Batch size: 1 module / sprint
├─ Rollback plan
└─ Communication: stakeholders biết

Phase 3: EXECUTE (2-N days)
├─ Branch per batch
├─ AI/codemod làm bulk
├─ Human review diff
├─ Run tests (unit, integration, E2E)
└─ Performance benchmark before/after

Phase 4: VERIFY (1 day)
├─ Smoke test full app
├─ Canary deploy 5%
├─ Monitor metrics 24-48h
└─ Full rollout
```

### 4. Pitfalls cụ thể

**Pitfall 1: "AI just rewrote everything"**
- AI không hiểu intent → đổi formatting, naming, structure không cần thiết
- Diff 5000 lines, review impossible
- **Fix**: prompt chỉ rõ "Only change X. Keep all other code, formatting, comments identical."

**Pitfall 2: Behavior change ngầm**
- Migration đổi default behavior nhẹ → tests vẫn pass nhưng prod fail
- Vd: Spring Boot 3→4 đổi default JSON serialization của LocalDateTime
- **Fix**: integration tests cover JSON shape, contract tests, before/after diff API responses

**Pitfall 3: Test rot**
- Migration làm 100 test fail → AI tự sửa test → tests bây giờ wrong nhưng pass
- **Fix**: investigate WHY test fail, không "fix until green"

**Pitfall 4: Deps không update đồng bộ**
- Update Spring Boot, không update transitive deps → conflict at runtime
- **Fix**: `mvn dependency:tree` so sánh, lock versions trong BOM

**Pitfall 5: Nuôi 2 versions song song**
- Bắt đầu migrate 50% rồi dừng → maintain 2 codebases nửa năm
- **Fix**: migration phải có deadline cứng, không "migrate dần dần forever"

---

## 🧪 Code-along: 3 migrations (180 min)

### Migration 1: Java 17 → Java 25 (60 min)

**Step 1: Inventory**
```bash
# Đếm files
find src -name "*.java" | wc -l

# Tìm patterns sẽ thay đổi
grep -rn "instanceof " src --include="*.java" | wc -l   # → pattern matching
grep -rn "switch (" src --include="*.java" | wc -l       # → switch expressions
grep -rn "new Thread" src --include="*.java" | wc -l    # → virtual threads
grep -rn "Collections.unmodifiable" src                  # → factory methods
```

**Step 2: Update pom.xml**
```xml
<properties>
    <java.version>25</java.version>
    <maven.compiler.source>25</maven.compiler.source>
    <maven.compiler.target>25</maven.compiler.target>
</properties>
```

```bash
# Re-compile, thấy warnings
mvn clean compile -X 2>&1 | grep -i "warning\|deprecated"
```

**Step 3: AI batch — Modernize patterns**
```
Tôi có file UserService.java (paste). Modernize cho Java 25:
1. instanceof + cast → pattern matching
2. switch statement với multiple case → switch expression
3. new ArrayList<>(); add(); add(); → List.of() nếu immutable
4. Anonymous class implementing 1 method → lambda
5. Optional chains lằng nhằng → Optional methods (map, flatMap, orElseGet)

KHÔNG đổi: business logic, method signatures, package structure, formatting style.
Output: full file mới, đánh dấu mỗi thay đổi với comment // MODERNIZED.
```

**Step 4: Verify**
```bash
mvn clean test
# Chạy tests cũ — phải pass
mvn versions:display-dependency-updates  # check deps cần update không
```

**Step 5: Virtual threads** (chỉ làm sau khi tests stable)
```java
// Old
@Bean
ExecutorService executor() {
    return Executors.newFixedThreadPool(20);
}

// New
@Bean
ExecutorService executor() {
    return Executors.newVirtualThreadPerTaskExecutor();
}
```

⚠️ Cẩn thận: virtual threads không phù hợp với CPU-bound work, hoặc code dùng synchronized blocks (pinning).

### Migration 2: Spring Boot 3.x → 4.0 (60 min)

**Reference**: Spring Boot 4 Migration Guide (giả định released)

**Step 1: Update parent**
```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>4.0.5</version>
</parent>
```

**Step 2: Use OpenRewrite recipe**
```xml
<plugin>
    <groupId>org.openrewrite.maven</groupId>
    <artifactId>rewrite-maven-plugin</artifactId>
    <configuration>
        <activeRecipes>
            <recipe>org.openrewrite.java.spring.boot4.UpgradeSpringBoot_4_0</recipe>
        </activeRecipes>
    </configuration>
</plugin>
```
```bash
mvn rewrite:run
```

→ Codemod handle 80% breaking changes automatically.

**Step 3: AI handle edge cases**
```
Tôi vừa chạy OpenRewrite recipe Spring Boot 4 upgrade. Còn 12 compile errors:
[paste error log]

Cho mỗi error: explain root cause, suggest fix. KHÔNG fix tự động — tôi muốn hiểu trước.
```

**Step 4: Common SB4 changes** (giả định):
- `WebMvcConfigurer.addCorsMappings` API đổi
- `JwtAuthenticationConverter` package đổi
- Default Tomcat → Netty option mặc định
- `application.yml` properties rename

→ Cho mỗi change: AI generate diff, human review.

**Step 5: Run integration + contract tests**
```bash
mvn verify  # full integration tests
# Pact contract tests vẫn pass?
```

### Migration 3: Angular 17 → 21 (60 min)

**Step 1: ng update plan**
```bash
ng update --next   # see what's available
ng update @angular/core@18 @angular/cli@18  # incremental
# rồi 18→19, 19→20, 20→21
```

⚠️ KHÔNG nhảy 17→21 trực tiếp. Update từng major.

**Step 2: AI handle deprecated APIs**
```
Đây là build output sau ng update tới Angular 21:
[paste warnings]

Có 30 deprecation warnings:
- *ngIf → @if
- *ngFor → @for
- ng-template với *ngTemplateOutlet → @if/control flow
- HttpClientModule → provideHttpClient

Cho mỗi pattern, generate codemod (regex hoặc ts-morph script). Tôi sẽ run trên codebase 200 file.
```

**Step 3: Migrate to Signals (gradual)**
```typescript
// Old: BehaviorSubject pattern
private userSubject = new BehaviorSubject<User | null>(null);
user$ = this.userSubject.asObservable();
setUser(u: User) { this.userSubject.next(u); }

// New: Signal
private userSignal = signal<User | null>(null);
readonly user = this.userSignal.asReadonly();
setUser(u: User) { this.userSignal.set(u); }
```

**Note**: KHÔNG migrate hết Signal cùng lúc. Pick 1 module / sprint, observe, gather feedback.

**Step 4: Update standalone components (nếu chưa)**
```typescript
// Old
@NgModule({ declarations: [HeaderComponent], ... })

// New
@Component({ standalone: true, imports: [...] })
// và bỏ NgModule
```

---

## 🟢 Bài tập cơ bản (45 min)

### Exercise 1: Inventory script

Viết bash script `migration-inventory.sh`:
- Count Java files, TS files
- Count usage of patterns sẽ migrate (vd `instanceof`, `*ngIf`)
- Output Markdown report

### Exercise 2: Single-file migration

Pick 1 Java file (~100 LOC) trong project. Prompt AI modernize cho Java 25. So sánh diff. Document thay đổi không cần thiết AI làm.

### Exercise 3: Spring Boot property rename

Cho `application.yml` với 30 properties dạng SB3, prompt AI:
> "Rename properties to Spring Boot 4 conventions. Output diff format. Reference [paste SB4 release notes table]."

---

## 🟡 Bài tập trung bình (60 min)

### Exercise 4: OpenRewrite recipe write

Viết custom OpenRewrite recipe để rename method `findById` → `findByIdOrThrow` cho repositories return Optional.

```yaml
type: specs.openrewrite.org/v1beta/recipe
name: com.example.RenameFindById
displayName: Rename findById to findByIdOrThrow when returns Optional
recipeList:
  - org.openrewrite.java.ChangeMethodName:
      methodPattern: 'org.springframework.data.repository.CrudRepository findById(..)'
      newMethodName: findByIdOrThrow
```

Run trên codebase. So sánh với "AI rename" approach: nhanh hơn, accurate hơn không?

### Exercise 5: ng-update với rollback plan

Project Angular hiện tại, ng update lên Angular 21. Trước khi merge:
- Branch `migration/angular-21`
- All tests pass
- Build size diff < 5%
- Lighthouse score giảm < 5 điểm
- Rollback: revert PR, redeploy old image

Document quá trình.

---

## 🔴 Bài tập nâng cao (75 min)

### Exercise 6: Multi-step migration agent

Build script `migrate-agent.sh`:
1. Read `migration-plan.md` (phases, deps)
2. For each phase:
   - Create branch
   - Run codemods/AI prompts
   - Run tests
   - If pass → commit, PR
   - If fail → analyze with AI, suggest fix, ask human approve
3. Track progress in `migration-status.md`

Test trên small migration (vd RestTemplate → RestClient). Document where automation works, where not.

---

## 🤖 AI Pair Programming Task (mandatory)

**Real migration kế hoạch**:

Pick 1 migration thật trên project hiện tại (vd: Lombok → Java records, JUnit 4 → 5, Moment.js → date-fns).

Step 1: Bảo Claude:
> "Tôi muốn migrate [X → Y]. Help me build migration plan:
> - Inventory commands
> - Risk assessment
> - Order migration (dependency-aware)
> - Rollback steps
> - Verification checklist
> - Estimated effort"

Step 2: Execute phase 1 (inventory) thật. Record numbers.

Step 3: Update plan với real numbers, share team.

---

## ✅ Self-check

- [ ] Hiểu khác biệt codemod vs AI cho migration
- [ ] Setup OpenRewrite cho Spring Boot 4
- [ ] Migrated 1 module Angular → Signals successfully
- [ ] Có rollback plan documented
- [ ] Tests pass before merge migration
- [ ] Performance benchmarks before/after không degrade

## 📎 References

- [OpenRewrite](https://docs.openrewrite.org/)
- [Spring Boot Migrator](https://github.com/spring-projects-experimental/spring-boot-migrator)
- [Angular Update Guide](https://angular.dev/update-guide)
- [ts-morph](https://ts-morph.com/) — TypeScript codemod
- [jscodeshift](https://github.com/facebook/jscodeshift)
- Martin Fowler — *Branch By Abstraction*
- Sam Newman — *Monolith to Microservices* (gradual migration patterns)

## 📝 Daily journal

> Migration nào trong project bạn đã defer hơn 6 tháng? Lý do gì? Nếu break it down thành 1-day chunks, có làm được không? AI giúp cụ thể bước nào trong migration cuối bạn làm?
