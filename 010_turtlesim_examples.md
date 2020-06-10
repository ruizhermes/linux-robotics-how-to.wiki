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