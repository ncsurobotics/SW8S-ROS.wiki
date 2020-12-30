# Seawolf 8 Software Install Guide

This setup guide assumes you are running on Ubuntu 18.04 (though 16.04 may still work) 

First, install [ROS Melodic](http://wiki.ros.org/melodic/Installation). You will also need to install dependencies with apt (TODO - figure out rosdep and rosinstall). That can be done with the following command

`sudo apt-get install ros-melodic-mavros ros-melodic-mavros-extras ros-melodic-pid`

Now ROS and its package dependencies are installed

Next we will set up a software-in-the-loop (SITL) simulation of ArduSub, which will emulate the same Pixhawk flight controller used on Seawolf 8

It is important to note that most of the start up scripts assume that all of the following git clones will happen in the same directory. I recommend you have a directory set aside to hold all of the SW8/ROS related repositories, including the Seawolf-8-Software directory. Set the path SW8_SOFTWARE_DIR to point to this path in your bashrc.

Start by cloning ArduPilot
```
git clone https://github.com/ArduPilot/ardupilot
cd ardupilot
git submodule update --init --recursive
```

Go to the newly cloned repository and run some setup scripts and reload your profile

```
Tools/environment_install/install-prereqs-ubuntu.sh -y
. ~/.profile
```

Then it's time to actually build the ardupilot software as a SITL package
```
./waf configure --board sitl
./waf sub
```
you also need to add /ardupilot/Tools/autotest/ to your path, which can be done by adding this to your bash_rc `export PATH="~/ardupilot/Tools/autotest/:$PATH"` though that line will need to be changed if you stored the ardupilot folder elsewhere.

if you are still having issues with getting SITL to run, you may have had an issue with your dependency install script, and the following commands may help:

```
pip3 install PyYAML mavproxy --user
echo "export PATH=$PATH:$HOME/.local/bin" >> ~/.bashrc
```


Now we have to configure Gazebo (The ROS simulation environment) to be able to work with SITL. This guide assumes
you have the full desktop ROS melodic package with gazebo-9


First we need the freebuoyancy plugin, you can get and install it with these commands
```
git clone https://github.com/alexandrechamand/freebuoyancy_gazebo.git
cd freebuoyancy_gazebo
git checkout Update_gazebo9
mkdir build
cd build
cmake ..
make
sudo make install
```

now we need a link between SITL and gazebo which can be installed as a plugin
with these commands
```
git clone https://github.com/alexandrechamand/ardupilot_gazebo.git
cd ardupilot_gazebo
git checkout ardupilot_gazebo9
mkdir build
cd build
cmake ..
make -j4
sudo make install
echo 'source /usr/share/gazebo/setup.sh' >> ~/.bashrc
```


THE NEXT TWO LINES NEED TO BE ADAPTED FOR YOUR PARTICULAR PATHS
```
echo 'export GAZEBO_MODEL_PATH=~/ardupilot_gazebo/models' >> ~/.bashrc
echo 'export GAZEBO_RESOURCE_PATH=~/ardupilot_gazebo/worlds:${GAZEBO_RESOURCE_PATH}' >> ~/.bashrc
source ~/.bashrc
```

Now we will get a simulation environment to test the sub in. Note that by default this simulates the BlueROV, not the BlueROV2 heavy which much more closely matches Seawolf 8.
```
git clone https://github.com/patrickelectric/bluerov_ros_playground
```
