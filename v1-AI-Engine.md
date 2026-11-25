> [!NOTE]
> **This page describes the original DockLlama (v1)**, kept for anyone still running it. DockLlama 2 works differently: see [Home](Home).

This page explains how DockLlama evaluates container health — from raw logs to an actionable AI verdict.

---

## The evaluation pipeline

On each cycle (every `poll_interval_seconds`), DockLlama runs this pipeline for every enabled container:

```
Container Logs (last N lines)
  → Ignore Pattern Filter (drop noisy lines)
  → Log Analyzer / Preprocessor (Python)
      → severity counting (ERROR, WARN, INFO, DEBUG)
      → error deduplication and frequency
      → recovery detection (errors followed by success)
      → timestamp parsing and time window calculation
  → Structured Summary (~20 lines instead of ~200 raw)
  → Ollama LLM (structured JSON response)
  → Action Engine (cooldown check → restart or dry-run log)
  → Alerts (Apprise) + SSE (dashboard) + SQLite (events)
```

---

## The preprocessor

The preprocessor does all mechanical analysis in Python *before* the LLM sees anything. This is why even 3B models get accurate results — the LLM is interpreting patterns, not counting log lines.

The preprocessor outputs a structured summary containing:

- **Time window** — how long the log snippet covers
- **Severity counts** — total ERROR, WARN, INFO lines with counts
- **Error breakdown** — each unique error message with its frequency and whether it's tagged as routine
- **Recovery status** — whether errors were followed by successful operations
- **Resource stats** — CPU and memory usage from Docker stats
- **Recent tail** — the last few raw log lines for context

---

## The AI evaluation

The LLM receives the preprocessor's structured summary along with:

1. **Base prompt** — the global system prompt defining the evaluation format and scoring guidelines
2. **Per-container context** — what the container does, what's normal for it
3. **Known patterns** — patterns previously tagged as routine or critical
4. **Scoring references** — few-shot examples of expected scores for specific scenarios

The LLM responds with structured JSON:

```json
{
  "status": "healthy",
  "health_score": 95,
  "confidence": 90,
  "root_cause_category": "none",
  "summary": "Container is running normally. All errors are routine DHT timeouts.",
  "recommended_action": "none",
  "restart_recommended": false
}
```

### Status values

| Status | Meaning |
|---|---|
| `healthy` | Container is operating normally |
| `degraded` | Performance issues or non-critical errors |
| `unhealthy` | Significant errors or failures |
| `critical` | Container is down, crash-looping, or needs immediate attention |

### Root cause categories

The AI classifies the root cause into categories like: `none`, `resource_exhaustion`, `dependency_failure`, `configuration_error`, `crash_loop`, `network_issue`, `storage_issue`, `application_error`.

---

## Prompt architecture

DockLlama uses a layered prompt system:

1. **Base prompt** — defines the JSON output format, scoring scale, and general evaluation guidelines. Managed from Settings → Base Prompts. Two types: `eval` (for container evaluation) and `digest` (for daily summaries)

2. **Per-container base prompt override** — optionally replaces the entire base prompt for a specific container. Useful when a container needs fundamentally different evaluation criteria

3. **Context prompt** — appended to the base prompt with container-specific information. This is the most commonly customized layer

4. **Known patterns** — patterns tagged as `routine`, `expected`, or `critical` are injected into the prompt so the AI knows which log patterns are normal

5. **Scoring references** — few-shot examples showing the AI expected scores for specific log patterns

The prompt is assembled in `_build_messages()` in `ai_engine.py`. The override chain is: per-container base override → active base prompt from database → built-in default.

---

## Dry-run mode

When `dry_run: true` (the default), the full evaluation pipeline runs normally — logs are analyzed, the AI produces its verdict — but no restart action is taken. The evaluation is still recorded and displayed on the dashboard. This is the safe way to validate your configuration before enabling automatic restarts.

---

## On-demand evaluation

From the Log Explorer in the Insights page, you can trigger an evaluation against a container's current logs at any time, independent of the scheduled cycle. This is useful for testing prompt changes or investigating a specific issue.
