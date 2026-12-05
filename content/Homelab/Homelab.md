---
title: Homelab
description: Overview of my homelab – home server, PC and VPS with 30+ Docker containers.
tags: [homelab, selfhosting, docker, linux, networking]
---

My homelab consists of three machines: my **PC**, a public **VPS** and a **home server** in my LAN – together running 30+ containers (see [[Docker Overview]], live view in [[Container Widget]]). The notes below mostly describe the **home server**. The VPS (Matrix chat) is a separate machine with its own job. Both servers are maintained entirely by me.

The home server is a small Ubuntu machine that hosts Git, DNS with ad blocking, file sync, server management, project management, a calendar server and my own web app. Everything runs with Docker Compose, everything sits behind a reverse proxy, and everything is reachable under its own `*.home.arpa` name.

## Overview

| Building block | Job | Details |
|---|---|---|
| [[Server Base]] | Ubuntu 26.04 LTS, 15 GB RAM | Foundation, resources, folder layout |
| [[Caddy Reverse Proxy]] | One entry point per hostname | Internal CA for HTTPS |
| [[Pi-hole DNS]] | DNS + ad blocker + local names | Wildcard `*.home.arpa` |
| [[Gitea]] | My own Git server | Registration disabled |
| [[Plane]] | Project management (issues, cycles, boards) | Compose stack, 12 containers |
| [[Radicale Calendar Sync]] | CalDAV server for desktop widget and phone | Two-way sync without a cloud |
| [[Syncthing and Obsidian]] | Note sync between devices | Peer-to-peer, no cloud provider |
| [[Cockpit]] | Web UI for server administration | Behind Caddy with TLS |
| [[Book_DB]] | My own web app for my manga collection | React + Node + SQLite |
| [[Docker Overview]] | All containers on PC, VPS and home server | Matrix stack on the VPS |
| [[Container Widget]] | Desktop widget for PC + VPS | CPU/RAM per container |
| [[Troubleshooting Log]] | Symptoms, causes, fixes, status | Real-world debugging |

## Architecture

### The three machines

```mermaid
flowchart TB
    Me(["Me / Browser"])
    subgraph PC["PC"]
        direction TB
        P1["NocoDB"]
        P2["OpenProject"]
        P3["Windows VM + proxy"]
    end
    subgraph SS["Home server (LAN)"]
        direction TB
        S1["Caddy"]
        S2["Pi-hole"]
        S3["Gitea"]
        S4["Book_DB"]
        S5["Plane (12)"]
        S6["Radicale"]
    end
    subgraph VPS["VPS (public)"]
        direction TB
        V1["Matrix stack"]
        V2["Portainer"]
    end
    Me --> PC
    Me --> SS
    Me --> VPS
    W["Container widget"] -.-> PC
    W -.-> VPS
```

### Services on the home server

```mermaid
flowchart LR
    Client["Laptop / phone"] -->|"1 DNS query"| PiHole["Pi-hole"]
    PiHole -->|"2 answer: server"| Client
    Client -->|"3 HTTP / HTTPS"| Caddy
    Caddy --> Gitea
    Caddy --> PiHole
    Caddy --> Cockpit
    Caddy --> Syncthing
    Caddy --> Books["Book_DB"]
    Caddy --> Radicale["Radicale"]
    Caddy --> Plane
```

Only Caddy listens on ports 80/443 in the LAN. All other services bind to loopback and are only reachable through the proxy (exceptions: DNS and Git over SSH, see the respective notes).

## What this project shows

- Running containers with Docker Compose and `restart: unless-stopped`
- Networking basics: DNS, reverse proxy, TLS with an internal CA
- Minimal attack surface: loopback bindings, disabled registration
- Backups before risky changes ([[Lessons Learned]])
- Building, versioning and deploying my own software ([[Book_DB]])

## Next steps

- Move the whole LAN from HTTP to HTTPS
- VPN into the home network (WireGuard via the VPS)
- Shared network folder
- Automatic dev log (Gitea → review → GitHub)
