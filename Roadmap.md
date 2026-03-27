# Roadmap

## Completed (v1.0.0 — v1.7.0)

- [x] Core architecture (orchestrator, router, watchdog, job runner)
- [x] 4-type memory system (working, episodic, semantic, procedural) + provenance model
- [x] Epistemic memory: observed/user_asserted/inferred/verified/stale + MemoryKind
- [x] Memory consolidation (episodic -> semantic/procedural) with conflict detection
- [x] Persistent conversation (SQLite + FTS5 full-text search)
- [x] Telegram bot with 17 commands
- [x] 9-layer processing pipeline (dispatch → cache → RAG → classify → LLM → escalation → learning → filter → explain)
- [x] Model routing (Haiku/Sonnet/Opus based on task type + learning escalation)
- [x] Docker sandbox (read-only, no-network, resource limits)
- [x] Encrypted vault (Fernet AES-128, PBKDF2 480K iterations)
- [x] Agent-to-Agent API (HTTP, port 8420, replay protection)
- [x] Learning system (skill tracking, model escalation, prompt augmentation, skill auto-update)
- [x] Security hardening (safe mode, input sanitization, PID lockfile)
- [x] Tool governance — capability manifest, deny-by-default policy, 4-step action pipeline
- [x] Channel policy — per-channel trust levels, file-access enforcement
- [x] Approval queue — propose → approve → execute, multi-step, TTL, categories
- [x] Operator controls — disable/enable tools, lockdown/unlock
- [x] Status model — 7 states, try/finally lifecycle (no stuck states)
- [x] Explanation log — full decision context (routing, policy, learning, memory)
- [x] Workspace persistence — SQLite, audit trail, owner_id recovery, TTL cleanup
- [x] Finance — budget policy (hard/soft caps), risk templates, stale proposal detection
- [x] CI quality gates — mypy, ruff, 1000+ test count, 60s performance budget, architecture invariants
- [x] 1,273+ automated tests across the current suite, $0.00 token cost
- [x] Documentation: SECURITY_MODEL.md, LEARNING_MODEL.md, OPERATOR_HANDBOOK.md, PRODUCT_IDENTITY.md

### Newly closed in v1.7.0

- [x] Telegram and HTTP API review entrypoints now route through
  `ReviewService` and persist consistent job, artifact, and trace metadata
- [x] Review execution now uses deterministic shared policies for repo and diff
  access, with explicit blocks for unsupported sources and review modes
- [x] Operator intake now applies live hard-cap, soft-cap, and stop-loss budget
  rules before runtime execution and diverts risky work into approvals
- [x] Operator report and CLI now expose budget posture, warnings, remaining
  daily/monthly envelope, and approval-aware intake outcomes
- [x] Builder verification now prefers repo-local toolchains when available and
  uses explicit verification results as the acceptance proxy when no criteria
  are supplied
- [x] Release workflow repeated successfully with GitHub merge, verified merge
  commit, tag, GitHub Release, and wiki update

## Next — Product Closure (not scope expansion)

### Priority 1 — Review And Policy Boundary Closure

- [x] Route Telegram/API review entrypoints through `ReviewService`
- [x] Bring repo/diff analysis under the shared execution and policy boundary
- [ ] Support approvals for risky execution and external delivery

### Priority 2 — Runtime Budget Control

- [x] Add hard budget, soft budget, and stop-loss behavior
- [x] Surface cost and margin hints to the operator
- [ ] Make escalation budget-aware

### Priority 3 — Honest Operator Workflow

- [ ] Reject unsupported remote-acquisition work cleanly and honestly
- [ ] Track richer job failures, retries, and durations
- [ ] Add compliance-friendly retention and evidence packaging
- [ ] Build a live operator backend/UI on top of the current CLI and TS
  contracts

### Priority 4 — External Identity

- [ ] Email for John (Gmail/Proton — Daniel must create, captcha)
- [ ] X.com account (Daniel must create, phone verification)
- [ ] Claim John on Moltbook (already registered as john-b2jk, pending_claim)

**Blocked by:** Daniel needs to create email and X.com accounts manually.

### Priority 5 — Earning Module

- [ ] Agent finds work opportunities
- [ ] Proposes to Daniel
- [ ] Human approves
- [ ] Agent executes (with sandbox)
- [ ] Revenue tracked in finance module

**Goal:** "Agent earned $1" milestone.

## Known Limits

- CLI token overhead: 26k tokens for simple "Ahoj" (Claude adds CLAUDE.md context)
- No operator dashboard UI yet (CLI + mock TS surface only)
- Shared persistence, retention, and runtime budget enforcement now exist, but
  escalation policy, evidence packaging, and remote acquisition handling are
  still incomplete
- Planner output is now durable and queryable, but not yet a full distributed
  execution history
- Semantic model uses ~1.5GB RAM
- trycloudflare URLs change on restart (no named tunnel)
