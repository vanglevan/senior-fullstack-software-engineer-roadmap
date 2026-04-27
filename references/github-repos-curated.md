# 📚 Curated GitHub Repositories

> Bộ sưu tập GitHub repos chất lượng cao để học hỏi, tham khảo, và lấy cảm hứng. Tất cả đều active maintained tính đến April 2026.

---

## 🎯 How to Use This List

1. **Đừng cố đọc hết** - Mỗi repo chọn 1-2 thứ bạn cần học rồi dừng
2. **Clone & run locally** - Đọc code chạy được khác đọc code trên web
3. **Dùng AI để decode** - Mở Claude Code, hỏi "Walk me through how X works in this repo"
4. **Star để bookmark** - Tạo list public để chia sẻ với team

---

## ☕ Java & Spring Boot

### Spring Official Examples
- **[spring-projects/spring-petclinic](https://github.com/spring-projects/spring-petclinic)** ⭐
  - Canonical Spring Boot demo. Đã update lên Spring Boot 4.
  - Học: Project structure, JPA, Thymeleaf, testing patterns
- **[spring-projects/spring-boot](https://github.com/spring-projects/spring-boot)**
  - Source code chính thức. Đọc autoconfiguration để hiểu "magic"
- **[spring-projects/spring-modulith](https://github.com/spring-projects/spring-modulith)**
  - Modular monolith với Spring Boot - alternative cho microservices

### Real-world Production Apps
- **[Netflix/conductor](https://github.com/Netflix/conductor)** - Workflow orchestration, advanced Spring patterns
- **[apache/dubbo](https://github.com/apache/dubbo)** - RPC framework với rich Java patterns
- **[shopizer-ecommerce/shopizer](https://github.com/shopizer-ecommerce/shopizer)** - E-commerce platform full Spring stack

### Java 25 / Modern Java
- **[openjdk/jdk](https://github.com/openjdk/jdk)** - JDK source. Browse `src/java.base/share/classes/java/util/concurrent` để học concurrency
- **[Hakky54/java-tutorials](https://github.com/Hakky54/java-tutorials)** - Modern Java features với examples
- **[wesleyegberto/java-features-examples](https://github.com/wesleyegberto/java-features-examples)** - Records, Sealed, Pattern Matching, Virtual Threads

### Testing
- **[testcontainers/testcontainers-java](https://github.com/testcontainers/testcontainers-java)** - Read examples folder
- **[mockito/mockito](https://github.com/mockito/mockito)** - Source + samples
- **[awaitility/awaitility](https://github.com/awaitility/awaitility)** - Async testing patterns

---

## 🅰️ Angular & Frontend

### Angular Official
- **[angular/angular](https://github.com/angular/angular)** - Source code. Đọc `packages/core/src/render3` để hiểu signals
- **[angular/components](https://github.com/angular/components)** - Material components, học CDK patterns
- **[angular/examples](https://github.com/angular/examples)** - Official starter examples

### Real-world Angular Apps
- **[ngrx/platform](https://github.com/ngrx/platform)** - NgRx source + examples
- **[gothinkster/angular-realworld-example-app](https://github.com/gothinkster/angular-realworld-example-app)** - Medium clone, đã upgrade Angular 21
- **[microsoft/fluentui-blazor](https://github.com/microsoft/fluentui-blazor)** - Design patterns
- **[manfredsteyer/angular-architecture-workshop](https://github.com/manfredsteyer/angular-architecture-workshop)** - Architecture patterns
- **[trungk18/jira-clone-angular](https://github.com/trungk18/jira-clone-angular)** - Jira clone, drag-drop, NgRx

### Modern Angular Patterns
- **[angular-architects/ngrx-toolkit](https://github.com/angular-architects/ngrx-toolkit)** - Signal Store extensions
- **[ngneat/until-destroy](https://github.com/ngneat/until-destroy)** - Subscription management patterns
- **[rx-angular/rx-angular](https://github.com/rx-angular/rx-angular)** - Performance + reactive patterns

### TypeScript
- **[type-challenges/type-challenges](https://github.com/type-challenges/type-challenges)** - Master TypeScript types
- **[microsoft/TypeScript](https://github.com/microsoft/TypeScript)** - Source code, đọc `lib/lib.es*.d.ts`

---

## 🤖 AI & Agentic Engineering

### Claude Code Ecosystem
- **[anthropics/claude-code](https://github.com/anthropics/claude-code)** ⭐ - Official Claude Code
- **[anthropics/anthropic-cookbook](https://github.com/anthropics/anthropic-cookbook)** - Recipes, prompt patterns
- **[anthropics/courses](https://github.com/anthropics/courses)** - AI engineering courses

### MCP (Model Context Protocol)
- **[modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers)** ⭐ - Official MCP servers
- **[modelcontextprotocol/typescript-sdk](https://github.com/modelcontextprotocol/typescript-sdk)** - TS SDK, build custom
- **[modelcontextprotocol/python-sdk](https://github.com/modelcontextprotocol/python-sdk)** - Python SDK
- **[punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)** - Curated list of MCP servers
- **[modelcontextprotocol/inspector](https://github.com/modelcontextprotocol/inspector)** - Debug MCP servers

### AI Agent Patterns
- **[langchain-ai/langgraph](https://github.com/langchain-ai/langgraph)** - Agent orchestration patterns
- **[microsoft/autogen](https://github.com/microsoft/autogen)** - Multi-agent frameworks
- **[All-Hands-AI/OpenHands](https://github.com/All-Hands-AI/OpenHands)** - Open-source coding agent
- **[continuedev/continue](https://github.com/continuedev/continue)** - Open-source AI code assistant

### Prompt Engineering
- **[anthropics/prompt-eng-interactive-tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)** - Interactive learning
- **[dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide)** - Comprehensive guide

---

## 🛠️ DevOps & Tooling

### CI/CD
- **[actions/starter-workflows](https://github.com/actions/starter-workflows)** - Official GH Actions templates
- **[nektos/act](https://github.com/nektos/act)** - Run GH Actions locally
- **[google/zx](https://github.com/google/zx)** - Better shell scripting cho automation

### Docker / K8s
- **[docker/awesome-compose](https://github.com/docker/awesome-compose)** - Compose patterns
- **[kubernetes/examples](https://github.com/kubernetes/examples)** - K8s examples
- **[GoogleContainerTools/jib](https://github.com/GoogleContainerTools/jib)** - Optimized Java Docker builds

### Observability
- **[grafana/grafana](https://github.com/grafana/grafana)** - Source code đẹp
- **[prometheus/prometheus](https://github.com/prometheus/prometheus)** - Time-series DB
- **[open-telemetry/opentelemetry-java](https://github.com/open-telemetry/opentelemetry-java)** - Tracing standard

---

## 🏗️ Architecture & System Design

### Reference Architectures
- **[donnemartin/system-design-primer](https://github.com/donnemartin/system-design-primer)** ⭐ - 280k+ stars
- **[ByteByteGoHq/system-design-101](https://github.com/ByteByteGoHq/system-design-101)** - Visual guide
- **[checkcheckzz/system-design-interview](https://github.com/checkcheckzz/system-design-interview)** - Interview prep

### DDD / Clean Architecture
- **[VaughnVernon/IDDD_Samples](https://github.com/VaughnVernon/IDDD_Samples)** - DDD reference
- **[mehdihadeli/awesome-software-architecture](https://github.com/mehdihadeli/awesome-software-architecture)** - Curated list

### Real-world Examples
- **[OpenAPITools/openapi-generator](https://github.com/OpenAPITools/openapi-generator)** - Code gen từ OpenAPI
- **[temporalio/temporal](https://github.com/temporalio/temporal)** - Workflow engine, Go nhưng patterns universal

---

## 📖 Learning Repos

### Coding Practice
- **[TheAlgorithms/Java](https://github.com/TheAlgorithms/Java)** - Algorithms in Java
- **[trekhleb/javascript-algorithms](https://github.com/trekhleb/javascript-algorithms)** - JS/TS version
- **[labuladong/fucking-algorithm](https://github.com/labuladong/fucking-algorithm)** - Patterns + tiếng Việt translations

### Best Practices
- **[goldbergyoni/javascript-testing-best-practices](https://github.com/goldbergyoni/javascript-testing-best-practices)** - Testing principles
- **[goldbergyoni/nodebestpractices](https://github.com/goldbergyoni/nodebestpractices)** - Backend best practices
- **[ryanmcdermott/clean-code-javascript](https://github.com/ryanmcdermott/clean-code-javascript)** - Clean Code adapted

---

## 🇻🇳 Vietnamese Tech Community

- **[techmely/awesome-vietnamese-tech](https://github.com/techmely/awesome-vietnamese-tech)** - Vietnamese tech resources
- **[ngohuyhoa/vn-tech-companies](https://github.com/ngohuyhoa/vn-tech-companies)** - VN tech companies list
- **Discord: TechTalk VN, Vietnam Devs** - Active communities

---

## 🎯 Reading Strategy by Phase

| Phase | Repos to focus on |
|-------|-------------------|
| Phase 0-1 | spring-petclinic, java-features-examples, anthropic-cookbook |
| Phase 2 | spring-petclinic source, testcontainers examples |
| Phase 3-4 | angular-realworld, jira-clone-angular, ngrx-toolkit |
| Phase 5 | docker/awesome-compose, jib, grafana |
| Phase 6 | claude-code, modelcontextprotocol/servers, autogen |

---

## 🤖 AI Pair Reading Prompt

```
Tôi đang nghiên cứu repo [URL].
Mục tiêu của tôi: hiểu pattern X / cách họ làm Y.

Hãy:
1. Tóm tắt architecture của repo (top-down)
2. Chỉ ra 3-5 files quan trọng nhất tôi cần đọc cho mục tiêu trên
3. Với mỗi file, giải thích trong 2-3 câu vì sao nó quan trọng
4. Đề xuất thứ tự đọc (file nào trước, file nào sau)
5. Cảnh báo các "rabbit holes" tôi nên tránh

Output format: markdown với tree structure.
```

---

> 💡 **Pro tip**: Khi đọc một repo lạ, dùng `tree -L 2 -I 'node_modules|target|.git'` để có overview structure trước. Sau đó mới zoom vào folder cần thiết.
