---
sidebar_label: Overview
---

# C++ Overview

Recap notes, organized to follow Udacity's [C++ Nanodegree](https://www.udacity.com/course/c-plus-plus-nanodegree--nd213) (nd213).

| Course | Lesson | Notes |
| --- | --- | --- |
| **1. Foundations** | Introduction to the C++ language | [Language basics](./01-foundations/01-basics.md), [Strings & I/O](./01-foundations/02-strings-io.md), [Containers, algorithms & lambdas](./01-foundations/03-containers-lambdas.md) |
| | Writing multi-file programs | [Multi-file programs](./01-foundations/04-multifile.md) |
| | A* search | [A* search](./01-foundations/05-a-star.md) |
| **2. OOP** | Introduction to OOP | [Classes](./02-oop/01-classes.md) |
| | Access modifiers & inheritance | [Inheritance & polymorphism](./02-oop/02-inheritance-polymorphism.md) |
| | Polymorphism & templates | [Templates](./02-oop/03-templates.md) |
| | Error handling & debugging | [Error handling](./02-oop/04-error-handling.md), [Debugging](./02-oop/05-debugging.md) |
| **3. Memory** | Memory types, variables & memory | [Memory model](./03-memory/01-memory-model.md) |
| | Dynamic allocation (the heap) | [Dynamic memory](./03-memory/02-dynamic-memory.md) |
| | Resource copying policies | [Copy & move](./03-memory/03-copy-move.md) |
| | Smart pointers | [Smart pointers](./03-memory/04-smart-pointers.md) |
| **4. Concurrency** | Managing threads | [Threads](./04-concurrency/01-threads.md) |
| | Passing data between threads | [Futures, tasks & data races](./04-concurrency/02-futures-tasks.md) |
| | Mutexes, locks & condition variables | [Mutexes & condition variables](./04-concurrency/03-mutexes-condition-variables.md) |

Projects: OpenStreetMap route planner (A*), Linux system monitor (OOP), chatbot (smart pointers and move semantics), traffic simulation (concurrency).

For naming and formatting, see the [style cheat sheet](./06-style.md).

## Rules worth remembering

- Initialize with `{}`: it rejects narrowing conversions.
- Pass big inputs by `const T&`. Return by value.
- Tie every resource to an object's lifetime (RAII). No naked `new`/`delete`.
- Aim for the **rule of zero**. If you write a destructor, you need the **rule of five**.
- Prefer `unique_ptr`. Use `shared_ptr` only when ownership is really shared.
- A polymorphic base class needs a `virtual` destructor.
- Lock with `lock_guard`/`scoped_lock`, never `mutex.lock()`. Wait on condition variables with a predicate.

Reference: [cppreference](https://en.cppreference.com), [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines).
