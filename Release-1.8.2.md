# Release 1.8.2

`v1.8.2` is the phase 1 final closure release.
It closes the last honest reviewer-side handoff and regression-discipline gaps
without pretending that builder execution or live operator UI work is done.

## Highlights

- review delivery now emits dedicated operator-summary and copy-paste-ready PR
  comment artifacts as first-class review outputs
- those handoff summary artifacts are now reused in client-safe evidence
  export, so operator/client packaging stays cleaner and less ad-hoc
- structured denial payloads now cover tool policy, operator intake,
  build/review delivery, evidence export, and blocked-job reporting detail
- CI now runs a dedicated reviewer handoff smoke suite
- strategy, backlog, docs, and release notes are aligned to the phase-1 final
  closure slice on `main`

## Verification

- `.venv/bin/ruff check .` -> OK
- `.venv/bin/pytest -q` -> `1285 passed, 4 skipped`
- `.venv/bin/pytest tests/test_review_eval_smoke.py tests/test_review_domain.py tests/test_control_plane_jobs.py tests/test_tools.py -q`
  -> `147 passed`
- `PATH="$PWD/.tools/node-v24.14.0-darwin-arm64/bin:$PATH" npm run typecheck`
  -> OK
- GitHub PR checks for the release PR passed before merge

## Smoke Coverage

- `python -m agent --report`
- `python -m agent --export-evidence-job ... --export-evidence-mode client_safe`
- `pytest tests/test_review_eval_smoke.py -q`

These checks confirmed the new handoff artifacts, the client-safe export reuse,
the structured denial surfaces, and the CI gate wiring.

## Remaining Honest Gaps

- Builder execution is still placeholder-grade; there is no real implementation
  engine yet.
- There is still no live operator backend/UI on top of the current CLI and TS
  contracts.
- Broader runtime policy unification and enterprise environment-profile
  modeling still remain open beyond this reviewer-closure slice.
