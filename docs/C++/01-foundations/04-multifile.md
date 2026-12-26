# Multi-File Programs

## Headers and sources

Headers **declare**, source files **define**.

```cpp title="geometry.h"
#pragma once  // or an #ifndef / #define / #endif include guard

namespace geometry {
double area(double radius);
}
```

```cpp title="geometry.cpp"
#include "geometry.h"

namespace geometry {
double area(double radius) { return 3.14159 * radius * radius; }
}
```

- `#include <...>` searches system paths, `#include "..."` searches next to the file first.
- Never put `using namespace std;` in a header.
- Break circular includes with a forward declaration (`class Route;`). It is enough for pointers and references.
- Templates and `inline` functions are defined **in the header**, because the compiler needs the body.

## From source to executable

1. **Preprocess**: expand `#include` and macros.
2. **Compile**: each `.cpp` file (a *translation unit*) becomes a `.o` object file.
3. **Link**: join the object files and libraries, matching each use to its definition.

```bash
g++ -std=c++20 -Wall -Wextra -c geometry.cpp   # -> geometry.o
g++ -std=c++20 -Wall -Wextra -c main.cpp       # -> main.o
g++ geometry.o main.o -o app                   # link
```

| Error | Meaning |
| --- | --- |
| `'x' was not declared` | Compile error: missing include |
| `undefined reference to x` | Link error: declared but never defined, or the file/library is not linked |
| `multiple definition of x` | Link error: defined in several units, often a non-`inline` function in a header |

The **One Definition Rule**: one definition per program, except for `inline` functions, templates and classes, whose definitions must be identical everywhere.

To automate this, use [CMake](../../CMake/basics.md).

## `inline`

```cpp
inline int square(int x) { return x * x; }
```

Today it means "may be defined in several translation units", and is only a hint for actual inlining. Prefer it to macros, which ignore types and scopes.

## Scope, lifetime and linkage

| Declaration | Lifetime | Visible in |
| --- | --- | --- |
| Local variable | Its block | Its block |
| `static` local | Whole program, initialized on first use | Its block |
| Global | Whole program | Every file, through `extern` |
| `static` global, or in an unnamed namespace | Whole program | Its own file |

```cpp
int next_id() {
    static int id = 0;  // keeps its value between calls
    return ++id;
}
```
