# Roadmap

## Completed (v1.0.0 — v1.4.4)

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
- [x] 1,251+ automated tests across the current suite, $0.00 token cost
- [x] Documentation: SECURITY_MODEL.md, LEARNING_MODEL.md, OPERATOR_HANDBOOK.md, PRODUCT_IDENTITY.md

### Newly closed in v1.4.4

- [x] Unified operator intake now resolves scope signals, risk factors, and a
  policy-backed budget envelope using `BudgetPolicy` plus live finance budget
  state when available
- [x] `JobPlan` now exposes explicit qualify/review/build/verify/deliver phases
  in preview and submit flows
- [x] Planner output now assigns concrete build catalog capabilities plus
  planner profiles and structured budget metadata
- [x] Planner-selected build capability ids now flow into `BuildIntake`
- [x] Release workflow repeated successfully with GitHub merge + GitHub Release

## Next — Product Closure (not scope expansion)

### Priority 1 — Builder Closure

- [ ] Capture real patch-set artifacts for builder output
- [ ] Add richer domain-specific acceptance evaluators
- [ ] Move from placeholder build step toward real implementation execution

### Priority 2 — Operator Handoff

- [ ] Persist or expose planner output for richer operator handoff
- [ ] Record execution traces for planning decisions
- [ ] Define and assemble first-class delivery packages

### Priority 3 — Owner Workflow

- [ ] Approval inbox (operator-facing, not just backend)
- [ ] Unified trust loop: approval → execution → audit → learning
- [ ] Operator dashboard (status, explanations, memory inspector, budget)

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
- Shared artifacts are queryable across domains now, but retention policy and
  builder patch export are still incomplete
- Planner output is now phase-aware and budget-aware, but still not durable as a
  first-class handoff object
- Semantic model uses ~1.5GB RAM
- trycloudflare URLs change on restart (no named tunnel)
