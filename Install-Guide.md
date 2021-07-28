# Seawolf 8 Software Install Guide

This setup guide assumes you are using a machine that is running Ubuntu 20.04 

First, install [ROS Noetic](http://wiki.ros.org/noetic/Installation/Ubuntu). You will also need to install the projects dependencies using the following commands:

```
sudo apt install ros-noetic-mavros
sudo apt install ros-noetic-pid
sudo apt install python-is-python3
pip3 install opencv-python
```

Now ROS and its package dependencies are installed.

Create a catkin workspace as [detailed in this tutorial](http://wiki.ros.org/catkin/Tutorials/create_a_workspace). Navigate to the src directory and clone this project in as a package. Navigate into the seawolf8 directory run the command `git submodule update --init --recursive` to get some dependencies that are sub-modules in the repository.

To complete the installation run `source devel/setup.bash` and then run `catkin_make` in the root directory of the workspace, there should be no errors.