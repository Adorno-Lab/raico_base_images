# corin_hexapod

Frozen base images for work with the [Corin Hexapod](https://github.com/Adorno-Lab/corin-hexapod) robot.

| Image | Purpose | Installed Source Dependencies | Other Installed Dependencies |
| :---: | :-----: | :-----------------: | :----------------: |
| 2020_demo | Image for the preservation of the old Corin demonstration, developed by Corin's original designers before the robot became associated with the Adorno Lab. | Deprecated [Corin drivers](https://github.com/EEEManchester/corin/tree/bc9c2e31486168628fc3bcac9cfb68b453e3ea57), the [DynamixelSDK](https://github.com/ROBOTIS-GIT/DynamixelSDK/tree/c7e1eb71c911b87f7bdeda3c2c9e92276c2b4627), and a UoM-fork of the [robotis-framework](https://github.com/EEEManchester/robotis-framework/tree/6ce52ced9b394c9e6127da31365a1d0ea2974271), all pinned to the required commits. | Git, ROS1 Melodic and required packages (robot-state-publisher, control-msgs, gazebo-msgs, xacro, angles, gazebo-plugins, gazebo-ros-control), Python packages (Scipy, Numpy, Matplotlib, Networkx). |
