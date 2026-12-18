# clerice_formation_control / pose_consensus_b1z1_h1

Published as `ghcr.io/adorno-lab/clerice_formation_control/pose_consensus_b1z1_h1`.

## Specs

This image contains the public dependencies of the pose consensus formation control experiment with the Unitree B1Z1 and the Unitree H1. It is based on Ubuntu 24.04 AMD64, ROS2 Jazzy, SAS, and DQ Robotics (`murilomarinho/sas:jazzy`), and is powered by the following repositories.

ROS2 packages (built in `/app/software/ROS2/ros2_ws/`):

- https://github.com/Adorno-Lab/sas_robot_driver_unitree_b1
- https://github.com/Adorno-Lab/sas_robot_driver_unitree_z1
- https://github.com/Adorno-Lab/sas_unitree_b1z1_control_template: `sas_unitree_b1_ekf` and `sas_unitree_b1z1_control_template`
- https://github.com/Adorno-Lab/sas_robot_driver_unitree_h1
- https://github.com/Adorno-Lab/sas_tools: `sas_tools` and `sas_legged_msgs`
- https://github.com/Adorno-Lab/haptic_tools: `haptic_tools_core` and `haptic_simulator`

Libraries (installed in `/usr/local`):

- https://github.com/Adorno-Lab/unitree_kinematics (`CFFSerialRobot`, `UnitreeZ1Robot`, `UnitreeH1Robot`)
- https://github.com/Adorno-Lab/robot_constraint_editor
- https://github.com/Adorno-Lab/robot_constraint_manager
- https://github.com/unitreerobotics/unitree_sdk2 (pinned to the commit used by `sas_robot_driver_unitree_h1`) and https://github.com/Adorno-Lab/unitree_drivers
- https://github.com/MarinhoLab/solver-qpoases (`libmarinholab-solver-qpoases`), Qt 6, and OpenCV (from apt)

Some features:

- The ROS2 workspace folder is located in /app/software/ROS2/ros2_ws/, and it is sourced in `/etc/bash_env`.
- The ROS2 packages of the experiment (`consensus_protocol`, `consensus_protocol_msgs`, and `pose_consensus_formation_control`) are not part of this image, since they are in a private repository. Copy them in your image and build them.
- The ROS_DOMAIN_ID is not defined. You are required to set it in your image. For instance, from the root of the repository of the experiment:

```docker

FROM ghcr.io/adorno-lab/clerice_formation_control/pose_consensus_b1z1_h1:latest
SHELL ["/bin/bash", "-c"]
ENV BASH_ENV="/etc/bash_env"

RUN echo "export ROS_DOMAIN_ID=77" >> /etc/bash_env

COPY ./software/ROS2/ros2_ws/src/consensus_protocol /app/software/ROS2/ros2_ws/src/consensus_protocol
COPY ./software/ROS2/ros2_ws/src/consensus_protocol_msgs /app/software/ROS2/ros2_ws/src/consensus_protocol_msgs
COPY ./software/ROS2/ros2_ws/src/pose_consensus_formation_control /app/software/ROS2/ros2_ws/src/pose_consensus_formation_control

RUN cd /app/software/ROS2/ros2_ws/ && \
    colcon build --packages-up-to pose_consensus_formation_control_bringup \
                 --cmake-args -DCMAKE_BUILD_TYPE=Release

### Your additional components

RUN echo "source /etc/bash_env" >> ~/.bashrc
```

