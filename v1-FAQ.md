> [!NOTE]
> **This page describes the original DockLlama (v1)**, kept for anyone still running it. DockLlama 2 works differently: see [Home](Home).

## What does DockLlama actually do?

It monitors your Docker containers by pulling their logs, preprocessing them into structured summaries, and sending those summaries to a local LLM (via Ollama) for health evaluation. The AI returns a structured verdict: status, health score, confidence, root cause, and recommended action. If something is wrong and dry-run is off, it can restart the container automatically.

## How is this different from Uptime Kuma or Portainer?

Uptime monitors tell you *that* a container is down. Log aggregators (Loki, ELK) collect logs but leave analysis to you. DockLlama uses an LLM to explain *what* failed, *why*, and what to do about it, with root cause classification and scored confidence. It also does this entirely locally with no cloud dependency.

## Do I need a GPU?

Not strictly. Ollama can run models on CPU, but it will be slow. A dedicated GPU with at least 4 GB VRAM is recommended. Even a modest GPU running a 3B model like `llama3.2:3b` produces useful results, because the preprocessor does the heavy lifting.

## Can Ollama be on a different machine?

Yes. Set `ollama.base_url` to point at the remote Ollama instance (e.g., `http://192.168.1.100:11434`). DockLlama communicates over HTTP.

## Will DockLlama restart my containers?

Only if `dry_run: false` *and* the AI recommends a restart *and* cooldown limits haven't been hit. By default, `dry_run` is `true`: DockLlama evaluates and reports but takes no action. Leave it on until you're confident in your configuration.

## What happens if Ollama is down?

The evaluation cycle logs an error and skips. Containers are not affected. Health check monitoring (HTTP/TCP) continues independently if configured. The dashboard shows the last successful evaluation. When Ollama comes back, evaluations resume automatically.

## How do I teach the AI what's normal for my container?

Three ways, from simplest to most detailed:

1. **Context prompt**: a sentence or two in Settings → Prompts explaining what the container does and what's expected. Example: "This is a BitTorrent client. DHT errors and tracker timeouts are normal."

2. **Known patterns**: tag specific log patterns as `routine` so the AI doesn't flag them. The AI sees these tags in its prompt.

3. **Scoring references**: few-shot examples showing the AI exactly what score to give for specific log scenarios.

## My container shows "unknown" status

This means no evaluation has completed yet. Common causes: the container was just added, Ollama is unreachable, or the model is still loading. Check the Ollama connection from Settings → Models.

## The AI keeps flagging routine errors as degraded

Add those error patterns as "routine" known patterns in Settings → Prompts for that container. The AI's prompt will include these tags and it will learn to ignore them. This is the most common tuning needed.

## Can I use different models for different containers?

Yes. Set `model_override` in the container's config (or via Settings → Containers) to use a larger, more accurate model for critical containers while the rest of the fleet uses the default.

## How much VRAM do I need?

Depends on the model. See the [Models](v1-Models) page for size requirements. The smallest usable model (`llama3.2:3b`) needs about 2 GB. The best performer (`phi4:latest`) needs about 9 GB. You can only run one model at a time on most setups; Ollama swaps models as needed.

## Where is my data stored?

In a SQLite database inside the `dockllama-data` Docker volume (or at the path set by `monitoring.db_path`). This contains all events, evaluations, stats, prompts, health checks, benchmark results, and container knowledge. Mount it as a named volume so it survives container recreation.

## Can I run it without Docker?

Yes. Clone the repo, install requirements, and run `python -m dockllama config.yaml`. You still need Docker on the host for container monitoring (DockLlama accesses the Docker daemon via the socket or TCP). See [Installation](v1-Installation).

## Does it support Docker Compose?

DockLlama monitors individual containers regardless of how they were started. It reads container names from the Docker daemon. Compose groups and dependency groups are a DockLlama concept for coordinating restarts; they don't require Docker Compose.
