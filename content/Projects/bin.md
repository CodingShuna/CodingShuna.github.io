---
title: bin
description: Personal shell scripts for gaming, RDP, subtitles and automatic Gitea sync on a Linux desktop.
tags: [project, bash, shell, linux, gitea, wine, steam, automation]
---

Part of my [[Projects]]. Status: active.

## What it's about
My `~/.local/bin` holds small shell scripts that automate everyday tasks on my Linux desktop: launching games via Wine/Proton, recording game diagnostics, switching remote desktop sessions, generating subtitles, and backing up projects to [[Gitea]] automatically. The scripts are standalone and need no build system. A central pair of scripts (`gitea-project` and `gitea-doc`) syncs tagged projects to my Gitea server and generates portfolio notes from them.

## Stack
- **Bash and POSIX sh:** no runtime dependencies, easy to maintain
- **git and curl:** versioning and the Gitea REST API for the project sync
- **Claude CLI (`claude -p`):** called by the docs script in non-interactive mode with restricted tools
- **Wine, umu-run, Proton:** run Windows launchers on Linux
- **nvidia-smi, journalctl, coredumpctl, MangoHud:** diagnostic sources for game logging
- **FreeRDP 3 (SDL):** remote desktop with monitor and audio options
- **OpenAI Whisper:** local speech recognition for SRT subtitles

## Architecture
```mermaid
flowchart LR
    timer[Timer: gitea-project syncall] --> list[gitea-project list]
    list --> sync[gitea-project sync per project]
    sync --> secret{Secret check}
    secret -- clean --> push[Commit and push to Gitea]
    secret -- hit --> abort[Abort]
    timer --> doc[gitea-doc]
    doc --> claude[Claude CLI]
    claude --> note[Portfolio note in the vault]
```

## Highlights
- **Automatic project backup with a security check:** `gitea-project` creates Gitea repos on demand, generates a `.gitignore` for the detected stack (Godot, Node, Python, Rust, Go) and aborts the push as soon as files like `.env`, `*.pem` or `*.key` would end up in a commit.
- **Idempotent docs pipeline:** `gitea-doc` stores the last commit hash and a timestamp per project. A note is only regenerated if something changed and a minimum interval has passed. Hand-written notes are never overwritten.
- **Least privilege for the LLM call:** the Claude call only gets read tools plus `git log` and `git ls-files`. The prompt excludes credentials and internal hostnames.
- **Diagnostic logging for games:** a Steam launch wrapper records GPU values every second (utilization, clocks, temperature, power, throttle reasons), kernel messages, memory, Proton logs and core dumps into a timestamped folder.
- **Concurrency via locks:** several scripts use `flock -n` so sync and docs runs never overlap.

## Learnings
- **Idempotency via state files:** a hash comparison plus timestamp avoids needless regeneration and API calls - important for timer runs without user interaction.
- **Defensive shell scripting:** `set -u` and `set -o pipefail`, `timeout` on network and CLI calls, and distinct exit codes (not configured, unreachable, push failed) make failures in timer runs easy to narrow down.
- **Secret protection on several layers:** the files actually being committed are checked - not just the `.gitignore`.
