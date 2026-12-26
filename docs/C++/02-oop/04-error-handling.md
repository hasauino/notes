# Error Handling

| Tool | Use it for |
| --- | --- |
| Exceptions | Errors the immediate caller cannot handle, failed constructors |
| `std::optional<T>` | "No value" is a normal result, such as a lookup |
| `std::expected<T, E>` (C++23) | Expected failures that need a reason |
| `assert` | Programmer mistakes. Removed when `NDEBUG` is defined (release builds) |
| `static_assert` | Conditions checked at compile time |

## Exceptions

```cpp
double divide(double a, double b) {
    if (b == 0) throw std::invalid_argument{"division by zero"};
    return a / b;
}

void example() {
    try {
        divide(1, 0);
    } catch (const std::invalid_argument& e) {  // most specific first
        std::cerr << e.what() << '\n';
    } catch (const std::exception& e) {
        std::cerr << "unexpected: " << e.what() << '\n';
        throw;  // re-throw the same exception
    }
}
```

- **Throw by value, catch by `const&`**. Catching by value slices the exception.
- Throwing destroys the local objects on the way up (*stack unwinding*). With RAII, nothing leaks.
- An uncaught exception calls `std::terminate`.
- Destructors must not throw.
- Mark functions that never throw `noexcept`, move operations above all: `std::vector` only moves elements when it grows if their move cannot throw. Otherwise it copies them.

## `std::optional`

```cpp
std::optional<int> find_age(const std::string& name) {
    if (name == "Hassan") return 33;
    return std::nullopt;
}

void example() {
    if (auto age = find_age("Hassan")) std::cout << *age;
    int age = find_age("Sara").value_or(-1);
}
```
