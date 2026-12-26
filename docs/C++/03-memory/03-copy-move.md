# Copy & Move

## The default copy is shallow

The compiler generates a copy that copies each member. For an owning raw pointer, both objects then point to the same memory, and it is freed twice:

```cpp
class Simple {
   public:
    explicit Simple(std::size_t size) : data_{new int[size]} {}
    ~Simple() { delete[] data_; }

   private:
    int* data_;
};

void example() {
    Simple a{10};
    // Simple b{a};  // compiles, but crashes: both destructors delete the same block
}
```

So a class that owns a resource must choose a copying policy.

## Copying policies

| Policy | Copy | Move | Example |
| --- | --- | --- | --- |
| No copy, no move | Deleted | Deleted | `std::mutex`, `std::lock_guard` |
| Exclusive ownership | Deleted | Transfers | `std::unique_ptr`, `std::thread` |
| Deep copy | Duplicates the resource | Transfers | `std::vector`, `std::string` |
| Shared ownership | Adds an owner (reference count) | Transfers | `std::shared_ptr` |

```cpp
class NoCopy {
   public:
    NoCopy() = default;
    NoCopy(const NoCopy&) = delete;
    NoCopy& operator=(const NoCopy&) = delete;  // no move is generated either
};
```

## lvalues and rvalues

- **lvalue**: has a name and an address. It lives on after the expression.
- **rvalue**: a temporary, or something marked as movable.

```cpp
int x = 5;            // x: lvalue, 5: rvalue
int y = x + 1;        // x + 1: rvalue

int& l = x;           // lvalue reference
// int& e = 5;        // error
const int& c = 5;     // OK: const& also binds to temporaries
int&& r = x + 1;      // rvalue reference: extends the temporary's life
```

An rvalue is about to disappear, so its resources can be **stolen** instead of copied. That is move semantics.

## `std::move`

It moves nothing. It only casts to an rvalue, so that the move constructor or move assignment gets chosen.

```cpp
void example() {
    std::string a{"a long string stored on the heap"};
    std::string b = a;             // copy constructor
    std::string c = std::move(a);  // move constructor: a is valid but unspecified
    a = "reused";                  // fine: assign before using it again
    b = c;                         // copy assignment: b already exists
}
```

- A named rvalue reference is itself an lvalue. To pass it on as an rvalue, use `std::move` again.
- Do not write `return std::move(local);`. It prevents copy elision.

## Rule of three, five, zero

- **Three**: if you write a destructor, copy constructor or copy assignment, you need all three.
- **Five**: add the move constructor and move assignment. Writing any of the first three stops the compiler from generating moves, and the class silently copies instead.
- **Zero**: best of all, write none. Use members that manage themselves (`vector`, `string`, smart pointers).

## Example: a small vector

All five operations, for a class that owns heap memory:

```cpp
template <typename T>
class Vector {
   public:
    explicit Vector(std::size_t size) : size_{size}, elem_{new T[size]{}} {}

    Vector(std::initializer_list<T> list) : size_{list.size()}, elem_{new T[list.size()]} {
        std::copy(list.begin(), list.end(), elem_);
    }

    // 1. destructor
    ~Vector() { delete[] elem_; }

    // 2. copy constructor
    Vector(const Vector& other) : size_{other.size_}, elem_{new T[other.size_]} {
        std::copy(other.begin(), other.end(), elem_);
    }

    // 3. copy assignment
    Vector& operator=(const Vector& other) {
        if (this == &other) return *this;
        T* fresh = new T[other.size_];  // allocate first: if it throws, *this is intact
        std::copy(other.begin(), other.end(), fresh);
        delete[] elem_;
        elem_ = fresh;
        size_ = other.size_;
        return *this;
    }

    // 4. move constructor: steal, then leave the source empty
    Vector(Vector&& other) noexcept
        : size_{std::exchange(other.size_, 0)}, elem_{std::exchange(other.elem_, nullptr)} {}

    // 5. move assignment
    Vector& operator=(Vector&& other) noexcept {
        if (this == &other) return *this;
        delete[] elem_;
        size_ = std::exchange(other.size_, 0);
        elem_ = std::exchange(other.elem_, nullptr);
        return *this;
    }

    T& operator[](std::size_t i) { return elem_[i]; }
    const T& operator[](std::size_t i) const { return elem_[i]; }
    std::size_t size() const { return size_; }

    T* begin() { return elem_; }
    T* end() { return elem_ + size_; }
    const T* begin() const { return elem_; }
    const T* end() const { return elem_ + size_; }

   private:
    std::size_t size_;
    T* elem_;
};
```

- Assignments return `*this`, so that `a = b = c` works.
- Check for self-assignment, or `a = a` frees the data it is about to read.
- Mark moves `noexcept`, or `std::vector` copies the elements when it grows.
