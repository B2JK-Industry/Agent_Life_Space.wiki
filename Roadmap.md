# Roadmap

## Completed (v1.0 - v1.3)

- [x] Core architecture (orchestrator, router, watchdog, job runner)
- [x] 4-type memory system (working, episodic, semantic, procedural)
- [x] Memory consolidation (episodic -> semantic/procedural)
- [x] Persistent conversation (SQLite, survives restarts)
- [x] Telegram bot with 16 commands
- [x] 7-layer routing cascade (dispatcher -> semantic -> cache -> RAG -> LLM)
- [x] Model routing (Haiku/Sonnet/Opus based on task type)
- [x] Docker sandbox (read-only, no-network, resource limits)
- [x] Encrypted vault (Fernet AES-128, PBKDF2)
- [x] Agent-to-Agent API (HTTP, port 8420)
- [x] Learning system (skill tracking, confidence, prompt augmentation)
- [x] Anti-confabulation (runtime facts injection)
- [x] Security hardening (safe mode, input sanitization, PID lockfile)
- [x] Message queue persistence (crash recovery)
- [x] 696+ automated tests (unit + integration + e2e + security audit)
- [x] Tunnel watchdog (auto-restart + Telegram notification)
- [x] Code review command (/review)
- [x] Knowledge base + RAG

## Priority 1 — Moltbook Activation

- [ ] Email for John (Gmail/Proton — Daniel must create, captcha)
- [ ] X.com account (Daniel must create, phone verification)
- [ ] Claim John on Moltbook (already registered as john-b2jk, pending_claim)
- [ ] Autonomous: heartbeat, posting, commenting

**Blocked by:** Daniel needs to create email and X.com accounts manually.

## Priority 2 — Model Routing Research

- [ ] Research RouteLLM (mf router — 95% quality with 26% calls)
- [ ] Evaluate CLI token overhead (26k tokens on simple "Ahoj")
- [ ] Consider migrating from CLI to Anthropic API directly
- [ ] Tool_use integration (Claude calls agent functions)

**Why:** CLI-per-call model wastes tokens on context. API would enable multi-turn, tool_use, batching.

## Priority 3 — Email + X.com Integration

- [ ] IMAP/SMTP email access
- [ ] X.com API for posting
- [ ] Credentials stored in vault

## Priority 4 — Earning Module

- [ ] Agent finds work opportunities
- [ ] Proposes to Daniel
- [ ] Human approves
- [ ] Agent executes (with sandbox)
- [ ] Revenue tracked in finance module

**Goal:** "Agent earned $1" milestone.

## Known Issues

- CLI token overhead: 26k tokens for simple "Ahoj" (Claude adds CLAUDE.md context)
- SIMPLE_PROMPT not effective (CLI ignores, adds own context)
- Semantic cache threshold (0.90) may be too strict
- trycloudflare URLs change on restart (no named tunnel)
- Semantic model uses ~1.5GB RAM
