---
title: Simulation overview
nav_title: Overview
layout: doc
---
# Agipix (Simulation) — Quick Guide

Use this page to set up the AgiSIM digital twin workflow and run parity experiments before real flights.

![Sim overview](../../../assets/images/diag/sim_overview.png)



## Simulation Setup

- Host: Ubuntu 24.04 with an NVIDIA RTX GPU. ROS 2 is not needed on the host.
- Install Isaac Sim 6.3 and AgiSIM with one script, then build PX4 SITL.
- Keep the same containerized stack used on hardware for sim-to-real parity.

Read: [Docker Build](../real/3_docker_build.md) and [Simulation Setup](./2_setup_sim.md)

## Run the Simulation
- Start AgiSIM with its launch script (the first start compiles shaders for about 10 minutes).
- In the container/session, build and run the control stack; follow the provided tmux panes.
- Connect visualization via Foxglove at ws://localhost:8765 (see details in the setup doc).

 <div class="video-container text-width">
	<iframe
		src="https://www.youtube.com/embed/tTsIn8vay7c"
		title="YouTube video player"
		frameborder="0"
		allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
		allowfullscreen
	></iframe>
	<p class="small" style="margin-top:0.4em; opacity:0.85;">Quadrotor Simulation of 3D mapping of cluttered environment in IsaacSIM using PX4 and ROS2 - Agipix</p>
	<!-- To change the video, replace EMFauA1CU8M with the new YouTube ID. -->
	<!-- If you prefer privacy-enhanced mode, use: https://www.youtube-nocookie.com/embed/VIDEO_ID -->
</div>

## What the digital twin models

| Part | In AgiSIM |
|---|---|
| Livox Mid-360 | The real sensor's non-repetitive scan pattern, range noise and per-point time; optional emulated Livox IMU |
| Optical flow and range | Emulated ARK Flow MR, sent to PX4 like the real sensor |
| Cameras | Four fisheye cameras at the landing gear, stitched into one 10 Hz panorama as on the drone |
| Wind | Mean wind, gusts and local drafts, acting through the drone's drag |
| Ground effect | Extra thrust per rotor close to the floor, a table or a step |

Wind and ground effect are off by default. See [Simulation options](./2_setup_sim.md#simulation-options).

## Next steps
- Continue to [Autonomy Quick Guide](../autonomy/index.md)
- Continue to [UI Quick Guide](../ui/index.md)
- Going to hardware: [Real Robot Quick Guide](../real/index.md)
