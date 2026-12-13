# FAQ

## What does DockLlama actually do?

It watches your Docker containers and tells you in plain words which ones need attention and what to do. First it
reads Docker's own facts (is it running, did it crash, is it restarting in a loop, was it killed for using too much
memory, is its health check failing). Then, if you have Ollama, a local AI reads the container's new log lines and
explains what's going on. You get a message when something breaks and when it recovers.

## How is this different from Uptime Kuma or Portainer?

Uptime monitors check that an address answers; Portainer shows you containers and lets you manage them. DockLlama
explains *what* is wrong and *what to do*, from the logs and Docker's facts, and shows the evidence. Its
[web page checks](How-Checks-Work#web-page-check) only use local addresses, so a Cloudflare error page can't make a
frozen app look fine.

## Do my logs leave my network?

No. The AI runs on your own Ollama server. Passwords and tokens in log lines are masked before anything is stored,
shown or sent. The only things that leave are the notifications you set up, to the services you choose.

## Do I need a GPU, or even AI?

No to both. Without AI, DockLlama still catches crashes, restart loops, out-of-memory kills, failing health checks and
frozen web pages. With Ollama on a computer without a graphics card, small models work, just slower. The setup guide
asks what your Ollama machine has and suggests a model that fits; [AI and models](AI-and-Models) explains testing.

## Can Ollama be on a different machine?

Yes. Ollama only answers on its own computer until you change one setting; [Installation](Installation#ollama-on-another-computer)
shows how for Windows, Mac, Linux and Docker.

## Which model should I use?

Let DockLlama test them on your own Ollama server (Settings → AI → Test all). The same model can score and run very
differently on different hardware, so results from someone else's computer are only a starting point.
DockLlama suggests one; you choose.

## Will DockLlama restart my containers?

Not unless you turn it on. Pick **Auto-restart** in Settings → Checking and fixing and choose the containers it may
restart. Even then it only restarts when a restart would help, within limits and outside quiet hours, and never crash
loops or out-of-memory kills (Docker already handles those). See [Restarts](Restarts).

## What happens if Ollama is down?

Containers show **Couldn't check** with the reason, never "fine". The rules that don't need AI keep working. After three
rounds in a row DockLlama sends one message saying it can't reach its AI server.

## How do I teach the AI what's normal for a container?

On the container's page, use **Tell DockLlama what's normal**, for example "This is a VPN. Brief reconnects are normal."
Advanced users can also write their own AI instructions (Settings → Advanced) and test them on every model first.

## Can it watch containers on other machines?

Yes, with a small helper, DockLlama Remote, on each other machine. It never sends container environment variables
(which can hold passwords). See [Watching other machines](Other-Machines).

## How do I back it up?

Settings → Backup. Backups are automatic (daily by default) and land in a `backups` folder next to the compose file.
See [Backup and restore](Backup-and-Restore).

---
*These pages are built from [`docs/`](https://github.com/o51r15/DockLlama/tree/v2/docs) in the repository for DockLlama 2.0.1.*
