# Image classification
This script provides a node to converting image published on 'image' to pretrained categories
and publish messages to 'inception'. Note that it will take some time to download the network 
and weights the first time you run it. 
This script is modified from [tutorial](https://www.tensorflow.org/tutorials/image_recognition
) on Tensorflow official website.

### `class image_converter`
- Parameters:
    - `bridge`: an ROS image process object
    - `image_sub`: Subscriber to topic `image`
    - `str_pub`: Publisher to topic `inception`
- Functions:
##### `__init__(self)`
It will set up listener and subscriber in ROS. It also downloads network models and weights if they 
are not found in the specified directory in args. Then it will initiate the neural network.

##### `maybe_download_and_extract(self)`
Download and extract model tar file.

##### `create_graph(self)`
Creates a graph from saved GraphDef file and returns a saver.

##### `class_image(self,image)`
Feed the image to classifier and return a string showing the possible categories.
- Parameters:
    - `image`(cv::Mat): The image file to classify.
    - return value: human readable 
---

### `class NodeLookup(object)`
Converts integer node ID's to human readable labels.
- Functions:
##### `__init__(self,label_lookup_path=None,uid_lookup_path=None)`
- Parameters:
    - `label_lookup_path`: string UID to integer node ID.
    - `uid_lookup_path`: string UID to human-readable string.
##### `load(self, label_lookup_path, uid_lookup_path)`
- Parameters:
    - `label_lookup_path`: string UID to integer node ID.
    - `uid_lookup_path`: string UID to human-readable string.
    - return value: dict from integer node ID to human-readable string.
##### `id_to_string(self, node_id)`
- Parameters:
    - `node_id`: integer node ID
    - return value: human-readable string