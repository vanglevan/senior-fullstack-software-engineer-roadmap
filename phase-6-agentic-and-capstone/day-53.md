# Day 53 — AI Code Review Patterns

## 🎯 Mục tiêu hôm nay

- Master AI code review workflows: pre-PR, in-PR, post-merge
- Build review subagents với specialized perspectives (security, performance, accessibility)
- Setup PR Bot với Claude
- Avoid review theater (rubber-stamping AI output)
- Establish trust calibration: when to trust AI review vs not

**Time budget**: 4-5 giờ

---

## 📚 Lý thuyết (45 min)

### Review levels

```
[Self-review by author] → [AI pre-PR review] → [Human peer review] → [AI in-PR bot] → [Merge]
       (5 min)                  (auto)                (15-30 min)         (auto)
```

AI **không thay** human review. AI là **first-pass filter** để human focus vào high-value review (architecture, business logic).

### What AI is good at

✅ Pattern detection (SQL injection, missing null check)
✅ Style consistency (naming, formatting)
✅ Test coverage gaps (functions without tests)
✅ Documentation gaps
✅ Cross-file impact analysis (đổi API → caller cần update?)
✅ Spec compliance (does code match spec X?)

### What AI is bad at

❌ Architecture decisions (domain knowledge)
❌ Business logic correctness (chỉ user biết requirement)
❌ Security context (threat model riêng của bạn)
❌ Performance under real load (chỉ profiler biết)
❌ Cultural/team conventions không in CLAUDE.md

---

## 🧪 Code-along: Multi-perspective review (60 min)

### Subagent suite

`.claude/agents/security-reviewer.md`:
```markdown
---
description: OWASP-aware security review of code diffs
tools: Read, Grep, Bash(git diff:*)
---

You are a security reviewer. Find issues in the diff focusing on:

**MUST CHECK**:
- SQL injection (string concatenation in queries, missing prepared statements)
- XSS (unescaped output, innerHTML, v-html, [innerHTML])
- Auth/authz (missing @PreAuthorize, IDOR, JWT validation)
- Secrets in code (API keys, passwords, tokens)
- Path traversal (`../` not sanitized in file paths)
- SSRF (user-controlled URLs in fetch/RestTemplate)
- Insecure deserialization
- Weak crypto (MD5, SHA1 for passwords; ECB mode)
- Race conditions (TOCTOU, missing transactions)

**Report format**:
| Severity | File:Line | Issue | Why | Fix |
|---|---|---|---|---|

Severity: CRITICAL > HIGH > MEDIUM > LOW

If no issues: say "No security issues found in diff" — don't manufacture findings.
```

`.claude/agents/performance-reviewer.md`:
```markdown
---
description: Performance and scalability review
tools: Read, Grep, Bash(git diff:*)
---

Review the diff for performance issues:

**Java/Spring specific**:
- N+1 queries (lazy loading in loops)
- Missing pagination on list endpoints
- Synchronous calls in hot path (use @Async or CompletableFuture)
- Inefficient stream operations (collect → modify → re-collect)
- Missing indexes hint (queries on unindexed columns)
- Connection leaks (try-with-resources missing)
- Allocations in tight loops

**Angular/TS specific**:
- Missing OnPush change detection
- Unbounded subscriptions (no takeUntilDestroyed)
- Heavy computation in template (use signals/memo)
- Missing trackBy in @for
- Large bundle imports (importing whole lodash)
- Memory leaks (event listeners not cleaned)

For each finding, estimate impact (latency / memory / bundle size).
```

`.claude/agents/test-reviewer.md`:
```markdown
---
description: Reviews test quality and coverage
tools: Read, Grep, Bash(./mvnw:*), Bash(pnpm test:*)
---

Review tests in the diff. Check:

1. **Coverage**: Functions in production code without tests?
2. **Quality**:
   - Are tests testing behavior, not implementation?
   - Avoid mocking what you don't own (mocking std lib classes)
   - 1 logical assertion per test (or related ones)
   - Test names describe scenario (`given_when_then` style)
3. **Edge cases tested**:
   - Null/empty inputs
   - Boundary values
   - Error paths (not just happy path)
   - Concurrent access (if relevant)
4. **Anti-patterns**:
   - Tests that pass even with bugs (assertions too weak)
   - Excessive mocking (test becomes copy of impl)
   - Random data without seed (flaky)
   - Time-dependent without Clock injection

Suggest specific test cases that should be added.
```

### Orchestrator command

`.claude/commands/full-review.md`:
```markdown
---
description: Run full multi-agent review on current branch diff vs main
allowed-tools: Bash(git:*), Task
---

Run review in parallel using subagents:

1. Get diff: `git diff main...HEAD`
2. Run subagents in parallel:
   - security-reviewer
   - performance-reviewer
   - test-reviewer
   - architect (if structural changes)
3. Aggregate findings into single markdown report:
   - Group by severity
   - Deduplicate similar findings
   - Add summary at top: total issues, recommendation (block | request changes | approve)
4. Output to `review-report.md`

Don't include praise/positive comments. Only actionable findings.
```

---

## 🧪 PR Bot setup (60 min)

### GitHub Action: Claude PR review

`.github/workflows/claude-review.yml`:
```yaml
name: Claude PR Review

on:
  pull_request:
    types: [opened, synchronize]

permissions:
  contents: read
  pull-requests: write

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Get PR diff
        id: diff
        run: |
          git diff origin/${{ github.base_ref }}...HEAD > pr.diff
          echo "size=$(wc -l < pr.diff)" >> $GITHUB_OUTPUT

      - name: Skip if too large
        if: steps.diff.outputs.size > 2000
        run: |
          gh pr comment ${{ github.event.pull_request.number }} \
            --body "⚠️ Diff > 2000 lines, skipping AI review. Please split this PR."
          exit 0
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}

      - name: Run Claude review
        uses: anthropics/claude-code-action@v1   # hypothetical action
        with:
          api-key: ${{ secrets.ANTHROPIC_API_KEY }}
          prompt-file: .github/review-prompt.md
          input-file: pr.diff
          output-file: review.md

      - name: Post review comment
        run: |
          gh pr comment ${{ github.event.pull_request.number }} --body-file review.md
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

### Review prompt for bot

`.github/review-prompt.md`:
```markdown
You are reviewing a pull request. The diff is provided.

Focus on:
1. Bugs (correctness, edge cases)
2. Security (OWASP top 10)
3. Test coverage (does it test what it changes?)
4. Convention adherence (per CLAUDE.md if attached)

Format:
## Summary
[1 paragraph: what this PR does, your overall assessment]

## Required changes
[Issues that block merge]

## Suggestions
[Nice-to-haves]

## Questions for author
[Clarifications]

Be concise. No filler praise. If diff is good, say so briefly.
```

---

## 🧪 Trust calibration (30 min)

### When to trust AI review

| Scenario | Trust level | Action |
|---|---|---|
| AI flags missing null check on public API | ⭐⭐⭐⭐⭐ | Fix |
| AI flags SQL injection | ⭐⭐⭐⭐⭐ | Fix immediately |
| AI flags "this is over-engineered" | ⭐⭐ | Discuss, don't blindly refactor |
| AI flags "consider using pattern X" | ⭐⭐⭐ | Evaluate, ignore if doesn't fit |
| AI flags "this looks correct" | ⭐⭐ | Don't relax — AI misses things |
| AI flags business logic error | ⭐⭐ | Verify against spec, AI doesn't know domain |

### Anti-pattern: "Looks good to me, AI approved"

Khi AI bot say "looks good", **đừng** thay thế cho human review. AI bias to approve (helpful tendency).

**Mitigation**: Bot luôn output ít nhất 1 question/suggestion, kể cả với clean PR (force human engagement).

---

## 🟢 Bài tập cơ bản (45 min)

1. Setup 3 subagents (security, performance, test) như trên.
2. Run trên 1 PR cũ của bạn → đọc output.
3. So sánh với review của human → AI miss gì? AI catch thêm gì?

## 🟡 Bài tập trung bình (75 min)

**Build PR template + Claude review trigger**:
- Tạo `.github/pull_request_template.md` với checklist
- Khi PR opened → bot chạy review → comment kết quả
- Nếu CRITICAL/HIGH issue → bot add label `needs-changes`, block merge
- Author push fix → bot re-review tự động (only on changed lines)

## 🔴 Bài tập nâng cao (90 min)

**Differential review**:
Bot review **chỉ phần thay đổi** so với baseline (main), không review cả file.

Implementation:
- Parse `git diff` thành chunks (hunks)
- Cho mỗi hunk: feed AI: hunk + 50 lines context xung quanh
- Aggregate findings, deduplicate
- Group by file, post 1 comment / file (tránh spam)

So sánh với "review whole file" approach: số false positive giảm bao nhiêu?

---

## 🤖 AI Pair Programming Task (mandatory)

**Self-review on your last PR**:
> "Đây là diff của PR cuối tôi merge tuần trước. Tôi đã ship rồi, không sửa được nữa, nhưng tôi muốn học từ nó. Review nó với tư cách:
> 1. Senior engineer 5 năm Java/Spring (tìm bug, antipattern)
> 2. Security engineer (tìm vuln)
> 3. Performance engineer (tìm bottleneck)
> 4. New hire just onboarded (gì confusing? docs nào thiếu?)
>
> Output 4 perspectives riêng biệt, không trộn. Top 3 findings mỗi perspective."

Plot lessons learned vào personal journal.

---

## ✅ Self-check

- [ ] Setup được multi-perspective review subagents
- [ ] PR bot integration với GitHub Actions hoạt động
- [ ] Hiểu khi nào trust AI review vs không
- [ ] Không "rubber-stamp" AI output
- [ ] Review template ép human engagement (không pure auto)

## 📎 References

- [GitHub Code Review Best Practices](https://github.com/features/code-review/)
- [Google Engineering Practices — Code Review](https://google.github.io/eng-practices/review/reviewer/)
- [Anthropic Claude Code GitHub Action](https://docs.claude.com/en/docs/claude-code/github-actions)

## 📝 Daily journal

> AI review tốt nhất là khi nào? Worst nhất khi nào? Document 1 case AI catch bug bạn miss, và 1 case AI tự bịa "issue" không có thật.
