---
title: Ground station and field link
layout: doc
nav_title: Ground station
wip: true
---

# Ground station and field link

The ground station shows the operator what the drone is doing, over a radio link that can be slow and lose data. It is **view-only**: nothing on the ground can command the drone through it. The safety pilot keeps the RC transmitter, and QGroundControl works as before.

> **Status:** tested with recorded simulator flights and an emulated radio link. It has not flown on the real drone or been tried over a real radio yet. Do not rely on it for safety.

![Operator view during a forest flight: status line, values, camera panorama, events and map](../../../assets/images/ui/operator_view.png)

## How it works

```
drone:   agipix_field_link
            |  UDP, 0.03-0.4 Mbit/s
            |  pose, status, scan, map, events, video
            v
ground:  gateway --> Lichtblick in the browser
            |------> recording (MCAP), optional
            '------> MQTT copy, optional
```

- **[Lichtblick](https://github.com/lichtblick-suite/lichtblick)** is the open-source viewer that grew out of Foxglove. The stock release runs in Docker with the AgiPix layouts and panels. No account and no internet connection are needed after the first build.
- **The field link** sends small messages instead of the raw ROS topics. The gateway on the ground needs no ROS.

## Start it

> Requires the v2.0.0 development branch.

1. **Once, on the ground computer** (needs Docker), from the `agipix_autonomy` folder:

   ```bash
   agipix_ui/ground_station/ground_station.sh build
   ```

2. **On the drone,** in the container, next to the running stack:

   ```bash
   ros2 launch agipix_field_link field_link.launch.py drone_namespace:=drone0
   ```

3. **On the ground computer:**

   ```bash
   agipix_ui/ground_station/ground_station.sh start <drone IP> --record
   ```

4. Open `http://127.0.0.1:8780/start.html` and choose **Operator view**, **Operator view, outdoors** for daylight, or **Operator view, from behind the drone**.
5. Click **Turn on alarm sound**, listen for one long and three short tones, and confirm.

| Option of `start` | Effect |
|---|---|
| `--record` | Record what the operator saw to `~/agipix_recordings` |
| `--minimum` | No video and no live scan, about 17 kbit/s |
| `--mqtt HOST[:PORT]` | Also send status and events to an MQTT broker |

`ground_station.sh stop` ends it. `ground_station.sh view` starts only Lichtblick, for the simulator and the scan planner (see [below](#other-views)).

## Read the operator view

- **Top line:** the most important thing now, and who does what about it. "No action needed" appears only while autopilot, battery, position and mission data all arrive and the sound was tested.
- **CAUTION** (amber, triangle) sounds once. **WARNING** (red, square) repeats every 4 seconds until you click **Seen: stop alarm** or the cause is over. The button stops the sound, not the problem.
- **"was 50 %", "not reliable", "unknown":** the value is old, cannot be trusted or never arrived.
- **Picture:** all around the drone. GOING marks where the drone moves, HOME where it started. An old picture is dimmed and shows its age.
- **Map:** cut just above the drone, so roofs do not hide it. The drone is drawn larger than it is.

When contact is lost, the view keeps the last known values and marks them as old:

![Operator view after losing contact: red warning, old values marked with "was"](../../../assets/images/ui/operator_view_contact_lost.png)

| Message | What the operator does |
|---|---|
| No contact with the drone | Watch the drone; it flies on by itself. The pilot is ready to take over |
| Position is lost | Tell the pilot: take over now, in Altitude mode. Position mode will not hold |
| The autopilot gave up control | Tell the pilot: fly it by hand now |
| Autopilot emergency mode | Tell the pilot. The drone may land; keep people away |
| Battery below 15 % | Tell the pilot: land now |
| Motors stopped in the air | Tell the pilot. Go to the last position on the map; do not touch the drone before the pilot says so |

Agree on these messages with the safety pilot before a flight.

### View from behind the drone

The same screen, with the 3D view following the drone from behind. It turns with the drone's heading but does not tilt or shake with it.

![Operator view from behind the drone during a forest flight](../../../assets/images/ui/operator_view_behind.png)

## What the link needs

Measured with recorded simulator flights and an emulated radio link:

| Radio link | Building | Forest, 5 m/s |
|---|---|---|
| 2 Mbit/s, 2 % loss | 0.18 Mbit/s, live video | 0.40 Mbit/s, live video |
| 0.25 Mbit/s, 5 % loss | 0.17 Mbit/s, live video | 0.20 Mbit/s, slower video |
| 0.09 Mbit/s, 12 % loss in bursts | 0.04 Mbit/s, video mostly paused | 0.03 Mbit/s, no video |

The recorded building flight has fewer pictures per second than the cameras give, so expect a higher rate there in flight.

- The link adapts by itself: full video, slower video, or no video and no scan. Position, status, events, flown path and map keep coming at every level.
- Outdoors the LiDAR sees far more points. Scan and map have a size limit, and the points nearest the drone are sent first.
- Lost map pieces and events are asked for again. Lost video frames are not repeated.

![Daylight view on a 0.25 Mbit/s link: slower video, with the map and flown path still arriving](../../../assets/images/ui/operator_view_daylight.png)

## Other views

The start page also offers the full views. They need the Foxglove bridge (`runagi --foxglove`) and much more bandwidth:

| View | Use |
|---|---|
| Drone, full data | Every scan and picture directly from the drone, on a strong Wi-Fi link |
| Simulation | The live map, scan, trajectory and status of a simulator run |
| Simulation, all map layers | Also frontiers and safe corridors; start the stack with `AGIPIX_FOXGLOVE_PROFILE=full` |
| Mission planner | Draw scan paths; start with `runagi --planner` |
| Simulation: place waypoints and fly | View from behind, map from above and planner on one screen; see [Human-in-the-loop autonomy](./3_human_in_the_loop_autonomy.md) |

For a bridge on another computer, add its address: `start.html?view=hw_drone0_lio&ws=ws://<drone IP>:8765`.

## Log of clicks and alarms

The ground station writes what was clicked and which alarms were shown to `~/agipix_recordings/ui`, one file per start. The files stay on the ground computer. `UI_LOG_DIR` changes the folder.

## Network safety

The link is **not encrypted** and has no password. Use it only on a private network or through a VPN. `ground_address:=<ground IP>` makes the drone answer only that address. On the ground computer, the web page and the gateway listen on `127.0.0.1` only.

---

Related:
- [User interface overview](./index.md)
- [Preflight checklist](../real/8_preflight_checklist.md)
- [Surround cameras](../autonomy/1_perception.md)
