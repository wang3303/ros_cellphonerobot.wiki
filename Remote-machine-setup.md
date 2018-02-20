This tutorial shows how to invoke the remote machines to run ROS-Nodes by a local invocation.
In cases where we have:
* a local-machine which executes nodes
* a remote-machine which runs another node

#### Preparation:
0. Make sure you are able to ping each other and ssh server from local machine.
1. Let the IP-address of the local-machine (rasberry pi) be: 192.168.199.1 (**ROS_IP=192.168.199.1**)
2. Let the IP-address of the remote-machine (laptop) be: 192.168.199.2 (**ROS_IP=192.168.199.2**)
3. ROS_MASTER runs on the local-machine (**ROS_MASTER_URI=192.168.199.1:11311**)  
4. Notes: you may replace the address with hostname. To get the hostname of a machine, simply type `hostname` in the terminal and it is equivalent to the IP address.

#### SSH-connection
Roslaunch-nodes needs a valid ssh-connection between the local and the remote machines. For security and convenience, ssh authorized-key will be used to replace password. 

1. On the local-machine, create an ssh-key:
```bash 
    ssh-keygen -t rsa 
```
2. Once you have entered the Gen Key command, you will get a few more questions and you may press `ENTER` twice to use the default values:
```bash
    Enter file in which to save the key (/home/<username>/.ssh/id_rsa):
```
Type the name of the key to be generated.
```bash
    Enter passphrase (empty for no passphrase):
```
Enter the passphrase to be used for the generated key
 
3. Copy the public key into the new machine's authorized_keys file, by using the ssh-copy-id command:

```bash 
ssh-copy-id -i <ssh-key> remote-machine-user@remote-machine-ip-address
```

The **ssh-key** parameter is the name of the file you generated the ssh-key in **step 2**. For example **/home/username/.ssh/id_rsa** if you use default values.

#### Create an env-loader Script
    
The local machine also needs to invoke a set of commands on remote machine to ensure `ROS_IP` and `ROS_MASTER_URI` are correctly set and `setup.bash` are correctly sourced as you may do in your `~/.bashrc`.

Create and save the following file as `/home/<remote-machine-user>/catkin_ws/devel/remote_env_loader.sh` on remote machine.

Make sure the last line prior to `exec "$@"` is `source /home/<user>/catkin_ws/devel/setup.bash`. Otherwise, your `ROS_PATH` will not be sourced.

```bash
#!/bin/bash

export ROS_IP=192.168.199.2
export ROS_MASTER_URI=http://192.168.199.1:11311

source /home/<user>/catkin_ws/devel/setup.bash

exec "$@"
```
After creating `remote_env_loader.sh`, make sure to make it an executable file by going to the file's directory and running `chmod +x remote_env_loader.sh`.

#### Implementation of the .launch file

The following example below shows a remote talker and a local listener.

```xml
<launch>
  <!-- <machine
    name="<remote-machine-name>"
    address="155.207.33.186"
    user="<remote-machine-user>"
    password="<ssh-password to the remote machine>"
    timeout="<timeout-value for the ssh-connection>"
    env-loader="/home/<remote-machine-user>/catkin_ws/devel/remote_env_loader.sh"
  /> -->
  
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
    machine="Ultrabook"
    name="talker"
    pkg="ros_cellphonerobot"
    type="talker.py"
    output="screen"
  />

  <node
    machine="main-raspberry-pi"
    name="listener"
    pkg="ros_cellphonerobot"
    type="listener.py"
    output="screen"
  />
</launch>
```

#### Running the remote node

Like mentioned before the local-machine runs the "*ROS_MASTER*".

1. Make sure that the ROS_MASTER and ROS_IP env-vars are exported on the local-machine:
```bash 
    export ROS_MASTER_URI=http://192.168.199.1:11311
    export ROS_IP=192.168.199.1
```
2. Run the .launch file using `roslaunch`
3. Run `export ROSLAUNCH_SSH_UNKNOWN=1` in local terminal when error `A is not in your SSH known_hosts file.` pops up.
