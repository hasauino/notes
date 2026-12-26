# Threads

- **Process**: a running program with its own memory. Isolated, expensive to create.
- **Thread**: a path of execution inside a process. Threads share the heap and globals, but each has its own stack.
- **Concurrency** is dealing with several tasks at once. **Parallelism** is running them at the same instant on several cores.

## Start and join

```cpp
#include <iostream>
#include <thread>

int main() {
    std::thread worker{[] { std::cout << "working\n"; }};
    worker.join();  // wait for it to finish
}
```

:::danger

Destroying a `std::thread` that is still joinable calls `std::terminate`. Always `join()` or `detach()` it, or use `std::jthread` (C++20), which joins in its destructor.

:::

```cpp
std::thread::hardware_concurrency();  // number of hardware threads (0 if unknown)
std::this_thread::get_id();
std::this_thread::sleep_for(500ms);   // using namespace std::chrono_literals
```

On Linux, link with `-pthread`. In CMake: `find_package(Threads REQUIRED)`, then link `Threads::Threads`.

## What a thread can run

Any callable:

```cpp
void greet(const std::string& name) { std::cout << name; }

struct Task {
    void operator()() const { std::cout << "functor"; }
};

struct Dog {
    void bark() { std::cout << "Wo Wo"; }
};

void example() {
    std::thread t1{greet, "Hassan"};          // function and arguments
    std::thread t2{[] { greet("lambda"); }};  // lambda
    std::thread t3{Task{}};                   // function object

    auto dog = std::make_shared<Dog>();
    std::thread t4{&Dog::bark, dog};          // method: the shared_ptr keeps dog alive

    t1.join(); t2.join(); t3.join(); t4.join();
}
```

With parentheses, `std::thread t(Task());` declares a *function* (the "most vexing parse"). Use `{}`.

## Passing arguments

Arguments are **copied or moved** into the thread, even if the function takes a reference:

| You write | The thread gets |
| --- | --- |
| `x` | A copy |
| `std::move(x)` | The moved object |
| `std::ref(x)` | A reference. `x` must outlive the thread |

```cpp
void append(std::string& text) { text += "!"; }

void example() {
    std::string text{"hello"};
    std::thread t{append, std::ref(text)};  // without std::ref: does not compile
    t.join();
}
```

`std::ref` does the same for `std::bind`.

## Detach

`detach()` lets a thread run on its own. It can never be joined again, and when `main` ends it is killed without running its destructors. Avoid it, unless losing the work midway is fine.

## Fork-join

Split the work, start the workers, then wait for them all:

```cpp
void example() {
    std::vector<std::thread> workers;
    for (int i = 0; i < 5; i++) {
        workers.emplace_back([i] { /* work on part i */ });  // i by value!
    }
    for (auto& worker : workers) worker.join();
}
```

Starting a thread is expensive. For small amounts of work, one thread is often faster.
