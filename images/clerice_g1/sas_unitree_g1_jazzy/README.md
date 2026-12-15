# clerice_g1 / sas_unitree_g1_jazzy

Published as `ghcr.io/adorno-lab/clerice_g1/sas_unitree_g1_jazzy`, for `linux/amd64` (desktop computer) and `linux/arm64` (onboard computer of the G1).

## Specs

This image contains the SAS driver of the Unitree G1 and its dependencies. It is based on Ubuntu 24.04, ROS2 Jazzy, SAS, and DQ Robotics (`murilomarinho/sas:jazzy`), and is powered by the following repositories.

ROS2 packages (built in `/app/software/ROS2/ros2_ws/`):

- https://github.com/Adorno-Lab/sas_robot_driver_unitree_g1
- https://github.com/Adorno-Lab/unitree_videohub_bridge
- https://github.com/Adorno-Lab/sas_tools
- https://github.com/Adorno-Lab/haptic_tools

Libraries:

- https://github.com/unitreerobotics/unitree_sdk2 (installed in `/opt/unitree_robotics`)
- https://github.com/Adorno-Lab/unitree_drivers
- https://github.com/MarinhoLab/sas_cpp (`libmarinholab-sas-core`, from apt)
- https://github.com/MarinhoLab/solver-qpoases
- https://github.com/Adorno-Lab/robot_constraint_editor
- https://github.com/Adorno-Lab/robot_constraint_manager
- https://github.com/Adorno-Lab/unitree_kinematics
- DQ Robotics and its CoppeliaSim ZMQ interface, Qt 6, OpenCV, the image transports, and the camera tools (from apt)
- `ros-jazzy-sas-operator-side-receiver` (receiver of the haptic device), from the noncommercial (CC BY-NC) repository of SmartArmStack

Some features:

- The ROS2 workspace folder is located in /app/software/ROS2/ros2_ws/, and it is sourced in `/etc/bash_env`.
- The ROS_DOMAIN_ID is not defined. You are required to set it in your image. For instance:

```docker

FROM ghcr.io/adorno-lab/clerice_g1/sas_unitree_g1_jazzy:latest
SHELL ["/bin/bash", "-c"]
ENV BASH_ENV="/etc/bash_env"

RUN echo "export ROS_DOMAIN_ID=1" >> /etc/bash_env

### Your additional components

RUN echo "source /etc/bash_env" >> ~/.bashrc
```
