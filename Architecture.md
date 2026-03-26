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
|                                              |
|  +-------------------------------------------+
|  | Governance layer:                         |
|  |   ApprovalQueue, OperatorControls,        |
|  |   ToolPolicy, StatusModel, ExplanationLog |
|  +-------------------------------------------+
+----------------------------------------------+
```

## Module Map

| Module | Path | Purpose | LOC |
|--------|------|---------|-----|
| **Core** | `agent/core/` | Orchestration, routing, tool policy, approval, status, explanation, brain | ~7,900 |
| **Brain** | `agent/brain/` | Decision engine, dispatcher, semantic router, skills, learning | ~2,700 |
| **Social** | `agent/social/` | Telegram bot, handler, Agent API, channel policy | ~2,300 |
| **Memory** | `agent/memory/` | 4-type store + provenance, persistent conversation, RAG, cache | ~1,800 |
| **Finance** | `agent/finance/` | Budget tracking, proposals, approval, risk templates, budget policy | ~850 |
| **Tasks** | `agent/tasks/` | Task lifecycle (CRUD, priority queue) | ~360 |
| **Projects** | `agent/projects/` | Project scoping | ~305 |
| **Work** | `agent/work/` | SQLite-backed workspaces, audit trail, recovery | ~430 |
| **Logs** | `agent/logs/` | Structured logging, secret redaction | ~210 |
| **Vault** | `agent/vault/` | Encrypted secrets (Fernet AES-128) | ~200 |

## Data Flow

### 9-Layer Processing Pipeline (brain.py)

```
process() — wrapped in try/finally (status always resets to IDLE)
    |
    +-> _process_inner()
        |
        Layer 1: Multi-task detection → work queue (numbered lists, action prefixes)
            -> early return if multi-task
        |
        Layer 2: Internal dispatch (deterministic, no LLM)
            -> status, health, tasks, budget, identity
            -> early return if handled
        |
        Layer 3: Semantic cache lookup
            -> early return on cache hit
        |
        Layer 4: RAG retrieval (knowledge base)
            -> "direct": early return with KB answer
            -> "augment": inject context into prompt
        |
        Layer 5: Task classification + model selection
            -> classify_task() → get_model()
            -> learning-based model escalation (adapt_model)
            -> learning-augmented prompt (augment_prompt)
            -> channel enforcement: restricted channels block file access
        |
        Layer 6: LLM call
            -> API backend: ToolUseLoop (multi-turn with function calling)
            -> CLI backend: direct generate (with channel-enforced file access)
        |
        Layer 7: Post-routing quality escalation
            -> assess_quality() → re-run with stronger model if needed
            -> skipped for tool-loop responses (preserves tool context)
        |
        Layer 8: Learning feedback + skill auto-update
            -> process_outcome() (model, task, reply)
            -> _auto_update_skills() (pattern detection in reply)
        |
        Layer 9: Channel policy filter + explanation log
            -> classify_response() + can_send_response()
            -> ExplanationLog: routing, policy, learning, memory context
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

1. **Anti-stochastika** — LLM only where it adds value. Algorithms for routing, scoring, scheduling, policy.
2. **Fail-fast** — No silent degradation. Missing keys, corrupt data, stale processes = immediate error.
3. **Human-in-the-loop** — All financial actions require approval. Agent proposes, Daniel decides.
4. **Defense in depth** — Input sanitization + safe mode + sandbox + vault + rate limiting + channel policy.
5. **Persistent state** — Memory, conversations, messages, workspaces survive crashes (SQLite everywhere).
6. **Deny-by-default** — Unknown tools blocked. Restricted channels blocked. Approval required for high-risk ops.
7. **Explainability** — Every decision logged with routing signals, policy decisions, learning context, memory provenance.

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
| Type checking | mypy (strict, core modules) |
| Linting | ruff |
