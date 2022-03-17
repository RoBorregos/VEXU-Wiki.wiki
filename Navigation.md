Setup ROS Navigation Stack with holonomic movements (mechanum wheels) can be found [here](https://github.com/RoBorregos/VEXU/tree/main/vexu_ws/src/navigation/nav_main)

The simulation environment is able to make all of the robot kinematics, calculate odometry, and transform velocity commands into motor movements. [Navigation simulation demo](https://drive.google.com/file/d/1GUZSohxRkeNIU0vy9nGITrKFM3dsM3cO/view?usp=sharing)

[Upload code to V5](https://github.com/RoBorregos/VEXU/blob/main/microcontrollers/vexu-v5-pros/scripts/ports_mbu.sh), then run key_teleop with `rosrun teleop_twist_keyboard teleop_twist_keyboard.py`



[V5 communication with ROS](https://github.com/RoBorregos/VEXU/tree/main/microcontrollers/vexu-v5-pros)

[Launchfile](https://github.com/RoBorregos/VEXU/blob/main/vexu_ws/src/navigation/nav_main/launch/mapping.launch)

## Forward and Inverse Kinematics Testing
Forward Kinematics Testing with "key_teleop" node. This node is used to generate velocity commands according to the pc keyobard. 

The velocity of each motor was calculated by converting encoders' tics and time units into velocity. This was fundamental for the Inverse Kinematics and the odometry of the robot, making possible to move the whole robot as a unit. 

[Kinematics, movements and bridge for encoders](https://github.com/RoBorregos/VEXU/blob/main/microcontrollers/vexu-v5-pros/src)

[V5 velocity commands](https://github.com/RoBorregos/VEXU/tree/main/microcontrollers/vexu-v5-pros)

[Odometry estimation](https://github.com/RoBorregos/VEXU/blob/main/vexu_ws/src/navigation/base_control/src/base_odom.cpp)

[Roslaunch](https://github.com/RoBorregos/VEXU/blob/main/vexu_ws/src/navigation/nav_main/launch/robotlocalization.launch) using `roslaunch nav_main robotlocalization.launch`

## Mapping
A Lidar sensor was used for detecting objects in the field in a 360° radius. Along with the map previously realized, this sensor was used to make a "[Pose estimation](https://github.com/RoBorregos/VEXU/blob/main/vexu_ws/src/navigation/nav_main/launch/amcl.launch)".

[Launchfile](https://github.com/RoBorregos/VEXU/blob/main/vexu_ws/src/navigation/nav_main/launch/mapping.launch) using `<arg name="is_simulation" default="false"/>`

[Integrated system testing](https://github.com/RoBorregos/VEXU/blob/main/vexu_ws/src/navigation/nav_main/launch/robot_navigation.launch)

