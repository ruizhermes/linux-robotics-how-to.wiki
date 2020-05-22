## Create Own Messages

ROS Message Structure

```
package_name/message_type

type1 field1
type2 field2
```

example:

```
std_msgs/String
geometry_msgs/Twist
```

## Steps To Create a New ROS Message

- Create a `msg` folder in your package
- Create a `message file` with extension `.msg`
- Edit the message file by adding the elements (one per line)
- Update the dependencies
    - in `package.xml`
    - in `CMakeLists.txt`


- Compile the package using `catkin_make`
- Make sure the message is created using `rosmsg show`

for reference about message files read the [ROS Message](http://wiki.ros.org/msg) section


### Example:
- Create a Sensor Message Type `IoTSensor.msg` with the following properties:

    ```
    id
    name
    temperature
    humidity
    ```


![Sensor Message](/images/creating_own_message_01.png)



### Modifying the package.xml

Once the custom `message` file has been created in the `package_name/msg/` directory, modify the `package.xml` file:

1. Make sure there is a `message generation` **build dependecy** and `message runtime` in **execution dependecy**, which are important to generate the messages in ROS

```xml
    <build_depend>message_generation</build_depend>
    <exec_depend>message_runtime</exec_depend>
```

### Update Dependencies in CMakeLists.txt 

- in the `find_packege(...)` section needs to be updated by adding the `message_generation`

    ```
    find_package(catkin REQUIRED COMPONENTS
    ....
    ....
    ....
    message_generation
    )
    ```
- Un-comment the `add_message_file()` and add the newly created message file. In our case `IoTSensor.msg`. This is responsible to adding the file to the ROS ecosystem

    ```
    ## Generate messages in the 'msg' folder
    add_message_files(
    FILES
    Message1.msg
    IoTSensor.msg
    )
    ```
- In the `catkin_package()` we need to add the dependency `message_runtime`

    ```
    catkin_package(
    #  INCLUDE_DIRS include
    #  LIBRARIES ros_basics_tutorials
    CATKIN_DEPENDS roscpp rospy std_msgs message_runtime
    #  DEPENDS system_lib
    )
    ```

- Finally, make sure that in `generate_messages()` section, the `std_msgs` is activated (remove comments)

    ```
    generate_messages(
       DEPENDENCIES
       std_msgs
     )

    ```

- Compile the package so that the message is generated
    - got to the `catkin workspace` (`catkin_ws`)
    - compile with `catkin_make`

### Check if message is generated correctly

To check that newly created message was generated correctly run the following **ROS message command**: ( In this example we created the `IoTSensor.msg`)

```
    rosmsg show IoTSensor
```
Output:
   
```
    [ros_basics_tutorials/IoTSensor]:
    int32 id
    string name
    float32 temperature
    float32 humidity
```

