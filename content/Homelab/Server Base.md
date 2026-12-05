---
title: Server Base
description: Foundation of the home server – Ubuntu 26.04 LTS, resources and folder layout.
tags: [homelab, linux, ubuntu, systemd]
---

Part of [[Homelab]].

- **OS:** Ubuntu 26.04.1 LTS, kernel 7.0
- **Resources:** 15 GB RAM, 4 GB swap, 98 GB system disk (about 10 % used)
- **Load:** close to zero when idle – plenty of headroom for more services
- **Access:** SSH with keys, a normal user for daily work, `sudo` only when needed
- **Host-level services:** Docker (+ containerd), Syncthing, Cockpit, chrony (time sync), unattended-upgrades (automatic security updates)
- **Docker:** installed via `docker.io` + `docker-compose-v2`, user in the `docker` group

## Folder layout

Every service has its own folder with a `docker-compose.yml` and its data next to it:

```
~/caddy     ~/pihole     ~/gitea     ~/Book_DB     ~/plane
~/Obsidian_Vault     ~/cockpit (symlinks to the system config)
```

That way every service can be backed up, moved or rebuilt on its own.
