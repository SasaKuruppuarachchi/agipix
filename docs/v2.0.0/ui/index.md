---
title: User interface overview
nav_title: Overview
layout: doc
wip: true
---
# Agipix (UI) — Quick Guide

Use this page to navigate AgiUI workflows for teleoperation, supervision, and autonomy handover.

![AgiUI interface](../../../assets/images/ui/agiui.png)

## Available today

The mission interfaces described below are in development. These views work now:

| | Start | Open |
|---|---|---|
| **Operator view** | `ground_station.sh start <drone IP>` | `127.0.0.1:8780/start.html` |
| **Waypoints by click, simulation** | `runagi --planner`, then `ground_station.sh view` | `127.0.0.1:8780/start.html` |
| **Full view, simulation** | `runagi --foxglove` | `ws://localhost:8765` |
| **Full view, drone** | `runagi --foxglove` in the container on the Jetson | `ws://<drone IP>:8765` |

- **Operator view,** for field flights over a slow radio link: says in plain words what the drone is doing and what to do when something is wrong. It cannot send commands. It has been tested with recorded simulator flights, not on the drone yet. Read: [Ground station and field link](./4_ground_station.md)
- **Full views:** open them in [Foxglove](https://app.foxglove.dev/), or without an account in Lichtblick, which the ground station includes (`ground_station.sh view`).
- **On the drone** the full view is read-only: camera panorama, LiDAR map and scan, path, time sync and battery. It needs about 2 MB/s.
- **In simulation**, you can click waypoints on a map, save the plan and fly it. Planning never starts the mission by itself. Read: [Human-in-the-loop autonomy](./3_human_in_the_loop_autonomy.md)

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

- Works now, in simulation: place waypoints by click and watch the flight from behind the drone.
- In development: hold, continue, return and land by button, then fences and goals in flight.

Read: [Human in the Loop Autonomy](./3_human_in_the_loop_autonomy.md)

---

Related:
- [Simulation quick guide](../sim/index.md)
- [Autonomy quick guide](../autonomy/index.md)
- [Real platform quick guide](../real/index.md)
