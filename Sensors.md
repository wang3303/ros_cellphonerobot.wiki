# Sensor

### Sensor nodes
Each sensor should have a corresponding node and topic to publish. In every node there should be a publisher
like below. 
##### `publish()`
Read from the sensor at a constant frequency and publish to corresponding topic.

The following function publish distance read from ultrasonic sensor to topic `distance`.
```Python
def publish():
    while not rospy.is_shutdown():
        pub = rospy.Publisher("distance", Range, queue_size=10)
        rospy.init_node("ultrasonic", anonymous=True)
        rate = rospy.Rate(4) #4Hz
        msg = Range(radiation_type = 0)
        ## ULTRASOUND = 0
        ## IR = 1
        msg.range = get_distance()
        msg.min_range = min_range
        msg.max_range = max_range
        if msg.range < max_range and msg.range > min_range:
            pub.publish(msg)
        rate.sleep()
        rospy.loginfo("%.2f" % (msg.range))
```

### Sensor Hub node
This node is for combining all the sensor readings into a message and publishing on
`/sensor_reading`. It has subscribers listening to all sensor topics and update a global variable `sensor_readings`.
Every time there is a change, a updated sensor reading message will be published to topic `sensor_reading`.
The following is a sample callback function for subscriber of topic `distance`.
```
def cb(msg):
    global sensor_readings
    sensor_readings.distance = msg # update sensor_readings
    pub.publish(sensor_readings)
    rospy.loginfo("Update distance")
```
