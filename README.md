# robot_info_msgs

ROS 2 custom interfaces used for the optional EXTRA of the Robot Programming final assignment.

This package mirrors the custom ROS 1 interfaces from `robotinfo_msgs` so that `ros1_bridge` can be compiled from source and bridge the custom message and services between ROS 1 Noetic and ROS 2 Foxy.

## Interfaces

### Message
- `GameUserMsg.msg`

### Services
- `GetUserScore.srv`
- `SetGameDifficulty.srv`

## Team
- Luis Ros
- Leandro Bernal
- Nicolás Hernández

## Build

```bash
source /opt/ros/foxy/setup.bash
cd ~/ros2_ws
colcon build --packages-select robotinfo_msgs
source ~/ros2_ws/install/setup.bash
