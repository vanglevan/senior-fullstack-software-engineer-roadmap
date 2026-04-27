# 02 — Tools & Setup: Hướng dẫn cài đặt chi tiết

> Đây là **bible setup** cho 60 ngày tới. Làm 1 lần, làm cho đúng.

---

## 🎯 Mục tiêu

Sau khi xong file này, máy của mentee có thể:
1. Chạy được Java 25 + build Spring Boot project
2. Chạy được Node 22 + build Angular 21 project
3. Chạy được Docker + docker-compose
4. Tích hợp được Claude Code (agentic AI) vào workflow

---

## 📋 Checklist tổng (in ra dán cạnh máy tính)

### Backend toolchain
- [ ] JDK 25 LTS (Eclipse Temurin) cài đặt + `JAVA_HOME` set
- [ ] Maven 4.x cài đặt + `MAVEN_HOME` set
- [ ] IntelliJ IDEA Ultimate (hoặc Community + plugins)
- [ ] PostgreSQL 17 (chạy local hoặc qua Docker)
- [ ] DBeaver (hoặc TablePlus) — DB GUI

### Frontend toolchain
- [ ] Node.js 22 LTS (qua `nvm` hoặc `fnm` để dễ switch version)
- [ ] Angular CLI 21 (`npm install -g @angular/cli@21`)
- [ ] VS Code + extensions
- [ ] Browser dev tools (Chrome/Edge có Angular DevTools extension)

### DevOps toolchain
- [ ] Docker Desktop (hoặc Colima trên macOS, Podman trên Linux)
- [ ] Git ≥ 2.40
- [ ] GitHub CLI (`gh`)

### AI toolchain ⭐
- [ ] Claude Code (CLI) — primary agentic tool
- [ ] Cursor hoặc Windsurf (IDE-based)
- [ ] GitHub Copilot (inline autocomplete)
- [ ] MCP Inspector (để test MCP servers)

---

## 🐧 Chọn OS

### macOS
- Homebrew là package manager chính
- Apple Silicon (M-series) khuyến nghị
- Rosetta 2 cài sẵn nếu cần x86 compat

### Linux
- Ubuntu 24.04 LTS hoặc Fedora 41+
- Tốt nhất cho dev experience

### Windows
- **Bắt buộc dùng WSL2 + Ubuntu 24.04**
- Native Windows sẽ gặp nhiều lỗi (path, line ending, permission)
- IDE chạy native Windows, code chạy WSL → dùng "Remote - WSL" extension

---

## ☕ Backend Setup

### 1. Java 25 LTS

#### macOS (Homebrew)
```bash
brew install --cask temurin@25
# Verify
java -version
# Expected: openjdk 25 ...
```

#### Linux (SDKMAN — khuyến nghị)
```bash
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
sdk install java 25-tem
sdk default java 25-tem
```

#### Windows WSL
```bash
# Trong WSL terminal
sudo apt update
sudo apt install -y wget apt-transport-https
wget -O - https://packages.adoptium.net/artifactory/api/gpg/key/public | sudo apt-key add -
echo "deb https://packages.adoptium.net/artifactory/deb $(awk -F= '/^VERSION_CODENAME/{print$2}' /etc/os-release) main" | sudo tee /etc/apt/sources.list.d/adoptium.list
sudo apt update
sudo apt install -y temurin-25-jdk
```

#### Set JAVA_HOME
```bash
# .bashrc / .zshrc
export JAVA_HOME=$(/usr/libexec/java_home -v 25)   # macOS
export JAVA_HOME=/usr/lib/jvm/temurin-25-jdk-amd64  # Linux
export PATH=$JAVA_HOME/bin:$PATH
```

**Verify**:
```bash
java --version
javac --version
echo $JAVA_HOME
```

### 2. Maven 4.x

```bash
# macOS
brew install maven

# SDKMAN
sdk install maven 4.0.0

# Windows WSL
sudo apt install -y maven
```

**Verify**: `mvn --version` (phải hiển thị Java 25)

> 💡 Maven 4 có Maven Daemon (`mvnd`) — nhanh hơn nhiều cho dev:
> ```bash
> sdk install mvnd
> mvnd --version
> ```

### 3. IntelliJ IDEA

- Download: https://www.jetbrains.com/idea/
- **Ultimate** (có Spring support) — có trial 30 ngày hoặc license sinh viên miễn phí
- **Community** + plugins (Lombok, Spring Initializr) — miễn phí nhưng thiếu Spring tools

**Plugins bắt buộc:**
- Spring Boot Helper
- Lombok
- Database Tools (built-in Ultimate)
- AI Assistant (built-in Ultimate)
- SonarLint
- Save Actions

**Settings quan trọng:**
- File → Settings → Build → Build Tools → Maven → Maven home: chọn Maven 4 đã cài
- File → Settings → Build → Compiler → Build process heap size: **4096 MB**
- File → Settings → Editor → File Encodings: **UTF-8** all

### 4. PostgreSQL 17

**Khuyến nghị**: Chạy qua Docker để tránh "ô nhiễm" máy.

```bash
docker run -d \
  --name postgres-dev \
  -e POSTGRES_PASSWORD=devpass \
  -e POSTGRES_DB=mentoringdb \
  -p 5432:5432 \
  -v postgres-data:/var/lib/postgresql/data \
  postgres:17-alpine
```

**DBeaver** để connect:
- Download: https://dbeaver.io/download/
- New connection → PostgreSQL → host: `localhost`, port: `5432`, db: `mentoringdb`, user: `postgres`, pass: `devpass`

---

## 🅰️ Frontend Setup

### 1. Node.js 22 LTS qua nvm/fnm

```bash
# fnm (faster than nvm) — khuyến nghị
curl -fsSL https://fnm.vercel.app/install | bash
# .bashrc / .zshrc
eval "$(fnm env --use-on-cd)"

fnm install 22
fnm default 22
```

**Verify**: `node --version` (v22.x.x), `npm --version`

### 2. Angular CLI 21

```bash
npm install -g @angular/cli@21
ng version
# Should show Angular CLI: 21.x.x
```

### 3. pnpm (faster, more disk-efficient than npm)

```bash
npm install -g pnpm
pnpm --version
```

> 💡 Plan này dùng **pnpm** mặc định trong các example (nhanh + tiết kiệm disk).

### 4. VS Code

- Download: https://code.visualstudio.com/

**Extensions bắt buộc:**
```bash
code --install-extension Angular.ng-template
code --install-extension dbaeumer.vscode-eslint
code --install-extension esbenp.prettier-vscode
code --install-extension ms-vscode.vscode-typescript-next
code --install-extension formulahendry.auto-rename-tag
code --install-extension christian-kohler.path-intellisense
code --install-extension eamodio.gitlens
code --install-extension GitHub.copilot
code --install-extension GitHub.copilot-chat
```

**Settings (`settings.json`):**
```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit",
    "source.organizeImports": "explicit"
  },
  "typescript.preferences.importModuleSpecifier": "relative",
  "typescript.tsdk": "node_modules/typescript/lib",
  "files.eol": "\n",
  "files.insertFinalNewline": true,
  "files.trimTrailingWhitespace": true
}
```

---

## 🐳 DevOps Setup

### Docker Desktop

- macOS / Windows: https://www.docker.com/products/docker-desktop/
- Linux: cài Docker Engine + Compose plugin trực tiếp

```bash
# Linux
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
# logout & login lại
```

**Verify:**
```bash
docker --version
docker compose version
docker run hello-world
```

### Git ≥ 2.40

```bash
# macOS: đi kèm Xcode CLT, hoặc brew install git
# Linux:
sudo apt install -y git
# Windows: Git for Windows + WSL git
git --version
```

**Config bắt buộc:**
```bash
git config --global user.name "Your Name"
git config --global user.email "you@email.com"
git config --global init.defaultBranch main
git config --global pull.rebase true
git config --global core.autocrlf input  # Linux/macOS
git config --global core.editor "code --wait"
```

### GitHub CLI

```bash
# macOS
brew install gh

# Linux
sudo apt install gh

# Login
gh auth login
```

---

## 🤖 AI Toolchain Setup ⭐

> Đây là phần **đặc biệt quan trọng**. Đầu tư time setup ngay từ Day 1.

### 1. Claude Code (CLI agentic)

[Claude Code](https://www.anthropic.com/claude-code) là CLI tool cho phép Claude làm việc trực tiếp với codebase của bạn ở mức agentic — đọc/sửa nhiều file, chạy command, tự test.

**Yêu cầu**: Node.js 18+ và Anthropic account.

```bash
# Install
npm install -g @anthropic-ai/claude-code

# Authenticate (mở browser)
claude auth login

# Verify
claude --version
```

**Test thử trong project:**
```bash
mkdir test-claude && cd test-claude
git init
echo "# Test" > README.md
claude
# Trong REPL: "Tạo cho tôi 1 Python script in ra số Fibonacci đến n=10"
```

**Quan trọng**: Đọc `03-ai-agentic-playbook.md` trước khi dùng "for real". Có nhiều patterns/anti-patterns.

### 2. Cursor (hoặc Windsurf)

IDE-based AI, fork của VS Code, tích hợp AI sâu.

- Cursor: https://cursor.com/
- Windsurf: https://codeium.com/windsurf

Workflow đề xuất:
- **Cursor cho daily coding** (UI quen thuộc)
- **Claude Code cho agentic tasks** (refactor cross-file, automation)

### 3. GitHub Copilot

Đã có account GitHub → bật Copilot:
- Setting → Copilot → Enable
- Trong VS Code: cài extension `GitHub.copilot`

> ⚠️ **Lưu ý 2026**: Copilot tốt cho autocomplete inline, nhưng KHÔNG dùng cho agentic tasks. Đó là job của Claude Code/Cursor agent.

### 4. MCP (Model Context Protocol) servers

MCP = "USB-C cho AI" — cách AI kết nối với tools/services.

**Cài MCP Inspector để test:**
```bash
npx @modelcontextprotocol/inspector
```

**MCP servers sẽ dùng trong plan:**
- `@modelcontextprotocol/server-filesystem` — read/write files
- `@modelcontextprotocol/server-github` — interact với GitHub
- `@modelcontextprotocol/server-postgres` — query Postgres
- Custom MCP server (sẽ build ở Day 57)

---

## 🔧 Verify Setup — "Hello World" cho cả stack

Tạo file `setup-test.sh`:

```bash
#!/bin/bash
echo "=== Setup verification ==="

echo -n "Java: "; java --version | head -1
echo -n "Maven: "; mvn --version | head -1
echo -n "Node: "; node --version
echo -n "npm: "; npm --version
echo -n "pnpm: "; pnpm --version
echo -n "Angular CLI: "; ng version | grep "Angular CLI" | head -1
echo -n "Docker: "; docker --version
echo -n "Git: "; git --version
echo -n "GH CLI: "; gh --version | head -1
echo -n "Claude Code: "; claude --version

echo "=== Spring Boot quick test ==="
mkdir -p /tmp/springtest && cd /tmp/springtest
curl -sG https://start.spring.io/starter.zip \
  -d type=maven-project -d language=java -d bootVersion=4.0.5 \
  -d javaVersion=25 -d dependencies=web -o app.zip
unzip -q app.zip && cd demo
./mvnw spring-boot:run &
SPRING_PID=$!
sleep 30
curl -s localhost:8080 | head -5
kill $SPRING_PID

echo "=== Angular quick test ==="
cd /tmp && rm -rf angtest
ng new angtest --skip-git --skip-install --routing --style=scss --standalone
cd angtest && pnpm install
pnpm exec ng build && echo "✅ Angular build OK"
```

Chạy: `bash setup-test.sh`. Nếu pass hết → ready cho Day 1.

---

## 📦 Recommended folder structure cho machine

```
~/dev/
├── mentoring-fullstack-2026/   ← clone plan này
├── playground/                 ← code thử
│   ├── day01/
│   ├── day02/
│   └── ...
└── projects/
    ├── week1-mini/
    ├── week2-mini/
    └── capstone-taskflow/
```

> 💡 Đặt `~/dev/playground/` vào `.gitignore` toàn cục:
> ```bash
> git config --global core.excludesfile ~/.gitignore_global
> echo "playground/" >> ~/.gitignore_global
> ```

---

## 🐛 Troubleshooting common issues

### "java command not found" sau khi cài
- macOS: `source ~/.zshrc`
- Check: `echo $PATH` có chứa `$JAVA_HOME/bin` không?

### Maven build chậm
- Tăng heap: `export MAVEN_OPTS="-Xmx2g"`
- Dùng `mvnd` thay `mvn`
- Bật parallel: `mvn -T 1C clean install`

### `ng new` báo lỗi network
- Set npm registry: `npm config set registry https://registry.npmjs.org/`
- Hoặc dùng pnpm: `ng new --package-manager pnpm`

### Docker permission denied (Linux)
```bash
sudo usermod -aG docker $USER
# logout & login
```

### Claude Code auth không thành công
- Check firewall không chặn `api.anthropic.com`
- Thử: `claude auth status`
- Nếu vẫn lỗi: `claude auth login --no-browser`

### IntelliJ chạy chậm / lag
- Settings → Appearance → giảm "Theme density"
- Help → Change Memory Settings → 4096 MB
- Tắt plugins không dùng

---

## 📎 Cheat sheet — Daily commands

```bash
# Backend
mvn spring-boot:run                    # run app
mvn test                               # run tests
mvn clean install -DskipTests          # build, skip tests

# Frontend
ng serve                               # dev server
ng test --watch=false                  # run tests
ng build --configuration=production    # prod build

# Docker
docker compose up -d                   # start services
docker compose logs -f api             # tail logs
docker compose down                    # stop

# Git daily
git status                             # check
git add . && git commit -m "feat: ..." # commit
git push                               # push
gh pr create                           # create PR

# Claude Code
claude                                 # interactive REPL
claude -p "fix the bug in auth.ts"     # one-shot mode
claude --resume                        # continue last session
```

---

**Done!** Tiếp theo đọc `03-ai-agentic-playbook.md` — file quan trọng nhất trước Day 1.
