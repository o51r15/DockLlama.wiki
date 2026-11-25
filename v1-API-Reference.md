> [!NOTE]
> **This page describes the original DockLlama (v1)**, kept for anyone still running it. DockLlama 2 works differently: see [Home](Home).

All endpoints are under `/api/`. The API is unauthenticated by default.

---

## Containers

| Endpoint | Method | Description |
|---|---|---|
| `/api/containers` | GET | List all monitored containers with latest evaluations |
| `/api/containers/add` | POST | Add a container to monitoring |
| `/api/containers/{name}` | DELETE | Remove container from monitoring (`?purge=true` to delete history) |
| `/api/containers/{name}/evaluate` | POST | Trigger on-demand AI evaluation |
| `/api/containers/{name}/logs` | GET | Filtered logs with stats. Query: `?tail=200` |
| `/api/containers/{name}/stats` | GET | CPU/memory history. Query: `?range=1h|24h|7d|30d` |
| `/api/containers/{name}/restart` | POST | Restart a container |
| `/api/containers/{name}/eval-history` | GET | Evaluation history for a container |
| `/api/containers/{name}/trend-analysis` | GET | Get stored trend analysis |
| `/api/containers/{name}/trend-analysis` | POST | Run new trend analysis. Query: `?period_days=7` |

---

## Prompts

| Endpoint | Method | Description |
|---|---|---|
| `/api/containers/{name}/prompt` | GET | Get per-container prompt config (context, patterns, overrides) |
| `/api/containers/{name}/prompt` | PUT | Save per-container prompt config |
| `/api/containers/{name}/prompt` | DELETE | Delete per-container prompt customization |
| `/api/containers/{name}/test-prompt` | POST | Test prompt config against live logs |

---

## Base prompts

| Endpoint | Method | Description |
|---|---|---|
| `/api/prompts/base` | GET | List all base prompts |
| `/api/prompts/base` | POST | Create a new base prompt |
| `/api/prompts/base/{id}` | GET | Get a specific base prompt |
| `/api/prompts/base/{id}` | PUT | Update a base prompt |
| `/api/prompts/base/{id}/activate` | PUT | Set as the active base prompt |
| `/api/prompts/base/{id}` | DELETE | Delete a base prompt |
| `/api/prompts/base/reset/{type}` | POST | Reset to built-in default (`eval` or `digest`) |

---

## Tags

| Endpoint | Method | Description |
|---|---|---|
| `/api/tags` | GET | List all tags |
| `/api/containers/{name}/tags` | GET | Get tags for a container |
| `/api/containers/{name}/tags` | POST | Add a tag to a container |
| `/api/containers/{name}/tags/{tag}` | DELETE | Remove a tag from a container |

---

## Knowledge base

| Endpoint | Method | Description |
|---|---|---|
| `/api/containers/{name}/knowledge` | GET | Get knowledge entries for a container |
| `/api/containers/{name}/knowledge` | POST | Add a knowledge entry |
| `/api/containers/{name}/knowledge/{id}` | PUT | Update a knowledge entry |
| `/api/containers/{name}/knowledge/{id}` | DELETE | Delete a knowledge entry |

---

## Patterns

| Endpoint | Method | Description |
|---|---|---|
| `/api/patterns/pending` | GET | List pending patterns for review |
| `/api/patterns/pending/counts` | GET | Pending pattern counts by container |
| `/api/patterns/pending/all` | GET | List all pending patterns |
| `/api/patterns/pending/{id}/classify` | POST | Classify a pattern (routine, expected, critical) |
| `/api/patterns/pending/{id}` | DELETE | Dismiss a pending pattern |

---

## Log evaluation

| Endpoint | Method | Description |
|---|---|---|
| `/api/containers/{name}/log-evaluate` | POST | Run an AI evaluation on specific log content |
| `/api/containers/{name}/log-evaluations` | GET | Get past log evaluations for a container |

---

## Models

| Endpoint | Method | Description |
|---|---|---|
| `/api/models` | GET | List available Ollama models |
| `/api/models/test` | POST | Quick 2-fixture pass/fail test |
| `/api/models/tested` | GET | Get all tested model results |
| `/api/models/tested/{model}` | GET | Get test results for a specific model |
| `/api/models/default` | PUT | Set the default model |
| `/api/models/interval-calc` | GET | Hardware-aware interval calculator |

---

## Events

| Endpoint | Method | Description |
|---|---|---|
| `/api/events` | GET | Paginated event history. Query: `?container=&type=&limit=&offset=` |
| `/api/events/{container}/restarts` | GET | Restart history for a container |

---

## Health checks

| Endpoint | Method | Description |
|---|---|---|
| `/api/healthchecks` | GET | Get all health check configurations |
| `/api/containers/{name}/healthcheck` | GET | Get health check config for a container |
| `/api/containers/{name}/healthcheck` | PUT | Set health check config |
| `/api/containers/{name}/healthcheck` | DELETE | Remove health check |
| `/api/containers/{name}/healthcheck/history` | GET | Health check result history |

---

## Digest

| Endpoint | Method | Description |
|---|---|---|
| `/api/digest` | POST | Trigger a digest now |
| `/api/digests` | GET | List all digests |
| `/api/digests/latest` | GET | Get the latest digest |
| `/api/digests/{date}` | GET | Get digest for a specific date |

---

## Alerts and blackouts

| Endpoint | Method | Description |
|---|---|---|
| `/api/alerts` | GET | Get alert configuration |
| `/api/alerts` | PUT | Update alert URLs |
| `/api/alerts/test` | POST | Send a test notification |
| `/api/blackouts` | GET | List blackout windows |
| `/api/blackouts/active` | GET | Check if any blackout is currently active |
| `/api/blackouts` | POST | Create a blackout window |
| `/api/blackouts/{id}` | PUT | Update a blackout window |
| `/api/blackouts/{id}` | DELETE | Delete a blackout window |

---

## Settings

| Endpoint | Method | Description |
|---|---|---|
| `/api/config` | GET | Get running configuration |
| `/api/config/interval` | PUT | Update poll interval |
| `/api/settings/digest` | GET/PUT | Digest settings (time window) |
| `/api/settings/retention` | GET/PUT | Eval retention settings |

---

## Fleet and trends

| Endpoint | Method | Description |
|---|---|---|
| `/api/stats/fleet` | GET | Fleet-wide resource overview |
| `/api/trends` | GET | Health trends for charting |
| `/api/trend-analysis/fleet` | GET | Fleet-wide trend analysis |
| `/api/fleet/nodes` | GET | List fleet nodes (distributed mode) |
| `/api/fleet/containers` | GET | List fleet containers across nodes |

---

## System

| Endpoint | Method | Description |
|---|---|---|
| `/api/health` | GET | Docker, Ollama, and DB connectivity check |
| `/api/stream` | GET | SSE stream for live dashboard updates |
| `/api/docker/containers` | GET | All Docker containers on the host (for add/remove) |
| `/api/setup/status` | GET | Setup wizard status |
| `/api/setup/ollama-url` | PUT | Set the Ollama URL during setup |
| `/api/metrics` | GET | Prometheus-format metrics endpoint |
| `/api/help-links` | GET | In-app help and documentation links |

---

## Admin / Benchmark

| Endpoint | Method | Description |
|---|---|---|
| `/api/admin/benchmark/{model}` | POST | Full 8-scenario benchmark |
| `/api/admin/benchmark-scenario/{scenario}/{model}` | POST | Single scenario benchmark |
| `/api/admin/benchmark` | GET | Get all benchmark results |
| `/api/admin/eval/pause` | POST | Pause the evaluation cycle |
| `/api/admin/eval/resume` | POST | Resume the evaluation cycle |
| `/api/admin/eval/status` | GET | Check if evaluations are paused |
