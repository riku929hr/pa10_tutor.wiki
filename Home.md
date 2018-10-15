# pa10_tutor wiki page

## Those who use ROS for the first time

If you do not understand ROS subscriber and publisher, please learn about sub/pub [here](http://wiki.ros.org/ROS/Tutorials). 

## Clone and build pa10_ros package

Please use this package with pa10_ros.  
For details about pa10_ros, see [here](https://github.com/noconocohr/pa10_ros).

##  How to Use

You will use a physics simulator "Gazebo", which is offered by ROS. However, you cannot use Gazebo if you use Ubuntu in Virtual machine. If you are a virtual machine user, please launch Rviz(Visualization tools, not a simulator) and confirm your program.

If you have time to examine your program in "Gazebo", advisers will offer you a native environment.

### Launch Rviz(Visualization tools of ROS)

By executing commands below, Rviz, which is visualization tool of ROS is activated, and appears PA-10 model．

```shell
roslaunch pa10_description display.launch
```

Sample program is given in pa10_tutor/joint_state_pub.cpp. In initial settings, PA-10 moves from initial position (all of the joint angles are 0) to integral multiple of π/6. After launching master, run command below.

```shell
rosrun pa10_tutor joint_state_pub
```
