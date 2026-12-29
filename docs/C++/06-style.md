---
sidebar_label: Style cheat sheet
---

# Style Cheat Sheet

C++ has no single official style. ROS 2 follows the [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html) with some changes, listed in the [ROS 2 style guide](https://docs.ros.org/en/rolling/The-ROS2-Project/Contributing/Contributing-to-code/Code-Style-Language-Versions.html). Items marked † are common practice rather than rules from the ROS 2 guide.

In an existing project, match the code around you.

## Naming

| What | ROS 2 style | Example | Elsewhere in C++ |
| --- | --- | --- | --- |
| Class, struct, enum, alias | `PascalCase` | `RobotController` | Mostly the same; the standard library uses `snake_case` |
| Function, method | `snake_case` | `compute_velocity()` | Google: `ComputeVelocity()`; Qt: `computeVelocity()` |
| Variable, parameter | `snake_case` | `wheel_radius` | Also `camelCase` |
| Private member variable | `snake_case_` | `cmd_vel_pub_` | Also `m_name` |
| Public struct field † | `snake_case` | `pose.frame_id` | Same |
| Global variable (avoid) | `g_` prefix | `g_shutdown` | Varies |
| Constant | Mixed: match nearby code | `kMaxSpeed` or `MAX_SPEED` | Google: `kMaxSpeed` |
| Macro † | `UPPER_CASE` | `DEMO_CHECK(x)` | Same |
| Namespace † | `snake_case` | `my_robot` | Same |
| Template parameter † | `PascalCase` | `typename MessageT` | Often just `T` |
| File | `snake_case.hpp` / `.cpp` | `robot_controller.hpp` | Also `.h` / `.cc` |

## ROS names †

| What | Style | Example |
| --- | --- | --- |
| Package, node, topic, parameter | `snake_case` | `my_robot_driver`, `cmd_vel`, `max_speed` |
| Message, service, action file | `PascalCase` | `BatteryStatus.msg` |
| Message field | `snake_case` | `linear_velocity` |
| Message constant | `UPPER_CASE` | `STATUS_OK=0` |
| Frame | `snake_case` | `base_link`, `odom` |

Use SI units: metres, seconds, radians.

## Formatting

- Indent with **2 spaces**, and keep lines to **100 characters** at most.
- Put `{` on a **new line** for classes, functions, enums and structs.
- Put `{` on the **same line** for `if`, `for` and `while`, and always use braces.
- Put `public:` and `private:` in the same column as `class`.
- Write pointers with spaces on both sides: `char * name`.
- Use `///` for documentation and `//` for notes.

## Modern C++ habits †

| Prefer | Over |
| --- | --- |
| `std::make_unique`, `std::make_shared` | `new` / `delete` |
| `unique_ptr` by default | `shared_ptr` everywhere (though common in the ROS API) |
| `const` and `constexpr` | Magic numbers, `#define` |
| `const std::string & name` | Copying large objects |
| `enum class` | Plain `enum` |
| `nullptr` | `NULL`, `0` |
| `override` | Repeating `virtual` |
| `explicit` single-argument constructors | Accidental conversions |
| Lambdas | `std::bind` (both are allowed) |
| `double x_{0.0};` | Uninitialized members |

Never put `using namespace` in a header.

## Everything together

```cpp
#ifndef DEMO__ROBOT_HPP_
#define DEMO__ROBOT_HPP_

#include <string>

namespace demo
{

/// Stores the robot's motion settings.
class Robot
{
public:
  explicit Robot(const std::string & cmd_vel_topic)
  : cmd_vel_topic_(cmd_vel_topic)
  {
  }

  const std::string & cmd_vel_topic() const {return cmd_vel_topic_;}

  void set_speed(double speed)
  {
    if (speed <= kMaxSpeed) {
      speed_ = speed;
    }
  }

private:
  static constexpr double kMaxSpeed = 1.5;  // m/s

  std::string cmd_vel_topic_;
  double speed_{0.0};
};

}  // namespace demo

#endif  // DEMO__ROBOT_HPP_
```

## Tools

Run from the package folder:

```bash
ament_uncrustify --reformat src include   # fix formatting
ament_cpplint src include                 # check style
```

These don't enforce most naming rules, so check names yourself.
