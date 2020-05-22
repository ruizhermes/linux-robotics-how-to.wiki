# ROS Actions 

Sometimes blocking executions might not be desirable.
#### Nomenclature

- **Action server**: A ROS node that advertises an action, so that other nodes can request action goals to be processed.

- **Action client**: A ROS node that sends goal requests to the action server.

**ROS actions** allow non-blocking executions. ROS actions gives us the opportunity to implement/execute multiple things at the same time. They are a **generilized request-response system**. _Actions_ are defined by three message types:

1. A **goal** (request)
2. The **result** (response)
3. **Feedback** - provides a continous feedback related to processing the goal request. 


#### Commands to interact with ACTIONS

```
Generate action messages manually: 
$ rosrun actionlib_msgs genaction.py <path_to_action_file>

Show the contents of an action message: 
$ rosmsg show <stack_name>_msgs/<ActionMessage>
```

#### Functions available to process REQUESTS
| | |
|---|---|
| `goalCallback` function | Process a goal request - runs the computations after receiving and action-goal request|
| Goal Status | ACTIVE, SUCCEEDED, ABORTED |


#### General Structure of Action File

Example:

**Requirement**  : Counter with a 1s delay between each increment.

**Goal message**: Number to count up to (uint32)

**Result message**: A status message (string)

**Feedback message**: The number of counts completed (uint32)


```
uint32 num_counts           # Goal field
---                         # Separator
string result_message       # Result field
---                         # Separator
uint32 counts_elapsed       # Feedback field
```

## Using the Newly created Action

### Updating the CMakeLists.txt and package.xml files

- Once the **action file** is created we need to update the `CMakeLists.txt` file located in the `project_package/message-directory`. 
    - for example the `CMakeLists.txt` file located in `hrwros_ws/src/hrwros/hrwros_msgs`  

- In the `CMakeList.txt` file update the following items:
    
    ```
    ## Generate messages in the 'action' folder
    add_action_files(DIRECTORY action
    FILES
    CounterWithDelay.action    #<----- New action added 
   )

   # add the actionlib and actionlib_msgs to `find_package` to provide all ROS Action functionality

   find_package(catkin REQUIRED COMPONENTS roscpp geometry_msgs std_msgs trajectory_msgs message_generation moveit_msgs actionlib actionlib_msgs)

    ## Generate added messages and services with any dependencies listed here
  generate_messages(
    DEPENDENCIES
    std_msgs
    geometry_msgs
    trajectory_msgs
    moveit_msgs
    actionlib_msgs ## <---- newly added when created an action
  )

    ###################################
    ## catkin specific configuration ##
    ###################################
    ## adding `actionlib_msgs`
   
    catkin_package(
     CATKIN_DEPENDS  message_runtime roscpp geometry_msgs std_msgs trajectory_msgs moveit_msgs actionlib_msgs
    )
  
    ```

- Then the `package.xml` file is updated as well with the following lines 

    ```
    <depend>actionlib</depend>
    <depend>actionlib_msgs</depend>
    ```

- Finally we run the `catkin b` command

### Implementing the Actions 


#### Where the Action Files are saved in the system

The ROS action definitions reside in the Package where project specific messages are defined. 

example `~/hrwros_msgs/action` directory