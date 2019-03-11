# Teleoperation demo
This demo aims to get a first working prototype of the web interface and robot control.

***
_THIS PAGE IS INCOMPLETE. CONTRIBUTIONS ARE WELCOME._
***

## Requirements
* Turtlebot platform
  - RasperryPi onboard computer running (ubuntu 16.04 xenial)
  - Kinect RBGD camera
* Nodejs server running on commit `0e4b0135e2f86ffa7f5f63114510187d90720335`

## Intalation
### Robot installation
* Install Ubuntu 16.04 on the raspeberry-pi
* Install the following packages:
```
$ sudo apt update && sudo apt install -y ros-kinetic-turtlebot-bringup ros-kinetic-desktop-full \
    libv4l-dev v4l2loopback-utils v4l2loopback-dkms
```
* Create catkin workspace
```
$ mkdir -p worksace workspace/devel worspace/src
copy the contents of `Robot_Software` into the `workspace/src` directory
$ catkin_make
$ source workspace/devel/setupd.sh
```

### Server installation
* Install the required node packages
```
npm install
```

## Usage
### Robot execution
* commands to run on robot
```
$ roslaunch turtlebot_bringup minimal.launch
$ ./workspace/src/securbot_pkg/scripts/createVirtualCamera.sh
$ roslaunch workspace/src/securbot_pkg/launch/virtualKinect.launch
$ roslaunch workspace/src/securbot_pkg/launch/3dsensor.launch
$ ./workspace/src/Electron_WebRTC/scripts/start_node.sh
$ ./workspace/src/securbot_pkg/scripts/electronTeleop.py
```
### Server exection
* Run the server startup command
```
npm start
```
### Web interface
* Use firefox browser to allow camera usage