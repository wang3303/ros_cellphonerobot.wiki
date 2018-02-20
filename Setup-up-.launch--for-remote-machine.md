#### This tutorial intends to provide a way to start nodes on the remote machine in an organized way, as there is no way to start a `.launch` on the remote machine.
Suppose we have nodes and a launch file launching nodes on a remote machine.
1. Move the launch file to the remote machine and add an arg `machine` to all the nodes.
```XML
<launch>
  <arg name="machine"/>
  <node
    name="talker"
    pkg="ros_cellphonerobot"
    type="talker.py"
    output="screen"
    machine="$(arg machine)"
  />
  <node
    name="diff_tf"
    pkg="differential_drive"
    type="diff_tf.py"
    output="screen"
    machine="$(arg machine)"
  />
</launch>
```

2. Add the following line to your top-level launch file. Notice that the directory is where the launch file is saved on local machine. 
```XML
<launch>
   <machine 
     name="main-raspberry-pi" 
     address="pi-desktop" 
     default="true" 
     user="pi"
   />
  
  <machine
    name="Ultrabook"
    address="Ultrabook"
    user="michael"
    env-loader="/home/michael/catkin_ws/devel/remote_env_loader.sh"
    />

  <node
    machine="main-raspberry-pi"
    name="listener"
    pkg="ros_cellphonerobot"
    type="listener.py"
    output="screen"
  />
  <!-- Add the follwing line -->
  <include file="/home/pi/test.launch">
      <arg name="machine" value="Ultrabook" />
  </include>

</launch>
```
