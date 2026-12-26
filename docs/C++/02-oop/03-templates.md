# Templates

Write the code once, and the compiler generates a version per type used. There is no run-time cost, but there are longer compile times.

## Function and class templates

```cpp
template <typename T>
T max_of(T a, T b) { return a > b ? a : b; }

template <typename T, std::size_t N>  // values can be parameters too
class Buffer {
   public:
    T& operator[](std::size_t i) { return data_[i]; }
    constexpr std::size_t size() const { return N; }

   private:
    T data_[N]{};
};

void example() {
    max_of(1, 2);            // T deduced as int
    max_of<double>(1, 2.5);  // explicit: deduction would be ambiguous
    Buffer<int, 8> buffer;
}
```

- Define templates in the **header**: the compiler needs the body wherever it is used.
- Class template arguments can be deduced from the constructor: `std::vector v{1, 2, 3};` (C++17).

## Specialization

A different implementation for one type:

```cpp
template <typename T>
std::string to_text(const T& value) { return std::to_string(value); }

template <>
std::string to_text<bool>(const bool& value) { return value ? "true" : "false"; }
```

For functions, a plain overload is usually simpler.

## Concepts (C++20)

State what a type must support, and get readable errors:

```cpp
template <typename T>
concept Number = std::integral<T> || std::floating_point<T>;

template <Number T>
T twice(T x) { return x + x; }

auto half(Number auto x) { return x / 2; }  // short form
```

## Variadic templates

Accept any number of arguments. This is how `std::thread` and `make_unique` forward arguments.

```cpp
template <typename... Args>
auto sum(Args... args) { return (args + ...); }  // fold expression (C++17)

template <typename T, typename... Args>
std::unique_ptr<T> make(Args&&... args) {
    return std::unique_ptr<T>(new T(std::forward<Args>(args)...));  // perfect forwarding
}
```

In a template, `T&&` with a deduced `T` is a **forwarding reference**: it binds to both lvalues and rvalues. `std::forward` passes the argument on as what it was.

## Compile-time branches

```cpp
template <typename T>
std::string describe(const T& value) {
    if constexpr (std::is_arithmetic_v<T>) {
        return std::to_string(value);
    } else {
        return std::string{value};  // not compiled for numbers
    }
}
```
