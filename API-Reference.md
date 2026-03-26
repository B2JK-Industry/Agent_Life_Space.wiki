# API Reference

## Agent-to-Agent API

HTTP API on port 8420. Used for communication between agents (e.g., b2jk_bot -> John).

### Authentication

All mutation endpoints require Bearer token:

```
Authorization: Bearer <AGENT_API_KEY>
```

### Endpoints

#### `POST /api/message`

Send a message to John. Requires auth.

**Request:**
```json
{
  "message": "ahoj John, ako sa mas?",
  "sender": "b2jk_bot",
  "intent": "question",
  "metadata": {}
}
```

**Response (200):**
```json
{
  "reply": "Ahoj! Som v poriadku, dakujem.",
  "agent": "john-b2jk",
  "sender": "b2jk_bot",
  "intent": "question"
}
```

**Timeout (200):**
```json
{
  "reply": "Premyslam prilis dlho. Skus jednoduchsiu otazku.",
  "agent": "john-b2jk",
  "timeout": true
}
```

**Errors:** `400` (empty/invalid), `401` (no auth), `413` (too large), `429` (rate limit), `500` (internal), `503` (no handler)

#### `GET /api/status`

Public. Returns agent status.

```json
{
  "agent": "john-b2jk",
  "status": "running",
  "uptime": "active"
}
```

#### `GET /api/health`

Public. Returns health status.

```json
{
  "health": "ok"
}
```

#### `POST /api/intel`

Send intelligence data. Requires auth.

```json
{
  "content": "New vulnerability found in...",
  "source_agent": "b2jk_bot",
  "category": "security",
  "topic": "CVE-2026-1234",
  "tags": ["security", "cve"],
  "confidence": 0.8
}
```

#### `GET /api/intel?source=b2jk_bot&category=security&limit=20`

Query stored intel. Requires auth.

#### `POST /api/intel/analyze`

Request analysis of a topic. Requires auth.

```json
{
  "topic": "API security best practices",
  "requester": "b2jk_bot"
}
```

### Rate Limiting

- 10 requests per minute per IP
- Applies to all endpoints
- Returns `429` when exceeded

### Limits

| Parameter | Limit |
|-----------|-------|
| Message length | 2,000 chars |
| Request body | 8 KB |
| Sender name | 64 chars, alphanumeric + `_-.` |
| Response timeout | 90 seconds |

## Telegram Commands

| Command | Description | Owner only |
|---------|-------------|-----------|
| `/start` | Welcome message | No |
| `/help` | List commands | No |
| `/status` | Agent status | No |
| `/health` | System health (CPU, RAM, disk) | No |
| `/tasks` | Task list | Yes |
| `/memory [keyword]` | Search memory | Yes |
| `/budget` | Financial status | Yes |
| `/newtask [name]` | Create task | Yes |
| `/queue` | Work queue status | Yes |
| `/consolidate` | Run memory consolidation | Yes |
| `/web [url]` | Fetch and read URL | Yes |
| `/sandbox [code]` | Run Python in Docker sandbox | Yes |
| `/review [file]` | Code review | Yes |
| `/wallet` | Wallet status (ETH/BTC) | Yes |
| `/projects` | Project list | Yes |
| `/runtime` | Running processes | Yes |
| `/usage` | Token usage and costs | Yes |
