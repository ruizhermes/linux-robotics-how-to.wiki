# ROS Services

- The topic based approach migth consume too much data bandwidth. For example, a robot manipulating object in a static scene, it is not recommended to constantly publish camera data in a topic, even at a low frequencies. There are **no acknowledgements** between the nodes: they are simply pumping around information

- **ROS Services** provide a **request** -- **response** communication
- The **ROS Service** is defined by using **TWO** message types:

    - One for requesting data - **ROS Client**
        - The node that will consume the service (interpret the response)
        - send a request to the server

    - One for response  - **ROS Server**
        - The node that will provide the service 

- We use ROS Services when we would like a specific action to be implemented by the robot. 
    - **Example**: 
        
        Implementing path planning from point A to point B. In this case we send 
        a request to the **planner** which acts as a **service**. In our case we send to the planner point A and point B, and it will perform computations to find a path. Once the path has been defined, it is sent back to the **client**
    
- **IMPORTANT**:
    - ROS service blocks program flow
    - ROS services are useful for designing sequential behaviours

## Where ROS Services are defined in the ROS file system

- The Service messages are define in the messages package as in 

    - catkin_ws/package_name/srv 
    

## Steps to Create a Client/Server ROS Service

1. Define the service message (service file)
    - This defines what data will be sent in the request and what data will be sent in the respoinse

2. Create ROS Service node. 

3. Create ROS Client node.

4. Execute the service.

5. Consume/Interpret the service by the client. 

## Utility commands 

```
rosservice list
rosservice call <service-name>  <arguments-req>
```


### Example:

### Create the SRV file 
Simple example of ROS service. A service that adds 2 integers. The client sent a request with the values of the 2 integers and the server response with the sum of the two integers

File located in: `catkin_ws/package_name/srv/AddTwoInts.srv` 

```python
int64 a     # Request field
int64 b 
---         # Demarcation between request and response
int64 sum   # Response field

```

Once this service file has been added, the `CMakeLists.txt` file needs to be modify to include the newly created service. This file is in the `srv/` directory (In our current ROS environment outline directory structure `~/catkin_ws/src/package_name/srv/` )
### Modify the package.xml file

**package.xml** file:

Add the following dependencies in the file

```xml
<build_depend>message_generation</build_depend>
<exec_depend>message_runtime</exec_depend>
```
If `message_generation` is not added the request and response messages will NOT be generated. 

### Modify the CMakeLists.txt file 

**CMakeLists.txt** file:

- Add `message_generation` to `find_package()` list:

```
find_package(catkin REQUIRED COMPONENTS
  roscpp
  rospy
  std_msgs
  message_generation   #added 
)
```


- Add `AddTwoInts.srv` file to `add_service_files()` to the list
```
## Generate messages in the 'srv' folder
add_service_files(DIRECTORY srv
    FILES
    AddTwoInts.srv     # Adding newly created file
)

```

- Once the `CMakelists.txt` file has been modify, we need to compile to generate the service messages. Go to the `catkin_ws` directory and compile

```
catkin_make
```

To check the content of the newly created "service file" we use any of the following ROS commands

```
$ rossrv show AddTwoInts
$ rossrv show service_essentials/AddTwoInts -r
```

**NOTE**:

- Remember that after compiling the libraries needed for coding are located in the `catkin_ws/devel/include/new_message_generate_directory/`. 
- Usually there are 3 files generated
    - For example:
   ```
    AddTwoInts.h
    AddTwoIntsRequest.h
    AddTwoIntsResponse.h
   ``` 

### ROS Service - code Nomenclature

- **service server** ROS node advertises a ROS service and will be available for all other ROS nodes 

- **service client** ROS node calls a ROS service
    - sends a request message to the "**service-server**" once the service is available. 