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
from std_msgs.msg import String

def simplePublisher():
    simple_publisher = rospy.Publisher('topic_1', String, queue_size = 10)
    rospy.init_node('node_1', anonymous=False)
    rate = rospy.Rate(1)

    # The string to be published on the topic
    topic1_content = "Welcome to Hello (Real) World with ROS!!!"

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

```python
import rospy
from std_msgs.msg import String

# Topic callback function.
def stringListenerCallback(data):
    rospy.loginfo('%s', data.data)

def stringListener():

    # In ROS, nodes are uniquely named. If two nodes with the same
    # name are launched, the previous one is kicked off. The
    # anonymous=True flag means that rospy will choose a unique
    # name for our 'stringListener' node so that multiple listeners can
    # run simultaneously.
    rospy.init_node('node_2', anonymous=False)

    rospy.Subscriber('topic_1', String, stringListenerCallback)

    # spin() simply keeps python from exiting until this node is stopped
    rospy.spin()

if __name__ == '__main__':
    stringListener()
```


## Message Types

| Message | Description |
| :- | :- |
|Point | To exchange information about a point for example a point in 3D. The data x, y, z are of type **float** <br /> float x <br /> float y <br /> float y |
| Pose | Contains **Position** (x, y, z) and **Orientation** (x, y, z, w). |
| PointStamped | This is useful when objects are moving. Has <br /> - time stamp <br /> - string reference_frame (x, y, z)  | 

## Creating Message Types (Own)

- Defined in the **message files** of the ROS application.
- located in **<ros_package_name>/msg** with **<New_Message_Type>.msg** as the file name. 

## ROS supported sensor message types

To find out wich sensor message types are supported by ros use the following command:

```
rosmsg show sensor_msg/  
```

To find detailed information about the sensor type simply use the command

```
rosmsg show sensor_msg/<Hit TAB key>

e.g 
rosmsg show sensor_msg/Range

// to display what the specific variable mean type

rosmsg show sensor_msg/Range -r 
```

To find out more about other common messages supported in ROS go to the wiki page [common_msgs](https://wiki.ros.org/common_msgs)