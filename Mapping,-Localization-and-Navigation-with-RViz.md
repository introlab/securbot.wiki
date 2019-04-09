This tutorial will allow you to map and area and navigate to goals commanded through RViz.

# Configuration
Export the required environnement variables. The following must be defined:
* `SECURBOT_BASE`:kobuki or pioneer;
* `SECURBOT_CAMERA`: kinect or realsense;
* `SECURBOT_LIDAR`: urg or rplidar.

# Mapping
In mapping mode, the map will be built incrementally while the robot moves around. You can use navigation (with goals) or teleoperation (with teleop_twist_keyboard) to drive the robot.

On the robot:  
Launch the mapping stack with ```$ roslaunch securbot_pkg mapping.launch```.  
(If desired) Launch the navigation stack with ```$ roslaunch securbot_pkg navigation.launch```.

On the desktop:  
Navigate to securbot_pkg with ```$ roscd securbot_pkg```.  
Start RViz with ```$ rosrun rviz rviz -d launch/mapping.rviz```.
Start teleoperation with ```$ rosrun teleop_twist_keyboard teleop_twist_keyboard.py```.

# Navigation
In navigation mode, the map will not be modified. It must be generated prior in mapping mode.

On the robot:
Launch the localization stack with ```$ roslaunch securbot_pkg localization.launch```.
Launch the navigation stack with ```$ roslaunch securbot_pkg navigation.launch```.

On the desktop:
Navigate to securbot_pkg with ```$ roscd securbot_pkg```.  
Start RViz with ```$ rosrun rviz rviz -d launch/navigation.rviz```.

Be sure to place the robot in a previously visited position for the localization node to place the robot on the map.