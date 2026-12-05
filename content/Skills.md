---
title: Skills & Tech Stack
description: Technologies and skills I have used, each with a link to where I applied it.
tags: [skills, tech-stack, linux, networking, docker, devops]
---

Everything listed here is actually in use in my [[Homelab]] or my [[Projects]]. Instead of skill bars, each line says **where** I applied it.

## Linux and administration

| Skill | Evidence |
|---|---|
| Running Ubuntu Server and Arch Linux, daily driver Arch / CachyOS | [[Server Base]], [[dotfiles]] |
| systemd (services, sockets, overrides, user units, timers, sandboxing) | [[Cockpit]], [[bongocat-filter]], [[dotfiles]] |
| Package management (apt, pacman, AUR), users, groups, sudo | [[Server Base]], [[dotfiles]] |
| Shell scripting: Bash, POSIX sh, fish | [[bin]], [[Troubleshooting Log]] |
| Hardware troubleshooting (NIC, drivers, fans, sensors) | [[Troubleshooting Log]] |
| Linux input subsystem (evdev, uinput, udev rules) | [[bongocat-filter]] |

## Networking

| Skill | Evidence |
|---|---|
| DNS (Pi-hole, local domain, wildcard resolution) | [[Pi-hole DNS]] |
| Reverse proxy, virtual hosts, headers, WebSockets behind a proxy | [[Caddy Reverse Proxy]], [[Cockpit]] |
| TLS and an internal certificate authority (PKI) | [[Caddy Reverse Proxy]], [[Cockpit]] |
| DHCP, router DNS, layer-by-layer troubleshooting | [[Troubleshooting Log]] |
| SSH: keys, tunnels, host key warnings | [[Troubleshooting Log]] |
| Loopback binding and port planning | [[Homelab]], [[Plane]] |
| Network monitoring with nmap and Suricata | [[security-dashboard]] |
| Protocols by hand: CalDAV with PROPFIND/GET/PUT/DELETE and ETags | [[Radicale Calendar Sync]] |

## Containers and self-hosting

| Skill | Evidence |
|---|---|
| Docker and Docker Compose (30+ containers on 3 machines) | [[Docker Overview]] |
| Building images (multi-stage Dockerfile), healthchecks, non-root containers | [[Book_DB]] |
| Self-hosted services: Gitea, Pi-hole, Syncthing, Portainer, Plane, Radicale, NocoDB, OpenProject | [[Homelab]], [[Docker Overview]] |
| Matrix chat stack with bridges, calls and Traefik | [[Docker Overview]] |
| Monitoring via desktop widgets | [[Container Widget]], [[plasma-panel]] |

## Security and operations

| Skill | Evidence |
|---|---|
| Minimal attack surface: loopback bindings, registration disabled | [[Gitea]], [[Homelab]] |
| Docker socket only via a socket proxy | [[Docker Overview]] |
| Least privilege and systemd hardening | [[bongocat-filter]], [[bin]] |
| Keeping secrets out of Git (pattern + content checks) | [[dotfiles]], [[docker-stacks]], [[bin]] |
| Backups before changes and migrations | [[Book_DB]], [[Lessons Learned]] |
| Anomaly detection with a learned baseline | [[security-dashboard]] |
| Documenting failures with cause and fix | [[Troubleshooting Log]] |

## Development

| Skill | Evidence |
|---|---|
| Full stack: React, Vite, Node API, SQLite | [[Book_DB]] |
| SQL: schema design, views, indexes, numbered migrations | [[Book_DB]] |
| Python: asyncio, FastAPI, pytest | [[bongocat-filter]], [[security-dashboard]] |
| TypeScript: Obsidian plugin with a typed API client | [[Loggd Obsidian Plugin]] |
| QML / Qt Quick: KDE Plasma 6 widgets | [[weekboard]], [[codeclock]], [[plasma-panel]] |
| C# with Harmony: game modding without source code | [[shapez2 Mods]] |
| Git workflow with my own server, deployment via pull | [[Gitea]], [[Book_DB]] |
| Technical documentation: Obsidian, Mermaid, Quartz | this site |

## Keywords

Linux · Ubuntu · Arch · CachyOS · systemd · Bash · Docker · Docker Compose · Caddy · Traefik · Reverse proxy · DNS · Pi-hole · DHCP · TLS · PKI · SSH · Gitea · Git · Matrix · Syncthing · Cockpit · Portainer · nmap · Suricata · SQLite · SQL · Node.js · React · Vite · Python · FastAPI · TypeScript · QML · C# · Troubleshooting · Self-hosting · Documentation

## Not listed (yet)

Automated off-site backups and monitoring with alerting are still on my list (see [[Lessons Learned]]), so they don't appear as skills here.
