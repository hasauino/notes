# Futures, Tasks & Data Races

## Promise and future

A one-time channel: one thread sets a value, the other waits for it.

```cpp
#include <future>
#include <iostream>
#include <stdexcept>
#include <string>
#include <thread>

void work(std::promise<std::string> promise) {
    try {
        promise.set_value("done");
    } catch (...) {
        promise.set_exception(std::current_exception());  // re-thrown by get()
    }
}

int main() {
    std::promise<std::string> promise;
    std::future<std::string> future = promise.get_future();

    std::thread t{work, std::move(promise)};  // a promise can only be moved
    std::cout << future.get() << '\n';        // blocks until the value is there
    t.join();
}
```

- `get()` works **once**. For several readers, use `std::shared_future`.
- An exception that escapes a `std::thread` calls `std::terminate`. It must be passed through the promise.
- If the promise is destroyed without a value, `get()` throws `std::future_error` (broken promise).

Wait with a time limit:

```cpp
void example(std::future<int>& future) {
    using namespace std::chrono_literals;
    if (future.wait_for(2s) == std::future_status::ready) {
        int value = future.get();
    } else {
        // timeout: the worker is still running
    }
}
```

## Tasks: `std::async`

Runs a function and returns a future. Return values and exceptions are passed on for you.

```cpp
double divide(double a, double b) {
    if (b == 0) throw std::runtime_error{"division by zero"};
    return a / b;
}

void example() {
    auto future = std::async(std::launch::async, divide, 10, 0);
    try {
        std::cout << future.get();
    } catch (const std::exception& e) {
        std::cout << e.what();
    }
}
```

| Policy | Runs |
| --- | --- |
| `std::launch::async` | On another thread, right away |
| `std::launch::deferred` | On the caller's thread, when you call `get()` or `wait()` |
| Not given | The implementation decides |

:::caution

The future returned by `async` waits in its destructor. If you ignore it, the call becomes synchronous.

:::

**Thread or task?** Use tasks when you want a result. Use threads for long-running work that you control yourself.

## Data races

A **data race**: two threads access the same memory at the same time, at least one writes, and nothing synchronizes them. It is undefined behavior, even for a simple `int`.

How to avoid them:

1. **Do not share**: pass by value, or move the data into the thread.
2. **Do not modify**: shared `const` data is safe.
3. **Synchronize**: `std::atomic` for single values, a [mutex](./03-mutexes-condition-variables.md) for everything else.

Watch out for shallow copies: a copied object that holds a pointer still shares what it points to.

Find races with `-fsanitize=thread`, see [Debugging](../02-oop/05-debugging.md).

## Atomics

```cpp
std::atomic<int> counter{0};
std::atomic<bool> running{true};

void work() {
    while (running) {
        counter++;                 // one indivisible read-modify-write
        if (counter > 1000) running = false;
    }
}
```

Each operation is atomic, but a sequence of them is not: another thread can run between the `++` and the `if`.
