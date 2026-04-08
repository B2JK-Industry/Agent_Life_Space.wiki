# Skills & Knowledge

The agent has two related but distinct stores: **skills** (verbs — things it knows how to do) and **knowledge** (nouns — things it knows about). Skills evolve through the [learning system](Architecture#9-layer-brain-pipeline). Knowledge is operator-curated markdown files indexed for RAG.

Code: `agent/brain/skills.py`, `agent/brain/knowledge.py`, `agent/brain/learning.py`. Storage: `agent/brain/skills.json` + `agent/brain/knowledge/*.md`.

---

## Skills (`agent/brain/skills.json`)

Each skill has:

- **id**: stable identifier (`curl`, `pytest`, `git_status`, ...)
- **description**: one-sentence summary
- **confidence**: 0.0 — 1.0, learned over time from outcomes
- **mastery**: derived bucket (`unknown` < 0.3, `learning` 0.3 — 0.85, `learned` 0.85 — 0.95, `mastered` 0.95 +)
- **last_test_result**: `success` / `failure` / `untested`
- **failure_history**: bounded list of recent error patterns

The learning loop (`agent/brain/learning.py::Learning.process_outcome`) bumps confidence on success and decrements on failure. Skills below 0.3 are flagged as `unknown` and the agent will not assert it can do them — it will say "I haven't tried this before" instead of guessing.

### Example skills (current `skills.json`)

| Mastery | Skills |
|---|---|
| **Mastered (≥ 0.95)** | `curl`, `file_read`, `github_api`, `github_create_issue`, `web_scraping`, `python_run` |
| **Learned (0.85 — 0.94)** | `docker_run`, `file_write`, `git_status`, `pytest`, `system_health`, `task_create`, `telegram_send` |
| **Learning (0.3 — 0.84)** | discovered through use; promoted on consistent success |
| **Unknown (< 0.3)** | candidates the operator added but the agent hasn't tried |

The list grows on its own. When the agent successfully does something it didn't have a skill entry for, the auto-update step (Layer 8 of the brain pipeline) creates a new skill entry with confidence 0.5.

### Skill auto-update

After every successful LLM exchange, the brain runs `_auto_update_skills(reply)`:

1. Pattern-detects mentions of capabilities the agent claims to have
2. If a new pattern appears, creates a `learning` skill entry
3. If an existing skill was used, increments confidence
4. If a failure pattern was mentioned, decrements + records the failure

This is bounded: the same pattern can only bump confidence once per conversation, and skills cannot promote more than 0.05 per outcome.

---

## Knowledge base (`agent/brain/knowledge/`)

Markdown files organized by category. The RAG indexer reads them at boot, computes embeddings with sentence-transformers, and stores the index in `<AGENT_DATA_DIR>/memory/rag/`.

### Categories

| Directory | Purpose |
|---|---|
| `people/` | People the agent should know about (operator profile, collaborators) |
| `projects/` | Active projects and their status |
| `skills/` | Long-form documentation for the most-used skills |
| `systems/` | Server, GitHub, Telegram, runtime features, token optimization |
| `learned/` | Things the agent has learned from operation (auto-promoted from memory consolidation) |

### How RAG uses it

The 4th layer of the brain pipeline does retrieval-augmented generation:

```
user message → embed → cosine search over knowledge index
                          │
                          ├─ "direct" hit (similarity > 0.85): early return with the KB answer
                          ├─ "augment"   (similarity > 0.65): inject KB context into the LLM prompt
                          └─ "no match"   (similarity < 0.65): LLM answers without KB context
```

Direct hits never reach the LLM. They're free, instant, and deterministic. Augment hits give the LLM verified ground truth so it doesn't have to guess.

---

## Adding knowledge

Knowledge is operator-curated. To add a new fact:

```bash
cat > agent/brain/knowledge/systems/new_fact.md <<'EOF'
# New Fact

This server runs Ubuntu 24.04 LTS with 32 GB RAM and an i9-13900K.

The dashboard is at http://localhost:8420/dashboard and requires the
AGENT_API_KEY Bearer token.

Backups run nightly at 03:00 UTC and ship to /backup/.
EOF

# Restart the agent so the indexer picks it up
sudo systemctl restart agent-life-space
```

Or, programmatically through the consolidation pipeline — operator memories with `provenance=USER_ASSERTED` and `kind=FACT` get auto-promoted to knowledge after enough confirmations.

---

## Memory provenance (used by RAG + brain context injection)

Every memory entry carries a `provenance` field that the brain uses to decide whether to inject it into the LLM prompt:

| Provenance | Source | Trustworthy for prompt injection? |
|---|---|---|
| `OBSERVED` | Agent saw it directly (system events) | ✅ yes |
| `USER_ASSERTED` | Operator told the agent | ✅ yes |
| `VERIFIED` | Cross-checked against authoritative source | ✅ yes |
| `INFERRED` | Agent guessed from patterns | ❌ no — only used in learning, never injected |
| `STALE` | Expired or contradicted | ❌ no — surfaced in stale report only |

The brain only injects memories with `provenance ∈ {OBSERVED, USER_ASSERTED, VERIFIED}` AND `kind ∈ {FACT, PROCEDURE}`. This is the [anti-confabulation contract](Architecture#9-layer-brain-pipeline) — the model never gets fed unverified beliefs as truth.

---

## Learning loop

Each LLM exchange produces an outcome:

```python
@dataclass
class TaskOutcome:
    task_type: str           # "programming", "analysis", "chat", ...
    model: str               # "claude-haiku-4-5-...", "claude-sonnet-4-6", ...
    response_text: str
    quality_score: float     # from response_quality.assess_quality
    skills_used: list[str]
    error_pattern: str       # if quality_score is low
    timestamp: datetime
```

`Learning.process_outcome` then:

1. Adjusts skill confidence (`+0.05` on success, `-0.1` on failure)
2. Records error patterns for future prompt augmentation
3. Updates `model_failure_history` (which model is bad at which task type)
4. Caches the outcome for the morning report

The model failure history feeds back into Layer 5 (model selection): if the agent has been consistently failing on `task_type=programming` with the FAST tier, the next programming task gets escalated to BALANCED automatically.

### Prompt augmentation

`Learning.augment_prompt(text, base_prompt)` looks at:

- The 3 most recent error patterns related to the current task type
- Successful completion templates from the past
- Operator preferences captured as memories

And it appends a short "things to remember" block to the system prompt. Example augmentation:

```
[Things you've learned]
- When asked to refactor, always run pytest first to confirm baseline.
- Operator prefers function-level changes over file-level rewrites.
- Last 3 build attempts failed because the test harness expected sorted output.
```

---

## Inspecting what the agent knows

```python
# In a Python REPL or a notebook
from agent.memory.inspection import MemoryInspector
from agent.memory.store import MemoryStore

store = MemoryStore(db_path=".agent_runtime/memory/memories.db")
inspector = MemoryInspector(store)

await inspector.get_overview()              # totals by type and provenance
await inspector.get_verified_facts()        # only verified, only facts
await inspector.get_stale_report()          # things that should be re-checked
await inspector.get_conflict_report(["server"])  # contradictions on a topic
```

Operator surface (Telegram):

```
/memory                  → recent memories
/memory <keyword>        → search
/consolidate             → run consolidation now
```

---

## Things this subsystem does NOT do

- **It doesn't auto-write knowledge from LLM output.** Only the operator and the consolidation pipeline write knowledge files. The LLM cannot directly modify `agent/brain/knowledge/`.
- **It doesn't replace search.** The RAG index is fast for "what does the agent know about X" but it's not a general-purpose document search engine.
- **It doesn't share state across agents.** Each agent instance has its own knowledge base. There is no central registry.
- **It doesn't deduplicate across files.** Two markdown files with the same content will both be indexed. The operator should curate.
- **It doesn't version history.** If you edit a knowledge file, the previous version is gone unless you have it in git. The agent's knowledge is the latest content of `agent/brain/knowledge/`.
