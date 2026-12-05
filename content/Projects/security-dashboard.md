---
title: security-dashboard
description: Python dashboard for the home network - collects nmap, OPNsense and Suricata data and reports unusual activity as findings.
tags: [project, python, fastapi, sqlite, docker, nmap, suricata, security]
---

Part of my [[Projects]]. Status: prototype.

## What it's about
In a home network it's hard to see which devices connect, which ports are open or who is running port scans. secdash collects this raw data from nmap, the OPNsense firewall and Suricata at fixed intervals and normalizes it into events. Detectors evaluate the events and create findings with a severity and evidence, which can be acknowledged, ignored or marked as "normal" in the web dashboard. A learning phase first records the normal state, so afterwards only deviations are reported.

## Stack
- **Python 3.11+** with type annotations and dataclasses
- **FastAPI and uvicorn:** HTTP API and the static dashboard page, protected by a bearer token
- **SQLite:** plenty for a home network - events, findings, baseline, collector status and a key-value store in one file
- **nmap:** ping scan for hosts and port scan for open ports; also yields MAC addresses within the same network
- **Docker Compose:** runs with `network_mode: host` and `NET_RAW`/`NET_ADMIN`, because nmap has no ARP view of the LAN otherwise
- **pytest and httpx:** scenario tests (events in, expected findings out) and API tests

## Architecture
```mermaid
flowchart LR
    C1[nmap_hosts] --> E[Engine]
    C2[nmap_ports] --> E
    C3[opnsense] --> E
    C4[suricata] --> E
    E --> DB[(SQLite: events, baseline)]
    E --> D1[new_port]
    E --> D2[unknown_host]
    E --> D3[portscan]
    E --> D4[suricata_alert]
    D1 --> F[(Findings)]
    D2 --> F
    D3 --> F
    D4 --> F
    F --> API[FastAPI + dashboard]
```

## Highlights
- **Plugin system via decorators:** collectors and detectors register with `@collector` and `@detector`. Custom plugins are single `.py` files in a plugin directory, no change to the core. Options come from the TOML config.
- **Fault isolation per collector:** if a collector fails, the error is stored with a timestamp in `collector_status`; all other collectors and detectors keep running.
- **Deduplication via fingerprints:** identical open findings aren't created twice; a `count` field is incremented instead.
- **Baseline with learning phase:** seen hosts and ports are stored in a baseline. During the configurable learning period the detector creates no findings, afterwards only deviations.
- **API protection:** with a token set, a dependency checks every request using `hmac.compare_digest` (constant-time comparison).

## Learnings
- **Fight false positives with a baseline, not rigid rules:** you don't have to register every home device up front - you consciously confirm only what's new.
- **Security vs. functionality:** MAC addresses require host networking and raw capabilities for nmap, which widens the container's attack surface. The Compose file documents this trade-off right in the code.
- **Separate collection from evaluation:** collectors only produce events, detectors only work on events. So detectors can be tested with pure event sequences - no real network or nmap needed.
