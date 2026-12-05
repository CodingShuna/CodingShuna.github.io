---
title: codeclock
description: KDE Plasma 6 widget showing the current time as a syntax-highlighted JavaScript object.
tags: [project, qml, javascript, qt-quick, kde-plasma, shell]
---

Part of my [[Projects]]. Status: done.

## What it's about
A desktop widget for KDE Plasma 6 that shows time and date not as a normal clock, but as a `let clock = {...};` snippet with syntax highlighting in a dark editor style. It updates every second, scales its font with the widget size and installs via script.

## Stack
- **QML / Qt Quick:** declarative UI, no build step needed for a plasmoid
- **Plasma 6 API:** manifest with `X-Plasma-API-Minimum-Version: 6.0`
- **JavaScript in QML:** time logic (`Date`, 12-hour conversion, month names)
- **Qt rich text:** syntax colors via small HTML fragments – no parser needed
- **Shell (`install.sh`):** install or upgrade via `kpackagetool6`
- **Font:** JetBrainsMono Nerd Font

## Architecture
```mermaid
flowchart TD
    A[main.qml: PlasmoidItem] -->|fullRepresentation| B[ClockView.qml]
    B --> T[Timer, 1 s]
    T -->|sets now| C[now: Date]
    C --> D[code: derived property]
    D -->|rich text with font tags| E[Text element]
```

## Highlights
- **Installable Plasma applet:** manifest plus `install.sh` that upgrades instead of reinstalling when the package already exists.
- **Reactive clock:** a timer sets `now` every second; the `code` property is a `readonly` binding on it and recomputes automatically.
- **Own color palette:** keys, numbers and strings have fixed colors; tiny helpers wrap the markup.
- **Responsive font size:** derived from width and height (`Math.min(width / 13.5, height / 18)`) with a 10 px minimum.
- **Visual test without a desktop:** `dev/test.qml` renders the component via `grabToImage` and saves a PNG.

## Learnings
- **Bindings instead of state:** the whole display is one computed property – a single timer tick updates everything.
- **Plasma 6 migration:** imports like `org.kde.plasma.plasmoid` are Plasma-6-specific; the minimum version in the manifest makes that dependency explicit.
- **Rich text as a lightweight highlighter:** for a small fixed layout HTML markup is enough. The inserted values are numbers or fixed month names, so no extra escaping is needed.
