# Modules

Every Python module in `agent/`, what it does, and what NOT to put in it. The size column is the rough LOC budget — if a module starts to outgrow it, that's a signal to extract.

> **Where to add code.** Find the bounded context first (build, review, control plane, ...). The orchestrator wires everything; nothing reaches across boundaries with `getattr` or direct `_private` access. Architecture invariants (`tests/test_architecture_invariants.py`) enforce this.

---

## `agent/core/` — Orchestration & primitives

The core never depends on individual bounded contexts. It's the wiring + primitives layer that everything else builds on.

| File | Purpose |
|---|---|
| `agent.py` | `AgentOrchestrator` — lifecycle, dependency wiring, signal handling, setup doctor, release readiness, LLM probe |
| `brain.py` | `AgentBrain` — channel-agnostic 9-layer pipeline (see [Architecture](Architecture)) |
| `llm_provider.py` | `LLMProvider` ABC + `ClaudeCliProvider`, `AnthropicProvider`, `OpenAiProvider`, `DetachedLLMProvider`. Headless auto-approve, sandbox lockdown |
| `models.py` | Task classification + provider-agnostic model tier resolution (FAST/BALANCED/POWERFUL) |
| `tool_executor.py` | Calls registered tool handlers with `ToolPolicy` enforcement |
| `tool_policy.py` | Capability manifest + deterministic policy decision (deny-by-default) |
| `tool_loop.py` | `ToolUseLoop` — multi-turn function calling for the API backend |
| `tools.py` | Tool registry that maps `tool_name → handler` |
| `approval.py` | Pure approval domain logic (request/decision lifecycle) |
| `approval_storage.py` | SQLite persistence for the approval queue |
| `cron.py` | `AgentCron` — 12 background loops (heartbeat, maintenance, log retention, dead-man-switch, ...) |
| `agent_loop.py` | Background work queue with circuit breaker |
| `sandbox.py` | Docker subprocess wrapper (read-only, no-network, image whitelist) |
| `sandbox_executor.py` | High-level sandbox execution with workspace creation |
| `web.py` | HTTP fetch + DuckDuckGo search (rate limited, 15s timeout) |
| `maintenance.py` | Server maintenance: stale process kill, cache clean, disk/RAM checks |
| `status.py` | `AgentStatusModel` state machine (IDLE/THINKING/EXECUTING/...) |
| `explanation.py` | `ExplanationLog` — records routing/policy/learning/memory context per decision |
| `action.py` | `ActionEnvelope` — full request/policy/execute/result lifecycle record |
| `operator.py` | `OperatorControls` — runtime kill switches and per-tool overrides |
| `paths.py` | Project root resolution, no silent home fallback |
| `identity.py` | Agent identity + owner profile (post-onboarding capture) |
| `persona.py` | System prompt templates, identity-aware persona resolution |
| `response_quality.py` | `assess_quality()` for the post-routing escalation step |
| `tool_router.py` | Pre-LLM context fetcher (weather, datetime, system health) |

**Don't put here:** anything that knows about Telegram, the dashboard, or a specific LLM provider's wire format. Keep this layer transport-agnostic.

---

## `agent/build/` — Build pipeline

Everything to do with executing implementation jobs. See [Build pipeline](Build-Pipeline) for the full lifecycle.

| File | Purpose |
|---|---|
| `service.py` | `BuildService` — workspace setup, codegen call, mutation apply, verification, acceptance, delivery |
| `models.py` | `BuildJob`, `BuildOperation`, `BuildArtifact`, `AcceptanceCriteria`, `BuildImplementationMode`, ... |
| `codegen.py` | LLM call that turns a description into `BuildOperation[]` |
| `capabilities.py` | Capability catalog (impl, integration, devops, testing) |
| `verification.py` | Test/lint/typecheck plan discovery + runner |
| `storage.py` | `BuildStorage` — SQLite WAL persistence with whitelisted DDL identifiers |
| `docker_executor.py` | Container-based build execution (256MB, no network during tests) |

---

## `agent/review/` — Review pipeline

Review jobs: repo audit, PR review, release review. See [Review pipeline](Review-Pipeline).

| File | Purpose |
|---|---|
| `service.py` | `ReviewService` — orchestrates intake → analyze → verify → report → artifacts |
| `models.py` | `ReviewJob`, `ReviewIntake`, `ReviewFinding`, `ReviewReport`, `ExecutionTrace`, ... |
| `analyzers.py` | `RepoStructureAnalyzer`, `SecurityAnalyzer`, `DiffAnalyzer` |
| `verifier.py` | False-positive reduction (test files, mock markers, known-safe patterns) |
| `redaction.py` | Client-safe export (paths, hostnames, secrets redacted dynamically) |
| `quality.py` | Golden case evaluation with trend tracking against last release |
| `storage.py` | `ReviewStorage` — SQLite persistence with whitelisted DDL identifiers |

---

## `agent/control/` — Control plane

Cross-cutting concerns: policy, intake, gateway, state, reporting, evidence export, runtime LLM control, settlement, recurring workflows, multi-job pipelines.

| File | Purpose |
|---|---|
| `policy.py` | 9+ deterministic policy types, unified `evaluate_runtime_action()` boundary, `evaluate_release_readiness()` |
| `intake.py` | Operator intake routing (qualify → preview → submit) |
| `gateway.py` | External HTTP calls with approval, retry, rate limiting, provider routing |
| `state.py` | `ControlPlaneStateService` — plans, traces, deliveries, product jobs, cost ledger, settlement requests |
| `storage.py` | SQLite backend for control plane state |
| `reporting.py` | `OperatorReportService` — 30+ metrics, inbox, budget posture |
| `evidence_export.py` | Traceability matrix, internal vs client-safe export |
| `llm_runtime.py` | `LlmRuntimeControlService` — persistent operator override (enable/disable, backend, provider) |
| `recurring_workflows.py` | Schedule-based recurring jobs |
| `pipelines.py` | Multi-job pipelines with stage gating |
| `settlement.py` | 402/top-up settlement workflow |
| `models.py` | Control plane domain models (TraceRecord, CostEntry, ...) |
| `policy_payloads.py` | Structured machine-readable denial payloads |
| `job_queries.py`, `artifact_queries.py` | Read-side query helpers |
| `repo_acquisition.py` | Managed git clone for `git_url` intake |

---

## `agent/brain/` — Reasoning & learning

| File | Purpose |
|---|---|
| `dispatcher.py` | `InternalDispatcher` — pattern-matched deterministic responses (no LLM) |
| `semantic_router.py` | Embedding-based intent classification (sentence-transformers fallback) |
| `decision_engine.py` | Algorithm vs LLM vs hybrid routing |
| `programmer.py` | Static analysis + code review helpers (deprecated execution path) |
| `learning.py` | Outcome tracking, prompt augmentation, skill confidence updates |
| `skills.py` | Skill registry from `skills.json` |
| `knowledge.py` | Knowledge base from `.md` files (people, projects, systems, learned) |
| `tool_router.py` | Pre-fetch contextual data before LLM call |

---

## `agent/memory/` — Persistent memory + RAG

| File | Purpose |
|---|---|
| `store.py` | 4-type memory (`WORKING`, `EPISODIC`, `SEMANTIC`, `PROCEDURAL`) with provenance + decay + relevance scoring |
| `persistent_conversation.py` | Per-chat conversation context preserved across CLI calls |
| `consolidation.py` | Episodic → semantic/procedural transformation, deduplication |
| `rag.py` | RAG over `agent/brain/knowledge/` |
| `semantic_cache.py` | Cache responses by sentence-transformers similarity |
| `inspection.py` | `MemoryInspector` — overview, verified facts, stale report, conflict report |

---

## `agent/social/` — Channels (Telegram, HTTP API, dashboard)

| File | Purpose |
|---|---|
| `telegram_bot.py` | Raw Telegram Bot API (long-poll, send, webhook helpers, in-flight task tracking) |
| `telegram_handler.py` | Slash commands, conversation buffering, typing indicator, owner identification |
| `agent_api.py` | HTTP API on port 8420 — `/api/message`, `/api/review`, `/api/operator/*`, dashboard auth |
| `dashboard.py` | Operator dashboard HTML + XSS-escaped data templates |
| `channel.py` | `IncomingMessage`, `ChannelType` model |
| `channel_policy.py` | Trust levels per channel, response filtering |
| `request_identity.py` | Replay protection (HMAC + nonce cache with age-based eviction) |
| `terminal_repl.py` | Local terminal REPL for offline testing |

---

## `agent/finance/` — Money

| File | Purpose |
|---|---|
| `tracker.py` | `FinanceTracker` — propose/approve/complete/reject lifecycle, per-tx asyncio.Lock |
| `budget_policy.py` | Hard cap, soft cap, stop-loss, single-tx approval cap |
| `risk_templates.py` | Pre-defined risk levels for common expense categories |

---

## `agent/vault/` — Encrypted secrets

| File | Purpose |
|---|---|
| `secrets.py` | `SecretsManager` — single-file v2 format, atomic writes, fail-fast on wrong key, legacy v1 migration |

Full format spec: [Vault](Vault).

---

## `agent/logs/` — Structured logging + retention

| File | Purpose |
|---|---|
| `logger.py` | `setup_tiered_logging()`, `_TierRouter`, `redact_secrets()`, legacy `AgentLogger` |
| `retention.py` | `LogRetentionManager`, `resolve_tier(level, event)`, prefix tables |

Full spec: [Tiered logging](Logging).

---

## `agent/tasks/` — Task lifecycle

| File | Purpose |
|---|---|
| `manager.py` | CRUD + priority queue + state machine (QUEUED → RUNNING → COMPLETED) |

---

## `agent/projects/` — Project scoping

| File | Purpose |
|---|---|
| `manager.py` | Group tasks under named projects, track progress |

---

## `agent/work/` — Isolated workspaces

| File | Purpose |
|---|---|
| `workspace.py` | `WorkspaceManager` — per-job isolated dirs, hash-chained audit trail, recovery from SQLite |

---

## Cross-cutting conventions

- **No cyclic imports.** Lazy imports inside methods are tolerated when they break a cycle, but they must be documented.
- **No hardcoded paths.** Use `agent.core.paths.get_project_root()` (no silent home fallback).
- **No silent fallbacks.** If config is missing, raise with a clear message. The setup doctor exists for a reason.
- **Storage layers always use parameterized queries.** Dynamic DDL goes through a whitelist + identifier regex + escape pattern (see `agent/build/storage.py::_ensure_text_column`).
- **Every public method has type annotations.** mypy is strict on the whole tree.
- **Every new module has a test file.** Naming: `tests/test_<module>.py`.
- **No `Any` in public signatures unless documented.** Internal code can use `Any` for orjson round-trips with a `cast`.

---

## How to find things

| Looking for | Open |
|---|---|
| "Where does the agent decide what to call?" | `agent/core/brain.py::_process_inner` |
| "Where is the LLM provider chosen?" | `agent/core/llm_provider.py::get_provider` (consults `agent/control/llm_runtime.py`) |
| "Where do tools get called?" | `agent/core/tool_executor.py` (with `agent/core/tool_policy.py`) |
| "Where does a Telegram message become an `IncomingMessage`?" | `agent/social/telegram_handler.py::handle` |
| "Where does the dashboard render?" | `agent/social/dashboard.py` (HTML escaped via `esc()` helper) |
| "Where is the cron loop?" | `agent/core/cron.py::AgentCron` |
| "Where does the build pipeline live?" | `agent/build/service.py::BuildService.run_build` |
| "Where does the review pipeline live?" | `agent/review/service.py::ReviewService.run_review` |
| "Where is policy enforced?" | `agent/control/policy.py` |
| "Where are operator HTTP endpoints?" | `agent/social/agent_api.py` (look for `_handle_operator_*`) |
| "Where is the vault read/written?" | `agent/vault/secrets.py::SecretsManager` |
| "Where do logs go?" | `agent/logs/logger.py::setup_tiered_logging` |
