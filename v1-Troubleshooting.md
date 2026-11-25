> [!NOTE]
> **This page describes the original DockLlama (v1)**, kept for anyone still running it. DockLlama 2 works differently: see [Home](Home).

A practical guide to the problems people actually hit. Most issues fall into three buckets: connections, evaluations, and restarts.

---

## Connection problems

### Ollama is "unreachable" on the health page

- Confirm the URL is reachable from inside the DockLlama container. `http://localhost:11434` on the host is **not** `http://localhost:11434` inside a container — use the host's LAN IP or Docker's `host.docker.internal` if available.
- Confirm Ollama is running and the model is pulled: `ollama list` on the Ollama host.
- Check the timeout — large models loading into VRAM for the first time can exceed the default 120s. Increase `ollama.timeout_seconds` if needed.

### Docker socket permission denied

The DockLlama container runs as a non-root user (UID 1000). It needs to be in the Docker group to read the socket. Pass your host's Docker GID:

```bash
docker run --group-add $(stat -c '%g' /var/run/docker.sock) ...
```

If you're using Docker Compose, add `group_add: ["973"]` (replace 973 with your Docker GID).

### Container not showing up in "Add Container"

The container must exist on the same Docker daemon DockLlama is connected to. If you're running Docker-in-Docker or a remote Docker daemon, mount the correct socket.

---

## Evaluation problems

### A container shows "unknown" status

No evaluation has completed. Possible causes: the container was just added, Ollama is unreachable, the model is loading, or the container has no logs yet. Trigger a manual evaluation from the dashboard to see the error.

### The AI keeps flagging routine errors as degraded

The most common tuning issue. Fix it by adding the noisy patterns as "routine" known patterns in Settings → Prompts for that container. The AI's prompt includes these tags and will learn to ignore them.

For very noisy lines that aren't worth evaluating at all, add them as `ignore_patterns` in the container config instead — they'll be stripped before the preprocessor even sees them.

### Evaluation takes too long

- Check if the model is swapping in and out of VRAM (happens when multiple models are in use). Standardize on one model or ensure you have enough VRAM.
- Reduce `log_lines_per_check` to send less data to the LLM.
- Use the interval calculator (Settings → Models) to find the minimum safe poll interval for your setup.
- Use a smaller, faster model. `qwen2.5:7b-instruct` often outperforms 14B models at half the time.

### AI response is garbled or non-JSON

Some models (especially reasoning/thinking models like `deepseek-r1`) output chain-of-thought text before the JSON. DockLlama attempts to extract JSON from the response, but some models are worse at following format instructions. Switch to a model with better structured-output compliance (phi4, qwen2.5, llama3.1).

---

## Restart problems

### Container isn't restarting even though the AI says it should

Check these in order:

1. **Dry-run mode** — the most common cause. `dry_run: true` (the default) prevents all restarts. Set it to `false` in config or Settings when you're ready.
2. **Cooldown** — the container may have hit `max_restarts_per_hour` (default 3). Check the event log for cooldown entries.
3. **Blackout window** — an active blackout window suppresses actions for the container.

### Container keeps restart-looping

The boot-loop protection kicks in at `max_restarts_per_hour` (default 3). If a container is restart-looping:

1. The automatic restarts will stop after 3 attempts within an hour.
2. Check the event log for the root cause — the AI's evaluation should explain what's failing.
3. Fix the underlying issue before resetting cooldowns.

### Dependency group restarts wrong containers

Dependency groups restart all members in order when any member needs a restart. If the wrong containers are restarting, check your `dependency_groups` configuration — a container might be in a group it shouldn't be in.

---

## Dashboard problems

### Dashboard is stale / not updating

The dashboard uses Server-Sent Events (SSE) for live updates. If it stops updating:

- Refresh the page to re-establish the SSE connection.
- Check if a reverse proxy is buffering SSE responses — configure it to pass through `text/event-stream` without buffering.
- Check that the DockLlama container is still running: `docker logs dockllama --tail 10`.

### Health check shows failing but container is fine

Health checks are independent of log evaluation. A failing health check means the configured HTTP/TCP endpoint isn't responding as expected. Check:

- Is the URL/port correct?
- Is the expected status code right? (Some services return 204 or 301 instead of 200)
- Is the container's health endpoint on a different port than its main service?

---

## Reading the logs

The richest diagnostic is the event history in Insights → Recent Events. Set log level to `DEBUG` for verbose per-container evaluation detail. For DockLlama's own logs:

```bash
docker logs dockllama --tail 50
```

Common log patterns to look for:
- `Failed to parse Ollama response` — the model returned non-JSON. Consider switching models.
- `Cooldown active` — restart was blocked by the boot-loop protection.
- `Evaluation timeout` — the model took too long. Increase timeout or use a faster model.
