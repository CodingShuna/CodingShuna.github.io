---
title: bongocat-filter
description: Linux keyboard filter in Python – gives Bongo Cat only neutral key events, real keys never leave the filter.
tags: [project, python, linux, evdev, systemd, udev, security]
---

Part of my [[Projects]]. Status: active.

## What it's about
The Bongo Cat overlay reacts to key presses – but for that it would need access to real keyboard input, which is basically a keylogger's permission. The filter reads the physical keyboards under `/dev/input` and instead emits only alternating, content-free events for `KEY_A` and `KEY_S` on a virtual device. Real key codes are never forwarded, logged or stored, and the desktop ignores the virtual device, so nothing gets typed into windows.

## Stack
- **Python 3** with `asyncio`: one task per detected keyboard, plus a hotplug rescan – no threads
- **python-evdev:** reading input devices and creating the virtual `UInput` device
- **systemd unit:** runs as a hardened service (see highlights)
- **udev rule:** makes the virtual device readable for normal users and sets `LIBINPUT_IGNORE_DEVICE` so libinput ignores it
- **Bash scripts:** install, create the service user, revoke old permissions

## Architecture
```mermaid
flowchart LR
    KB["Real keyboards<br/>/dev/input/event*"] -->|key-down only| F["bongocat-filter.py<br/>(systemd service)"]
    F -->|"alternating KEY_A / KEY_S"| V["Virtual device<br/>bongocat-filtered"]
    V -->|"udev: LIBINPUT_IGNORE_DEVICE"| D["Desktop ignores the device"]
    V --> C["Consumer, e.g. Bongo Cat"]
```

## Highlights
- **Privacy by design:** the real key code never leaves the filter.
- **Detection via device capabilities:** a device counts as a keyboard only if it supports `KEY_A`, `KEY_SPACE` and `KEY_ENTER`. The filter's own virtual device is excluded to avoid feedback loops.
- **Hotplug:** a rescan every 3 seconds picks up new keyboards; tasks for removed devices are cleaned up in a `finally` block.
- **Least privilege:** the service runs as its own system user with only the `input` group. A separate script then removes the broad `input` group from my desktop user.
- **systemd hardening:** `PrivateNetwork=yes`, empty `CapabilityBoundingSet=`, `RestrictAddressFamilies=AF_UNIX`, `NoNewPrivileges=yes`, `ProtectSystem=strict`, `ProtectHome=yes` and a `SystemCallFilter`.

## Learnings
- The Linux input subsystem can be read via evdev and recreated via uinput – and device capabilities (`EV_KEY`) are a good way to classify devices.
- Permissions in practice: groups, udev rules and systemd sandboxing have to fit together so the service can read while the desktop ignores the virtual device.
- Async device handling with `asyncio`: a task per device, cleanup in `finally`, periodic rescan as a simple stand-in for udev events.
