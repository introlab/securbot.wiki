## ROS Setup
The current ROS version used for development is [kinetic](http://wiki.ros.org/kinetic) on Ubuntu 16.04. You need to [install](http://wiki.ros.org/kinetic/Installation) ROS on the robot (that uses Ubuntu 16.04 or equivalent) and set the workspace prior to do anything.

You also need to install the ROS version of [RTAB-Map](http://wiki.ros.org/rtabmap_ros) since it's a dependency of our packages. You can find the install instruction [here](https://github.com/introlab/rtabmap_ros).

## Clone the packages
To use the packages, you need to [clone](https://git-scm.com/docs/git-clone) the git repository onto the robot. All the packages can be found under the Robot_Softwares folder.

## Before using the packages
### Configuration
Currently, for the launch files to start the right ressources for the current robot/setup, you need to specify with [environment variables](https://www.digitalocean.com/community/tutorials/how-to-read-and-set-environmental-and-shell-variables-on-a-linux-vps) what is being use. The following variables must be set:
* `SECURBOT_BASE`: kobuki or pioneer;
* `SECURBOT_CAMERA`: kinect or realsense;
* `SECURBOT_LIDAR`: urg or rplidar.

## Tips
For tips on how to use the packages or setting the environment, see the [ROS Tips](https://github.com/introlab/securbot/wiki/ROS-Tips) page.

## Tutorials
There is currently 4 tutorials available. There can be found in the sidebar under the _ROS Packages_ handle.