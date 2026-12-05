---
title: Security Fundamentals
description: My notes on information security basics - security goals, domains, roles and SOC tiers.
tags: [security, learning, infosec, soc]
---

My summary from working through an introductory information security course, written in my own words.

> [!info] More to come
> This is the first of my security notes - more write-ups on security analysis are coming soon.

## Security goals

The classic **CIA triad** plus three goals that usually come along with it:

| Goal | Meaning |
|---|---|
| **Confidentiality** | Only authorized people can read the information |
| **Integrity** | Data stays accurate and complete over its whole lifecycle |
| **Availability** | Authorized users can access information when they need it |
| **Authentication** | Verifying the identity of a user, process or device |
| **Non-repudiation** | A party can't credibly deny an action it performed (e.g. a signature) |
| **Privacy** | Personal data is handled properly and only for its purpose |

## Security domains

Information security is usually split into areas such as **device security**, **data security**, **network security** and **application security** - plus operational topics like **OpSec**, **disaster recovery / business continuity** and **IoT security**.

## Assessing risk

To assess risk means to systematically **identify**, **analyze** and **evaluate** events that could cause harm - and then decide what to do about them (reduce, transfer, avoid or accept).

## Teams

- **Red team:** attacks, emulates real adversaries
- **Blue team:** defends, detects and responds
- **Purple team:** both working together so that findings from attacks directly improve detection

## Who is responsible for what

**Mobile devices:** IT departments run the technical controls (secure networks, device encryption); the CISO owns the overall strategy, risk assessment and compliance; security teams test the controls (e.g. penetration tests); IT security managers keep day-to-day operations and policies on track.

**IoT:** usually led by the information security team, but it's a shared job:

| Who | Responsibility |
|---|---|
| Device manufacturers | Secure by design: fewer unnecessary features, timely security updates |
| Network administrators | Segment the network, run intrusion detection (IDS/IPS) |
| Application developers | Proper authentication and encryption in the software that talks to the devices |

## SOC tiers

| Tier | Job |
|---|---|
| Tier 1 | Initial alert triage, basic analysis |
| Tier 2 | Complex incidents, deeper investigations, mentoring tier 1 |
| Tier 3 | Incident response, the most critical cases, advanced threat analysis |

The SOC also works closely with IT (patching, secure configuration) and management (reporting risks and incidents).

## Where I apply this

My [[security-dashboard]] is a small, home-sized take on SOC ideas: collectors gather events (nmap, firewall, Suricata), detectors turn them into findings, and a learned baseline keeps false positives down.

## Useful tools

- Screenshots and screen recordings for reports: Flameshot, Peek
- Pentest reporting: PwnDoc, Ghostwriter
- Password managers: Bitwarden, Proton Pass, 1Password, KeePassXC
