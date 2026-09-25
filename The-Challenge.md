This page assumes you've done the setup in [Software Start Here](https://github.com/ubc-subbots/steelhead/wiki/Software-Start-Here) and the instructions in the main repo README.md, and as such have a working ROS2 and Gazebo setup in front of you. It's meant to be an interactive tutorial to get your feet wet in our repo. We also assume that you know the basics of ROS2, such as what a topic or publisher is. The [ROS index](https://docs.ros.org/en/lyrical/First-Steps.html) is useful if you don't.

## Background Knowledge

Our repo has a lot of emphasis on simulation testing since it allows testing without a full on pool. The goal of the simulation is to provide a 1-to-1 environment with the real pool, which ROS makes a bit easier, as we can just publish to and subscribe to the exact same topics that the real robot would be providing.

## The Challenge
In this task, you'll have to create a node that listens to our robot's position and moves it around.

### Starting Off
First, look at `src/steelhead_bringup/launch/gazebo_test_hover_launch.py`. Try running it with `ros2 launch steelhead_bringup gazebo_test_hover_launch.py`. You'll be greeted by our competition simulation.

<img width="2557" alt="Screenshot 2026-09-24 171348" src="https://github.com/user-attachments/assets/86b4a84a-b241-4e51-888d-3ba2e7c94970" />

Try clicking on the simulation window and using WASD to move the robot around. Try opening another terminal tab and running `ros2 topic list`. This shows all of the topics that this simulation is using. Try running `ros2 topic echo /steelhead/controls/hover_adjust` and then controlling the robot in simulation. This will print out what is actually sent when using keyboard controls. 

Since our competition is autonomous though, we're gonna try automating our inputs. To simplify it, let's imagine we need to get the robot to a certain x coordinate while disregarding the other dimensions.

### Creating a Node
We need to create a new node to achieve this. While this can be achieved in Python, we prefer using C++ for low level logic. Create a new node under `src/steelhead_controls/src`. You can copy over the boilerplate code from `src/steelhead_example/src/component_one.cpp` to get started. You'll also need to create a new header file under `src/steelhead_controls/include`.

We're going to need the position of the robot, so make your new node subscribe to the `/steelhead/state` topic. In real life, this would be our position estimation from our localization, but in simulation, it's just the absolute position so we can test systems independently. This message that this topic uses is an [Odometry](https://docs.ros2.org/foxy/api/nav_msgs/msg/Odometry.html) message, which means it holds a Pose (which is like position) and Twist (which is like velocity) in space. We're mostly concerned with the Pose for this one. You'll need to include the header to get the proper class: `#include "nav_msgs/msg/odometry.hpp"`.

```
// Your subscription setup might look something like this!
state_sub_ = this->create_subscription<nav_msgs::msg::Odometry>(
    "/steelhead/state", 10,
    std::bind(&<YOUR_NODE_CLASS>::state_callback, this, std::placeholders::_1)
);
```

We also need to broadcast commands to the robot, so make your new node publish to the `/steelhead/controls/hover_adjust`. The hover script subscribes to this topic to move the robot. The message for this topic is of type HoverAdjustment, which is defined in `src/steelhead_interfaces/msg/HoverAdjustment.msg`. It contains a [Wrench](https://docs.ros2.org/latest/api/geometry_msgs/msg/Wrench.html) message (which holds both force and torque) as well as a type. You can set type to PARTIAL for now. Similar to Odometry, we need to include the class definition: `#include "steelhead_interfaces/msg/hover_adjustment.hpp"`.

Now that we have both ends of the system, we need logic to connect them together. Create a new callback function and connect it to your state subscription. This function will run whenever a message is published to the `/steelhead/state` topic, which in our case would be a fixed interval because it's coming from the simulation. In this function, give inputs to the robot until the robot reaches an x distance of 2. Once it has reached it's goal, go in the opposite direction until it goes back to its original x position of 0. Repeat this ad infinitum.

### Running Your Shiny New Node
Now that we've written our perfect code, we need to get ROS2 to build it so that we can actually run it. For C++, that means we must add it to the CMAKE file. Navigate to `src/steelhead_controls/CMakeLists.txt` and follow the pattern to add your new node. Here are the main ones with the thrust allocator as an example, you should adjust it to what is required.

```
# Register node as an executable
add_executable(thrust_allocator 
  src/thrust_allocator.cpp
) 

# Tells compiler where to find headers
target_include_directories(thrust_allocator PUBLIC
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
  $<INSTALL_INTERFACE:include>
)

# Links executable with external libraries
target_link_libraries(thrust_allocator PUBLIC rclcpp::rclcpp rclcpp_components::component Eigen3::Eigen steelhead_interfaces::steelhead_interfaces geometry_msgs::geometry_msgs sensor_msgs::sensor_msgs ${OpenCV_LIBRARIES})

# Copies over the executable into installation space
install(TARGETS thrust_allocator
  DESTINATION lib/${PROJECT_NAME}
)
```

Once you've done that, you need to compile your new node. You can run `colcon build --packages-select steelhead_controls` for that. You'll need to do this every time you make a change to your code. Since this is a new node, our shell needs to find that installation, so you'll also need to run `source install/setup.bash` from the project root. 

> [!NOTE]
> If you added the aliases in the main `README.md`, you can also just run `build`.

Now, you can run your node with `ros2 run steelhead_controls <YOUR_NODE_NAME>`. At this point, the node should be up and running, but since nothing is publishing to `/steelhead/state`, it's essentially dormant. Open another terminal and run `ros2 launch steelhead_bringup gazebo_test_hover_launch.py`. If all went well, here's what it should look like:

https://github.com/user-attachments/assets/9c7d7c11-2ab0-4e86-803c-87ad16a764c9

### Launching It
As you can imagine, having to have two terminal instances open is a bit annoying, which is why ROS2 provides launch files. We've been using it to launch the simulation, so try adding your new node to `gazebo_test_hover_launch.py`. You can copy the syntax of the other node launches, and make sure to add it to the launch action in the bottom. After rebuilding, try launching just the simulation script. Your new node should be running alongside it without requiring two open terminals.

## Wrapping Up
Congratulations! We hope this was a good way of interacting with the many systems we use at Subbots. Feel free to check the Issues tab to see if any of them pique your interest, but you are also free to suggest something you want to work on to a lead!

## Answer Key
If you're struggling, try asking for help first, but here's some snippets of my solution. Results may vary, and this probably isn't even the cleanest way of doing it!

```
    // inside callback
    steelhead_interfaces::msg::HoverAdjustment adjust;
    adjust.type = steelhead_interfaces::msg::HoverAdjustment::PARTIAL;
    if (msg->pose.pose.position.x < 2.0 && msg->pose.pose.position.x > 0.0) {
        if (goForward) {
            adjust.input.force.x = 15.0;
        } else {
            adjust.input.force.x = -15.0;
        }
    } else {
        if (msg->pose.pose.position.x >= 2.0) {
            goForward = false;
            adjust.input.force.x = -15.0;
        } else if (msg->pose.pose.position.x < 0.0) {
            goForward = true;
            adjust.input.force.x = 15.0;
        }
    }
    publisher_->publish(adjust);
    RCLCPP_INFO(this->get_logger(), "goForward: %i | x-position: %f", goForward, msg->pose.pose.position.x);

    // inside class constructor
    publisher_ = this->create_publisher<steelhead_interfaces::msg::HoverAdjustment>("/steelhead/controls/hover_adjust", rclcpp::QoS(10));

    subscription_ = this->create_subscription<nav_msgs::msg::Odometry>(
      "/steelhead/state", 10, std::bind(&OscillateRobot::odometry_callback, this, _1));

```
