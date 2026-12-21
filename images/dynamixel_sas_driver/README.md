# dynamixel_sas_driver

Frozen base image for the [sas_robot_driver_dynamixel repository](https://github.com/Adorno-Lab/sas_robot_driver_dynamixel).

| Image | Purpose | Installed Source Dependencies | Other Installed Dependencies |
| :---: | :-----: | :-----------------: | :----------------: |
| sas_robot_driver_dynamixel | Standard image for the drivers, frozen to avoid problems caused by shifting dependencies. | The [DynamixelSDK](https://github.com/ROBOTIS-GIT/DynamixelSDK/tree/2ded684dff05a40ac78d6a16105c6ddc1b3b9930), pinned to the commit against which the driver has been tested. | Contents of the murilomarinho/sas:jazzy base image, plus the Python 3 YAML package. |