# Release 1.8.1

`v1.8.1` is the phase 1 delivery closure release.
It closes the biggest remaining reviewer-side handoff and evidence-packaging
gaps without pretending that builder or live operator UI work is done.

## Highlights

- review delivery now assembles into the shared `DeliveryPackage` /
  `DeliveryRecord` lifecycle instead of staying on a parallel review-only path
- review delivery approval now carries explicit bundle and workspace linkage
  and supports an explicit post-approval handoff step
- retained artifacts now support an explicit prune workflow through the control
  plane, orchestrator, and CLI
- evidence export now supports a client-safe review mode that reuses review
  redaction while packaging approvals, delivery state, and artifact
  traceability
- operator report now surfaces approval backlog detail and retention posture,
  including expired and pruned retained-artifact counts
- strategy, docs, and backlog state are updated to match the closure slice on
  `main`

## Verification

- `.venv/bin/ruff check .` -> OK
- `.venv/bin/pytest -q` -> `1280 passed, 4 skipped`
- `.venv/bin/pytest tests/test_review_domain.py tests/test_control_plane.py tests/test_control_plane_jobs.py -q`
  -> `134 passed`
- `PATH="$PWD/.tools/node-v24.14.0-darwin-arm64/bin:$PATH" npm run typecheck`
  -> OK
- GitHub PR checks for the release PR passed before merge

## Smoke Coverage

- `python -m agent --intake-repo ... --intake-work-type review`
- `python -m agent --export-evidence-job ... --export-evidence-mode client_safe`
- `python -m agent --report`
- `python -m agent --prune-expired-retained-artifacts`

These release smokes confirmed the shared review delivery record, client-safe
evidence export bundle, operator reporting additions, and prune CLI wiring.

## Remaining Honest Gaps

- Builder execution is still placeholder-grade; there is no real code
  implementation engine yet.
- There is still no live operator backend/UI on top of the current CLI and TS
  contracts.
- Enterprise-wide client-safe packaging and external send workflows are still
  broader than the current review-focused closure slice.
