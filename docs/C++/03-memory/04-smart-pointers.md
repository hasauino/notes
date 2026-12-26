# Smart Pointers

## RAII

*Resource Acquisition Is Initialization*: acquire the resource in the constructor, release it in the destructor. The scope then guarantees the release, even with early returns and exceptions.

It works for memory, files, sockets, locks and so on. Examples: `unique_ptr`, `fstream`, `lock_guard`.

:::tip

The smart pointer itself lives on the stack (or as a member). Never allocate one with `new`.

:::

## Which one?

| Type | Ownership | Cost |
| --- | --- | --- |
| `unique_ptr` | One owner. Move only | Same as a raw pointer |
| `shared_ptr` | Several owners. Freed with the last one | Control block, atomic reference count |
| `weak_ptr` | None. Observes a `shared_ptr` | |
| Raw `T*` or `T&` | None. Just uses the object | |

Start with `unique_ptr`. It converts to a `shared_ptr` later if needed, but not the other way around.

## `unique_ptr`

```cpp
auto a = std::make_unique<int>(5);
// auto b = a;           // error: cannot be copied
auto b = std::move(a);   // a is now nullptr

*b;                      // access
b.get();                 // raw pointer, b still owns it
b.reset();               // free now

auto array = std::make_unique<int[]>(10);
```

## `shared_ptr`

```cpp
auto a = std::make_shared<int>(5);
auto b = a;              // two owners
a.use_count();           // 2
a.reset(new int{10});    // a owns a new object, b keeps the old one
```

The reference count is thread-safe. **The object it points to is not.**

## `weak_ptr`

Use it to observe without keeping the object alive, and to break **reference cycles**: two objects holding a `shared_ptr` to each other are never freed.

```cpp
struct Node {
    std::shared_ptr<Node> child;
    std::weak_ptr<Node> parent;  // a shared_ptr here would leak both
};

void example(std::weak_ptr<Node> weak) {
    if (auto node = weak.lock()) {
        // node is a shared_ptr: safe to use here
    } else {
        // expired
    }
}
```

## Prefer `make_unique` and `make_shared`

- No naked `new`, and the type is written once.
- `make_shared` does one allocation instead of two (object and control block).

## Conversions

```cpp
std::unique_ptr<int> unique = std::make_unique<int>(1);
std::shared_ptr<int> shared = std::move(unique);   // unique -> shared
std::weak_ptr<int> weak = shared;                  // shared -> weak
std::shared_ptr<int> again = weak.lock();          // weak -> shared
int* raw = shared.get();                           // any -> raw: never delete it!
```

## Passing to functions

The signature says what happens to the ownership:

| Parameter | Meaning |
| --- | --- |
| `const T&` or `T&` | Uses the object. **The usual choice** |
| `T*` | Same, but may be `nullptr` |
| `unique_ptr<T>` | Takes ownership (sink). Call it with `std::move` |
| `unique_ptr<T>&` | May replace the caller's object |
| `shared_ptr<T>` | Shares ownership, keeps a copy |
| `shared_ptr<T>&` | May replace the caller's pointer |

Return a `unique_ptr` by value to give ownership to the caller. No `std::move` needed.

## `enable_shared_from_this`

Gets a `shared_ptr` from `this`. Writing `std::shared_ptr<T>(this)` instead would create a second, independent count, and a double free.

```cpp
struct Vehicle : std::enable_shared_from_this<Vehicle> {
    std::shared_ptr<Vehicle> self() { return shared_from_this(); }
};

void example() {
    auto car = std::make_shared<Vehicle>();  // must already be owned by a shared_ptr
    auto same = car->self();                 // use_count is 2
}
```

Typical use: an object starts a thread on one of its own methods and must stay alive until it ends.
