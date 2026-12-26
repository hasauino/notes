# Language Basics

## Program structure

```cpp
#include <iostream>

int main() {
    std::cout << "Hello!\n";
    return 0;  // optional in main
}
```

A non-zero return from `main` means failure. The shell uses it, for example in `a && b`.

## Initialization: `{}` vs `=`

```cpp
int i1 = 7.8;   // i1 becomes 7 (surprise!)
// int i2{7.8}; // error: narrowing conversion
```

Prefer `{}`: it refuses narrowing conversions.

:::caution

With containers, `{}` picks the initializer-list constructor: `std::vector<int>{3, 1}` is `[3, 1]`, but `std::vector<int>(3, 1)` is `[1, 1, 1]`.

:::

## `auto`

```cpp
auto age{31};    // int
auto pi = 3.14;  // double
```

Use it by default, except when:

- the scope is large and the type should be visible to the reader.
- the range or precision matters (`double` rather than `float`).

`auto` drops references and `const`. Write `auto&` or `const auto&` to keep them.

## `const` vs `constexpr`

Both are immutable. The value of a `const` may be computed at run time, while a `constexpr` must be known at compile time.

```cpp
int read_size();

const auto a = read_size();  // OK, run-time value
constexpr auto b = 2 * 3;    // OK, compile-time value
// constexpr auto c = read_size();  // error
```

## References and pointers

```cpp
int x{5};

int& ref = x;    // alias: always bound, cannot be re-seated
int* ptr = &x;   // address: can be null, can be re-pointed

ref = 6;         // x is 6
*ptr = 7;        // x is 7

if (ptr) { }     // same as: ptr != nullptr
```

Read `const` right to left: `const int* p` points to a const int, `int* const p` is a const pointer.

## Passing parameters

| Signature | Use it for |
| --- | --- |
| `f(T x)` | Small types, or when you need your own copy |
| `f(const T& x)` | Read-only access without a copy |
| `f(T& x)` | Modifying the caller's object |
| `f(T* x)` | Same, but "no object" (`nullptr`) is valid |
| `f(T&& x)` | Taking over a temporary, see [Copy & move](../03-memory/03-copy-move.md) |

## Range-for

```cpp
int v[] = {1, 2, 3};

for (int n : v)  { n++; }   // by value: v unchanged
for (int& n : v) { n++; }   // by reference: v modified
```

Works on arrays and on any type with `begin()` and `end()`. `end()` is **one past** the last element.

```cpp
void increment(std::map<std::string, int>& m) {
    for (auto& [key, value] : m) ++value;
}
```

## Initializer in `if`

```cpp
void example(const std::vector<int>& v) {
    if (auto n = v.size(); n > 3) {
        // n only exists inside this if/else
    }
}
```

## Structured bindings

A good way to return several values: return a struct, then unpack it.

```cpp
struct Entry {
    std::string name;
    int value;
};

Entry read_entry() { return {"age", 33}; }

void example() {
    auto [name, value] = read_entry();
}
```

## `enum class`

Prefer it to plain `enum`: names are scoped and there is no implicit conversion to `int`.

```cpp
enum class Color { red, green, blue };

Color c = Color::red;
Color y{2};                         // OK (C++17): explicit init from int
int i = static_cast<int>(c);        // conversion must be explicit
// int j = Color::red;              // error
// Color d = 2;                     // error
```

## Trailing return type

```cpp
auto add(int a, int b) -> int { return a + b; }
```

Useful in templates and lambdas, when the return type depends on the parameters.
