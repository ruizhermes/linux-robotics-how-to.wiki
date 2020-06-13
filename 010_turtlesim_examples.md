# Turtle Simulation Examples 

## 1. Move Turtle in Straight Line 

In this example we explore how to implement a **move command** sent to the turtle to move in a **straight line**. 

Prior to writing the code that makes the robot move in a straight line (forward or backward), we need to perform the following steps:

1. run the turtle simulation
    ```
    rosrun turtlesim turtlesim_node 
    ```
    you should get a window like the image like the one shown below.

    ![turtlesim](images/turtlesim_examples/turtlesim_001.png)

2. Find the topic that moves the robot (turtle from ROS)
    ```
    rostopic list
    ```
3. Find the message type
    ```
    rostopic info /turtle1/cmd_vel
    ```
4. Inspect the content of the message type
    ```
    rosmsg info geometry_msgs/Twist
    ```

In this example we are using the ROS `turtle robot`, yet this could be applied to any other mobile robot. 


### C++ Code

The code to make the turtle move in a straight line is the following. Also located [here](https://github.com/ruizhermes/linux-robotics-how-to/tree/master/CPP_code/turtlesim_manipulation/turtlesim_move_forward_backward/src)

The code is self explanatory and has comments 

```c++
#include "ros/ros.h"
#include "geometry_msgs/Twist.h"

// 3. Global publisher
ros::Publisher vel_cmd_publisher;

/*
    The turtle simulation is moved using the topic 
        /turtle1/cmd_vel
    
    The velocity/movement command is send via the message
        /geometry_msgs/Twist 
*/
void move(double speed, double distance, bool isForward);

int main(int argc, char **argv){

    double speed;
    double distance;
    bool isForward;

    // 1. Initialize the node to 'turtle_move_fb' 
    // f : forward ; b: backwards
    ros::init(argc, argv, "turtle_move_fb");

    // 2. create a node handle 
    ros::NodeHandle nh;

    // 3. Create a global publisher object (outside main() )
    //    and publish to the topic /turtle1/cmd_vel

    vel_cmd_publisher = nh.advertise<geometry_msgs::Twist>("/turtle1/cmd_vel", 10);
   

    std::cout << "enter speed: ";
    std::cin >> speed;
    std::cout << "enter distance (0 - 5): ";
    std::cin >> distance;
    std::cout << "forward or backward (1, 0): ";
    std::cin >> isForward;

    // 4. Create the move() function and test
    move(speed, distance, isForward);
    
    return 0;

}

/*
    Distance traveled is calculated by the following formula:
        distance = speed * time
    where time is:
        time = (t1 - t0)
*/
void move(double speed, double distance, bool isForward){

    geometry_msgs::Twist vel_cmd_msg;

    if(isForward){
        vel_cmd_msg.linear.x = abs(speed);
    }
    else{
        vel_cmd_msg.linear.x = -abs(speed);
    }
    
    // Everything else is set to 0 because we are
    // only moving in a straight line  and not rotation
    vel_cmd_msg.linear.y = 0.0;
    vel_cmd_msg.linear.z = 0.0;
    
    vel_cmd_msg.angular.x = 0;
    vel_cmd_msg.angular.y = 0;
    vel_cmd_msg.angular.z = 0;

    double t0 = ros::Time::now().toSec();
    double current_distance  = 0;  //current distance traveled by the robot
    ros::Rate loop_rate(10);

    // we need to continously advertize until the robot
    // reached the desired distance.

    do{

        vel_cmd_publisher.publish(vel_cmd_msg);
        double t1 = ros::Time::now().toSec();
        current_distance = speed * (t1 - t0);

        ros::spinOnce();
        loop_rate.sleep();

    }while(current_distance < distance);

    // once the loop is over (robot reache the desired distance) 
    // we need to set the vel in x-direction back to 0 and send the
    // command to the robot

    vel_cmd_msg.linear.x = 0.0;
    vel_cmd_publisher.publish(vel_cmd_msg);

}
```

## 2. Rotate Turtle robot Right or Left

- This example rotates the turtle robot either right or left a desired angel from its current angle position. 
- Similar to the straight line problem, the topic used is '/turtle1/cmd_vel' and the message type is 'geometry_msgs/Twist`
- The basic approach implemented in this example can be used for any other mobile robot. 

### C++ Code 

```c++
/*
    This program will make the turtle robot rotate a given angle:
        - Counter-clockwise
        - Clockwise
    
    Since we need to send a command to the robot, the program is a
    publisher to a topic via the geometry_msgs/Twist message type.
*/

#include "ros/ros.h"
#include "geometry_msgs/Twist.h"

using namespace std;

const double PI = 3.14159265359;

// Global publisher object
ros::Publisher rotate_cmd_publisher;


void rotate(double angular_speed, double desired_angle, bool clockwise);
double degree2radians(double angle_in_degree);


int main(int argc, char **argv){

    double angular_speed;
    double angle;
    bool clockwise;

    // 1. Initialize the node
    ros::init(argc, argv, "turtle_rotate_left_right");

    // 2. ROS handle object 
    ros::NodeHandle nh;

    // 3. Publish 
    rotate_cmd_publisher = nh.advertise<geometry_msgs::Twist>("/turtle1/cmd_vel", 10);

    cout << "enter angular velocity: ";
    cin >> angular_speed;
    cout << "enter desired angle: ";
    cin >> angle;
    cout << "Clockwise? (0/1): ";
    cin >> clockwise;

    // 4. create and test rotate() function 
    rotate(degree2radians(angular_speed), degree2radians(angle), clockwise);

    return 0;
}

void rotate(double angular_speed, double desired_angle, bool clockwise){
    
    // 1. Create a Twist message object
    geometry_msgs::Twist rotation_msg;

    // 2. Since we are rotating no linear movement so set to 0
    rotation_msg.linear.x = 0;
    rotation_msg.linear.y = 0;
    rotation_msg.linear.z = 0;

    // 3. we are rotating along the Z axis so set x and y axis to 0
    rotation_msg.angular.x = 0;
    rotation_msg.angular.y = 0;


    if(clockwise){
        rotation_msg.angular.z = -abs(angular_speed);
    }
    else{
        rotation_msg.angular.z = abs(angular_speed);
    }

    double current_angle = 0.0;
    double t0 = ros::Time::now().toSec();
    ros::Rate loop_rate(10);
    
    // loop to constantly publish until the desired angle is
    // reached
    do{
        rotate_cmd_publisher.publish(rotation_msg);
        double t1 = ros::Time::now().toSec();
        current_angle = angular_speed * (t1 - t0);
        ros::spinOnce();
        loop_rate.sleep();
    }while(current_angle < desired_angle);

    // set angular z axis to 0 and publish so that the 
    // robot stops rotating.
    rotation_msg.angular.z = 0.0;
    rotate_cmd_publisher.publish(rotation_msg);
}


// simple function to convert degree to radians
double degree2radians(double angle_in_degree){
    return angle_in_degree * PI / 180;
}
```


## 3. Sending Robot to a Goal Point

- In this example the robot is sent to a given **goal point (x, y)**. Also it is assumed that there is a distance tolerance to the goal point. This distance tolerance threshold means that the robot will be a little be off from the truth goal point. 

- In order to implement this simple task, a proportional controller will be used. 

- The equations implemented in this task are the following:

#### Robot Goal Point Equations:

**Distance:**

<img  src="https://latex.codecogs.com/svg.latex?\large&space;d&space;=&space;\sqrt{(x_g&space;-&space;x_r)^2&space;&plus;&space;(y_g&space;-&space;y_r)^2&space;}" title="\large d = \sqrt{(x_g - x_r)^2 + (y_g - y_r)^2 }" />

<br />
<br />

**Linear Velocity Controller:**

<img src="https://latex.codecogs.com/svg.latex?\large&space;v&space;=&space;K_v&space;(\sqrt{(x_g&space;-&space;x_r)^2&space;&plus;&space;(y_g&space;-&space;y_r)^2})&space;=&space;K_v&space;*&space;d" title="\large v = K_v (\sqrt{(x_g - x_r)^2 + (y_g - y_r)^2}) = K_v * d" />

<br />
<br />

**Steering Angle**

<img src="https://latex.codecogs.com/svg.latex?\large&space;\theta_{steering}&space;=&space;atan2&space;\left(&space;\frac{y_g&space;-&space;y_r}{x_g&space;-&space;x_r}&space;\right)" title="\large \theta_{steering} = atan2 \left( \frac{y_g - y_r}{x_g - x_r} \right)" />

<br />
<br />

**Steering Angle Controller:**

<img src="https://latex.codecogs.com/svg.latex?\large&space;\gamma&space;=&space;K_h&space;\left(&space;\theta_g&space;\circleddash&space;\theta_r&space;\right&space;)&space;,\;&space;\;&space;K_h&space;>&space;0" title="\large \gamma = K_h \left( \theta_g \circleddash \theta_r \right ) ,\; \; K_h > 0" />


<br />
<br />
Where <img src="https://latex.codecogs.com/gif.latex?K_h" title="K_h" /> and <img src="https://latex.codecogs.com/svg.latex?K_v" title="K_v" /> are the controller gains


#### Code 

```c++
/*
    More complete example: 
        
        The attempt of this code is to give the robot coordinate 
        destination (x, y) and the robot should go to that 
        new pose.   
*/

#include "ros/ros.h"
#include "geometry_msgs/Twist.h"
#include "turtlesim/Pose.h"

using namespace std;
const double PI = 3.14159265359;

ros::Publisher vel_publisher;
ros::Subscriber pose_subscriber;
turtlesim::Pose turtlesim_current_pose;


double setDesireOrientation(double desired_angle_radians);
void poseCallback(const turtlesim::Pose::ConstPtr &pose_message);
void rotate(double angular_speed, double angle, bool clockwise);
double degree2radians(double angle_in_degree);
void move(double speed, double distance, bool isForward);
void moveGoal(turtlesim::Pose goal_pose, double distance_tolerance);
double getDistance(double x1, double y1, double x2, double y2);


int main(int argc, char **argv){

    ros::init(argc, argv, "robot_goal");
    ros::NodeHandle nh;

    vel_publisher = nh.advertise<geometry_msgs::Twist>("/turtle1/cmd_vel", 10);
    pose_subscriber = nh.subscribe("/turtle1/pose", 10, poseCallback);
    
    ros::Rate loop_rate(0.5);

    turtlesim::Pose goal_pose;

    goal_pose.x = 10;
    goal_pose.y = 2;
    goal_pose.theta = 45;

    moveGoal(goal_pose, 0.01);
    setDesireOrientation(45);
    loop_rate.sleep();

    ros::spin();

    return 0;
}


void moveGoal(turtlesim::Pose goal_pose, double distance_tolerance){

    geometry_msgs::Twist vel_to_goal_msg;

    ros::Rate loop_rate(10);

    do
    {
        vel_to_goal_msg.linear.x = 1.5 * getDistance(turtlesim_current_pose.x, turtlesim_current_pose.y, 
                                                     goal_pose.x, goal_pose.y);
        vel_to_goal_msg.linear.y = 0;
        vel_to_goal_msg.linear.z = 0;

        vel_to_goal_msg.angular.x = 0;
        vel_to_goal_msg.angular.y = 0;
        vel_to_goal_msg.angular.z = 4*(atan2(goal_pose.y - turtlesim_current_pose.y, goal_pose.x-turtlesim_current_pose.x) - turtlesim_current_pose.theta);

        vel_publisher.publish(vel_to_goal_msg);
       
        ros::spinOnce();
        loop_rate.sleep();

    } while (getDistance(turtlesim_current_pose.x, turtlesim_current_pose.y, goal_pose.x, goal_pose.y)> distance_tolerance);
    
    cout << "Goal has been reached" << endl;

    vel_to_goal_msg.linear.x = 0;
    vel_to_goal_msg.angular.z = 0;
    vel_publisher.publish(vel_to_goal_msg);

}

double getDistance(double x1, double y1, double x2, double y2){
    return sqrt(pow((x1-x2), 2) + pow((y1-y2), 2) );
}


void poseCallback(const turtlesim::Pose::ConstPtr &pose_message){
    turtlesim_current_pose.x = pose_message->x;
    turtlesim_current_pose.y = pose_message->y;
    turtlesim_current_pose.theta = pose_message->theta;

}

double setDesireOrientation(double desired_angle_degree){

    double angular_speed = 10    // 10 degree per second 
    double desired_angle_radians = degree2radians(desired_angle_degree);
    double relative_angle_radians = desired_angle_radians - turtlesim_current_pose.theta;
    bool clockwise = ((relative_angle_radians < 0)?true:false);
    
    rotate(abs(degree2radians(angular_speed)), abs(relative_angle_radians), clockwise);

}

void rotate(double angular_speed, double relative_angle, bool clockwise){
    
    geometry_msgs::Twist rotation_msg;

    rotation_msg.linear.x = 0;
    rotation_msg.linear.y = 0;
    rotation_msg.linear.z = 0;

    rotation_msg.angular.x = 0;
    rotation_msg.angular.y = 0;

    if(clockwise){
        rotation_msg.angular.z = -abs(angular_speed);
    }
    else{
        rotation_msg.angular.z = abs(angular_speed);
    }

    double current_angle = 0.0;
    double t0 = ros::Time::now().toSec();
    ros::Rate loop_rate(10);
    
    do{
        vel_publisher.publish(rotation_msg);
        double t1 = ros::Time::now().toSec();
        current_angle = angular_speed * (t1 - t0);
        ros::spinOnce();
        loop_rate.sleep();
    }while(current_angle < relative_angle);

    rotation_msg.angular.z = 0.0;
    vel_publisher.publish(rotation_msg);

}


void move(double speed, double distance, bool isForward){

    geometry_msgs::Twist vel_msg;

    if(isForward){
        vel_msg.linear.x = abs(speed);
    }
    else{
        vel_msg.linear.x = -abs(speed);
    }
    vel_msg.linear.y = 0.0;
    vel_msg.linear.z = 0.0;

    vel_msg.angular.x = 0;
    vel_msg.angular.y = 0;
    vel_msg.angular.z = 0;

    /*
        t0: current time 
        loop
            publish velocity
            estimate the current_distance = speed * (t1-t0)
            current_distance_moved_by_robot <= distance
    */

   double t0 = ros::Time::now().toSec();
   double current_distance = 0;
   ros::Rate loop_rate(10);

    do{
        vel_publisher.publish(vel_msg);
        double t1 = ros::Time::now().toSec();
        current_distance = speed * (t1 - t0);
        ros::spinOnce();
        loop_rate.sleep();

    }while(current_distance < distance);

    // once out of the loop set vel to 0, otherwise it will keep publishing
    vel_msg.linear.x = 0.0;
    vel_publisher.publish(vel_msg);
}

double degree2radians(double angle_in_degree){
    return angle_in_degree * PI / 180;
}
```
<br />

## 4. Making the Robot move in Square Path

- Having developed the above functions for go to a goal, rotate and desired angle; we can use them to make the robot navigate in a square pattern. 

- First, the robot will go to a desired position then it will rotate to 0 degrees and follow a straight line, then will be rotated 90 degrees and follow a straight line, repeating this pattern multiple times. 

- This example is a simple one to grasp the concepts of moving the robot around. There are better implementations, but they will not be cover here.


### Function Code

- Since we are re-using the code already developed, only move in a square function will be shown here. For full code go [here](https://github.com/ruizhermes/linux-robotics-how-to/tree/master/CPP_code/turtlesim_manipulation/003_turtlesim_go_to_goal).


```c++
void moveInSquare(){

    ros::Rate loop(10);
    turtlesim::Pose robot_pose;
    
    // cammanding the robot to go to a specific location (x0, y0)
    robot_pose.x = 1;
    robot_pose.y = 1;
    robot_pose.theta = 0;
    double distance_tolerance = 0.01;

    moveGoal(robot_pose, distance_tolerance);
    loop.sleep();
    
    // Putting the robot to a desired orientation
    // in degrees
    setDesireOrientation(0);
    loop.sleep();

    // now we can instruct the robot to move in straight line
    // to a desired location using the function move()

    move(2, 9, true);
    loop.sleep();
    setDesireOrientation(90);
    loop.sleep();

    move(2, 9, true );
    loop.sleep();
    setDesireOrientation(180);

    move(2,9, true);
    loop.sleep();
    setDesireOrientation(270);

    move(2, 9, true);
    loop.sleep();
    setDesireOrientation(0);
    
}
```
The outcome of implementing this function should look something like the following image.

![turtlesim square](images/turtlesim_examples/turtlesim_square_001.png)

