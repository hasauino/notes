---
sidebar_position: 1
---

# Basics

CMake reads `CMakeLists.txt` and generates files for a build system, such as Make or Ninja. That build system then compiles and links.

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release   # configure: generate into build/
cmake --build build -j                      # build, whatever the generator is
```

:::tip

To learn Make itself, [this tutorial](https://makefiletutorial.com/) is the best reference. Make is useful well beyond C++.

:::

## Example

```cmake
cmake_minimum_required(VERSION 3.16)
project(example LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_library(math src/increment_and_sum.cpp src/vect_add_one.cpp)
target_include_directories(math PUBLIC include)

add_executable(example src/main.cpp)
target_link_libraries(example PRIVATE math)
```

- `CMAKE_CXX_STANDARD` is a CMake variable that selects the C++ standard.
- The order of source files does not matter. The linker finds `main()` among them.
- Set properties per target (`target_*`), not globally (`include_directories`).

| Keyword | Used by the target | Passed on to what links to it |
| --- | --- | --- |
| `PRIVATE` | yes | no |
| `INTERFACE` | no | yes |
| `PUBLIC` | yes | yes |

## Install and uninstall

```bash
sudo cmake --install build     # or: sudo make install
```

Installing means copying the build results to where compilers and the system look for them. On Linux, the default is:

- `/usr/local/lib/` for libraries
- `/usr/local/include/` for headers
- `/usr/local/bin/` for executables

Change it with `-DCMAKE_INSTALL_PREFIX=<path>` when configuring.

To uninstall, some projects provide `make uninstall`. Otherwise, delete the files listed in `build/install_manifest.txt`.
