---
title: Caddy Reverse Proxy
description: One reverse proxy with an internal CA as the single entry point to all web UIs.
tags: [homelab, caddy, tls, networking, reverse-proxy, dns]
---

Part of [[Homelab]]. Runs as a container with `network_mode: host`.

One single entry point for all web interfaces (ports shortened to placeholders):

```caddy
http://gitea.home.arpa    { reverse_proxy 127.0.0.1:<port> }
http://pihole.home.arpa   { reverse_proxy 127.0.0.1:<port> }
http://books.home.arpa    { reverse_proxy 127.0.0.1:<port> }
http://kalender.home.arpa { reverse_proxy 127.0.0.1:<port> }
http://plane.home.arpa    { reverse_proxy 127.0.0.1:<port> }
http://syncthing.home.arpa {
    reverse_proxy 127.0.0.1:<port> { header_up Host {upstream_hostport} }
}
cockpit.home.arpa {
    tls internal
    reverse_proxy 127.0.0.1:<port>
}
```

## How a request flows

```mermaid
sequenceDiagram
    participant B as Browser
    participant P as Pi-hole
    participant C as Caddy
    participant S as Service (e.g. Gitea)
    B->>P: Who is gitea.home.arpa?
    P-->>B: Address of the server
    B->>C: GET / (Host: gitea.home.arpa)
    C->>S: reverse_proxy to loopback
    S-->>C: Response
    C-->>B: Response
```

## `http://` in front of the name - or not

The prefix decides which port and protocol Caddy serves:

- `http://gitea.home.arpa { … }` - Caddy only answers unencrypted on port 80. No certificate, no redirect to HTTPS.
- `cockpit.home.arpa { … }` (no prefix) - Caddy automatically serves HTTPS on 443 and redirects port 80 there. For that it needs a certificate, here via `tls internal`.

That's why some of my services have `tls internal` and some don't.

## Internal CA instead of certificate warnings

Normally Caddy fetches certificates from Let's Encrypt automatically. That doesn't work for `home.arpa`: the domain only exists inside my LAN, so Let's Encrypt can't validate it from outside. With `tls internal` Caddy runs its own small certificate authority and issues the certificate itself. Browsers don't know that CA, so they warn - until its root certificate is imported once on each client. After that: HTTPS without warnings and without a public domain. The encryption is real either way.

## Upstreams that only speak HTTPS

Some services (e.g. Portainer) only offer HTTPS with a self-signed certificate. Caddy would reject it because it can't verify it. `transport http { tls_insecure_skip_verify }` tells Caddy to skip that check for the connection *to the upstream*. The connection stays encrypted; only the upstream's identity isn't verified. That's acceptable here because both run on the same machine over `127.0.0.1`. (`transport http` is just where the setting lives in Caddy's syntax - it doesn't mean "unencrypted".)

## Why a reverse proxy at all?

- Memorable names instead of `IP:port`
- Services only need to listen on loopback
- One central place for TLS and headers
- Changes without restart: `caddy reload`

See also [[Pi-hole DNS]] for name resolution.
