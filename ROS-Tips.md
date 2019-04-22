
# Tips

## Using your own hardware

You can use your own hardware with the SecurBot framework. Each hardware element is either a base or a sensor. You must provide the matching launchfile in the proper folder.

### Base

Bases are located in the launch/includes/bases folder of the securbot_pkg package. The launchfile for the base launch the robot base controller node, which must accept geometry twist messages.

You must also provide the frame launchfile in the launch/includes/frames folder. This file must launch a static_transform_publisher for the base_footprint to camera_link transform and another for the base_footprint to laser transform.

Make sure your filenames match your environnement variable value for SECURBOT_BASE!

### Sensors

Sensors are located in the launch/includes/sensors folder of the securbot_pkg package. The launchfile for a sensor launch the sensor ROS node which must expose the topics used by RTAB-Map.

## Navigation tuning tips

