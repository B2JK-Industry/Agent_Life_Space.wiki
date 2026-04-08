# Releases

The canonical release index is the [GitHub Releases page](https://github.com/B2JK-Industry/Agent_Life_Space/releases). Every release has a tag, full notes, and a downloadable archive.

For the per-release breakdown of what changed and why, the source of truth is [`CHANGELOG.md`](https://github.com/B2JK-Industry/Agent_Life_Space/blob/main/CHANGELOG.md). It follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/).

> **Why this page is short.** We used to maintain a separate wiki page per release. That meant 17 stale wiki pages last updated when v1.15.0 shipped, while the real release notes lived in `CHANGELOG.md` and on GitHub Releases. As of v1.35.0 the wiki only links to those canonical sources — no copies, no drift.

---

## Latest

**[v1.35.0](https://github.com/B2JK-Industry/Agent_Life_Space/releases/tag/v1.35.0)** — Tiered Logging, Crash-Safe Vault, Runtime LLM Control (2026-04-08)

- Vault single-file v2 format with embedded random salt and crash-safe atomic migration
- Tiered structured logging (long-tier ~30d, short-tier ~6h) with hourly cron prune sweep and unified `*_HOURS` env contract
- Runtime LLM operator control (flip `cli` ↔ `api` per session via dashboard or `/api/operator/llm`)
- Telegram + Claude CLI fail-closed deny guard
- Headless CLI auto-approve with sandbox lockdown
- mypy 147 errors → 0 across 112 source files
- 27+ new regression tests; 1762 passed total

Full notes: [GitHub Release v1.35.0](https://github.com/B2JK-Industry/Agent_Life_Space/releases/tag/v1.35.0).

---

## Recent history

| Version | Date | Theme |
|---|---|---|
| [**v1.35.0**](https://github.com/B2JK-Industry/Agent_Life_Space/releases/tag/v1.35.0) | 2026-04-08 | Tiered logging, crash-safe vault, runtime LLM control, security hardening |
| [v1.34.0](https://github.com/B2JK-Industry/Agent_Life_Space/releases/tag/v1.34.0) | 2026-04-02 | Self-host onboarding closure (setup doctor, runtime data dir, identity config) |
| [v1.33.0](https://github.com/B2JK-Industry/Agent_Life_Space/releases/tag/v1.33.0) | 2026-04-01 | Docker-isolated build execution |
| [v1.32.0](https://github.com/B2JK-Industry/Agent_Life_Space/releases/tag/v1.32.0) | 2026-04-01 | LLM build pipeline (codegen → BuildOperation[]) |
| [v1.31.0](https://github.com/B2JK-Industry/Agent_Life_Space/releases/tag/v1.31.0) | 2026-04-01 | Runtime contract closure (auth, public API, extraction readiness) |
| [v1.30.0](https://github.com/B2JK-Industry/Agent_Life_Space/releases/tag/v1.30.0) | 2026-04-01 | Deployment contract hardening |
| [v1.29.0](https://github.com/B2JK-Industry/Agent_Life_Space/releases/tag/v1.29.0) | 2026-04-01 | Settlement workflow closure |
| [v1.28.1](https://github.com/B2JK-Industry/Agent_Life_Space/releases/tag/v1.28.1) | 2026-04-01 | Phase 4 enterprise hardening complete |
| [v1.24.1](https://github.com/B2JK-Industry/Agent_Life_Space/releases/tag/v1.24.1) | 2026-03-31 | Phase 3 complete + runtime bug fixes |
| [v1.21.1](https://github.com/B2JK-Industry/Agent_Life_Space/releases/tag/v1.21.1) | 2026-03-31 | Deployment portability + dynamic identity in consolidation |

For older versions and the full per-version diff, browse [GitHub Releases](https://github.com/B2JK-Industry/Agent_Life_Space/releases).

---

## Release cadence

- **MINOR releases** when a coherent set of operator-visible features is ready. No fixed cadence — when it's ready, it ships.
- **PATCH releases** for bug fixes and security findings. Fast turnaround, usually within days of the report.
- **MAJOR releases** would mean breaking changes. We've not had one since v1.0.

Every release goes through:

1. Feature branch off `main`.
2. PR with the full CHANGELOG entry, version bump, doc updates.
3. CI gate (ruff + mypy + 1762 tests + architecture invariants + release-readiness).
4. Codex review (automated PR review bot).
5. Squash merge.
6. Tag on the merge commit.
7. `gh release create` with the CHANGELOG body.
8. Production deploy on operator hosts.

The full pre-release checklist is in [`docs/RELEASE_CHECKLIST.md`](https://github.com/B2JK-Industry/Agent_Life_Space/blob/main/docs/RELEASE_CHECKLIST.md).

---

## Migration notes

When a release needs operator action, the CHANGELOG entry has an explicit **Migration Notes** section. We never assume operators read every line — the migration steps are called out under their own header so you can find them with one keypress.

Notable migrations:

| From → To | What you have to do |
|---|---|
| pre-1.34 → 1.34 | Setup doctor + runtime data dir adoption (auto-detected for legacy installs) |
| pre-1.35 → 1.35 | Vault auto-migrates to v2 single-file format on first boot. Add `AGENT_CLI_AUTO_APPROVE=1` for headless deployments. Switch `AGENT_LOG_LONG_RETENTION_DAYS` to `_HOURS` (deprecated env still works but emits a warning). |

---

## Backwards compatibility

We try hard not to break operators. The contract:

- **Public CLI flags** (`python -m agent --foo`) are stable across MINOR releases. Removal needs a deprecation warning + a major version bump.
- **HTTP API endpoints** (`/api/*`, `/api/operator/*`) are stable across MINOR releases. The wire format is documented in [API Reference](API-Reference) and breaking changes get a CHANGELOG callout.
- **Telegram commands** are stable. New commands get added; old ones get deprecation warnings before removal.
- **Env vars** are stable. Renames keep both names working through at least one MINOR cycle (see `AGENT_LOG_LONG_RETENTION_DAYS` → `_HOURS`).
- **Storage formats** auto-migrate. We never ask operators to manually convert SQLite tables.

If a release breaks any of these without a CHANGELOG callout, please open an issue.
