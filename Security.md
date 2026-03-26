# Security

## Overview

Security is enforced at every layer. Automated security audit tests (`test_security_audit.py`, 50 tests) verify all constraints on every commit.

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

### 4. Docker Sandbox

Code submitted via `/sandbox` command runs in isolated Docker containers. **Note:** Programming tasks via Claude CLI (`--dangerously-skip-permissions`) run on host filesystem — this is a deliberate trade-off for full file access. Set `AGENT_SANDBOX_ONLY=1` to block host file access and require Docker for all code execution.

Sandbox configuration:

```
docker run \
  --rm                           # Auto-cleanup
  --network=none                 # No network
  --memory=256m                  # 256MB RAM limit
  --cpus=1.0                     # 1 CPU limit
  --read-only                    # Immutable root FS
  --security-opt=no-new-privileges
  --pids-limit=50                # Process limit
  python:3.12-slim               # Whitelisted image only
```

Image whitelist: `python:3.12-slim`, `node:20-slim`, `alpine:latest`, `ruby:3.2-slim`.

### 5. Encrypted Vault

- Fernet AES-128-CBC + HMAC-SHA256 encryption
- PBKDF2 key derivation with 480,000 iterations
- Master key from `AGENT_VAULT_KEY` env var
- Fail-fast: refuses to start if secrets exist but key is missing
- Refuses to store secrets without encryption key
- Audit trail on every access
- `agent/vault/` is gitignored

### 6. API Authentication

- `POST /api/message` requires `Authorization: Bearer <key>`
- Without API keys configured, all message requests are rejected (no dev mode)
- Rate limiting: 10 requests/min per IP
- Max message length: 2000 chars
- Max body size: 8KB
- Sender name sanitized (alphanumeric + `_-.` only)

### 7. Log Redaction

All log output is processed through `redact_secrets()`. Keys matching these patterns are replaced with `***REDACTED***`:

`api_key`, `api_secret`, `password`, `token`, `secret`, `private_key`, `credential`, `auth`, `bearer`

### 8. Subprocess Safety

- No `shell=True` outside sandbox
- Work descriptions sanitized (control chars stripped, max 2000 chars)
- `--dangerously-skip-permissions` only for detected programming tasks

### 9. Finance Safety

- All expenses require human approval (propose -> approve -> complete)
- Agent cannot execute financial actions autonomously
- Budget limits checked on proposal
- No wallet access, no smart contracts, no DeFi

## Automated Security Tests

`test_security_audit.py` runs 50 tests covering:

| Category | What it checks |
|----------|---------------|
| Hardcoded secrets | Scans all .py files for API keys, tokens, passwords |
| SQL safety | No f-strings in execute(), parameterized queries only |
| No eval/exec | AST scan for eval/exec calls |
| Vault encryption | Fail-fast, PBKDF2 iterations >= 100K |
| Sandbox isolation | Image whitelist, Docker security flags |
| API security | Auth on mutation endpoints, rate limiting, no sensitive data in public endpoints |
| Log redaction | Redaction function exists and works |
| Subprocess safety | No shell=True with user input |
| Prompt injection | 10 attack patterns blocked, 5 safe messages pass |
| Path traversal | Project root confinement |
| Env var security | .get() with safe defaults, no secrets in defaults |
| Owner enforcement | Whitelist, safe mode, check ordering |
