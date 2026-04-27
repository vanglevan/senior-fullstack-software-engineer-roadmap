# Day 01 — Dev Environment & First "Hello World"

> 🎯 **Mục tiêu hôm nay**: Cài đặt full toolchain Java + Angular, build được "Hello World" cho cả 2, và setup project workspace cá nhân.

⏱️ **Time budget**: 6-8 giờ (nếu chưa setup gì) | 3-4 giờ (nếu đã có sẵn 1 phần)

---

## 📚 Lý thuyết (60 min)

### 1. Tại sao Java 25 + Spring Boot 4?

Java 25 (LTS) ra tháng 9/2025 có nhiều features quan trọng:
- **Records** đã stable từ lâu, là default cho DTO
- **Virtual Threads** GA — concurrent code thân thiện hơn nhiều
- **Pattern Matching** + **Switch Expressions** đầy đủ
- **Sealed Types** — exhaustive matching
- **String Templates** (preview) — interpolation kiểu Kotlin
- **Generational ZGC** — GC thân thiện hơn cho microservices

Spring Boot 4.0.5 (released March 2026):
- Yêu cầu **Java 17+** (nhưng Java 25 mới tận dụng hết features)
- **JSpecify** null safety toàn portfolio
- **API Versioning** built-in
- **HTTP Service Clients** (interface-based REST clients)
- Modular jars (smaller, focused)

### 2. Tại sao Angular 21?

Angular 21 (April 2026) đã hoàn thiện:
- **Signals-first architecture** — reactivity đơn giản hơn RxJS rất nhiều
- **Standalone components** là default (NgModule chỉ còn legacy)
- **New control flow** `@if`, `@for`, `@switch` thay cho `*ngIf`, `*ngFor`
- **Signal Forms** experimental — sẽ stable trong Angular 22
- **Zoneless** mode — bỏ Zone.js, performance tốt hơn

### 3. IDE: IntelliJ IDEA vs VS Code

| Aspect | IntelliJ IDEA Ultimate | VS Code |
|---|---|---|
| Java/Spring | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| Angular/TS | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| Performance | Heavy | Light |
| Cost | Paid (có license sinh viên) | Free |
| AI integration | AI Assistant tích hợp | Copilot, Cursor (fork) |

**Khuyến nghị**:
- Backend: **IntelliJ IDEA** (Ultimate nếu có license)
- Frontend: **VS Code** + Angular Language Service
- Hoặc dùng **Cursor** (fork VS Code) cho cả 2 nếu muốn AI sâu

---

## 🧪 Code-along (90 min)

### Part 1: Verify Java + Maven

```bash
# Check Java version
java --version
# Should show: openjdk 25.0.x ...

javac --version
# Should show: javac 25.0.x

# Check Maven
mvn --version
# Should show: Apache Maven 4.0.x ... Java version: 25
```

Nếu chưa có → quay lại `02-tools-and-setup.md`.

### Part 2: Tạo Spring Boot 4 project đầu tiên

#### Cách 1: Spring Initializr (web)
1. Mở https://start.spring.io
2. Chọn:
   - Project: **Maven**
   - Language: **Java**
   - Spring Boot: **4.0.5**
   - Group: `vn.mentoring`
   - Artifact: `hello-spring`
   - Name: `hello-spring`
   - Package name: `vn.mentoring.hellospring`
   - Packaging: **Jar**
   - Java: **25**
3. Dependencies: **Spring Web**, **Spring Boot DevTools**
4. Click **GENERATE** → tải zip → unzip → mở IntelliJ

#### Cách 2: CLI (faster)
```bash
mkdir -p ~/dev/playground/day01 && cd ~/dev/playground/day01

curl -sG https://start.spring.io/starter.zip \
  -d type=maven-project \
  -d language=java \
  -d bootVersion=4.0.5 \
  -d baseDir=hello-spring \
  -d groupId=vn.mentoring \
  -d artifactId=hello-spring \
  -d name=hello-spring \
  -d packageName=vn.mentoring.hellospring \
  -d packaging=jar \
  -d javaVersion=25 \
  -d dependencies=web,devtools \
  -o hello-spring.zip

unzip hello-spring.zip
cd hello-spring
```

### Part 3: Sửa code và chạy

Mở file `src/main/java/vn/mentoring/hellospring/HelloSpringApplication.java`:

```java
package vn.mentoring.hellospring;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@SpringBootApplication
@RestController
public class HelloSpringApplication {

    public static void main(String[] args) {
        SpringApplication.run(HelloSpringApplication.class, args);
    }

    @GetMapping("/hello")
    public HelloResponse hello(@RequestParam(defaultValue = "World") String name) {
        return new HelloResponse(
            "Hello, %s!".formatted(name),
            java.time.Instant.now()
        );
    }

    // Java 25 record
    public record HelloResponse(String message, java.time.Instant timestamp) {}
}
```

> 💡 **Notice**: Dùng **record** (Java 25 native). Không cần Lombok cho DTO đơn giản.

Run:
```bash
./mvnw spring-boot:run
```

Đợi đến khi thấy `Started HelloSpringApplication in X.XXX seconds`. Mở browser http://localhost:8080/hello?name=Mentee

Kết quả:
```json
{
  "message": "Hello, Mentee!",
  "timestamp": "2026-04-27T10:30:45.123Z"
}
```

🎉 **Backend Hello World done!**

### Part 4: Tạo Angular 21 project

```bash
cd ~/dev/playground/day01

# Create với pnpm + standalone (default)
ng new hello-angular \
  --package-manager pnpm \
  --style scss \
  --routing \
  --skip-git \
  --strict \
  --ssr=false

cd hello-angular
```

Mở `src/app/app.ts`:

```typescript
import { Component, signal, computed } from '@angular/core';
import { RouterOutlet } from '@angular/router';

@Component({
  selector: 'app-root',
  imports: [RouterOutlet],
  template: `
    <div class="container">
      <h1>{{ greeting() }}</h1>
      <input [value]="name()" (input)="updateName($event)" placeholder="Your name" />
      <p>You typed: <strong>{{ name() }}</strong></p>
      <p>Greeting length: {{ greetingLength() }}</p>
      <router-outlet />
    </div>
  `,
  styles: `
    .container { padding: 2rem; font-family: system-ui; }
    input { padding: 0.5rem; font-size: 1rem; }
  `
})
export class App {
  // Day 26 sẽ deep dive signals — hôm nay chỉ taste
  name = signal('World');
  greeting = computed(() => `Hello, ${this.name()}!`);
  greetingLength = computed(() => this.greeting().length);

  updateName(event: Event) {
    const value = (event.target as HTMLInputElement).value;
    this.name.set(value || 'World');
  }
}
```

> 💡 **Notice**: 
> - `signal()` thay cho property thường
> - `computed()` tự động re-run khi dependency thay đổi
> - Template syntax mới `()` để invoke signal
> - Không có `*ngIf`, `*ngFor` — đó là Angular cũ

Run:
```bash
pnpm start
# hoặc: pnpm exec ng serve
```

Mở http://localhost:4200 — type vào input thấy update real-time.

🎉 **Frontend Hello World done!**

---

## 🟢 Bài tập cơ bản (45 min)

### Bài 1.1 — Spring Boot endpoint variants
Trong project `hello-spring`, thêm 3 endpoints:

1. `GET /now` — trả JSON `{"timestamp": "..."}` với current Instant
2. `GET /sum?a=5&b=3` — trả `{"result": 8}`
3. `POST /echo` — body là `{"message": "..."}`, trả lại exact body kèm timestamp

**Acceptance**:
- Tất cả endpoint trả JSON
- Sử dụng `record` cho DTO
- Test bằng curl hoặc Postman

<details>
<summary>💡 Hint</summary>

```java
@PostMapping("/echo")
public EchoResponse echo(@RequestBody EchoRequest req) {
    return new EchoResponse(req.message(), Instant.now());
}

public record EchoRequest(String message) {}
public record EchoResponse(String message, Instant timestamp) {}
```
</details>

### Bài 1.2 — Angular component splitting
Trong `hello-angular`:

1. Tạo component mới `greeting-card` (`ng generate component greeting-card`)
2. Component này nhận input `name` (signal-based: `input<string>()`)
3. Hiển thị greeting + 1 button "Reset"
4. Sử dụng component này trong `app.ts`

**Acceptance**:
- Standalone component
- Dùng `input()` signal-based
- Reset button reset name về 'World'

### Bài 1.3 — Multi-module project
Trong `~/dev/playground/day01`, tạo Maven multi-module project:

```
day01-multi/
├── pom.xml (parent)
├── core/        (shared utilities)
└── app/         (Spring Boot app)
```

Module `app` depend on `core`. `core` có 1 utility class `Greeter` với method `static String greet(String name)`. App dùng utility đó trong endpoint `/hello-from-core`.

<details>
<summary>💡 Hint</summary>

Parent `pom.xml`:
```xml
<modules>
    <module>core</module>
    <module>app</module>
</modules>
```
</details>

---

## 🟡 Bài tập trung bình (60 min)

### Bài 1.4 — Spring Boot config từ application.yml

Tạo `src/main/resources/application.yml`:
```yaml
app:
  greeting:
    prefix: "Hello"
    default-name: "World"
  features:
    enable-timestamps: true
```

Tạo class `AppProperties` dùng `@ConfigurationProperties`:
```java
@ConfigurationProperties(prefix = "app")
public record AppProperties(Greeting greeting, Features features) {
    public record Greeting(String prefix, String defaultName) {}
    public record Features(boolean enableTimestamps) {}
}
```

Inject vào controller, dùng để build response.

**Acceptance**:
- Endpoint `/hello` dùng prefix + default-name từ config
- Nếu `enable-timestamps=false`, response không có field timestamp
- Restart app sau khi đổi config → behavior đổi

> 📚 Đọc: [Spring Boot Externalized Config](https://docs.spring.io/spring-boot/reference/features/external-config.html)

### Bài 1.5 — Angular HTTP call to Spring Boot

Trong `hello-angular`, gọi endpoint `/hello` của Spring Boot:

1. Run `hello-spring` ở port 8080
2. Trong `hello-angular`, dùng `HttpClient` để fetch `/hello?name=...`
3. Hiển thị response trên UI

**Setup**:
```typescript
// src/app/app.config.ts — đảm bảo có provideHttpClient
import { provideHttpClient } from '@angular/common/http';

export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes),
    provideHttpClient(),
  ]
};
```

**Component**:
```typescript
import { httpResource } from '@angular/common/http';

@Component({
  selector: 'app-greet-from-api',
  template: `
    <input [value]="name()" (input)="name.set($any($event.target).value)" />
    @if (greeting.isLoading()) { <p>Loading...</p> }
    @else if (greeting.error()) { <p>Error: {{ greeting.error() }}</p> }
    @else { <p>{{ greeting.value()?.message }}</p> }
  `
})
export class GreetFromApi {
  name = signal('Mentee');
  greeting = httpResource<{ message: string; timestamp: string }>(() =>
    `http://localhost:8080/hello?name=${this.name()}`
  );
}
```

**Note**: Sẽ gặp **CORS error**. Cần config Spring Boot:
```java
@CrossOrigin(origins = "http://localhost:4200")
@RestController
public class HelloSpringApplication { ... }
```

> ⚠️ Đây là quick fix. Production cần config khác — sẽ học Day 12-13.

---

## 🔴 Bài tập nâng cao (90 min)

### Bài 1.6 — Build & package as Docker image

Mục tiêu: Build cả 2 app thành Docker image và chạy local.

**Backend** (`hello-spring/Dockerfile`):
```dockerfile
# Multi-stage build
FROM eclipse-temurin:25-jdk-alpine AS builder
WORKDIR /app
COPY .mvn/ .mvn
COPY mvnw pom.xml ./
RUN ./mvnw dependency:go-offline -B
COPY src ./src
RUN ./mvnw package -DskipTests

FROM eclipse-temurin:25-jre-alpine
WORKDIR /app
COPY --from=builder /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

Build & run:
```bash
docker build -t hello-spring:dev .
docker run -p 8080:8080 hello-spring:dev
```

**Frontend** (`hello-angular/Dockerfile`):
```dockerfile
FROM node:22-alpine AS builder
WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN npm install -g pnpm && pnpm install --frozen-lockfile
COPY . .
RUN pnpm exec ng build --configuration=production

FROM nginx:1-alpine
COPY --from=builder /app/dist/hello-angular/browser /usr/share/nginx/html
EXPOSE 80
```

Build & run:
```bash
docker build -t hello-angular:dev .
docker run -p 4200:80 hello-angular:dev
```

**Acceptance**:
- Cả 2 image build < 10 phút
- Image size < 500MB (BE), < 100MB (FE)
- Chạy được, accessible từ browser

### Bài 1.7 — docker-compose

Tạo `docker-compose.yml` ở root `day01/` để chạy cả 2 cùng lúc:

```yaml
services:
  api:
    build: ./hello-spring
    ports:
      - "8080:8080"
    environment:
      SPRING_PROFILES_ACTIVE: dev

  web:
    build: ./hello-angular
    ports:
      - "4200:80"
    depends_on:
      - api
```

```bash
docker compose up --build
```

**Acceptance**: 1 command chạy cả 2, accessible ở 4200 và 8080.

---

## 🤖 AI Pair Programming Task (60 min)

> Đây là **task BẮT BUỘC**. Mục đích: làm quen với Claude Code và prompt patterns.

### Setup Claude Code cho project

```bash
cd ~/dev/playground/day01/hello-spring
claude
# Trong REPL, gõ:
> /init
```

Hoặc tự tạo `CLAUDE.md`:
```markdown
# Hello Spring Project

## Tech stack
- Java 25, Spring Boot 4.0.5, Maven 4
- No Lombok (use Records)
- Test: JUnit 5

## Constraints
- Không thay đổi package structure
- Java 25 idiomatic preferred
```

### Task 1: Plan-first prompting

Trong Claude Code REPL:
```
> Trước khi code, hãy plan: tôi muốn thêm endpoint POST /users.
> Body: { "name": "...", "email": "..." }.
> Validate name không rỗng, email đúng format.
> Lưu in-memory (List<User>).
> GET /users trả về list.
> 
> Đầu tiên, list:
> 1. Các files sẽ tạo/sửa
> 2. Pseudocode cho từng file
> 3. Test cases cần có
> CHỜ tôi confirm trước khi code.
```

→ Quan sát plan của AI. **Đánh giá**:
- Plan có complete không?
- Có thiếu gì không (e.g., DTO vs entity, exception handling)?
- Bạn có agree với approach?

### Task 2: Constraint-stacked prompting

Sau khi confirm plan:
```
> OK proceed. Constraints:
> - Dùng records cho DTO
> - Validation với @Valid + Bean Validation
> - In-memory storage dùng ConcurrentHashMap
> - Generate UUID cho id
> - Trả 201 Created với Location header khi POST
> - Test với @SpringBootTest + MockMvc
> - Coverage tối thiểu 80%
```

### Task 3: Critique loop

Sau khi AI generate xong:
```
> Review code bạn vừa viết:
> 1. Có race condition không?
> 2. Có validate được không (test thử với name rỗng, email sai format)?
> 3. Có thể fail edge case nào?
> 4. Test có test thực sự gì không, hay chỉ test happy path?
> Liệt kê issues + fix.
```

### Task 4: Daily journal entry

Trong `daily-journal.md`:
```markdown
## Day 1

### Today I learned
- ...

### AI interaction reflection
- Prompts effective: ...
- Prompts that didn't work well: ...
- Code AI generated I rejected: ...
- What I'd ask differently next time: ...

### Tomorrow's focus
- ...
```

---

## ✅ Self-check Checklist

Trước khi end day, verify:

### Setup
- [ ] Java 25, Maven 4, Node 22, pnpm, Angular CLI 21 đều chạy
- [ ] Docker chạy được
- [ ] Claude Code authenticated và chạy được
- [ ] IntelliJ + VS Code mở được project

### Knowledge
- [ ] Hiểu khác biệt giữa Java 25 records và class thường
- [ ] Hiểu signals khác RxJS Observable thế nào (chỉ basic)
- [ ] Biết Spring Boot tự bootstrap như thế nào (`@SpringBootApplication` làm gì)
- [ ] Biết Angular standalone component khác NgModule

### Practice
- [ ] Built Spring Boot Hello World endpoint
- [ ] Built Angular Hello World với signals
- [ ] Đã làm ít nhất 2 bài 🟢
- [ ] Đã làm ít nhất 1 bài 🟡
- [ ] Đã làm task 🤖 AI Pair
- [ ] Pushed code lên GitHub

### Reflection
- [ ] Daily journal có nội dung thực chất, không sơ sài
- [ ] Có note ít nhất 3 điều mới học được

---

## 📎 References

### Official docs
- [Spring Boot 4 Reference](https://docs.spring.io/spring-boot/reference/)
- [Angular 21 Docs](https://angular.dev/)
- [Java 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/)

### Articles
- [Spring Boot 4 Release Notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Release-Notes)
- [Angular 21 What's New](https://blog.angular.dev/)
- [Modern Java in 2026](https://dev.java/)

### Videos (optional, nếu cần thêm context)
- "Spring Boot 4 in 30 minutes" — Spring official channel
- "Angular Signals Explained" — Angular team

---

## 📝 Daily Journal Prompt

Trả lời 3 câu trong `daily-journal-day01.md`:

1. **Trước Day 1, kỳ vọng của bạn về plan này là gì? Sau Day 1, đã thay đổi gì chưa?**
2. **Setup phần nào khó nhất? Bạn xử lý ra sao?**
3. **Prompt nào với Claude Code hiệu quả nhất? Tại sao?**

---

**Tomorrow**: `day-02.md` — AI Tooling Deep Dive (Claude Code, MCP, prompt patterns).
