# Seawolf 8 Software Install Guide

This setup guide assumes you are running on Ubuntu 18.04 (though 16.04 may still work) 

First, install [ROS Melodic](http://wiki.ros.org/melodic/Installation). You will also need to install dependencies with apt (TODO - figure out rosdep and rosinstall). That can be done with the following command

`poop`

First thing to setup is a SITL build of ardupilot

start by cloning ardupilot
```
git clone https://github.com/ArduPilot/ardupilot
cd ardupilot
git submodule update --init --recursive
```

Go to the newly cloned repo and run some setup scripts and reload your profile

```
Tools/environment_install/install-prereqs-ubuntu.sh -y
. ~/.profile
```

Then its time to actually build the ardupilot software as a SITL package
```
./waf configure --board sitl
./waf sub
```
now we have to configure gazebo to be able to work with SITL. This guide assumes
you have the full desktop ROS melodic package with gazebo-9


first we need freebuoyancy plugin, you can get and install it with these commands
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
THE NEXT TWO LINES NEED TO BE ADAPTED FOR YOUR PARTICULAR PATHS
```
echo 'export GAZEBO_MODEL_PATH=~/ardupilot_gazebo/models' >> ~/.bashrc
echo 'export GAZEBO_RESOURCE_PATH=~/ardupilot_gazebo/worlds:${GAZEBO_RESOURCE_PATH}' >> ~/.bashrc
source ~/.bashrc
```

ok now we need a world to test the sub in, this can be acquired like this
```
git clone https://github.com/patrickelectric/bluerov_ros_playground
```

ok now everything is setup on your computer (assuming you have mavros and ROS installed). 
Also running ROS and gazebo and SITL requires opening a lot of terminals at once, I recommend you learn how to use screen or tmux to manage this more easily.

Here’s how you would start up the simulator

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
