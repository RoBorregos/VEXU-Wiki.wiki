For the Autonomous section, we had to integrate almost all of the modules to teach de robot how to make decisions according to the images processed, the Lidar sensor, the odometry, inverse kinematics, etc. 

[Main engine](https://github.com/RoBorregos/VEXU/tree/main/vexu_ws/src/main_engine)

One of the main tasks was to merge Navigation and computer vision, making it possible to detect the position of objects more precisely. It is important to mention that all the image processing tasks were executed on the Jetson Nano because of its superior performance compared to the V5 Brain and the Arduino Uno microcontroller. 

It was also very important to apply the strategy and logic of the game in this section.

[Launchfile](https://github.com/RoBorregos/VEXU/blob/main/vexu_ws/src/main_engine/launch/vexrobot.launch)