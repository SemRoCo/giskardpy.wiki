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
```python
import rospy

from giskardpy.configs.default_giskard import Giskard

rospy.init_node('giskard')

giskard = Giskard()

# Tell Giskard where to find the robot description
giskard.add_robot_from_parameter_server(parameter_name='robot_description',
                                        joint_state_topics=['/joint_states'])

# Tell Giskard to keep track of the robot's localization
giskard.add_sync_tf_frame('map', 'odom_combined')

# Tell giskard what kind of driver the robot should have. It has to connect to the root link of the robot in it's urdf
giskard.add_omni_drive_joint(name='omni_drive',
                             parent_link_name='odom_combined',
                             child_link_name='base_footprint',
                             translation_velocity_limit=0.4,
                             rotation_velocity_limit=0.2,
                             translation_acceleration_limit=1,
                             rotation_acceleration_limit=1,
                             translation_jerk_limit=5,
                             rotation_jerk_limit=5,
                             odometry_topic='/pr2_calibrated_with_ft2_without_virtual_joints/base_footprint')
# Connect Giskard to follow joint trajectory action servers of the robot. It will automatically detect which joints
# in the urdf belong to it and flag them as controllable
giskard.add_follow_joint_trajectory_server(namespace='/pr2/whole_body_controller/follow_joint_trajectory',
                                           state_topic='/pr2/whole_body_controller/state')
giskard.add_follow_joint_trajectory_server(namespace='/pr2/l_gripper_l_finger_controller/follow_joint_trajectory',
                                           state_topic='/pr2/l_gripper_l_finger_controller/state')
giskard.add_follow_joint_trajectory_server(namespace='/pr2/r_gripper_l_finger_controller/follow_joint_trajectory',
                                           state_topic='/pr2/r_gripper_l_finger_controller/state')

# Tell Giskard how to control the base of the robot
giskard.add_base_cmd_velocity(cmd_vel_topic='/pr2_calibrated_with_ft2_without_virtual_joints/cmd_vel',
                              track_only_velocity=False)

# Update the collision avoidance of the base to keep as distance of 20cm
giskard.overwrite_external_collision_avoidance('omni_drive',
                                               number_of_repeller=2,
                                               soft_threshold=0.2,
                                               hard_threshold=0.1)

# Start Giskard.
giskard.live()

```
The essence is that you instantiate Giskard, call a functions to configure it and then call `giskard.live()`.
Check out the [class](https://github.com/SemRoCo/giskardpy/blob/master/src/giskardpy/configs/default_giskard.py) doc strings to see what can be configured. 
There are also several preconfigured Giskard classes for robots that we have at the IAI [here](https://github.com/SemRoCo/giskardpy/tree/master/src/giskardpy/configs).
They can be used as inspiration for how to configure similar robots.
