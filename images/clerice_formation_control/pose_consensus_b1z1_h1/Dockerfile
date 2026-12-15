# Base image for clerice_formation_control / pose_consensus_b1z1_h1.
# Public dependencies of the pose consensus formation control experiment with the Unitree B1Z1 and the Unitree H1,
# on ROS 2 Jazzy: the SAS drivers of the B1, the Z1, and the H1, the EKF of the B1, and the libraries used by the
# formation agents, the task manager, and the supervisor GUI.
#
# The ROS 2 packages of the experiment (consensus_protocol, consensus_protocol_msgs, and
# pose_consensus_formation_control) live in a private repository and are NOT part of this image. Images derived from
# this one copy them into /app/software/ROS2/ros2_ws/src and build them (see README.md).
#
# Per RAICo's Docker standards, SAS-dependent containers must derive from murilomarinho/sas:jazzy.
# https://github.com/Adorno-Lab/development-guidelines/tree/main/3-docker-standards

FROM murilomarinho/sas:jazzy
SHELL ["/bin/bash", "-c"]
ENV BASH_ENV="/etc/bash_env"

LABEL org.opencontainers.image.source="https://github.com/Adorno-Lab/raico_base_images"
LABEL org.opencontainers.image.description="Base image for clerice_formation_control / pose_consensus_b1z1_h1"
LABEL org.opencontainers.image.licenses="LGPL-2.1-only"



########################################################################################################
# Update SAS
RUN apt-get update && \
    apt-get purge -y 'ros-jazzy-sas-*-dbgsym' && \
    apt-get install -y --only-upgrade 'ros-jazzy-sas-*' && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Qt (supervisor GUI, haptic_simulator), the QP solver of the agents (MarinhoLab/solver-qpoases), OpenCV and the
# image transports of the camera of the H1 driver, and vim (to edit files in the on-board computers over ssh)
RUN apt-get update && \
    apt-get install -y \
      vim \
      qt6-base-dev \
      libfmt-dev \
      libmarinholab-solver-qpoases \
      libopencv-dev \
      ros-jazzy-image-transport \
      ros-jazzy-compressed-image-transport \
      ros-jazzy-ffmpeg-image-transport && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

RUN mkdir -p ~/git



########################################################################################################
# Install unitree_kinematics (CFFSerialRobot, UnitreeZ1Robot, UnitreeH1Robot)
RUN cd ~/git/ && \
    git clone https://github.com/Adorno-Lab/unitree_kinematics.git && \
    cd ~/git/unitree_kinematics/ && \
    cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local && \
    cmake --build build -j$(nproc) && \
    cmake --install build && \
    ldconfig

########################################################################################################
# Install robot_constraint_editor and robot_constraint_manager (VFIs, configuration files version 3).
# The editor goes first: the manager links to it. Only the library of the manager is built and installed (not its
# tests, nor the googletest that its CMakeLists.txt fetches).
RUN cd ~/git/ && \
    git clone https://github.com/Adorno-Lab/robot_constraint_editor.git && \
    cd ~/git/robot_constraint_editor/ && \
    cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local && \
    cmake --build build -j$(nproc) && \
    cmake --install build && \
    ldconfig

RUN cd ~/git/ && \
    git clone https://github.com/Adorno-Lab/robot_constraint_manager.git && \
    cd ~/git/robot_constraint_manager/ && \
    cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local -DINSTALL_GTEST=OFF && \
    cmake --build build --target robot_constraint_manager -j$(nproc) && \
    cmake --install build && \
    ldconfig

########################################################################################################
# Install the Unitree SDK 2 and unitree_drivers (used by the H1 driver). The SDK goes first: unitree_drivers links to
# it. The SDK is pinned to the commit used by the submodule of sas_robot_driver_unitree_h1.
RUN cd ~/git/ && \
    git clone https://github.com/unitreerobotics/unitree_sdk2.git && \
    cd ~/git/unitree_sdk2/ && \
    git checkout 21d0a3b2c46ee48c8fdf2783becb6be3beb0a59b && \
    cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local && \
    cmake --build build -j$(nproc) && \
    cmake --install build && \
    ldconfig

RUN cd ~/git/ && \
    git clone https://github.com/Adorno-Lab/unitree_drivers.git && \
    cd ~/git/unitree_drivers/ && \
    cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local && \
    cmake --build build -j$(nproc) && \
    cmake --install build && \
    ldconfig



########################################################################################################
# Create the ROS 2 workspace
WORKDIR /app

RUN mkdir -p /app/software/ROS2/ros2_ws/src

########################################################################################################
# Clone sas_tools (sas_legged_msgs and the legged robot driver clients), haptic_tools (haptic_tools_core and
# haptic_simulator), and the drivers of the B1 and the Z1
RUN cd /app/software/ROS2/ros2_ws/src && \
    git clone https://github.com/Adorno-Lab/sas_tools.git && \
    git clone https://github.com/Adorno-Lab/haptic_tools.git && \
    git clone -b main https://github.com/Adorno-Lab/sas_robot_driver_unitree_b1.git --recursive && \
    git clone -b main https://github.com/Adorno-Lab/sas_robot_driver_unitree_z1.git --recursive

# EKF of the B1 (sas_unitree_b1_ekf) and the launch files of the drivers and the EKF of each B1Z1
# (sas_unitree_b1z1_control_template), from sas_unitree_b1z1_control_template
RUN cd ~/git/ && \
    git clone -b main https://github.com/Adorno-Lab/sas_unitree_b1z1_control_template.git && \
    cp -r ~/git/sas_unitree_b1z1_control_template/ros2_ws/src/sas_unitree_b1_ekf \
          ~/git/sas_unitree_b1z1_control_template/ros2_ws/src/sas_unitree_b1z1_control_template \
          /app/software/ROS2/ros2_ws/src/

########################################################################################################
# Driver of the H1, without its submodules (the Unitree SDK 2 and unitree_drivers are installed above, and sas_tools
# is cloned above). Its CMakeLists.txt compiles the sources of sas_tools from submodules/sas_tools, so that path is a
# symbolic link to the sas_tools of the workspace. colcon does not look for packages inside another package, so the
# workspace still has a single sas_tools and a single sas_legged_msgs.
RUN cd /app/software/ROS2/ros2_ws/src && \
    git clone https://github.com/Adorno-Lab/sas_robot_driver_unitree_h1.git && \
    cd sas_robot_driver_unitree_h1 && \
    rmdir submodules/sas_tools && \
    ln -s /app/software/ROS2/ros2_ws/src/sas_tools submodules/sas_tools



########################################################################################################
# Build the ROS 2 packages
RUN source /opt/ros/jazzy/setup.bash && \
    cd /app/software/ROS2/ros2_ws/ && \
    colcon build --packages-up-to sas_tools haptic_tools_core haptic_simulator \
                                  sas_robot_driver_unitree_b1 sas_robot_driver_unitree_z1 \
                                  sas_unitree_b1_ekf sas_unitree_b1z1_control_template \
                                  sas_robot_driver_unitree_h1 \
                 --cmake-args -DCMAKE_BUILD_TYPE=Release

# Add some useful shortcuts
RUN echo "source /opt/ros/jazzy/setup.bash" >> /etc/bash_env
RUN echo "source /app/software/ROS2/ros2_ws/install/setup.bash" >> /etc/bash_env
RUN echo "alias cdros2='cd /app/software/ROS2/ros2_ws/' " >> /etc/bash_env
RUN echo "alias buildros2='cdros2 && colcon build && source install/setup.bash' " >> /etc/bash_env

RUN echo "source /etc/bash_env" >> ~/.bashrc
