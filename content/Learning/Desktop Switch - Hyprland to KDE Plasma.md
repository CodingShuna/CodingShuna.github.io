---
title: "Desktop Switch: Hyprland → KDE Plasma"
description: Moving my CachyOS desktop from Hyprland to KDE Plasma 6 - customization, own widgets and debugging along the way.
tags: [linux, cachyos, arch, kde-plasma, hyprland, troubleshooting]
date: 2026-11-14
---

**Goal:** a modern, gaming-ready desktop on CachyOS (Arch) with less friction - plus a homelab that's easy to reach with a container overview.

## Desktop

- Switched from Hyprland (Wayland, tiling) to KDE Plasma 6 (Wayland)
- Login screen (greetd + Noctalia greeter) configured to preselect Plasma
- Own color scheme (Catppuccin-like, lavender accent) and own Plasma theme
- Klassy for rounded windows and widgets, a KWin effect for rounded corners (built from source against the installed KWin version)
- Floating, semi-transparent panels with Panel Colorizer
- Dolphin in a GitHub-dark style with my own flat folder icon
- Wallpaper Engine via a KDE plugin

## Own Plasma widgets (QML)

- System stats bar: CPU, RAM, GPU, VRAM, temperatures, network
- Docker widget with start/stop, "open compose file" and web links - local containers and server containers via the Portainer API

Both live in [[plasma-panel]]; more widgets: [[weekboard]], [[codeclock]]. The whole setup is versioned in [[dotfiles]].

## Debugging (good learning examples)

- **Steam menu in the wrong position:** fixed with a Hyprland window rule
- **Black screen and GLX errors:** NVIDIA driver and kernel module didn't match (updated without rebooting)
- **Battle.net hanging:** leftovers of an aborted Wine prefix
- **Server unreachable:** DHCP had assigned a new IP; the old one was still in SSH config, Pi-hole and Compose files
- **Gitea 502:** the port was bound to the old IP and therefore not published at all

## Learned

- Always reboot after driver updates
- Fixed IP via DHCP reservation instead of IPs scattered across configs
- Check logs and ports first, then guess
- Secrets (tokens, passwords) never go into chats or the shell history
