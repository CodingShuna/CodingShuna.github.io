---
title: Gitea
description: Self-hosted Git server with registration disabled.
tags: [homelab, git, gitea, selfhosting, security]
---

Part of [[Homelab]]. My own Git server under `gitea.home.arpa`, reachable via [[Caddy Reverse Proxy]].

- Web UI only on loopback; Git over SSH on its own port so the system's SSH service stays untouched
- **Registration disabled** (`DISABLE_REGISTRATION`) – only accounts I create myself
- Data in a bind mount (`./data`), timezone taken from the host
- Before reworking the config I took a full `gitea dump` (see [[Lessons Learned]])

```mermaid
flowchart LR
    Dev["Developer"] -->|"HTTP via Caddy"| Web["Web UI"]
    Dev -->|"Git over SSH"| SSH["Git SSH port"]
    Web --> Gitea
    SSH --> Gitea
    Gitea --> Data[("Bind mount ./data")]
```

Among other things it hosts the code of [[Book_DB]]; updates are deployed with `git pull` on the server. A small script also syncs my projects here automatically, with a secret check before every push (see [[bin]]).
