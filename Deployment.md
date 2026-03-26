# Deployment

## Requirements

- Linux server (Ubuntu 22.04+)
- Python 3.11+
- Docker (for sandbox)
- 4+ CPU cores, 8GB+ RAM (semantic model needs ~1.5GB)
- Telegram account
- Claude Max subscription or Anthropic API key

## Install

```bash
git clone https://github.com/B2JK-Industry/Agent_Life_Space.git
cd Agent_Life_Space
python3 -m venv .venv
source .venv/bin/activate
pip install -e .
pip install sentence-transformers  # ~470MB, for semantic router
```

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `TELEGRAM_BOT_TOKEN` | Yes | Telegram bot token from @BotFather |
| `TELEGRAM_USER_ID` | Yes | Comma-separated allowed user IDs |
| `AGENT_VAULT_KEY` | Yes* | Vault encryption key (*if secrets exist) |
| `AGENT_API_KEY` | Recommended | Bearer token for Agent API |
| `AGENT_OWNER_NAME` | No | Owner name (default: "Daniel") |
| `AGENT_API_BIND` | No | API bind address (default: 127.0.0.1) |
| `CLAUDE_CODE_OAUTH_TOKEN` | No | OAuth token for Claude Code CLI |
| `ANTHROPIC_API_KEY` | No | Anthropic API key (fallback) |

## Start

```bash
export TELEGRAM_BOT_TOKEN="your_token"
export TELEGRAM_USER_ID="your_telegram_id"
export AGENT_VAULT_KEY="your_key"
export AGENT_API_KEY="your_api_key"

nohup .venv/bin/python -m agent > /tmp/agent.log 2>&1 &
```

PID lockfile at `/tmp/agent-life-space.pid` prevents duplicate instances.

## Cloudflare Tunnel

For external access (agent-to-agent API):

```bash
# Quick tunnel (URL changes on restart)
cloudflared tunnel --url http://localhost:8420

# Auto-restart watchdog (crontab)
*/2 * * * * /path/to/scripts/tunnel-watchdog.sh >> /tmp/tunnel-watchdog.log 2>&1
```

The tunnel watchdog automatically:
1. Detects dead tunnel
2. Restarts cloudflared
3. Sends new URL to Telegram

## Server Hardening

```bash
# Firewall
sudo ufw allow 22    # SSH
sudo ufw allow 8420  # Agent API (local only, tunnel handles external)
sudo ufw enable

# SSH protection
sudo apt install fail2ban

# Disable unnecessary desktop services
sudo systemctl disable --now fwupd udisks2 packagekit upower multipathd

# Laptop lid close behavior
sudo sed -i 's/#HandleLidSwitch=.*/HandleLidSwitch=ignore/' /etc/systemd/logind.conf
sudo systemctl restart systemd-logind
```

## Docker Setup

```bash
sudo apt install docker.io
sudo usermod -aG docker $USER
# Logout and login, or use: sg docker -c "command"
```

## Verify

```bash
# Check agent is running
curl http://localhost:8420/api/health

# Check Telegram
# Send /status to your bot

# Run tests
.venv/bin/python -m pytest tests/ -q
```
