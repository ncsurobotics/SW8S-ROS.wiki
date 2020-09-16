# ROS Install Instructions
This guide will walk you through how to install ROS Melodic, as well as the Turtlebot packages needed to follow along with the Youtube ROS Tutorial series. Outside of the turtlebot stuff, this is completely a ripoff and simple version of [this guide](http://wiki.ros.org/melodic/Installation/Ubuntu).

## Ubuntu Install
First, Ubuntu 18.04 must be installed. Either [install it as a partition on your system](https://ubuntu.com/tutorials/install-ubuntu-desktop#1-overview) or [as a VM](https://brb.nci.nih.gov/seqtools/installUbuntu.html). Installing it as a partition can delete all your files if you mess it up, so if you want to be safe, you can use the VM (if you're on macOS you might want to use virtualBox version 5 instead of the latest release to avoid some problems). Again **be sure to install Ubuntu 18.04**, the ISO for it can be [downloaded here](https://releases.ubuntu.com/18.04/). You should spend some time familiarizing yourself with Linux, it is really important for ROS development. If you've never used a terminal before, [this should help you](https://computers.tutsplus.com/tutorials/navigating-the-terminal-a-gentle-introduction--mac-3855).

## ROS Install

Open up a terminal in Ubuntu and run the following commands.

`sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'`

`sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654`

`sudo apt update`

`sudo apt install ros-melodic-desktop-full`

Now you need to open your .bashrc file. Load up your favorite text editor (if you don't have one yet, you should find one), and open the file ~/.bashrc This file has the commands that are run every time you start up your shell, and there's a few you need to get ROS working. Add the following line to your bashrc

```source /opt/ros/melodic/setup.bash```

## Turtlebot install
**TODO AMR GO BACK TO YOUR UBUNTU INSTALL AND PASTE THE NOTES I HAD HERE** (not needed in any of the tutorials yet).
