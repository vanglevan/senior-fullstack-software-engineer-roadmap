# Day 57: Build Custom MCP Server - Mở rộng AI bằng tool của riêng bạn

## 🎯 Mục tiêu

- Hiểu MCP (Model Context Protocol) architecture: client / server / transport
- Build custom MCP server với TypeScript SDK
- Expose tools, resources, prompts từ internal systems (DB, Jira, internal API)
- Connect MCP server với Claude Code, Cursor
- Security: scope, auth, rate limit, audit
- Khi nào nên build vs khi nào dùng existing servers

**Time budget**: 6 hours

---

## 📚 Lý thuyết (60 min)

### 1. MCP overview

**Problem**: AI tools (Claude, Cursor) không biết về internal data của bạn — Jira tickets, internal docs, custom DB schema, company runbooks.

**Solution**: MCP = standard protocol để LLM clients connect tới data sources/tools.

```
┌──────────────┐         MCP          ┌──────────────┐
│ Claude Code  │ ◄──────────────────► │ MCP Server   │
│ (client)     │   stdio / HTTP/SSE   │ (yours)      │
└──────────────┘                      └──────────────┘
                                              │
                                              ├─► Database
                                              ├─► Internal API
                                              └─► File system
```

**3 primitives MCP server expose**:
1. **Tools** — actions LLM có thể invoke (vd `search_jira`, `query_db`)
2. **Resources** — static/dynamic data LLM có thể read (vd `file://internal-docs/api.md`)
3. **Prompts** — pre-built prompt templates (vd `/triage-bug` slash command)

### 2. Khi nào build custom MCP?

**Build**:
- Internal system không có public API hỗ trợ MCP
- Cần custom logic (vd query DB với business rules)
- Privacy: data không thể qua 3rd party

**Dùng existing**:
- Public service có server official (GitHub, Slack, Notion, Linear)
- Common tools (filesystem, fetch, postgres)
- → check https://github.com/modelcontextprotocol/servers trước

### 3. Architecture choices

**Transport**:
- **stdio** (default) — server chạy local, IPC qua stdin/stdout. Fastest, no network.
- **HTTP/SSE** — server remote, multi-user. Cần auth, TLS.

**Language SDK** (official):
- TypeScript: `@modelcontextprotocol/sdk` (most mature)
- Python: `mcp` package
- Java/Kotlin: community
- Go: community

→ Trong session này dùng TypeScript.

### 4. Security model

⚠️ MCP server có quyền truy cập data → AI có quyền invoke → user implicitly trust toàn pipeline.

**Threats**:
- **Prompt injection**: malicious data trong DB → LLM execute action không intended
- **Privilege escalation**: tool delete/update không có scope check
- **Data exfiltration**: tool return raw secrets, LLM relay ra external
- **Audit gap**: không biết AI đã invoke gì

**Mitigations**:
- Scope tools narrow: `read_only_query` thay vì `execute_sql`
- Whitelist tables/operations
- Rate limit per session
- Audit log mọi invocation (user, tool, args, timestamp)
- Don't return secrets (filter API keys, passwords trước khi response)
- For destructive actions: require explicit confirmation token

---

## 🧪 Code-along: Build Jira-lite MCP server (180 min)

### Setup project

```bash
mkdir mcp-jira-lite && cd mcp-jira-lite
pnpm init
pnpm add @modelcontextprotocol/sdk zod
pnpm add -D typescript @types/node tsx
```

`tsconfig.json`:
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ES2022",
    "moduleResolution": "bundler",
    "outDir": "./dist",
    "strict": true,
    "esModuleInterop": true
  }
}
```

`package.json` scripts:
```json
{
  "scripts": {
    "build": "tsc",
    "dev": "tsx src/server.ts",
    "start": "node dist/server.js"
  }
}
```

### Step 1: Minimal server skeleton

`src/server.ts`:
```typescript
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import {
  CallToolRequestSchema,
  ListToolsRequestSchema,
  ListResourcesRequestSchema,
  ReadResourceRequestSchema,
} from "@modelcontextprotocol/sdk/types.js";

const server = new Server(
  { name: "jira-lite", version: "0.1.0" },
  { capabilities: { tools: {}, resources: {}, prompts: {} } }
);

// In-memory "tickets" store (production: replace with real DB)
const tickets = new Map<string, Ticket>();

interface Ticket {
  id: string;
  title: string;
  description: string;
  status: "open" | "in-progress" | "done";
  assignee: string;
  createdAt: string;
}

// ─── TOOLS ───
server.setRequestHandler(ListToolsRequestSchema, async () => ({
  tools: [
    {
      name: "search_tickets",
      description: "Search tickets by status, assignee, or text in title/description",
      inputSchema: {
        type: "object",
        properties: {
          status: { type: "string", enum: ["open", "in-progress", "done"] },
          assignee: { type: "string" },
          query: { type: "string", description: "Free-text search" },
        },
      },
    },
    {
      name: "create_ticket",
      description: "Create a new ticket. Returns ticket ID.",
      inputSchema: {
        type: "object",
        properties: {
          title: { type: "string", maxLength: 200 },
          description: { type: "string", maxLength: 5000 },
          assignee: { type: "string" },
        },
        required: ["title", "description"],
      },
    },
    {
      name: "update_ticket_status",
      description: "Update ticket status. Requires confirmation_token for 'done' transitions.",
      inputSchema: {
        type: "object",
        properties: {
          id: { type: "string" },
          status: { type: "string", enum: ["open", "in-progress", "done"] },
          confirmation_token: { type: "string", description: "Required when status=done" },
        },
        required: ["id", "status"],
      },
    },
  ],
}));

server.setRequestHandler(CallToolRequestSchema, async (req) => {
  const { name, arguments: args } = req.params;
  switch (name) {
    case "search_tickets":
      return handleSearch(args);
    case "create_ticket":
      return handleCreate(args);
    case "update_ticket_status":
      return handleUpdateStatus(args);
    default:
      throw new Error(`Unknown tool: ${name}`);
  }
});

function handleSearch(args: any) {
  const results = Array.from(tickets.values()).filter((t) => {
    if (args.status && t.status !== args.status) return false;
    if (args.assignee && t.assignee !== args.assignee) return false;
    if (
      args.query &&
      !t.title.toLowerCase().includes(args.query.toLowerCase()) &&
      !t.description.toLowerCase().includes(args.query.toLowerCase())
    )
      return false;
    return true;
  });
  return {
    content: [{ type: "text", text: JSON.stringify(results, null, 2) }],
  };
}

function handleCreate(args: any) {
  const id = `TK-${Date.now()}`;
  const ticket: Ticket = {
    id,
    title: args.title,
    description: args.description,
    status: "open",
    assignee: args.assignee ?? "unassigned",
    createdAt: new Date().toISOString(),
  };
  tickets.set(id, ticket);
  auditLog("create_ticket", { id, title: ticket.title });
  return {
    content: [{ type: "text", text: `Created ticket ${id}` }],
  };
}

function handleUpdateStatus(args: any) {
  const ticket = tickets.get(args.id);
  if (!ticket) throw new Error(`Ticket ${args.id} not found`);
  if (args.status === "done" && args.confirmation_token !== "USER_CONFIRMED") {
    return {
      content: [
        {
          type: "text",
          text: `To mark ticket as 'done', re-invoke with confirmation_token="USER_CONFIRMED". The user must explicitly approve this action.`,
        },
      ],
      isError: true,
    };
  }
  ticket.status = args.status;
  auditLog("update_ticket_status", { id: ticket.id, newStatus: args.status });
  return {
    content: [{ type: "text", text: `Updated ticket ${ticket.id} → ${args.status}` }],
  };
}

// ─── RESOURCES ───
server.setRequestHandler(ListResourcesRequestSchema, async () => ({
  resources: [
    {
      uri: "jira-lite://tickets/all",
      name: "All tickets (JSON)",
      mimeType: "application/json",
    },
    {
      uri: "jira-lite://stats",
      name: "Ticket statistics",
      mimeType: "text/markdown",
    },
  ],
}));

server.setRequestHandler(ReadResourceRequestSchema, async (req) => {
  const uri = req.params.uri;
  if (uri === "jira-lite://tickets/all") {
    return {
      contents: [
        {
          uri,
          mimeType: "application/json",
          text: JSON.stringify(Array.from(tickets.values()), null, 2),
        },
      ],
    };
  }
  if (uri === "jira-lite://stats") {
    const all = Array.from(tickets.values());
    const md = `# Ticket Stats
- Total: ${all.length}
- Open: ${all.filter((t) => t.status === "open").length}
- In progress: ${all.filter((t) => t.status === "in-progress").length}
- Done: ${all.filter((t) => t.status === "done").length}
`;
    return { contents: [{ uri, mimeType: "text/markdown", text: md }] };
  }
  throw new Error(`Resource not found: ${uri}`);
});

// ─── AUDIT ───
function auditLog(action: string, details: Record<string, unknown>) {
  console.error(
    JSON.stringify({
      ts: new Date().toISOString(),
      action,
      details,
    })
  );
}

// ─── START ───
const transport = new StdioServerTransport();
await server.connect(transport);
console.error("MCP server jira-lite started");
```

### Step 2: Connect tới Claude Code

`~/.config/claude-code/mcp_servers.json` (path depends on OS):
```json
{
  "mcpServers": {
    "jira-lite": {
      "command": "node",
      "args": ["/absolute/path/to/mcp-jira-lite/dist/server.js"]
    }
  }
}
```

```bash
pnpm build
# Restart Claude Code, run /mcp list
```

→ Should see `jira-lite` server với 3 tools, 2 resources.

### Step 3: Test với Claude

```
Bảo Claude: "Search tickets assigned to alice"
→ Claude invoke search_tickets({assignee: "alice"})
→ Server return matched tickets
→ Claude format response cho user

Bảo Claude: "Create ticket for OAuth bug"
→ Claude invoke create_ticket
→ Trả ID

Bảo Claude: "Mark TK-xxx as done"
→ First call fails (no confirmation)
→ Claude hỏi user confirm
→ User confirm
→ Second call với token
→ Success
```

### Step 4: Add prompt template

```typescript
import { ListPromptsRequestSchema, GetPromptRequestSchema } from "@modelcontextprotocol/sdk/types.js";

server.setRequestHandler(ListPromptsRequestSchema, async () => ({
  prompts: [
    {
      name: "triage_bug",
      description: "Triage a new bug report into a structured ticket",
      arguments: [
        { name: "report", description: "Raw bug report from user", required: true },
      ],
    },
  ],
}));

server.setRequestHandler(GetPromptRequestSchema, async (req) => {
  if (req.params.name === "triage_bug") {
    const report = req.params.arguments?.report ?? "";
    return {
      messages: [
        {
          role: "user",
          content: {
            type: "text",
            text: `You are a triage engineer. Analyze this bug report:

"""
${report}
"""

Output:
1. Severity: P0/P1/P2/P3
2. Suggested title (concise)
3. Reproduction steps (if possible)
4. Suggested assignee team (frontend/backend/infra)
5. Then call create_ticket tool with structured fields.`,
          },
        },
      ],
    };
  }
  throw new Error("Unknown prompt");
});
```

### Step 5: Real DB integration (PostgreSQL)

Replace in-memory với real DB:
```typescript
import { Pool } from "pg";

const pool = new Pool({
  host: process.env.DB_HOST,
  port: parseInt(process.env.DB_PORT ?? "5432"),
  database: process.env.DB_NAME,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
});

async function handleSearch(args: any) {
  const result = await pool.query(
    `SELECT * FROM tickets
     WHERE ($1::text IS NULL OR status = $1)
       AND ($2::text IS NULL OR assignee = $2)
       AND ($3::text IS NULL OR title ILIKE '%' || $3 || '%' OR description ILIKE '%' || $3 || '%')
     LIMIT 100`,
    [args.status ?? null, args.assignee ?? null, args.query ?? null]
  );
  return {
    content: [{ type: "text", text: JSON.stringify(result.rows, null, 2) }],
  };
}
```

⚠️ **Security**:
- Use parameterized queries (no SQL injection)
- LIMIT trên mọi query (LLM có thể accidentally request all)
- Don't expose tools that allow arbitrary SQL
- Read-only DB user cho search tools

---

## 🟢 Bài tập cơ bản (45 min)

### Exercise 1: Hello world MCP

Tạo MCP server mới với 1 tool `echo(message)` returns the message reversed. Connect tới Claude Code, test.

### Exercise 2: Add tool to existing server

Thêm tool `delete_ticket(id, confirmation_token)` vào server jira-lite. Refuse without token. Audit log mỗi delete.

### Exercise 3: Resource list

Add resource `jira-lite://tickets/by-assignee/{name}` (dynamic). Returns tickets của assignee.

---

## 🟡 Bài tập trung bình (60 min)

### Exercise 4: Internal docs MCP

Build server `internal-docs`:
- Tool `search_docs(query)` — search markdown files in `/docs` folder (use ripgrep)
- Resource `internal-docs://file/{path}` — read 1 file
- Tool `list_recent_changes()` — git log last 7 days trên `/docs`

Mục đích: LLM có thể answer "How do I deploy to staging?" bằng cách search internal docs.

### Exercise 5: Slack-lite MCP (mock)

Build mock Slack server:
- `send_message(channel, text)` — log to console (don't actually send)
- `list_channels()` — returns hardcoded list
- Require `confirmation_token` cho send_message tới channel "general"

---

## 🔴 Bài tập nâng cao (75 min)

### Exercise 6: HTTP/SSE transport + auth

Convert jira-lite từ stdio → HTTP/SSE:
- Listen on port 3001
- Bearer token auth (read from `Authorization` header)
- Per-token rate limit (100 req/min)
- Audit log per token
- TLS via reverse proxy (nginx)

Test với curl:
```bash
curl -H "Authorization: Bearer xxx" -H "Accept: text/event-stream" http://localhost:3001/sse
```

Connect Claude tới HTTP MCP server (config khác).

---

## 🤖 AI Pair Programming Task (mandatory)

**Build MCP server cho 1 internal tool tại workplace** (hoặc personal project):

1. Identify 1 internal system bạn dùng hằng ngày (Jira / Linear / internal API / DB)
2. List 3-5 tools sẽ expose (search, create, update, etc.)
3. Bảo Claude:
   > "Generate MCP server skeleton TypeScript cho [tên]. Tools: [list]. Use [transport]. Include audit log, rate limit, security best practices. Reference @modelcontextprotocol/sdk."
4. Implement, test với Claude Code
5. Document setup instructions cho teammates

---

## ✅ Self-check

- [ ] Build được MCP server stdio tools + resources + prompts
- [ ] Connect server với Claude Code, invoke tool successfully
- [ ] Implemented confirmation token pattern cho destructive actions
- [ ] Audit log every tool invocation
- [ ] Hiểu prompt injection threat trong MCP context
- [ ] Có thể debug khi server fail (stderr log, JSON-RPC errors)

## 📎 References

- [Model Context Protocol Spec](https://spec.modelcontextprotocol.io/)
- [MCP SDK TypeScript](https://github.com/modelcontextprotocol/typescript-sdk)
- [Existing servers](https://github.com/modelcontextprotocol/servers)
- [Anthropic — Building MCP Servers](https://docs.claude.com/en/docs/claude-code/mcp)
- [MCP Security Considerations](https://modelcontextprotocol.io/docs/concepts/security)

## 📝 Daily journal

> Internal tool nào bạn tốn nhiều thời gian thao tác manual? MCP server có giảm time không? Risk gì khi expose tool này cho LLM? Tool nào bạn KHÔNG bao giờ expose (vd production DB write)?
