# Cron & Maintenance

## Background Jobs (agent/core/cron.py)

7 async loops running continuously:

| Job | Interval | What it does |
|-----|----------|-------------|
| **Health Check** | 1 hour | Monitors CPU, RAM. Alerts on critical state via Telegram |
| **Memory Maintenance** | 6 hours | Applies decay (rate 0.005). Cleans low-importance memories |
| **Morning Report** | Daily ~8:00 UTC | Telegram report: health, memory stats, queued tasks |
| **Task Review** | 4 hours | Alerts if >10 tasks queued (backlog warning) |
| **Server Maintenance** | 3 hours | Kills stale processes, cleans cache (__pycache__, .pytest_cache) |
| **Memory Consolidation** | 2 hours | Episodic -> semantic/procedural. Deduplication |
| **Dead Man Switch** | 12 hours | Stale proposals: 3d warning, 7d escalation, 14d auto-cancel |

## Server Maintenance (agent/core/maintenance.py)

| Method | What it does |
|--------|-------------|
| `find_and_kill_stale_processes()` | Kills stuck "claude" processes after 2 hours |
| `clean_cache_and_temp()` | Removes `__pycache__`, `.pytest_cache`, `.mypy_cache` |
| `check_disk_health()` | Warns >80%, critical >90% |
| `check_memory_health()` | RAM + swap monitoring |
| `check_own_service()` | Agent PID, memory, CPU, threads, uptime |
| `check_network()` | Pings 8.8.8.8, tests GitHub/Telegram API |
| `run_full_maintenance()` | All of above, returns JSON report |

## Tunnel Watchdog (scripts/tunnel-watchdog.sh)

Crontab: every 2 minutes.

1. Checks if `cloudflared` is running
2. If dead: starts new tunnel
3. Health-checks tunnel URL
4. If URL dead: restarts tunnel
5. Sends new URL to Telegram

## Memory Consolidation Flow

```
EPISODIC memories (raw events)
    |
Pattern detection:
  - user_preference -> SEMANTIC
  - skill_learned -> PROCEDURAL
  - system_fact -> SEMANTIC
  - error_pattern -> PROCEDURAL
  - workflow -> PROCEDURAL
    |
Deduplication (remove near-duplicates)
    |
Decay (reduce importance of old, unaccessed memories)
    |
Delete (importance < threshold)
```
