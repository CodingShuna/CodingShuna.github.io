---
title: Cockpit
description: Running Cockpit behind a reverse proxy with HTTPS.
tags: [homelab, cockpit, administration, systemd, tls]
---

Part of [[Homelab]]. Web UI for server administration (services, logs, resources, terminal) under `cockpit.home.arpa`.

## Configuration

- Cockpit only listens locally; `cockpit.socket` adjusted with a systemd override
- `cockpit.conf` sets the allowed `Origins` and `ProtocolHeader = X-Forwarded-Proto` so WebSockets work behind the proxy
- Both config files are collected via symlinks in `~/cockpit`, so I can find them without root

## Login over HTTPS

```mermaid
sequenceDiagram
    participant B as Browser
    participant C as Caddy (tls internal)
    participant K as Cockpit
    B->>C: HTTPS request (certificate from the internal CA)
    C->>K: Forward with X-Forwarded-Proto: https
    K-->>C: Login ok, cookie with Secure flag
    C-->>B: Cookie accepted (HTTPS)
    Note over B,K: Over plain HTTP the browser drops the Secure cookie - login loop
```

How I got to the final solution: [[Lessons Learned]].
