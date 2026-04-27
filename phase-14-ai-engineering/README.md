# Phase 14 — AI Engineering for Products (Days 161–175)

> **Senior path** | 15 days | Prerequisite: Phase 13
>
> **Note**: Phase 6 covered AI as **dev tool**. Phase 14 covers AI as **product feature** — different discipline.

---

## 🎯 Outcome cuối phase

Mentee có thể:
- Build **production LLM features** với cost + latency + quality controls.
- Architect **RAG** systems (chunking, embedding, retrieval, reranking, generation).
- Design **agents** với tool use + memory + planning.
- Build **MCP servers** beyond basics.
- Set up **evals** (golden sets + LLM-as-judge).
- Apply **LLM observability** (traces, costs, quality drift).
- Lead **AI product** decisions (build/buy, model selection, safety).

---

## 📅 Day-by-day Outline

### Tuần 1: LLM Patterns + RAG (Days 161–167)

**Day 161 — LLM API Patterns for Production**
- Anthropic / OpenAI / Google API basics
- Prompt structure (system, few-shot, CoT)
- Streaming responses (SSE pattern)
- Token limits + chunking strategies
- Cost calculation (input + output tokens)
- Caching (prompt cache, response cache)
- Cancellation patterns
- Retry + backoff strategies
- 🧪 EX: Build production-ready LLM client with all patterns

**Day 162 — RAG Architecture**
- Why RAG (vs fine-tuning, vs prompting alone)
- Document chunking strategies (fixed, semantic, hierarchical)
- Embedding models (OpenAI, Voyage, Cohere, BGE, jina)
- Vector store choice (pgvector, Qdrant, Pinecone)
- Retrieval strategies (top-k, hybrid)
- Reranking (Cohere reranker, Jina, cross-encoders)
- Context window management
- Citations + grounding
- 🧪 EX: Build RAG over TaskFlow knowledge base

**Day 163 — Hybrid Search (Vector + Keyword)**
- BM25 + vector search blending
- Reciprocal Rank Fusion (RRF)
- When pure vector fails (acronyms, exact matches)
- ColBERT v2 / late-interaction
- Query rewriting + expansion
- HyDE (Hypothetical Document Embeddings)
- 🧪 EX: Hybrid search in TaskFlow combining Postgres FTS + pgvector

**Day 164 — Building Agents**
- Agent vs chatbot vs workflow
- Tool use / function calling
- ReAct pattern (Reason + Act)
- Multi-step planning
- Memory: short-term (context), long-term (vector)
- Self-correction patterns
- Loop control + termination
- Frameworks: LangChain, LlamaIndex, Spring AI, raw
- 🧪 EX: Build "task assistant" agent for TaskFlow

**Day 165 — MCP (Model Context Protocol) Server Building**
- MCP architecture (server + client + transport)
- Tool definitions (schema-first)
- Resource exposure
- Prompts as templates
- Streaming + cancellation
- Auth + rate limiting
- Production deployment patterns
- 🧪 EX: Build MCP server for TaskFlow (tools: createTask, listTasks, search)

**Day 166 — Evaluations (Golden Sets + LLM-as-Judge)**
- Why evals (you can't improve what you can't measure)
- Golden set creation (curated examples)
- LLM-as-Judge: setup, biases, calibration
- Pairwise comparison vs absolute scoring
- Eval-driven development workflow
- Tools: Promptfoo, OpenAI Evals, Braintrust, Ragas (RAG-specific)
- Regression suites
- 🧪 EX: Build eval suite for TaskFlow's AI feature

**Day 167 — LLM Observability**
- What to track: prompts, responses, latency, cost, model, version
- Tools: LangSmith, Helicone, Langfuse, Arize
- Trace hierarchies (chain-of-thought visible)
- Cost tracking + alerting
- Quality drift detection
- User feedback loops (thumbs up/down)
- A/B testing prompts
- 🧪 EX: Set up Langfuse tracing for TaskFlow AI features

### Tuần 2: Productionization + Capstone (Days 168–175)

**Day 168 — Cost Optimization**
- Model routing (cheap model for simple, expensive for complex)
- Prompt caching strategies
- Response caching with semantic similarity
- Streaming for perceived latency
- Truncation strategies (lose less important content)
- Batch processing for non-interactive
- Self-hosted models for high-volume tasks
- 🧪 EX: Reduce TaskFlow AI feature cost 50%+

**Day 169 — Streaming + Cancellation**
- SSE setup in Spring Boot 4
- Backend → frontend streaming patterns
- Token-by-token vs sentence-by-sentence
- Cancel propagation (user closes tab)
- Backpressure handling
- 🧪 EX: Build streaming chat UI for TaskFlow

**Day 170 — Multi-Modal**
- Image inputs (vision models)
- Audio (Whisper for STT, TTS)
- PDF + document parsing (Anthropic, pdf2image + vision)
- Spatial reasoning limitations
- Cost considerations
- 🧪 EX: Add "screenshot to task" (paste image → extract task list)

**Day 171 — Fine-tuning vs RAG vs Prompting**
- Decision tree (most cases: prompt > RAG > fine-tune)
- When fine-tuning helps (style, format, narrow domain)
- LoRA / QLoRA basics
- Data preparation
- Cost/benefit analysis
- 🧪 EX: Decision doc — which approach for 3 hypothetical features

**Day 172 — Safety + Guardrails**
- Prompt injection (real attacks!)
- Jailbreak attempts
- Content moderation (input + output)
- PII detection + redaction
- Hallucination detection
- Refusal patterns
- Tools: NeMo Guardrails, Llama Guard, OpenAI Moderation
- 🧪 EX: Build guardrail layer for TaskFlow AI

**Day 173 — Spring AI Deep Dive**
- Spring AI architecture (2026 mature)
- ChatClient API
- VectorStore abstraction
- RAG with Spring AI (Advisors)
- Agent orchestration
- Observability (Micrometer integration)
- Multiple providers
- 🧪 EX: Refactor TaskFlow AI features using Spring AI

**Day 174 — Local LLM Serving**
- Why self-host (cost, privacy, latency, customization)
- Ollama for dev
- vLLM for production (throughput optimized)
- TGI (Text Generation Inference)
- Quantization (GGUF, AWQ, GPTQ)
- Hardware sizing
- Hybrid: cheap local model + cloud fallback
- 🧪 EX: Run Llama / Qwen locally + integrate as TaskFlow option

**Day 175 — Capstone: AI Feature Shipped to TaskFlow**

Build production AI feature end-to-end:

**Choose one** (or design your own):
1. **Smart task assistant**: chat with AI to manage tasks ("create 5 tasks from this meeting notes", "what's overdue?")
2. **Auto-prioritization**: AI suggests priority based on task content + history
3. **Meeting → tasks**: paste meeting notes/transcript → auto-extract action items
4. **Smart search**: natural language ("tasks I assigned to John last week that are still pending")
5. **Daily summary**: every morning, AI summarizes workspace state for user

**Required**:
- ✅ Production LLM integration (Anthropic Claude or similar)
- ✅ RAG over TaskFlow data (pgvector)
- ✅ Streaming responses
- ✅ Tool use (LLM calls TaskFlow API)
- ✅ Cost tracking (per user, per request)
- ✅ Eval suite (20+ golden examples)
- ✅ Observability (LangSmith / Langfuse traces)
- ✅ Guardrails (input + output moderation)
- ✅ Latency: p95 first token < 1s
- ✅ Fallback to non-AI experience if model fails
- ✅ Privacy: sensitive data redaction
- ✅ A/B testing setup ready
- ✅ Architecture doc (8 pages)
- ✅ Demo video (5 min)

---

## 🛠️ Tools & Resources

📘 **Books / Guides**:
- [Anthropic's "Build Effective Agents"](https://www.anthropic.com/news/building-effective-agents)
- *AI Engineering* — Chip Huyen
- *Building LLM Powered Applications* — Valentina Alto
- [OpenAI Cookbook](https://cookbook.openai.com/)
- [Anthropic Cookbook](https://github.com/anthropics/anthropic-cookbook)

🛠️ **Tools**:
- Anthropic SDK, OpenAI SDK
- LangChain / LlamaIndex
- Spring AI
- LangSmith / Langfuse
- Promptfoo, Ragas
- Ollama, vLLM
- Vector DBs (pgvector, Qdrant)

🌐 **Sites**:
- [arxiv.org/list/cs.CL](https://arxiv.org/list/cs.CL/recent) — papers
- [thursday.ai](https://thursdai.news/) — newsletter
- Anthropic / OpenAI engineering blogs

---

## 🎯 Phase 14 Self-Assessment

- [ ] Build production LLM feature with cost/latency controls
- [ ] Architect RAG with chunking + embedding + reranking
- [ ] Build agent with tool use + memory
- [ ] Write MCP server beyond toy examples
- [ ] Set up evals (golden + LLM-judge)
- [ ] Apply LLM observability stack
- [ ] Optimize cost 50%+ via routing/caching
- [ ] Implement guardrails for safety
- [ ] Lead AI product architecture decision

---

## ➡️ Next: Phase 15 — Engineering Leadership (Days 176–185)
