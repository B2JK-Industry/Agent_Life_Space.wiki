# Troubleshooting

Common failure modes and how to recover. If your problem isn't here, check the long-tier log first (`grep ERROR .agent_runtime/logs/long/agent-long.log`), then open a GitHub issue.

> **Order of operations.** Setup doctor → status → health → long log → short log → systemd journal. Most issues are config or environment, not code.

---

## Boot fails

### `RuntimeError: AGENT_VAULT_KEY not set but encrypted secrets exist`

The vault file `agent/vault/secrets.enc` exists but `AGENT_VAULT_KEY` is missing or empty.

**Recovery:**

1. Restore the master key from your password manager into `.env`
2. If you really lost the key, see [Vault → Recovering from a corrupted vault](Vault#recovering-from-a-corrupted-vault). The data is unrecoverable without the key.

```bash
nano .env
# Add: AGENT_VAULT_KEY=<your-key>
sudo systemctl restart agent-life-space
```

### `RuntimeError: Agent already running (PID 1234)`

Another instance is already running, or a stale PID file is left over.

**Recovery:**

```bash
# Is the PID actually a running agent process?
ps -p 1234 -o pid,cmd
ps aux | grep "python -m agent"

# If yes — there's a real second instance. Stop one of them.
sudo systemctl stop agent-life-space

# If no — the PID file is stale. Remove it.
rm /tmp/agent-life-space.pid   # or wherever AGENT_PIDFILE_PATH points
sudo systemctl restart agent-life-space
```

### `error: pip not found` / `ModuleNotFoundError: agent`

The virtualenv isn't activated or the project isn't installed in editable mode.

```bash
cd ~/Agent_Life_Space
source .venv/bin/activate
pip install -e .
.venv/bin/python -m agent --setup-doctor
```

### `Address already in use: 0.0.0.0:8420`

Another process is bound to the agent API port.

```bash
# Find the offender
sudo ss -lntp | grep 8420
# Kill it, or pick a different port
echo 'AGENT_API_BIND=127.0.0.1:8421' >> .env
```

---

## Telegram doesn't respond

### Bot is silent — no error in logs

```bash
# 1. Is the bot token correct?
curl "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/getMe"
# Should return {"ok":true,"result":{...}}

# 2. Is the user ID whitelisted?
echo $TELEGRAM_USER_ID
# Should match the numeric ID Telegram shows in @userinfobot

# 3. Is the agent actually polling?
grep telegram_poll_tick .agent_runtime/logs/short/agent-short.log | tail -5
# Should show recent timestamps

# 4. Is the LLM detached?
.venv/bin/python -m agent --llm-runtime-status
# enabled should be true
```

### "Unauthorized. This bot only responds to its owner."

You're sending from an account whose Telegram user ID is not in `TELEGRAM_USER_ID`. Either fix the env var or send from the right account.

If you have multiple owners:

```bash
TELEGRAM_USER_ID=12345,67890,11223
```

### Bot responds in groups but not in private

Group messages need an explicit `@botname` mention or a reply-to-bot. Private messages don't. Check `agent/social/telegram_handler.py::handle` if the behaviour is the other way around.

### Programming task hangs forever

This is the [Telegram + Claude CLI deny guard](Security#5-telegram--claude-cli-deny-guard) firing — but only on v1.35.0+. Older versions actually hang because the CLI tries to ask for an interactive permission.

**Recovery on old versions:**

```bash
# Switch to API backend (immediate, no restart)
.venv/bin/python -m agent --llm-runtime-enable --llm-runtime-backend api --llm-runtime-provider anthropic
```

**Permanent fix:** upgrade to v1.35.0+. The brain catches the unsafe combo and returns a deterministic operator message.

---

## LLM errors

### "LLM live probe failed: [Errno 2] No such file or directory: '...claude'"

The Claude Code CLI is not installed or not in PATH.

**Recovery:**

- **On a server**: install the CLI (`curl ... | sh`), or switch to the API backend:
  ```bash
  .venv/bin/python -m agent --llm-runtime-enable --llm-runtime-backend api --llm-runtime-provider anthropic
  ```
- **On CI**: set `AGENT_RELEASE_READINESS_SKIP_LLM_PROBE=1` so the gate doesn't try to spawn the CLI binary.

### "Claude CLI hangs waiting for permission"

You're on a daemon host and `AGENT_CLI_AUTO_APPROVE` is not set. Add it:

```bash
echo 'AGENT_CLI_AUTO_APPROVE=1' >> .env
sudo systemctl restart agent-life-space
```

The CLI provider will pass `--dangerously-skip-permissions` automatically. Sandbox isolation is preserved by passing `--disallowed-tools "Bash,Edit,Write,NotebookEdit"` so the LLM can read but not mutate the host.

### "ANTHROPIC_API_KEY is missing"

You're on the API backend with `LLM_PROVIDER=anthropic` but the key is empty.

```bash
nano .env
# Add: ANTHROPIC_API_KEY=sk-ant-...
sudo systemctl restart agent-life-space
```

Or switch to CLI backend:

```bash
.venv/bin/python -m agent --llm-runtime-enable --llm-runtime-backend cli
```

### "LLM runtime is detached by operator"

You (or the dashboard, or `--llm-runtime-disable`) detached the runtime. Re-enable:

```bash
.venv/bin/python -m agent --llm-runtime-enable --llm-runtime-backend cli   # or api
```

---

## Vault errors

### `VaultDecryptionError: Vault decryption failed (wrong master key or corrupted secrets.enc)`

The master key in `.env` does not match the key the vault was encrypted with.

**Recovery:**

```bash
# 1. Compare fingerprints
echo -n "$AGENT_VAULT_KEY" | sha256sum | cut -c1-16
# Compare against what your password manager shows

# 2. If wrong, fix .env
nano .env
sudo systemctl restart agent-life-space

# 3. If you really lost the key — see Vault page
```

**You will not lose data** as long as you don't delete `secrets.enc`. Wrong-key writes raise `VaultDecryptionError` and never touch the file. Reads return `None` so the agent boots.

### `vault_v2_truncated`

The `secrets.enc` file is shorter than the v2 header expects (corruption).

**Recovery:**

1. Restore from backup (`/backup/agent-YYYYMMDD.tar.gz` if you have one)
2. If no backup, the secrets are lost. Initialize a fresh vault and re-add every secret manually.

```bash
mv agent/vault/secrets.enc agent/vault/secrets.enc.broken
sudo systemctl restart agent-life-space
# Then re-add each secret via the Python REPL — see Operator Handbook
```

---

## Disk / state issues

### Disk filling up

```bash
du -sh .agent_runtime/* | sort -rh | head -10
```

Most likely culprits:

| Path | Cause | Fix |
|---|---|---|
| `.agent_runtime/logs/long/` | Long retention too high or cron loop dead | Lower `AGENT_LOG_LONG_RETENTION_HOURS` and restart |
| `.agent_runtime/logs/short/` | Cron prune sweep not running | `grep cron_log_retention .agent_runtime/logs/long/agent-long.log` — should show hourly entries |
| `.agent_runtime/build/builds.db` | Many large build artifacts | `python -m agent --prune-expired-retained-artifacts` |
| `workspaces/` | Old workspaces not cleaned | `python -m agent --list-workspaces` then manually remove old ones |

### "WorkspaceManager: cannot recover workspace"

A workspace was orphaned (the entry exists in `workspaces.db` but the directory is gone or unreadable).

```bash
# List the orphans
.venv/bin/python -m agent --list-workspaces | jq '.[] | select(.recovered==false)'

# Manually mark them as deleted (no API for this — use the Python REPL)
python3 -c "
from agent.work.workspace import WorkspaceManager
from agent.core.paths import get_project_root
m = WorkspaceManager(root=str(get_project_root()) + '/workspaces')
m.cleanup_expired()
"
```

---

## Logging issues

### Long-tier log is empty

`setup_tiered_logging()` may have failed silently at boot. Check:

```bash
grep logging_tiered_enabled .agent_runtime/logs/long/agent-long.log
grep logging_tiered_setup_failed .agent_runtime/logs/long/agent-long.log
```

If you see `logging_tiered_setup_failed`, the env var or directory is wrong. Run:

```bash
.venv/bin/python -m agent --setup-doctor | jq .logs
```

### Short-tier log is huge (gigabytes)

The cron prune sweep isn't running. Check:

```bash
grep cron_log_retention_pruned .agent_runtime/logs/long/agent-long.log | tail -10
# Should show hourly entries with bytes_freed > 0
```

If empty, the cron loop is dead. Restart:

```bash
sudo systemctl restart agent-life-space
```

If it still doesn't run, check the cron loop's crash log:

```bash
grep cron_log_retention_error .agent_runtime/logs/long/agent-long.log | tail -10
```

### Logs go to stdout, not files

You're on a version where `setup_tiered_logging()` didn't switch structlog to the stdlib factory (pre-v1.35.0). Upgrade.

---

## Approval queue stuck

### "Build job is BLOCKED, waiting for approval"

```bash
# 1. List pending approvals
.venv/bin/python -m agent --report | jq .inbox.pending_approvals

# 2. Approve (via Telegram, dashboard, or curl)
curl -X POST -H "Authorization: Bearer $AGENT_API_KEY" \
  http://localhost:8420/api/operator/deliveries/<id>/approve

# Or via Telegram:
# /deliver <job_id> approve
```

### "Approval expired"

Dead-man-switch auto-cancels stale proposals after 14 days. They cannot be re-approved — the operator has to re-create the request.

```bash
# Check the long log for the auto-cancel event
grep finance_stale_cancelled .agent_runtime/logs/long/agent-long.log | tail -5
```

---

## CI failures

### "Test count below 1300"

You either deleted tests or pytest didn't actually run them.

```bash
.venv/bin/python -m pytest tests/ --collect-only -q | tail -5
# Should print "1762 tests collected" or similar
```

If lower, find out which test files were removed in the recent commits:

```bash
git diff HEAD~5..HEAD -- tests/
```

### "ruff check failed"

```bash
.venv/bin/python -m ruff check agent tests
# Read the error, fix it, or auto-fix:
.venv/bin/python -m ruff check agent tests --fix
```

### "mypy check failed"

```bash
.venv/bin/python -m mypy agent --ignore-missing-imports
# Read the error and fix the type annotations
```

If a third-party library has no stubs, add it to `pyproject.toml`:

```toml
[[tool.mypy.overrides]]
module = ["new_lib", "new_lib.*"]
ignore_missing_imports = true
```

### "Release readiness gate failed: LLM live probe failed"

The CI runner doesn't have the Claude CLI installed. This is expected. Set:

```yaml
- name: Release readiness gate
  env:
    AGENT_RELEASE_READINESS_SKIP_LLM_PROBE: "1"
  run: python -m agent --release-readiness ...
```

This is already the default in `.github/workflows/ci.yml` from v1.35.0.

---

## Finance issues

### "All proposals are blocked by hard cap"

```bash
# Check current spend
.venv/bin/python -m agent --report | jq .budget

# If hit, wait until midnight UTC for daily reset
# Or override the cap (requires editing budget_policy.py — not recommended)
```

### "Concurrent approve raises 'cannot approve'"

This is the [finance per-tx asyncio.Lock](Security#layered-controls) doing its job. The second concurrent `approve()` on the same `tx_id` is rejected by design.

```bash
# Check the long log
grep "finance_approve_race" .agent_runtime/logs/long/agent-long.log | tail -5
```

If you see this, somebody is double-approving. That's a control plane bug, not a finance bug.

---

## Getting help

If none of the above worked:

1. Run `python -m agent --setup-doctor > /tmp/doctor.json` and attach the output (after redacting secrets).
2. Paste the last 100 lines of `agent-long.log` (`tail -100 .agent_runtime/logs/long/agent-long.log | jq .`).
3. Open a [GitHub issue](https://github.com/B2JK-Industry/Agent_Life_Space/issues/new) with:
   - Version (`python -c "import agent; print(agent.__version__)"`)
   - OS + Python version
   - The setup doctor output
   - The log tail
   - What you tried

We don't ship telemetry. If you don't tell us, we don't know.
