# Base image for allegro_h1 / sas_unitree_h1_jazzy.
# SAS drivers for the Unitree H1 on ROS 2 Jazzy.

# ####################################################
#                   Basic setup                      #
# ####################################################

# Start from sas jazzy base image
FROM murilomarinho/sas:jazzy

# Use bash for Dockerfile RUN instructions.
SHELL ["/bin/bash", "-c"]

# declare environment variables and arguments
ENV BASH_ENV=/etc/bash_env
ARG SAS_TOOLS_COMMIT=f376f7dba8b9c3801eb4207bfa8559745ecc8f0d
ARG UNITREE_SDK2_COMMIT=21d0a3b2c46ee48c8fdf2783becb6be3beb0a59b
ARG UNITREE_DRIVERS_COMMIT=6f146afadae769e71a597b18fe21f2918b67ad9c
ARG H1_DRIVER_COMMIT=8c600ac096dfa86676997a12d770ebdb332abc47

# Set working directory
WORKDIR /root/ros_ws

# ####################################################
#            Install standard packages               #
# ####################################################

# Needed packages include git, open CV, and the camera image transports used by the videohub feed.
RUN apt-get update && \
    apt-get purge -y 'ros-jazzy-sas-*-dbgsym' && \
    apt-get install -y --only-upgrade 'ros-jazzy-sas-*' && \
    apt-get install -y --no-install-recommends \
      git \
      libopencv-dev \
      ros-jazzy-image-transport \
      ros-jazzy-compressed-image-transport \
      ros-jazzy-ffmpeg-image-transport && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# ####################################################
#           Configure shell environment              #
# ####################################################

RUN mkdir -p /root/ros_ws/src && \
    cat <<'EOF' > /etc/bash_env
source /opt/ros/jazzy/setup.bash
if [ -f /root/ros_ws/install/setup.bash ]; then
    source /root/ros_ws/install/setup.bash
fi
EOF

RUN echo "source /etc/bash_env" >> /root/.bashrc

# ####################################################
#              Clone source dependencies             #
# ####################################################

RUN git clone --branch main --single-branch \
      https://github.com/Adorno-Lab/sas_tools.git /root/ros_ws/src/sas_tools && \
    git -C /root/ros_ws/src/sas_tools checkout --detach "${SAS_TOOLS_COMMIT}" && \
    git clone --branch main --single-branch \
      https://github.com/unitreerobotics/unitree_sdk2.git /root/ros_ws/src/unitree_sdk2 && \
    git -C /root/ros_ws/src/unitree_sdk2 checkout --detach "${UNITREE_SDK2_COMMIT}" && \
    git clone --branch main --single-branch \
      https://github.com/Adorno-Lab/unitree_drivers.git /root/ros_ws/src/unitree_drivers && \
    git -C /root/ros_ws/src/unitree_drivers checkout --detach "${UNITREE_DRIVERS_COMMIT}" && \
    git clone --branch main --single-branch \
      https://github.com/Adorno-Lab/sas_robot_driver_unitree_h1.git \
      /root/ros_ws/src/sas_robot_driver_unitree_h1 && \
    git -C /root/ros_ws/src/sas_robot_driver_unitree_h1 \
      checkout --detach "${H1_DRIVER_COMMIT}"

# ####################################################
#          Build and install CMake libraries         #
# ####################################################

RUN cmake -S /root/ros_ws/src/unitree_sdk2 \
          -B /tmp/unitree_sdk2_build \
          -DCMAKE_BUILD_TYPE=Release \
          -DCMAKE_INSTALL_PREFIX=/usr/local \
          -DBUILD_EXAMPLES=OFF && \
    cmake --build /tmp/unitree_sdk2_build -j$(nproc) && \
    cmake --install /tmp/unitree_sdk2_build && \
    cmake -S /root/ros_ws/src/unitree_drivers \
          -B /tmp/unitree_build \
          -DCMAKE_BUILD_TYPE=Release \
          -DCMAKE_INSTALL_PREFIX=/usr/local && \
    cmake --build /tmp/unitree_build -j$(nproc) && \
    cmake --install /tmp/unitree_build && \
    ldconfig

# ####################################################
#              Build the ROS 2 workspace             #
# ####################################################

RUN source /opt/ros/jazzy/setup.bash && \
    colcon build \
      --packages-up-to sas_robot_driver_unitree_h1 \
      --cmake-args -DCMAKE_BUILD_TYPE=Release

