Welcome to cellphone robot project! This Wiki is part of [Project Cellphone robot](https://github.com/AGKhalil/Cellphone_Robot/wiki) and is mainly focused on a ROS package including some extended functionalities, hardware control, as well as message-passing between the android application and the ROS system resided on any linux system. In our project, we decide to use [Raspberry Pi 3 Model B](https://www.raspberrypi.org/products/raspberry-pi-3-model-b/), a single-board computer with considerate computation power. 
# Structure of Package
![img](https://github.com/wang3303/ros_cellphonerobot/blob/master/ROS.png)
# Interaction with Android
![img](https://github.com/wang3303/ros_cellphonerobot/blob/master/android.png)
# Quick tutorial
Check [Here](https://github.com/wang3303/ros_cellphonerobot/blob/master/README.md).

## External Resources
### Hardware
* [Raspberry Pi 3 Model B](https://www.raspberrypi.org/products/raspberry-pi-3-model-b/)- We implement this microchip to run ROS as well as get and send signals.
### Software
* [Robot Operating System (ROS)](http://www.ros.org/)- ROS is used as the base for organizing message passing.
* [Tensorflow](https://www.tensorflow.org/)- This package is for running ImageNet (image identification) on Raspberry Pi.
## Documentation
Here is the documentation for concrete functions for each node and detailed explanations of the organization of the system. 
- [Message Type](https://github.com/wang3303/ros_cellphonerobot/wiki/Message)
- [Robot Resume](https://github.com/wang3303/ros_cellphonerobot/wiki/Resume)
- Components of system
    - [Hardware](https://github.com/wang3303/ros_cellphonerobot/wiki/Hardware)
    - [Command Execution](https://github.com/wang3303/ros_cellphonerobot/wiki/Execution)
    - [Sensors and feedback](https://github.com/wang3303/ros_cellphonerobot/wiki/Sensors)
    - [Image Classification](https://github.com/wang3303/ros_cellphonerobot/wiki/Image)
    - [Debug and test](https://github.com/wang3303/ros_cellphonerobot/wiki/Debug)
    
## Open Source Code Implemented In This Project
* [ImageNet](https://www.tensorflow.org/tutorials/image_recognition)- The code is reorganized to be compatible with our project.
* [gpiozero](https://gpiozero.readthedocs.io/en/stable/)- This package is for controlling the GPIO pins on the Raspberry Pi.