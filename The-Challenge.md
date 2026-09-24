This page assumes you've done the setup in [Software Start Here!](https://github.com/ubc-subbots/steelhead/wiki/Software-Start-Here!) and the instructions in the main repo README.md, and as such have a working ROS2 and Gazebo setup in front of you. It's meant to be an interactive tutorial to get your feet wet in our repo. We also assume that you know the basic of ROS2, such as what a topic or publisher is. The [ROS index](https://docs.ros.org/en/lyrical/First-Steps.html) is useful if you don't.

## Background Knowledge

Our repo has a lot of emphasis on simulation testing since it allows testing without a full on pool. The goal of the simulation is to provide a 1-to-1 environment with the real pool, which ROS makes a bit easier, as we can just publish to and subscribe to the exact same topics that the real robot would be providing.

## The Challenge
In this task, you'll have to create a node that listens to a designated point and navigate our robot to it. 

### Starting Off
First, look at `src/steelhead_bringup/launch/gazebo_test_hover_launch.py`. This is our base launch file that we'll use for this. Try running it with `ros2 launch steelhead_bringup gazebo_test_hover_launch.py`. Note that the robot attempts to stay in place using the IMU measurements. Add the following to your launch file:

```
    pose_publisher = ExecuteProcess(
        cmd=[
            "ros2",
            "topic",
            "pub",
            "/my_pose",
            "geometry_msgs/msg/Pose",
            "{position: {x: 1.0, y: 2.0, z: 3.0}, orientation: {x: 0.0, y: 0.0, z: 0.0, w: 1.0}}",
            "-r",
            "10",  # Publish at 10 Hz
        ],
        output="screen",
    )

    ld.add_action(pose_publisher)

```

This just adds a publisher that provides a target pose for us. In ROS2, a pose is a data type that describes a particular position and rotation.

### Creating a Node

