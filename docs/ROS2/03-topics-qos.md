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

Three settings matter most:

| Setting | Options | Meaning |
| --- | --- | --- |
| Reliability | `reliable()`, `best_effort()` | Resend lost messages, or drop them |
| Durability | `durability_volatile()`, `transient_local()` | Late subscribers get only new messages, or also the stored ones |
| History depth | `QoS(N)` | How many messages to keep before dropping the oldest |

The number in `create_publisher("chatter", 10)` is shorthand for a full QoS profile: keep the last 10 messages, reliable, volatile. Write the profile out when you need something else:

```cpp
// Sensor stream: newest data matters, a lost message does not
create_publisher<sensor_msgs::msg::Image>("image", rclcpp::SensorDataQoS());

// ROS 1 "latched" topic: late subscribers still get the last message
auto latched = rclcpp::QoS(1).transient_local();
map_pub_ = create_publisher<nav_msgs::msg::OccupancyGrid>("map", latched);
```

Which profile to use:

| Data | Profile | Settings |
| --- | --- | --- |
| Commands, odometry, most topics | `10` | Reliable, volatile, keep last 10 |
| Lidar, cameras, IMU | `rclcpp::SensorDataQoS()` | Best effort, volatile, keep last 5 |
| Maps, `robot_description` | `rclcpp::QoS(1).transient_local()` | Reliable, transient local, keep last 1 |

### Compatibility

A subscription may ask for less than the publisher offers, never for more. Two combinations therefore **do not connect**:

- The publisher is best effort and the subscription is reliable.
- The publisher is volatile and the subscription is transient local.

The first catches most ROS 1 users: a camera driver publishes with best effort, your subscription uses the reliable default, and no data arrives. The only hint is a log warning about “incompatible QoS”.

Run `ros2 topic info -v /image` to see the QoS on both sides. History depth does not have to match.

### Volatile vs transient local

Durability decides what a subscription gets when it joins **after** a message was published. Say a map server publishes once, and your node starts five seconds later:

- **Volatile** (default): the publisher keeps nothing for late subscribers, so your node gets no map until the next publish. Use it for continuous data such as scans, odometry and `cmd_vel`, where an old message is useless or even harmful.
- **Transient local**: the publisher stores its last N messages (N is the history depth) and sends them when your node connects. Use it for data that is published rarely and stays valid, such as maps, `robot_description` and `/tf_static`.

For latching, remember that **both** sides must ask for transient local. A volatile subscription still connects to a transient local publisher, but does not get the stored messages.

The messages live in the publisher’s own memory, so they are gone once that node exits.
