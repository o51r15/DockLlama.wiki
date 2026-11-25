> [!NOTE]
> **This page describes the original DockLlama (v1)**, kept for anyone still running it. DockLlama 2 works differently: see [Home](Home).

DockLlama sends notifications through [Apprise](https://github.com/caronc/apprise), supporting 80+ notification services. Notifications are optional.

---

## Setup

Add Apprise URLs under Settings → Notifications, or in `config.yaml`:

```yaml
alerts:
  urls:
    - "discord://webhook_id/webhook_token"
    - "gotify://hostname/token"
    - "tgram://bot_token/chat_id"
    - "pover://user_key@app_token"
```

Each URL follows Apprise's URL schema. See the [Apprise wiki](https://github.com/caronc/apprise/wiki) for the full list of supported services and their URL formats.

### Common services

| Service | URL format |
|---|---|
| Discord | `discord://webhook_id/webhook_token` |
| Gotify | `gotify://hostname/token` |
| Telegram | `tgram://bot_token/chat_id` |
| Pushover | `pover://user_key@app_token` |
| Slack | `slack://token_a/token_b/token_c/#channel` |
| Email (SMTP) | `mailto://user:pass@smtp.example.com?to=you@example.com` |

The Settings page has a **Test Notification** button that sends a test message to all configured URLs.

---

## What triggers notifications

Notifications fire when the AI evaluation detects a status change or issue:

- Container status transitions (e.g., healthy → degraded, degraded → critical)
- Restart actions taken (when dry-run is off)
- Evaluation errors (Ollama unreachable, Docker daemon issues)

---

## Daily digest

```yaml
digest:
  enabled: true
  schedule_cron: "0 7 * * *"
```

When enabled, the digest model generates a natural-language fleet summary at the scheduled time. The digest covers the last 24 hours and includes: containers that had issues, status trends, resource usage patterns, and recommendations.

Digests are viewable in the web UI under Insights → Digest, and can be sent as a notification. The digest time window is configurable from Settings.

---

## Blackout windows

Blackout windows suppress notifications during planned maintenance. When a blackout is active for a container, evaluations still run and are recorded, but no notifications are sent.

Manage blackout windows from the Settings page or via the API:

```
POST /api/blackouts      — create a window
GET  /api/blackouts      — list all windows
DELETE /api/blackouts/id  — remove a window
```

Blackout windows can be one-time (with a start and end time) or recurring (e.g., every Sunday 2am–4am for weekly maintenance).
