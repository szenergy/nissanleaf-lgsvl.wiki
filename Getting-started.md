The *nissanleaf-lgsvl* repository contains two content folders and <i>JSON</i> files:


The folder named *AssetBundles* contains a prebuilt Nissan Leaf model with our sensor configuration included as one mesh. The model was built for <b>LGSVL 2020.06</b>. The <i>NissanLeaf</i> folder contains the Unity vehicle asset created for our Nissan Leaf vehicle. Currently the following <i>JSON</i> files are available: 
<ul>
-NissanLeafSensor</i> Contains all the sensors with correct, not validated parameters. LiDARs might cause the simulation to manifest significant delays. The sensor configuration is intended to be used with ROS bridge. CAN messages will only work with the custom <i>LGSVL</i> executable [releases](https://github.com/szenergy/nissanleaf-lgsvl/releases) . The current LiDAR IP addresses are the following:

- NissanLeafSensor_UDP Contains all the sensors with correct, not validated parameters. It uses UDP for LiDAR sensors, it requires <i>Velodyne</i> ROS driver. All LiDAR types are emulated as Velodyne sensors, but are corrected via parameterization. The sensor configuration is intended to be used with ROS bridge. CAN messages will only work with the custom <i>LGSVL</i> executable (TODO availability)</li>
- NissanLeafSensorROS2 Beta version, complete sensor configuration, intended to be used with ROS2 bridge.</li>
</ul>