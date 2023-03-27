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
To setup Giskard for a new robot, you have to create your own python rosnode.
Here is an example for how to set it up for the PR2.

https://github.com/SemRoCo/giskardpy/blob/master/scripts/giskard_pr2_standalone_example.py

The essence is that you instantiate Giskard, call a functions to configure it and then call `giskard.live()`.
Check out the [class](https://github.com/SemRoCo/giskardpy/blob/master/src/giskardpy/configs/default_giskard.py) doc strings to see what can be configured. 
There are also several preconfigured Giskard classes for robots that we have at the IAI [here](https://github.com/SemRoCo/giskardpy/tree/master/src/giskardpy/configs).
They can be used as inspiration for how to configure similar robots.
