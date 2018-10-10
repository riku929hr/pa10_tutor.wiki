# pa10_tutor wiki page

## Those who use ROS for the first time

If you do not understand ROS subscriber and publisher, please learn about sub/pub [here](http://wiki.ros.org/ROS/Tutorials). 

## Clone and build pa10_ros package

Please use this package with pa10_ros.  
For details about pa10_ros, see [here](https://github.com/noconocohr/pa10_ros).

##  How to Use

### Launch Rviz(Visualization tools of ROS)

By executing commands below, Rviz, which is visualization tool of ROS is activated, and appears PA-10 model．

```shell
roslaunch pa10_description display.launch
```

Sample program is given in pa10_tutor/joint_state_pub.cpp. In initial settings, PA-10 moves from initial position (all of the joint angles are 0) to integral multiple of π/6. After launching master, run command below.

```shell
rosrun pa10_tutor joint_state_pub
```
