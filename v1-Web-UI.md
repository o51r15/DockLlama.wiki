> [!NOTE]
> **This page describes the original DockLlama (v1)**, kept for anyone still running it. DockLlama 2 works differently: see [Home](Home).

DockLlama ships a web UI on port 8556. The interface has three main pages accessible from the top navigation: **Dashboard**, **Insights**, and **Settings**.

---

## Dashboard

The landing page. Shows a status grid of all monitored containers with live SSE updates. Each container card displays:

- Container name with status badge (healthy, degraded, unhealthy, critical, unknown)
- Health score (0–100) with color coding
- CPU and memory sparklines
- AI-generated summary of the latest evaluation
- Quick-action buttons: view logs, trigger on-demand evaluation, restart

### KPI bar

A summary banner at the top shows fleet-wide metrics: total containers, healthy count, degraded/unhealthy/critical counts, and average health score.

### Tag filtering

Containers can be tagged (e.g., "database", "media", "network") and filtered by tag from the filter bar below the KPI banner. Tags are managed from Settings → Containers.

### Detail drawer

Click a container card to open a detail drawer with full evaluation history, resource charts (1h / 24h / 7d / 30d), and the AI's reasoning for each status change.

---

## Insights

The Insights page has four tabs:

### Health Trends

Charts showing health score trends over time for each container. Useful for spotting gradual degradation that individual evaluations might not flag.

### Recent Events

Paginated event history with filters by container, event type, and severity. Each event shows the AI status, confidence, root cause category, summary, and any action taken. Includes search functionality.

### Log Explorer

Browse raw and filtered logs for any container. Features:

- Container selector dropdown
- Log level filtering
- Search within logs
- On-demand AI evaluation — select a log range and trigger an evaluation against it
- Log evaluation history — view past on-demand evaluations with the AI's full analysis

### Digest

View and trigger daily digests. When enabled, the digest model generates a natural-language fleet summary covering the past 24 hours: which containers had issues, overall trends, and recommendations. Historical digests are browsable by date.

---

## Settings

The Settings page has six tabs:

### Notifications

Configure alert URLs using [Apprise](https://github.com/caronc/apprise) syntax. Add, remove, and test notification endpoints. Supports Discord, Gotify, Telegram, Pushover, Slack, email, and 80+ services. See [Notifications](v1-Notifications).

### Prompts

Per-container prompt editor. Select a container to configure:

- **Base prompt override** — a checkbox to unlock a textarea that replaces the global system prompt for this container only. Shows a warning that this overrides the base prompt
- **Context prompt** — additional context about what the container does and what's normal
- **Scoring references** — few-shot examples teaching the AI expected scores for specific log scenarios
- **Known patterns** — tag log patterns as routine, expected, or critical so the AI doesn't over-react to known noise
- **Test against logs** — send the current prompt configuration against the container's live logs and see the AI's response
- **Revert to config** — restore the `config.yaml` defaults (only shown when the prompt has been customized in the database)

### Models

Manage Ollama models:

- View all available models on the connected Ollama instance with size, family, and parameter count
- Set the default evaluation model and digest model
- **Benchmark** — run the full 8-scenario benchmark suite against any model to get a score, grade, and per-scenario breakdown. Results persist in the database
- **Interval calculator** — hardware-aware tool that estimates the optimal poll interval based on model speed and container count
- View benchmark history for all tested models

### Containers

Add and remove monitored containers:

- Browse all Docker containers on the host (running and stopped)
- Add containers to monitoring with one click
- Remove containers from monitoring — configuration is archived and can be restored
- Optional purge of all historical data when removing
- Manage tags per container

### Health Checks

Configure HTTP or TCP health checks independent of log analysis:

- Set a URL or host:port for each container
- Configure check interval, timeout, expected status codes
- View health check history with pass/fail timeline
- Health check status appears on dashboard cards alongside the AI evaluation

### Base Prompts

Manage the global system prompts that the AI uses for all evaluations:

- View and edit the active base prompt for evaluation and digest
- Clone prompts to create variants
- Switch the active prompt — takes effect on the next evaluation cycle
- Reset to the built-in default

---

## Setup Wizard

On first launch (or if Ollama isn't configured), a setup wizard guides you through:

1. Setting the Ollama URL and verifying connectivity
2. Selecting a default model
3. Adding containers to monitor
4. Configuring the poll interval

---

## Mobile

The UI is responsive. On narrow screens the layout adapts to a single-column view.
