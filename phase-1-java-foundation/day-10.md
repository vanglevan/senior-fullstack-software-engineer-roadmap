# Day 10 — Mini Project: CLI Todo Manager

> 🎯 **Mục tiêu**: Tổng hợp Phase 1 (Java 25 + Records + Sealed + Streams + VT + Maven + Test) trong 1 project hoàn chỉnh.

⏱️ **Time budget**: 6-8 giờ (full day)

---

## 📋 Project Specification

### Goal
Build a **command-line todo manager** in pure Java 25, no Spring Boot.

### Functional requirements

```bash
$ todo add "Buy groceries" --priority HIGH --due 2026-05-01
✓ Added: [001] Buy groceries (HIGH, due 2026-05-01)

$ todo list
[001] Buy groceries (HIGH, due 2026-05-01) - OPEN
[002] Read book (LOW) - OPEN
[003] Pay bills (MEDIUM, due 2026-04-30) - DONE

$ todo list --status OPEN --priority HIGH
[001] Buy groceries (HIGH, due 2026-05-01) - OPEN

$ todo done 1
✓ Marked done: [001] Buy groceries

$ todo delete 2
✓ Deleted: [002] Read book

$ todo stats
Total: 3
By status: OPEN=1, DONE=2
By priority: HIGH=1, MEDIUM=1, LOW=1
Overdue: 0

$ todo search "groc"
[001] Buy groceries (HIGH, due 2026-05-01) - OPEN
```

### Non-functional requirements
1. **Persistence**: JSON file `~/.todos/data.json`
2. **Java 25 idiomatic**: records, sealed types, pattern matching, switch expressions
3. **Test coverage**: > 80%
4. **No external libs** for command parsing (do it yourself với pattern matching)
5. **JSON via Jackson** (only allowed dep besides JUnit/AssertJ/Mockito)
6. **Concurrent-safe** (multiple invocations OK)
7. **Performance**: list 10000 todos < 200ms

### Constraints
- Single jar deliverable
- Run command: `java -jar todo.jar add "..."` 
- No GUI
- Cross-platform (path handling carefully)

---

## 🏗️ Architecture suggestion

```
todo-cli/
├── pom.xml
└── src/
    ├── main/java/vn/mentoring/todo/
    │   ├── Main.java                  ← entry point
    │   ├── cli/
    │   │   ├── CommandParser.java     ← parse args → Command (sealed)
    │   │   └── CommandPrinter.java    ← print results
    │   ├── command/
    │   │   ├── Command.java           ← sealed interface
    │   │   ├── AddCommand.java
    │   │   ├── ListCommand.java
    │   │   ├── DoneCommand.java
    │   │   ├── DeleteCommand.java
    │   │   ├── SearchCommand.java
    │   │   └── StatsCommand.java
    │   ├── domain/
    │   │   ├── Todo.java              ← record
    │   │   ├── Priority.java          ← enum
    │   │   └── Status.java            ← enum
    │   ├── service/
    │   │   ├── TodoService.java       ← business logic
    │   │   └── TodoStats.java         ← record
    │   └── storage/
    │       ├── TodoRepository.java    ← interface
    │       └── JsonFileRepository.java
    └── test/java/...
```

---

## 📝 Step-by-step plan (gợi ý)

### Step 1: Setup project (15 min)
- Maven project với Java 25
- Dependencies: Jackson, JUnit 5, AssertJ, Mockito
- `maven-shade-plugin` để build uber-jar

### Step 2: Domain modeling (30 min)
- `Todo` record: id (long), title, priority, dueDate (Optional<LocalDate>), status, createdAt
- `Priority` enum: LOW, MEDIUM, HIGH
- `Status` enum: OPEN, DONE
- Validation trong compact constructor

### Step 3: Storage layer (45 min)
- `TodoRepository` interface với methods: `findAll`, `findById`, `save`, `delete`
- `JsonFileRepository` impl: read/write JSON file ở `~/.todos/data.json`
- Handle file locking để concurrent-safe (FileLock NIO)
- Tests với temp directory

### Step 4: Service layer (60 min)
- `TodoService` có methods: `add`, `list(filter)`, `markDone`, `delete`, `search`, `stats`
- Auto-generate id (max + 1)
- Pattern matching cho filtering logic
- Comprehensive tests

### Step 5: Command layer (60 min)
- `Command` sealed interface
- Subtypes: AddCommand, ListCommand, ...
- Each command record có data cần thiết
- Service router/executor

### Step 6: CLI parsing (90 min)
- Parse `args` array → `Command` instance
- Handle positional + flag args
- Help text khi `--help` hoặc invalid args
- Error messages friendly
- Tests cho parser

### Step 7: Output formatting (30 min)
- Print todos với column alignment
- Color (optional, dùng ANSI codes): green cho DONE, red cho OVERDUE
- JSON output mode `--json` (optional bonus)

### Step 8: Integration tests (45 min)
- Run end-to-end: spawn `java -jar` process
- Verify output + exit code
- Cleanup temp data dir

### Step 9: Build + package (15 min)
- `mvn clean package`
- Test: `java -jar target/todo-cli-*.jar add "test"`

### Step 10: Documentation (30 min)
- README.md
- Help command output
- Examples

---

## 🧪 Implementation hints

### Domain
```java
// Todo.java
public record Todo(
    long id,
    String title,
    Priority priority,
    Optional<LocalDate> dueDate,
    Status status,
    Instant createdAt
) {
    public Todo {
        Objects.requireNonNull(title);
        if (title.isBlank() || title.length() > 200) {
            throw new IllegalArgumentException("Invalid title");
        }
        Objects.requireNonNull(priority);
        Objects.requireNonNull(status);
    }

    public Todo markDone() {
        return new Todo(id, title, priority, dueDate, Status.DONE, createdAt);
    }

    public boolean isOverdue() {
        return status == Status.OPEN
            && dueDate.map(d -> d.isBefore(LocalDate.now())).orElse(false);
    }
}
```

### Sealed Command
```java
public sealed interface Command permits 
    AddCommand, ListCommand, DoneCommand, DeleteCommand, 
    SearchCommand, StatsCommand, HelpCommand, InvalidCommand {}

public record AddCommand(String title, Priority priority, Optional<LocalDate> dueDate) implements Command {}
public record ListCommand(Optional<Status> status, Optional<Priority> priority) implements Command {}
public record DoneCommand(long id) implements Command {}
public record DeleteCommand(long id) implements Command {}
public record SearchCommand(String query) implements Command {}
public record StatsCommand() implements Command {}
public record HelpCommand() implements Command {}
public record InvalidCommand(String reason) implements Command {}
```

### CommandParser (snippet)
```java
public class CommandParser {
    public Command parse(String[] args) {
        if (args.length == 0) return new HelpCommand();
        return switch (args[0]) {
            case "add" -> parseAdd(args);
            case "list" -> parseList(args);
            case "done" -> parseDone(args);
            case "delete" -> parseDelete(args);
            case "search" -> parseSearch(args);
            case "stats" -> new StatsCommand();
            case "--help", "-h", "help" -> new HelpCommand();
            default -> new InvalidCommand("Unknown command: " + args[0]);
        };
    }

    private Command parseAdd(String[] args) {
        if (args.length < 2) return new InvalidCommand("Title required");
        String title = args[1];
        Priority priority = Priority.MEDIUM;
        Optional<LocalDate> due = Optional.empty();

        for (int i = 2; i < args.length; i++) {
            if ("--priority".equals(args[i]) && i + 1 < args.length) {
                try {
                    priority = Priority.valueOf(args[++i].toUpperCase());
                } catch (IllegalArgumentException e) {
                    return new InvalidCommand("Invalid priority");
                }
            } else if ("--due".equals(args[i]) && i + 1 < args.length) {
                try {
                    due = Optional.of(LocalDate.parse(args[++i]));
                } catch (DateTimeParseException e) {
                    return new InvalidCommand("Invalid due date format. Use YYYY-MM-DD");
                }
            }
        }
        return new AddCommand(title, priority, due);
    }
    // ... parse{List,Done,Delete,Search}
}
```

### Main dispatcher
```java
public class Main {
    public static void main(String[] args) {
        var repo = new JsonFileRepository(defaultDataPath());
        var service = new TodoService(repo);
        var parser = new CommandParser();
        var printer = new CommandPrinter();

        var command = parser.parse(args);

        int exitCode = switch (command) {
            case AddCommand c -> {
                var todo = service.add(c.title(), c.priority(), c.dueDate());
                printer.printAdded(todo);
                yield 0;
            }
            case ListCommand c -> {
                var todos = service.list(c.status(), c.priority());
                printer.printList(todos);
                yield 0;
            }
            case DoneCommand c -> {
                service.markDone(c.id());
                printer.printMarkedDone(c.id());
                yield 0;
            }
            case DeleteCommand c -> {
                service.delete(c.id());
                printer.printDeleted(c.id());
                yield 0;
            }
            case SearchCommand c -> {
                var results = service.search(c.query());
                printer.printList(results);
                yield 0;
            }
            case StatsCommand c -> {
                printer.printStats(service.stats());
                yield 0;
            }
            case HelpCommand c -> {
                printer.printHelp();
                yield 0;
            }
            case InvalidCommand c -> {
                printer.printError(c.reason());
                yield 1;
            }
        };

        System.exit(exitCode);
    }

    private static Path defaultDataPath() {
        var home = System.getProperty("user.home");
        var dir = Path.of(home, ".todos");
        return dir.resolve("data.json");
    }
}
```

> 🔥 Notice: dùng pattern matching switch để dispatch — exhaustive (compile error nếu thêm command mới mà quên handle).

### Persistence với Jackson
```java
public class JsonFileRepository implements TodoRepository {
    private final Path filePath;
    private final ObjectMapper mapper;

    public JsonFileRepository(Path filePath) {
        this.filePath = filePath;
        this.mapper = new ObjectMapper()
            .registerModule(new JavaTimeModule())
            .disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);
    }

    @Override
    public List<Todo> findAll() {
        if (!Files.exists(filePath)) return List.of();
        try {
            return mapper.readValue(filePath.toFile(), new TypeReference<>() {});
        } catch (IOException e) {
            throw new RuntimeException("Failed to read todos", e);
        }
    }

    @Override
    public void saveAll(List<Todo> todos) {
        try {
            Files.createDirectories(filePath.getParent());
            mapper.writerWithDefaultPrettyPrinter()
                  .writeValue(filePath.toFile(), todos);
        } catch (IOException e) {
            throw new RuntimeException("Failed to save todos", e);
        }
    }
    // ... other methods
}
```

### File locking for concurrent-safe
```java
public void saveAllWithLock(List<Todo> todos) throws IOException {
    Files.createDirectories(filePath.getParent());
    try (var raf = new RandomAccessFile(filePath.toFile(), "rw");
         var channel = raf.getChannel();
         var lock = channel.lock()) {
        var json = mapper.writeValueAsString(todos);
        raf.setLength(0);
        raf.write(json.getBytes(StandardCharsets.UTF_8));
    }
}
```

---

## ✅ Acceptance Criteria

Cuối Day 10, deliverable phải có:

### Code
- [ ] Compile + run được với `java 25`
- [ ] Build single uber-jar với `mvn package`
- [ ] All commands work theo spec
- [ ] Concurrent-safe (test bằng cách spawn 10 instance song song)

### Tests
- [ ] Coverage > 80% (verify với JaCoCo)
- [ ] Mỗi service method có ≥ 3 tests (happy + edge + error)
- [ ] CommandParser test với ≥ 15 cases
- [ ] Integration test (spawn process, verify output)
- [ ] Mutation score > 70% (optional, advanced)

### Code quality
- [ ] No raw types, no unchecked warnings
- [ ] Records cho all DTOs/value objects
- [ ] Sealed types cho Command
- [ ] Pattern matching switch ở dispatch logic
- [ ] Stream API thay vì loops nơi phù hợp

### Documentation
- [ ] README.md với install/usage/build instructions
- [ ] Help command output đầy đủ
- [ ] Comments cho complex logic

### Git
- [ ] ≥ 5 commits với conventional commits
- [ ] Branch strategy clear
- [ ] PR self-reviewed

---

## 🎯 Bonus (nếu kịp)

- **Color output**: ANSI escape codes cho terminal
- **JSON output mode** với `--json` flag
- **Tags**: thêm `Set<String> tags` vào Todo, support `--tag` filter
- **Recurring todos**: daily/weekly recurring với cron-like syntax
- **Export/Import**: `todo export todos.csv`, `todo import todos.json`
- **Undo**: `todo undo` để rollback last action (store history)
- **Use Virtual Threads**: nếu có async work (e.g., notification trigger)

---

## 🤖 AI Pair Programming Strategy

Đây là project đầu tiên đủ lớn. Practice AI workflow:

### 1. Spec rõ trước
Tạo `spec.md` ở root project với:
- Goal
- Functional req (commands list)
- Non-functional req
- Architecture sketch

### 2. Plan-first cho từng layer
```
> Đọc spec.md.
> Plan implementation cho domain layer trước:
> - Files cần tạo
> - Each record/enum schema
> - Validation rules
> CHỜ confirm.
```

### 3. Test-first cho service layer
```
> Đã có domain rồi. Bây giờ:
> 1. Viết TodoServiceTest TRƯỚC với happy path + edge cases (đừng implement service)
> 2. Tôi review test
> 3. Sau đó implement service pass tests
```

### 4. Pair với critique loop
Sau mỗi layer:
```
> Review code:
> - Có Java 25 idiomatic không?
> - Edge case nào miss?
> - Code có testable không?
> - N+1 hoặc inefficient operations?
```

### 5. Final review
```
> Đây là full project. Hãy:
> 1. Identify code smells
> 2. List potential bugs
> 3. Suggest 3 cải thiện top priority
> 4. Estimate effort cho mỗi cải thiện
```

---

## 📝 Reflection (sau khi xong)

Trong daily-journal-day10.md:

1. **Bao nhiêu thời gian thực tế** để làm xong (so với 6-8h estimate)?
2. **Phần khó nhất** là phần nào? Vì sao?
3. **AI usage**: tỉ lệ code AI viết vs bạn viết tự?
4. **Bug nào AI generate** mà bạn caught?
5. **Skill Phase 1 nào** bạn vẫn chưa thoải mái?
6. **Repo link**: push lên GitHub, paste link vào journal

---

## ✅ Self-check Checklist

- [ ] Project structure clear, modular
- [ ] All Java 25 features applied (records, sealed, switch, var, text blocks)
- [ ] Test coverage > 80%
- [ ] No external deps không cần thiết
- [ ] Build single jar deploy được
- [ ] README đầy đủ
- [ ] Push lên GitHub với good commits
- [ ] Demo được: `java -jar todo.jar` chạy ngon

---

## 📎 References

- [Jackson Documentation](https://github.com/FasterXML/jackson-docs)
- [Java NIO File Locking](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/channels/FileLock.html)
- [picocli](https://picocli.info/) — CLI framework Java (reference, không dùng trong bài này)
- Project mẫu inspiration: [todo.txt-cli](https://github.com/todotxt/todo.txt-cli)

---

## 🎉 Phase 1 Complete!

Tổng kết Phase 1 (Days 4-10):
- ✅ Java 25 modern syntax
- ✅ Records + sealed types + pattern matching
- ✅ Streams + Optional + functional Java
- ✅ Virtual Threads + structured concurrency
- ✅ Maven 4 deep dive
- ✅ JUnit 5 + AssertJ + Mockito
- ✅ Capstone CLI project

**Self-assessment**: rate level (1-4) cho mỗi:
- Java 25 syntax: __
- Records/sealed: __
- Streams/Optional: __
- Virtual Threads: __
- Maven: __
- Testing: __

Nếu < L2 cho ≥ 2 items → review trước khi vào Phase 2 (Spring Boot).

---
**Next**: Phase 2 — Spring Boot Core. Mở `phase-2-spring-boot/day-11.md`.
