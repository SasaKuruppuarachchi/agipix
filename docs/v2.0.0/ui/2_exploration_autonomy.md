---
title: UI for autonomous exploration
layout: doc
nav_title: UI for autonomous exploration
wip: true
---

# UI in Autonomous exploration

> **Status: partly available.** You can watch an exploration flight. Controls for the operator are still in development.

| What you see | Where |
|---|---|
| Live 3D map, drone, planned and flown path, next point, plain-language status | [Operator view](./4_ground_station.md) |
| Exploration frontiers and safe corridors | Full view in simulation, started with `AGIPIX_FOXGLOVE_PROFILE=full runagi --foxglove` |

In simulation, a mission is started and ended early with ROS 2 services; see [Planning and control](../autonomy/2_planning_control.md#running-it-in-simulation).
