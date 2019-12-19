# HBBA
[HBBA](https://github.com/francoisferland/HBBA) is a tool used in the project to control the behavior of the robot. This wiki page explains how to install it and how to use it. 

## Installing HBBA
The installation process of HBBA is describe on the [HBBA git page](https://github.com/francoisferland/HBBA). 

However, if you are using a ARM64 processor, two libraries used by HBBA will cause problems because they are not supported on this architecture type. The first is v8, a JavaScript engine, and the second one is Google OR-Tools.

### V8
The standard installation procedure for v8 uses a debian package with version 3.14. This package is not available for ARM64 and we have not been able to compile it. However, we were able to compile version 3.28. **To use HBBA with v8 3.28, you must checkout the branch v8_328 out of the [HBBA repo](https://github.com/francoisferland/HBBA)**.

To compile v8 3.28 first clone the git  
```
$ git clone https://github.com/v8/v8.git
```

Then, in the repo, checkout the right version  
```
$ git checkout tags/3.28.9
```

Modify the following links in v8's Makefile, under builddeps:  
Change http://gyp.googlecode.com/svn/trunk by https://github.com/svn2github/gyp/trunk  
and https://src.chromium.org/chrome/trunk/deps/third_party/icu46 by https://github.com/svn2github/icu46.git/trunk

Build the dependencies with  
```
$ make builddeps
```

And finally compile with  
```
$ sudo make arm64.release werror=no snapshot=off library=shared i18nsupport=off arm_version=8 
```

To install the library,
```
$ sudo cp include/*.h /usr/include  
$ sudo cp out.gn/library/*.so /usr/lib
```
### Google OR-Tools
Google OR-Tools are not officially supported on ARM64, but it is possible to compile them. To do so, first clone the following repository  
```
$ git clone -b master https://github.com/google/or-tools
```

Checkout version 7.1
```
$ git fetch --all --tags --prune
$ git checkout tags/v7.2 -b v7.2
```
Make the dependencies with  
```
$ make third_party
```
This command might not work. In our case, we had to replace the file config.guess in every dependency by the one in our system at /usr/share/automake.1.11.1/config.guess. This was done in two places for each dependency, for a total of ten times.

Afterwards, another error will be given, stating that immintrin.h cannot be found. It is not necessary, so it can be commented directly in ClpPackedMatrix.cpp and ClpSimplexDual.cpp.

Then, make and install Google OR-Tools with 
```
make cc
install cc
```

## Usage of HBBA in the SecurBot project
The HBBA implementation for the SecurBot project is defined in the folder ros_pkg/securbot_hbba_cfg/hbba_cfg/. There are 5 .yaml files in the folder. The documentation on how to use these files can be found [here](https://github.com/francoisferland/HBBA/tree/18_04-Melodic/doc).

### securbot_navigation.yaml
The first one, securbot_navigation.yaml, defines which standard launch files to start. It also defines the available ressources for the robot, which can be used by different strategies, and links all of the other files. 

### securbot_proc_navigation.yaml
The second file, securbot_proc_navigation.yaml, defines the perception modules of the robot. The first one is called apriltag and his job is to detect apriltags and output their position. The second one is the darknet, which launches the event detection chain of the project with the camera feed as an input.

### securbot_bhvr_navigation.yaml
The third file contains the possible behavior of the robot. These include all of the ROS node that can output velocity commands for the motors. The first behavior is called teleop_manager and is used to send the teleop commands from the user interface to the robot. The second behavior is called planner and is the path planner. It takes in input a goal and the position of the robot and outputs the commands to get to the goal. The third behavior is the docker, which computes how to get to the docking station. Finally, the reverser allows the robot to go backwards. It is used to undock from its charging station. 

### securbot_mot_navigation.yaml
This files specifies the motivation nodes of our HBBA architecture. These four motivation modules are used to add and remove desires from the robot.  
The first module is called goto_motivation and is used to add desires with a GoTo type. The desire also contains in its parameter the position in the map of the objective.  
The second module is named teleop_motivation and subscribe to the electron node that talks with the UI. When an operator activates the teleop mode in the user interface, an enable value is sent from the electron node to the motivation module. This module will then add the teleop desire to the robot active desires set. When the operator disables the teleoperation mode, the desire is removed by the motivation module.  
The third module is named patrol_motivation. This ROS node is used to send the robot on a patrol. To do so, the motivation module receives a waypoint list from the electron node (coming from the server) and creates desire of type patrol for the first waypoint. This desire contains the coordinates of the waypoint and is removed when the waypoint is reached. A desire is then added for the second waypoint and so on.  
The fourth module is called docking_motivation. This module activates the docking procedure. To do so, it first create a GoTo desire to send the robot in front of its docking station. This point needs to be set at this location : $(find dock)/config/$(env SECURBOT_BASE).yaml. Once this desire is completed, the motivation module will add a docking desire. If the robot gets to the charging station, the docking desire is removed and replaced by a loiter desire, which will keep the robot there. However, if the robot does not get to charging station, because another strategy with higher priority is activated, then the docking desire is removed and the GoTo desire to go in front of the charging station is added again. 

For now, the robot detects it has reached the charging station with a mechanical collision detection. Once the custom electronic has been fully integrated into the robots, this could be changed. 

### securbot_strat_navigation.yaml
This file contains the different strategies the robot has to achieve its desires. They each have a utility factor, with the highest being activated with highest priority. Since they all have a cost of one robotic_base (expect the default reverse strategy), only one strategie can be activated at a time. 
The first one is named goto and is used with desires of type GoTo. The strategy activates the planner behavior and publishes the goal on the /planner_goal topic.  
The second one is called dock and is used for Dock desires. It activates the docker behavior and the apriltag perception.  
The third one is called patrol and is used for Patrol desires. This strategy is very similar to the goto strategy, but it has a lower utility, meaning that a robot will prefer to accomplish a goto command coming from the operator rather than continue a patrol. It also activates the darknet perception module, meaning that, for now, the robot only searches for people while doing a patrol.  
The fourth one is called loiter and is used for Loiter desires. No modules are activated, so the robot does nothing. When the strategy is deactivated, a the parameter t from the desire is publish on the topic /reverse_time, which is used by the reverser behavior module to undock the robot by going backwards for t seconds.  
The fifth strategy is called Move_base_teleop and is used for Teleop desires. It only activates the teleop_manager behavior.  
Finally, the reverse strategy is used to activate the reverser behavior. Since the reverse desire is added by default in securbot_navigation.yaml and is not removed by any motivation nodes, reverser is always activated. However, it wont do anything until something is published on /reverse_time.