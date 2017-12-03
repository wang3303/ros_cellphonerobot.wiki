# Message Types

### Introduction

### Classification
#### Communication

#### Actuator
In this project, we wrap the actuator control in the execution server. The alternative
is setting up nodes wrapping the actuator listening to a topic for actuator control. Other nodes shall
directly publish the expected control signal (e.g. PWM) to that topic.  
#### Sensor
