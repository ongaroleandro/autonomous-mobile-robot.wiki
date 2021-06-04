* [Calculating the pose from odometry](#calculating-the-pose-from-odometry)  
  * [First iteration of python code](#first-iteration-of-python-code)  
  * [Second iteration of python code](#second-iteration-of-python-code)
* [Calculating the twist from odometry](#calculating-the-twist-from-odometry)
* [Publishing odometry information](#publishing-odometry-information) 

## Calculating the pose from odometry

The calculation of the pose will be done by a separtate subscriber node, which subscribes to our arduino data publisher.

The [pose](http://docs.ros.org/en/noetic/api/geometry_msgs/html/msg/Pose.html) contains our position and orientation in free space. Our robot is restricted to a single plane, the XY plane, so the pose of our robot is the x- and y-postion and the angle with respect to the x-axis.

The kinematics of a 2 wheel differential drive robot are well known. [This](https://www.hmc.edu/lair/ARW/ARW-Lecture01-Odometry.pdf) lecture by Chris Clark gives us the equations we need and also explains the derivation of them step by step. 
The equations are:

![pose equations](media/pose%20equations.png)

### First iteration of python code
*The idea for this code was to calculate the pose of our robot but I also wanted to keep a list with all locations our robot has been. This list will then be written to a csv file when this node is closed so I could look at the data afterwards.*

The equations translated into Python code (the full code can be found at `proof of concept phase/`):

```python
x_y_theta_t = [[0, 0, 0, 0]]
r_wheel = 0.025
wheel_sep = 0.210


def calc_pos(msg):
    if (len(x_y_theta_t) == 1):
        x_y_theta_t.append([0, 0, 0, msg.data[2]])
    wl = msg.data[0]*np.pi/180
    wr = msg.data[1]*np.pi/180
    t_ard = msg.data[2]
   
    delta_theta = (-wl * r_wheel * (t_ard - x_y_theta_t[-1][3]) + wr * r_wheel * (t_ard - x_y_theta_t[-1][3])) / wheel_sep
    delta_s = (wl * r_wheel * (t_ard - x_y_theta_t[-1][3]) + wr * r_wheel * (t_ard - x_y_theta_t[-1][3])) * 0.5
    x = x_y_theta_t[-1][0] + delta_s * np.cos(x_y_theta_t[-1][2]*np.pi/180 + delta_theta * 0.5)
    y = x_y_theta_t[-1][1] + delta_s * np.sin(x_y_theta_t[-1][2]*np.pi/180 + delta_theta * 0.5)
    theta = x_y_theta_t[-1][2] + delta_theta*180/np.pi #FIX ME: theta needs to stay between -359 and +359 degrees
    
    x_y_theta_t.append([x, y, theta, t_ard])
```

The original equation is given in terms of distance, while our encoders gives a speed. We can however easily convert a speed to a distance by multiplying our speed with a Δt.  Let's look at the code in more detail:
```python
x_y_theta_t = [[0, 0, 0, 0]]
r_wheel = 0.025
wheel_sep = 0.210
```
The list x_y_theta_t contains our x-position, y-position, angle w.r.t. x-axis and the time. Since we assumed our robot starts at the origin of the odom frame the first element in this list is `[0, 0, 0, 0]`. We then define the wheel radius `r_wheel` in meter because we need to multiply our angular velocity with the wheel radius to get our linear velocity. We also define the distance between the two wheels `wheel_sep`because they're needed for the calculations.

```python
def calc_pos(msg):
    if (len(x_y_theta_t) == 1):
        x_y_theta_t.append([0, 0, 0, msg.data[2]])
    wl = msg.data[0]*np.pi/180
    wr = msg.data[1]*np.pi/180
    t_ard = msg.data[2]
```

Then we define our definition `calc_pos()` and assign the the contents of the topic we receive to their respective variables. The if statement is there because the time contained in the message we receive is not the seconds elapsed since starting the node. The time we receive is the current time in seconds by using `nh.now()`, see the section on reading the motor encoders for more details. Without the if statement the first Δt we calculate would be enormous and incorrect.


```python
    delta_theta = (-wl * r_wheel * (t_ard - x_y_theta_t[-1][3]) + wr * r_wheel * (t_ard - x_y_theta_t[-1][3])) / wheel_sep
    delta_s = (wl * r_wheel * (t_ard - x_y_theta_t[-1][3]) + wr * r_wheel * (t_ard - x_y_theta_t[-1][3])) * 0.5
```
Here we calculate Δθ and Δs. As stated before, the distance traveled is our linear velocity multiplied with a Δt. Δt is our current time minus the previous time. Our current time is in the message and our previous time is in the list x_y_theta_t.  We get our previous time in the list by writing `x_y_theta_t[-1][3]` 

```python
    x = x_y_theta_t[-1][0] + delta_s * np.cos(x_y_theta_t[-1][2]*np.pi/180 + delta_theta * 0.5)
    y = x_y_theta_t[-1][1] + delta_s * np.sin(x_y_theta_t[-1][2]*np.pi/180 + delta_theta * 0.5)
    theta = x_y_theta_t[-1][2] + delta_theta*180/np.pi #FIX ME: theta needs to stay between -359 and +359 degrees
```
Now that we have Δθ and Δs we can calculate , x, y and θ.
`np.cos()` and `np.sin()` need the angle in radians. The Δθ we calculated earlier is in radians, but for easy reading we will store our angle θ in degrees in our list x_y_theta_t.  This means we need to convert the θ from our list to radians. 
*NOTE: we know the Δθ we calculated earlier is in radians because when looking at the derivation of the equations you can see that they used s=rθ to get the distance traveled, which is only valid for a θ in radians.*

```python
    x_y_theta_t.append([x, y, theta, t_ard])
```

Finally we append the x-position, y-position, θ and the time to our list x_y_theta_t.

*At the time of writing this code I do not have the encoders working, so to test this code I simulated the encoder messages as a list. The python file I used for testing can be found at `proof of concept phase/testing-odometry-calculation.py`*

### Second iteration of python code
After looking at the previous code some more I realised that when our robot is fuly working, we wouldn't need to keep track of all the positions our robot has been. So I decided to rewrite the previous code a little bit. I also decided to use a numpy array instead of a list for reasons I do not know. For now I have only implented this is in the python file I used for testing. See `proof of concept phase/testing-odometry-calculation.py`

## Calculating the twist from odometry
Apart from the pose we also need the twist of our robot. The twist is the linear velocity in the x-direction vx and the angular velocity in the z-direction vt. The twist is with respect to the base_link frame.

```python
    if (wl > 0 and wr > 0):
        if (wl > wr):
            vx = wr*r_wheel
        else:
            vx = wl*r_wheel
        vth = -r_wheel*(wl-wr)/(0.5*wheel_sep)
    elif (wl < 0 and wr < 0):
        if (wl < wr):
            vx = wl*r_wheel
        else:
            vx = wl*r_wheel
        vth = -r_wheel*(wl-wr)/(0.5*wheel_sep)
    else:
        vx = 0
        vth = r_wheel*wr/(0.5*wheel_sep)
```

## Publishing odometry information
Publishing the pose and twist as well as the necessary transforms is fairly straightforward using this [tutorial](http://wiki.ros.org/navigation/Tutorials/RobotSetup/Odom#Using_tf_to_Publish_an_Odometry_transform) from the ROS wiki. This tutorial gives us the code written in C++, so we'll need to convert it to Python code.

Line 9 in the code of the code in the tutorial tells us that need to create a publisher object, here  named `odom_pub`, which publishes a `nav_msgs/Odometry` message on the topic called `odom`. 
Line 10 tells us that we also need a transform broadcaster.

How to create a publisher node in Python can be found [here](http://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28python%29) and how to create a transform broadcaster can be found [here](http://wiki.ros.org/tf2/Tutorials/Writing%20a%20tf2%20broadcaster%20%28Python%29). 

The code explained (full code can be found in `proof of concept phase/odometry_handler.py`):
```python
    import tf2_ros
    import tf_conversions
    import geometry_msgs.msg
    from nav_msgs.msg import Odometry
```

We need some additional modules for our code. 
  - `tf2_ros` is needed to create the transform broadcaster
  - `tf_conversions` is needed to convert our orientation from a pitch, yaw, roll reprensation to a quaternion representation.
  - The `geometry_msgs.msg` module contains the TranformStamped class which is used by the broadcaster.
  - The odometry class is located in the `nav_msgs.msg` module.

As stated before, the pose and twist calculation is not done on the arduino itself. The transform broadcast and the `odom` message needs to be published where we do this calculation which is in the message callback fucntion `calc_pos()` of the subscriber node. So the rest of the code is inside this function. 
```python
    current_time = rospy.Time.now()
```
Both the transform broadcast and the odom message need to contain the time. Creating a variable with the current time will ensure that they both have the exact (i.e. to the nanosecond) time.

```python
    odom_broadcaster = tf2_ros.TransformBroadcaster()
    odom_trans = geometry_msgs.msg.TransformStamped()
```
Here we create the transform broadcaster object and the transform stamped object. The transform stamped object is just the message which gets sent by the transform broadcaster.

```python
    odom_trans.header.stamp = current_time
    odom_trans.header.frame_id = "odom"
    odom_trans.child_frame_id = "base_link"
    odom_trans.transform.translation.x = x
    odom_trans.transform.translation.y = y
    odom_trans.transform.translation.z = 0.0
    q = tf_conversions.transformations.quaternion_from_euler(0, 0, theta*np.pi/180)
    odom_trans.transform.rotation.x = q[0]
    odom_trans.transform.rotation.y = q[1]
    odom_trans.transform.rotation.z = q[2]
    odom_trans.transform.rotation.w = q[3]
```
We then populate the transform stamped object with the necessary data. The [geometry_msgs API](http://docs.ros.org/en/kinetic/api/geometry_msgs/html/msg/TransformStamped.html) specifies what we need to fill in.

```python
    odom_broadcaster.sendTransform(odom_trans)
```
After that we can publish the message using the transform broadcaster.

```python
    odom_pub = rospy.Publisher('odom', Odometry, queue_size=50)
    odom = Odometry()
```
Next we create the publisher object and the odometry object. Again, the odometry object is just the message which will get sent by the publisher.

```python
    odom.header.stamp = current_time
    odom.header.frame_id = "odom"

    odom.pose.pose.position.x = x
    odom.pose.pose.position.y = y
    odom.pose.pose.position.z = 0.0
    odom.pose.pose.orientation.x = q[0]
    odom.pose.pose.orientation.y = q[1]
    odom.pose.pose.orientation.z = q[2]
    odom.pose.pose.orientation.w = q[3]

    odom.child_frame_id = "base_link"
    odom.twist.twist.linear.x = vx
    odom.twist.twist.linear.y = 0
    odom.twist.twist.linear.z = 0
    odom.twist.twist.angular.x = 0
    odom.twist.twist.angular.y = 0
    odom.twist.twist.angular.z = vth
```
Here we populate the odometry object with the necessary data. As stated in the beginning, the [nav_msgs API](http://docs.ros.org/en/noetic/api/nav_msgs/html/msg/Odometry.html) gives us the details.

```python
    odom_pub.publish(odom)
```
Lastly, we also publish the odom message.

Each time we receive a message on the `/arduino_data` topic, we publish a `nav_msgs/Odometry` message on the `/odom` topic. The problem with this implementation is that we cannot control the publishing rate of the `/odom` topic. To solve this problem we will be using classes. Three classes to be precise; the `OdometryHandler`class which has our main function, the `DataProcessor` class which handles the incoming arduino data and the `Publisher` class for publishing messages on the `/odom` topic. See the wiki for more details.
