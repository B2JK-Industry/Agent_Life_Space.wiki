# Roadmap

## Completed (v1.0.0 — v1.15.0)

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
- [x] 1,344+ automated tests across the current suite, $0.00 token cost
- [x] Documentation: SECURITY_MODEL.md, LEARNING_MODEL.md, OPERATOR_HANDBOOK.md, PRODUCT_IDENTITY.md

### Newly closed in v1.15.0

- [x] Builder bounded local execution now supports deterministic `copy_file`
  and `move_file` operations in addition to the earlier structured mutation set
- [x] Builder capability guardrails now validate both source and target scope
  for file-moving operations before mutable execution begins
- [x] Acceptance and delivery output now surface implementation-backed summary
  data over changed operations, changed paths, operation types, and mode
- [x] Release readiness now has a deterministic runtime/CLI/CI gate instead of
  living only as a planning judgment
- [x] Provider delivery outcomes now flow into operator reporting and delivery
  summaries instead of staying only as raw provider receipt detail
- [x] Controlled-environment deployment documentation now exists for
  local-owner, operator-controlled, and enterprise-hardened Phase 2 posture
- [x] Strategy and backlog docs now mark Builder v1 as effectively
  `complete_for_phase` and pivot the next queue toward Phase 3 operatorization
- [x] Release workflow repeated successfully with GitHub merge, verified merge
  commit, GitHub Release, and wiki update

## Next — Phase 3 Operatorization

### Priority 1 — Stronger Runtime Capability Binding

- [ ] Bind review, verify, and deliver planner phases to stronger runtime capabilities
- [ ] Finish provider-specific operator delivery workflow beyond the current report/CLI surfaces
- [ ] Push policy toward one broader runtime action boundary

### Priority 2 — Telemetry And Cost Feedback

- [ ] Deepen persisted runtime telemetry beyond current product-job summaries
- [ ] Improve real cost estimation and operator cost feedback
- [ ] Expand gateway semantics beyond one-provider Phase 2 behavior

### Priority 3 — Harder Architecture Invariants

- [ ] Add stronger architecture invariants for cross-domain boundaries
- [ ] Build a live operator backend/UI on top of the current CLI and TS contracts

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
- Shared persistence, retention, runtime budget enforcement, provider delivery
  outcomes, and release-readiness gating now exist, but broader
  execution-policy unification and live operator/backend surfaces are still
  incomplete
- Planner output is durable and queryable, but not yet a full distributed
  execution history
- Builder now supports richer bounded structured execution and explicit
  external delivery send paths, but still has no general code generation or
  semantic requirement engine
- Semantic model uses ~1.5GB RAM
- trycloudflare URLs change on restart (no named tunnel)
