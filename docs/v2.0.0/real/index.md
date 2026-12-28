---
title: Real hardware overview
nav_title: Overview
layout: doc
wip: true
---
# Agipix (Real Robot) — Quick Guide

Use this page to jump into the full real-platform bring-up flow, from mechanical assembly to preflight checks.

<figure class="two-up">
  <img src="../../../assets/images/diag/hard_overview.png" alt="AgiREAL hardware overview diagram">
  <img src="../../../assets/images/real.jpg" alt="The assembled Agipix quadrotor">
</figure>

## 1) Hardware Assembly

- Refer to the [Interactive 3D CAD Model on Autodesk A360](https://a360.co/4gY1h8M) for an interactive 3d view of the assembly.
- Cut CF plates from the provided DXF patterns and post‑process as needed.
- Print TPU parts from the STL set (recommended: 0.2 mm layers, 40% infill; higher for bushings).
- Assemble frame, power, ESCs, motors, RC receiver, and flight controller (CubePilot Cube Orange+ Mini set). Telemetry runs over Wi-Fi from the Jetson.
- Complete low‑level checks and a brief manual flight validation.
- Mount compute (Jetson Orin NX 16 GB + Hadron), antennas, wiring, and sensor cage (Livox Mid‑360, surround cameras, optional RGB‑D).

Current onboard hardware (full list with prices in the [BOM](../../../bom.md)):

| Subsystem | Device |
|---|---|
| Compute | NVIDIA Jetson Orin NX 16 GB on ConnectTech Hadron (Dual MIPI) carrier, JetPack 6.2.1 / L4T R36.4.4 (real-time CTI BSP) |
| Storage / network | WD_BLACK SN770M 1 TB NVMe (M.2 2230), Intel Wireless-AC 9260 Wi-Fi/BT (M.2), Ethernet on the carrier |
| Flight controller | CubePilot Cube Orange+ (Mini set, with Power Brick Mini), PX4 v1.17.0 |
| Optical flow | ARK Flow MR (flow + ToF range sensor, 0.08 to 50 m) on DroneCAN, port CAN2. It replaced the CubePilot HereFlow |
| LiDAR | Livox Mid-360 |
| PX4 link | RS-232 to TTL converter (MAX3232) on the Jetson–PX4 DDS serial link |
| Time sync | Software PTP (`ptp4l`) from the Jetson to the LiDAR; DFRobot FireBeetle 2 ESP32-S3 as fallback (PPS + GPRMC) and 10 Hz camera trigger |
| Radio | FrSky Archer Plus R10+ RC receiver (ACCESS, SBUS to the Cube); telemetry over Wi-Fi (no telemetry radio) |
| Cameras | Luxonis OAK-FFC-4P with four OV9782-W fisheye cameras at the landing gear; USB webcam; optional Intel RealSense D455 (RGB‑D) |

![Exploded view of the Agipix airframe with labelled components](../../../assets/images/exploded_labeled.jpg)

Read: [Hardware Assembly](./1_hardware_assembly.md)

## 2) Flashing the Hardware

- Target: JetPack 6.2.1 / L4T R36.4.4 (real-time CTI BSP) on Orin NX/Nano with Connect Tech carriers.
- Prepare BSP_ROOT with NVIDIA BSP + sample rootfs; install CTI L4T BSP.
- Put the board in recovery, then flash via CTI menu script or manual NVMe script.
- On first boot: complete setup, join Wi‑Fi, SSH in; consider NoMachine, nvpmodel, Docker/NVIDIA toolkit.
- Keep handy: CTI docs/KB and NVIDIA references linked in the guide.

Read: [Flashing Hardware](./2_flashing_hardware.md)

## 3) PX4 and Sensor Interfacing
- PX4 low-level control wiring and DDS interface setup.
- LiDAR, optical flow, surround cameras and optional RGB-D sensor integration.

Read: [Interfacing Sensors](./4_interfacing_sensors.md)

## 4) Container and Software Setup

- Runtime is containerized; follow isaac_ros_common Docker setup.
- For sim instructions, see the simulation docs; for autonomy, continue to perception stack.

Read: [Docker Build](./3_docker_build.md) and [Software Setup](./9_software_setup.md)

## 5) MANET Mesh Networking
- Work-in-progress extension using [Wi-Fi HaLow](https://heltec.org/project/ht-hc01/) for long-range resilient links.

Read: [MANET Mesh Networking](./7_manet_mesh_networking.md)

## 6) Preflight Checklist
- Mission readiness checks for power, sensing, comms, and safety.

Read: [Preflight Checklist](./8_preflight_checklist.md)

## Appendix — Hadron/Env Notes
File: `hadron_cfg.txt`

- Workspace layout hints for control, DDS agent, LiDAR drivers, and vision.
- Useful bash aliases and Docker entry helper.
- Sample nmcli snippet for a static wired IP.

---

Next steps:
- [Simulation Quick Guide](../sim/index.md)
- [Autonomy Quick Guide](../autonomy/index.md)
- [UI Quick Guide](../ui/index.md)
