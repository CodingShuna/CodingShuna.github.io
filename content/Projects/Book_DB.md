---
title: Book_DB
description: SQLite collection database for manga and light novels with a React UI, statistics views and Docker deployment.
tags: [project, homelab, sqlite, sql, javascript, react, node, vite, echarts, docker, python]
---

Part of my [[Projects]], running in my [[Homelab]] under `books.home.arpa`. Status: active.

## What it's about
A bigger manga and light novel collection quickly gets confusing: volumes, editions, copies, pre-orders, spending. Book_DB stores the collection in SQLite with a normalized schema (series → edition → volume → copy) and provides statistics as SQL views. A small web UI with a Node API shows a dashboard, library, series and releases, and lets me create, edit and delete entries.

## Stack
- **SQLite** (via `node:sqlite`): one file, no database server. Statistics live as views in the schema, so they also work directly in any SQL client.
- **Node.js 24** with built-in `node:sqlite`: the API server needs no npm dependencies at runtime.
- **React 19 with Vite:** hot reload while developing, a static build for production.
- **ECharts:** dashboard charts (spending, publishers, formats, progress).
- **Docker** (multi-stage Dockerfile, Compose): reproducible deployment on my server; the database lives in a volume outside the image.
- **SQL migrations** (`migrations/NNN_*.sql`): numbered schema changes.

## Architecture
```mermaid
flowchart LR
    Browser["React UI"] -->|"GET /api/*"| API["Node API"]
    Browser -->|"POST/PATCH/DELETE /api/*"| API
    API -->|"read-only connection"| DB[("SQLite books.db")]
    API -->|"write connection"| DB
    Migr["migrations/*.sql"] -.->|"at startup, with backup"| DB
    API -.->|"host check via ALLOWED_HOSTS"| Browser
```

## Deployment
```mermaid
flowchart LR
    Dev["Development on my PC"] -->|"git push"| Gitea
    Gitea -->|"git pull"| Srv["Home server"]
    Srv -->|"docker compose up -d --build"| Cont["books container"]
    Cont -->|"on start"| Mig["Migrations + backup"]
```

Code lives in [[Gitea]], the data is deliberately *not* in the repo. Behind [[Caddy Reverse Proxy]].

## Highlights
- **Separate read and write paths:** the read connection is read-only. Writes use their own connection, check the hostname against an allow list and create a backup automatically before the first write after each start; the 10 newest backups are kept.
- **Automatic schema migrations:** pending migrations are applied at server start, with a backup first. The history shows how the schema evolved in production - publisher changes per volume, binding info, how half volumes (e.g. 5.5) count.
- **Business logic in the database:** progress, spending per month/year, duplicates, pre-orders and wish list are SQL views (`v_edition_progress`, `v_spend_year`, `v_duplicates`, …). The UI does no counting of its own.
- **Containerized:** the build stage builds the UI, the runtime image only contains Node, server, schema and migrations. A healthcheck probes the API, the container runs as an unprivileged user.
- **Reproducible demo data:** a Python script generates a demo database with about 20 series and 430 books, so the UI can be shown without my real collection.

## Learnings
- **File permissions with Docker volumes:** a missing data directory in the repo made Docker create it as root. Fix: commit the `data/` folder with a `.gitkeep`.
- **Schema changes as numbered migrations:** a broken migration was replaced by a new one (004 supersedes 003) instead of rewriting history - keeps existing databases consistent.
- **Separate data from code:** the production database stays outside the repo (`.gitignore`, volume), while demo data can be generated.
