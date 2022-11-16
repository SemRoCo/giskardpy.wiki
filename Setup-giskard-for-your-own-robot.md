Giskard has two modes, a **standalone** mode and a **normal** mode. 

## Standalone mode
The **standalone** mode is intended for testing and does not require a robot.
All you need is a running roscore and a urdf uploaded to the parameter server.
A standalone example can be found [here](https://github.com/SemRoCo/giskardpy/blob/master/scripts/giskard_pr2_standalone_example.py). 
To run this standalone example, you have to install the pr2 description:
```
sudo apt install ros-noetic-pr2-description
```
Then you can do
```
roscore
roslaunch pr2_description upload_pr2.launch
rosrun giskardpy giskard_pr2_standalone_example.py
```
Alternatively, you can launch `roslaunch giskardpy giskardpy_pr2_standalone.launch`, which will also bring up interactive markers.
To see what is happening, start rviz
```
roscd giskardpy
rviz -d config/pr2_standalone.rviz
```

## Normal mode

The **normal** mode is used to control a real or simulated robot. 
To setup Giskard, you have to create a new rosnode as a python script. 
You create an instance of Giskard, configure your setup using it function and then call .live(). 
Checkout the [class](https://github.com/SemRoCo/giskardpy/blob/master/src/giskardpy/configs/default_giskard.py) to see what can be configured. In the following [here](https://github.com/SemRoCo/giskardpy/tree/master/src/giskardpy/configs) are two minimal examples to setup a PR2. There are also several predefined configurations for our robots at the IAI here.