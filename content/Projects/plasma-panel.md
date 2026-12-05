---
title: plasma-panel
description: Two KDE Plasma 6 widgets for a vertical panel – system stats (CPU, RAM, GPU, network) and Docker status, local and via the Portainer API.
tags: [project, qml, shell, plasma, docker, portainer, monitoring]
---

Part of my [[Projects]]. Status: active. Screenshot-level description: [[Container Widget]].

## What it's about
On a vertical KDE Plasma panel I want to see the system state without opening a window. This repo provides two Plasma applets: one shows CPU, temperatures, RAM, GPU, VRAM and network throughput; the other shows the status of all Docker containers on my PC and on a server. Containers can be started and stopped right from the widget.

## Stack
- **QML with the Plasma 6 API** (PlasmoidItem, Kirigami): native look and feel
- **POSIX shell** for the system sampler: reads `/proc`, `/sys` and `nvidia-smi`. If `nvidia-smi` is missing, GPU values fall back to 0.
- **Docker CLI** for local containers and the **Portainer REST API** (via `curl`) for the server – one central endpoint, no SSH needed
- **Symlink installer:** the repo stays the source of truth; Plasma and `~/.local/bin` point to it via `ln -sfn`

## Architecture
```mermaid
flowchart LR
    subgraph Panelstats
        QA[QML applet] -- "every 2 s" --> SH[bin/panelstats]
        SH --> PROC["/proc, /sys, nvidia-smi"]
        SH -- "key=value" --> QA
    end
    subgraph Dockerstatus
        QD[QML applet] -- "every 5 s" --> DL["docker ps -a"]
        QD -- "every 8 s, curl" --> PO[Portainer API]
        QD -- "start/stop" --> DL
        QD -- "start/stop, POST" --> PO
    end
```

## Highlights
- **Two standalone Plasma 6 applets** with compact and full representation.
- **Color thresholds per metric:** `lvl()` colors CPU, temperature, RAM and VRAM by configurable warning/critical limits (green, yellow, red), readable at a glance in a narrow panel.
- **Network rate from counter deltas:** the sampler stores counters in `$XDG_RUNTIME_DIR` and computes CPU load and throughput from the difference to the previous call.
- **Busy state for container controls:** each start/stop button locks until the command returns, then triggers a targeted refresh – no double clicks, no stale display.
- **No credentials in the repo:** the Portainer token lives outside the repo; `.gitignore` excludes `.env`, keys and certificates.

## Learnings
- **Shell script as a data source for QML:** the applet runs the script and parses a simple `key=value` line, so data collection stays testable and independent of the UI.
- **State across calls:** CPU load and network rate are deltas and need a stored previous value; the sampler falls back to 0 cleanly when it's missing.
- **Errors as a display state:** if the Portainer API is unreachable or the token is missing, the widget says "unreachable" instead of showing stale or empty numbers.
