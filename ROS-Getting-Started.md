# Getting Started
## ROS



## Before using the packages
### Configuration
Currently, for the launch files to start the right ressources for the current robot/setup, you need to specify with [environment variables](https://www.digitalocean.com/community/tutorials/how-to-read-and-set-environmental-and-shell-variables-on-a-linux-vps) what is being use. The following variables must be set:
* `SECURBOT_BASE`: kobuki or pioneer;
* `SECURBOT_CAMERA`: kinect or realsense;
* `SECURBOT_LIDAR`: urg or rplidar.