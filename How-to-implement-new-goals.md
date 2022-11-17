## Create a file for your new goal
There are two ways to do this.
1. is to add a new file in Giskard's [goal folder](https://github.com/SemRoCo/giskardpy/tree/master/src/giskardpy/goals).
2. is to create your own python library and use 
```python
giskard.add_goal_package_name('your_package')
```
in your robot config to tell Giskard where to find your new goals.
The package name is what you would also use in the import statement, e.g., `from your_package import my_goal`.
Giskard will search this package and tell you upon startup which new goals it found.

## Implement a goal class
Now you have to implement a new goal in your class.
To do this, you inherit from [Goal](https://github.com/SemRoCo/giskardpy/blob/88200b9815054d6406f36b2e8bbd99a9e9eecbf9/src/giskardpy/goals/goal.py#L28) and implement the three abstract functions.
```python
class MyAwesomeGoal(Goal):
    def __init__(self):
        super().__init__()

    def make_constraints(self):
        pass

    def __str__(self) -> str:
        pass
```

### Implement \_\_init\_\_

In the `__init__` function, you should add parameters that you need.
These are the parameters that a user will send to you.
Since this will go over a ROS/json interface, we only support the following types at the moment: 

1. int/float
2. str
3. lists containing int, float and str
4. dicts mapping int, float and str
5. all ROS messages

You can also make parameters optional, by assigning default values.
In the `__init__` you can also do some preprocessing and save the data as class attributes.
Lets assume we want to reimplement Giskard Pointing constraint.
The `__init__` would look something like this:
```python
class MyGoal(Goal):
    def __init__(self,
                 tip_link: str,
                 goal_point: PointStamped,
                 root_link: str,
                 tip_group: Optional[str] = None,
                 root_group: Optional[str] = None,
                 pointing_axis: Vector3Stamped = None,
                 max_velocity: float = 0.3,
                 weight: float = WEIGHT_BELOW_CA):
        super().__init__()
        self.weight = weight
        self.max_velocity = max_velocity
        self.root = self.world.get_link_name(root_link, root_group)
        self.tip = self.world.get_link_name(tip_link, tip_group)
        self.root_P_goal_point = self.transform_msg(self.root, goal_point)

        self.tip_V_pointing_axis = self.transform_msg(self.tip, pointing_axis)
        self.tip_V_pointing_axis.vector = tf.normalize(self.tip_V_pointing_axis.vector)
```
Be sure to always call `super().__init__()` at the beginning.
The base `Goal` class has a bunch of predefined helper functions, check out the class for more information.
If you are working with links and joints, you should always use `self.world.get_link_name` or `self.world.get_joint_name` to figure out how that link is named internally.
For example, if you have a PR2 robot, the internal name of `base_footprint` is probably `pr2/base_footprint`. 
But as long as there is only one `base_footprint` in general, you can hide this from the user, because `self.world.get_link_name('base_footprint', None)` will return `pr2/base_footprint`.

The `self.transform_msg` function is also very useful. 
It will use Giskards internal world model to transform the message into a different frame.
If the frame is not known to Giskard, it will use tf as a backup.

### Implement \_\_str\_\_
Now you should implement `__str__`.
This function is used to create a unique string representation for your goal, for the case where multiple are added at the same time.
For the pointing constraint we will use the root and tip to do so, since adding two pointing goals for the root and tip doesn't make much sense.
```python
    def __str__(self):
        s = super().__str__() # returns the class name as string
        return f'{s}/{self.root}/{self.tip}'
```
Chose an expressive name, because it will make debugging easier.

### Implement make_constraints
Now implement `make_constraints`.
This is where you will use your goal parameters to create motion constraints.
The constraints are programmed as symbolic expressions, for which we use [CasADi](https://web.casadi.org/).
You are basically using symbols that refer to certain values to create mathematical expressions that are evaluated in a loop during motion planning.
They are not evaluated when `make_constraints` is executed!
Again, the `Goal` base class has a bunch of functions to help you with that.
You should also do
```python
import giskardpy.utils.tfwrapper as tf
from giskardpy import casadi_wrapper as w
```
The first one gives you a more convenient interface to tf.
The second one is a wrapper for CasADi which gives numpy like functions.
You should only use the wrapper instead of CasADi directly.
Our `make_constraints` could now look like this
```python
    def make_constraints(self):
        root_T_tip = self.get_fk(self.root, self.tip)
        root_P_goal_point = w.ros_msg_to_matrix(self.root_P_goal_point)
        tip_V_pointing_axis = w.ros_msg_to_matrix(self.tip_V_pointing_axis)

        root_V_goal_axis = root_P_goal_point - w.position_of(root_T_tip)
        root_V_goal_axis = w.scale(root_V_goal_axis, 1)
        root_V_pointing_axis = w.dot(root_T_tip, tip_V_pointing_axis)

        self.add_vector_goal_constraints(frame_V_current=root_V_pointing_axis,
                                         frame_V_goal=root_V_goal_axis,
                                         reference_velocity=self.max_velocity,
                                         weight=self.weight)
```
#### add_constraints
The function `add_vector_goal_constraints` is one of a few wrappers for the [`add_constraint`](https://github.com/SemRoCo/giskardpy/blob/88200b9815054d6406f36b2e8bbd99a9e9eecbf9/src/giskardpy/goals/goal.py#L244) function, which is the primary function to add new constraints to a motion problem.
Its parameters are:

1. `task_expression`: a CasADi expression that uses free variables of the system (e.g. the robot's joints) to describe a task space
2. `lower_error` and `upper_error`: sets bounds on the allowed error for `task_expression`
4. `weight`: sets the weight of this constraint, should be one of `WEIGHT_BELOW_CA` or `WEIGHT_ABOVE_CA`
5. `reference_velocity`: how fast the `task_expression` is expected to change usually a constant value used for internal normalization
6. `name`: a unique name for the constraint.
7. `lower_slack_limit` and `upper_slack_limit`: how much `lower_error` and `upper_error` can be violated. These parameters are optional and shouldn't be set unless you know what you are doing

All parameters except for `name` can be CasADi expressions.
The function `self.get_fk` is the primary way of introducing a dependency to joints to the `task_expression`.
With it's help, you can implement basically any geometric constraint.

#### The GodMap
Giskard's [GodMap](https://github.com/SemRoCo/giskardpy/wiki/GodMap) is explained here in more detail.
It is basically a fancy global dict. 
Everything is saved in it and it can create symbols to everything in it, allowing you to write expressions that reacting to changes that happen during planning.
For example ```self.god_map.to_expr(identifier.time)``` will give a symbol that get substituted with number that counts the planning steps.
For debugging, the function ```self.god_map.evaluate_expr``` is also useful, as it can evaluate any expression with the current state of the god_map.


#### Debug Expressions
Expressions are evaluated during the motion planning and will therefore have changing values, making debugging them a little tricky.
You can use `self.add_debug_expr`, `self.add_debug_matrix` and `self.add_debug_vector` to add additional arbitrary expressions that are evaluated each time the other expressions are evaluated as well.
Now you can add
```python
giskard.configure_PlotDebugExpressions(enabled=True)
```
to your Giskard config and it will plot the evolution of these expressions over time in `giskardpy/tmp`, after each motion planning attempt.
This will slow Giskard down, so be sure to remove it once you are done with debugging.
