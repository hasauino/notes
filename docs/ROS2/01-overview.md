---
sidebar_label: Overview
---

# ROS 2 for ROS 1 C++ Developers

You already know the ideas: nodes, topics, services, actions, tf and launch files all survive. What changed is the C++ API around them, how callbacks are scheduled, and how nodes are packed into processes.

The guide targets ROS 2 Lyrical Luth, the current long-term release. The C++ samples were compiled against it as C++20.

## What changed

| Topic | ROS 1 | ROS 2 |
| --- | --- | --- |
| Discovery | `roscore` | None needed; nodes find each other through the middleware |
| C++ library | `roscpp` | `rclcpp` |
| Node object | `ros::NodeHandle` | Your class inherits from `rclcpp::Node` |
| Delivery rules | Queue size, latching | Quality of Service (QoS) per publisher and subscription |
| Parameters | One global server | Owned by each node, typed, declared first |
| Service calls | Blocking | Asynchronous, returning a future |
| Actions | `actionlib` add-on | Built in, through `rclcpp_action` |
| Callback threads | `ros::spin`, spinners | Executors and callback groups |
| Many nodes, one process | Nodelets, a separate API | Composition, the same API as any node |
| Start-up states | Do it yourself | Lifecycle nodes |
| Build | `catkin_make` | `colcon build` with `ament_cmake` |

## C++ cheat sheet

Calls not covered in the other pages. Inside a node class, the ROS 2 forms work as written.

| ROS 1 | ROS 2 |
| --- | --- |
| `ros::Time::now()` | `now()` |
| `ros::Duration(1.5)` | `rclcpp::Duration::from_seconds(1.5)` |
| `ros::NodeHandle("~")` + `"path"` | The topic name `"~/path"` |
| `nh.createTimer(...)` | `create_timer(1s, callback)` |
| `pub.getNumSubscribers()` | `pub_->get_subscription_count()` |
| `client.waitForExistence()` | `client_->wait_for_service(1s)` |
| `ros::topic::waitForMessage` | `rclcpp::wait_for_message` |
| `ROS_WARN(...)` | `RCLCPP_WARN(get_logger(), ...)` |
| `tf2_ros::Buffer buffer;` | `tf2_ros::Buffer buffer(get_clock());` |
| `ros::Time(0)` in tf lookups | `tf2::TimePointZero` |

Timers come in two kinds: `create_timer` follows simulated time while `create_wall_timer` does not.

## Sources

- Official pages: [Composition](https://docs.ros.org/en/lyrical/Concepts/Intermediate/About-Composition.html), [Executors](https://docs.ros.org/en/lyrical/Concepts/Intermediate/About-Executors.html), [Callback groups](https://docs.ros.org/en/lyrical/How-To-Guides/Using-callback-groups.html), [Quality of Service](https://docs.ros.org/en/lyrical/Concepts/Intermediate/About-Quality-of-Service-Settings.html)
- Source code, Lyrical branch: [rclcpp](https://github.com/ros2/rclcpp/tree/lyrical), [composition demos](https://github.com/ros2/demos/tree/lyrical/composition)
