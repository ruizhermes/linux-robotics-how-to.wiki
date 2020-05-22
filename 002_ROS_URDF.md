# URDF Introduction

URDF : Unified Robot Description Format

- Domain-specific modelling language based on XML
- ROS uses the URDF file to describe the layout of the body of the robot (links, joints, colors/appareance)
- Allows to add extra information such as: **joint position limits**, **joint velocity limits**...

### Content 

- Mostly <link> and <joint> elements
- \<link>s: form the robot's structure
- \<joint>s: form the connections between links and set motion constraints

### Joint types:
- Fixed: rigid connection, no motion
- Revolute: support rotation in 1 dimension (along a single axis)
- Continuous: unlimited variant of revolute joints
- Prismatic: support translation in 1 dimension (along a single axis)
- Planar: translation in two dimensions
- Floating: unlimited motion (translation and rotation) in all 6 dimentions

### Standardisation:
- REP 103: [Standard Units of Measure and Coordinate Conventions](https://www.ros.org/reps/rep-0103.html)

- ROS uses a right-handed coordinate system : **X+ (forward)**; **Y+ (left)** then **Z+ (up)**
- ROS uses SI units for everything:
    - Length: meters
    - Angles: radians

### tiny_robot.urdf

```XML
<robot name="tiny_robot">
   <link name="link_1"  />
   <link name="link_2"  />
   <join name="join_1" type="..">
      <parent link="link_1"  />
      <child link="link_2"  />
   </joint>
</robot>
```

- In this example we have 2 links and 1 joint.

- The joint type still needs to be specified: ".." is not a valid joint type and ROS won't know what to do with it.



# Limitations and XACRO

1. Robot description cannot be changed (immutability)
    - Once they have been loaded on the parameter server, they cannot be changed. 

    - Adding a new link or joint to the model of a robot while ROS nodes are running is certainly possible but it's a dangerous thing to do, as here is no standardized way of notifying all consumers of the URDF (so your nodes) of those changes and update all of them in a coherent way.

2. Only tree structures (no loops)

    - It is impossible for joints to have more than a single parent or child. Technically, URDF only supports 'tree structures' or robot body layouts with a single starting point or root and no cycles.

    - While that may not seem like a serious limitation, it can be if you want to model a robot that **for example** has two arms with hands on them and is supposed to grasp boxes. The robot's torso, together with the two arms, hands and the box form a cycle, with the two hands the leafs, meaning that the joints for the box need two parents. As this is not supported such setups cannot be modelled with URDF.

3. No \<sensor>\</sensor> (no sensor models)
    
    - Lack of proper sensor tag

    - Imagine a robot with a camera or a laser scanner. URDF does not have any keywords that allow us to describe the resolution of the camera, what its rate of capture is or whether the laser scanner is a single or dual-return device or what its Field-of-View is.

4. Low reusability of URDFs (composability)


### XACRO

- Helps with the limitations/issues of URDF files

- Xacro supports macroing, which in this context can be explained as programmatic URDF generation.

- It allows you to create stand-alone URDF snippets, called macros, that can be added multiple times to a scene by inserting just the name of the macro.

    - The XACRO system will take this name and replace it -- intelligently -- with the full URDF snippet. So instead of directly copy-and-pasting URDF snippets ourselves, **xacro** can do this for us, and much more efficiently as well, similar to using templates.

- Xacros accept parameters

- There is one downside to XACRO though: a file containing XACRO macros and statements cannot be directly read by URDF parsers. We must first convert the XACRO file to a URDF file with the 'xacro' tool.

- Convert XACRO to URDF file using the following command:
    ```
    $ rosrun xacro xacro /path/to/robot.xacro > robot.urdf
    ```
- The xacro tool will not only convert the file to valid URDF, it also checks whether the structure of the XACRO we've created is legal and complain loudly if that is not the case.

### tiny_robot.xacro (micro snippet) 

```XML
<xacro:macro name="arm" params="parent arm_name">
   <link name="${arm_name}_link_1"  />
   <joint name="${arm_name}_joint_1" type="..">
      <parent link="${parent}"  />
      <child link='${arm_name}_link_1"  />
   </joint>
</xacro:macro>
```

Notice how this macro specifies it requires two parameters: `parent` and `arm_name`. The value of the `arm_name` parameter is used in the `link` and `joint` definition to ensure that names are unique, while the `parent` parameter is used to specify the name of the link this arm should be connected to in the URDF.

To now create a robot with two arms, we can use the following structure:

```XML
...
<link name="torso"  />
...
<xacro:arm parent="torso" arm_name="left"  />
<xacro:arm parent="torso" arm_name="right"  />
```

# Checking URDF Correctnes

To check the correctness of ann URDF file we run the following command:

```
check_urdf robot.urdf
```

This tool only checks the syntax though, so it checks whether we've only used legal combinations of recognized URDF keywords in our files. It cannot check whether you've correctly specified the mass of your robot links, whether the model that we've created makes sense or whether the colors that you've used correspond to what the manufacturer has used.

Example:

`tiny_robot.urdf (with error)`

```XML
<robot name="tiny_robot">
   <link name="link_1" />
   <link name="link_2" />
   <joint name="joint_1" type="continuous">
      <parent link="link_1" />
      <child link="link_3" />
   </joint>
</robot>
```
This URDF snippet has an obvious mistake: the `child` link of `joint_1` is specified as `link_3`, but there is no `link_3` in the URDF. This makes this joint specification incorrect, and we expect that `check_urdf` will detect and confirm this for us.

```
check_urdf tiny_robot.urdf
```
Output:
```
Error: Failed to build tree:
   child link [link_3] of joint [joint_1] not found
Error: Model Parsing the xml failed
```

**Correcting Error:**

```XML
<robot name="tiny_robot">
   <link name="link_1" />
   <link name="link_2" />
   <joint name="joint_1" type="continuous">
      <parent link="link_1" />
      <child link="link_2" />
   </joint>
</robot>
```

output:

```
robot name is: tiny_robot
-------------Successfully Parsed XML-------------
root Link: link_1 has 1 child(ren)
      child(1): link_2
```