## The robots
To development SecurBot, the team has access to 2 robots with a few different sensors. 

### TurtleBot
The first robot is the [turtlebot 2](https://www.turtlebot.com/turtlebot2/). Powered by a [NVIDIA Jetson Nano](https://developer.nvidia.com/embedded/jetson-nano-developer-kit), it is equipped with an [Intel D435i](https://www.intelrealsense.com/depth-camera-d435i/) and a [Slamtech RPLIDAR A2](https://www.slamtec.com/en/Lidar/A2) which feature an 18m range. The Jetson is flashed with Jetpack 4.3 and runs ROS Melodic.

### Pioneer
The second one is a Pioneer 2 which has been heavily modified and is equipped with a [Intel D435](https://store.intelrealsense.com/buy-intel-realsense-depth-camera-d435.html), a lidar ([RP Lidar A3 25m](https://www.robotshop.com/ca/en/slamtec-rplidar-a3-360-laser-scanner-25-m.html)) and a [Jetson TX2](https://developer.nvidia.com/embedded/develop/hardware) on this dev board with drivers and OS installed with [Jetpack](https://developer.nvidia.com/embedded/jetpack). As already said, the pioneer has been heavily modify, we essentially only kept the structure and the motors (with their wheels) and everything else has been replaced with the Jetson and the [roboclaw](https://www.pololu.com/product/3286) controller.

## Server
We have access to a server that was lend to us by the university on which we added our easyrtc server in a docker.

## Operating System
All development is done on Ubuntu LTS 16.04 since the turtlebot ROS packages haven't been ported to a ROS version higher than kinetic. 

## Physical environment
Everything is being develop and tested at the [3it](https://www.usherbrooke.ca/3it/english/) building in a lab we were given access to.




