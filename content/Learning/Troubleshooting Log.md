---
title: Troubleshooting Log
description: Real problems from building my homelab - symptom, cause, fix and status.
tags: [homelab, server, troubleshooting, linux, ssh, networking, dhcp]
date: 2026-10-12
---

Problems I ran into while building my [[Homelab]] (Ubuntu Server 26.04, Docker, Caddy, Pi-hole, Gitea, Cockpit, Syncthing). Intentionally without IP addresses, hostnames, usernames, ports or keys.

Status: **solved**, **open** or **unclear** (result never confirmed). The short version is in [[Lessons Learned]].

## Decision tree: network problems

```mermaid
flowchart TD
    A["Service unreachable"] --> B{"Link up?"}
    B -->|"no"| B1["Check cable, switch port, driver"]
    B -->|"yes"| C{"Got an IP via DHCP?"}
    C -->|"no"| C1["Check DHCP, router"]
    C -->|"yes"| D{"Name resolves?"}
    D -->|"no"| D1["Device DNS → Pi-hole, disable DoH in the browser"]
    D -->|"yes"| E{"Proxy reached?"}
    E -->|"no"| E1["Check Caddy container, ports, Caddyfile"]
    E -->|"yes"| F["Check the service container and its logs"]
```

## Terminal and shell

### `cannot initialize terminal type xterm-kitty`
- **Symptom:** `nano`, `powertop`, `systemctl edit` abort; `apt search` says "terminal is not fully functional".
- **Cause:** the server lacks the terminfo entry for the kitty terminal.
- **Fix:** `export TERM=xterm-256color` (permanently in `~/.bashrc`) or connect with `kitten ssh`.
- **Status:** solved

### Pasted commands run into each other
- **Symptom:** commands glued together, odd files in the home directory (e.g. a file called `sudo`).
- **Cause:** line breaks got lost while pasting several lines, or a stray `>` in front of a command was read as a redirect.
- **Fix:** paste commands one by one; multi-line blocks (`cat > file <<'EOF'`) in one go. Remove the leftovers with `rm --`.
- **Status:** solved

### fish has no heredocs
- **Symptom:** a syntax error about an unexpected redirection when pasting a `tee … <<'EOF'` block.
- **Cause:** the shell on my PC is fish, not Bash.
- **Fix:** write files with `echo '…multi-line text…' > file`. On the server (Bash) heredocs work as usual.
- **Status:** solved

## Network chip (Realtek r8169) and NVIDIA driver

### LAN dead after installing a driver and rebooting
- **Symptom:** no SSH, `No route to host`; kernel log `NETDEV WATCHDOG: transmit queue 0 timed out`, later `Link detected: no`. The LAN LED was on in the BIOS and went off as soon as Linux loaded the driver. Boot waited a long time for DHCP.
- **Tried:** reloading the driver, disabling PCIe power saving (`pcie_aspm=off`), disabling offloading, another cable and switch port, fully cutting power, removing the NVIDIA driver again.
- **Workaround:** USB tethering from my phone as the internet source.
- **Status:** the LAN came back later; the root cause is **unclear**.
- **If it happens again:** USB LAN adapter or an Intel PCIe NIC instead of the onboard Realtek; alternatively `r8168-dkms`.

### Loud GPU fan
- **Cause (assumed):** with the open-source nouveau driver, Maxwell cards often don't spin down.
- **Status:** open. The proprietary driver was the attempted fix.

## Fans, power, monitoring

### Fans don't show up in `sensors`
- **Possible causes:** missing kernel driver for the sensor chip, 3-pin fans without PWM, fans on headers without measurement, control in firmware.
- **Check:** `sudo sensors-detect`, then `sensors` and `ls /sys/class/hwmon/*/pwm*`.
- **Alternatives:** fan curve in the BIOS, a hardware fan controller.
- **Status:** open

### CoolerControl won't install
- **Symptom:** the PPA returns 404 for Ubuntu 26.04; the package isn't in the default repos.
- **Fix (not done yet):** use the project's official apt repository; remove the old PPA with `add-apt-repository --remove`.
- **Status:** open

### Server power consumption
- **Finding:** software only shows CPU values (RAPL, `turbostat`, `powertop`), not total power draw.
- **Fix:** a metering plug; a UPS with NUT only reports watts on some models.
- **Status:** open

## SSH

### Tunnel started on the wrong machine
- **Cause:** the `ssh -L` command ran on the server instead of the PC (the server connected to itself).
- **Fix:** always start the tunnel on the machine where the browser runs.
- **Status:** solved

### `REMOTE HOST IDENTIFICATION HAS CHANGED`
- **Cause:** the stored host key was of another key type or belonged to another device behind the same address.
- **Fix:** verify the fingerprint on the server, then `ssh-keygen -R <host>`.
- **Status:** solved

### `no such identity` and password prompt despite a key
- **Cause:** `~/.ssh/config` referenced an `IdentityFile` that didn't exist; SSH fell back to password auth.
- **Fix:** point `IdentityFile` to the existing key and install it with `ssh-copy-id`.
- **Status:** solved

## Cockpit

See also [[Cockpit]].

### Web UI unreachable, TLS abort
- **Cause:** the `sscg` package was missing, so Cockpit couldn't create a self-signed certificate; on top the service wasn't listening at times.
- **Fix:** `sudo apt install sscg`, then restart the socket.
- **Status:** solved

### Tunnel to Cockpit
- **Causes:** the tunnel service didn't exist, `autossh` wasn't installed, `localhost` resolved to IPv6 on the server.
- **Fix:** install `autossh`, run it as a systemd user service, use `127.0.0.1` instead of `localhost` in the tunnel.
- **Status:** solved

### Login loop through the reverse proxy
- **Symptom:** login is accepted, but you land on the login page again; the browser rejects the cookie.
- **Cause:** Cockpit sets the session cookie as `Secure`; over an `http://` address the browser drops it.
- **Fix:** HTTPS at the proxy ([[Caddy Reverse Proxy]] with `tls internal`), adjust `Origins` and `ProtocolHeader` in `cockpit.conf`, trust the root certificate in the browser.
- **Status:** solved

## Docker and Gitea

### `permission denied` on the Docker socket
- **Fix:** add the user to the `docker` group and log in again (or `newgrp docker`), alternatively `sudo`.
- **Status:** solved

### `gitea dump` fails
- **Cause:** the output file was supposed to be created in the container's root directory.
- **Fix:** set the target path with `-f` to `/tmp`, then copy it out with `docker cp`.
- **Status:** solved

### Gitea returns 502 after an IP change
- **Cause:** the port was bound to the server's old IP address, so it wasn't published at all.
- **Fix:** update the binding; long-term: fixed IP via DHCP reservation.
- **Status:** solved

## DNS, Caddy, certificates

### Internal names don't resolve
- **Symptom:** "Server not found" in the browser.
- **Cause:** the PC used the ISP's DNS instead of Pi-hole. Same on other devices as long as the router doesn't hand out Pi-hole.
- **Fix:** set DNS per connection on the device (`nmcli` on the PC), set Pi-hole as DNS in the router's DHCP settings, renew the lease. Disable DNS over HTTPS in the browser. See [[Pi-hole DNS]].
- **Status:** solved on PC and phone. On the phone it was Android's **Private DNS**, which resolves past Pi-hole; setting it to "Automatic" fixes it.

### Caddy doesn't pick up changes
- **Symptom:** `config is unchanged`; only port 80 open although an HTTPS block is in the Caddyfile.
- **Cause:** `sed -i` replaces the file; the container keeps seeing the old version of a single bind-mounted file.
- **Fix:** rewrite the file with `cat >` and recreate the container with `--force-recreate`, or mount the folder instead of the file.
- **Status:** solved

### Own CA on every device
- **Problem:** Caddy's root certificate has to be installed and trusted on every device.
- **Alternative:** a public certificate via my own domain with a DNS challenge - I didn't find a ready-made Caddy plugin for my DNS provider.
- **Status:** open, decision pending.

## Calendar sync

See [[Radicale Calendar Sync]].

### DAVx⁵ finds no services
- **Symptom:** logging in with the base URL finds neither CalDAV nor CardDAV.
- **Cause:** Radicale doesn't support service discovery reliably.
- **Fix:** log in with the user URL (`…/<user>/`), option "URL and username".
- **Status:** solved

### Calendar doesn't show up in the phone app
- **Symptom:** DAVx⁵ shows events in calendar storage and a recent sync, the calendar app stays empty.
- **Cause:** Fossify Calendar has CalDAV sync disabled by default.
- **Fix:** enable CalDAV sync in its settings and select the calendar.
- **Status:** solved

### QML can't send every HTTP method
- **Symptom:** `Unsupported HTTP method type` for `REPORT`.
- **Fix:** the sync works with `PROPFIND`, `GET`, `PUT` and `DELETE` only. Checked against a local test server before building it.
- **Status:** solved

## Syncthing

See [[Syncthing and Obsidian]].

### Opened the wrong web UI
- **Cause:** `localhost` always means the local machine - and my PC had its own Syncthing.
- **Fix:** open the server's UI via its internal name or a tunnel to a different local port.
- **Status:** solved

## Takeaways

- Run commands one at a time and be explicit about *which machine* they run on.
- Edit files that are bind-mounted into containers with `cat >`, not `sed -i`.
- Before bigger changes (drivers, kernel) note the current state and know the way back.
- Network problems: link, then driver, then DHCP and DNS.
- Test new protocol features against a small local test server before building on them.
