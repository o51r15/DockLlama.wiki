> [!NOTE]
> **This page describes the original DockLlama (v1)**, kept for anyone still running it. DockLlama 2 works differently: see [Home](Home).

These pages describe the original DockLlama: Docker container health monitoring with a local LLM through Ollama.

DockLlama watches your containers, pulls their logs on a cycle, preprocesses them with a Python-based log analyzer, sends structured summaries to a local LLM via Ollama, and records health verdicts. If something looks wrong, it can alert you or restart the container automatically. Everything runs locally, with no cloud service, API keys or log shipping.

Unlike log aggregators (Loki, ELK) or uptime monitors (Uptime Kuma), DockLlama doesn't just detect *that* something failed: it uses an LLM to explain *what* failed and *why*, with root cause classification and recommended actions.

## Key features

- AI log evaluation with structured JSON output (status, health score, confidence, root cause, action)
- Structured preprocessor: severity counting, error dedup, recovery detection *before* the LLM sees anything
- Per-container tuning: custom system prompts, known patterns, base prompt overrides
- Resource monitoring with CPU/memory sparklines and historical charts
- Smart restart with exponential backoff, dependency-aware groups, and boot-loop protection
- Container management: add/remove monitored containers from the UI
- Model selection: discover, benchmark, and switch Ollama models from the settings UI
- Daily digest: LLM-generated fleet summary with 24h trends
- Notifications via Discord, Gotify, Telegram, email, and 80+ services (Apprise)
- Web dashboard with SSE live updates, tag filtering, and detail drawers
- Log explorer with on-demand evaluations and event history
- Prompt editor with live testing against real logs
- Health checks: HTTP/TCP endpoint monitoring independent of log analysis
- Blackout windows: suppress alerts during planned maintenance
- Dry-run mode (default): evaluate without taking action
- SQLite (WAL mode) for events, stats, baselines, cooldowns, and benchmark results

## Wiki pages

- [Installation](v1-Installation): Docker, bare Python, updating
- [Configuration](v1-Configuration): every `config.yaml` option explained
- [Web UI](v1-Web-UI): page-by-page guide to the interface
- [AI Engine](v1-AI-Engine): how log evaluation works, the preprocessor, and prompt architecture
- [Models](v1-Models): benchmarking, model tiers, and recommendations
- [Notifications](v1-Notifications): Apprise setup, digests, and blackout windows
- [API Reference](v1-API-Reference): all `/api/` endpoints
- [FAQ](v1-FAQ): common questions answered
- [Troubleshooting](v1-Troubleshooting): fixing connection, evaluation, and restart issues

## Quick start

```bash
# 1. Create config
mkdir -p ~/dockllama
curl -o ~/dockllama/config.yaml \
  https://raw.githubusercontent.com/o51r15/DockLlama/main/config.example.yaml

# 2. Edit config.yaml; set your Ollama URL and containers to monitor

# 3. Run
docker run -d \
  --name dockllama \
  --restart unless-stopped \
  -p 8556:8556 \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v ~/dockllama/config.yaml:/app/config/config.yaml \
  -v dockllama-data:/app/data \
  -e TZ=America/New_York \
  ghcr.io/o51r15/dockllama:dev
```

Dashboard: **http://localhost:8556**

## Links

- [GitHub repo](https://github.com/o51r15/DockLlama)
- [Issues](https://github.com/o51r15/DockLlama/issues)
