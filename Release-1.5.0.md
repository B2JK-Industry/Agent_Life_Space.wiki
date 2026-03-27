# Release 1.5.0

Durable planning and delivery lifecycle release.

## What landed

- Operator intake preview and submit now persist first-class `JobPlan` handoff
  records with stable plan IDs.
- Planning decisions now emit durable execution traces for qualification,
  budget, capability, delivery, verification discovery, and review-policy
  choices.
- Workspace records are now queryable as shared joins over jobs, artifacts,
  approvals, and delivery bundles.
- Builder verification now performs repo-aware discovery for test, lint, and
  typecheck surfaces before the workspace suite runs.
- Post-build review thresholds now use explicit deterministic review-gate
  policies instead of a single hard-coded blocking rule.
- Builder delivery now persists lifecycle state and audit events across
  prepared, awaiting approval, approved, rejected, and handed off states.
- Operator report and CLI now expose plans, traces, workspaces, deliveries,
  and explicit build handoff actions.

## Validation

- `ruff check .`
- `pytest -q` -> `1260 passed, 4 skipped`
- `npm run typecheck` in `operator/`
- GitHub PR test check passed before merge

## GitHub

- PR: `#60`
- Merge commit: `6ac7568`
- Release tag: `v1.5.0`

## Remaining honest gaps

- Builder execution is still placeholder-grade; there is no real code
  implementation engine yet.
- Planner state is durable now, but not yet a full cross-runtime execution
  history.
- Review delivery still does not share the full delivery lifecycle used by
  builder delivery.
- There is still no live operator backend/UI.
