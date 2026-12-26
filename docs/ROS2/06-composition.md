---
sidebar_label: Composition
---

# Composition: Several Nodes in One Process

**Composition** means running several nodes inside one operating system process. The nodes keep their own names, topics and parameters, and other tools still see them as separate nodes.

## The problem it solves

Normally each node is its own process, so every message between them is copied out of one and into the other. For a pose that costs nothing noticeable. A 1080p colour image is 6.2 MB, and at 30 frames a second that is about 187 MB/s for every link in the pipeline.

Within one process, two nodes share memory. The publisher can hand over a pointer, and the image itself never moves.

![Two processes: the image is copied from the camera node to the detector node through the middleware. One process, the component container: only a pointer is handed over.](./imgs/composition.png)

ROS 1 solved this with nodelets, but a nodelet had a different base class and start-up method from a normal node, so you had to choose early. In ROS 2 there is one way to write a node, and you decide how to pack nodes into processes when you launch them.

## Three terms

- **Component:** a node class compiled into a shared library instead of an executable.
- **Container:** a ready-made process that loads components while it runs. It is itself a node with load and unload services.
- **Intra-process communication:** the option that passes pointers between nodes in the same process. It is **off by default**.

## Write a component

Two things differ from the [talker](./02-nodes.md): the constructor takes `rclcpp::NodeOptions`, and a macro at the end replaces `main`.

```cpp
explicit Camera(const rclcpp::NodeOptions & options)
: Node("camera", options)
{
  // create pub_ and timer_ here, as in the talker
}

void grab()  // called by the timer
{
  auto msg = std::make_unique<sensor_msgs::msg::Image>();
  // ... fill in the image ...
  pub_->publish(std::move(msg));  // give the message away
}

// after the class, outside any namespace
#include "rclcpp_components/register_node_macro.hpp"
RCLCPP_COMPONENTS_REGISTER_NODE(guide_demo::Camera)
```

The `Detector` is written the same way. Its subscription takes ownership of the message:

```cpp
sub_ = create_subscription<sensor_msgs::msg::Image>(
  "image", rclcpp::SensorDataQoS(),
  [this](sensor_msgs::msg::Image::UniquePtr msg) { detect(std::move(msg)); });
```

## Build it

Build a shared library, then register each class. This macro also generates a normal executable, so you can still run the node alone:

```cmake
add_library(perception SHARED src/camera.cpp src/detector.cpp)
target_link_libraries(perception PUBLIC
  rclcpp::rclcpp
  rclcpp_components::component
  ${sensor_msgs_TARGETS})

rclcpp_components_register_node(perception
  PLUGIN "guide_demo::Camera" EXECUTABLE camera)
rclcpp_components_register_node(perception
  PLUGIN "guide_demo::Detector" EXECUTABLE detector)

install(TARGETS perception
  ARCHIVE DESTINATION lib
  LIBRARY DESTINATION lib
  RUNTIME DESTINATION bin)
```

## Run it, four ways

**Alone**, as a normal node, which is best for debugging: `ros2 run guide_demo camera`.

**From a launch file**, the usual choice on a robot:

```xml
<launch>
  <node_container pkg="rclcpp_components" exec="component_container"
                  name="perception_container" namespace="">
    <composable_node pkg="guide_demo" plugin="guide_demo::Camera" name="camera">
      <extra_arg name="use_intra_process_comms" value="true"/>
    </composable_node>
    <composable_node pkg="guide_demo" plugin="guide_demo::Detector" name="detector">
      <extra_arg name="use_intra_process_comms" value="true"/>
    </composable_node>
  </node_container>
</launch>
```

**By hand**, into a container that is already running:

```bash
ros2 run rclcpp_components component_container      # terminal 1

ros2 component load /ComponentManager guide_demo guide_demo::Camera \
  -e use_intra_process_comms:=true                  # terminal 2
ros2 component list
ros2 component unload /ComponentManager 1
```

**In your own `main`**, when the set of nodes is fixed. Create each node with `rclcpp::NodeOptions().use_intra_process_comms(true)` and add them all to one executor, as in the first sample of [Executors](./05-executors.md).

## What it saves

Putting both nodes in one process helps, but passing pointers is what makes the cost disappear. This is the delay from publish to callback for the 1080p image above:

| Setup | Median delay |
| --- | --- |
| Two processes | 7.1 ms |
| One process, intra-process off | 2.5 ms |
| One process, intra-process on | 0.08 ms |

Measured with 10 images a second on Lyrical with Cyclone DDS, on a two-core cloud machine. Treat the ratios as a guide, not the absolute values. In the last row, every message arrived at the same memory address it was sent from.

Zero copy needs all three of these:

1. `use_intra_process_comms` is on for **both** nodes.
2. You publish a `std::unique_ptr` with `std::move`. Publishing by reference makes a copy.
3. At most one subscriber takes a `UniquePtr`. Any further ones that want ownership get their own copy, while subscribers that take `ConstSharedPtr` can share a single message.

Subscribers in other processes, such as RViz, still work. They receive the message through the middleware as usual.

## Choose the container’s threading

The container owns the executor, so [Executors](./05-executors.md) applies to every component inside it:

- `component_container` runs everything on one thread.
- `--executor-type multi-threaded` shares a thread pool between all components.
- `--executor-type events-cbg` uses the lower-CPU executor.
- `--isolated` gives each component its own executor.

With the default, one slow callback holds up **every** node in the container. Use `--isolated` when components should not delay each other. In a launch file, put these flags in the container’s `args`.

These flags are new in Lyrical. Jazzy uses separate programs instead: `component_container_mt` and `component_container_isolated`.

## Rules for a well-behaved component

- **Never block in the constructor.** The container cannot load anything else until it returns.
- **Never call `rclcpp::shutdown()` or `exit()`.** You would stop every node in the process.
- **Avoid global and static variables.** All nodes in the process share them.
- **Pass `options` on to `Node`.** Otherwise remappings, parameters and the intra-process setting are lost.

## When to keep nodes separate

A crash in one component takes down the whole container. Compose nodes that exchange large or frequent data, such as cameras, point clouds and costmaps. Keep unstable drivers, and nodes that must survive others failing, in their own process. The code is the same either way, so you can change your mind in the launch file.
