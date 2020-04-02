# ROS Services

- The topic based approach migth consume too much data bandwidth. For example, a robot manipulating object in a static scene, it is not recommended to constantly publish camera data in a topic, even at a low frequencies. There are **no acknowledgements** between the nodes: they are simply pumping around information

- **ROS Services** provide a **request** -- **response** communication
- The **ROS Service** is defined by using **TWO** message types:
    - One for requesting data
    - One for response 


### Where ROS Services are defined in the ROS file system

- The Service messages are define in the messages package as in 
    - \<message-package\>/srv 
    - e.g **hrwros_msgs/srv**

### Utility commands 

```
rosservice list
rosservice call <service-name>  <arguments-req>
```


### Example:

Simple example of ROS service. A service that converts a measurement in metres to feet. 

File located in: `hrwros_msgs/srv/ConvertMetresToFeet.srv` 
```
float64 measurement_metres # Request field
---                        # Demarcation between request and response
float64 measurement_feet   # Response field
bool succes
```

Once this service file has been added, the `CMakeLists.txt` file needs to be modify to include the newly created service. This file is in the `hrwros_msgs/` directory (In our current ROS environment outline directory structure `$HOME/hrwros_ws/src/hrwros/hrwros_msgs/` )

CMakeLists.txt file:

```
## Generate messages in the 'srv' folder
add_service_files(DIRECTORY srv
    FILES
    ConvertMetresToFeet.srv     # Adding newly created file
)

```

Once the `CMakelists.txt` file has been modify, we need to rebuild by using the following command:

```
catkin b
```