# Classes

## Anatomy

```cpp
class Account {
   public:
    explicit Account(std::string owner, double balance = 0.0)
        : owner_{std::move(owner)}, balance_{balance} {  // initializer list
        ++count_;
    }

    double balance() const { return balance_; }  // const: does not modify the object

    void deposit(double amount) {
        if (amount <= 0) throw std::invalid_argument{"amount must be positive"};
        balance_ += amount;
    }

    static int count() { return count_; }  // belongs to the class: Account::count()

   private:
    std::string owner_;
    double balance_;
    inline static int count_ = 0;  // one copy, shared by all objects
};
```

- **Encapsulation**: keep data private and protect the class's *invariants* (rules that must always hold) in its methods.
- **Abstraction**: expose what it does, hide how.
- `struct` and `class` differ only in default access: public vs private. Use a `struct` when there is no invariant to protect.
- Prefer an **initializer list** to assignment in the constructor body. It is required for `const` members, references and members without a default constructor.
- Members are initialized in the order they are **declared**, not the order in the list.
- Mark single-argument constructors `explicit` to prevent surprise conversions.
- Mark every method that does not modify the object `const`. Only those can be called on a `const` object.

## Access modifiers

| | Same class | Derived class | Outside |
| --- | --- | --- | --- |
| `public` | yes | yes | yes |
| `protected` | yes | yes | no |
| `private` | yes | no | no |

A `friend` function or class can access private members. Use it sparingly.

## Operator overloading

```cpp
class Box {
   public:
    explicit Box(double length) : length_{length} {}

    double volume() const { return length_ * length_ * length_; }

    Box& operator+=(const Box& other) {
        length_ += other.length_;
        return *this;  // allows chaining
    }

    friend Box operator+(Box a, const Box& b) { return a += b; }

    friend std::ostream& operator<<(std::ostream& os, const Box& b) {
        return os << "Box(" << b.length_ << ")";
    }

   private:
    double length_;
};

void example() {
    Box sum = Box{3.0} + Box{1.0};
    std::cout << sum << '\n';  // Box(4)
}
```

- Take operands by `const&` and leave them unchanged.
- Binary operators as non-members treat both sides the same.
- In C++20, `auto operator<=>(const T&) const = default;` generates all the comparisons.
