# Cron & Maintenance

The agent runs background work in 12 deterministic asyncio loops that live inside the same process as everything else. There is no separate scheduler, no APScheduler, no cron daemon, no Celery worker.

Code: `agent/core/cron.py::AgentCron`. Server-side helpers in `agent/core/maintenance.py`.

> **Why no APScheduler?** Single-process determinism. Every loop is a plain `while self._running: await asyncio.sleep(...)` that you can read in 5 seconds. No magic scheduling, no DB-backed jobstores, no missed-job semantics. If a loop is buggy, it shows up in `agent-long.log` immediately.

---

## Background loops

| Loop | Interval | What it does |
|---|---|---|
| **Heartbeat** | 15 s | Watchdog tick, updates last-seen timestamp per module |
| **Health check** | 1 h | CPU, RAM, disk thresholds; alerts via Telegram on critical |
| **Memory maintenance** | 6 h | Applies decay (rate 0.005), drops low-importance memories |
| **Memory consolidation** | 2 h | Episodic → semantic/procedural, deduplication |
| **Server maintenance** | 3 h | Kill stale `claude` processes (>2 h), clean `__pycache__`, network probe |
| **Task review** | 4 h | Backlog warning if >10 tasks queued |
| **Morning report** | Daily ~08:00 UTC | Telegram report: health, memory, queued tasks, budget |
| **Dead-man switch** | 12 h | Stale proposals: 3-day warning → 7-day escalation → 14-day auto-cancel |
| **Recurring workflows** | 1 m | Schedule-based recurring jobs from `recurring_workflows.py` |
| **Settlement attention** | 5 m | Surfaces 402/top-up settlements that need operator decision |
| **Job runner sweep** | 30 s | Picks the next eligible product job from the queue, dispatches |
| **Log retention** | 1 h (after a 5 m boot delay) | `LogRetentionManager.prune_all()` — ages out files past their tier window |

Every loop is wrapped in a `try` / `except` that catches everything, logs `cron_<loop>_error` to the long-tier log, and sleeps until the next tick. A bug in one loop never kills the others.

---

## `AgentCron.start()` and `stop()`

```python
class AgentCron:
    def __init__(self, agent: AgentOrchestrator):
        self._agent = agent
        self._running = False
        self._tasks: list[asyncio.Task] = []

    async def start(self) -> None:
        if self._running:
            return
        self._running = True
        self._tasks = [
            asyncio.create_task(self._heartbeat_loop()),
            asyncio.create_task(self._health_check_loop()),
            asyncio.create_task(self._memory_maintenance_loop()),
            asyncio.create_task(self._memory_consolidation_loop()),
            asyncio.create_task(self._server_maintenance_loop()),
            asyncio.create_task(self._task_review_loop()),
            asyncio.create_task(self._morning_report_loop()),
            asyncio.create_task(self._dead_man_switch_loop()),
            asyncio.create_task(self._recurring_workflows_loop()),
            asyncio.create_task(self._settlement_attention_loop()),
            asyncio.create_task(self._job_runner_sweep_loop()),
            asyncio.create_task(self._log_retention_loop()),
        ]

    async def stop(self) -> None:
        self._running = False
        for t in self._tasks:
            t.cancel()
        if self._tasks:
            await asyncio.gather(*self._tasks, return_exceptions=True)
        self._tasks.clear()
```

`stop()` cancels every task and **awaits** the cancellations. Without the await, tests would see `Task was destroyed but it is pending!` warnings on shutdown. Tested in `tests/test_telegram_operator.py::TestAgentCronStop::test_stop_awaits_cancelled_tasks`.

---

## Log retention loop

```python
async def _log_retention_loop(self) -> None:
    """Hourly: prune log files older than the configured tier window."""
    # First sweep after 5 minutes (give the agent time to settle).
    await asyncio.sleep(300)
    while self._running:
        try:
            await self._do_log_retention_sweep()
            await asyncio.sleep(3600)  # 1 hour
        except asyncio.CancelledError:
            break
        except Exception:
            logger.exception("cron_log_retention_error")

async def _do_log_retention_sweep(self) -> None:
    from agent.logs.retention import LogRetentionManager

    log_dir = os.environ.get("AGENT_LOG_DIR", "")
    if not log_dir:
        # Same default as setup_tiered_logging in __main__.py.
        from agent.core.paths import get_project_root
        log_dir = os.path.join(get_project_root(), "agent", "logs")

    try:
        mgr = LogRetentionManager(log_dir=log_dir)
    except ValueError as e:
        logger.warning("log_retention_misconfigured", error=str(e))
        return

    results = mgr.prune_all()
    long_pruned = results["long"].pruned
    short_pruned = results["short"].pruned
    if long_pruned or short_pruned:
        logger.info(
            "cron_log_retention_pruned",
            long_pruned=long_pruned,
            long_bytes_freed=results["long"].bytes_freed,
            short_pruned=short_pruned,
            short_bytes_freed=results["short"].bytes_freed,
        )
```

`__main__.py` pins the resolved log directory into `os.environ["AGENT_LOG_DIR"]` after `setup_tiered_logging()` so the cron sweep prunes the same directory the rotating handler writes to. Before v1.35.0 this was a config drift footgun — see [Tiered logging](Logging) for the unified env contract.

---

## Memory maintenance loop

```python
async def _memory_maintenance_loop(self) -> None:
    while self._running:
        try:
            await asyncio.sleep(6 * 3600)
            await self._agent.memory.apply_decay(rate=0.005)
            await self._agent.memory.drop_below_importance(threshold=0.05)
        except Exception:
            logger.exception("cron_memory_maintenance_error")
```

Decay rate is per-tick, not per-day. Importance halves roughly every 138 ticks. Tunable in `agent/memory/store.py`.

---

## Memory consolidation loop

```python
async def _memory_consolidation_loop(self) -> None:
    while self._running:
        try:
            await asyncio.sleep(2 * 3600)
            from agent.memory.consolidation import consolidate_memories
            result = await consolidate_memories(self._agent.memory)
            logger.info("cron_consolidation_complete", **result)
        except Exception:
            logger.exception("cron_consolidation_error")
```

Pattern detection inside `consolidate_memories`:

| From | To | Trigger |
|---|---|---|
| Multiple EPISODIC entries with same `tag` and `sender` | One SEMANTIC entry | `user_preference` pattern |
| Repeated `skill_used` events with success=true | PROCEDURAL entry | `skill_learned` pattern |
| Repeated `system_observed` events | SEMANTIC entry | `system_fact` pattern |
| Recurring error patterns | PROCEDURAL entry (with avoidance hint) | `error_pattern` |
| Sequential workflow steps | PROCEDURAL entry | `workflow` |

Deduplication is hash-based on content + tags. Old originals are deleted after consolidation.

---

## Dead-man switch loop

```python
async def _dead_man_switch_loop(self) -> None:
    while self._running:
        try:
            await asyncio.sleep(12 * 3600)
            stale = await self._agent.finance.check_stale_proposals()
            for proposal in stale:
                age_days = (datetime.now(UTC) - proposal.created_at).days
                if age_days >= 14:
                    await self._agent.finance.cancel(proposal.id, reason="dead_man_switch")
                    logger.warning("finance_stale_cancelled", proposal_id=proposal.id, age_days=age_days)
                elif age_days >= 7:
                    # Telegram escalation
                    ...
                elif age_days >= 3:
                    # Telegram warning
                    ...
        except Exception:
            logger.exception("cron_dead_man_switch_error")
```

The 3 / 7 / 14-day thresholds are intentional. Most proposals get approved within hours; anything older than 14 days is almost certainly forgotten.

---

## Server maintenance (`agent/core/maintenance.py`)

Methods called from the server-maintenance loop:

| Method | What |
|---|---|
| `find_and_kill_stale_processes()` | `psutil` scan for `claude` processes older than 2 h, sends SIGTERM, then SIGKILL after 5 s |
| `clean_cache_and_temp()` | Removes `__pycache__`, `.pytest_cache`, `.mypy_cache`, `.ruff_cache` from the project tree |
| `check_disk_health()` | Warns at >80% used, critical at >90% |
| `check_memory_health()` | RAM + swap monitoring, alerts on swap thrashing |
| `check_own_service()` | The agent's own PID, RSS, CPU, thread count, uptime |
| `check_network()` | Pings 8.8.8.8, tests reachability of `github.com` and `api.telegram.org` |
| `run_full_maintenance()` | Runs all of the above and returns a JSON report |

The full maintenance report goes into the long-tier log every 3 hours. If anything is critical, the agent also sends a Telegram alert to the owner.

---

## Tunnel watchdog (external script)

`scripts/tunnel-watchdog.sh` is a small bash helper that lives outside the Python process. Suggested crontab entry:

```cron
*/2 * * * * /home/youruser/Agent_Life_Space/scripts/tunnel-watchdog.sh >> /tmp/tunnel-watchdog.log 2>&1
```

What it does:

1. Checks if `cloudflared` is running.
2. If dead: starts a new tunnel.
3. Health-checks the tunnel URL (HTTP GET).
4. If URL dead: restarts the tunnel.
5. Sends the new URL to Telegram on restart.

This is the only piece of "infrastructure" that's not in the Python process. It exists because the Cloudflare tunnel daemon is its own thing, and we want a deterministic recovery if the tunnel dies overnight.

---

## Inspecting cron behaviour

```bash
# Has the log retention sweep run recently?
grep cron_log_retention_pruned .agent_runtime/logs/long/agent-long.log | tail -5

# Has any cron loop errored?
grep cron_.*_error .agent_runtime/logs/long/agent-long.log | tail -10

# Server maintenance report
grep maintenance_complete .agent_runtime/logs/long/agent-long.log | tail -3

# Dead-man switch activity
grep finance_stale_cancelled .agent_runtime/logs/long/agent-long.log
```

If a loop hasn't logged anything in its expected interval, it's dead. Restart the agent.

---

## Scheduling-related env vars

| Env var | Default | What |
|---|---|---|
| `AGENT_HEARTBEAT_INTERVAL_S` | `15` | Heartbeat tick |
| `AGENT_LOG_LONG_RETENTION_HOURS` | `720` | Long-tier file age cap |
| `AGENT_LOG_SHORT_RETENTION_HOURS` | `6` | Short-tier file age cap |
| `AGENT_DEAD_MAN_SWITCH_DAYS` | `14` | Auto-cancel threshold for stale finance proposals |

(Most intervals are hardcoded constants today. They become env vars when an operator complains they're wrong, not preemptively.)

---

## Things cron does NOT do

- **It doesn't replace Linux cron.** The tunnel watchdog is the only non-Python piece, and it's optional.
- **It doesn't persist missed jobs.** If the agent is down for 6 hours, the next health check fires when it boots — there's no replay of the missed ticks.
- **It doesn't have job priorities.** All loops run on equal asyncio scheduling. If you need real prioritization, use the message router.
- **It doesn't expose internal scheduling state via HTTP.** You inspect cron health by reading the long-tier log.
- **It doesn't batch.** Each loop processes whatever is current at tick time. There's no "process 100 items per tick" semantics.
