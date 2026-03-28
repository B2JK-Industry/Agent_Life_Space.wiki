# Release 1.10.0

Phase 2 builder execution release.

## Highlights

- Builder now supports a bounded local implementation engine for explicit
  structured workspace mutations, with deterministic `write_file`,
  `append_text`, `replace_text`, and `json_set` operations.
- CLI and unified operator intake can now carry structured implementation
  plans into the shared builder runtime through `--build-plan-file` and
  `--intake-plan-file`.
- Build jobs now persist implementation mode plus per-operation execution
  results, and those summaries flow into delivery bundles and product-job
  metadata for operator handoff and recovery.
- Strategy docs and backlog now reflect this larger Phase 2 builder execution
  slice and move the next backlog back toward deeper builder work.

## Verification

- `.venv/bin/ruff check .`
- `.venv/bin/pytest -q` -> `1297 passed, 4 skipped`
- `PATH="$PWD/.tools/node-v24.14.0-darwin-arm64/bin:$PATH" npm run typecheck`

## PR / Release

- PR: `#68`
- Merge commit: `f5f718b`
- GitHub Release: `v1.10.0`
