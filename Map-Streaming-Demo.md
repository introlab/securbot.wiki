

### Usage
Run these commands on the turtlebot platform

```
#Boot sensors of the turtlebot (Suppose to hear a booting sound) 
$ roslaunch turtlebot_bringup minimal.launch

#Boot rtabmap node and start the mapping
$ roslaunch rtabmap_ros demo_turtlebot_mapping.launch

#Boot map image node (rtabmap's map made as a video)
$ roslaunch securbot_pkg virtualMap.launch

#Boot real-time communication node with electron framework
$ roslaunch electron_webrtc electron_webrtc.launch

#Boot waypointDecoder node for passing waypoints json messages from Web Client to rtabmap
$ roslaunch securbot_pkg waypointDecoder.launch
```


On the server side:

In `securbot/server/demo_server/`

```
$ npm i
$ npm start
```