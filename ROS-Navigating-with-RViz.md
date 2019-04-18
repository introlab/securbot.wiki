# Navigation
In navigation mode, the map will not be modified. It must be generated prior in mapping mode.

On the robot:  
Launch the localization stack
```
$ roslaunch securbot_pkg localization.launch
```
Launch the navigation stack
```
$ roslaunch securbot_pkg navigation.launch
```

On the desktop:  
Navigate to securbot_pkg
```
$ roscd securbot_pkg
```
Start RViz
```
$ rosrun rviz rviz -d launch/navigation.rviz
```

Be sure to place the robot in a previously visited position for the localization node to place the robot on the map.