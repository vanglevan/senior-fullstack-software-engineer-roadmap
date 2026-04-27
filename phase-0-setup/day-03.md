# Day 03 — Project Workflow (Git, Conventional Commits, PR Process, AI-augmented)

> 🎯 **Mục tiêu hôm nay**: Master git workflow chuẩn industry, conventional commits, PR process; setup AI-augmented git workflow.

⏱️ **Time budget**: 5-6 giờ

---

## 📚 Lý thuyết (60 min)

### 1. Tại sao workflow quan trọng?

Junior thường code → commit "fix" → push. Middle phải:
- Code có **branch strategy** rõ ràng
- Commit messages có **structure** (để parse, để generate changelog)
- PR có **template, review, CI** chuẩn
- Hợp tác với teammate (hoặc AI agent) **không bị conflict**

### 2. Git workflow chuẩn 2026

**3 strategies phổ biến:**

| Strategy | Khi nào dùng | Ưu | Nhược |
|---|---|---|---|
| **GitFlow** | Software có release versions, mobile app | Cấu trúc rõ | Phức tạp, slow |
| **GitHub Flow** | Web app, deploy liên tục | Đơn giản, fast | Cần CI/CD chắc |
| **Trunk-based** | Big team, deploy nhiều lần/ngày | Cực fast | Cần discipline |

**Plan này dùng GitHub Flow** (phù hợp web app):
```
main (always deployable)
  ↑
feature/TASK-123-add-login  ← short-lived branch
fix/TASK-456-cors-issue
chore/upgrade-deps
```

### 3. Conventional Commits

Spec: https://www.conventionalcommits.org

Format: `<type>(<scope>): <description>`

**Types**:
- `feat`: new feature
- `fix`: bug fix
- `docs`: documentation
- `style`: formatting (no code change)
- `refactor`: code change, no behavior change
- `perf`: performance improvement
- `test`: tests
- `chore`: build, deps, config
- `ci`: CI/CD changes

**Examples**:
```
feat(auth): add JWT-based login endpoint
fix(api): handle null in OrderService.calculate
docs(readme): update setup instructions
refactor(user): extract validation to separate service
test(order): add integration tests for refund flow
chore(deps): bump spring-boot from 4.0.4 to 4.0.5

BREAKING CHANGE: Removed deprecated /v1/users endpoint
```

**Why bother?**
- Auto-generate CHANGELOG
- Trigger semantic versioning
- Easier code review
- AI dễ understand history

### 4. PR (Pull Request) anatomy

Một PR tốt có:
1. **Title**: Conventional commit style
2. **Description**: WHY (not just WHAT)
3. **Linked issue/ticket**
4. **Screenshots/videos** (nếu UI)
5. **Test plan**
6. **Self-review** done first
7. **CI green**
8. **Reasonable size** (< 500 LOC ideal)

### 5. AI-augmented git workflow

AI có thể giúp ở mỗi bước:
- **Commit message**: AI generate từ diff
- **PR description**: AI generate từ commits
- **Code review**: AI as second reviewer
- **Resolve merge conflicts**: AI giúp hiểu intent

---

## 🧪 Code-along (90 min)

### Part 1: Git config chuẩn

```bash
# Identity
git config --global user.name "Your Name"
git config --global user.email "you@email.com"

# Defaults
git config --global init.defaultBranch main
git config --global pull.rebase true
git config --global push.autoSetupRemote true
git config --global core.editor "code --wait"

# Useful aliases
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.lg "log --oneline --graph --decorate --all"
git config --global alias.last "log -1 HEAD"
git config --global alias.unstage "reset HEAD --"

# Auto-rebase on pull
git config --global rebase.autoStash true

# Better diff
git config --global diff.algorithm histogram
```

### Part 2: Setup PR template + commit hooks

#### Tạo project test
```bash
mkdir ~/dev/playground/day03/git-workflow-demo && cd $_
git init
echo "# Git Workflow Demo" > README.md
git add . && git commit -m "chore: initial commit"
```

#### PR template
```bash
mkdir -p .github
cat > .github/pull_request_template.md << 'EOF'
## What
<!-- Brief summary of WHAT this PR does -->

## Why
<!-- WHY this change is needed. Link to issue if applicable -->
Closes #

## How
<!-- HOW you implemented it. Notable design decisions -->

## Testing
<!-- How was this tested? -->
- [ ] Unit tests added
- [ ] Integration tests added
- [ ] Manual testing done
- [ ] Tested in dev environment

## Screenshots / Demos
<!-- If UI changes, attach screenshots or recordings -->

## Checklist
- [ ] Self-reviewed code
- [ ] No console.log / println / TODO without ticket
- [ ] No hardcoded secrets
- [ ] Documentation updated (README, ADR, etc.)
- [ ] CHANGELOG.md updated (if user-facing)
- [ ] Breaking changes documented

## Reviewers' focus
<!-- Specific areas you want reviewers to focus on -->
EOF
```

#### Issue templates
```bash
mkdir -p .github/ISSUE_TEMPLATE

cat > .github/ISSUE_TEMPLATE/bug_report.md << 'EOF'
---
name: Bug report
about: Report a bug
labels: bug
---

## Description
<!-- Clear description of the bug -->

## Steps to reproduce
1.
2.
3.

## Expected behavior

## Actual behavior

## Environment
- OS:
- Browser/Java version:
- App version:

## Logs / Screenshots
EOF

cat > .github/ISSUE_TEMPLATE/feature_request.md << 'EOF'
---
name: Feature request
about: Suggest a feature
labels: enhancement
---

## Problem
<!-- What problem does this feature solve? -->

## Proposed solution

## Alternatives considered

## Additional context
EOF
```

#### Commitlint (enforce conventional commits)

```bash
npm init -y
npm install --save-dev @commitlint/cli @commitlint/config-conventional husky

cat > commitlint.config.js << 'EOF'
module.exports = {
  extends: ['@commitlint/config-conventional'],
  rules: {
    'subject-case': [0],
    'header-max-length': [2, 'always', 100],
  },
};
EOF

# Setup husky
npx husky init
echo "npx --no-install commitlint --edit \$1" > .husky/commit-msg
chmod +x .husky/commit-msg
```

Test:
```bash
git add .
git commit -m "bad message"
# Should be REJECTED

git commit -m "chore: setup commitlint and husky"
# Should pass
```

### Part 3: Branching workflow

```bash
# Start from main
git checkout main
git pull

# Create feature branch
git checkout -b feat/TASK-001-add-greeting

# Make changes
echo "console.log('hello');" > greet.js
git add . && git commit -m "feat(greet): add greeting script"

# Push branch
git push -u origin feat/TASK-001-add-greeting

# Create PR
gh pr create --fill
```

### Part 4: AI-augmented git

#### Auto-generate commit message
```bash
git add .

# Pipe diff to Claude Code
git diff --cached | claude -p "Generate a conventional commit message for this diff. Output only the message, no explanation."

# Or use a custom command
```

Tạo `~/.claude/commands/commit.md`:
```markdown
Generate a conventional commit message based on staged changes.

Steps:
1. Run `git diff --cached` to see staged changes
2. Analyze the changes
3. Determine the type (feat/fix/docs/refactor/etc.)
4. Determine the scope (folder or component)
5. Write a clear subject line (< 80 chars)
6. If significant, add body explaining why

Output ONLY the commit message, no preamble.
```

Test:
```bash
git add some-file.js
claude
> /commit
# Copy output to git commit -m "..."
```

#### AI-generated PR description
```bash
# After pushing branch
git log main..HEAD --oneline | claude -p "Generate a PR description in markdown for these commits. Include: what, why, how, testing notes."
```

---

## 🟢 Bài tập cơ bản (45 min)

### Bài 3.1 — Setup repo template

Tạo repo `mentoring-template` với:
- README.md có structure chuẩn (về, prerequisites, run, contribute)
- `.gitignore` cho Java + Node
- LICENSE (MIT)
- `.github/pull_request_template.md`
- `.github/ISSUE_TEMPLATE/bug_report.md` và `feature_request.md`
- `CONTRIBUTING.md` với guidelines
- `commitlint.config.js`
- `CHANGELOG.md` empty với placeholder

Push lên GitHub, mark là Template repository (Settings → Template repository).

### Bài 3.2 — Conventional commits practice

Cho 5 git diff sau, viết conventional commit message:

1. **Diff 1**: Thêm endpoint `/users/{id}` trả user by id, kèm test
2. **Diff 2**: Sửa null pointer exception trong `OrderService.calculateTax()`
3. **Diff 3**: Update README với hướng dẫn Docker setup mới
4. **Diff 4**: Refactor `UserValidator` thành `UserValidationService` (no behavior change)
5. **Diff 5**: Bump dependencies, breaking change: removed deprecated `/v0` API

<details>
<summary>💡 Hint (đáp án 1 ví dụ)</summary>

Diff 1:
```
feat(users): add GET /users/{id} endpoint

Returns user details by ID. Returns 404 if not found.
Includes integration test with @WebMvcTest.

Closes #42
```
</details>

### Bài 3.3 — Branch naming practice

Cho 5 task, đặt tên branch:
1. Add login với JWT
2. Fix bug: avatar upload báo lỗi 500
3. Tạo Dockerfile cho frontend
4. Migrate database từ MySQL sang Postgres
5. Update Spring Boot 4.0.4 → 4.0.5

Format: `<type>/<TICKET-ID>-<slug>` hoặc `<type>/<slug>` nếu không có ticket.

---

## 🟡 Bài tập trung bình (60 min)

### Bài 3.4 — Real PR workflow simulation

Sử dụng template repo bài 3.1:

1. Clone về local
2. Tạo branch `feat/add-calculator`
3. Implement 1 file `Calculator.java` với methods: `add`, `subtract`, `multiply`, `divide` (handle div by zero)
4. Viết test `CalculatorTest.java` với 5+ test cases
5. Commit theo conventional commits (3+ commits có ý nghĩa, không chỉ "WIP")
6. Push và tạo PR với template đầy đủ
7. Tự review PR — comment lên ít nhất 2 chỗ tự suggest improvement
8. Apply suggestions → commit → push
9. Merge với squash

**Acceptance**:
- PR có description đầy đủ (what/why/how/testing)
- Có ít nhất 3 commits với conventional format
- CI status green (chưa setup CI thì skip)
- Self-review comments visible

### Bài 3.5 — Resolve merge conflict practice

Tạo conflict có chủ đích:

```bash
git checkout main
echo "Line A" > shared.txt
git add . && git commit -m "chore: add shared file"

# Branch 1
git checkout -b feat/branch-1
echo -e "Line A\nLine B" > shared.txt
git commit -am "feat: add line B"

# Branch 2 (parallel)
git checkout main
git checkout -b feat/branch-2
echo -e "Line A\nLine C" > shared.txt
git commit -am "feat: add line C"

# Merge branch 1 to main
git checkout main
git merge feat/branch-1

# Try merge branch 2 → conflict!
git merge feat/branch-2
```

**Yêu cầu**:
1. Resolve conflict bằng cách giữ cả Line B và Line C
2. Dùng AI assist (Claude Code) để hiểu conflict markers
3. Commit với message giải thích resolution

---

## 🔴 Bài tập nâng cao (90 min)

### Bài 3.6 — Setup full GitHub Actions CI

Trong template repo, thêm `.github/workflows/ci.yml`:

```yaml
name: CI

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  commitlint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: actions/setup-node@v4
        with:
          node-version: '22'
      - run: npm ci
      - run: npx commitlint --from origin/main --to HEAD --verbose

  java-test:
    runs-on: ubuntu-latest
    if: hashFiles('pom.xml') != ''
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '25'
          cache: maven
      - run: ./mvnw test

  node-test:
    runs-on: ubuntu-latest
    if: hashFiles('package.json') != ''
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v3
        with:
          version: 9
      - uses: actions/setup-node@v4
        with:
          node-version: '22'
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: pnpm test

  pr-size:
    runs-on: ubuntu-latest
    if: github.event_name == 'pull_request'
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: Check PR size
        run: |
          ADDITIONS=$(git diff origin/main --shortstat | awk '{print $4}')
          if [ "${ADDITIONS:-0}" -gt 800 ]; then
            echo "::warning::PR has ${ADDITIONS} additions. Consider splitting."
          fi
```

**Acceptance**: Push lên, tạo PR test, CI chạy.

### Bài 3.7 — AI-powered code review bot setup

Tạo `.github/workflows/ai-review.yml` (sẽ deep dive Day 53):

```yaml
name: AI PR Review

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  ai-review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: Get diff
        run: |
          git diff origin/main...HEAD > pr-diff.patch
          wc -l pr-diff.patch
      - name: Run AI review (placeholder)
        run: |
          echo "Day 53 will integrate Claude API for actual review"
          echo "Today: just set up the workflow file"
```

> 💡 Đây là placeholder. Day 53 sẽ implement actual AI review with Claude API.

---

## 🤖 AI Pair Programming Task

### Task: Auto-changelog generator

Yêu cầu Claude Code:
```
> Tôi có repo với conventional commits. Tạo cho tôi script Bash hoặc Node.js
> để generate CHANGELOG.md tự động:
>
> 1. Đọc git log từ tag cuối đến HEAD
> 2. Group commits theo type (feat, fix, etc.)
> 3. Skip merge commits
> 4. Format markdown chuẩn keepachangelog.com
> 5. Append vào CHANGELOG.md (không overwrite)
> 6. Có flag --dry-run để preview
> 
> Constraints:
> - Không cần dependencies (Node built-in only nếu Node)
> - Cross-platform (macOS, Linux)
> - Có error handling cẩn thận
> 
> Plan-first: list approach và edge cases trước khi code.
```

**Acceptance**: Script chạy được trên repo demo, output đúng format.

---

## ✅ Self-check Checklist

- [ ] Git config có aliases và defaults chuẩn
- [ ] Setup commitlint + husky để enforce conventional commits
- [ ] Tạo được PR với template đầy đủ
- [ ] Hiểu khác biệt GitHub Flow vs GitFlow vs Trunk-based
- [ ] Resolve được merge conflict với AI assist
- [ ] Setup được GitHub Actions CI cơ bản
- [ ] Có template repo để reuse
- [ ] Custom Claude Code command `/commit` hoạt động

---

## 📎 References

### Git
- [Pro Git Book](https://git-scm.com/book/en/v2) — kinh điển
- [Atlassian Git Tutorials](https://www.atlassian.com/git/tutorials)
- [Oh Shit, Git!?!](https://ohshitgit.com/) — common mistakes

### Conventional Commits
- [Spec](https://www.conventionalcommits.org/en/v1.0.0/)
- [Commitlint](https://commitlint.js.org/)
- [Conventional Changelog](https://github.com/conventional-changelog/conventional-changelog)

### GitHub
- [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow)
- [About PRs](https://docs.github.com/en/pull-requests)
- [GitHub Actions docs](https://docs.github.com/en/actions)

### AI in git workflows
- [Claude Code custom commands](https://docs.claude.com/en/docs/claude-code/custom-commands)
- [Generating commit messages with AI](https://github.com/Nutlope/aicommits) — example

---

## 📝 Daily Journal Prompt

1. Workflow nào hiện tại bạn đang làm sai (sau khi học hôm nay)?
2. AI giúp bạn nhất ở bước nào trong workflow git?
3. Phase 0 đã xong. Cảm thấy ready cho Phase 1 chưa? Có gì còn confusion?

---

## 🎉 Phase 0 Complete!

Bạn đã hoàn thành Phase 0. Tổng kết:
- ✅ Dev environment setup
- ✅ AI tooling fluent
- ✅ Project workflow chuẩn industry
- ✅ Conventional commits + PR process

**Next**: Phase 1 — Modern Java Foundation. Mở `phase-1-java-foundation/day-04.md`.
