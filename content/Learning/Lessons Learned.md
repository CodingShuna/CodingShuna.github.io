---
title: Lessons Learned
description: The most important takeaways from building my homelab.
tags: [homelab, lessons-learned, troubleshooting, backup, devops]
---

From building my [[Homelab]]. All problems with symptom, cause, fix and status: [[Troubleshooting Log]].

## Cockpit behind a reverse proxy

Several attempts until it worked: first a plain HTTP proxy, then tweaking host headers and origins, because Cockpit only accepts WebSockets from allowed origins. The clean solution was HTTPS via the internal CA of [[Caddy Reverse Proxy]] plus matching `Origins` and `ProtocolHeader` in the Cockpit config. Takeaway: with login problems behind a proxy, check origin, protocol header and host first - don't touch passwords.

## Mounts and config files

Don't edit single bind-mounted files with `sed -i` (new inode - the container keeps seeing the old file). Write with `cat >` or mount the folder instead. Details: [[Troubleshooting Log]].

## Network problems in order

Link first, then driver, then DHCP and DNS. Before touching drivers or the kernel, write down the current state and know the way back.

## Test your own protocol code against a test server

For the calendar sync ([[Radicale Calendar Sync]]) I first checked with a tiny test server which HTTP methods QML can actually send, instead of planning an architecture blindly. Then I tested against a real Radicale before it went to the phone.

## Back up first, then rebuild

Before changing the [[Gitea]] configuration (new root URL, SSH domain) I took a full dump, reconfigured, and removed the temporary backup afterwards. Same principle in [[Book_DB]]: a backup before every migration.

## Clean up small mistakes carefully

Typos in the terminal had created oddly named files in my home directory. Look at them with `ls`/`head` first, then delete them specifically - never blindly with wildcards.

## Bind ports deliberately

Bind services to `127.0.0.1` and only let the proxy face the network. Where that's impossible (DNS, Git over SSH), bind to the specific LAN address instead of `0.0.0.0`.

## Pin down your network config

A server suddenly unreachable turned out to be DHCP handing out a new IP - the old one was scattered across SSH config, Pi-hole and Compose files. Fix: a fixed address via DHCP reservation instead of IPs spread across configs.

## Check where a name really points

See [[Plane]]: I deployed on the wrong machine because I assumed where a hostname resolves to. `dig`/`ss -tlnp` first, deploy second.

## Keep secrets out of chats and history

Tokens and passwords never go into chats, notes or the shell history.

## Still open / ideas

- Central backup of all Compose folders and data to a second medium
- Monitoring (uptime checks or metrics)
- Document the firewall rules
- Pin image versions instead of `latest`
