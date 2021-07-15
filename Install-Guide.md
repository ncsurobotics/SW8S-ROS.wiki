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

When in the Seawolf-8-Software directory run the command `git submodule update --init --recursive` to get some dependencies that are sub-modules in the repository.

To complete the installation run `catkin_make` in the root directory of the repo, there should be no errors.