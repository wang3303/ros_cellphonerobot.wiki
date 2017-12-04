# Debug
To make easier for debugging, there are several nodes for debugging.

### `mock_send_pic.py`
This node will publish a picture to topic `action` for image recognition. To run it, you need to specify the directory of the 
image you plan to use.

### `key_publisher.py`
This script will publish keys to Topic `/action`.
For instance, if you press key `w` on the keyboard,
you shall see the a (String) `w` published on `/action`.

* To run the nodes above, open another terminal and type the following line.
```
rosrun ros_cellphonerobot mock_send_pic.py
\\ or rosrun ros_cellphonerobot key_publisher.py
```