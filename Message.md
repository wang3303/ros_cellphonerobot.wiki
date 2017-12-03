# Message Types

### Introduction
Message is a crucial component of ROS. All the interaction between nodes are made more convenient via proper
definition of message types. Below are the message types used in the package.
### Classification
#### Communication
There are several communication topics: 
* `flag`: (1 is free and 0 is busy) whether the robot is busy(will not accept execution command if in the process of of previous execution)
* `abort_mission`: whether to abort current command (will abort if receive any String message)
...
You could define your own topics at your convenience to coordination message passing between nodes and machines.

#### Actuator
In this project, we wrap the actuator control in the execution server. The alternative
is setting up nodes wrapping the actuator listening to a topic for actuator control. Other nodes shall
directly publish expected control signal (e.g. PWM) to that topic. 

Each actuator shall have its own message type: it could be either high level commands or real numbers such as PWM.
 
#### Sensor
All Sensor nodes run in parallel and publish readings from the hardware to corresponding topic.
`sensor_msgs/Range` is for ultrasonic sensors and you could find a fit for almost any sensor in the 
library.

Then node `sensor_hub` will collect readings from all the topics and publish a sensor reading report
to topic `sensor_reading` where any other node could listen to.

The Message type for `sensor_reading` shall be like below.
```buildoutcfg
sensor_msgs/Range distance1
sensor_msgs/Range distance2
sensor_msgs/Range distance3
...
```
