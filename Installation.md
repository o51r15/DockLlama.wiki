# Installation

## Install

You need Docker. Save this as `docker-compose.yml` (or download it with the first line below) and start it:

```bash
curl -O https://raw.githubusercontent.com/o51r15/DockLlama/v2/docker-compose.yml
docker compose up -d
```

```yaml
services:
  dockllama:
    image: ghcr.io/o51r15/dockllama:latest
    container_name: dockllama
    restart: unless-stopped
    ports:
      - "8556:8556"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - dockllama-data:/app/data
      - ./backups:/app/backups
    extra_hosts:
      - "host.docker.internal:host-gateway"
volumes:
  dockllama-data:
```

Then open **`http://<this machine's IP>:8556`** in a browser. (On Linux, `hostname -I` shows the IP.)
A short setup guide takes it from there.

Runs on Docker Engine on Linux, Docker Desktop (Windows/Mac), Unraid and Synology, on Intel/AMD and
ARM (Raspberry Pi 4/5). Not supported yet: Podman and rootless Docker.

**Keep DockLlama off the internet.** Access to the Docker socket means control of the machine. The
socket is mounted without `:ro` on purpose: `:ro` doesn't stop changes through a socket, so it only
gives a false sense of safety.

## The setup guide

1. **Create a password.** (On a private network you can turn sign-in off instead, in the compose file;
   see [Setup in detail](Installation#running-without-a-password).)
2. **Connect your AI.** DockLlama looks for Ollama by itself. If nothing answers, it shows the one
   setting to change on Windows, Mac, Linux or Docker. No Ollama? Add it next to DockLlama with the
   snippet it gives you, or **continue without AI**: DockLlama still watches every container's state,
   crashes, restart loops, out-of-memory kills and health checks.
3. **Pick a model.** Tell it what the Ollama machine has (graphics card size), and DockLlama suggests a
   model. **Quick start** uses it right away and tests the others in the background; **Test all now**
   lets you watch every model being tested first. Suggested downloads are one click.
4. **Pick containers.** Running ones are ticked; DockLlama itself and the Ollama container aren't.
5. **Notifications** (optional): ntfy (recommended; free phone app, with a QR code), Discord,
   Telegram, Gotify, Pushover, email, or any Apprise URL. Send test, done.

Everything can be changed later in **Settings**, and the guide can be run again from Settings → Account.

## Forgot your password?

On the machine running DockLlama:

```bash
docker exec -it dockllama dockllama reset-password
```

# Setup in detail

## Ollama on another computer

Ollama only answers on its own computer unless you change one setting. If DockLlama runs on a
different machine (or in Docker on the same one), set `OLLAMA_HOST` on the Ollama machine:

- **Windows:** quit Ollama from the system tray, open *Edit environment variables for your account*,
  add `OLLAMA_HOST` = `0.0.0.0:11434`, start Ollama again, and allow private networks if the firewall asks.
- **Mac:** `launchctl setenv OLLAMA_HOST "0.0.0.0:11434"`, then quit and reopen Ollama.
- **Linux:** `sudo systemctl edit ollama.service`, add
  ```
  [Service]
  Environment="OLLAMA_HOST=0.0.0.0:11434"
  ```
  then `sudo systemctl daemon-reload && sudo systemctl restart ollama`.
- **Ollama in Docker:** publish the port (`ports: ["11434:11434"]`) and use that machine's IP.

Then type just the IP or name in DockLlama (it adds `http://` and `:11434`). Ollama 0.9.0 or newer is needed.

DockLlama looks for Ollama by itself at `host.docker.internal`, `ollama` (a container next to it) and
the Docker gateway, so on the same machine you often don't have to type anything.

## No Ollama yet

Install it from [ollama.com/download](https://ollama.com/download), on a computer with a graphics card
if you have one, or add it next to DockLlama in the same compose file:

```yaml
  ollama:
    image: ollama/ollama
    container_name: ollama
    restart: unless-stopped
    volumes:
      - ollama:/root/.ollama
```

and add `ollama:` under `volumes:` at the bottom. DockLlama finds it as `ollama:11434`. You can also
**continue without AI** and add it later in Settings → AI.

## Keeping the data in a folder

The compose file keeps DockLlama's database in a Docker volume. To use a folder instead, change
`dockllama-data:/app/data` to e.g. `./data:/app/data`. DockLlama makes that folder owned by its own
user (1000). To choose the owner yourself, set `PUID` and `PGID` (for example 99 and 100 on Unraid):

```yaml
    environment:
      PUID: "99"
      PGID: "100"
```

## Docker socket permissions

You don't need `--group-add` or a `user:` line. DockLlama starts as root just long enough to match
the Docker socket's group and fix the data folder's owner, then drops to its own user. If you add a
`user:` line yourself, DockLlama can't do that and will say it isn't allowed to use Docker.

## Time zone

The setup guide takes your browser's time zone, so quiet hours and the daily summary use your local
time without setting `TZ`.

## Running without a password

DockLlama asks for a password on first start. If it only runs on a private network and you don't want one, add this to the compose file and recreate the container (`docker compose up -d`):

```yaml
    environment:
      - DOCKLLAMA_LOGIN=off
```

Anyone who can open the page can then see your containers and restart them. This can only be switched in the compose file, not from the web page, so someone who opens the page can't turn the lock off. Remove the line to turn sign-in back on; you'll be asked to create a password if there isn't one.

---
*These pages are built from [`docs/`](https://github.com/o51r15/DockLlama/tree/v2/docs) in the repository for DockLlama 2.0.0.*
