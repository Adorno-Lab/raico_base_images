# Base image for clerice_g1 / sas_unitree_g1_jazzy.
# The SAS driver of the Unitree G1 on ROS 2 Jazzy, with the Unitree SDK 2 and unitree_drivers, the head camera bridge
# (unitree_videohub_bridge), sas_tools, haptic_tools, and the libraries DQ Robotics, solver-qpoases,
# robot_constraint_editor/manager, and unitree_kinematics. Built for amd64 (the desktop computer) and arm64 (the
# onboard computer).
#
# Per RAICo's Docker standards, SAS-dependent containers must derive from murilomarinho/sas:jazzy.
# https://github.com/Adorno-Lab/development-guidelines/tree/main/3-docker-standards

FROM murilomarinho/sas:jazzy
SHELL ["/bin/bash", "-c"]
ENV BASH_ENV="/etc/bash_env"

LABEL org.opencontainers.image.source="https://github.com/Adorno-Lab/raico_base_images"
LABEL org.opencontainers.image.description="Base image for clerice_g1 / sas_unitree_g1_jazzy"
LABEL org.opencontainers.image.licenses="LGPL-2.1-only"

########################################################################################################
# Install build/runtime dependencies
RUN apt-get update && \
    apt-get install -y \
        git \
        libyaml-cpp-dev \
        libspdlog-dev \
        libboost-all-dev \
        libglfw3-dev \
        vim && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

########################################################################################################
# Update the SAS packages of the base image. Only those already installed: the wildcard also matches packages,
# such as ros-jazzy-sas-robot-driver-gazebo, whose dependencies are not available here. The debug symbols are
# removed first, as they pin the old versions (the repository does not always have them for the new ones).
RUN apt-get update && \
    apt-get purge -y 'ros-jazzy-sas-*-dbgsym' && \
    apt-get install -y --only-upgrade 'ros-jazzy-sas-*' && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

########################################################################################################
# Create /app if not present
WORKDIR /app

########################################################################################################
# Create the ROS2 workspace src folder
RUN mkdir -p /app/software/ROS2/ros2_ws/src

########################################################################################################
# Create the git folder to clone github repositories if not present
RUN mkdir -p ~/git

########################################################################################################
# Install the Unitree SDK2
RUN cd ~/git/ && \
    git clone https://github.com/unitreerobotics/unitree_sdk2.git --recursive && \
    cd ~/git/unitree_sdk2/ && \
    mkdir -p build && \
    cd build && \
    cmake .. -DCMAKE_INSTALL_PREFIX=/opt/unitree_robotics && \
    make -j$(nproc) && \
    make install

# unitree_sdk2 vendors CycloneDDS (libddscxx.so.0 etc.) into
# /opt/unitree_robotics/lib -- a non-default prefix the dynamic linker
# doesn't search by default, so any executable linking against it fails at
# runtime with "cannot open shared object file" even though it links fine
# at build time (CMAKE_PREFIX_PATH/RPATH cover build/link, not the running
# container's ld.so search path). Register it system-wide via ldconfig
# instead of relying on LD_LIBRARY_PATH in a sourced shell env.
RUN echo "/opt/unitree_robotics/lib" > /etc/ld.so.conf.d/unitree_robotics.conf && ldconfig

########################################################################################################
# The ROS-free core of SAS (marinholab_sas_core, from https://github.com/MarinhoLab/sas_cpp), needed by
# unitree_drivers. The base image already has it from apt, as the SAS packages depend on it. Installed from apt (not from
# source) so that there is a single copy, the one the SAS packages are built against, and upgraded here, since the
# update of the SAS packages above only matches ros-jazzy-sas-*.
RUN apt-get update && \
    apt-get install -y \
        libmarinholab-sas-core && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

########################################################################################################
# Clone unitree_drivers into ~/git, then configure, build, and install it
RUN cd ~/git/ && \
    git clone https://github.com/Adorno-Lab/unitree_drivers.git && \
    cd ~/git/unitree_drivers/ && \
    cmake -S . -B build \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_INSTALL_PREFIX=/usr/local \
        -DCMAKE_PREFIX_PATH=/opt/unitree_robotics && \
    cmake --build build -j$(nproc) && \
    cmake --install build

########################################################################################################
# Update DQ Robotics and install its CoppeliaSim ZMQ interface (dqrobotics PPA, configured in the base image)
RUN apt-get update && \
    apt-get install -y \
        libdqrobotics \
        libdqrobotics-interface-coppeliasim-zmq && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

########################################################################################################
# Clone solver-qpoases (marinholab::solvers::qpoases, the QP solver of the controllers) into ~/git, with its
# submodules (qpOASES is bundled into the library), then configure, build, and install it. Built from source as a
# workaround for the libmarinholab-solver-qpoases package in the arm64 build.
RUN cd ~/git/ && \
    git clone --recursive https://github.com/MarinhoLab/solver-qpoases.git && \
    cd ~/git/solver-qpoases/ && \
    cmake -S . -B build \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_INSTALL_PREFIX=/usr/local && \
    cmake --build build -j$(nproc) && \
    cmake --install build && \
    ldconfig

########################################################################################################
# Clone robot_constraint_editor, robot_constraint_manager (it links robot_constraint_editor), and
# unitree_kinematics into ~/git, then configure, build, and install them
RUN cd ~/git/ && \
    git clone https://github.com/Adorno-Lab/robot_constraint_editor.git && \
    cd ~/git/robot_constraint_editor/ && \
    cmake -S . -B build \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_INSTALL_PREFIX=/usr/local && \
    cmake --build build -j$(nproc) && \
    cmake --install build

RUN cd ~/git/ && \
    git clone https://github.com/Adorno-Lab/robot_constraint_manager.git && \
    cd ~/git/robot_constraint_manager/ && \
    cmake -S . -B build \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_INSTALL_PREFIX=/usr/local && \
    cmake --build build -j$(nproc) && \
    cmake --install build

RUN cd ~/git/ && \
    git clone https://github.com/Adorno-Lab/unitree_kinematics.git && \
    cd ~/git/unitree_kinematics/ && \
    cmake -S . -B build \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_INSTALL_PREFIX=/usr/local && \
    cmake --build build -j$(nproc) && \
    cmake --install build && \
    ldconfig


########################################################################################################
# The receiver of the haptic device (Touch X), used by haptic_tools (cloned below), the decoder of the compressed
# images of the camera of the robot, and Qt6 for the GUIs. sas_operator_side_receiver is in the noncommercial
# (CC BY-NC) repository of SmartArmStack, which the base image does not have (amd64 and arm64).
RUN curl -fsSL https://marinholab.github.io/sas_debian_builder_noncommercial/KEY.gpg | \
        gpg --dearmor -o /etc/apt/trusted.gpg.d/smartarmstack_cc_by_nc.gpg && \
    curl -fsSL https://marinholab.github.io/sas_debian_builder_noncommercial/smartarmstack_cc_by_nc.list \
        -o /etc/apt/sources.list.d/smartarmstack_cc_by_nc.list
RUN apt-get update && \
    apt-get install -y \
        ros-jazzy-sas-operator-side-receiver \
        ros-jazzy-ffmpeg-image-transport \
        qt6-base-dev && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

########################################################################################################
# Camera tools: the V4L2 and USB camera drivers, the V4L2 library and tools (v4l2-ctl --list-devices lists the video
# devices), cv_bridge and OpenCV (unitree_videohub_bridge decodes the frames with OpenCV), and rqt_image_view to see the
# images. All are available for arm64 (the onboard computer). The head camera is published by unitree_videohub_bridge
# (below): Unitree's videohub_pc4 owns its video device (/dev/video4), so the V4L2 drivers cannot open it; they remain
# for other cameras (e.g. a USB webcam) and for diagnostics.
RUN apt-get update && \
    apt-get install -y \
        ros-jazzy-v4l2-camera \
        ros-jazzy-usb-cam \
        libv4l-dev \
        v4l-utils \
        ros-jazzy-cv-bridge \
        libopencv-dev \
        ros-jazzy-rqt-image-view && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

########################################################################################################
# The "compressed" image_transport plugin (JPEG), next to "ffmpeg" (H.264, installed above): the transports of
# unitree_videohub_bridge (cloned below), which reads the head camera through Unitree's videohub service and publishes
# it downscaled. unitree_videohub_bridge runs on the onboard computer, in a container on the host network (no access to
# the video devices is needed):
#   docker run -it --rm --net=host --ipc=host <image> \
#       bash -c "ros2 launch unitree_videohub_bridge unitree_videohub_bridge_launch.py robot:=g1"
RUN apt-get update && \
    apt-get install -y \
        ros-jazzy-compressed-image-transport && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

########################################################################################################
# Install SciPy for the NumPy of the base image (sas_datalogger saves the logs with scipy.io). The base image has
# NumPy 2 from pip, and the SciPy of apt, built for NumPy 1, fails to import ("numpy.core.multiarray failed to
# import").
RUN NUMPY_VERSION=$(python3 -c "import numpy; print(numpy.__version__)") && \
    pip3 install --no-cache-dir --break-system-packages --ignore-installed scipy "numpy==${NUMPY_VERSION}" && \
    python3 -c "import numpy, scipy.io; print('numpy', numpy.__version__, 'scipy', scipy.__version__)"

########################################################################################################
# Clone sas_tools and the driver of the G1 into the ROS2 workspace src folder
RUN cd /app/software/ROS2/ros2_ws/src && \
    git clone https://github.com/Adorno-Lab/sas_tools.git && \
    git clone --branch main https://github.com/Adorno-Lab/sas_robot_driver_unitree_g1.git

# Clone haptic_tools (the haptic navigation, and HapticPoseMapping) and unitree_videohub_bridge (the head camera of the
# robot, read through Unitree's videohub service with unitree_drivers, published downscaled through image_transport:
# H.264 with ffmpeg_image_transport, JPEG, raw) into the ROS2 workspace src folder
RUN cd /app/software/ROS2/ros2_ws/src && \
    git clone https://github.com/Adorno-Lab/haptic_tools.git && \
    git clone https://github.com/Adorno-Lab/unitree_videohub_bridge.git

# Add some useful shortcuts
RUN echo "source /opt/ros/jazzy/setup.bash" >> /etc/bash_env
RUN echo "# Source the ROS2 overlay, as instructed in https://github.com/SmartArmStack/smart_arm_stack_ROS2" >> /etc/bash_env
RUN echo "export CMAKE_PREFIX_PATH=/opt/unitree_robotics:\$CMAKE_PREFIX_PATH" >> /etc/bash_env
RUN echo "alias cdros2='cd /app/software/ROS2/ros2_ws/' " >> /etc/bash_env
RUN echo "alias buildros2='cdros2 && colcon build && source install/setup.bash' " >> /etc/bash_env

# Build the ROS2 packages
RUN bash -c "source /etc/bash_env; cd /app/software/ROS2/ros2_ws/; colcon build"

RUN echo "source /app/software/ROS2/ros2_ws/install/setup.bash" >> /etc/bash_env

RUN ldconfig

RUN echo "source /etc/bash_env" >> ~/.bashrc
