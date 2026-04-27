# Mini-Project Week 1: Java 25 CLI - Personal Finance Tracker

**Days**: 8-10 (sau Phase 1)
**Effort**: ~6 hours
**Skill check**: Java 25 features, Maven 4, JUnit 5

## 🎯 Yêu cầu

Build CLI app `finance-tracker` với:

```
$ finance add expense 50000 "Lunch" --category food
Added: Expense #1 — 50,000 VND — Lunch (food)

$ finance add income 10000000 "Salary" --category work
Added: Income #2 — 10,000,000 VND — Salary (work)

$ finance list --month 2026-01
Date         Type      Amount         Category   Description
2026-01-15   Expense   -50,000        food       Lunch
2026-01-15   Income    +10,000,000    work       Salary

$ finance summary --month 2026-01
Total Income:   10,000,000 VND
Total Expense:  50,000 VND
Net:            +9,950,000 VND

By category (expense):
  food: 50,000 (100%)
```

## 📋 Tech requirements

- Java 25 (records, sealed, pattern matching, switch expressions)
- Maven 4
- Picocli for CLI parsing
- Jackson for JSON storage (~/.finance/data.json)
- JUnit 5 + AssertJ tests, mutation score ≥ 70%
- README với usage examples

## 🏗️ Architecture (suggested)

```
src/main/java/com/example/finance/
├── App.java                    -- Picocli main
├── domain/
│   ├── Transaction.java        -- sealed (Income | Expense)
│   ├── Category.java           -- enum
│   └── Money.java              -- value object (BigDecimal + currency)
├── store/
│   ├── TransactionStore.java   -- interface
│   └── JsonFileStore.java      -- impl
├── service/
│   ├── TransactionService.java -- business logic
│   └── SummaryService.java     -- aggregations
└── cli/
    ├── AddCommand.java
    ├── ListCommand.java
    └── SummaryCommand.java
```

## ✅ Acceptance criteria

- [ ] All 4 commands work as shown
- [ ] Data persists across runs (JSON file)
- [ ] Sealed `Transaction` với pattern matching trong switch
- [ ] `Money` immutable record, BigDecimal arithmetic
- [ ] Tests: ≥ 30 tests, ≥ 70% mutation score
- [ ] Errors: friendly messages (not stack traces)
- [ ] `--help` works on all commands
- [ ] `mvn package` produces runnable JAR (`java -jar target/finance.jar ...`)
- [ ] README has install + usage + dev sections

## 🔴 Stretch goals

- [ ] Export CSV (`finance export --format csv --out report.csv`)
- [ ] Budget per category (`finance budget set food 2000000`, alert nếu over)
- [ ] Multi-currency với exchange rate
- [ ] Backup/restore commands
- [ ] Unit + integration test split, JaCoCo report

## 🤖 AI Pair Programming Task

1. Spec-driven: write `SPEC.md` với behaviors trước khi code
2. Bảo Claude generate skeleton từ spec (KHÔNG implement logic)
3. TDD: 1 test → AI suggest impl → review → commit
4. Cuối cùng: AI review full code, identify smells

## 📊 Self-eval

| Skill | Beginner | Intermediate | Advanced |
|---|---|---|---|
| Sealed/pattern matching | Used in 1 place | Used appropriately throughout | Refactored "instanceof chain" code into sealed |
| Records | Plain DTOs | With validation, derived fields | With deconstruction in patterns |
| Money handling | double | BigDecimal | BigDecimal + currency-aware |
| Error handling | try/catch | Optional/Result types | Custom domain exceptions hierarchy |
| CLI UX | Works | --help, validation | Tab completion, color output |

## 📤 Submission

Create public GitHub repo `finance-tracker`. Include:
- Code
- README
- `RETRO.md` — what worked, what's hard, how AI helped
- 5-min screencast demo

Share link với mentor.
