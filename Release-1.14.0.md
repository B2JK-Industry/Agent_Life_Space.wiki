# Release 1.14.0

Phase 2 builder engine v2 and provider receipt release.

## Highlights

- Builder now supports richer deterministic mutations:
  - `insert_before_text`
  - `insert_after_text`
  - `delete_text`
  - `delete_file`
- Builder capability guardrails now validate:
  - maximum structured operation count
  - allowed operation types
  - declared `target_files` scope
- `obolos.tech` gateway routes now carry provider-specific request/receipt
  semantics instead of stopping at generic webhook-shaped handoff
- Provider fallback now also handles incomplete downstream receipts
- Gateway traces and cost entries now retain provider receipt metadata for
  audit and operator inspection

## Why This Matters

This release is a meaningful Phase 2 closure step:
- builder execution is stronger and safer
- external delivery is more production-shaped
- policy/runtime behavior is more deterministic and testable
- the next honest gap is no longer gateway basics, but semantic acceptance and
  final Phase 2 closure work

## Verification

- `./.venv/bin/ruff check .`
- `./.venv/bin/pytest -q` → `1337 passed, 4 skipped`
- `./.venv/bin/pytest tests/test_build_domain.py tests/test_gateway.py tests/test_control_plane_jobs.py -q` → `122 passed`
- `PATH="$PWD/.tools/node-v24.14.0-darwin-arm64/bin:$PATH" npm run typecheck`

## Release Artifacts

- PR: `#72`
- Merge commit: `4a8d736`
- Tag: `v1.14.0`
