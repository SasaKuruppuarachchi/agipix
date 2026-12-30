---
title: Human-in-the-loop autonomy
layout: doc
nav_title: Human-in-the-loop autonomy
wip: true
---

# Human-in-the-loop autonomy

The operator says **where** the drone should go. The planner decides how it gets there and keeps clear of obstacles.

> **Status: first step works in simulation.** You can click waypoints on a map, save the plan and fly it. You cannot change a mission in flight yet. Nothing on this page has been flown on the real drone.

![The simulator screen in flight: view from behind the drone, map from above with passed and coming waypoints, and the text "Flying to waypoint 11 of 20"](../../../assets/images/ui/mission_view_flying.png)

## Place waypoints and fly them (simulation)

> Requires the v2.0.0 development branch, a running simulator ([setup](../sim/2_setup_sim.md)) and the [ground station](./4_ground_station.md), built once.

1. **Start planning,** in the container. The profile gives the area and the flight settings:

   ```bash
   runagi --planner -c <profile.yaml>
   ```

2. **Open the screen.** On the computer, run `agipix_ui/ground_station/ground_station.sh view`, open `http://127.0.0.1:8780/start.html` and choose **Simulation: place waypoints and fly**.
3. **Check the scan height** in the panel. It is 2.5 m at the start. To change it, for example indoors:

   ```bash
   ros2 param set /drone0/mission_planner scan_height 1.4
   ```

4. **Place the points.** Choose **Path** or **Area**. Choose the point tool (circle, top right of the map from above), then click the map. The tool switches off after each point.
5. Click **Make plan**, check the path, then **Save plan**.
6. **Fly it.** The panel shows three commands with Copy buttons: close the planning session, open the plan, take off.

![Planning: five clicked points make a path of 20 waypoints; walls seen by the LiDAR are on the map](../../../assets/images/ui/mission_view_planning.png)

During the flight the panel says what the drone is doing. Passed waypoints turn grey.

## What to know

- **There is no fence yet.** The box on the map only limits where you can place points. The drone may leave it to fly around something.
- **The map shows only what the LiDAR sees from the ground.** Before take-off, space behind walls is empty on the map because it is unknown, not because it is free.
- **Click only on the map from above.** Clicks in the view from behind are refused, because they would land in the wrong place.
- **Planning and flying are separate sessions on purpose.** The planning session has no link to the flight controller.

In two simulated flights in a hospital building, each with 20 waypoints over 88 m at up to 2 m/s, the drone reached every waypoint and passed within 0.25 m of it.

## Planned next

| Step | The operator can |
|---|---|
| 1 | Hold, continue, return and land by button |
| 2 | Draw the search area, fences and keep-out zones |
| 3 | Click a goal in flight, see the planned path, then confirm |
| Later | See the map in colour |

The safety pilot always has the last word: the mode switch on the RC transmitter takes over at any time.

---

Related:
- [Ground station and field link](./4_ground_station.md)
- [Planning and control](../autonomy/2_planning_control.md)
