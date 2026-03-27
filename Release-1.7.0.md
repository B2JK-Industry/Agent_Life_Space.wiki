# Release 1.7.0

`v1.7.0` is the runtime budget governance and shared review execution release.
It closes the biggest honesty gaps around review entrypoints, budget blocking,
approval-aware operator intake, and repo-local builder verification behavior.

## Highlights

- Telegram and HTTP API review entrypoints now converge on `ReviewService`,
  giving review jobs a shared runtime path, artifacts, and traces
- review execution now uses deterministic shared policies for repo and diff
  analysis, with explicit blocking when the requested source or mode is not
  allowed
- operator intake now applies live hard-cap, soft-cap, and stop-loss budget
  rules before runtime execution starts
- risky or finance-sensitive work now routes into approvals instead of silently
  running
- operator report and CLI now expose budget posture, warnings, and remaining
  envelope data
- builder verification now prefers repo-local toolchains and records explicit
  verification commands in the build plan
- build runs without explicit acceptance criteria now use verification results
  as an honest acceptance proxy instead of producing misleading acceptance
  output

## Verification

- `.venv/bin/ruff check .` -> OK
- `.venv/bin/pytest -q` -> `1273 passed, 4 skipped`
- `PATH="$PWD/.tools/node-v24.14.0-darwin-arm64/bin:$PATH" npm run typecheck`
  -> OK
- GitHub PR checks for the release PR passed before merge

## Local Smoke Status

You can already run and try the control-plane and review path locally without an
LLM:

- `python -m agent --status`
- `python -m agent --runtime-model`
- `python -m agent --report`
- operator-intake review flows that stay inside deterministic review/runtime
  handling

The review/control-plane path completed locally without tokens and persisted
plans, traces, and artifacts correctly.

Builder is improved, but not yet fully turnkey for this repository without
manual judgment. On a full build smoke against the ALS repo itself, workspace
creation and repo-local tool resolution succeeded, but the test loop still hit a
timeout and typecheck still failed in the copied workspace. That means `v1.7.0`
is good for local review/runtime testing without an LLM, but not yet a fully
green local builder demo on this repo.
