> [!NOTE]
> **This page describes the original DockLlama (v1)**, kept for anyone still running it. DockLlama 2 works differently: see [Home](Home).

All configuration lives in `config.yaml`. The repo ships a fully annotated `config.example.yaml` — copy it and edit. Most settings are also editable from the [Web UI](v1-Web-UI) Settings page. The monitor reloads config from disk, so many changes take effect on the next cycle without a restart.

---

## Ollama

```yaml
ollama:
  base_url: "http://localhost:11434"
  default_model: "llama3.1:8b"
  digest_model: "gemma4:latest"
  timeout_seconds: 120
```

| Setting | Default | Purpose |
|---|---|---|
| `base_url` | `http://localhost:11434` | Ollama API endpoint. Can be on a different machine |
| `default_model` | `llama3.1:8b` | Model used for log evaluation |
| `digest_model` | `gemma4:latest` | Model used for daily digest summaries |
| `timeout_seconds` | `120` | Hard cutoff per LLM call |

---

## Monitoring

```yaml
monitoring:
  poll_interval_seconds: 300
  log_lines_per_check: 200
  dry_run: true
  db_path: "/app/data/dockllama.db"
  retention_days: 90
```

| Setting | Default | Purpose |
|---|---|---|
| `poll_interval_seconds` | `300` | Seconds between evaluation cycles |
| `log_lines_per_check` | `200` | Number of log lines to pull per container per cycle |
| `dry_run` | `true` | When `true`, evaluates and recommends but never restarts. **Start here** |
| `db_path` | `/app/data/dockllama.db` | SQLite database location |
| `retention_days` | `90` | Days before old events and stats are pruned |

---

## Containers

```yaml
containers:
  - name: "postgres"
    enabled: true
    context_prompt: "PostgreSQL database. FATAL shutdown messages during planned restarts are normal."
    ignore_patterns:
      - "checkpoint starting"
      - "checkpoint complete"
    model_override: "qwen2.5:14b"
    compose_group: "database-stack"
```

| Field | Purpose |
|---|---|
| `name` | Docker container name (must match exactly) |
| `enabled` | Whether this container is monitored |
| `context_prompt` | Extra context sent to the LLM explaining what this container does and what's normal for it |
| `ignore_patterns` | Regex patterns — matching log lines are filtered out before evaluation |
| `model_override` | Use a different Ollama model for this container (overrides `default_model`) |
| `compose_group` | Containers in the same group restart together in order |

### Ignore patterns

Patterns are Python regular expressions matched against each log line. Lines that match are silently dropped before the preprocessor sees them. Use these for extremely noisy log lines that aren't worth evaluating — checkpoint messages, routine heartbeats, debug spam.

```yaml
ignore_patterns:
  - "checkpoint starting"          # literal substring
  - '^\d{4}/\d{2}/\d{2}.*DEBUG'   # regex: any DEBUG line
  - "health.*check.*passed"        # regex: health check noise
```

### Adding and removing containers

Containers can be added or removed from the [Web UI](v1-Web-UI) Settings → Containers tab. When a container is removed, its configuration is archived in the database and can be restored. An optional "purge" deletes all historical data for that container.

---

## Cooldowns

```yaml
cooldowns:
  initial_minutes: 5
  backoff_multiplier: 3
  max_cooldown_minutes: 120
  max_restarts_per_hour: 3
```

| Setting | Default | Purpose |
|---|---|---|
| `initial_minutes` | `5` | Cooldown after the first restart |
| `backoff_multiplier` | `3` | Each subsequent restart multiplies the cooldown by this factor |
| `max_cooldown_minutes` | `120` | Cooldown ceiling |
| `max_restarts_per_hour` | `3` | Boot-loop breaker — if a container exceeds this, restarts are blocked |

---

## Alerts

```yaml
alerts:
  urls: []
  # - "discord://webhook_id/webhook_token"
  # - "gotify://hostname/token"
```

Uses [Apprise](https://github.com/caronc/apprise) for notifications. Supports 80+ services including Discord, Gotify, Telegram, Pushover, Slack, email, and more. See [Notifications](v1-Notifications) for setup details.

---

## Digest

```yaml
digest:
  enabled: true
  schedule_cron: "0 7 * * *"
```

| Setting | Default | Purpose |
|---|---|---|
| `enabled` | `true` | Enable the daily digest |
| `schedule_cron` | `0 7 * * *` | Cron expression for when the digest runs (UTC) |

The digest uses the `digest_model` to generate a natural-language summary of fleet health over the past 24 hours, including trends and recommendations.

---

## Dependency groups

```yaml
dependency_groups:
  vpn_stack:
    - gluetun
    - qbittorrent
    - prowlarr
```

Dependency groups define ordered restart sequences. If any member needs a restart, all members restart in the listed order. Use these for cross-compose-file dependencies where one container depends on another (e.g., a VPN container that must be up before a torrent client).

---

## Per-container prompt configuration

Beyond the `context_prompt` in `config.yaml`, the [Web UI](v1-Web-UI) Settings → Prompts tab provides a full prompt editor with:

- **Base prompt override** — replace the global system prompt for this container only
- **Context prompt** — additional context about what the container does
- **Scoring references** — few-shot examples teaching the LLM expected scores for specific scenarios
- **Known patterns** — tag specific log patterns as routine, expected, or critical

Changes are stored in the database and take effect on the next evaluation cycle. A "Revert to Config" button restores the `config.yaml` defaults.
