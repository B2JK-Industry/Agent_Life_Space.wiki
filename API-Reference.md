# API Reference

This page is the canonical reference for every external surface of the agent: HTTP API on port 8420, dashboard endpoints, Telegram commands, and the operator CLI.

> **Authentication.** Every mutation endpoint requires `Authorization: Bearer <AGENT_API_KEY>`. There is no `?key=` query string fallback (removed in v1.35.0). Read-only endpoints (`/api/status`, `/api/health`, `/dashboard/login`) are open. The dashboard itself requires the same Bearer token for any data fetch.

---

## HTTP API

Default bind: `127.0.0.1:8420`. Override with `AGENT_API_BIND` (`0.0.0.0:8420` for LAN access). For internet exposure put it behind a Cloudflare tunnel — see [Deployment](Deployment#cloudflare-tunnel).

### `POST /api/message`

Agent-to-agent messaging. Requires auth.

**Request:**
```json
{
  "message": "ahoj, ako sa máš?",
  "sender": "other-agent",
  "intent": "question",
  "metadata": {}
}
```

**Response 200:**
```json
{
  "reply": "som v poriadku, ďakujem.",
  "agent": "<your AGENT_NAME>",
  "sender": "other-agent",
  "intent": "question"
}
```

**Errors:** `400` (empty/invalid), `401` (no auth), `413` (too large), `429` (rate limit), `500` (internal), `503` (no handler configured).

### `POST /api/review`

Run a structured review job through `ReviewService`. Requires auth.

**Request:**
```json
{
  "repo_path": "/path/to/repo",
  "review_type": "repo_audit",
  "focus_areas": ["security", "correctness"],
  "requester": "operator",
  "diff_spec": null
}
```

**Response 200:** the full `ReviewReport` JSON (verdict, findings, executive summary, open questions, assumptions).

**Errors:** `400` (validation), `401` (auth), `429` (rate limit), `500` (internal).

### `GET /api/status`

Public. Quick liveness ping.

```json
{ "agent": "<AGENT_NAME>", "status": "running", "uptime": "active" }
```

### `GET /api/health`

Public. Returns `{ "health": "ok" }` if the watchdog reports clean. Used by uptime probes.

---

## Operator endpoints (`/api/operator/*`)

All require Bearer auth + replay protection (HMAC + nonce). Used by the dashboard, the operator CLI, and external automation.

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/operator/status` | Full operator status: identity, modules, watchdog, budget, vault, logs |
| `GET` | `/api/operator/inbox` | Operator inbox: failed jobs, pending approvals, settlement attention |
| `GET` | `/api/operator/jobs` | List build/review jobs (`?status=...&limit=...`) |
| `GET` | `/api/operator/jobs/<id>` | Single job detail |
| `POST` | `/api/operator/intake` | Unified intake (review/build) — qualify → preview → submit |
| `GET` | `/api/operator/deliveries` | List delivery packages by state |
| `GET` | `/api/operator/deliveries/<id>` | Single delivery detail with bundle preview |
| `POST` | `/api/operator/deliveries/<id>/approve` | Approve delivery |
| `POST` | `/api/operator/deliveries/<id>/reject` | Reject delivery |
| `POST` | `/api/operator/deliveries/<id>/handoff` | Mark as handed off (e.g. after rsync) |
| `GET` | `/api/operator/llm` | Current runtime LLM state (see [Runtime LLM Control](Runtime-LLM-Control)) |
| `POST` | `/api/operator/llm` | Update runtime LLM state |
| `GET` | `/api/operator/settlements` | Pending 402/top-up settlement requests |
| `POST` | `/api/operator/settlements/<id>/approve` | Approve settlement |
| `POST` | `/api/operator/settlements/<id>/deny` | Deny settlement |
| `POST` | `/api/operator/settlements/<id>/execute` | Execute approved settlement |
| `GET` | `/api/operator/cost-ledger` | Per-job cost entries |
| `GET` | `/api/operator/traces` | Control plane traces (`?kind=BUILD|REVIEW|RELEASE|...`) |
| `POST` | `/api/operator/lockdown` | Global kill switch — disables every external tool |
| `POST` | `/api/operator/unlock` | Lift lockdown |
| `GET` | `/api/operator/archive/<job_id>` | Streaming download of job archive |

**Invalid JSON** on any operator endpoint returns `400` with `{"error": "invalid_json", ...}` — there's no silent fallback to `{}`.

**Auth failures** are logged with a SHA256 hash of the offered token (not a prefix), so you can grep for repeated bad tokens without seeing values in logs.

---

## Dashboard

Default: `http://localhost:8420/dashboard`. Requires `Authorization: Bearer $AGENT_API_KEY`.

| Path | Purpose |
|---|---|
| `/dashboard` | HTML shell — renders panels via JS that fetches `/api/operator/*` endpoints |
| `/dashboard/login` | Minimal login page (Bearer token paste) |
| `/dashboard/static/*` | Static assets (CSS, JS) |

The dashboard renders user-controlled fields (notes, updated_by, warnings, settlement IDs) through an `esc()` helper that builds a text node and returns the escaped innerHTML — no XSS vector.

**The previous `?key=` query string fallback was removed in v1.35.0.** If your bookmarks still use it, update them to send the Bearer header (or use the login page).

---

## Telegram commands

| Command | Owner only | Purpose |
|---|---|---|
| `/start` | no | Welcome screen + identity |
| `/help` | no | List of commands |
| `/status` | no | Module + watchdog status |
| `/health` | no | CPU, RAM, disk, modules |
| `/tasks` | yes | Task list with status |
| `/newtask <name>` | yes | Create task |
| `/queue` | yes | Work queue depth + state |
| `/memory [keyword]` | yes | Search memory |
| `/consolidate` | yes | Run memory consolidation now |
| `/budget` | yes | Income, expenses, net, remaining budget, pending proposals |
| `/usage` | yes | Token usage and costs by tier |
| `/web <url>` | yes | Fetch and read URL (rate limited) |
| `/sandbox <code>` | yes | Run Python in Docker sandbox |
| `/review <path>` | yes | Quick repo audit |
| `/intake <work_type> <description>` | yes | Unified intake (review/build) |
| `/build <description>` | yes | Quick build with auto-plan |
| `/jobs` | yes | List recent build/review jobs |
| `/deliver <job_id>` | yes | Show delivery state, approve/reject |
| `/report [overview\|inbox\|budget\|cost]` | yes | Operator report (default: overview) |
| `/wallet` | yes | ETH/BTC balance + receive addresses |
| `/projects` | yes | Project list |
| `/runtime` | yes | Runtime LLM control (attach/detach, switch backend) |
| `/telemetry` | yes | Runtime telemetry (last hour summary) |
| `/workflow <action>` | yes | Recurring workflow management |
| `/pipeline <action>` | yes | Multi-job pipeline management |
| `/settlement <action>` | yes | Settlement workflow |

In group chats, only the owner can run privileged commands. Non-owners can use `/start`, `/help`, `/status`, `/health` and nothing else (safe mode).

**Programming tasks via Telegram in CLI sandbox-only mode** are intentionally blocked by the [Telegram + Claude CLI deny guard](Security#5-telegram--claude-cli-deny-guard) — the brain returns a deterministic operator message instead of hanging on an unreachable permission prompt.

---

## Operator CLI

`python -m agent <flag>`. Run from the project root with `.venv` activated.

### Lifecycle

| Flag | What |
|---|---|
| (no flag) | Start the agent in the foreground |
| `--terminal` | Same as default but mirror logs to a local REPL |
| `--data-dir <path>` | Override `AGENT_DATA_DIR` for this invocation |
| `--status` | One-shot status snapshot, then exit |
| `--health` | One-shot health snapshot, then exit |

### Setup + diagnostics

| Flag | What |
|---|---|
| `--setup-doctor` | Self-host config audit (identity, LLM, gateway, vault, API key, telegram, paths) |
| `--release-readiness --release-readiness-release-label <label>` | Release-readiness gate (golden quality + gateway posture + LLM probe) |
| `--review-quality-eval --review-quality-release-label <label>` | Run golden review cases and emit quality telemetry |
| `--gateway-catalog` | Print gateway capability catalog |

Set `AGENT_RELEASE_READINESS_SKIP_LLM_PROBE=1` to skip the live LLM probe (used by CI runners that don't have the Claude CLI installed).

### LLM runtime control

| Flag | What |
|---|---|
| `--llm-runtime-status` | Print current runtime LLM state |
| `--llm-runtime-disable [--llm-runtime-note "..."]` | Detach LLM (every call returns "detached") |
| `--llm-runtime-enable --llm-runtime-backend cli` | Switch to Claude CLI backend |
| `--llm-runtime-enable --llm-runtime-backend api --llm-runtime-provider anthropic\|openai\|local` | Switch to API backend |
| `--llm-runtime-follow-env --llm-runtime-enable` | Drop overrides; use `.env` defaults |

### Operator surfaces

| Flag | What |
|---|---|
| `--report` | Operator inbox / overview / budget / cost report |
| `--runtime-model` | Print explicit runtime model coexistence rules |
| `--list-plans` | List persisted job plans |
| `--list-traces` | List control plane traces |
| `--list-workspaces` | List workspaces |
| `--list-deliveries` | List delivery packages |
| `--list-persisted-jobs` | List build/review jobs |
| `--list-retained-artifacts` | List retained artifacts |
| `--prune-expired-retained-artifacts` | Drop expired artifacts |
| `--list-cost-ledger` | Per-job cost entries |
| `--list-artifacts` | Shared artifact query surface |
| `--export-evidence-job <id> [--export-evidence-mode client_safe\|internal]` | Export an evidence bundle for a job |

### Build + intake

| Flag | What |
|---|---|
| `--build-repo <path> --build-description "..."` | Direct build invocation |
| `... --build-plan-file plan.json` | Use a pre-built plan instead of codegen |
| `... --build-acceptance-file acceptance.json` | Custom acceptance criteria |
| `--intake-repo <path> --intake-work-type review\|build --intake-description "..."` | Unified intake |
| `... --intake-plan-file plan.json --intake-acceptance-file acceptance.json --intake-preview` | Dry-run with explicit plan |
| `--intake-git-url <url> --intake-work-type review --intake-description "..."` | Clone a git URL into a managed mirror, then route |

### Provider gateway

| Flag | What |
|---|---|
| `--call-provider-api --provider-api-provider <name> --provider-api-capability <cap>` | Call an external provider via the gateway |
| `... --provider-api-resource <r> --provider-api-method <M> --provider-api-json '{...}'` | Send payload |

---

## Rate limiting

| Surface | Limit |
|---|---|
| `/api/message`, `/api/review` (external IP) | 10 req/min |
| Same endpoints from `127.0.0.1` / `localhost` / `::1` | 60 req/min |
| Operator endpoints | 60 req/min |
| Telegram polling | Telegram-side default (no agent-side throttle) |

Exceeding the limit returns `429 Too Many Requests`.

---

## Replay protection

Operator endpoints require:

- `Authorization: Bearer <AGENT_API_KEY>`
- `X-Agent-Nonce: <random>` (single-use within the time window)
- `X-Agent-Timestamp: <unix>` (within ±300 seconds of server time)
- `X-Agent-Signature: <HMAC-SHA256(method + path + body + nonce + timestamp, signing_key)>`

The nonce cache evicts entries older than the time window plus a margin, so it can't grow unbounded. See `agent/social/request_identity.py`.

---

## Limits

| Parameter | Limit |
|---|---|
| `/api/message` body | 8 KB |
| Message text | 2,000 chars |
| Sender name | 64 chars (alphanumeric + `_-.`) |
| Operator endpoint body | 64 KB |
| Response timeout | 90 seconds |
| Rate limit window | 60 seconds |
| Replay timestamp tolerance | ±300 seconds |
