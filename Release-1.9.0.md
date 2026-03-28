# Release 1.9.0

Phase 2 kickoff release.

## Highlights

- Build execution now resolves explicit source-aware execution policies before
  mutable workspace execution starts, records those decisions as control-plane
  traces, and blocks unsupported sources with stable deny-by-default payloads.
- Runtime model now exposes higher-level `local_owner`,
  `operator_controlled`, and `enterprise_hardened` operating profiles layered
  on top of the lower-level review/build/acquisition/export execution
  profiles.
- Builder verification now persists one suite-level verification report plus
  one per-step artifact for each executed verification step.
- Build delivery bundles now include verification artifact ids and summaries,
  plus richer acceptance handoff summaries grouped by criterion status.
- Strategy docs, backlog seed, and release metadata are updated to reflect the
  Phase 2 kickoff slice.

## Verification

- `.venv/bin/ruff check .`
- `.venv/bin/pytest -q` -> `1286 passed, 4 skipped`
- `PATH="$PWD/.tools/node-v24.14.0-darwin-arm64/bin:$PATH" npm run typecheck`

## PR / Release

- PR: `#66`
- Merge commit: `e82282c`
- GitHub Release: `v1.9.0`
