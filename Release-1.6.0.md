# Release 1.6.0

Unified control-plane persistence and retention release.

## What landed

- Build and review jobs now persist shared `ProductJobRecord` metadata in the
  control plane, including status, timing, artifact refs, usage summary, and
  persistence policy context.
- Retained artifact records now cover build, review, trace, and
  delivery-bundle outputs with policy ids, expiry timestamps, recoverability,
  and active/expired state.
- Per-job usage, token, and cost data now land in a durable shared ledger for
  build and review jobs.
- Operator report and CLI now expose persisted jobs, retained artifacts,
  cost-ledger entries, and recorded-cost totals.
- Shared policy now covers deterministic job persistence, artifact retention,
  delivery, review-gate, and external gateway defaults.

## Validation

- `ruff check .`
- `pytest -q` -> `1262 passed, 4 skipped`
- `npm run typecheck` in `operator/`
- GitHub PR `#61` CI workflow passed before merge

## GitHub

- PR: `#61`
- Merge commit: `4e30828`
- Release tag: `v1.6.0`

## Remaining honest gaps

- Builder execution is still placeholder-grade; there is no real code
  implementation engine yet.
- Artifact retention is modeled and queryable, but not yet enforced through
  pruning, archival, or compaction workflows.
- Cost ledger foundations now exist, but hard/soft budget enforcement and
  operator margin hints are still missing.
- There is still no live operator backend/UI.
