## ROS Nodes

A ROS node is a data or information processing software unit. All functional requirements for a ROS application will be implemented as ROS nodes. 

## ROS Topics

- Is an entity used to transport information between nodes. 
- The information is organized as a **data structure**
- A topic is identified by a **name** and a **type**
    - The type could be **standard type** or **custom type**



In a real application there are a lot of Nodes and Topics. Hence we need to figure/find out which nodes are **talking to each other**? What topics are being passed around **between the nodes** 

## Basic Inspection Commands

**Setup ROS environment**
```
source <path-to-ROS-workspace>/devel/setup.bash
```

```
rosnode list
rqt_graph
rosnode info <node_name>
```

## Understand what data is being exchange between the nodes 
Use the following commands

| command | Description |
|---------|-------------|
|rostopic list | list all topics that are being exchanged between nodes |
|rostopic info <topic_name> | prints information regarding the data structure used to store the information in the specific topic |
|rostopic echo <topic_name> | Prints the contenct of the specific topic | 

### Simple Publisher Node ( Transmitter )

```python
import rospy
from std_msgs.msg import String # this is imported so we can publish a message of this type

def simplePublisher():

    # define a Publisher object pass (<topic-name>, <topic-type>)
    simple_publisher = rospy.Publisher('topic_1', String, queue_size = 10)
    
    # Create the node pass (<node-name>) 
    rospy.init_node('node_1', anonymous=False)
    rate = rospy.Rate(10)

    # The string to be published on the topic
    topic1_content = "Welcome to Hello (Real) World with ROS!!!"

    # After declaring the publisher placeholder, we fill and publish the content
    while not rospy.is_shutdown():
        simple_publisher.publish(topic1_content)
        rate.sleep()

if __name__ == '__main__':
    try:
        simplePublisher()
    except rospy.ROSInterruptException:
        pass
```

### Simple Sunscriber Node ( Listener )

Whenever information on a topic is refreshed, a subscriber node uses a **topic callback function** to processed the received information. 

```python
import rospy
from std_msgs.msg import String

# Topic callback function. the 'data' argument corresponds to the data structure
# of the topic to which the node subscribes to. 
def stringListenerCallback(data):
    rospy.loginfo('%s', data.data)

def stringListener():

    # In ROS, nodes are uniquely named. If two nodes with the same
    # name are launched, the previous one is kicked off. The
    # anonymous=True flag means that rospy will choose a unique
    # name for our 'stringListener' node so that multiple listeners can
    # run simultaneously.
    rospy.init_node('node_2', anonymous=False)

    # We subscribte to the topic. We pass the argument 
    # <topic-name> and <topic-type> to which we subscribe
    rospy.Subscriber('topic_1', String, stringListenerCallback)

    # spin() simply keeps python from exiting until this node is stopped
    rospy.spin()

if __name__ == '__main__':
    stringListener()
```


## Derived Message Types in ROS

| Message | Description |
| :- | :- |
|Point | To exchange information about a point for example a point in 3D. The data x, y, z are of type **float** <br /> float x <br /> float y <br /> float y |
| Pose | Contains **Position** (x, y, z) and **Orientation** (x, y, z, w). |
| PointStamped | This is useful when objects are moving. Has <br /> - time stamp <br /> - string reference_frame (x, y, z)  | 

## Creating Message Types (Own)

- Defined in the **message files** of the ROS application.
- located in **<ros_package_name>/msg** with **<New_Message_Type>.msg** as the file name. 

#### Example: Creating own Sensor Information Message Type

Requirements:
- A **ROS message type** for interfacing with distance sensor
- a **string** for name of manufacturer
- an **unsigned integer** for sensor part number

**SensorInformation.msg**
```
sensor_msgs/Range sensor_data  # this is provided by ROS 
string maker_name
uint32 part_number
```

## ROS supported sensor message types

To find out wich sensor message types are supported by ros use the following command:

```
rosmsg show sensor_msg/  
```

To find detailed information about the sensor type simply use the command

```
rosmsg show sensor_msg/<Hit TAB key>
```

example:
```
rosmsg show sensor_msg/Range
```

output:

```
uint8 ULTRASOUND=0
uint8 INFRARED=1
std_msgs/Header header
    uint32 seq
    time stamp
    string frame_id
uint8 radiation_type
float32 field_of_view
float32 min_range
float32 max_range
float32 range
```

To display what the specific variable mean type

```
rosmsg show sensor_msg/Range -r 
```

To find out more about other common messages supported in ROS go to the wiki page [common_msgs](https://wiki.ros.org/common_msgs)


## Adding the new Message type to CMakeLists.txt file

Once the new message type has been created (e.g. `SensorInformation.msg`), it is added to the `CMakeLists.txt` that is in the `msg` directory. 

Section to modify:

```
## Generate messages in the 'msg' folder
  1 add_message_files(DIRECTORY msg
  2   FILES
  3   ObjectDetection.msg
  4   TargetToolPoses.msg
  5   RobotTrajectories.msg
  6   SensorInformation.msg  # <--- New Message Type added 
  7 )

```

Then the `catkin` command is run to generate the new message types. 