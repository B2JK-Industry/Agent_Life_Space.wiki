# Release 1.4.5

Builder delivery package and operator health release.

## What landed

- Builder now captures deterministic patch + diff artifacts by comparing the
  source repo and workspace.
- Build jobs now assemble a shared `DeliveryPackage` preview with verification,
  acceptance, review, findings, patch, diff, and workspace payloads.
- Acceptance evaluation now supports richer deterministic rules using
  post-build review verdicts plus documentation and target-file change signals.
- Approval linkage now covers jobs, artifacts, workspaces, and delivery
  bundles.
- Operator reporting now includes workspace health and worker execution
  summaries in addition to jobs, approvals, and artifacts.

## Validation

- `ruff check .`
- `pytest -q` -> `1255 passed, 4 skipped`
- `npm run typecheck` in `operator/`

## GitHub

- PR: `#59`
- Merge commit: `15f5fdd`
- Release tag: `v1.4.5`

## Remaining honest gaps

- Builder execution is still placeholder-grade; there is no real implementation
  engine yet.
- Planner output is still not durable as a first-class handoff record.
- Delivery status and handoff audit events are not yet recorded after approval.
- There is still no live operator backend/UI.
