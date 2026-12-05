---
title: dotfiles
description: Versioned configuration of my KDE Plasma / Hyprland Linux desktop with backup and restore scripts.
tags: [project, bash, git, linux, arch, cachyos, hyprland, kde-plasma, systemd]
---

Part of my [[Projects]]. Status: active.

## What it's about
The settings of a KDE Plasma (Wayland) system on CachyOS/Arch are scattered across `~/.config`, `~/.local` and `~/.icons`. This repo backs up the selected paths with version history and restores them on a fresh system. A backup script copies files from the system into the repo; an install script puts them back and saves existing files first.

## Stack
- **Bash** for `backup.sh` and `install.sh` – only shell tools needed (`cp -a`, `find`, `pacman`, `yay`)
- **Git** for history and transport; a Gitea sync runs every 30 minutes via a systemd user timer
- **systemd user units** for timers and background services
- **Hyprland** and **KDE Plasma** (KWin, Plasma, kdeglobals) as target environments
- **fish, micro, kitty/alacritty, tmux, btop** as further configured tools
- **pacman/yay:** package lists are generated from the system automatically

## Architecture
A path list (`manifest.txt`) and glob patterns (`auto.globs`) decide what's backed up; `exclude.txt` keeps secrets and the like out.

```mermaid
flowchart LR
    S[System under HOME] -->|backup.sh: manifest + globs - exclude| H[home/ snapshot]
    S -->|backup.sh| P[packages/ lists]
    H -->|git commit, Gitea sync every 30 min| R[(Git repo)]
    R -->|install.sh| N[New system]
    N -->|existing files| B[~/.dotfiles-backup/timestamp]
    P -->|install.sh --packages| PM[pacman + yay]
```

## Highlights
- **No secrets in the repo:** `backup.sh` filters files by exclude patterns (`*token*`, `*.key`, `*id_ed25519*`, …) *and* scans contents with regexes for private keys and typical API tokens before a file is added.
- **Safe restore:** `install.sh` moves differing files to `~/.dotfiles-backup/<timestamp>` instead of overwriting them.
- **New files picked up automatically:** via `auto.globs` (e.g. `.local/bin/*`, `.config/systemd/user/*.service`) – no manual list maintenance.
- **Documented restore:** README and `install.sh` output list which secrets and hardware-specific files (SSH keys, tokens, monitor layout) are deliberately not in the repo.
- **Package inventory:** explicitly installed packages (`pacman -Qqen`, `pacman -Qqem`) go to `packages/`; `install.sh --packages` reinstalls them.

## Learnings
- A dotfiles repo needs an exclusion strategy. Name patterns plus a content check catch secrets in new files without listing them one by one.
- A running desktop session overwrites its config on logout – so `install.sh` should run from a TTY or before the first login.
- For install scripts, idempotency and backups beat speed: `cmp -s` checks, only copy what's missing, timestamped backups.
