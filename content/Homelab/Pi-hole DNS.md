---
title: Pi-hole DNS
description: Pi-hole as DNS server and ad blocker with a wildcard domain for local names.
tags: [homelab, dns, pihole, networking, dhcp]
---

Part of [[Homelab]].

- Container `pihole/pihole`; DNS (TCP/UDP 53) bound only to the server's LAN address, web UI only on loopback
- **Local names:** a single dnsmasq line resolves the whole domain to the server:

```
address=/home.arpa/<server-ip>
```

So every new name `anything.home.arpa` automatically points to the server, and [[Caddy Reverse Proxy]] routes it from there. A new service only needs a Caddy entry – no DNS change at all.

- `home.arpa` is the domain reserved for home networks (RFC 8375), so it never collides with real domains.
- Side effect: network-wide ad and tracker blocking.
