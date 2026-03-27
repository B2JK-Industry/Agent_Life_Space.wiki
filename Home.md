# Agent Life Space

Self-hosted autonomous AI agent that lives on your server. Thinks with Claude, acts through its own modules. Personal sovereign operator — not a platform.

## Quick Links

| | |
|---|---|
| **[Architecture](Architecture)** | System design, 9-layer pipeline, data flow |
| **[Modules](Modules)** | All modules in detail |
| **[Security](Security)** | Vault, sandbox, deny-by-default policy, channel enforcement |
| **[API Reference](API-Reference)** | Agent-to-Agent HTTP API |
| **[Deployment](Deployment)** | Setup, env vars, Cloudflare tunnel |
| **[Testing](Testing)** | Test pyramid, coverage, how to run |
| **[Skills & Knowledge](Skills-and-Knowledge)** | What John knows and can do |
| **[Cron & Maintenance](Cron-and-Maintenance)** | Background jobs, health checks |
| **[Finance](Finance)** | Budget, proposals, approval flow |
| **[Roadmap](Roadmap)** | Backlog, priorities, known issues |
| **[Release 1.7.0](Release-1.7.0)** | Runtime budget governance and review policy release highlights |
| **[Release 1.6.0](Release-1.6.0)** | Unified control-plane persistence and retention release highlights |
| **[Release 1.5.0](Release-1.5.0)** | Durable planning and delivery lifecycle release highlights |
| **[Release 1.4.5](Release-1.4.5)** | Builder delivery package and operator health release highlights |
| **[Release 1.4.4](Release-1.4.4)** | Planner qualification and phase routing release highlights |
| **[Release 1.4.3](Release-1.4.3)** | Runtime model and artifact planning release highlights |
| **[Release 1.4.2](Release-1.4.2)** | Control-plane expansion release highlights |

## Stats

| Metric | Value |
|--------|-------|
| Lines of code | ~20,000 |
| Tests | 1,273+ |
| Test token cost | $0.00 (all offline) |
| Python version | 3.11+ |
| LLM | Claude (Haiku/Sonnet/Opus cascade) |
| Server | Acer Aspire V, i7-5500U, 8GB RAM, Ubuntu 24.04 |

## Current Release

Current stable tag: `v1.7.0`

Highlights:
- Telegram and API review entrypoints now converge on `ReviewService` with the
  same durable job, artifact, and trace model
- review execution now uses deterministic shared policies for read-only repo
  and diff analysis, with explicit blocking when the requested source is not
  allowed
- operator intake now applies live hard-cap, soft-cap, and stop-loss budget
  rules before runtime execution and routes risky work into approvals
- operator report now exposes budget posture, warnings, and remaining envelope
  alongside the existing control-plane status views
- builder verification now prefers repo-local toolchains and handles no-criteria
  runs with an explicit verification-as-acceptance proxy

## How it works (30 seconds)

```
Daniel sends Telegram message
    |
Input sanitization (prompt injection guard)
    |
Layer 1: Multi-task detection → work queue
    |
Layer 2: Internal dispatcher (deterministic — no LLM)
  -> status, health, tasks, budget, identity
    | (if not handled)
Layer 3: Semantic cache → early return on hit
    |
Layer 4: RAG retrieval → direct answer or augment
    |
Layer 5: Task classification + learning-based model escalation
    |
Layer 6: LLM call (CLI or API with tool use)
    |
Layer 7: Post-routing quality escalation (re-run with stronger model)
    |
Layer 8: Learning feedback + skill auto-update
    |
Layer 9: Channel policy filter + explanation log
    |
Response → Telegram
```
