# Executors & Callback Groups

An executor is the loop that runs your callbacks. It replaces the ROS 1 spinners and can serve any number of nodes. `rclcpp::spin(node)` is a shortcut for this code with one node:

```cpp
rclcpp::executors::SingleThreadedExecutor executor;
executor.add_node(camera);
executor.add_node(detector);
executor.spin();
```

| Executor | ROS 1 equivalent | Use it for |
| --- | --- | --- |
| `SingleThreadedExecutor` | `ros::spin()` | The default; callbacks never overlap |
| `MultiThreadedExecutor` | `ros::MultiThreadedSpinner` | Slow callbacks that must not hold up others |
| `EventsCBGExecutor` | None | Lower CPU load; new in Lyrical |

## Callback groups decide what may overlap

More threads alone change nothing. Every callback belongs to a group, and by default all of a node’s callbacks share one **mutually exclusive** group, so they still run one at a time.

- **Mutually exclusive:** callbacks in the group never overlap.
- **Reentrant:** callbacks may overlap, even two runs of the same one. Protect shared data yourself.
- **Different groups:** callbacks may always overlap, given enough threads.

## The classic deadlock

This timer callback calls a service and waits for the answer:

```cpp
void on_timer()
{
  auto future = client_->async_send_request(request);
  future.wait_for(1s);  // never becomes ready with the default setup
}
```

The answer is itself delivered by a callback. That callback is in the same group as the timer, so it cannot start until `on_timer` returns, and `on_timer` is waiting for it. Without the timeout, the node hangs forever.

The fix needs **both** a separate group for the client and a multi-threaded executor:

```cpp
client_group_ = create_callback_group(
  rclcpp::CallbackGroupType::MutuallyExclusive);
client_ = create_client<ScoreFrontier>(
  "score_frontier", rclcpp::ServicesQoS(), client_group_);

// in main
rclcpp::executors::MultiThreadedExecutor executor;
executor.add_node(planner);
executor.spin();
```

In a test on Lyrical, the call timed out with only one of the two changes and succeeded with both. The [asynchronous version](./04-services-parameters-actions.md#services) needs neither, so prefer it.

For subscriptions, pass the group through `rclcpp::SubscriptionOptions`. For timers, it is the third argument of `create_wall_timer`. Always store the group as a member.
