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

- Define templates in the **header** by default: the compiler needs the body wherever it is used.
- A `.cpp` file works only if you list every type there (`template class Buffer<int, 8>;`). Other types then fail to link. It is worth it to hide the implementation or to compile faster.
- Class template arguments can be deduced from the constructor: `std::vector v{1, 2, 3};` (C++17).

## Accept any callback and any time unit

Make the types template parameters, and the compiler deduces them from the call. `create_wall_timer` in ROS 2 is defined this way.

```cpp
template <typename Rep, typename Period, typename Callback>
void run_after(std::chrono::duration<Rep, Period> delay, Callback callback) {
    std::this_thread::sleep_for(delay);
    callback();
}

void example() {
    using namespace std::chrono_literals;
    run_after(100ms, [] { std::cout << "lambda\n"; });
    run_after(0.5s, [] { std::cout << "another unit\n"; });
}
```

- `Callback` can be anything callable: a lambda, a function or a `std::function`. Each lambda has its own type, so only a template can take it as is.
- `Rep` is the number type that stores the tick count (`int64_t`, `double`). `Period` is the length of one tick (`std::milli` is 1/1000 s).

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
