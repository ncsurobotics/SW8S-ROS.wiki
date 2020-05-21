# Seawolf 8 Software Setup Guide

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
