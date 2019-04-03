## Waypoint planning demo
In this first iteration of the patrol planner, it is possible to send a single waypoint to the turtlebot through the web interface.

### Reproduction steps
- Checkout commit `1dc90c8d5e1fd6030f26ba5c4ab34c8c05c9901e` on all devices
- Start the remote webRTC server
- On the turtlebot run the following:
``` 
$ roslaunch securbot_pkg demoWaypoint.launch
```
- Start the `Securbot-FrontEnd` in dev using  `npm run serve`
- Open up the webpage in Firefox
- Connect with the robot using the robot selection menu.
- Navigate towards the patrol planner
- Place *a single* waypoint in the map in explored area.
- Click confirm
- To send a new one, delete all waypoints and add a new one