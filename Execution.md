# Execution

## Execution Client
This is the execution node sending commands published on Topic "/action" to execution server.
It is also listening to Topic "sensor_reading" where up-to-date sensor reading is published.
The sensor reading is processed and will affect the action being executed.

##### `actioncb(msg)`
This is callback function for subscriber to topic `action`.
It will send the commands published on `action` to execution server.

##### `abort_mission(msg)`
This is callback function for subscriber to topic `abort_mission`.
It will abort the current command in execution client once receive a String message.

##### `abort(msg)`
This is callback function for subscriber to topic `sensor_reading`.
It will abort the current command when the distance is below the `alert_distance`.

##### `feedback_cb(feedback)`
This is callback function for returning intermediate result of executed action.

## Execution Server
This is the execution server waiting for the execution.py
sending execution requests. It will handle all kinds of situation
including wrong commands, client abortion, executing correct commands.
The list of executable commands is read from parameter server and then
matched to defined member functions.

### `class Execution(object)`
- Parameters
    - `_feedback`: feedback to action client
    - `_result`: final result to action client
    - `t0 `: initial time
    - `motor_l`: left DC motor
    - `motor_r `: right DC motor
- Functions
##### `__init__(self, name, dutycycle)`
This function gets default duty cycle for DC motors and receive node name. It sets up the mapping from
commands to functions to call. It also start the action server.

##### `freestyle(self,)`
The action corresponds to freestyle defined in `rosparam/profile.yaml`. The robot will wander around 
when executing this function.

##### `forward(self,)`, `stop(self,)`, `right(self,)`, `left(self,)`
These functions corresponds to actionlib defined in `rosparam/profile.yaml`. They controls the actuators
of the robot.

##### `cb(self, goal)`
This is the callback function for action server. It is in charge of accomplishing the goal and deals 
with any preemption or invalid command.