# Agent Life Space

Self-hosted autonomous AI agent that lives on your server. Thinks with Claude, acts through its own modules. Personal sovereign operator — not a platform.

## Quick Links

| | |
|---|---|
| **[Architecture](Architecture)** | System design, 9-layer pipeline, data flow |
| **[Modules](Modules)** | All modules in detail |
| **[Security](Security)** | Vault, sandbox, deny-by-default policy, channel enforcement |
| **[API Reference](API-Reference)** | Agent-to-Agent HTTP API |
| **[Deployment](Deployment)** | Setup, env vars, Docker, systemd |
| **[Testing](Testing)** | Test pyramid, coverage, how to run |
| **[Skills & Knowledge](Skills-and-Knowledge)** | What the agent knows and can do |
| **[Cron & Maintenance](Cron-and-Maintenance)** | Background jobs, health checks |
| **[Finance](Finance)** | Budget, proposals, approval flow |
| **[Roadmap](Roadmap)** | Backlog, priorities, known issues |

### Recent Releases

| Release | Highlights |
|---------|-----------|
| **[v1.21.1](https://github.com/B2JK-Industry/Agent_Life_Space/releases/tag/v1.21.1)** | Deployment portability: dynamic identity in consolidation and redaction |
| **[v1.21.0](https://github.com/B2JK-Industry/Agent_Life_Space/releases/tag/v1.21.0)** | Phase 3: cost feedback loop + unified policy boundary |
| **[v1.20.0](https://github.com/B2JK-Industry/Agent_Life_Space/releases/tag/v1.20.0)** | Phase 3: runtime capability binding + /jobs + /deliver |
| **[v1.19.0](https://github.com/B2JK-Industry/Agent_Life_Space/releases/tag/v1.19.0)** | Phase 3 kickoff: /intake + /report + /build Telegram commands |
| **[v1.18.0](https://github.com/B2JK-Industry/Agent_Life_Space/releases/tag/v1.18.0)** | Security hardening (sandbox, CSV, shell escape) |
| **[v1.17.0](https://github.com/B2JK-Industry/Agent_Life_Space/releases/tag/v1.17.0)** | Audit-driven quality release (7 bug fixes) |

## Stats

| Metric | Value |
|--------|-------|
| Version | v1.21.1 |
| Lines of code | ~39,000 |
| Tests | 1,407+ |
| Test token cost | $0.00 (all offline) |
| Python version | 3.11+ |
| LLM | Claude (Haiku/Sonnet/Opus cascade) |
| Phases complete | Phase 0-2 (foundation, reviewer, builder) |
| Phase in progress | Phase 3 (operatorization) |

## Telegram Commands

| Command | Purpose |
|---------|---------|
| `/status` | Agent status |
| `/health` | System health (CPU, RAM, modules) |
| `/tasks` | Task list |
| `/memory [keyword]` | Search memory |
| `/budget` | Financial status |
| `/review [path]` | Code review |
| `/intake` | Unified operator intake (review/build) |
| `/build` | Build shortcut |
| `/jobs` | Product job listing |
| `/deliver` | Delivery status and gateway send |
| `/report` | Operator report (overview/inbox/budget/cost) |
| `/sandbox [code]` | Run code in Docker sandbox |
| `/wallet` | ETH/BTC wallet status |
| `/runtime` | Background processes |
| `/usage` | Token usage and costs |

## How it works (30 seconds)

```
Operator sends Telegram message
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
