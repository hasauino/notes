# Mutexes & Condition Variables

## Mutex

*Mutual exclusion*: only one thread at a time can hold it. Protect **every** access to the shared data, reads included.

```cpp
class Counter {
   public:
    void increment() {
        std::lock_guard lock{mutex_};
        ++value_;
    }  // unlocked here, even after an exception
    int value() const {
        std::lock_guard lock{mutex_};
        return value_;
    }

   private:
    mutable std::mutex mutex_;  // mutable: lockable in const methods
    int value_ = 0;
};
```

| Mutex | Adds |
| --- | --- |
| `mutex` | `lock()`, `unlock()`, `try_lock()` |
| `timed_mutex` | `try_lock_for()`, `try_lock_until()` |
| `recursive_mutex` | The same thread can lock it again |
| `recursive_timed_mutex` | Both of the above |
| `shared_mutex` | Many readers or one writer |

## Locks

Never call `lock()` and `unlock()` yourself. Use an RAII lock:

| Lock | Use it for |
| --- | --- |
| `lock_guard` | One mutex, for a whole scope. **The default** |
| `scoped_lock` | Several mutexes at once, without deadlock |
| `unique_lock` | Unlocking early, re-locking, condition variables |
| `shared_lock` | Reading with a `shared_mutex` |

```cpp
void example(std::mutex& mutex) {
    std::unique_lock lock{mutex};
    // ... use the shared data ...
    lock.unlock();
    // ... slow work, without holding up others ...
    lock.lock();
}
```

Keep the locked section short: no I/O, no slow work, and no calls to unknown code.

## Deadlocks

**1. The unlock never happens.** An exception or early return skips it. An RAII lock solves this.

```cpp
void bad(std::mutex& mutex) {
    mutex.lock();
    throw std::runtime_error{"oops"};  // never unlocked: everyone else waits forever
    mutex.unlock();
}
```

**2. Circular wait.** Each thread holds what the other needs:

```cpp
std::mutex m1, m2;

void thread_a() { std::lock_guard a{m1}; std::lock_guard b{m2}; }
void thread_b() { std::lock_guard b{m2}; std::lock_guard a{m1}; }  // opposite order
```

Always lock in the same order, or lock both together:

```cpp
void safe(std::mutex& m1, std::mutex& m2) {
    std::scoped_lock lock{m1, m2};  // C++17, any order is fine
}
```

Before C++17: `std::lock(m1, m2)`, then a `std::lock_guard` with `std::adopt_lock` for each one.

## Condition variables

Let a thread sleep until something changes, instead of checking in a loop.

- **Waiting side**: lock with a `unique_lock`, then `wait(lock, predicate)`. It releases the lock while sleeping and takes it back before returning.
- **Notifying side**: change the data under the lock, then call `notify_one()` or `notify_all()`.

:::danger Always pass a predicate

A wait can wake up for no reason (*spurious wakeup*), and a notification sent before the wait starts is lost. The predicate handles both.

:::

## Message queue

The classic combination: safe communication between any number of producers and consumers.

```cpp
#include <condition_variable>
#include <iostream>
#include <mutex>
#include <queue>
#include <thread>

template <typename T>
class MessageQueue {
   public:
    void send(T message) {
        {
            std::lock_guard lock{mutex_};
            queue_.push(std::move(message));
        }  // unlock first, so the woken thread can start right away
        condition_.notify_one();
    }

    T receive() {
        std::unique_lock lock{mutex_};
        condition_.wait(lock, [this] { return !queue_.empty(); });
        T message = std::move(queue_.front());
        queue_.pop();
        return message;
    }

   private:
    std::queue<T> queue_;
    std::mutex mutex_;
    std::condition_variable condition_;
};

int main() {
    MessageQueue<int> queue;

    std::thread producer{[&queue] {
        for (int i = 1; i <= 3; i++) queue.send(i);
        queue.send(-1);  // tells the consumer to stop
    }};
    std::thread consumer{[&queue] {
        for (int n = queue.receive(); n != -1; n = queue.receive()) {
            std::cout << "got " << n << '\n';
        }
    }};

    producer.join();
    consumer.join();
}
```
