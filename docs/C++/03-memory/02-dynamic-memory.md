# Dynamic Memory

:::tip

This explains what happens underneath. In everyday code, use containers and [smart pointers](./04-smart-pointers.md).

:::

## `new` / `delete` vs `malloc` / `free`

| | `new` / `delete` | `malloc` / `free` |
| --- | --- | --- |
| What it is | C++ operator, can be overloaded | C function |
| Constructor / destructor | Called | **Not called** |
| Returns | The right type | `void*`, needs a cast |
| On failure | Throws `std::bad_alloc` | Returns `NULL` |

```cpp
struct Person {
    std::string name;
    double age;
};

void cpp_way() {
    auto* one = new Person{"Hassan", 33};
    delete one;

    auto* many = new Person[10];
    delete[] many;  // array form: must match new[]
}

void c_way() {
    // only for trivial types: no constructor will run
    int* p = static_cast<int*>(std::malloc(2 * sizeof(int)));   // uninitialized
    int* z = static_cast<int*>(std::calloc(10, sizeof(int)));   // zeroed

    // realloc may move the block; on failure the old one is still valid
    if (auto* bigger = static_cast<int*>(std::realloc(p, 4 * sizeof(int)))) p = bigger;

    std::free(p);
    std::free(z);
}
```

## Classic mistakes

| Mistake | Cause |
| --- | --- |
| Memory leak | Never freed, or an exception/early return skipped the `delete` |
| Double free | Two owners deleting the same memory |
| Dangling pointer | Used after `delete`, or after the scope of a local ended |
| Mismatched free | `new[]` with `delete`, or `malloc` with `delete` |
| Buffer overflow | Writing past the allocated size |
| Uninitialized read | `new int` instead of `new int{}` |

All but the leak are undefined behavior: they may seem to work. Find them with [sanitizers or Valgrind](../02-oop/05-debugging.md).

## Placement `new`

Constructs an object in memory you already have. Used in containers, memory pools and embedded code.

```cpp
void example() {
    void* memory = std::malloc(sizeof(Person));
    auto* p = new (memory) Person{"Hassan", 33};
    p->~Person();       // the destructor must be called by hand
    std::free(memory);  // not delete: the memory came from malloc
}
```

## Overloading `new` and `delete`

Lets a class control its allocation, for example with a pool or to trace it. They only handle raw memory. Constructors and destructors still run as usual.

```cpp
class Traced {
   public:
    void* operator new(std::size_t size) {
        std::printf("allocating %zu bytes\n", size);
        if (void* p = std::malloc(size)) return p;
        throw std::bad_alloc{};
    }
    void operator delete(void* p) noexcept {
        std::printf("freeing\n");
        std::free(p);
    }
    // arrays use operator new[] and operator delete[]
};
```
