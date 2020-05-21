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
