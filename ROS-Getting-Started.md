## ROS Setup
The current ROS version used for development is [kinetic](http://wiki.ros.org/kinetic) on Ubuntu 16.04. You need to [install](http://wiki.ros.org/kinetic/Installation) ROS on the robot (that uses Ubuntu 16.04 or equivalent) and set the workspace prior to do anything.

You also need to install the ROS version of [RTAB-Map](http://wiki.ros.org/rtabmap_ros) since it's a dependency of our packages. You can find the installation instructions [here](https://github.com/introlab/rtabmap_ros). It is recommended to build RTAB-Map from sources in order to use the latest version.

## Clone the packages
To use the packages, you need to [clone](https://git-scm.com/docs/git-clone) the git repository onto the robot. All the packages can be found under the Robot_Software folder.

## Before using the packages
### Configuration
Currently, for the launch files to start the right resources for the robot/setup that you have, you need to specify with [environment variables](https://www.digitalocean.com/community/tutorials/how-to-read-and-set-environmental-and-shell-variables-on-a-linux-vps) what is being use. You **must** set the following variables :
* `SECURBOT_BASE`: kobuki or pioneer;
* `SECURBOT_CAMERA`: kinect or realsense;
* `SECURBOT_LIDAR`: urg or rplidar.

> Take notes that the listed options for each variable are for the supported hardware that were configured by the team. Other hardware could be use, but you would need to add their packages yourself and create their config files at the appropriate place. **Other hardware won't be supported by the team at the current time.**

## Tips
For tips on how to use the packages or setting the environment, see the [ROS Tips](https://github.com/introlab/securbot/wiki/ROS-Tips) page.

## Tutorials
There is currently 4 tutorials available for the packages. There can be found in the sidebar under the _ROS Packages_ handle.