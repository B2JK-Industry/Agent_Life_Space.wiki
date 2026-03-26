# Skills & Knowledge

## Skills (agent/brain/skills.json)

### Mastered (confidence 0.95+)
| Skill | Description |
|-------|-------------|
| curl | HTTP requests via curl |
| file_read | Read files (.py, .json, .md) |
| github_api | GitHub API calls with token |
| github_create_issue | Create GitHub issues |
| web_scraping | Web scraping with requests + BeautifulSoup |
| python_run | Execute Python scripts |

### Learned (confidence 0.85-0.94)
| Skill | Description |
|-------|-------------|
| docker_run | Docker container execution |
| file_write | Write text/JSON files |
| git_status | Check git status |
| pytest | Run tests |
| system_health | CPU/RAM/disk monitoring |
| task_create | Create tasks |
| telegram_send | Send Telegram messages |

### Unknown (untested)
`git_commit`, `github_create_repo`, `maintenance`, `memory_query`, `memory_store`, `pip_install`, `process_check`

## Knowledge Base (agent/brain/knowledge/)

### People
- **daniel_babjak.md** — Owner profile, Telegram ID, GitHub org

### Projects
- **agent_life_space.md** — Project status, version, memory count

### Skills Documentation
- **git_operations.md** — Git workflow
- **memory_management.md** — How to use memory system
- **moltbook.md** — Moltbook social network integration
- **python_coding.md** — Python best practices
- **system_monitoring.md** — Server monitoring
- **task_management.md** — Task system usage
- **telegram_communication.md** — Telegram API patterns
- **web_scraping.md** — Web scraping techniques

### Systems
- **architecture.md** — System architecture overview
- **github.md** — GitHub integration
- **llm_token_optimization.md** — Token cost reduction strategies
- **runtime_features.md** — What's running at runtime
- **server.md** — Server configuration
- **telegram_api.md** — Telegram Bot API reference

### Learned
- **learning_system_setup.md** — How learning system works
- **markdown_v2_escaping.md** — Telegram MarkdownV2 escaping rules

## RAG (Retrieval-Augmented Generation)

Knowledge base is indexed with sentence-transformers embeddings. When a user asks a question:

1. **Direct match** (high confidence) — answer from KB without LLM
2. **Augment** (medium confidence) — KB context injected into LLM prompt
3. **No match** — LLM answers without KB context
