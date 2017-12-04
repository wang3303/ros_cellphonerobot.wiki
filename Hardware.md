# Hardware
This script is used to provide hardware interface. At this stage, this script provides classes for DC 
motor, Ultrasonic sensors, and Servo.

### `class DCmotor`
This class provides control for DC motors connected to H-bridge. 
- Parameters:
    - `IN1`(int): It represents the GPIO pin number connected to IN1 on H-bridge.
        * Notice: GPIO pin number is different from pin number (GPIO 2's pin number is 3).
    - `IN2`(int): It represents the GPIO pin number connected to IN2 on H-bridge.
    - `EN`(int): It represents the GPIO pin number connected to EN on H-bridge.
- Functions        
    ##### `change_duty_cycle(self,duty=0)`
    This function changes the duty cycle of the DC motor. 
    - Parameters:
        - `duty`(int): Duty cycle value.        
    ##### `close_channel(self)`
    This function sets the output of all used channels to false and sets PWM to be 0.
    
    ##### `forward(self,dutycycle)`
    This function sets the DC motor to move forward at a certain duty cycle.
    - Parameters:
            - `dutycycle`(int): Duty cycle value.
    ##### `reverse(self,dutycycle,)`
    This function sets the DC motor to move backward at a certain duty cycle.
        - Parameters:
                - `dutycycle`(int): Duty cycle value.                
    ##### `cleanup(self)`
    This function cleans up and releases the channels.   
---
### `class Ultrasonic`
This class provides configuration and fetches sensor readings of a ultrasonic sensor.
- Parameters:
    - `_echo`(int): GPIO pin number for channel echo.
    - `_trigger`(int): GPIO pin number for channel trigger.

- Functions:
    ##### `__init__(self,max_distance=3, threshold_distance =0.01, echo=17, trigger=18)`
    This function sets up the ultrasonic sensor.
    - Parameters:
        - `max_distance`(float): Upper limit for distance value in meters.
        - `threshold_distance`(float): Defaults to 0.01. This is the distance (in meters) that will trigger the `in_range` and `out_of_range` events when crossed.
        - `echo`(int): GPIO pin number for channel echo.
        - `trigger`(int): GPIO pin number for channel trigger.
    ##### `request_distance(self)`
    This function returns the distance read from the sensor.

---
### `class Servo`
This class is used to control a servo rotating from -90 to 90 degrees.
- Functions:
    ##### `__init__(self,pin = 17, min_angle=-42, max_angle=44)`
    - Parameters:
        - `pin`(int): GPIO pin number connected to PWM signal of servo.
        - `min_angle`(int): The minimum angle of the servo.
        - `max_angle`(int): The maximum angle of the servo.
    ##### `right(self)`
    The servo will move to position defined as right. You need to calibrate and modify the value.
    ##### `left(self)`
    The servo will move to position defined as left. You need to calibrate and modify the value.
    ##### `forward(self)`
    The servo will move to position defined as forward. You need to calibrate and modify the value.
