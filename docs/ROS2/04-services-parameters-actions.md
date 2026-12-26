# Services, Parameters & Actions

## Services

The server callback no longer returns `bool`. Fill in the response, and report failure through a field in it:

```cpp
using guide_interfaces::srv::ScoreFrontier;

srv_ = create_service<ScoreFrontier>(
  "score_frontier",
  [this](const ScoreFrontier::Request::SharedPtr req,
         ScoreFrontier::Response::SharedPtr res) {
    res->score = 2.0f * req->frontier.information_gain;
  });
```

The client is where the habit changes. In ROS 1, `client.call(srv)` blocked until the answer came. In ROS 2 you send the request and give it a callback:

```cpp
client_ = create_client<ScoreFrontier>("score_frontier");

auto req = std::make_shared<ScoreFrontier::Request>();
req->frontier.information_gain = 3.5f;
client_->async_send_request(req,
  [this](rclcpp::Client<ScoreFrontier>::SharedFuture future) {
    RCLCPP_INFO(get_logger(), "score %.1f", future.get()->score);
  });
```

Prefer this form inside nodes. If you need to wait for the answer within a callback, read [Executors](./05-executors.md#the-classic-deadlock) first.

## Parameters

Parameters belong to a node, have a fixed type, and must be declared before use. The default value sets the type:

```cpp
// ROS 1
ros::NodeHandle("~").param("eta", eta_, 0.5);

// ROS 2
eta_ = declare_parameter("eta", 0.5);  // returns the loaded value
```

This also replaces `dynamic_reconfigure`. Any declared parameter can be changed with `ros2 param set`, and a callback registered with `add_on_set_parameters_callback` can reject bad values. Keep the handle it returns, or the callback is removed immediately.

To share a value between nodes, set it on each one from the launch file. In YAML files, nest the values under the node name and then under the fixed key `ros__parameters`.

## Actions

Actions keep the goal, feedback and result model. `SimpleActionServer` is replaced by three callbacks: accept the goal, accept a cancel, and start the work.

```cpp
server_ = rclcpp_action::create_server<Explore>(
  this, "explore", handle_goal, handle_cancel, handle_accepted);
```

- `handle_goal` returns `rclcpp_action::GoalResponse::ACCEPT_AND_EXECUTE` or `REJECT`.
- `handle_cancel` returns `rclcpp_action::CancelResponse::ACCEPT` or `REJECT`.
- `handle_accepted` receives a `std::shared_ptr<rclcpp_action::ServerGoalHandle<Explore>>` and starts the work.

The third callback must return quickly, so long work goes to its own thread. That thread reports through the handle: `publish_feedback()`, `is_canceling()`, and finally `succeed()`, `abort()` or `canceled()`.

Unlike `SimpleActionServer`, a new goal does not automatically replace the old one. Several goals can run at once unless your first callback rejects them.
