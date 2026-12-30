---
title: Preflight Checklist
layout: doc
nav_title: Preflight Checklist
wip: true
---

# Preflight Checklist

```bash
# 1) Primary link test
sudo MicroXRCEAgent serial --dev /dev/ttyTHS2 -b 1500000

# 2) Secondary link test
sudo systemctl status mavlink-router
sudo journalctl -u mavlink-router -f
```

### Time sync
- [ ] PTP service active: `systemctl is-active ptp4l-livox` returns `active` (port state `MASTER` in `journalctl -u ptp4l-livox`).
- [ ] In the terminal viewer (`agipix_viewer`) or the Foxglove diagnostics panel: `<ns>/time_sync` is OK and `<ns>/time_sync/lidar` shows source PTP, `synced=true`.
- [ ] The LIO (LiDAR-inertial odometry) has started, not held at `wait_time_sync`. If the LiDAR synced after the LIO started, restart the LIO.

See [Hardware Synchronisation](./5_hardware_synchronisation.md).

### Sensors and links
- [ ] `runagi --foxglove` is running and Foxglove shows the drone at `ws://<drone IP>:8765`.
- [ ] `/diagnostics` shows no errors, including the cameras.
- [ ] PX4 receives data: `uxrce_dds_client status` shows a payload rx above 0 B/s. If it stays at 0 after a PX4 reboot, wait a minute, then restart the agent.
- [ ] The LIO was not restarted since the last PX4 reboot. If it was, reboot PX4: if the drone was turned in between, PX4's heading stays wrong by that angle.

### Ground station
Only when you fly with the [operator view](../ui/4_ground_station.md):
- [ ] The safety pilot knows the warning messages, and Altitude mode is on the RC switch.
- [ ] Alarm sound tested and loud enough outdoors.
- [ ] The view shows the drone's battery, position and video, and "Motors off".
- [ ] The operator tells the pilot about warnings; the pilot watches the drone, not the screen.

### Power and USB
- [ ] On the flight battery, not a bench supply, before arming or running a motor test (props off for motor tests). See [Bench and bring-up notes](./4_interfacing_sensors.md#bench-and-bring-up-notes).
- [ ] Battery reading in QGroundControl agrees with a multimeter.
- [ ] The Cube USB cable was not plugged or unplugged while PX4 was powered.

### Todos:
HW
- PPS Sync
- DDS tuning
- Realsense test 

SW
- GLIM calib
- DLIO update verification
- DQ controller test on sim
- Onboard detector test with realsense

- Test Global planner, local planner
- Test nav