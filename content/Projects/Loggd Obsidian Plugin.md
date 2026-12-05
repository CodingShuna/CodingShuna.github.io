---
title: Loggd Obsidian Plugin
description: Obsidian plugin that syncs habits, tasks and goals with the Loggd API, with a dashboard and a focus timer.
tags: [project, node, typescript, obsidian, esbuild]
---

Part of my [[Projects]]. Status: prototype.

## What it's about
Loggd is a web app for habits, tasks, goals and check-ins. This plugin brings it into Obsidian: data is fetched via the public API and written into the vault as Markdown, and changes in notes (e.g. checkboxes with shortcuts like `t` or `h`) are sent back to the API. There's also a dashboard view and a focus timer whose sessions are logged in Loggd.

## Stack
- **TypeScript (strict):** typed API interfaces and models; `tsc --noEmit` runs before bundling
- **Obsidian plugin API:** lifecycle, commands, settings tab, custom view, modals, `requestUrl`
- **esbuild:** bundles `src/main.ts` into one CJS file; Obsidian, Electron, CodeMirror and Node built-ins are external
- **CSS:** own styles for dashboard, timer and modals

## Architecture
```mermaid
flowchart LR
  Vault[Obsidian vault / Markdown notes] <--> Sync[sync.ts]
  Editor[Editor changes and shortcuts] --> Sync
  View[view.ts dashboard] --> API[api.ts LoggdClient]
  Timer[timer.ts focus timer] --> API
  Sync --> API
  Render[render.ts] --> Vault
  Main[main.ts entry point] --> View
  Main --> Timer
  Main --> Sync
  API -->|Bearer token, HTTPS| Loggd[Loggd public API]
```

## Highlights
- **Two-way sync:** changes in Markdown notes (vault events with an 800 ms debounce) are detected by a line parser and sent to the API; pulls write data back into notes.
- **Robust API client:** one central `call` method with bearer auth, query serialization, an error class with the HTTP status, and cursor pagination capped at 50 pages.
- **Idempotent writes:** every POST automatically sends an `Idempotency-Key` (UUID), so retries never create duplicates.
- **Focus timer:** pause, resume, stop and discard; finished sessions of at least one minute are logged.
- **Command palette:** about a dozen commands plus settings tab and input modals.

## Learnings
- **Idempotency for write APIs:** a key per POST makes retries after network errors safe.
- **Stateful sync in Obsidian:** vault and editor events often fire several times. Per-file debounce timers and a set that ignores the plugin's own writes prevent read/write loops.
- **Pragmatic typing:** only the core models are typed explicitly; many API responses are loosely typed – less effort, but weaker type safety at the edges.
