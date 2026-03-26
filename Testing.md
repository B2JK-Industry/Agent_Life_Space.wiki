# Testing

## Test Pyramid

```
        /\
       /  \       Security Audit (50)
      /    \      - automated, replaces manual audits
     /------\
    /        \    E2E Effectiveness (44)
   /          \   - full agent flow, wiring verification
  /------------\
 /              \ Integration (34)
/                \- cross-module, finance, consolidation
/------------------\
|                    | Unit (~524)
|                    | - individual modules in isolation
+--------------------+
```

| Layer | File | Tests | Token Cost |
|-------|------|-------|-----------|
| Unit | 28 test files | ~524 | $0.00 |
| Integration | `test_integration.py` | 34 | $0.00 |
| E2E | `test_e2e_effectiveness.py` | 44 | $0.00 |
| Security | `test_security.py` + `test_security_audit.py` | ~140 | $0.00 |
| **Total** | | **652+** | **$0.00** |

All tests are offline. No API calls, no network, no Docker needed.

## Running Tests

```bash
# All tests
.venv/bin/python -m pytest tests/ -q

# Specific layer
.venv/bin/python -m pytest tests/test_integration.py -v
.venv/bin/python -m pytest tests/test_e2e_effectiveness.py -v
.venv/bin/python -m pytest tests/test_security_audit.py -v

# Single test class
.venv/bin/python -m pytest tests/test_integration.py::TestFinanceIntegration -v

# With coverage
.venv/bin/python -m pytest tests/ --cov=agent --cov-report=term-missing
```

## What Each Layer Tests

### Unit Tests
Individual module functionality in isolation. Mocked dependencies.

Examples: `test_memory.py`, `test_vault.py`, `test_router.py`, `test_models.py`

### Integration Tests (`test_integration.py`)
Modules working together through the orchestrator.

- **TestCrossModuleIntegration** — brain<->memory<->tasks via router
- **TestDispatcherIntegration** — internal dispatch vs LLM fallback
- **TestFinanceIntegration** — propose -> approve -> complete lifecycle
- **TestConsolidationIntegration** — episodic -> semantic pattern detection
- **TestMessagePriorityIntegration** — CRITICAL delivered before NORMAL
- **TestMultiModuleScenario** — real-world flows across all modules

### E2E Effectiveness Tests (`test_e2e_effectiveness.py`)
Verify the agent actually USES all its modules, not just that they exist.

- Memory stored AND retrieved AND influences decisions
- Persistent conversation survives across calls
- Router persists messages to SQLite (crash recovery)
- Task lifecycle: create -> start -> complete
- Model routing: Haiku for greetings, Opus for code
- Safe mode blocks non-owners
- Vault enforces encryption

### Security Audit Tests (`test_security_audit.py`)
Automated replacement for manual security audits. 13 categories:

1. **No hardcoded secrets** — scans all .py files
2. **SQL injection** — parameterized queries only
3. **No eval/exec** — AST-level scan
4. **Vault encryption** — fail-fast, PBKDF2 iterations
5. **Sandbox isolation** — Docker flags, image whitelist
6. **API auth** — mutation endpoints require Bearer token
7. **Log redaction** — secrets stripped from logs
8. **Subprocess safety** — no shell=True
9. **Prompt injection** — 10 attack patterns blocked
10. **Path traversal** — project root confinement
11. **Message TTL** — expired messages detected
12. **Env var security** — safe defaults
13. **Owner enforcement** — safe mode check ordering

## Adding New Tests

Follow the convention:
- Unit test: `tests/test_{module_name}.py`
- Use `pytest.fixture` with `tempfile.TemporaryDirectory` for DB tests
- Use `AsyncMock`/`MagicMock` for external dependencies
- Never make real API calls in tests
