# my_bot

A basic ROS 2 robot package template including URDF and launch files.

## Overview
This package provides a starting point for developing a robot in ROS 2. It includes a basic URDF (XACRO) description and a launch file to start the `robot_state_publisher`.

## Prerequisites
- [ROS 2](https://docs.ros.org/en/humble/Installation.html) (Humble or later recommended)
- [colcon](https://colcon.readthedocs.io/en/released/user/installation.html)
- `robot_state_publisher`
- `xacro`

## Installation
1. Clone this repository into your workspace's `src` directory:
   ```bash
   cd ~/ros2_ws/src
   git clone <repository_url>
   ```
2. Build the package:
   ```bash
   cd ~/ros2_ws
   colcon build --packages-select my_bot
   ```
3. Source the workspace:
   ```bash
   source install/setup.bash
   ```

## Usage
To launch the robot state publisher and load the robot description:
```bash
ros2 launch my_bot rsp.launch.py
```
You can also toggle sim time:
```bash
ros2 launch my_bot rsp.launch.py use_sim_time:=true
```

## Directory Structure
- `config/`: Configuration files (e.g., controller parameters).
- `description/`: URDF and XACRO files defining the robot's physical structure.
- `launch/`: ROS 2 launch files.
- `worlds/`: Gazebo or other simulation world files.

## License
This project is licensed under the Apache-2.0 License - see the [LICENSE.md](LICENSE.md) file for details.
