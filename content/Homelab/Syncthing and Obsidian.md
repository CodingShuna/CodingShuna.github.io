---
title: Syncthing and Obsidian
description: Note sync without a cloud - Syncthing and Obsidian between my devices.
tags: [homelab, syncthing, obsidian, notes]
---

Part of [[Homelab]].

- Syncthing runs as a systemd service; its web UI only on loopback and reachable via [[Caddy Reverse Proxy]]
- My Obsidian vault lives on the server and is synced between my devices - directly, encrypted, without a cloud provider
- The server is the always-on node, so devices never need to be online at the same time

```mermaid
flowchart LR
    PC["PC (Obsidian)"] <-->|"Syncthing, encrypted"| Server["Home server (always on)"]
    Phone["Phone (Obsidian)"] <-->|"Syncthing, encrypted"| Server
```

This site itself started as an Obsidian vault and is published as a static website with Quartz.
