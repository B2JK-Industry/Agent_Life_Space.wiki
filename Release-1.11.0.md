# Release 1.11.0

Phase 2 structured acceptance release.

## GitHub

- PR: [#69](https://github.com/B2JK-Industry/Agent_Life_Space/pull/69)
- Merge commit: `5a84b84682e3054b0a2dd5dbfe741d38f5b1c941`
- Release tag: [`v1.11.0`](https://github.com/B2JK-Industry/Agent_Life_Space/releases/tag/v1.11.0)

## Highlights

- builder acceptance criteria now support structured metadata instead of only
  lightweight strings
- CLI and unified intake can load acceptance criteria from JSON and preserve
  them through planner output and builder handoff
- planner output now exposes acceptance-summary metadata with required,
  optional, structured, evaluator, and kind breakdown before execution starts
- deterministic acceptance evaluation now covers structured workspace text and
  JSON checks, change-set path/count/docs checks, explicit verification-kind
  targeting, and structured review thresholds
- strategy docs and backlog state are updated for the larger Phase 2
  structured-acceptance slice

## Verification

- `.venv/bin/ruff check .`
- `.venv/bin/pytest -q` -> `1303 passed, 4 skipped`
- `.venv/bin/pytest tests/test_build_domain.py tests/test_control_plane_jobs.py -q` -> `103 passed`
- `PATH="$PWD/.tools/node-v24.14.0-darwin-arm64/bin:$PATH" npm run typecheck`
