---
title: weekboard
description: Weekly planner as a KDE Plasma 6 widget in QML – priorities, urgency, recurrence, activity heatmap and CalDAV sync.
tags: [project, qml, javascript, qt, plasma, kde, caldav]
---

Part of my [[Projects]]. Status: active.

## What it's about
A desktop widget for KDE Plasma 6 that shows tasks and events in a week, day or workweek view. Items can have a priority, urgency, deadline and recurrence rules; completed occurrences are stored per date and shown in an activity heatmap of the last year. Data lives in the Plasma configuration. Optionally the widget syncs via CalDAV with my own server ([[Radicale Calendar Sync]]), so my phone shows the same events.

## Stack
- **QML / Qt Quick (Qt 6):** declarative UI with components like Board, ItemCard, Block and Heatmap
- **JavaScript (`util.js` as a pragma library):** date, recurrence, layout and statistics logic without dependencies
- **Plasma 6 applet API:** native desktop widget, persistence via the Plasma config instead of own files
- **KConfig XML:** declares the two persisted keys `itemsJson` and `settingsJson`
- **Shell + kpackagetool6:** install/upgrade for the current user, no build step

## Architecture
```mermaid
flowchart LR
  A[main.qml – PlasmoidItem] -->|JSON.parse at start| B[Board.qml]
  B -->|saved / settingsSaved| A
  A <-->|itemsJson / settingsJson| C[(Plasmoid.configuration)]
  K[main.xml – KConfig schema] -.defines.-> C
  B --> D[util.js – dates, recurrence, layout, stats]
  B --> E[UI: ItemCard, Block, Heatmap, ItemDialog, SettingsPanel]
```

## Highlights
- **Recurrence without duplicating data:** `occursOn()` computes occurrences from a rule (daily, Mon–Fri, weekly, monthly, custom weekdays) with an end date. Single occurrences are removed via an exception list, completed ones tracked per date.
- **Overlapping events in the day grid:** `layoutDay()` splits overlapping events into lanes, groups them into clusters and places them side by side.
- **Streaks:** `stats()` derives the current streak and the best run from the completion history; the heatmap shows the last year in four intensity levels.
- **Themes and settings migration:** four color presets, optional accent color, custom priority colors with hex validation. `mergeSettings()` upgrades old settings formats and falls back to defaults on invalid values.
- **Robust persistence:** broken or missing JSON config results in empty defaults instead of a crash.
- **Drag & drop:** move events in the time grid (15-minute snapping, also across days); drag cards from the all-day bar, backlog and month view onto a day. For series only the single occurrence is detached.
- **CalDAV sync:** two-way with Radicale using `PROPFIND`/`GET`/`PUT`/`DELETE`, ETags, hash comparison and a conflict rule (server wins). Conversion between items and iCalendar lives in `ics.js`.

## Learnings
- **State as a serialized list:** the whole item list is written to the Plasma config as one JSON string on every change. Simple and backend-free – but only scales to small data sets.
- **Derive instead of copy:** occurrences are computed at display time instead of stored. Keeps storage small but demands careful date logic (ISO weeks, month boundaries, timezone-free `YYYY-MM-DD` keys).
- **Backward-compatible settings:** config formats change during development and have to be migrated on load.
