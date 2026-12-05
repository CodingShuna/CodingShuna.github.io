---
title: docker-stacks
description: Local Docker Compose stacks for project and database tools, with a script that mirrors them into Git without secrets.
tags: [project, docker, docker-compose, bash, postgresql, rabbitmq, minio, caddy, kvm]
---

Part of my [[Projects]]. Status: active.

## What it's about
Several Docker services run on my PC (Plane, OpenProject, NocoDB) plus Windows VMs, and I want their Compose files versioned. The files live in their original folders, and their `.env` files contain credentials that don't belong in Git. So the repo mirrors the Compose files via `backup.sh` using a manifest and generates a `.env.example` per stack – with the key names, but without values.

## Stack
- **Docker Compose:** each service is a standalone file under `local/<name>/`
- **Bash:** `backup.sh` only uses standard tools (`cp`, `sed`, `grep`)
- **PostgreSQL 15, Valkey, RabbitMQ, MinIO:** Plane's backend services as containers
- **Caddy:** reverse proxy in front of the Windows VM's web viewer
- **dockur/windows:** Windows 11 as a container (needs `/dev/kvm` and `/dev/net/tun`), resources set via environment variables

## Architecture
```mermaid
flowchart LR
    M[manifest.txt] --> B[backup.sh]
    H[Compose files in their original folders] --> B
    H -. .env read only .-> B
    B --> L[local/name/compose file]
    B --> E[local/name/.env.example without values]
    L --> G[Git repo]
    E --> G
    G --> S[Gitea sync]
```

## Highlights
- **Secret-free mirroring:** `backup.sh` strips all values from `KEY=value` lines and drops comment lines containing words like pass, secret, token or key. The `.env` itself is never copied.
- **Manifest-driven:** `manifest.txt` (name|path) decides which stacks are mirrored; missing sources are skipped without aborting.
- **A big Plane stack:** 13 services with YAML anchors, variables with defaults and a `migrator` that must succeed before the backend starts.
- **Windows VMs in containers:** two variants (web viewer and VNC), configured purely through Compose.

## Learnings
- Security-relevant defaults differ between stacks – bind addresses should be set deliberately per stack instead of trusting the defaults.
- "Generate a template without values" is a pattern that transfers to any project: key names stay versioned, values stay local.
