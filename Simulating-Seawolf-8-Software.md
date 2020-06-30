# Automatic Startup
The simulator can be most easily started using the parallel_start.sh script. This file requires that SW8_SOFTWARE_DIR points to your install directory (where bluerov_ros_playground,Seawolf-8-Software, and ardupilot are located). Running parallel_start.sh will start gazebo, SITL, as well as seawolf8.launch (which launches MAVROS and other required ROS components/commands)

# Manual Startup

Go to bluerov_ros_playground and start gazebo like this
```
cd bluerov_ros_playground
source gazebo.sh
gazebo worlds/underwater.world
```

now you can go to ardupilot/build/sitl/ArduSub/ in a new terminal and be able to start the SITL simulation with this command
```    
sim_vehicle.py -f gazebo-bluerov2 -L RATBeach --out=udp:0.0.0.0:14550 --console
```

In the MAVProxy terminal that opens, type `mode ALT_HOLD` and press enter. This sets up the sub to automatically maintain its depth.


The two simulations should now be linked. To control them you could either use the SITL mavproxy that comes with it, but I recommend using MAVROS to ensure that works

Launch mavros in a new terminal with this command
```
roslaunch mavros apm.launch fcu_url:=udp://0.0.0.0:14550@
```


Open a new terminal and arm the sub with 
```
rosrun mavros mavsafety arm
```

Configure it to take RC commands with
```
rosrun mavros mavparam set SYSID_MYGCS 1
```
Sometimes this errors the first time it is run, for reasons currently unknown. Run it again.

Finally, navigate to your `Seawolf-8-Software` and switch to the appropriate branch. If you have not built the project or have made changes outside of python files, you will need to type `catkin_make`, which will build the project. You will then need to type `source devel/setup.sh`.

Finally, you can run the code for your file by opening a launch file with `roslaunch test_seawolf8.launch`
