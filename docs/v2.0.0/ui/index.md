---
title: User interface overview
nav_title: Overview
layout: doc
wip: true
---
# Agipix (UI) — Quick Guide

Use this page to navigate AgiUI workflows for teleoperation, supervision, and autonomy handover.

![AgiUI interface](../../../assets/images/ui/agiui.png)

## Available today: Foxglove

The mission interfaces described below are in development. Until then, watch the drone in [Foxglove](https://app.foxglove.dev/):

| | Start | Connect to |
|---|---|---|
| Simulation | `runagi --foxglove` | `ws://localhost:8765` |
| Drone | `runagi --foxglove` in the container on the Jetson | `ws://<drone IP>:8765` |

- **On the drone** the view is read-only: camera panorama, LiDAR map and scan, path, time sync and battery. It needs about 2 MB/s and cannot send commands.
- **In simulation**, `runagi --planner` opens a tool for drawing scan paths. It never starts the mission by itself.

## Teleoperation

- Safety RC as manual failsafe.
- Joystick and remote command pathways for direct robot control.
- Real-time state feedback for safe intervention.

Read: [Teleoperation](./1_teleoperation.md)

## Exploration UI

- Shared map and mission context visualization.
- Progress and status feedback during exploration tasks.
- Start/pause supervision actions for field use.

Read: [Exploration Autonomy](./2_exploration_autonomy.md)

## Human‑in‑the‑Loop Autonomy

- High-level task specification with autonomy-level switching.
- Operator-in-the-loop supervision and intervention.
- Continuous state and map feedback for trust and safety.

Read: [Human in the Loop Autonomy](./3_human_in_the_loop_autonomy.md)

---

Related:
- [Simulation quick guide](../sim/index.md)
- [Autonomy quick guide](../autonomy/index.md)
- [Real platform quick guide](../real/index.md)
