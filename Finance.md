# Finance

The finance module is the deterministic ledger that records every dollar the agent spends or receives, plus the human-in-the-loop approval flow that gates outflows.

Code: `agent/finance/tracker.py`, `agent/finance/budget_policy.py`, `agent/finance/risk_templates.py`. Tests: `tests/test_finance_approval.py`, `tests/test_budget_policy.py`, `tests/test_proposal_lifecycle.py`, `tests/test_risk_templates.py`.

> **Core principle: agent proposes, human approves.** No autonomous spending. Ever. The vault holds wallet keys, but the agent has no `send` method on any wallet. There are no smart contracts, no DeFi positions, no trading. The finance module is a *ledger*, not a *broker*.

---

## Transaction lifecycle

```
agent identifies a need (e.g. "I need to call Anthropic API for the next build")
    │
    ▼
propose_expense(amount_usd, description, category, rationale)
    │
    ├─ budget check: hard cap, soft cap, single-tx approval cap, stop-loss
    │
    ├─ if blocked → return ProposalBlocked with reason
    │
    └─ if accepted → status = PROPOSED, persisted to finance.db
                  → operator notified via Telegram + dashboard inbox
    │
    ▼
operator decides
    │
    ├─ approve(tx_id)  → status = APPROVED  → complete(tx_id) → status = COMPLETED
    │                                         → cost ledger entry written
    │
    ├─ reject(tx_id, reason) → status = REJECTED
    │
    └─ ignored for 14 days → dead-man switch → status = CANCELLED
```

Status enum:

| Value | Meaning |
|---|---|
| `PROPOSED` | Waiting for human |
| `APPROVED` | Approved but not yet completed |
| `COMPLETED` | Finished, recorded in cost ledger |
| `REJECTED` | Rejected by operator |
| `CANCELLED` | Auto-cancelled by dead-man switch (14 days idle) |

---

## Transaction types

```python
class TransactionType(str, Enum):
    INCOME = "income"      # Recorded immediately, no approval
    EXPENSE = "expense"    # Goes through propose → approve → complete
    PROPOSAL = "proposal"  # Pending state for an EXPENSE
```

INCOME entries don't need approval — receiving money is always allowed and recorded with audit. EXPENSE entries go through the proposal flow.

---

## Concurrent approve race fix

Before v1.35.0, two concurrent `approve()` calls on the same `tx_id` could both observe `PROPOSED`, both transition to `APPROVED`, and both complete. The fix is a per-instance `asyncio.Lock`:

```python
class FinanceTracker:
    def __init__(self, db_path: str = ""):
        ...
        self._tx_lock = asyncio.Lock()

    async def approve(self, tx_id: str) -> Transaction:
        async with self._tx_lock:
            tx = await self._load(tx_id)
            if tx.status != TransactionStatus.PROPOSED:
                raise ValueError(f"cannot approve transaction {tx_id} in status {tx.status}")
            tx.status = TransactionStatus.APPROVED
            await self._save(tx)
            return tx

    async def reject(self, tx_id: str, reason: str = "") -> Transaction:
        async with self._tx_lock:
            ...

    async def complete(self, tx_id: str) -> Transaction:
        async with self._tx_lock:
            ...
```

The second concurrent `approve()` waits on the lock, observes the new `APPROVED` status, and raises `ValueError("cannot approve transaction <id> in status APPROVED")`. Tested in `tests/test_vault.py::TestFinanceTrackerLock::test_double_approve_raises_on_second_call`.

---

## Budget policy (`agent/finance/budget_policy.py`)

Hard caps and soft caps enforced **before** a proposal is even created. The check returns a `BudgetCheck` with:

```python
{
  "within_budget": bool,
  "hard_cap_hit": bool,
  "soft_cap_hit": bool,
  "stop_loss_hit": bool,
  "requires_approval": bool,    # single-tx threshold
  "warnings": [str, ...],
  "current_daily_spend_usd": float,
  "current_monthly_spend_usd": float,
  "remaining_daily_usd": float,
  "remaining_monthly_usd": float,
}
```

Default policy:

| Limit | Soft cap (warn) | Hard cap (block) |
|---|---|---|
| Daily | $30 | $50 |
| Monthly | $300 | $500 |
| Single transaction | — | $20 (requires explicit approval) |

Stop-loss is a separate signal: if daily spend exceeds the daily soft cap **and** the current proposal would push past the hard cap, the proposal is blocked with `stop_loss_hit=true`.

The intake router consults `BudgetCheck` before scheduling any LLM-touched job. A build that would exceed the daily hard cap is blocked at intake time, before any tokens are spent.

---

## Risk templates (`agent/finance/risk_templates.py`)

Pre-defined templates for common expense categories. Each template caps the amount and sets a default risk level:

| Category | Max amount per tx | Risk | Auto-approval |
|---|---|---|---|
| `api_subscription` | $30 / tx | LOW | no |
| `hosting` | $50 / tx | MEDIUM | no |
| `tools` | $30 / tx | MEDIUM | no |
| `external_provider` | $20 / tx | MEDIUM | no |
| `infrastructure` | $100 / tx | HIGH | no |

A proposal is rejected at the budget check level if it exceeds its template's `max_per_tx`. Override needs a code change + a test (the templates are class constants, not env vars).

---

## Approval queue integration

Risk-sensitive proposals can require multi-step approval (`required_approvals > 1`). The finance module hooks into the shared `ApprovalQueue` (`agent/core/approval.py`) so:

- Multi-step approvals share the same lifecycle (`PROPOSED → APPROVED / DENIED / PARTIALLY_APPROVED → COMPLETED / EXPIRED`)
- Same-person dedup prevents the same operator approving twice on a 2-step path
- TTL expiry auto-cancels stale items
- Operator inbox surfaces pending approvals via `agent --report`

See [Security § Approval queue](Security#11-approval-queue) for the policy contract.

---

## Settlement workflow (402 / top-up)

When the agent calls an external provider through the gateway and gets a `402 Payment Required` (or any "you ran out of credit" signal), the gateway raises a `SettlementRequired` exception. The orchestrator catches it and creates a `SettlementRequest` in the control plane:

```python
class SettlementRequest:
    id: str
    provider: str
    capability: str
    amount_usd: float
    currency: str = "USD"
    status: str       # PENDING / APPROVED / DENIED / EXECUTED / FAILED
    original_request: dict   # the call that triggered the 402
    created_at: datetime
    updated_at: datetime
```

The operator sees the pending settlement in their inbox (`agent --report`, dashboard panel, `/settlement` Telegram command). Decision flow:

```
SettlementRequest (PENDING)
    │
    ├─ approve  → APPROVED
    │              │
    │              └─ execute → top-up the wallet/credit on the provider
    │                            │
    │                            ├─ success → EXECUTED
    │                            │              │
    │                            │              └─ retry the original call
    │                            │
    │                            └─ failure → FAILED
    │
    └─ deny → DENIED (the original call stays failed)
```

Approved settlements automatically retry the original API call after the top-up succeeds. The retry result is included in the execute response so the operator can see whether the top-up actually unblocked the original work.

---

## Dead-man switch

Stale proposals get auto-cancelled by the cron loop:

```
Day 0:  proposal created
Day 3:  Telegram warning to operator ("X has been pending for 3 days")
Day 7:  escalated warning ("X is critically stale")
Day 14: auto-cancel with reason="dead_man_switch", logged to long-tier
```

Tunable in code (not env). Default thresholds in `agent/core/cron.py::_dead_man_switch_loop`.

---

## Telegram surface

| Command | What |
|---|---|
| `/budget` | Income, expenses, net, remaining daily/monthly budget, pending proposals count |
| `/wallet` | ETH/BTC balance + receive addresses (read-only — no send) |
| `/settlement` | List pending settlements, approve/deny/execute |
| `/report budget` | Detailed budget posture |
| `/report cost` | Per-job cost ledger |

---

## HTTP surface

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/operator/cost-ledger` | Per-job cost entries with usage breakdown |
| `GET` | `/api/operator/settlements` | Pending settlements |
| `POST` | `/api/operator/settlements/<id>/approve` | Approve |
| `POST` | `/api/operator/settlements/<id>/deny` | Deny |
| `POST` | `/api/operator/settlements/<id>/execute` | Execute approved settlement |

All require Bearer token + replay protection (HMAC + nonce).

---

## CLI surface

```bash
# Cost ledger
.venv/bin/python -m agent --list-cost-ledger | jq .

# Operator report includes budget posture
.venv/bin/python -m agent --report | jq .budget
.venv/bin/python -m agent --report | jq .inbox.settlement_attention
```

---

## What the agent NEVER does

1. **Send money.** No `send` method on any wallet. Vault holds keys; the agent reads them only to derive read-only addresses.
2. **Trade.** No DeFi, no DEX, no swaps, no LP positions. The finance module is a ledger, not a broker.
3. **Bypass the budget.** Even with operator override, every transaction is recorded. There's no "secret" mode.
4. **Approve its own proposals.** Self-approval is blocked at the storage level. The dead-man switch only cancels — it never approves.
5. **Forget a transaction.** The finance DB is append-mostly. Transactions can move between statuses but never disappear. Auditable forever.

---

## Wallet (ETH/BTC)

Keys are stored in the encrypted vault. The agent uses them only to:

- Compute the public address (read-only operation)
- Watch the balance (RPC poll, no signing)
- Receive payments (no transaction creation)

The wallet module deliberately has no signing function. If you want to send funds from these wallets, you do it from a separate signing tool, not from the agent.

Private keys are **never** logged, displayed, transmitted, or returned via any API. The `redact_secrets()` log processor strips anything that looks like a hex private key before any log line is written.

---

## Things finance does NOT do

- **No double-entry bookkeeping.** It's a single-table ledger with categories. If you need GAAP-compliant accounting, export the ledger and feed it into proper accounting software.
- **No multi-currency.** Everything is USD. Income in other currencies must be converted at recording time by the operator.
- **No tax reporting.** Out of scope. Use the cost ledger as input to your tax software.
- **No invoicing.** No customer-facing invoice generation. The agent receives — the operator invoices via their own tools.
- **No subscription management.** If a recurring API subscription needs to be cancelled, the operator does it from the provider's dashboard, not from the agent.
