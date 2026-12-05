---
title: Docker Overview
description: All containers on PC, VPS and home server at a glance.
tags: [homelab, docker, containers, matrix, docker-compose, portainer]
date: 2026-10-12
---

Part of [[Homelab]]. Live view: [[Container Widget]]. Snapshot from October 2026 - the numbers grow over time.

| Machine | Containers | Role |
|---|---|---|
| **PC** | 4 | Development and project tools |
| **VPS** | 12 | Public server, Matrix stack |
| **Home server** | 16+ | LAN server, see [[Server Base]] |

The VPS and the home server are **two separate servers** with different jobs.

## PC

| Container | Purpose |
|---|---|
| `nocodb` | No-code UI for databases |
| `openproject` | Project management |
| `windows` + proxy | Windows in a container (for the odd Windows-only tool) |

## VPS - self-hosted Matrix chat

A fully self-hosted Matrix stack with bridges to other messengers:

| Container | Purpose |
|---|---|
| `matrix-synapse` | Matrix homeserver |
| `matrix-client-element` | Element web client |
| `matrix-postgres` | Database for Synapse |
| `matrix-traefik` | Reverse proxy and TLS |
| `matrix-mautrix-discord` | Bridge to Discord |
| `matrix-mautrix-whatsapp` | Bridge to WhatsApp |
| `matrix-livekit-server` | Audio/video calls |
| `matrix-livekit-jwt-service` | Access tokens for LiveKit |
| `matrix-exim-relay` | Outgoing mail |
| `matrix-static-files` | Static files (e.g. `.well-known`) |
| `matrix-container-socket-proxy` | Restricted access to the Docker socket |
| `portainer` | Container management web UI |

Worth pointing out: the Docker socket is not mounted directly but exposed through a socket proxy (fewer privileges for the services), and thanks to the bridges the stack works as one central inbox for several chat services.

### Matrix stack architecture (simplified)

```mermaid
flowchart LR
    User["User / Element app"] --> Traefik
    Traefik --> Element["Element Web"]
    Traefik --> Static["Static files"]
    Traefik --> Synapse
    Traefik --> JWT["LiveKit JWT"]
    JWT --> LiveKit["LiveKit server"]
    Synapse --> PG[("Postgres")]
    Synapse --> Mail["Exim relay"]
    Discord["mautrix-discord"] <--> Synapse
    WhatsApp["mautrix-whatsapp"] <--> Synapse
    Discord --- DiscordNet(("Discord"))
    WhatsApp --- WANet(("WhatsApp"))
    Portainer -->|"manages"| Sock["Socket proxy"]
    Sock --> Docker[("Docker")]
```

## Home server

`caddy`, `pihole`, `gitea`, `books` - details in [[Caddy Reverse Proxy]], [[Pi-hole DNS]], [[Gitea]] and [[Book_DB]]. Added later: `radicale` ([[Radicale Calendar Sync]]).

Plus the Plane stack with 12 containers (`web`, `space`, `admin`, `live`, `api`, `worker`, `beat-worker`, `plane-db`, `plane-redis`, `plane-mq`, `plane-minio`, `proxy`), see [[Plane]].
