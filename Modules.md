# Modules

## Core (`agent/core/`)

### AgentOrchestrator (`agent.py`)
Main lifecycle manager. Initializes all modules, registers message handlers, manages startup/shutdown.

- Registers 6 message handlers (brain, memory, tasks, llm_router, logs, watchdog)
- Registers 5 modules with watchdog
- Registers 3 job types (memory_decay, health_check, process_next_task)
- Background loops: heartbeat (15s), maintenance (1h)
- PID lockfile prevents duplicate instances

### MessageRouter (`router.py`)
Async priority message queue with SQLite persistence.

- Priority ordering: CRITICAL(0) > HIGH(1) > NORMAL(2) > LOW(3) > IDLE(4)
- Dead Letter Queue for undeliverable messages
- Retry with exponential backoff (base * 2^attempt)
- TTL expiry on messages
- Crash recovery: undelivered messages replayed from SQLite on restart

### Message Protocol (`messages.py`)
Pydantic-based message schema. All inter-module communication uses typed messages.

- Immutable after creation (frozen=True)
- Correlation IDs for request-response chains
- 15+ message types (DECISION_REQUEST, MEMORY_STORE, TASK_CREATE, etc.)
- 8 module IDs (BRAIN, MEMORY, TASKS, etc.)

### AgentLoop (`agent_loop.py`)
Background work queue. Processes tasks one at a time via Claude CLI.

- Queue-based: `deque[WorkItem]` with max size (50)
- Circuit breaker: 3 consecutive errors -> 30s pause
- Programming task detection (regex-based) for `--dangerously-skip-permissions`
- Input sanitization: control chars stripped, max 2000 chars
- Model selection per task type (Haiku/Sonnet/Opus)

### LLM Router (`llm_router.py`)
Template-based LLM communication. Anti-hallucination.

- All prompts are templates (no free text)
- All responses validated against JSON schema
- Retry with error feedback on invalid response (max 3)
- Respects `request.model` parameter (default: Sonnet)

### LLM Provider (`llm_provider.py`)
Provider-agnostic LLM interface. Three backends:

| Backend | Class | Use case |
|---------|-------|----------|
| CLI | `ClaudeCliProvider` | Claude Code subprocess (Max subscription, $0) |
| Anthropic API | `AnthropicProvider` | Direct SDK, tool_use support |
| OpenAI API | `OpenAiProvider` | GPT, Ollama, vLLM, any OpenAI-compatible endpoint |

Config via env: `LLM_BACKEND=cli|api`, `LLM_PROVIDER=anthropic|openai|local`.

### Model Router (`models.py`)
Task classification and provider-agnostic model selection.

| Task Type | Tier | Anthropic | OpenAI | Timeout |
|-----------|------|-----------|--------|---------|
| simple, greeting, factual | FAST | Haiku | GPT-4o-mini | 60s |
| chat, analysis, work_queue | BALANCED | Sonnet | GPT-4o | 180s |
| programming | POWERFUL | Opus | o3 | 300s |

### Watchdog (`watchdog.py`)
Health monitoring for all modules. Heartbeat-based, with psutil system metrics.

### Job Runner (`job_runner.py`)
Async job execution with concurrency limits, retry, circuit breaker, dead letter queue.

### Sandbox (`sandbox.py`)
Docker-based code execution. Security flags: `--read-only`, `--network=none`, `--no-new-privileges`, `--pids-limit=50`, `--memory=256m`.

Image whitelist: `python:3.12-slim`, `node:20-slim`, `alpine:latest`, `ruby:3.2-slim`.

### Web Access (`web.py`)
HTTP client for fetching URLs, scraping text, DuckDuckGo search. Rate limited (10/min), 15s timeout.

### Maintenance (`maintenance.py`)
Server maintenance: kill stale processes, clean cache, check disk/RAM/network.

---

## Brain (`agent/brain/`)

### Decision Engine (`decision_engine.py`)
Policy-based routing: should a task use algorithm, LLM, or hybrid approach?

### Internal Dispatcher (`dispatcher.py`)
Handles deterministic queries without LLM: status, health, tasks, skills, budget, identity. Pattern matching + semantic router fallback.

### Semantic Router (`semantic_router.py`)
Embedding-based intent classification using `paraphrase-multilingual-MiniLM-L12-v2`. Classifies user messages into intents (status, health, tasks, etc.) with confidence scores.

### Tool Router (`tool_router.py`)
Pre-fetches contextual data before LLM call: weather, crypto prices, datetime, system health.

### Skills (`skills.py`)
Skill registry loaded from `skills.json`. Tracks confidence, test results, mastery level.

### Knowledge (`knowledge.py`)
Knowledge base from `.md` files. Categories: people, projects, skills, systems, learned.

### Learning (`learning.py`)
Outcome tracking for skills. Records success/failure, adjusts confidence, augments prompts with past errors.

### Programmer (`programmer.py`)
Code review and generation. Static analysis: import checks, function length, complexity, security patterns.

---

## Memory (`agent/memory/`)

### MemoryStore (`store.py`)
4-type memory with SQLite backend:

| Type | Purpose | Decay Rate |
|------|---------|-----------|
| WORKING | Current context | Fast |
| EPISODIC | What happened | Medium |
| SEMANTIC | Facts, knowledge | Slow |
| PROCEDURAL | How to do things | Slowest |

Relevance scoring: tag overlap (Jaccard) + recency boost + access frequency + decay factor.

### Persistent Conversation (`persistent_conversation.py`)
CLI-per-call context preservation. Stores user+assistant pairs in SQLite. Builds context block (~2000-3000 tokens) with core facts + rolling summary + recent messages + relevant past exchanges.

### Consolidation (`consolidation.py`)
Episodic -> semantic/procedural transformation. Pattern detection: user preferences, skill results, system facts, error patterns, workflows. Deduplication.

### RAG Index (`rag.py`)
Retrieval-augmented generation over knowledge base. Embedding-based search, direct vs augment responses.

### Semantic Cache (`semantic_cache.py`)
Cache responses by semantic similarity. Threshold 0.90, TTL 1 hour.

---

## Social (`agent/social/`)

### Telegram Bot (`telegram_bot.py`)
Raw Telegram Bot API polling. User whitelist, owner identification, message chunking (4096 char limit).

### Telegram Handler (`telegram_handler.py`)
Routes messages through agent brain. 16 slash commands. Safe mode for non-owners in groups. Typing indicator while Claude thinks.

### Agent API (`agent_api.py`)
HTTP API for agent-to-agent communication. Port 8420.
- `POST /api/message` — send message (auth required)
- `GET /api/status` — agent status (public)
- `GET /api/health` — health check (public)
- `POST /api/intel` — intelligence data exchange (auth required)

---

## Finance (`agent/finance/`)

### Finance Tracker (`tracker.py`)
Propose -> approve -> complete lifecycle. Human-in-the-loop for all expenses. Budget limits (daily/monthly). Income recorded immediately. Audit trail.

---

## Review (`agent/review/`)

Bounded context for code review jobs.

- **ReviewService** (`service.py`) — Orchestrates repo audit, PR review, release review
- **Analyzers** (`analyzers.py`) — Repo structure, security patterns, diff analysis
- **Verifier** (`verifier.py`) — False-positive reduction pass
- **Redaction** (`redaction.py`) — Client-safe output (paths, hostnames, secrets redacted dynamically)
- **Quality** (`quality.py`) — Golden case evaluation with trend tracking
- **Storage** (`storage.py`) — SQLite persistence for jobs and artifacts

---

## Build (`agent/build/`)

Bounded context for implementation jobs.

- **BuildService** (`service.py`) — Workspace-bound execution with 10 mutation types
- **Capabilities** (`capabilities.py`) — Capability catalog (impl, integration, devops, testing)
- **Verification** (`verification.py`) — Test/lint/typecheck suite runner
- **AcceptanceCriteria** (`models.py`) — Structured acceptance with auto/verify/review evaluators
- **Storage** (`storage.py`) — SQLite persistence with WAL mode

---

## Control Plane (`agent/control/`)

Shared infrastructure for job lifecycle, policies, delivery, and reporting.

- **Policy** (`policy.py`) — 9+ deterministic policy types, unified `evaluate_runtime_action()` boundary
- **Intake** (`intake.py`) — Unified operator intake: qualify, plan, route to build/review
- **Gateway** (`gateway.py`) — External HTTP calls with approval, retry, rate limiting, provider routing
- **State** (`state.py`) — Persisted plans, traces, deliveries, product jobs, cost ledger, cost accuracy
- **Reporting** (`reporting.py`) — Operator report with 30+ metrics, inbox, budget posture
- **Evidence Export** (`evidence_export.py`) — Traceability matrix, client-safe export

---

## Other Modules

- **Tasks** (`agent/tasks/manager.py`) — CRUD + priority queue + lifecycle (QUEUED -> RUNNING -> COMPLETED)
- **Projects** (`agent/projects/manager.py`) — Project scoping and tracking
- **Work** (`agent/work/workspace.py`) — Isolated workspace directories with hash-chained audit trail
- **Vault** (`agent/vault/secrets.py`) — Fernet AES-128 encryption, PBKDF2 key derivation (480K iterations)
- **Logs** (`agent/logs/logger.py`) — Structured JSON logging, secret redaction, 10MB rotation
- **Approval** (`agent/core/approval.py`) — Multi-step approval queue with SQLite persistence
