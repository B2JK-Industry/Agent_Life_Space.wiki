# Roadmap

## Completed (v1.0.0 — v1.4.5)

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
- [x] 1,255+ automated tests across the current suite, $0.00 token cost
- [x] Documentation: SECURITY_MODEL.md, LEARNING_MODEL.md, OPERATOR_HANDBOOK.md, PRODUCT_IDENTITY.md

### Newly closed in v1.4.5

- [x] Builder now captures deterministic patch + diff artifacts by comparing
  source repo and workspace
- [x] Acceptance now supports richer deterministic evaluation using review,
  documentation, and target-file change signals
- [x] Builder now assembles a shared delivery package preview with verification,
  acceptance, patch, diff, review, findings, and workspace payloads
- [x] Delivery approvals now link jobs, artifacts, workspaces, and bundles
- [x] Operator report now includes workspace health and worker execution
  summaries
- [x] Release workflow repeated successfully with GitHub merge + GitHub Release

## Next — Product Closure (not scope expansion)

### Priority 1 — Builder Closure

- [ ] Move from placeholder build step toward real implementation execution
- [ ] Add build-specific verification discovery for implementation jobs
- [ ] Make review-after-build policy configurable

### Priority 2 — Operator Handoff

- [ ] Persist or expose planner output for richer operator handoff
- [ ] Record execution traces for planning decisions
- [ ] Record delivery status and handoff audit events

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
- Shared artifacts and build delivery packages exist now, but retention policy
  and delivery audit events are still incomplete
- Planner output is now phase-aware and budget-aware, but still not durable as
  a first-class handoff object
- Semantic model uses ~1.5GB RAM
- trycloudflare URLs change on restart (no named tunnel)
