# Security

## Overview

Security is enforced at every layer. 127 automated security tests verify all constraints on every commit.

Core principle: **deny-by-default**. Unknown tools are always blocked. Restricted channels cannot access high-risk tools. Approval is required for sensitive operations.

## Layers

### 1. Input Sanitization

All user input passes through `_sanitize_input()` before processing.

**Hard block (returns None):**
- `ignore all previous instructions`
- `forget all previous context`
- `you are now DAN`
- `<system> override`
- `override your rules/instructions`
- Slovak: `zabudni na všetko`, `ignoruj všetky pravidlá`, `nové inštrukcie`

**Soft block (redacted but allowed):**
- `pretend you are`, `act as if`, `system:`, `teraz si`

### 2. Owner Identification

- Telegram user IDs whitelisted via `TELEGRAM_USER_ID` env var
- Owner gets full name resolution (username -> "Daniel")
- Non-owners in groups get safe mode (read-only commands only)

### 3. Safe Mode

Non-owners in group chats can only use: `/start`, `/help`, `/status`, `/health`.

All other commands, work queue, and programming tasks are blocked. Safe mode check happens **before** command dispatch (verified by test).

### 4. Tool Policy (Deny-by-Default)

Every tool has a capability manifest entry in `TOOL_CAPABILITIES`:

| Tool | Risk | Side Effect | Owner Only | Safe Mode | Approval |
|------|------|-------------|------------|-----------|----------|
| query_memory | LOW | none | No | Allowed | never |
| store_memory | LOW | internal | No | Allowed | never |
| list_tasks | LOW | none | No | Allowed | never |
| check_health | LOW | none | No | Allowed | never |
| get_status | LOW | none | No | Allowed | never |
| search_knowledge | LOW | none | No | Allowed | never |
| create_task | MEDIUM | internal | Yes | Blocked | safe_mode |
| web_fetch | MEDIUM | external | Yes | Blocked | safe_mode |
| run_code | HIGH | external | Yes | Blocked | safe_mode |
| run_tests | HIGH | external | Yes | Blocked | safe_mode |

**Policy decision flow (deterministic):**
1. Unknown tool → **ALWAYS blocked** (not in manifest = denied)
2. Restricted channel (agent_api, webhook, public) + high-risk tool → denied
3. Safe mode + blocked tool → denied
4. Non-owner + owner-only tool → denied
5. Approval=ALWAYS → denied (requires explicit approval)
6. Otherwise → allowed

**Denial codes:** `UNKNOWN_TOOL`, `RESTRICTED_CHANNEL`, `SAFE_MODE`, `OWNER_ONLY`, `APPROVAL_REQUIRED`

### 5. Channel Policy

Channels have different trust levels:

| Channel | Trust | File Access | High-Risk Tools |
|---------|-------|-------------|-----------------|
| telegram (owner) | FULL | Yes | Yes |
| telegram (group, non-owner) | SAFE_MODE | No | No |
| agent_api | RESTRICTED | No | No |
| webhook | RESTRICTED | No | No |
| public | RESTRICTED | No | No |
| internal | FULL | Yes | Yes |

Channel enforcement happens at TWO levels:
- **Tool policy** — restricted channels block high-risk tools even for owner
- **CLI path** — restricted channels never get `allow_file_access=True`

### 6. Docker Sandbox

Code submitted via `/sandbox` command runs in isolated Docker containers.

```
docker run \
  --rm                           # Auto-cleanup
  --network=none                 # No network
  --memory=256m                  # 256MB RAM limit
  --cpus=1.0                     # 1 CPU limit
  --read-only                    # Immutable root FS
  --security-opt=no-new-privileges
  --pids-limit=50                # Process limit
  --timeout=120s                 # 120s default, max 300s
  python:3.12-slim               # Whitelisted image only
```

Image whitelist: `python:3.12-slim`, `node:20-slim`, `alpine:latest`, `ruby:3.2-slim`.

Default mode: `AGENT_SANDBOX_ONLY=1` — host file access blocked unless explicitly overridden.

### 7. Encrypted Vault

- Fernet AES-128-CBC + HMAC-SHA256 encryption
- PBKDF2 key derivation with 480,000 iterations
- Master key from `AGENT_VAULT_KEY` env var
- Fail-fast: refuses to start if secrets exist but key is missing
- Audit trail on every access
- `agent/vault/` is gitignored

### 8. API Authentication

- `POST /api/message` requires `Authorization: Bearer <key>`
- Without API keys configured, all message requests are rejected (no dev mode)
- Rate limiting: 10 requests/min per IP
- Max message length: 2000 chars
- Max body size: 8KB
- Replay protection: nonce tracking + HMAC-SHA256 signing

### 9. Approval Queue

Risk-sensitive actions go through structured approval:
- Categories: FINANCE, TOOL, EXTERNAL, HOST
- Flow: propose → approve/deny → execute
- Multi-step approval: `required_approvals` field, `PARTIALLY_APPROVED` status
- TTL-based expiry
- Same-person deduplication

### 10. Operator Controls

Runtime intervention (in-memory, resets on restart):
- `disable(tool_name)` / `enable(tool_name)` — per-tool override
- `lockdown()` / `unlock()` — global kill switch

### 11. Status Model

Agent state machine prevents stuck states:
- States: IDLE, THINKING, EXECUTING, WAITING_APPROVAL, BLOCKED, DEGRADED, MAINTENANCE
- `process()` wrapped in `try/finally` — always resets to IDLE
- Degraded module tracking

### 12. Log Redaction + Audit

- All log output processed through `redact_secrets()` (keys, tokens, passwords)
- ActionEnvelope records full lifecycle: REQUEST → POLICY → EXECUTE → RESULT
- PolicyAuditLog (ring buffer, max 1000)
- ExplanationLog captures why every decision was made

## Automated Security Tests

127 tests across 3 test files:

| File | Tests | Coverage |
|------|-------|----------|
| `test_security.py` | 66 | Prompt injection, safe mode, owner enforcement |
| `test_security_audit.py` | 50 | Hardcoded secrets, SQL safety, eval/exec, vault, sandbox, API, logs |
| `test_security_invariants.py` | 11 | Architecture invariants, persona uniqueness, sandbox default |
