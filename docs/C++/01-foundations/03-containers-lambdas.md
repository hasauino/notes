# Containers, Algorithms & Lambdas

## Choosing a container

| Container | Structure | Use it for |
| --- | --- | --- |
| `vector` | Contiguous, growable | **The default** |
| `array` | Contiguous, fixed size | Size known at compile time |
| `deque` | Chunks | Fast push/pop at both ends |
| `list` | Linked nodes | Stable iterators, splicing. Rarely worth it (poor cache use) |
| `map`, `set` | Balanced tree, O(log n) | Sorted keys |
| `unordered_map`, `unordered_set` | Hash table, O(1) average | Fast lookup |
| `queue`, `stack`, `priority_queue` | Adapters | FIFO, LIFO, largest first |

## `vector`

```cpp
std::vector<int> v{1, 2, 3};

v.push_back(4);
v.size();
v.back();      // last element
v[10];         // no bounds check: undefined behavior!
v.at(1);       // checked: throws std::out_of_range
v.reserve(100);  // allocate once up front
```

- `size` is the number of elements, `capacity` is the allocated room. Growing past the capacity reallocates and moves everything.
- Reallocation **invalidates** iterators, pointers and references to elements.
- `emplace_back(args...)` constructs the element in place.
- 2D grid: `std::vector<std::vector<int>> grid(rows, std::vector<int>(cols, 0));`

To see how a vector is built, look at the [rule of five example](../03-memory/03-copy-move.md#example-a-small-vector).

## `map`

```cpp
std::unordered_map<std::string, int> ages{{"Hassan", 33}};

ages["Sara"] = 30;       // inserts or updates
ages["nobody"];          // careful: [] inserts a default value
ages.contains("Sara");   // C++20

if (auto it = ages.find("Hassan"); it != ages.end()) {
    std::cout << it->second;
}
```

## Algorithms

```cpp
std::vector<int> v{3, 1, 2};

std::sort(v.begin(), v.end());
std::sort(v.begin(), v.end(), [](int a, int b) { return a > b; });  // descending

auto it = std::find(v.begin(), v.end(), 2);
bool any = std::any_of(v.begin(), v.end(), [](int n) { return n > 2; });
int sum = std::accumulate(v.begin(), v.end(), 0);  // <numeric>

// erase-remove. C++20: std::erase_if(v, pred)
v.erase(std::remove(v.begin(), v.end(), 2), v.end());
```

## Lambdas

`[captures](parameters) -> return_type { body }`

```cpp
int a = 10, b = 20;

auto add  = [](int x, int y) { return x + y; };         // return type deduced
auto addd = [](int x, int y) -> double { return x + y; };

auto by_value = [a, b] { return a + b; };               // copies, () optional
auto by_ref   = [&a, &b] { a++; return a + b; };        // aliases
auto counter  = [a]() mutable { return ++a; };          // modifies its own copy

auto p = std::make_unique<int>(5);
auto owner = [p = std::move(p)] { return *p; };         // init capture: move in
```

- `[=]` and `[&]` capture everything used. Prefer listing captures.
- The object created by a lambda is a **closure**. Objects that can be called with `()` are **function objects** (functors).
- A reference capture **dangles** if the lambda outlives the variable. This is common with threads and stored callbacks.
- To store any callable: `std::function<int(int, int)> f = add;`
