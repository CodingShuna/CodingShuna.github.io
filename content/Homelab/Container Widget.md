---
title: Container Widget
description: Desktop widget showing state and resources of the containers on PC and VPS.
tags: [homelab, monitoring, widget, docker]
date: 2026-10-12
---

Part of [[Homelab]]. A desktop widget shows the state of all containers on the **PC** and the **VPS** at a glance.

- One group per machine with a running/total counter (e.g. PC `4/4`, VPS `12/12`)
- CPU usage in percent and memory per container
- It's immediately visible when a container is missing or uses unusual resources (e.g. the Windows container on the PC or Synapse on the VPS)
- Local containers come from the Docker CLI, the server's via the Portainer API – the code lives in [[plasma-panel]]

The full container list: [[Docker Overview]].

Ideas: add the home server as a third group, warning color for stopped containers.
