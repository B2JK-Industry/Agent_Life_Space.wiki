# Finance

## Principles

1. **Agent PROPOSES, human APPROVES** — no autonomous spending
2. **All transactions logged** — full audit trail
3. **Budget limits enforced** — daily and monthly caps
4. **No wallet access** — no crypto operations, no smart contracts, no DeFi

## Transaction Lifecycle

```
Agent identifies need (e.g., API cost)
    |
propose_expense(amount, description, category)
    |
Status: PROPOSED (waiting for human)
    |
    +-> approve(tx_id) -> APPROVED -> complete(tx_id) -> COMPLETED
    |
    +-> reject(tx_id, reason) -> REJECTED
    |
    +-> Dead Man Switch: 14 days no action -> auto-CANCELLED
```

## Transaction Types

| Type | Approval | Description |
|------|----------|-------------|
| INCOME | None | Recorded immediately |
| EXPENSE | Required | Must go through propose -> approve |
| PROPOSAL | Pending | Waiting for human decision |

## Statuses

`PROPOSED` -> `APPROVED` -> `COMPLETED`

`PROPOSED` -> `REJECTED`

`PROPOSED` -> `CANCELLED` (auto, after 14 days)

## Risk Levels

| Level | Use case |
|-------|----------|
| LOW | Regular API costs, small purchases |
| MEDIUM | New service subscriptions |
| HIGH | Large purchases, new integrations |
| CRITICAL | Never used autonomously |

## Budget

- Daily and monthly limits configurable
- Budget checked at proposal time (warning, not blocking)
- Human makes final call even if over budget

## Telegram Commands

- `/budget` — shows income, expenses, net, remaining budget
- Proposals visible in budget output ("Čakajúce návrhy: N")

## Wallet (ETH/BTC)

- Addresses stored in encrypted vault
- Agent can CHECK balance, RECEIVE payments
- Agent CANNOT send money without Daniel's explicit approval
- Private keys NEVER logged, displayed, or transmitted
