# Other Infos
> This page contains additional information for development of the projet.

## Waypoint
At one point in time in development, it became necessary to define what a waypoint is in the context the SecurBot project so that the robot and the UI could understand each other. The chosen model is the following : 
```javascript
waypoint = {
   x: coord,
   y: coord,
   yaw: angle,
   timestamp: UTC_time
}
```
The coord are in pixels, the angle in radian and the UTC_time is given date.getDate() so in milliseconds.
## Patrol
A patrol also needed to be define. The chosen model is the following : 
```javascript
patrol = {
   info: infoObject,
   waypointList: waypointList
}
```
The info Object content is still somewhat undetermined (and not used at all currently) and the waypointList is an array of waypoints. The goal with the info property is to be able to send additional information about the waypointList. The current vision for the info Object is summarise in the table below :  

| Info properties | Type | Description |
|:---------------:|:----:| ----------- |
| useInfo | Bool | Indicates if the robot should do something special with the waypointList or just executing it |
| repetition | Bool | If the waypoint should be repeated for as long as possible when starting it |
| schedule | Time | The time at which the robot should start the patrol, also overwrite current patrol on robot if not empty |
| directive | array of Object | Array that contains additional informations/directives for each waypoint (the full contains is still undetermined |

> Note that since we haven't totally defined the patrol, properties and what they do might changed.

