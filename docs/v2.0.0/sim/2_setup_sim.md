---
title: Simulation Setup
layout: doc
---
# Setting Up the Agipix Simulation Environment

### Prerequisites for host PC
- Ubuntu 24.04 (Isaac Sim 6.3 no longer supports 22.04)
- NVIDIA RTX GPU with 16 GB of memory or more, 32 GB of RAM or more
- NVIDIA driver: 595.58.03 is the version NVIDIA tested with Isaac Sim 6.3. Agipix was validated on 580.196.07.
- Disk: 26 GB for Isaac Sim and about 100 GB for the asset pack, plus about 170 GB of temporary space for the downloads (can be another disk)
- `curl`, `unzip`, `tmux`

### ROS 2
You do not need ROS 2 on the host. Isaac Sim brings its own ROS 2 libraries, and the autonomy stack runs in the [agidocker](https://github.com/SasaKuruppuarachchi/agidocker) container (ROS 2 Humble).

### tmux
```bash
sudo apt install tmux
cd && git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
```

&emsp; if you are new to tmux or not already familiar wit tmux
```bash
wget https://raw.githubusercontent.com/SasaKuruppuarachchi/SasaKuruppuarachchi/main/.tmux.conf -P ~/
```
&emsp; go to .tmux.conf and edit line 12 "set -g prefix \`". This charactor "\`" depends on your keyboard layout.

# Isaac Sim and AgiSIM Installation
> Tested with Isaac Sim 6.3.0. Isaac Sim 6.0.1 still works.

AgiSIM contains the drone, the environments, the setup scripts and its own version of Pegasus Simulator. Do not install upstream Pegasus separately.

```bash
cd ~ && git clone https://github.com/SasaKuruppuarachchi/AgiSIM.git --recursive
cd ~/AgiSIM
scripts/install_isaacsim.sh --with-assets      # add --downloads /path/on/another/disk if space is short
echo 'source ~/AgiSIM/scripts/isaac_run.sh' >> ~/.bashrc && source ~/.bashrc
```

The script downloads Isaac Sim and its asset pack, checks them, installs to `~/isaacsim-6.3.0`, registers the Mid-360 lidar and installs the Pegasus extension. If it is interrupted, run it again.

- **Asset pack already on disk?** Leave out `--with-assets`.
- **Isaac Sim already installed?** Run `scripts/setup_isaacsim.sh --path DIR` to do only the AgiSIM part.

> **Note:** The first start compiles shaders for about 10 minutes. The simulation looks frozen meanwhile. Later starts take about 15 seconds.

### Installing Qgroundcontrol (for PX4 based implementations)
&emsp; Follow the latest instructions at the [official page](https://docs.qgroundcontrol.com/master/en/qgc-user-guide/getting_started/download_and_install.html)

```bash
sudo usermod -aG dialout "$(id -un)"
```
(Optional) Disable ModemManager On some Ubuntu-based systems, ModemManager can claim serial ports that QGC needs. If you don't use it elsewhere, mask or remove it.
```bash
# preferred: stop and mask the service
sudo systemctl mask --now ModemManager.service

# or, if you’d rather remove the package
sudo apt remove --purge modemmanager
```
On the command prompt, enter:
```bash
sudo apt install gstreamer1.0-plugins-bad gstreamer1.0-libav gstreamer1.0-gl -y
sudo apt install libfuse2 -y
sudo apt install libxcb-xinerama0 libxkbcommon-x11-0 libxcb-cursor-dev -y
```
To install QGroundControl:

1. Download [QGroundControl-x86_64.AppImage](https://d176tv9ibo4jno.cloudfront.net/latest/QGroundControl-x86_64.AppImage).

2. Make the AppImage executable

```bash
chmod +x QGroundControl-x86_64.AppImage
./QGroundControl-x86_64.AppImage
```

### PX4 firmware

```bash
# Linux packages
sudo apt install git make cmake python3-pip

# Python packages
pip install kconfiglib jinja2 empy jsonschema pyros-genmsg packaging toml numpy future

cd $HOME
git clone https://github.com/PX4/PX4-Autopilot.git -b v1.17.0 --recursive
cd PX4-Autopilot
make px4_sitl_default none
```
if PX4 launched properly you can exit out of it.
&emsp; For further information [visit here](https://docs.px4.io/main/en/dev_setup/building_px4.html)

##### (Optional) If an `externally-managed-environment` Use an venv
```bash
sudo apt install python3-venv python3-pip python3-full
cd PX4-Autopilot
# setup and activate venv
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install empy jinja2 numpy toml pyyaml packaging
# install and fix python deps
pip install kconfiglib jinja2 empy jsonschema pyros-genmsg packaging toml numpy future
pip uninstall empy
pip install empy==3.3.4
# Build Px4 
make clean
make px4_sitl_default none
```

To synchronise the time stamps with the simulator we need to set the parameter [UXRCE_DDS_SYNCT](https://docs.px4.io/main/en/advanced_config/parameter_reference.html#UXRCE_DDS_SYNCT) to `false`. To do that,
1. Open the rcS file at `/PX4-Autopilot/ROMFS/px4fmu_common/init.d-posix/rcS`
2. Paste the following line before ´#Autostart ID´
```bash
param set-default UXRCE_DDS_SYNCT 0
param set-default UXRCE_DDS_DOM_ID 5
```
3. Rebuild the firmware
```bash
cd $HOME
cd PX4-Autopilot
make px4_sitl_default none
```
4. Make sure to set the parameter `use_sim_time` (of each ROS2 node) to `true`

#### MicroXRCE DDS Primary link -> udp8

and launching ```agidocker```
```bash
agidocker
# *** Inside agidocker
cd /workspaces/dds
git clone -b v2.4.3 https://github.com/eProsima/Micro-XRCE-DDS-Agent.git
cd Micro-XRCE-DDS-Agent

```
According to the Fast RTPS documentation specify the ROS2 domain ID by adding the following to the participant profile into the `agent.refs`

```xml
<participant .....>
    <rtps>
        .....
        <builtin>
            <domainId>5</domainId>
        </buitin>
    </rtps>
</participan
```

```bash
# *** Inside agidocker
mkdir build
cd build
cmake ..
make
sudo make install
sudo ldconfig /usr/local/lib/
sudo MicroXRCEAgent serial --dev udp8 -p 8888
```



##  Software Setup
Follow the next steps
[Software Setup for px4](../real/9_software_setup.md)
[Perception](../autonomy/1_perception.md)
[Planning and Control](../autonomy/2_planning_control.md)

## Running the Simulation

1. Open a new terminal to launch the simulator
   ```bash
   agisim                                                              # tmux with Isaac Sim and QGroundControl
   python3 ~/AgiSIM/examples/8_agipix_launch.py --environment AKW_C    # only the simulator, no window
   ```

2. In a new terminal run the docker container
   ```bash
   # inside the agidocker container
   runagi
   ```
3. Controlling the drone

Follow the instructions in the top right pane of docker tmux window

4. Opening the UI

   1. Start the stack with `runagi --foxglove`
   2. Open [Foxglove](https://app.foxglove.dev/) and connect to `ws://localhost:8765`, or use [Lichtblick without an account](../ui/4_ground_station.md#other-views)

## Simulation options

`python3 ~/AgiSIM/examples/8_agipix_launch.py --help` lists everything. The most useful options:

| Option | Effect |
|---|---|
| `--environment NAME` | World: industrial interiors (`AKW_C`, `AKW_2F`), `Hospital`, `Office`, `Full Warehouse` and several forests (`FOREST_PINE_HILLS`, ...) |
| `--gui` | Show the Isaac Sim window (default: no window) |
| `--lidar-profile Mid_360_NR` | The real Mid-360's non-repetitive scan; default on Isaac Sim 6.3. `Mid_360` is a simpler 40-line pattern |
| `--livox-imu` | Publish an emulated Mid-360 IMU at 200 Hz |
| `--flow` | Emulate the ARK Flow MR (optical flow and range) and set PX4 up for it |
| `--splat-mode` | Replace the RealSense with the four fisheye cameras and publish the stitched panorama |
| `--record-video DIR` | Record a chase view and the onboard cameras (needs `--splat-mode`) |
| `--wind FILE.json` | Wind; see below |
| `--ground-effect [FILE.json]` | Extra rotor thrust close to surfaces; see below |
| `--preflight` | Check the installation without starting Isaac Sim |

### Wind

The wind acts through the drone's drag. This file gives 6 m/s from the south-west with random gusts:

```json
{
  "mean": [5.2, 3.0, 0],
  "gust": {"std": [1.5, 1.5, 0.75], "tau": 1.0, "seed": 1}
}
```

You can also add single gusts (`events`) and local fields such as a draft through a doorway (`zones`). All keys are described at the top of `examples/agipix_wind.py`. The drag values are assumptions; they have not been measured on the real drone.

### Ground effect

Close to a surface, a rotor produces more thrust. AgiSIM uses the published quadrotor model of [Sánchez-Cuevas et al. (2017)](https://doi.org/10.1155/2017/1823056), evaluated for each rotor with the height of the surface below it, so a tilted drone and a landing on an edge are covered too. On Agipix the model gives:

| Height of the feet | Extra thrust |
|---|---|
| On the ground | 7 % |
| 10 cm | 4 % |
| 20 cm | 2 % |
| 50 cm | below 1 % |

It therefore matters only for takeoff and landing. The strength on the real drone has not been measured; set `"gain"` in the settings file to try a stronger effect.

Now we are ready for autonomy setup. See [Instructions](../autonomy/1_perception.md) to continue.






