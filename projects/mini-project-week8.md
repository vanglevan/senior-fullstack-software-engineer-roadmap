# Mini-Project Week 8: AI-Powered Code Reviewer GitHub Action

**Days**: 53-55 (giữa Phase 6)
**Effort**: ~8 hours
**Skill check**: Agentic engineering, MCP, GitHub Actions, prompt engineering

## 🎯 Mục tiêu

Build GitHub Action chạy AI code review trên mỗi PR với 3 perspectives, post inline comments.

## 🌐 How it works

```
Developer opens PR
   ↓
GitHub Action triggers
   ↓
Action reads PR diff
   ↓
Calls Claude API với 3 subagents:
   1. Security reviewer
   2. Performance reviewer
   3. Maintainability reviewer
   ↓
Aggregates findings
   ↓
Posts inline comments on diff (using GitHub API)
   ↓
Adds summary comment
   ↓
Sets check status (pass/fail based on severity)
```

## 📋 Features

1. **Configurable**: `.github/ai-reviewer.yml`:
   ```yaml
   reviewers:
     - security
     - performance
     - maintainability
   severity_threshold: high  # fail check if any HIGH
   max_comments: 20
   exclude_paths:
     - "**/*.lock"
     - "**/node_modules/**"
     - "docs/**"
   ```

2. **Differential**: Review chỉ changed lines (+ context), không full file
3. **Caching**: Same diff → reuse review (avoid API cost)
4. **Inline comments**: tag specific lines, không spam
5. **Summary**: top findings, severity breakdown
6. **Trust calibration**: human can react with 👎 → action learns to skip similar
7. **Cost tracking**: log tokens used per PR

## 📦 Tech stack

- TypeScript + Node 22
- @actions/core, @actions/github
- @anthropic-ai/sdk
- Vitest tests
- Build: tsup → single bundle for distribution

## 🏗️ Architecture

```
src/
├── action.ts                 -- entry point
├── github/
│   ├── pr.ts                 -- get PR diff, post comments
│   └── checks.ts             -- create check runs
├── reviewers/
│   ├── security.ts           -- system prompt + few-shot examples
│   ├── performance.ts
│   └── maintainability.ts
├── claude/
│   ├── client.ts             -- Anthropic SDK wrapper
│   └── prompt.ts             -- prompt templates
├── diff/
│   ├── parser.ts             -- parse unified diff
│   └── chunker.ts            -- group hunks for review
├── aggregator.ts             -- merge findings, dedupe
├── cache.ts                  -- diff hash → review cache
└── config.ts                 -- read .github/ai-reviewer.yml
```

## 🧪 System prompts (key reviewer)

### Security reviewer (excerpt)

```
You are a senior security engineer reviewing a pull request.

Focus areas:
- Authentication / authorization gaps
- Input validation / injection risks (SQL, XSS, SSRF, command)
- Secret leaks (hardcoded keys, credentials in logs)
- Cryptographic weaknesses
- Insecure deserialization
- IDOR (insecure direct object reference)

For each finding output JSON:
{
  "file": "path/to/file",
  "line": 42,
  "severity": "critical" | "high" | "medium" | "low",
  "category": "auth" | "injection" | "secret" | ...,
  "title": "Short title (< 60 chars)",
  "description": "What and why",
  "suggestion": "Concrete fix (code snippet ok)",
  "confidence": 0.0-1.0
}

Rules:
- ONLY report real issues. Don't lecture.
- Confidence < 0.7 → don't report unless severity = critical
- Skip style nits, formatting, naming.
- Max 5 findings per file.
```

## ✅ Acceptance criteria

- [ ] Works on real PR (test with 5+ PRs in test repo)
- [ ] Inline comments appear on correct lines
- [ ] Summary comment posted
- [ ] Check status reflects severity threshold
- [ ] Excludes paths in config respected
- [ ] Cache hits reduce API calls (verify trên 2 same diffs)
- [ ] Action runs < 3 min for medium PR (~500 LOC diff)
- [ ] API cost < $0.50 per medium PR (track + log)
- [ ] Tests:
  - [ ] Unit tests cho diff parser, aggregator
  - [ ] Mock Claude responses, test pipeline
  - [ ] Integration test với fake GitHub events

## 🔐 Security

- API key in GitHub secret, never log
- Don't include secrets in prompts (filter `.env`, keys)
- Rate limit per repo (1 review / PR / hour max)
- Don't post review on draft PRs unless opted in

## 🔴 Stretch

- [ ] Auto-suggest fixes (post as committable suggestions)
- [ ] Custom rules per repo (`.github/ai-reviewer-rules/*.md`)
- [ ] MCP server: integrate with team's internal docs to fetch context
- [ ] Slack notification cho CRITICAL findings
- [ ] Dashboard: review stats per repo, trends
- [ ] Re-review on push (only changed lines since last review)

## 🤖 AI Pair task (meta)

Use Claude Code TO BUILD an AI reviewer. Document workflow:
- Spec-driven dev
- Subagent design choices
- How you tested prompt quality
- Prompt iterations + reasons

## ✅ Quality checks

Before publishing as Action:
- [ ] README clear setup instructions
- [ ] action.yml has all inputs documented
- [ ] Example workflow provided
- [ ] LICENSE included
- [ ] Versioning scheme (v1, v1.0.0)
- [ ] Changelog
- [ ] Listed on GitHub Marketplace (optional)

## 📤 Submission

- Public repo as GitHub Action
- Test repo where you used it on 5+ PRs
- README + ARCHITECTURE.md + screencast
- Cost analysis: tokens used vs value delivered

---

## 💡 Note: Đây là project chuẩn bị cho Capstone Day 59-60

Tools agentic build trong tuần 8 sẽ được dùng để review chính capstone TaskFlow. Eat your own dog food!
