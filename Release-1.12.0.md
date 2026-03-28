# Release 1.12.0

Phase 2 verification hardening release.

## GitHub

- PR: [#70](https://github.com/B2JK-Industry/Agent_Life_Space/pull/70)
- Merge commit: `0297b9dfd598854e84597adb1cafcb7ac01bcc5e`
- Release tag: [`v1.12.0`](https://github.com/B2JK-Industry/Agent_Life_Space/releases/tag/v1.12.0)

## Highlights

- builder verification discovery now resolves test, lint, and typecheck
  commands from richer Python, Node/TS, Make, and CI signals
- verification command resolution now prefers repo-native execution surfaces,
  making builder verification more truthful for mixed repositories
- structured denial payloads now cover the remaining major social/API, web,
  tool-execution, and finance-budget boundaries
- golden review cases now pin expected clean, secret, and unsafe-pattern repo
  verdicts in CI
- runtime model now exposes the first explicit external gateway contract plus
  enterprise-oriented data-handling rules

## Verification

- `.venv/bin/ruff check .`
- `.venv/bin/pytest -q` -> `1318 passed, 4 skipped`
- `.venv/bin/pytest tests/test_build_domain.py tests/test_agent_api_review.py tests/test_tools.py tests/test_finance.py tests/test_review_eval_golden.py tests/test_web_access.py tests/test_control_plane_jobs.py -q` -> `159 passed`
- `PATH="$PWD/.tools/node-v24.14.0-darwin-arm64/bin:$PATH" npm run typecheck`
