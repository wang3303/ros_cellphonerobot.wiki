Welcome to cellphone robot project! This Wiki is part of [Project Cellphone robot](https://github.com/AGKhalil/Cellphone_Robot/wiki) and is mainly focused on the some extended functionalities, hardware control, as well as  message-passing between the android application and the ROS system resided on any linux system. In our project we decide to use [Raspberry Pi 3 Model B](https://www.raspberrypi.org/products/raspberry-pi-3-model-b/), a single-board computer with considerate computation power. 

# User Documentation
## External Resources
### Hardware
* [Raspberry Pi 3 Model B](https://www.raspberrypi.org/products/raspberry-pi-3-model-b/)- We implement this microchip to run ROS as well as get and send signals.
### Software
* [Robot Operating System (ROS)](http://www.ros.org/)- ROS is used as the base for organizing message passing.
* [Tensorflow](https://www.tensorflow.org/)- This package is for running ImageNet (image identification) on Raspberry Pi.
## Documentation
* [ROS_cellphonerobot]()- This is the documentation for concrete functions for each node and detailed explanations of the organization of the system. 
## Open Source Code Implemented In This Project
* [ImageNet](https://www.tensorflow.org/tutorials/image_recognition)- The code is reorganized to be compatible with our project.
* [gpiozero](https://gpiozero.readthedocs.io/en/stable/)- This package is for controlling the GPIO pins on the Raspberry Pi.