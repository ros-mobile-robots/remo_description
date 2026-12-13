# remo_description

ROS URDF description package of REMO robot (Research Education Mobile/Modular robot) a highly modifiable and extendable mobile robot based on [Nvidia's Jetbot](https://github.com/NVIDIA-AI-IOT/jetbot). Across all computer, camera and scanner options, Remo uses eight distinct mesh files from the public package [robot_component_models](https://github.com/ros-mobile-robots/robot_component_models). The STL files to 3D print Remo are a separate download. [Mesh Files](#mesh-files) describes both.

![https://raw.githubusercontent.com/ros-mobile-robots/ros-mobile-robots.github.io/main/docs/resources/remo/remo-rviz-spin.gif](https://raw.githubusercontent.com/ros-mobile-robots/ros-mobile-robots.github.io/main/docs/resources/remo/remo-rviz-spin.gif)

## Mesh Files

Remo's model takes the meshes of its parts from two places:

| Parts | Where their meshes are | What a workspace needs |
|:------|:-----------------------|:-----------------------|
| The Raspberry Pi 4 B or Jetson Nano, the breadboard, the Teensy 4.0, the RPLIDAR A2 or A1, both drive wheels and, if selected, the Raspberry Pi camera | The public package [robot_component_models](https://github.com/ros-mobile-robots/robot_component_models) | [The package next to `remo_description`](#purchased-parts-robot_component_models) |
| The 3D printed parts, such as the chassis, the decks, the lidar platform and the camera mounts, and the other purchased parts, such as the motors, the battery pack and the OAK cameras | A separate download. [`meshes/`](meshes) has an empty placeholder for each file | [The downloaded files in `meshes/`](#stl-mesh-files) |

### Purchased parts: robot_component_models

[robot_component_models](https://github.com/ros-mobile-robots/robot_component_models) has display models of off-the-shelf robot components, made from public datasheets, drawings and photos. Remo uses its COLLADA files (`.dae`), which are in metres and have their own colours. Each configuration selects one computer and one [laser scanner](#lidar-types). Both drive wheels share one file.

With only the public files, RViz and Gazebo show the following parts on either deck.

| Camera | Distinct COLLADA files | Parts drawn from those files |
|:-------|:-----------------------|:-----------------------------|
| Raspberry Pi camera (default) | 6 | 7, including the camera |
| OAK-1 or OAK-D | 5 | 6, without a camera since both OAK files are empty placeholders |

The rear caster's ball is visible in every configuration. The model draws it as a sphere without a mesh. Both views below use the Raspberry Pi camera.

![Remo with the Raspberry Pi 4 B on the left and the Jetson Nano on the right. Both views show the breadboard, Teensy, scanner, camera, two drive wheels and caster ball.](docs/images/public_checkout.png)

`remo_description` depends on the package, so add the package before you run `rosdep install` and build the workspace.

From the workspace's root, these commands clone the package's release 1.0.0 next to `remo_description`, build the workspace and source it again:

```bash
git clone --branch 1.0.0 https://github.com/ros-mobile-robots/robot_component_models.git src/robot_component_models
catkin build
source devel/setup.bash
```

If `src/robot_component_models` exists already, for example from an earlier clone of the package's default branch, `git clone` stops because the folder isn't empty, and `vcs import --skip-existing` leaves the folder as it is. Switch that clone to the release instead, then build the workspace and source it again as above:

```bash
git -C src/robot_component_models fetch origin tag 1.0.0
git -C src/robot_component_models checkout --detach refs/tags/1.0.0
```

The next two commands check the result. The first prints the folder where ROS finds the package. The second lists the package's COLLADA files that aren't empty:

```bash
rospack find robot_component_models
find "$(rospack find robot_component_models)/meshes" -name '*.dae' -size +0 | sort
```

For release 1.0.0, `find` lists 11 COLLADA files. The eight files below cover all of Remo's configurations.

- `breadboard_400_point/breadboard_400_point.dae`
- `jetson_nano_dev_kit_b01/jetson_nano_dev_kit_b01.dae`
- `raspberry_pi_4b/raspberry_pi_4b.dae`
- `raspberry_pi_camera_v2/raspberry_pi_camera_v2.dae`
- `rplidar_a1/rplidar_a1.dae`
- `rplidar_a2/rplidar_a2.dae`
- `teensy_4_0/teensy_4_0.dae`
- `tt_motor_wheel_65mm/tt_motor_wheel_65mm.dae`

**Troubleshooting:** the xacro file expands with or without the package. A missing package shows up later, with one of these messages:

| Message | Who reports it | What to do |
|:--------|:---------------|:-----------|
| `Cannot locate rosdep definition for [robot_component_models]` | `rosdep install` | Clone the package into the workspace's `src` folder, as above |
| `Could not load resource [package://robot_component_models/...]` | RViz omits seven parts with the Raspberry Pi camera or six with either OAK camera. The caster ball remains visible | Build the workspace with the package and source `devel/setup.bash` again |
| `Package[robot_component_models] does not have a path`, then `Spawn service failed` | The node `spawn_model` of `gazebo_ros`. Gazebo doesn't load the robot | Build the workspace with the package and source `devel/setup.bash` again |
| `Cannot locate rosdep definition for [libraspberrypi0]` | `rosdep install`, in a workspace with the camera driver `raspicam_node` | Leave `raspicam_node` out of a workspace on a PC, see below |

[`remo_robot.repos`](remo_robot.repos) lists the repositories of a workspace on Remo's Raspberry Pi, for [`vcs import`](https://github.com/dirk-thomas/vcstool). robot_component_models is one of them. Another one is the camera driver `raspicam_node`, which requires the Raspberry Pi's camera libraries. In the diffbot repository's dev container, rosdep can't resolve its dependency `libraspberrypi0`. So for a development workspace on a PC, use the clone command above and don't import this file.

### STL Mesh Files

The STL files in [`meshes/`](meshes) are empty placeholders. Remo's model uses them for 3D printed parts such as the chassis, the decks, the lidar platform and the camera mounts, and for purchased parts such as the motors, the battery pack and the OAK cameras. With the placeholders, these parts don't show in RViz and Gazebo, and there is nothing to print. The downloaded mesh files take the placeholders' places.

This repository does not include the STL mesh files due to size and licensing.

To obtain the mesh files:

1. [Purchase / Register](https://fjp.gumroad.com/l/GnMpU)
2. Download the provided `stl_download_config.yaml` and put the file into the `remo_description` folder, next to this README
3. Run the download script in that folder. The script reads the file from the folder it runs in and writes the mesh files below that folder. From the workspace's root:

```bash
cd src/remo_description
pip install pyyaml requests
python3 scripts/download_assets.py
```

The documentation says which parts to print and how: [3D Printing](https://ros-mobile-robots.com/hardware_setup/3D_print/).

If you find this work useful, please consider the funding options to support the development and design of this robot.

## Camera Types

The [`remo.urdf.xacro`](urdf/remo.urdf.xacro) accepts a `camera_type`
[xacro arg](http://wiki.ros.org/xacro#Rospack_commands) which lets you choose between the following different camera types

| Raspicam v2 with IMX219 | OAK-1 | OAK-D |
|:-----------------------:|:-----:|:-----:|
| [<img src="https://raw.githubusercontent.com/ros-mobile-robots/ros-mobile-robots.github.io/main/docs/resources/remo/camera_types/raspi-cam.png" width="700">](https://raw.githubusercontent.com/ros-mobile-robots/ros-mobile-robots.github.io/main/docs/resources/remo/camera_types/raspi-cam.png) | [<img src="https://raw.githubusercontent.com/ros-mobile-robots/ros-mobile-robots.github.io/main/docs/resources/remo/camera_types/oak-1.png" width="700">](https://raw.githubusercontent.com/ros-mobile-robots/ros-mobile-robots.github.io/main/docs/resources/remo/camera_types/oak-1.png) | [<img src="https://raw.githubusercontent.com/ros-mobile-robots/ros-mobile-robots.github.io/main/docs/resources/remo/camera_types/oak-d.png" width="700">](https://raw.githubusercontent.com/ros-mobile-robots/ros-mobile-robots.github.io/main/docs/resources/remo/camera_types/oak-d.png) |

With `'raspi-cam'`, the Raspberry Pi Camera Module v2 is screwed onto its printed holder. The board rests on the bosses around the holder's four screw bores, and the holder's plate tilts the board by 20°, so the camera looks 20° downwards. `camera_link` is the frame of the board and of the simulated camera.

## Single Board Computer Types

Another xacro argument is `sbc_type`, which selects the single board computer and its deck: `'rpi'` (the default) or `'jetson'`. The value has its own quotes, so put the whole argument in double quotes on the command line. From a sourced workspace, this command expands the model with the Jetson Nano:

```bash
xacro "$(rospack find remo_description)/urdf/remo.urdf.xacro" "sbc_type:='jetson'" > /tmp/remo.urdf
```

The Teensy and the BNO055 IMU plug into the breadboard. The breadboard lies 1 cm further to the rear with the Jetson Nano deck, and both boards move with the breadboard. A custom `imu_xyz` is a position on `chassis_link`, the frame at the base plate's center, so a custom position doesn't move with the deck.

| Jetson Nano | Raspberry Pi 4 B |
|:-----------------------:|:-----:|
| [<img src="https://raw.githubusercontent.com/ros-mobile-robots/ros-mobile-robots.github.io/main/docs/resources/remo/sbc_types/jetson-nano.png" width="700">](https://raw.githubusercontent.com/ros-mobile-robots/ros-mobile-robots.github.io/main/docs/resources/remo/sbc_types/jetson-nano.png) | [<img src="https://raw.githubusercontent.com/ros-mobile-robots/ros-mobile-robots.github.io/main/docs/resources/remo/sbc_types/raspi.png" width="700">](https://raw.githubusercontent.com/ros-mobile-robots/ros-mobile-robots.github.io/main/docs/resources/remo/sbc_types/raspi.png) |

## Lidar Types

The xacro argument `lidar_type` selects the laser scanner and its printed platform: `'a2'` (the default) or `'a1'`.

| `lidar_type` | Laser scanner | Printed platform |
|:-------------|:--------------|:-----------------|
| `'a2'` | Slamtec RPLIDAR A2 | `platfom_rplidar_a2.stl` |
| `'a1'` | Slamtec RPLIDAR A1 | `platform_rplidar_a1.stl` |

The scan's frame is `rplidar_laser_link`. This frame lies on the scanner's rotation axis, in the scan plane. The picture shows the scan's frame and the robot's frame from above:

![Remo from above: the robot's x axis points to the front, the scan's x axis to the rear](docs/images/lidar_frames.png)

The scan's x axis points to the robot's rear with both types, where the A2 has its cable and the A1 its motor. [rplidar_ros](https://github.com/Slamtec/rplidar_ros), the scanners' driver, publishes the scan in such a frame, with the scan angle 0 along the x axis. So a wall in front of the robot appears at a scan angle of ±180°.

The two types differ in these frames and simulation values. All other frames are the same:

| | `'a2'` | `'a1'` |
|:--|:--|:--|
| `rplidar_laser_link` on `lidar_platform_link` | `0.002 0.0 0.07` m | `0.0052 0.0006 0.071` m: 3.2 mm further to the front, 0.6 mm further to the left, 1 mm higher |
| `slamtec_holder_link` and `slamtec_usb_to_serial_link`, the USB adapter and its holder on the platform's left side | | 2 mm higher |
| Shortest and longest distance of the simulated scanner | 0.1 m and 30 m | 0.15 m and 12 m |
| Scans per second of the simulated scanner | 12 | 5.5 |

Each type's values are in [`config/remo/sensors.yaml`](config/remo/sensors.yaml) (`laser`) and [`config/remo/base.yaml`](config/remo/base.yaml) (`lidar_platform`), under the key `types`. The comments there say which values come from Slamtec's datasheets and which are simulation settings.

## Selecting the Types and Checking the Result

The model has three xacro arguments for its types:

| xacro argument | Values | Default |
|:---------------|:-------|:--------|
| `camera_type` | `'raspi-cam'`, `'oak-1'`, `'oak-d'` | `'raspi-cam'` |
| `sbc_type` | `'rpi'`, `'jetson'` | `'rpi'` |
| `lidar_type` | `'a2'`, `'a1'` | `'a2'` |

From a sourced workspace, run [`view_remo.launch`](launch/view_remo.launch) with `lidar_type:=a1` to see the A1 in RViz with the default computer and camera.

```bash
roslaunch remo_description view_remo.launch lidar_type:=a1
```

This command sets `robot_description` for the viewer. It leaves `/tmp/remo.urdf` untouched. Close RViz to return to the shell.

The [diffbot launch files](#usage) select Remo with `model:=remo`. They don't pass `lidar_type` to xacro, so they load the A2.

For the joint and [Gazebo scan](#checking-the-simulated-scan) checks, **regenerate `/tmp/remo.urdf` for each scanner**. The commands below save a model with the Jetson Nano, Raspberry Pi camera and A1, check the file and show it in RViz. To check the A2, repeat the commands with `"lidar_type:='a2'"`. Keep the inner quotes around each value when calling xacro directly.

```bash
xacro "$(rospack find remo_description)/urdf/remo.urdf.xacro" \
  "sbc_type:='jetson'" "camera_type:='raspi-cam'" "lidar_type:='a1'" > /tmp/remo.urdf
check_urdf /tmp/remo.urdf
roslaunch remo_description view_remo.launch urdf_file:="cat /tmp/remo.urdf"
```

`check_urdf` comes with Ubuntu's package `liburdfdom-tools`. Here `urdf_file` tells the viewer to read the saved file with `cat`. After closing RViz, check the scanner's joint in that file.

```bash
grep -A 3 'joint name="rplidar_laser_joint"' /tmp/remo.urdf
```

With `'a1'`, the joint's origin is `xyz="0.0052 0.0006 0.071"` on `lidar_platform_link`, with a yaw of π (`rpy="0 0 3.14159…"`). With `'a2'`, the origin is `xyz="0.002 0.0 0.07"`, with the same yaw. With the public repositories alone, RViz shows the scanner. The printed platform under the scanner needs the [STL mesh files](#stl-mesh-files).

### Checking the Simulated Scan

Start Gazebo with an empty world for each scanner. Replacing the [saved URDF](#selecting-the-types-and-checking-the-result) leaves any robot already in Gazebo unchanged.

```bash
roslaunch gazebo_ros empty_world.launch
```

In a second terminal, load the saved file into `/diffbot/robot_description` and spawn Remo from that parameter. The simulated scanner publishes on `/diffbot/scan`.

```bash
rosparam set -t /tmp/remo.urdf /diffbot/robot_description
rosrun gazebo_ros spawn_model -urdf -param /diffbot/robot_description -model remo
```

To check the scan direction, place a box across the robot's path at scan height. Set its **near face** perpendicular to the robot's x axis, 1 m ahead of the drive axle's midpoint (`base_link`). For a box 1 m deep along x, put its centre 1.5 m ahead of the axle.

Both ends of the scan (−180° and +180°) point forward. The scan origin lies 76 mm behind the axle for the A2 and 72.8 mm behind it for the A1. The first and last ranges therefore include that extra distance. Gazebo adds noise, so individual readings vary.

| What to check | Command | `'a2'` | `'a1'` |
|:--------------|:--------|:-------|:-------|
| The scan's frame | `rostopic echo -n 1 /diffbot/scan/header/frame_id` | `rplidar_laser_link` | `rplidar_laser_link` |
| The shortest distance in metres | `rostopic echo -n 1 /diffbot/scan/range_min` | 0.1, printed as `0.10000000149011612` | 0.15, printed as `0.15000000596046448` |
| The longest distance in metres | `rostopic echo -n 1 /diffbot/scan/range_max` | `30.0` | `12.0` |
| Scan rate in simulated time (observed examples) | `rostopic hz /diffbot/scan` | 11.905 Hz (84 ms between scans) | 5.495 Hz (182 ms between scans) |
| Distance to the box at both ends of the list | `rostopic echo -n 1 /diffbot/scan/ranges` | About 1.076 m | About 1.073 m |

The [configured rates](#lidar-types) are 12 Hz for the A2 and 5.5 Hz for the A1. In the examples, Gazebo advanced in 1 ms steps. Press Ctrl+C to stop `rostopic hz` before checking the ranges.

Gazebo's terminal also shows `No p gain specified for pid` for the two wheel joints. The wheels' controller gains come from the diffbot repository's launch files, which this check doesn't use, and the scan doesn't depend on them.

The diffbot repository's drive test, `sim_drive_remo.test`, makes no assertions about `/diffbot/scan`. Use the checks above to verify the simulated scanner separately.


## Usage

The [ros-mobile-robots/diffbot](https://github.com/ros-mobile-robots/diffbot) repository provides launch files for Gazebo and the real robot. In a catkin workspace, append `model:=remo` to a `roslaunch` command that accepts `model` to load Remo with the default A2. To view or simulate the A1, follow [Selecting the Types and Checking the Result](#selecting-the-types-and-checking-the-result).

### Assembly

For assembly instructions please watch the video below:

[![remo fusion animation](https://raw.githubusercontent.com/ros-mobile-robots/ros-mobile-robots.github.io/main/docs/resources/remo/remo_fusion_animation.gif)](https://youtu.be/6aAEbtfVbAk)


## Contributing

You addons to Remo are most welcome, feel free to open a discussion/issue or directly create a pull request.

## :handshake: Acknowledgment

- [Louis Morandy-Rapiné](https://louisrapine.com/) for his great work on REMO robot and designing it in [Fusion 360](https://www.autodesk.com/products/fusion-360/overview).


## License

`remo_description` is licenses under the [BSD-3 clause](./LICENSE).
See also [open-source-license-acknowledgements-and-third-party-copyrights.md](open-source-license-acknowledgements-and-third-party-copyrights.md).
