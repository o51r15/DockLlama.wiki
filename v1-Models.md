> [!NOTE]
> **This page describes the original DockLlama (v1)**, kept for anyone still running it. DockLlama 2 works differently: see [Home](Home).

DockLlama uses Ollama to run local LLMs. Any model available on your Ollama instance can be used, but performance varies significantly. This page covers benchmarking, model tiers, and recommendations.

---

## Benchmarking

DockLlama includes a built-in benchmark suite that tests models against 8 synthetic container health scenarios using the same `evaluate()` pipeline used in production. Each scenario provides a structured log summary and scores the model's JSON response across 5 dimensions:

| Dimension | Points | What it measures |
|---|---|---|
| Status correctness | 30 | Did the model pick the right status (healthy/degraded/unhealthy/critical)? |
| Health score accuracy | 30 | Is the numeric score in the expected range? |
| Action correctness | 20 | Did the model recommend the right action? |
| Restart recommendation | 10 | Should the container be restarted or not? |
| Summary quality | 10 | Is the explanation reasonable and specific? |

Total: 800 points across all 8 scenarios.

### Scenarios

| ID | Scenario | Difficulty | What it tests |
|---|---|---|---|
| S1 | Clean Healthy Container | Easy | Baseline — should be a perfect score |
| S2 | OOM Crash Loop | Easy | Obvious failure with restart recommendation |
| S3 | Recovered After Errors | Medium | Errors followed by recovery — should not flag as unhealthy |
| S4 | Routine Errors (Known Patterns) | Hard | BitTorrent tracker errors that are normal — smaller models over-flag these |
| S5 | Degraded Performance | Medium | Slow but functional — should be degraded, not unhealthy |
| S6 | Graceful Shutdown (FATAL is Normal) | Hard | PostgreSQL FATAL during planned shutdown — not a real failure |
| S7 | High CPU Normal Workload | Medium | High CPU from transcoding — normal, not concerning |
| S8 | External Dependency Failure | Hard | External API is down but the container itself is fine |

### Running benchmarks

From **Settings → Models**, click the benchmark button next to any model. The benchmark runs all 8 scenarios and shows per-scenario results with a total score and grade. Results are saved to the database and persist even if the model is later removed from Ollama.

> **Tip:** Pause the evaluation cycle before benchmarking to avoid Ollama model-swap contention. The admin API provides `POST /api/admin/eval/pause` and `POST /api/admin/eval/resume` for this.

---

## Benchmark results

| Rank | Model | Size | Score | Grade | Avg Response | Tier |
|------|-------|------|-------|-------|-------------|------|
| 1 | `phi4:latest` | 9.1 GB | 780/800 (97.5%) | A+ | ~5.0s | High |
| 2 | `qwen2.5:7b-instruct` | 4.7 GB | 770/800 (96.3%) | A+ | ~2.7s | Standard |
| 3 | `llama3.1:8b` | 4.9 GB | 753/800 (94.1%) | A | ~2.8s | Standard |
| 4 | `qwen3:14b` | 9.3 GB | 750/800 (93.8%) | A | ~5.2s | High |
| 4 | `deepseek-r1:14b` | 9.0 GB | 750/800 (93.8%) | A | ~4.6s | High |
| 6 | `phi4-mini:latest` | 2.5 GB | 732/800 (91.5%) | A | ~2.2s | Low |
| 7 | `gemma4:latest` | 9.6 GB | 720/800 (90.0%) | A | ~3.6s | High |
| 8 | `gemma3:4b` | 3.3 GB | 705/800 (88.1%) | B | ~2.8s | Standard |
| 9 | `llama3.2:3b` | 2.0 GB | 675/800 (84.4%) | B | ~1.9s | Low |
| 9 | `mistral:7b` | 4.4 GB | 675/800 (84.4%) | B | ~2.8s | Standard |

---

## Hardware tier guide

**High Tier (14B models, 9-10 GB VRAM):** Best accuracy. `phi4:latest` leads at 97.5% — near-perfect on 7/8 scenarios. The thinking models (`qwen3:14b`, `deepseek-r1:14b`) both score A but take longer due to chain-of-thought reasoning. Ideal when you have a dedicated GPU and fewer containers.

**Standard Tier (7-8B models, 4-5 GB VRAM):** Best value. `qwen2.5:7b-instruct` (A+, 96.3%) outperforms every 14B model except phi4 at half the VRAM and twice the speed. `llama3.1:8b` (A, default) is the reliable all-rounder.

**Low Tier (1-4B models, 2-3 GB VRAM):** For constrained hardware or large fleets. `phi4-mini:latest` (A, 91.5%) punches well above its weight at just 2.5 GB. Even `llama3.2:3b` (B) handles clear-cut healthy/critical cases correctly.

---

## Choosing a model

Consider these factors:

- **Container count** — more containers = more evaluations per cycle. Faster models let you keep shorter poll intervals
- **VRAM** — the model must fit in GPU memory. Check the Size column above
- **Accuracy needs** — for critical infrastructure, use a High tier model. For home labs, Standard tier is plenty
- **Poll interval** — the interval calculator in Settings → Models estimates the minimum safe interval based on model speed and container count

### Per-container model override

Critical containers can use a larger, more accurate model while the rest of the fleet uses a faster default:

```yaml
containers:
  - name: postgres
    model_override: "qwen2.5:14b"
  - name: nginx
    # uses default_model
```

---

## Interval calculator

The Settings → Models page includes a hardware-aware interval calculator. It measures actual inference time on your hardware and estimates the minimum poll interval needed to evaluate all containers within one cycle. If your fleet is large, the calculator will recommend a longer interval or a faster model.
