FROM murilomarinho/sas:jazzy

# Use bash as the default shell
SHELL ["/bin/bash", "-c"]

# Install apt dependencies.
RUN apt-get update && apt-get install -y --no-install-recommends \
        git \
        python3-yaml \
    && rm -rf /var/lib/apt/lists/*

# Set working directory
WORKDIR /sas_robot_driver_dynamixel

# Fetch and install the Dynamixel SDK.
RUN git init /tmp/DynamixelSDK \
    && git -C /tmp/DynamixelSDK remote add origin https://github.com/ROBOTIS-GIT/DynamixelSDK.git \
    && git -C /tmp/DynamixelSDK fetch --depth 1 origin 2ded684dff05a40ac78d6a16105c6ddc1b3b9930 \
    && git -C /tmp/DynamixelSDK checkout --detach FETCH_HEAD \
    && cmake -S /tmp/DynamixelSDK/c++ -B /tmp/dynamixel-sdk-build -DCMAKE_INSTALL_PREFIX=/usr/local \
    && cmake --build /tmp/dynamixel-sdk-build \
    && cmake --install /tmp/dynamixel-sdk-build \
    && ldconfig

# Add the sourcing of the ROS2 overlay to the bashrc file.
RUN printf '%s\n' \
        '# Source the ROS2 overlay, as instructed in https://ros2-tutorial.readthedocs.io' \
        'source install/setup.bash' >> /root/.bashrc

# Define aliases used in scripts
RUN cat <<'EOF' >> /root/.bashrc
alias build_and_source='[ -d build ] && rm -rf build; [ -d install ] && rm -rf install; [ -d log ] && rm -rf log; colcon build && source install/setup.bash'

launch_driver() {
    if [ $# -ne 1 ]; then
        echo "Usage: launch_driver <path_to_config_file>"
        return 1
    fi

    ros2 launch sas_robot_driver_dynamixel driver_launch.py robot_config:="$1"
}
EOF

# In order to produce the complete image for the Dynamixel drivers, users will need to clone the 
# Adorno-Lab/sas_robot_driver_dynamixel repo (currently private) and create a Dockerfile that extends this one. That 
# Dockerfile should copy the private source files into the container, ensure that the entrypoint scripts are executable,
# and build the source code. See the private repo for further guidance.
