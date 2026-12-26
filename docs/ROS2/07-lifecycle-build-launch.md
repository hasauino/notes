# Lifecycle, Build & Launch

## Lifecycle nodes

A lifecycle node has explicit states, so a system can start in a controlled order: configure every node first, then activate them. Nav2 is built on this.

Inherit from `rclcpp_lifecycle::LifecycleNode`. Open devices and create publishers in `on_configure`, start timers and motion in `on_activate`, calling the base class version to activate the publishers. Undo each in `on_cleanup` and `on_deactivate`.

Drive it by hand with `ros2 lifecycle set /driver configure`, then `activate`. Lifecycle nodes can be components too.

## Build files

`CMakeLists.txt` keeps its shape, with `find_package(ament_cmake REQUIRED)` at the top and `ament_package()` as the last line. Four things differ from catkin:

- **`install` is required.** There is no `devel` space, so `ros2 run` only finds installed files.
- **Use `target_link_libraries`.** Older tutorials use `ament_target_dependencies`, which has been deprecated since Kilted.
- **Keep messages in their own package**, for example `guide_interfaces`, built with `rosidl_generate_interfaces`.
- **Build with `colcon build --symlink-install`**, then source `install/setup.bash`.

## Launch

XML launch files still work, as [Composition](./06-composition.md#run-it-four-ways) shows. The main renames are `type` to `exec`, `$(arg x)` to `$(var x)`, and `$(find pkg)` to `$(find-pkg-share pkg)`. Python launch files are common in larger projects. Use them when you need real logic, not by default.
