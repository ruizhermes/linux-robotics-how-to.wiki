# Launch Files

The idea is to groud different **ros nodes** we would like to start in one file. This file is the `launch.xml` file. 

Once the file is created it can be executed with the fallowing ROS command:

```
roslaunch <package-name>_<file-name>.launch
```

The **launch file** allows to pass: 
- arguments 
- node specific parameters
- namespaces
- and many other possibilities 

It is also possible to include launch files from different packages in one launch file.

Location of the `roslaunch` files is in the `launch/` folder withing the a ROS package (e.g `/hrwros_week1/launch`) where `hrwros_week1/` is the ROS package.  

**Naming convention**: `<package-name>_<file_name>.launch`

**example**: `hrwros_week1_servers.launch`, where `hrwros_week1` is the package name and `servers` is the launch file name. 

#### ROS launch file example

**hrwros_week1_servers.launch**
```xml
<?xml version="1.0"?>
<launch>
    <!--Argument to the launch file-->
    <arg name="counter_delay_parameter" default="1.0"/>

    <!--Start the metres_to_feet service server ROS node-->
    <node name="metres_to_feet" pkg="hrwros_week1" type-"metres_to_feet_server.py" output="screen"/>

    <!--Start the action server ROS node-->
    <node name="counter_with_delay" pkg-"hrwros_week1" type="counter_with_delay_as.py" output="screen">
        <param name="counter_delay" type="double" value="$(arg counter_delay_parameter)"/>
    </node>
</launch>
```