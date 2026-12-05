---
title: shapez2 Mods
description: Two C# mods for the game shapez 2 using Harmony patches – multiple hubs (Vortex) and a goal system (Endless Ascension).
tags: [project, csharp, harmony, unity, modding, dotnet]
---

Part of my [[Projects]]. Status: prototype.

## What it's about
shapez 2 normally allows only one central hub and limits the number of shape layers. This repo contains two mods that lift those limits at runtime: **Vortex** turns the hub into an extra, player-placeable island; **Endless Ascension** removes the layer limit and adds a tier system with delivery-rate goals. Everything works through Harmony patches – the game files stay untouched.

## Stack
- **C# targeting netstandard2.1:** matches the game's Unity assemblies
- **Harmony 2:** patching game methods at runtime – `PatchAll` on load, `UnpatchAll` on dispose
- **References to the game's managed DLLs:** access to internal types like hub definitions, goals and renderers
- **MSBuild deploy target:** after building, the DLL, `0Harmony.dll` and `manifest.json` are copied straight into the game's mod folder
- **JSON manifests** in the format the game expects for mods

## Architecture
```mermaid
flowchart LR
    A[C# source<br/>src/*.cs] --> B[MSBuild]
    B --> C[Deploy target<br/>DLL, 0Harmony.dll, manifest.json]
    C --> D[Game mod folder]
    D --> E[Game loads mod]
    E --> F[Harmony PatchAll<br/>patches on game methods]
```

## Highlights
- **Vortex – the hub as a buildable island:** several patch classes make the hub buildable, selectable and removable, register a placement initiator and add a toolbar entry. The original hub stays protected.
- **Endless Ascension – delivery-rate tracking:** counts deliveries of the last 60 seconds per tier and compares them with a goal of 100 per minute; a custom UI tab shows the progress.
- **Fail-safe initialization:** patch errors go to the mod's own log file instead of crashing the game.

## Learnings
- **The layer limit can be bypassed – the design problem stays:** a Harmony prefix allows 8 layers, but shapes get smaller with every layer and become unreadable.
- **Reflection instead of source code:** internal fields and properties are accessed via Harmony's `AccessTools` because there's no source – which means extra care with every game update.
