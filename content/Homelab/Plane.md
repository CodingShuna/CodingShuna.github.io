---
title: Plane
description: Self-hosted project management (Plane Community Edition) with Docker Compose behind Caddy.
tags: [homelab, plane, project-management, docker-compose, selfhosting, caddy]
date: 2026-10-18
---

Part of [[Homelab]]. Plane Community Edition is an open-source project management tool (issues, cycles, modules, boards). It runs on the home server under `plane.home.arpa`, reachable via [[Caddy Reverse Proxy]].

## Stack

The official Compose stack from the Plane release (`docker-compose.yml` + `variables.env`): 13 services, 12 of them running permanently.

| Service | Job |
|---|---|
| `web`, `space`, `admin`, `live` | Frontend, public view, admin UI ("god mode"), live server |
| `api`, `worker`, `beat-worker` | Django backend, background jobs, scheduler |
| `migrator` | Database migration – runs once at startup and exits |
| `plane-db` | PostgreSQL 15 |
| `plane-redis` | Valkey (Redis-compatible) as cache |
| `plane-mq` | RabbitMQ as message queue |
| `plane-minio` | S3-compatible storage for uploads |
| `proxy` | Plane's internal Caddy, routing to web/api/space/admin/live |

```mermaid
flowchart LR
    Browser --> Caddy["Caddy (host)"]
    Caddy -->|"loopback"| Proxy["Plane proxy"]
    Proxy --> Web
    Proxy --> API
    Proxy --> Admin
    Proxy --> Space
    Proxy --> Live
    API --> DB[("Postgres")]
    API --> MQ["RabbitMQ"]
    API --> Redis["Valkey"]
    API --> MinIO[("MinIO")]
    Worker --> MQ
    Worker --> DB
```

## Setup

Directory `~/plane` on the home server, started with `docker compose up -d`.

Changed values in `.env` (permissions 600):

- `APP_DOMAIN=plane.home.arpa` – `WEB_URL` and `CORS_ALLOWED_ORIGINS` derive from it
- `SECRET_KEY`, `LIVE_SERVER_SECRET_KEY` and the Postgres password regenerated with `openssl rand -hex` (the defaults are publicly known)
- `DATABASE_URL` set explicitly, because the default has the password `plane` hard-coded and wouldn't match the new one

Changed in the Compose file:

- The Plane proxy publishes only a loopback port instead of `80` and `443`. Those two are taken by the host's Caddy, and loopback follows the same principle as all other services.

Route in the Caddyfile, then `caddy reload` – no restart needed. Name resolution needed nothing at all: the `*.home.arpa` wildcard in [[Pi-hole DNS]] already covers it.

## Operation

- The first start takes one to two minutes: the `migrator` builds the database schema, meanwhile the API answers with 502.
- The instance is set up once via `/god-mode/` (create the admin account). The account only exists in the local database – no link to a Plane cloud account.
- Access only from the home network.
- Data lives in named Docker volumes (`pgdata`, `uploads`, `redisdata`, …).
- Updating: fetch the new release files, `docker compose pull && docker compose up -d`.

## Pitfalls

- **Wrong target host:** my PC and the home server are in the same network. `plane.home.arpa` points to the server via DNS, but I had first started Plane on the PC. The answer came from the server's Caddy (redirect to HTTPS), not from Plane. Lesson: check where a name *really* points before deploying.
- **Port collisions:** 80/443 are taken by the host's Caddy, the next obvious port by Pi-hole. Check with `ss -tlnp` first.
- **Hard-coded password** in `DATABASE_URL`, see above.

## Still open

- Backups of the volumes (Postgres dump and MinIO data) aren't set up yet.
- Mail (invites, password reset) isn't configured – not needed for a single user.
