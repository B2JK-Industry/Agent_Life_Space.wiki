# Release 1.15.0

Phase 2 closure and release-readiness release.

## What Landed

- builder bounded execution now supports deterministic `copy_file` and
  `move_file` operations
- builder acceptance and delivery handoff now expose implementation-backed
  summaries over changed operations, changed paths, operation types, and
  implementation mode
- deterministic policy helpers now cover builder guardrails, provider outcome
  classification, and release-readiness thresholds
- operator reporting now surfaces provider delivery outcomes and latest
  release-readiness posture
- deployment guidance now documents controlled local-owner,
  operator-controlled, and enterprise-hardened runtime posture

## Why This Matters

This release is the honest closure point for Builder v1 / Phase 2:
- implementation jobs exist
- capability-specific work execution exists
- workspace discipline exists
- test and review loop exists
- acceptance closure exists

What still remains beyond Phase 2:
- general code generation
- semantic requirement matching
- a live operator backend/UI
- a broader unified runtime enforcement engine

## Verification

- `./.venv/bin/ruff check .`
- `./.venv/bin/pytest -q` -> `1344 passed, 4 skipped`
- `PATH="$PWD/.tools/node-v24.14.0-darwin-arm64/bin:$PATH" npm run typecheck`
- `./.venv/bin/python -m agent --release-readiness --release-readiness-release-label v1.15.0`

## GitHub

- PR #73 — Release v1.15.0 - close Phase 2 builder v1
- PR #74 — Fix v1.15.0 changelog verification count
- Tag: `v1.15.0`
