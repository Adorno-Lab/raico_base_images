# Base image for the Corin Hexapod 2020 demo 

FROM ros:melodic

SHELL ["/bin/bash", "-c"]

# Install apt dependencies
RUN apt-get update && apt-get install -y \
    python-rosdep \
    python-rosinstall \
    python-catkin-tools \
    build-essential \
    git \
    ros-melodic-robot-state-publisher \
    ros-melodic-control-msgs \
    ros-melodic-gazebo-msgs \
    ros-melodic-xacro \
    ros-melodic-angles \
    ros-melodic-gazebo-plugins \
    ros-melodic-gazebo-ros-control \
    libyaml-cpp-dev \
    python-scipy \
    python-numpy \
    python-matplotlib \
    python-networkx \
    && rm -rf /var/lib/apt/lists/*

# Set working directory
WORKDIR /catkin_ws

# Clone external source dependencies
RUN mkdir -p src/variense && \
    ln -s /opt/ros/melodic/share/catkin/cmake/toplevel.cmake src/CMakeLists.txt && \
    git clone --no-checkout https://github.com/EEEManchester/corin.git src/corin && \
    git -C src/corin checkout --detach bc9c2e31486168628fc3bcac9cfb68b453e3ea57 && \
    git clone --no-checkout https://github.com/ROBOTIS-GIT/DynamixelSDK.git src/DynamixelSDK && \
    git -C src/DynamixelSDK checkout --detach c7e1eb71c911b87f7bdeda3c2c9e92276c2b4627 && \
    git clone --no-checkout https://github.com/EEEManchester/robotis-framework.git src/robotis-framework && \
    git -C src/robotis-framework checkout --detach 6ce52ced9b394c9e6127da31365a1d0ea2974271

# In order to produce the complete image for the demo, users will need to clone the Adorno-Lab/corin-hexapod repo
# (currently private) and create a Dockerfile that extends this one. That Dockerfile should copy the private
# source files into the container, build the catkin workspace, and ensure that the entrypoint scripts are executable. 
# See the private repo for further guidance.
