---
title: Radicale Calendar Sync
description: Own CalDAV server behind Caddy – desktop calendar widget and phone stay in sync without a cloud.
tags: [homelab, radicale, caldav, calendar, docker, sync, android, qml]
date: 2026-11-29
---

Part of [[Homelab]]. The calendar in [[weekboard]] (a KDE Plasma widget) and my phone should show the same events – without Google or any other cloud. So **Radicale** runs as a CalDAV server on the home server under `kalender.home.arpa`.

## Setup

```mermaid
flowchart LR
    W["weekboard widget (PC)"] <-->|"CalDAV over HTTP"| C["Caddy"]
    H["Phone: DAVx⁵ + Fossify Calendar"] <-->|"CalDAV"| C
    C -->|"reverse_proxy, loopback"| R["Radicale (container)"]
    R --> D[("Calendar data as .ics files")]
    P["Pi-hole"] -.->|"resolves kalender.home.arpa"| W
    P -.-> H
```

- **Server:** container with `python:alpine` + `radicale` + `passlib[bcrypt]`, login via `htpasswd` (bcrypt). The port is bound to loopback only, reachable only through [[Caddy Reverse Proxy]].
- **Name:** the wildcard in [[Pi-hole DNS]] already covers `kalender.home.arpa`. Only one Caddyfile entry was needed.
- **Deployment:** Compose folder in the weekboard repo on [[Gitea]], deployed with `git pull` and `docker compose up -d --build`. Password file and calendar data are in `.gitignore`.

## How the sync works

The widget speaks CalDAV itself, without a helper program. QML can send `PROPFIND` but not `REPORT`. So the widget lists URLs and ETags via `PROPFIND` (depth 1) and only downloads changed events via `GET`.

```mermaid
flowchart TD
    A["Start, every 5 min, 4 s after a change"] --> B["PROPFIND: list with ETags"]
    B --> C{"Server ETag new?"}
    C -->|"yes"| D["GET, apply locally (server wins)"]
    C -->|"no"| E{"Changed locally (hash)?"}
    E -->|"yes"| F["PUT with If-Match"]
    E -->|"no"| G["do nothing"]
    B --> H["deleted locally: DELETE / deleted on server: delete locally"]
```

- **Change detection:** an ETag per event on the server side, a hash over the relevant fields on the local side. The last known state is stored in the widget settings.
- **Conflicts:** if both sides changed, the server wins. `If-Match` and `If-None-Match` prevent accidental overwrites.
- **Custom fields:** priority, urgency, color and done state travel as `X-WB-…` properties. If a phone app drops them, the local values are kept.
- **Times:** events are written as local time without a timezone. Weekly rules like Tue/Thu/Sat are exported as `RRULE` with `BYDAY`; the start is set to the first real occurrence.
- **Limits:** backlog items without a date stay local. Rules like "every two weeks" or "ten times" can't be represented in the widget. Single modified occurrences of a series coming from the phone are ignored.

## Phone

- **DAVx⁵** fetches the calendar via the user URL (`…/<user>/`) and writes it into Android's calendar storage. "Read-only" stays off so changes flow back.
- **Fossify Calendar** displays it. CalDAV sync has to be enabled in its settings and the calendar selected.

## Tested

The sync was tested against a local Radicale first: upload, an event from the phone with timezone and weekly rule, edit and delete on the PC, and a follow-up run without changes that does nothing. Problems from the build: [[Troubleshooting Log]] (section "Calendar sync").

## What this project shows

- Understanding a protocol instead of using a library: CalDAV with only `PROPFIND`, `GET`, `PUT`, `DELETE`
- Two-way sync with ETags, hashes and a conflict rule
- Plugging a new service into the existing setup without any DNS change
