# DockLlama 2

<img src="https://github.com/o51r15/DockLlama/raw/v2/assets/banner.svg" alt="DockLlama" width="600">

DockLlama watches your Docker containers and tells you, in plain words, which ones need attention
and what to do about it. It reads Docker's own information (crashes, restart loops, out-of-memory
kills, health checks) and, if you have [Ollama](https://ollama.com), uses a local AI to read the
containers' logs. Your logs never leave your network.

Everything is set up from the web page: no config files, no group IDs, nothing to edit.

This is DockLlama 2, a full rewrite. The original version is kept at the [`v1-final`](https://github.com/o51r15/DockLlama/tree/v1-final) tag.
If you're coming from it, see [Upgrading from v1](Upgrading-from-v1), which also covers what v1 taught us.

![Dashboard](https://github.com/o51r15/DockLlama/raw/v2/docs/screenshots/dashboard.png)

| A container's page | Model testing in Settings → AI |
| --- | --- |
| ![Container page](https://github.com/o51r15/DockLlama/raw/v2/docs/screenshots/container.png) | ![Settings, AI](https://github.com/o51r15/DockLlama/raw/v2/docs/screenshots/settings-ai.png) |

To install, see [Installation](Installation).

## What you get

- A dashboard that puts problems first, each with a plain status, a one-line explanation,
  what to do, and the evidence (the log lines and Docker facts behind it). Everything that's fine
  is a small tile. Works on a phone.

  | Shown | Means |
  |---|---|
  | Working fine | Nothing to do |
  | Needs a look | A minor issue; it's still working |
  | Having problems | Something is wrong |
  | Down or failing | It's down, crashing or about to fail |
  | Stopped | It exited normally or someone stopped it (no alert) |
  | Couldn't check | DockLlama couldn't check it, with the reason |

- A page per container: history, CPU and memory for the last day, recent logs (with passwords and
  tokens masked), Check now, Restart, and Tell DockLlama what's normal ("This is a VPN; brief
  reconnects are normal").
- Messages when something breaks and when it recovers, not every check. Optional "still broken"
  reminders, a daily summary, and quiet hours.
- Web page checks for containers that freeze but keep running: DockLlama opens the container's own
  page on your network and notices when it stops answering. See [How checks work](How-Checks-Work#web-page-check).
- Optional automatic restarts, off by default, for the containers you choose, and only when a
  restart would help. See [Restarts](Restarts).
- Model testing on your own computer. Every model can be tested with the same 8 practice
  questions; DockLlama suggests the best one for your hardware, and you choose.
- Other Docker machines on the same dashboard, with a small helper (DockLlama Remote). See
  [Watching other machines](Other-Machines).
- Backups of all settings and history, automatic and on demand; restore only the parts you pick.
  See [Backup and restore](Backup-and-Restore).
- Your own AI instructions for advanced users, testable on every model before you use them.

## Pages

- [Installation](Installation)
- [AI and models](AI-and-Models)
- [How checks work](How-Checks-Work)
- [Notifications](Notifications)
- [Restarts and quiet hours](Restarts)
- [Watching other machines](Other-Machines)
- [Backup and restore](Backup-and-Restore)
- [Upgrading from v1](Upgrading-from-v1)
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)

Running the original version? Its pages are kept under **v1 (original)** in the sidebar.

---
*These pages are built from [`docs/`](https://github.com/o51r15/DockLlama/tree/v2/docs) in the repository for DockLlama 2.0.1.*
