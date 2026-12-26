# Topics, Messages & QoS

## Message types

Generated names follow one rule: package, kind, then type.

|  | ROS 1 | ROS 2 |
| --- | --- | --- |
| Header | `<geometry_msgs/PoseStamped.h>` | `"geometry_msgs/msg/pose_stamped.hpp"` |
| Message | `geometry_msgs::PoseStamped` | `geometry_msgs::msg::PoseStamped` |
| Service | `std_srvs::Trigger` | `std_srvs::srv::Trigger` |
| Action | `my_pkg::ExploreAction` | `my_pkg::action::Explore` |

In `.msg` files, write `std_msgs/Header` in full and `builtin_interfaces/Time` instead of `time`. The header’s `seq` field is gone.

## Subscribing

The message type is an explicit template argument, and callbacks are usually lambdas:

```cpp
// ROS 1
sub_ = nh.subscribe("map", 1, &Planner::onMap, this);

// ROS 2
sub_ = create_subscription<nav_msgs::msg::OccupancyGrid>(
  "map", 1,
  [this](nav_msgs::msg::OccupancyGrid::ConstSharedPtr msg) { on_map(*msg); });
```

You choose the callback’s argument type:

- `const Msg &` to read the message during the callback.
- `Msg::ConstSharedPtr` to keep it, for example as the latest map.
- `Msg::UniquePtr` to own it, which allows zero-copy delivery (see [Composition](./06-composition.md)).

Avoid the non-const `Msg::SharedPtr` seen in many older tutorials. It is deprecated.

## Quality of Service

The number in `create_publisher("chatter", 10)` is shorthand for a full QoS profile: keep the last 10 messages, reliable, volatile. Write the profile out when you need something else:

```cpp
// Sensor stream: newest data matters, a lost message does not
create_publisher<sensor_msgs::msg::Image>("image", rclcpp::SensorDataQoS());

// ROS 1 "latched" topic: late subscribers still get the last message
auto latched = rclcpp::QoS(1).transient_local();
map_pub_ = create_publisher<nav_msgs::msg::OccupancyGrid>("map", latched);
```

A subscription may ask for less than the publisher offers, never for more. Two combinations therefore **do not connect**:

- The publisher is best effort and the subscription is reliable.
- The publisher is volatile and the subscription is transient local.

The first catches most ROS 1 users: a camera driver publishes with best effort, your subscription uses the reliable default, and no data arrives. The only hint is a log warning about “incompatible QoS”.

Run `ros2 topic info -v /image` to see the QoS on both sides. For latching, remember that **both** sides must ask for transient local.
