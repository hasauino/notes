---
sidebar_position: 2
---

# Third-Party Libraries

| Method | Good | Bad |
| --- | --- | --- |
| Header-only | Just copy the files | Recompiled everywhere, slow builds |
| System install | Simple, `find_package` just works | One version for the whole system |
| `FetchContent` | Pinned version, nothing to install | Builds the library from source |
| Package manager (Conan) | Versions and binaries managed for you | One more tool, not every library is available |

For anything beyond a small project, a package manager is the best option.

## Header-only

Copy the headers next to your own. Each target that uses them compiles its own copy, which costs build time and binary size.

## System install and `find_package`

[Install](./basics.md#install-and-uninstall) the library, then let [`find_package()`](https://cmake.org/cmake/help/latest/command/find_package.html) locate it. For example, OpenCV on Ubuntu:

```bash
sudo apt install libopencv-dev   # naming convention: lib<name>-dev
```

```cmake
cmake_minimum_required(VERSION 3.16)
project(terimg LANGUAGES CXX)

find_package(OpenCV REQUIRED)

add_executable(terimg main.cpp converter.cpp)
target_include_directories(terimg PRIVATE include ${OpenCV_INCLUDE_DIRS})
target_link_libraries(terimg PRIVATE ${OpenCV_LIBS})
```

`OpenCV_INCLUDE_DIRS` and `OpenCV_LIBS` are set by the CMake file that `find_package` runs.

If a library does not come with such a file, add a `Find<Name>.cmake` to your project and tell CMake where to look:

```cmake
list(APPEND CMAKE_MODULE_PATH ${CMAKE_SOURCE_DIR}/cmake)
```

[Example](https://github.com/udacity/CppND-Route-Planning-Project/tree/39460d05c2f28e1e5b83a1dfb2d8cddcfa20cb65), which also adds the library sources as git submodules.

## `FetchContent`

Downloads the source when configuring and builds it with your project:

```cmake
include(FetchContent)
FetchContent_Declare(fmt
  GIT_REPOSITORY https://github.com/fmtlib/fmt.git
  GIT_TAG 11.0.2)
FetchContent_MakeAvailable(fmt)

target_link_libraries(example PRIVATE fmt::fmt)
```

## Conan

[Conan](https://docs.conan.io) is a package manager with a client (the `conan` command) and servers that host the packages. List your dependencies in a recipe (`conanfile.txt` or `conanfile.py`). Conan fetches them and generates the files that CMake needs.

[Example project](https://github.com/hasauino/cpp_template)
