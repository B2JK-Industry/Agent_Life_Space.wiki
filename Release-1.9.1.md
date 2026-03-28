# Release 1.9.1

Phase 2 acceptance clarity release.

## Highlights

- Acceptance criteria now support explicit required-vs-optional semantics and
  evaluator hints parsed from operator/CLI strings into the builder object
  model.
- Builder can now fail clearly on unmet required criteria with structured
  denial payloads and detailed unmet-required-criterion summaries.
- Build delivery summaries now expose required/optional acceptance counts plus
  blocking-vs-optional unmet criteria.
- Strategy docs and backlog now reflect this Phase 2 acceptance-clarity step
  and move the next builder slice toward richer deterministic evaluators and
  earlier acceptance structure in intake/planning.

## Verification

- `.venv/bin/ruff check .`
- `.venv/bin/pytest -q` -> `1290 passed, 4 skipped`
- `PATH="$PWD/.tools/node-v24.14.0-darwin-arm64/bin:$PATH" npm run typecheck`

## PR / Release

- PR: `#67`
- Merge commit: `e6f923f`
- GitHub Release: `v1.9.1`
