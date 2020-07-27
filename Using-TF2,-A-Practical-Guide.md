# What is TF2?
TF2 is a ROS transformation library that is very popular and incredibly useful to robot programmers. [The official ROS wiki has a series of tutorials on how to use the library](http://wiki.ros.org/tf2/Tutorials), but I think it is pretty hard to translate those tutorials into getting something working on your robot. With that in mind I wanted to create a brief practical guide to TF2.

## Whats a transformation anyway?

To understand why one would use TF2, you have to understand what transformations and reference frames are. A reference frame is just a point of view, represented by a coordinate frame. For example a human head is one reference frame (frame for short). When I see something with my eyes I generally can tell its distance and position relative to my head. My right hand is another frame, objects are different distances from my head and my hand, but my brain can figure out the difference and use my hands to manipulate objects I can see with my hands. This is essentially the job of TF2, to define these frames, and be able to transform distances and directions between them. This is very useful because much like humans, robots have many moving parts that all need to work together to accomplish tasks.

An important thing to note is that frames exist in a hierarchy. Frames are positioned relative to their parent frame, and this is how they're defined. For example 

## Getting ready to create and update frames with TF2

Now lets get into the code. How do we setup and manage these frames using TF2? Well if we're going to be creating frames, we need a way to broadcast them to other nodes. A TF2 TransformBroadcaster is the perfect tool for this. One can be initialized like this

`coordinate_frame_broadcaster = tf2_ros.TransformBroadcaster()`

This only has to be made once per node, and only for nodes that want to change or make frames. Now that we can broadcast, lets make a frame.

## Defining a frame in TF2
I'm going to show you the code to make a frame, and then go through what each part does
```transform = TransformStamped()
        transform.header.stamp = rospy.Time.now()
        transform.header.frame_id = "world"
        transform.child_frame_id = "wolf_hull"
        transform.transform.translation.x = 0.0
        transform.transform.translation.y = 0.0
        transform.transform.translation.z = self.current_depth
        q = tf_conversions.transformations.quaternion_from_euler(0, 0, math.radians(self.current_yaw))
        transform.transform.rotation.x = q[0]
        transform.transform.rotation.y = q[1]
        transform.transform.rotation.z = q[2]
        transform.transform.rotation.w = q[3]
        self.coordinate_frame_broadcaster.sendTransform(transform)```

A transforms header tells it what frames it belongs to.


