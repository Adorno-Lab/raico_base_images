# allegro_h1 / sas_unitree_h1_jazzy

Published as `ghcr.io/adorno-lab/allegro_h1/sas_unitree_h1_jazzy`.

## Specs

This image contains the SAS drivers for the Unitree H1 and is based on ROS 2 Jazzy. The image includes the following repositories.

- https://github.com/Adorno-Lab/sas_tools
- https://github.com/unitreerobotics/unitree_sdk2
- https://github.com/Adorno-Lab/unitree_drivers
- https://github.com/Adorno-Lab/sas_robot_driver_unitree_h1

The image also installs OpenCV and ROS 2 image transport packages, including compressed and FFmpeg image transport support. It builds the Unitree SDK2 and Unitree drivers into `/usr/local`, then builds the `sas_robot_driver_unitree_h1` package and its dependencies in a ROS 2 workspace.

Features / Notes:

- The ROS 2 workspace folder is located at `/root/ros_ws/`.
- The workspace's `install/setup.bash` file is sourced automatically when `/etc/bash_env` is loaded.
- The ROS_DOMAIN_ID is not defined. You are required to set it in your image. For instance:

```docker

FROM ghcr.io/adorno-lab/allegro_h1/sas_unitree_h1_jazzy:latest
SHELL ["/bin/bash", "-c"]
ENV BASH_ENV="/etc/bash_env"

RUN echo "export ROS_DOMAIN_ID=77" >> /etc/bash_env

### Your additional components

RUN echo "source /etc/bash_env" >> ~/.bashrc
```