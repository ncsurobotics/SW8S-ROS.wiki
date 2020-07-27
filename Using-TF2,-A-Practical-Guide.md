# What is TF2?
TF2 is a ROS transformation library that is very popular and incredibly useful to robot programmers. [The official ROS wiki has a series of tutorials on how to use the library](http://wiki.ros.org/tf2/Tutorials), but I think it is pretty hard to translate those tutorials into getting something working on your robot. With that in mind I wanted to create a brief practical guide to TF2.

## Whats a transformation anyway?

To understand why one would use TF2, you have to understand what transformations and reference frames are. A reference frame is just a point of view, represented by a coordinate frame. For example a human head is one reference frame (frame for short). When I see something with my eyes I generally can tell its distance and position relative to my head. My right hand is another frame, objects are different distances from my head and my hand, but my brain can figure out the difference and use my hands to manipulate objects I can see with my hands. This is essentially the job of TF2, to define these frames, and be able to transform distances and directions between them. This is very useful because much like humans, robots have many moving parts that all need to work together to accomplish tasks.

An important thing to note is that frames exist in a hierarchy. Frames are positioned relative to their parent frame, and this is how they're defined. For example human eyes can be thought of as being 0.1 meters away from the brain, under this definition the eyes are a child frame of the brain, because their position is defined in terms of the position of the brain. You can convert between frames regardless of where they are in the hierarchy, its just a method for defining them.

## Getting ready to create and update frames with TF2

Now lets get into the code. How do we setup and manage these frames using TF2? Well if we're going to be creating frames, we need a way to broadcast them to other nodes. A TF2 TransformBroadcaster is the perfect tool for this. One can be initialized like this

`coordinate_frame_broadcaster = tf2_ros.TransformBroadcaster()`

This only has to be made once per node, and only for nodes that want to change or make frames. Now that we can broadcast, lets make a frame.

## Defining a frame in TF2

There are a couple things to keep in mind before defining any frames in TF2. Your first frame(s) must be in terms of the "world" frame, which is just a frame that exists at 0,0 and never moves. What 0,0 means to you changes per use case. In some robots it could just mean the center of the bot, but in this particular example I'm going to dive into, 0,0 means the position at which the robot was first switched on. This hypothetical robot can keep track of exactly how far it has gone from that starting point. I'm going to define a frame called "bot" which just sits at the center of the robot and points in the direction the robot is facing.

I'm going to show you the code to make a frame, and then go through what each part does
```
transform = TransformStamped()
transform.header.stamp = rospy.Time.now()
transform.header.frame_id = "world"
transform.child_frame_id = "bot"
transform.transform.translation.x = robot_x
transform.transform.translation.y = robot_y
transform.transform.translation.z = robot_z
q = tf_conversions.transformations.quaternion_from_euler(current_pitch, current_roll, current_yaw)
transform.transform.rotation.x = q[0]
transform.transform.rotation.y = q[1]
transform.transform.rotation.z = q[2]
transform.transform.rotation.w = q[3]
coordinate_frame_broadcaster.sendTransform(transform)
```

A transforms header tells it what frames it belongs to and when it was created. The stamp is the time, which will almost always be `rospy.Time.now()`. `transform.header.frame_id` defines what the parent frame is, and `transform.child_frame_id` defines what the child frame is. `transform.transform.translation.x y and z` are pretty self explanatory, they define how far has the child frame moved in each direction from the parent. `transform.transform.rotation.x y z w` are similar but define how much the child frame has rotated from the parent using a [quaternion](https://en.wikipedia.org/wiki/Quaternion). Quaternions are hard to define and usually its easier to think of things using [euler angles](https://en.wikipedia.org/wiki/Euler_angles), so you can use the helpful function `tf_conversions.transformations.quaternion_from_euler` to convert between them. Finally you can broadcast the frames using `coordinate_frame_broadcaster.sendTransform(transform)`
