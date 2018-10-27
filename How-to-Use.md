# How to Use pa10_tutor

## Information on Gazebo(Physics Simulator on ROS)

You will use a physics simulator "Gazebo", which is offered by ROS. However, you cannot use Gazebo if you use Ubuntu in Virtual machine. If you are a virtual machine user, please launch Rviz(a visualization tool, not a simulator) and confirm your program.

If you have time to execute your program in "Gazebo", advisers will offer you a native environment.

## 1. Clone and build pa10_ros package

Please use this package with pa10_ros.  
For details about pa10_ros, see [here](https://github.com/noconocohr/pa10_ros).

## 2. Clone and build pa10_tutor package

Run commands below in the terminal.

```bash
# Clone pa10_tutor package into your workspace
cd ~/catkin_ws/src
git clone https://github.com/noconocohr/pa10_tutor.git

cd ~/catkin_ws

# Build (Compile)
catkin_make

# Reload the ROS PATH
source ~/catkin_ws/devel/setup.bash #change setup.zsh if you use zsh.
```

## 3. Launch programs

### Launch Rviz(Visualization tools of ROS)

#### Older Version

This instruction is older version. When I did the manipulator training in the last time, I offered program below.

**Please skip this instruction and go to "New version"**

By executing commands below, Rviz, which is visualization tool of ROS is activated, and appears PA-10 model．

```shell
roslaunch pa10_description display.launch
```

Sample program is given in pa10_tutor/joint_state_pub.cpp. In initial settings, PA-10 moves from initial position (all of the joint angles are 0) to integral multiple of π/6. After launching master, run command below.

```shell
rosrun pa10_tutor joint_state_pub
```

#### New Version

For those who will start manipulator training from this autumn, please use this program below.

The new sample program is given in `pa10_tutor/joint_pub_moveit.cpp`. In initial settings, PA-10 moves from initial position (all of the joint angles are 0) to integral multiple of π/12. After launching master, run command below.

```bash
rosrun pa10_tutor joint_pub_moveit
```

### Launch Gazebo(physics simulator on ROS) 

**Local Environment**

If you use the local environment of Ubuntu, you can launch Gazebo in your computer.

**Virtual Environment**

If you have installed Ubuntu in the virtual environment, please use share PC and confirm your program.

#### How to Launch

`pa10_ros/pa10_moveit_config/launch/pa10_moveit.launch` is the launch file which runs gazebo, moveit package at the same time.

In order to run the launch file above, please execute the command below.

```bash
roslaunch pa10_moveit_config pa10_moveit.launch
```

**Do not forget to record data.**

## 4. Data Handling

### Data Logger

Coming Soon...
<!--
You may have to log data of the manipulator. You can use data logger node by running command below.

```bash
roscd pa10_tutor/script

# make python scripts executable
chmod 755 pa10_logger.py

rosrun pa10_tutor pa10_logger.py
```

If you have some problems with executing `pa10_logger.py`, please run commands below in the `script` folder.

```bash
python pa10_logger.py
```

This node outputs the states of tmhe endeffector about the time as csv format. The output file `pa10_log.csv` will be generated in `pa10_tutor/script` folder. -->