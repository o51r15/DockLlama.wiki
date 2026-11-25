> [!NOTE]
> **This page describes the original DockLlama (v1)**, kept for anyone still running it. DockLlama 2 works differently: see [Home](Home).

DockLlama runs as a **Docker container** (recommended) or directly from **source** with Python 3.12+.

---

## Requirements

- Docker host with `/var/run/docker.sock` accessible
- [Ollama](https://ollama.com) instance with at least one model pulled (can be on a different machine)
- Python 3.12+ (only if running from source)

---

## Docker

Pull the prebuilt image from GHCR:

```bash
docker pull ghcr.io/o51r15/dockllama:dev
```

Run it:

```bash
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

| Volume/Option | Purpose |
|---|---|
| `/var/run/docker.sock` | Read-only access to the Docker daemon for listing containers and pulling logs |
| `config.yaml` | Your configuration file (see [Configuration](v1-Configuration)) |
| `dockllama-data` | Named volume for the SQLite database — persists across container recreations |
| `TZ` | Timezone for log timestamps and digest scheduling |

The web UI is available at `http://your-server:8556`. On first launch, a setup wizard walks you through connecting to Ollama and adding containers.

### Non-root container

The Docker image runs as a non-root user (`dockllama`, UID 1000). To access the Docker socket, the container user must be in the Docker group. Pass your host's Docker group GID:

```bash
docker run -d \
  --name dockllama \
  --group-add $(stat -c '%g' /var/run/docker.sock) \
  ...
```

### Docker Compose

```yaml
services:
  dockllama:
    container_name: dockllama
    image: ghcr.io/o51r15/dockllama:dev
    restart: unless-stopped
    group_add:
      - "973"  # your Docker socket GID — run: stat -c '%g' /var/run/docker.sock
    ports:
      - "8556:8556"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./config.yaml:/app/config/config.yaml
      - dockllama-data:/app/data
    environment:
      - TZ=America/New_York

volumes:
  dockllama-data:
```

---

## From Source

```bash
git clone https://github.com/o51r15/DockLlama.git
cd DockLlama
cp config.example.yaml config.yaml
# Edit config.yaml — set your Ollama URL and containers

pip install -r requirements.txt
python -m dockllama config.yaml
```

Dependencies: FastAPI, uvicorn, httpx, pyyaml, apprise, docker.

---

## Updating

**Docker:**

```bash
docker stop dockllama && docker rm dockllama && docker rmi ghcr.io/o51r15/dockllama:dev
docker pull ghcr.io/o51r15/dockllama:dev
# Re-run with the same docker run command
```

> **Important:** You must `stop`, `rm`, and `rmi` the old image before pulling. Docker caches layers aggressively — `docker pull` alone may not fetch the latest build.

**From source:**

```bash
cd /path/to/DockLlama
git pull
pip install -r requirements.txt
# Restart the process
```

Your data (the `dockllama-data` volume and `config.yaml`) is preserved across updates. Database migrations run automatically on startup.

---

## Persistent data

All state lives in the SQLite database inside the data volume:

| Contents | Description |
|---|---|
| `dockllama.db` | Events, evaluations, container stats, baselines, cooldowns, benchmark results, prompts, health checks, knowledge base, pending patterns |

The database uses WAL mode for concurrent reads during evaluation cycles.
