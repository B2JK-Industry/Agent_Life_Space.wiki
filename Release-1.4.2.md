# Release 1.4.2

Control-plane expansion release.

## Highlights

- `ReviewJob` now uses shared control-plane primitives directly
- shared job queries now cover build, review, task, job-runner, and agent-loop
- approval requests are persistent and queryable with job/artifact linkage
- operator-facing report/inbox exists through runtime and CLI
- unified operator intake exists for review/build routing
- builder now has a capability catalog and resumable checkpoints

## Runtime CLI Surfaces

```bash
python -m agent --report
python -m agent --build-resume <job_id>
python -m agent --intake-repo /path/to/repo --intake-preview
```

## Verification

- `ruff check .`
- `pytest -q`
- `npm run typecheck` in `operator/`

Result used for the release candidate:
- `1241 passed, 4 skipped`

## Strategic Impact

- Platform foundation moved from build/review-only convergence into shared
  build/review/operate inspection
- Operator product now has real intake/reporting foundations instead of only a
  mock shell
- Builder is still honest about its main remaining gap: implementation itself
  is still placeholder-grade
