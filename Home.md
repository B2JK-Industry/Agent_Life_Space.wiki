# Agent Life Space

Self-hosted autonomous AI agent that lives on your server. Thinks with Claude, acts through its own modules.

## Quick Links

| | |
|---|---|
| **[Architecture](Architecture)** | System design, module map, data flow |
| **[Modules](Modules)** | All modules in detail |
| **[Security](Security)** | Vault, sandbox, auth, prompt injection |
| **[API Reference](API-Reference)** | Agent-to-Agent HTTP API |
| **[Deployment](Deployment)** | Setup, env vars, Cloudflare tunnel |
| **[Testing](Testing)** | Test pyramid, coverage, how to run |
| **[Skills & Knowledge](Skills-and-Knowledge)** | What John knows and can do |
| **[Cron & Maintenance](Cron-and-Maintenance)** | Background jobs, health checks |
| **[Finance](Finance)** | Budget, proposals, approval flow |
| **[Roadmap](Roadmap)** | Backlog, priorities, known issues |

## Stats

| Metric | Value |
|--------|-------|
| Lines of code | ~12,300 |
| Tests | 696+ |
| Test token cost | $0.00 (all offline) |
| Python version | 3.11+ |
| LLM | Claude (Haiku/Sonnet/Opus cascade) |
| Server | Acer Aspire V, i7-5500U, 8GB RAM, Ubuntu 24.04 |

## How it works (30 seconds)

```
Daniel sends Telegram message
    |
Input sanitization (prompt injection guard)
    |
Internal dispatcher (deterministic - no LLM)
  -> status, health, tasks, budget, identity
    | (if not handled)
Semantic router (embedding-based intent detection)
    | (if not handled)
Task classifier -> model selection (Haiku/Sonnet/Opus)
    |
Claude CLI call with context (persistent conversation + RAG)
    |
Response -> Telegram
    |
Store in memory + learning feedback
```
