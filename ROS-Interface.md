This tutorial shows you how to add objects to the world using the update_world service offered by Giskard. 
These objects can have simple shapes like spheres and cubes but you can use meshes to define the shape of an object.

The following example script will add a simple sphere to the world tree.
In order to do that we have to create a `UpdateWorldRequest` request and call the service. 
```python
import rospy
from geometry_msgs.msg import Point, Quaternion, PoseStamped
from giskard_msgs.srv import UpdateWorld, UpdateWorldRequest
from giskard_msgs.msg import WorldBody
from shape_msgs.msg import SolidPrimitive


# The get_sphere_request() function creates a WorldBody which is defined in the giskard_msgs Package.
# The WorldBody message is used to specify which object you want to add to the world.
# Then the newly created WorldBody is used to create a request for the UpdateWorld service
# which is also defined in giskard_msgs.
def get_sphere_request():
    req = UpdateWorldRequest()
    req.operation = UpdateWorldRequest.ADD

    # name of the object
    req.group_name = 'muh'

    # object geometry
    sphere = WorldBody()
    sphere.type = WorldBody.PRIMITIVE_BODY
    sphere.shape.type = SolidPrimitive.SPHERE
    sphere.shape.dimensions.append(0.05)  # radius of 5cm
    req.body = sphere

    # object pose
    pose = PoseStamped()
    pose.header.stamp = rospy.Time.now()
    pose.header.frame_id = 'map'
    pose.pose.position = Point(1.25, -0.3, 0.77)
    pose.pose.orientation = Quaternion(0, 0, 0, 1)
    req.pose = pose

    # where to attach the object
    req.parent_link = 'map'
    return req


rospy.init_node('upload_object')
# connect to service
rospy.wait_for_service('giskard/update_world')
update_world = rospy.ServiceProxy('giskard/update_world', UpdateWorld)

# create goal
request = get_sphere_request()

# send request
response = update_world(request)
print(response)
```
To run this script, you need Giskard running in standalone mode.
```
roslaunch giskardpy giskardpy_pr2_standalone.launch
```