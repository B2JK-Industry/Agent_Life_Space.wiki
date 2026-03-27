# Release 1.4.4

Planner qualification and phase routing release.

## Highlights

- unified operator intake now resolves scope signals, risk factors, and a
  policy-backed budget envelope using `BudgetPolicy` plus live finance budget
  state when available
- `JobPlan` now exposes explicit qualify/review/build/verify/deliver phases in
  preview and submit flows
- planner output now assigns concrete build catalog capabilities plus planner
  profiles and structured budget metadata
- planner-selected build capability ids now flow into `BuildIntake`

## Verification

- `.venv/bin/ruff check .`
- `.venv/bin/pytest -q` → `1251 passed, 4 skipped`
- `PATH="$PWD/.tools/node-v24.14.0-darwin-arm64/bin:$PATH" npm run typecheck`

## Why it matters

This release turns operator planning from a thin route decision into a more
honest execution preview. The planner now says what phase the system expects to
run, which capability/profile it intends to use, what risk factors it sees, and
how the request fits within the current budget policy envelope.
