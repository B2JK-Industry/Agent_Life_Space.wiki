# Architecture

## System Overview

```
+----------------------------------------------+
|            AgentOrchestrator                 |
|                                              |
|  +----------+  +-----------------------+    |
|  | Watchdog  |  |   Decision Engine     |    |
|  +-----+----+  +-----------+-----------+    |
|        |                    |                |
|  +-----+--------------------+------------+  |
|  |           Message Router              |  |
|  |   (async priority queue + SQLite)     |  |
|  +--+---+---+---+---+---+---+---+---+--+  |
|     |   |   |   |   |   |   |   |   |     |
|   Brain Mem Task Work Proj Soc Fin Log     |
|                                              |
|  +----------+  +---------------------+      |
|  |LLM Router|  |    Job Runner       |      |
|  +----------+  +---------------------+      |
+----------------------------------------------+
```

## Module Map

| Module | Path | Purpose | LOC |
|--------|------|---------|-----|
| **Core** | `agent/core/` | Orchestration, routing, messages, sandbox | 4,266 |
| **Brain** | `agent/brain/` | Decision engine, dispatcher, semantic router, skills | 2,827 |
| **Social** | `agent/social/` | Telegram bot, handler, Agent API | 1,841 |
| **Memory** | `agent/memory/` | 4-type store, persistent conversation, RAG, cache | 1,290 |
| **Finance** | `agent/finance/` | Budget tracking, proposals, approval | 456 |
| **Tasks** | `agent/tasks/` | Task lifecycle (CRUD, priority queue) | 364 |
| **Projects** | `agent/projects/` | Project scoping | 305 |
| **Work** | `agent/work/` | Workspace isolation | 230 |
| **Logs** | `agent/logs/` | Structured logging, secret redaction | 210 |
| **Vault** | `agent/vault/` | Encrypted secrets (Fernet AES-128) | 203 |

## Data Flow

### Telegram Message Flow

```
1. TelegramBot.poll_updates()
   -> raw polling, not webhooks

2. TelegramHandler.handle()
   -> input sanitization (prompt injection guard)
   -> owner identification
   -> safe mode for non-owners in groups

3. Routing cascade (7 layers, cheapest first):
   Layer 0: Empty/blocked -> instant reject
   Layer 1: /command -> direct handler (0 tokens)
   Layer 2: InternalDispatcher -> pattern match (0 tokens)
   Layer 3: SemanticRouter -> embedding classification (0 tokens)
   Layer 4: SemanticCache -> cached response (0 tokens)
   Layer 5: RAG -> knowledge base lookup (0 tokens)
   Layer 6: Task classifier -> Haiku/Sonnet/Opus
   Layer 7: Claude CLI call (tokens used here)

4. Response
   -> store in memory (episodic)
   -> persist conversation (SQLite)
   -> cache response (semantic cache)
   -> learning feedback
   -> send to Telegram
```

### Message Router Flow

```
Module A creates Message
    |
Router.send() -> validate, check TTL, persist to SQLite
    |
Priority queue (CRITICAL > HIGH > NORMAL > LOW > IDLE)
    |
Router._deliver() -> handler(message) with timeout
    |
    +-> Success: remove from SQLite, track metrics
    +-> Timeout/Error: retry with exponential backoff
    +-> Max retries: dead letter queue
```

## Key Design Principles

1. **Anti-stochastika** — LLM only where it adds value. Algorithms for routing, scoring, scheduling.
2. **Fail-fast** — No silent degradation. Missing keys, corrupt data, stale processes = immediate error.
3. **Human-in-the-loop** — All financial actions require approval. Agent proposes, Daniel decides.
4. **Defense in depth** — Input sanitization + safe mode + sandbox + vault + rate limiting.
5. **Persistent state** — Memory, conversations, messages survive crashes (SQLite everywhere).

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Language | Python 3.11+ |
| LLM | Provider-agnostic (Claude CLI, Anthropic API, OpenAI, Ollama) |
| Database | SQLite (aiosqlite) |
| Serialization | orjson (fast JSON) |
| Validation | Pydantic v2 + jsonschema |
| Logging | structlog (structured) |
| Encryption | cryptography (Fernet/PBKDF2) |
| Sandbox | Docker (read-only, no-network, resource limits) |
| Embeddings | sentence-transformers (paraphrase-multilingual-MiniLM-L12-v2) |
| HTTP | aiohttp (server + client) |
| Scheduling | APScheduler |
| Monitoring | psutil |
