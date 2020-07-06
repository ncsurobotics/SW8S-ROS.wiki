These are following ROS topics used in this repository, and here are their differences between real pixhawk values and SITL values.

* mavros/global_position/rel_alt
  * Behave the same under most circumstances, initializing a zero point for this is a bit easier in the sim (where the bot spawns at level 0), than in real life pool sim

* mavros/global_position/compass_hdg
   * Identical on both systems

* mavros/imu/data
   * Behaves wildly different between sim and reality. Reports (as far as I can tell) accurate orientation and acceleration data on real hardware (z acceleration is very close to 9.8). Velocity data seems a bit dubious to me, but also I was only eyeballing the numbers. Maybe best not to rely too heavily on the velocity readings. In SITL its wildly inconsistent between setups. In some it reports back no data (all 0's), others it works perfectly fine, others it reports incorrect data (based on how the model looks in gazebo and compass data).

* mavros/local_position/velocity
   * never published on real hardware, results may vary on SITL.

* mavros/local_position/pose
   * on real hardware position data drifts VERY quickly, not very useful, avoid if you can. in SITL its pretty accurate.

