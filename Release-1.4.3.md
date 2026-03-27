# Release 1.4.3

Runtime model and artifact planning release.

## Highlights

- explicit runtime coexistence rules via `RuntimeModelService`
- shared artifact query/recovery across build and review
- `JobPlan` preview/submit output for unified operator intake
- operator report now includes recent artifacts
- release workflow validated through a GitHub-generated verified merge commit

## What Changed

### Platform / Control Plane

- `BuildJob` and `ReviewJob` remain canonical product-job records
- `Task` is now documented as planning state, not a competing product job
- `JobRunner` is documented as infrastructure execution, not product semantics
- `AgentLoop` is documented as an ephemeral conversational queue
- `ArtifactQueryService` now exposes shared build/review artifact list/get
  recovery
- artifact storage now preserves `format` metadata for recovery-safe reload

### Operator

- unified intake preview now returns qualification plus a structured `JobPlan`
- submit flow echoes the same planner shape
- CLI gained:
  - `python -m agent --runtime-model`
  - `python -m agent --list-artifacts`
  - `python -m agent --artifact-id ...`
- operator report now includes recent artifacts in addition to jobs and
  approvals

### Strategy

- `T1-E1-S5` closed for phase
- `T1-E2-S5` closed for phase
- `T4-E2-S1` moved to mostly complete
- next queue now focuses on planner deepening, richer patch artifacts, and
  stronger acceptance evaluators

## Verification

- `.venv/bin/ruff check .`
- `.venv/bin/pytest -q` → `1248 passed, 4 skipped`
- `PATH="$PWD/.tools/node-v24.14.0-darwin-arm64/bin:$PATH" npm run typecheck`

## Current Gaps

- builder execution is still placeholder-grade
- planner budgets are heuristic, not policy-backed
- operator UI and durable planner handoff state are still missing
- workspace/worker health is not yet surfaced deeply enough
