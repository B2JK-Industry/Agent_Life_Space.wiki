# Review pipeline

The review pipeline is the bounded context that takes a repo, a PR, or a release tag and produces a structured `ReviewReport` with verdict, findings, executive summary, open questions, and assumptions. Reviews are consumed by operators (Telegram, dashboard) and by external buyers (client-safe export).

Code: `agent/review/`. Tests: `tests/test_review_domain.py`, `tests/test_review_eval_*.py`.

> **Design contract.** A review is a deterministic transformation of a repo state into a structured report. Analyzers run pattern-based checks, the verifier reduces false positives, and the LLM is **only** used for the executive summary and (optionally) deeper analysis on flagged findings. Repeatable on the same input, audit-trail per step.

---

## Three job types

| Type | Input | What it produces |
|---|---|---|
| `repo_audit` | Whole repo | Structure analysis + security scan + verdict |
| `pr_review` | Repo + diff_spec | Diff analysis + security pass on changed files + reviewer handoff |
| `release_review` | Repo + release tag | Repo audit + release-specific checks (CHANGELOG presence, version consistency, ...) |

The job type is set on the `ReviewIntake` and routed inside `ReviewService.run_review()`.

---

## Lifecycle

```
operator (telegram /review, /intake review, or HTTP /api/review)
    │
    ▼
ReviewIntake (validated)
    │   ├─ repo_path  must exist and be a directory
    │   ├─ review_type ∈ {repo_audit, pr_review, release_review}
    │   ├─ diff_spec   required for pr_review
    │   ├─ focus_areas optional (security, performance, ...)
    │   └─ requester   for audit
    ▼
ReviewService.run_review()
    │
    ├─ 1. workspace setup (optional)
    │     - WorkspaceManager creates workspace_id linked to the job
    │     - graceful fallback if workspace creation fails
    │
    ├─ 2. trace start
    │     - ExecutionTrace records every step with duration
    │     - persisted alongside the report
    │
    ├─ 3. analysis phase
    │     - repo_audit:    RepoStructureAnalyzer + SecurityAnalyzer
    │     - pr_review:     DiffAnalyzer + SecurityAnalyzer (changed files only)
    │     - release_review: repo_audit + release-specific checks
    │
    ├─ 4. verifier pass
    │     - false-positive reduction
    │     - test files with mock/fake markers → severity downgraded
    │     - critical findings without evidence → confidence lowered
    │     - known-safe patterns filtered (ast.literal_eval, ...)
    │
    ├─ 5. report assembly
    │     - ReviewReport with verdict, findings, summary
    │     - executive summary may use LLM (if budget allows + operator opt-in)
    │     - open questions + assumptions captured
    │
    ├─ 6. artifact persistence
    │     - ReviewStorage saves job + every artifact
    │     - artifacts: review_report.md, finding_list.json, reviewer_handoff_pack.md
    │
    ├─ 7. delivery package (optional)
    │     - prepare bundle for handoff
    │     - awaiting_approval state
    │
    └─ 8. operator visibility
          - operator inbox surface (agent --report)
          - control plane trace (TraceRecord kind=REVIEW)
```

---

## Domain models (`agent/review/models.py`)

| Model | Purpose |
|---|---|
| `ReviewJob` | Full lifecycle (created → validating → analyzing → verifying → completed) |
| `ReviewIntake` | Validated input |
| `ReviewFinding` | Severity, file refs, evidence, recommendation, confidence |
| `ReviewReport` | Executive summary, findings, open questions, assumptions, verdict |
| `ReviewArtifact` | Identifiable, timestamped, traceable to job, exportable |
| `ExecutionTrace` | Audit record per analysis step with duration |
| `ReviewVerdict` | `pass`, `pass_with_findings`, `fail`, `blocked` |

Severity ladder: `low`, `medium`, `high`, `critical`. Each finding carries:

- `id` (stable, used for cross-references)
- `severity`
- `category` (security, correctness, design, performance, ...)
- `title` (one sentence)
- `description` (full prose)
- `file_refs` (list of `FileRef(path, line_start, line_end)`)
- `evidence` (snippet or hash that anchors the claim)
- `recommendation` (what to do about it)
- `confidence` (0.0 - 1.0; verifier may downgrade)

---

## Analyzers (`agent/review/analyzers.py`)

### `RepoStructureAnalyzer`

| Check | What it inspects |
|---|---|
| File counts | Total Python/JS/TS/Rust/Go files |
| Languages | Detected by extension |
| Size | LOC, file size, largest file |
| Tests | Presence of `tests/`, `test_*.py`, `*_test.py` |
| CI | `.github/workflows/`, `.gitlab-ci.yml`, `azure-pipelines.yml`, ... |
| README | Presence + length + headings |
| License | Presence of LICENSE |
| Dependencies | `pyproject.toml`, `requirements.txt`, `package.json`, `Cargo.toml`, ... |

Outcomes feed into the structure section of the report and can become findings (e.g. "no LICENSE file" → low severity).

### `SecurityAnalyzer`

Pattern-based scan over Python sources:

| Pattern | Severity |
|---|---|
| Hardcoded secrets (`AKIA[0-9A-Z]{16}`, `sk-ant-[A-Za-z0-9-_]+`, `xox[bp]-`, ...) | critical |
| `eval(...)` / `exec(...)` | high |
| `subprocess.run(..., shell=True)` | high (medium with `shlex.quote`) |
| `pickle.load`, `pickle.loads`, `marshal.loads` | high |
| `yaml.load(..., Loader=yaml.Loader)` (no `SafeLoader`) | high |
| Unsafe deserialization patterns | high |

Findings include the file path, line number, the matched snippet (truncated), and a fix recommendation.

### `DiffAnalyzer`

For PR reviews. Parses git diff output:

- Categorizes changes: added/removed/modified file count, total +/- lines
- Flags **security-relevant** files (anything matching `auth`, `crypto`, `vault`, `password`, `token`, `secret`, `oauth`, `permission`, `policy`)
- Hands the changed files to `SecurityAnalyzer` for a focused security pass

The diff parser is intentionally simple. It does not run a full AST diff — that's outside scope.

---

## Verifier (`agent/review/verifier.py`)

The verifier is a deterministic post-processor that reduces noise:

| Rule | Effect |
|---|---|
| Test file (`test_*.py`, `tests/`) with mock markers (`mock`, `fake`, `stub`) | Severity downgraded one notch (critical → high → medium → low) |
| Critical finding with no `evidence` field | Confidence lowered to ≤ 0.5 |
| Known-safe pattern (`ast.literal_eval`) | Removed entirely |
| Duplicate finding (same `file_path:line + pattern`) | Deduplicated |
| Finding in `vendor/`, `node_modules/`, `.venv/`, `dist/` | Removed (third-party code) |

The verifier runs after every analyzer pass. It is the difference between a noisy first draft and a useful operator-facing report.

---

## Quality gate (`agent/review/quality.py`)

Golden case evaluation against a fixed test corpus:

```bash
.venv/bin/python -m agent --review-quality-eval --review-quality-release-label v1.35.0
```

Output:

```json
{
  "release_label": "v1.35.0",
  "total_cases": 3,
  "exact_match_rate": 1.0,
  "verdict_accuracy": 1.0,
  "count_accuracy": 1.0,
  "title_accuracy": 1.0,
  "false_positive_cases": 0,
  "false_negative_cases": 0,
  "trend": {
    "has_baseline": true,
    "previous_release_label": "v1.34.0",
    "regression_detected": false,
    "summary": "Golden review quality is stable or improved versus the previous baseline."
  }
}
```

The release-readiness gate (`agent --release-readiness`) blocks release if:

- exact match rate drops below the golden threshold
- verdict accuracy drops
- false positives increase
- regression is detected against the previous baseline

Tested in `tests/test_review_eval_golden.py` and `tests/test_review_eval_smoke.py`.

---

## Reviewer handoff artifact

Beyond the structured `ReviewReport`, the pipeline produces a **reviewer handoff pack** — a markdown file designed to be copy-pasted into a PR comment or a Linear/Jira ticket. It includes:

1. Executive summary (3-5 sentences)
2. Findings table sorted by severity
3. Per-finding detail blocks with file refs, evidence, recommendation
4. Open questions for the requester
5. Assumptions made by the reviewer
6. Verdict + next steps

The handoff pack is rendered inside `ReviewService` and persisted as `ReviewArtifact(kind=REVIEWER_HANDOFF_PACK)`.

---

## Evidence export (`agent/control/evidence_export.py`)

Two modes:

| Mode | Includes |
|---|---|
| `internal` | Full report + traces + workspace metadata + raw analyzer output + cost ledger |
| `client_safe` | Redacted: paths replaced with relative slugs, hostnames stripped, secrets masked, internal IDs replaced with stable hashes |

CLI:

```bash
.venv/bin/python -m agent --export-evidence-job <job_id>                            # internal
.venv/bin/python -m agent --export-evidence-job <job_id> --export-evidence-mode client_safe
```

The redaction logic is in `agent/review/redaction.py`. It uses `agent.core.identity.get_agent_identity()` to discover what to strip dynamically — no hardcoded operator names or paths. Every redaction is logged so auditors can see what was hidden.

---

## Storage layout (`agent/review/storage.py`)

Same shape as build storage:

```sql
CREATE TABLE review_jobs (
    id TEXT PRIMARY KEY,
    data TEXT NOT NULL,
    status TEXT NOT NULL,
    job_type TEXT NOT NULL,
    created_at TEXT NOT NULL
);

CREATE TABLE review_artifacts (
    id TEXT PRIMARY KEY,
    job_id TEXT NOT NULL,
    artifact_type TEXT NOT NULL,
    content TEXT NOT NULL,
    content_json TEXT DEFAULT '',
    format TEXT DEFAULT 'markdown',
    created_at TEXT NOT NULL,
    FOREIGN KEY (job_id) REFERENCES review_jobs(id)
);
```

Same SQL injection guard as `BuildStorage`: whitelist for table names, identifier regex for columns, escape on default literals.

---

## Operator surface

| Channel | Command | What |
|---|---|---|
| Telegram | `/review <path>` | Quick repo audit on a directory |
| Telegram | `/intake review <description>` | Unified intake (qualify → preview → submit) |
| Telegram | `/jobs` | List recent review jobs |
| HTTP | `POST /api/review` | Direct review with full intake fields |
| HTTP | `POST /api/operator/intake` | Same as `/intake review` |
| HTTP | `GET /api/operator/jobs` | List jobs |
| CLI | `python -m agent --review-repo . --review-type repo_audit` | Direct invocation |
| CLI | `python -m agent --export-evidence-job <id> --export-evidence-mode client_safe` | Client-safe bundle |
| CLI | `python -m agent --review-quality-eval --review-quality-release-label vX.Y.Z` | Golden case evaluation |
| Dashboard | Reviews panel | Job listing, finding browser, evidence export |

---

## Channel integration

The `/review` Telegram command is a thin display adapter:

```python
async def _cmd_review(self, args: str) -> str:
    # 1. Parse args → ReviewIntake
    # 2. agent.review.run_review(intake) → ReviewReport
    # 3. Render the report as Telegram-friendly markdown (4096 char chunks)
    # 4. Return
```

It does **not** contain business logic. The previous version had inline `Programmer.review_file()` calls embedded in the handler — that's been removed. The handler is now a pure adapter.

---

## Things the review pipeline does NOT do

- **It doesn't fix anything.** Reviews are read-only on the input repo. To apply fixes, follow up with a [build pipeline](Build-Pipeline) job.
- **It doesn't replace human review for shipping.** The verdict is a recommendation. The operator approves the delivery package before anything goes out.
- **It doesn't run security tools that need network.** Bandit, Snyk, Trivy, etc. are not in scope. The built-in `SecurityAnalyzer` is intentionally limited to deterministic patterns; it's a first-pass filter, not a substitute for a SAST suite.
- **It doesn't talk to the LLM unless asked.** Pattern analyzers run without any LLM call. The executive summary is the only LLM-touched part, and it's optional.
- **It doesn't blindly trust the analyzers.** Every finding goes through the verifier pass, and the operator sees confidence + evidence for each one.
