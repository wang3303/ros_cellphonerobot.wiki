# Resume

### Objective
The presence of the resume is for spcifying the functionalities and configurations of the robot in a `.yaml` file. It makes the process of assembling robots more convenient.

---
### Structure
#### Command Dictionary
```buildoutcfg
# {event name(published): function(name),...}
actiondic: {w: forward, s: stop, a: left, d: right, freestyle: freestyle, f: freestyle}
# defaut execution time for each action, but the action could be preempted before exe_time ends
exe_time: 2000
```
`actiondic` is an action dictionary matching the command published to topic `action` to function names, which will later be mapped to defined member functions in `Exexution` Class. 

You can also specify relevant action parameters such as execution maximum time to be read in node `execution.py`.

#### Actuators Configuration
```buildoutcfg
# motors [IN1, IN2, EN]
motor: {motor_l: [3,4,2], motor_r: [17,27,22],dutycycle: 100}
```
In this section, you should define the configurations for actuators. 

In our robot, we only have two DC motors. Thus we define the pins to be connected between H-bridge and GPIO pins on Rasperry Pi.
#### Sensors Configuration
```buildoutcfg
alert_distance: 20
# Ultrasonic[max_distance(cm),min_distance(cm) pin:[echo=17, trigger=18]]
ultrasonic: {max_distance: 400, min_distance: 2, pin: [23,24]}
```
In this section, the configuration for sensors is specified. 

You could also define sensor parameters such as `alert_distance`.

---
### Summary
The Resume helps quickly modify configuration and parameters for the robot without going to the scripts. The structure is easily extendable and is able to integrate more functions in the future.