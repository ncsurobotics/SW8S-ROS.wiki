# Establishing a connection with the robot

Connect to Seawolf 8 (SW8) via ethernet. Give your computer a static IP in the format of `192.168.2.X`, do not use `192.168.2.5` as that is SW8's address. Open a terminal and ssh into the robot using `ssh sw8@192.168.2.5`, do `cd Seawolf-8-Software` and then do `source devel/setup.bash` when you are ready to start the robot, do `roslaunch wolf_bringup run_seawolf8.launch`. 

In a separate terminal connect your computer to the new ROSCORE running on the robot using the command: `export ROS_MASTER_URI=http://192.168.2.5:11311`. Now you can launch RVIZ in this terminal by running `rviz`.

# Using RViz

If you would like to see the camera feed, click the "add" button in rviz, select "by topic" and scroll until you find the relevant image topic. You want to select "image" not "camera".