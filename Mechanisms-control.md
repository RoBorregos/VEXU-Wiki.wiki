Because the V5 brain had not enough ports for feedback sensors, an Arduino Uno microcontroller was used to connect limit switches and get information about the state of each mechanism. 

[Schematic](https://oshwlab.com/joseacisnerosm1/vex_ulimitswitches):

![schematic](https://user-images.githubusercontent.com/54320122/158787248-f88dec1d-d48f-4171-92e7-7207322999a6.png)

* [Arduino Uno code to publish information of the limit switches using ROS](https://github.com/RoBorregos/VEXU/tree/main/microcontrollers/sensors):
* [V5 files](https://github.com/RoBorregos/VEXU/tree/main/microcontrollers/vexu-v5-pros):
* Mechanisms control using V5: [Elevator](https://github.com/RoBorregos/VEXU/blob/main/microcontrollers/vexu-v5-pros/src/Elevator.cpp), [Gripper](https://github.com/RoBorregos/VEXU/blob/main/microcontrollers/vexu-v5-pros/src/Gripper.cpp), and [Lifter](https://github.com/RoBorregos/VEXU/blob/main/microcontrollers/vexu-v5-pros/src/Lifter.cpp)