# Inheritance & Polymorphism

## Inheritance or composition?

- **Is-a**: inheritance. A `Dog` is an `Animal`.
- **Has-a**: composition. A `Car` has an `Engine`, stored as a member.

Prefer composition. Inherit to provide a common interface, not just to reuse code.

With `class D : public B`, the access of `B`'s members is kept. `protected` and `private` inheritance reduce it, and are rare.

## Virtual functions

```cpp
class Animal {
   public:
    virtual ~Animal() = default;             // required, see below
    virtual std::string talk() const = 0;    // pure virtual: must be overridden
    virtual std::string name() const { return "animal"; }  // default behavior
};

class Dog : public Animal {
   public:
    std::string talk() const override { return "Wo Wo"; }
    std::string name() const override { return "dog, " + Animal::name(); }  // call the base
};

void example() {
    std::unique_ptr<Animal> pet = std::make_unique<Dog>();
    pet->talk();  // "Wo Wo": chosen at run time from the real type
}
```

- A class with a pure virtual function is **abstract**: it cannot be instantiated. With only pure virtual functions, it is an *interface*.
- Always write `override`: the compiler then catches signature mistakes.
- `final` forbids further overriding or inheritance.
- Run-time dispatch goes through the **vtable**, a per-class table of function pointers. The cost is one extra indirection, and usually no inlining.

:::danger Virtual destructor

Give every polymorphic base class a `virtual` destructor. Deleting a derived object through a base pointer is undefined behavior without it, and the derived destructor typically never runs.

:::

:::caution Object slicing

Polymorphism only works through pointers and references. `Animal a = dog;` would copy only the `Animal` part. The same goes for passing by value, or `catch (std::exception e)`.

:::

## Kinds of polymorphism

| Kind | Mechanism | Resolved |
| --- | --- | --- |
| Overloading | Same name, different parameters | Compile time |
| Templates | Same code, different types | Compile time |
| Overriding | Virtual functions | Run time |

A derived function **hides** all the base overloads with the same name. Bring them back with `using Base::f;`.

## Navigating a hierarchy

```cpp
struct Shape { virtual ~Shape() = default; };
struct Smiley : Shape { void wink() {} };

void example(Shape* shape) {
    if (auto* smiley = dynamic_cast<Smiley*>(shape)) {
        smiley->wink();   // it really is a Smiley
    } else {
        // nullptr: something else
    }
}
```

`dynamic_cast` on a reference throws `std::bad_cast` instead. If you need it often, a virtual function is usually missing.

## Multiple inheritance

The [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) accept it in two cases: to combine [distinct interfaces](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#c135-use-multiple-inheritance-to-represent-multiple-distinct-interfaces), or to combine [implementation attributes](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#c136-use-multiple-inheritance-to-represent-the-union-of-implementation-attributes).

```cpp
struct Talker { virtual ~Talker() = default; virtual std::string talk() const = 0; };
struct Pet    { virtual ~Pet() = default;    virtual std::string sit() const { return "OK!"; } };

struct Cat : Talker, Pet {
    std::string talk() const override { return "Meow"; }
};

void example() {
    Cat cat;
    Talker& talker = cat;  // the same object, seen through either interface
    Pet& pet = cat;
}
```

**Diamond problem**: if two parents share a base, the object holds that base twice. Use `virtual` inheritance (`struct A : virtual Base`) to keep one copy.
