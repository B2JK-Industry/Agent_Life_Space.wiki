# Roadmap

## Completed (v1.0.0 — v1.6.0)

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
- [x] 1,262+ automated tests across the current suite, $0.00 token cost
- [x] Documentation: SECURITY_MODEL.md, LEARNING_MODEL.md, OPERATOR_HANDBOOK.md, PRODUCT_IDENTITY.md

### Newly closed in v1.6.0

- [x] Build and review jobs now persist shared `ProductJobRecord` metadata in
  the control plane
- [x] Retained artifact records now track policy, expiry, recoverability, and
  active/expired state across build, review, trace, and delivery-bundle
  outputs
- [x] Shared policy now covers job persistence, artifact retention, delivery,
  review-gate, and external gateway defaults
- [x] Per-job usage, token, and cost data now land in a durable shared ledger
- [x] Operator report and CLI now expose persisted jobs, retained artifacts,
  cost-ledger entries, and recorded-cost totals
- [x] Release workflow repeated successfully with GitHub merge, verified merge
  commit, tag, GitHub Release, and wiki update

## Next — Product Closure (not scope expansion)

### Priority 1 — Review And Policy Boundary Closure

- [ ] Route Telegram/API review entrypoints through `ReviewService`
- [ ] Bring repo/diff analysis under the shared execution and policy boundary
- [ ] Support approvals for risky execution and external delivery

### Priority 2 — Runtime Budget Control

- [ ] Add hard budget, soft budget, and stop-loss behavior
- [ ] Surface cost and margin hints to the operator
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
- Shared persistence, retention, and cost-ledger foundations now exist, but
  runtime budget enforcement and evidence packaging are still incomplete
- Planner output is now durable and queryable, but not yet a full distributed
  execution history
- Semantic model uses ~1.5GB RAM
- trycloudflare URLs change on restart (no named tunnel)
