# Nodes

In ROS 2 the node is your class. There is no `NodeHandle`: publishers, timers, parameters and the logger are all members or methods of the node. Here is the usual talker:

```cpp
#include <chrono>
#include <memory>
#include <string>

#include "rclcpp/rclcpp.hpp"
#include "std_msgs/msg/string.hpp"

using namespace std::chrono_literals;

class Talker : public rclcpp::Node
{
public:
  Talker()
  : Node("talker")
  {
    pub_ = create_publisher<std_msgs::msg::String>("chatter", 10);
    timer_ = create_wall_timer(100ms, [this]() { on_timer(); });
  }

private:
  void on_timer()
  {
    std_msgs::msg::String msg;
    msg.data = "hello " + std::to_string(count_++);
    RCLCPP_INFO(get_logger(), "Sending '%s'", msg.data.c_str());
    pub_->publish(msg);
  }

  rclcpp::Publisher<std_msgs::msg::String>::SharedPtr pub_;
  rclcpp::TimerBase::SharedPtr timer_;
  int count_ = 0;
};

int main(int argc, char ** argv)
{
  rclcpp::init(argc, argv);
  rclcpp::spin(std::make_shared<Talker>());
  rclcpp::shutdown();
}
```

What to notice:

- **The node name moved** from `ros::init` to the `Node` constructor, because one process can now hold many nodes.
- **A timer replaced the `while (ros::ok())` loop.** A loop would block other callbacks and could not be composed (see [Composition](./06-composition.md)).
- **Every handle is a shared pointer that you must keep.** A subscription or timer stored in a local variable is destroyed when the constructor ends, and its callback never fires.
- **Nodes live in a `std::shared_ptr`**, so create them with `std::make_shared`.
