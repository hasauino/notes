# Memory Model

## Memory hierarchy

From fastest and smallest to slowest and largest: registers → L1 → L2 → L3 cache → RAM → disk.

![Typical access times, from the L1 cache to a network round trip](../imgs/memory_speeds.png)

The numbers are old, but the ratios are what matters: reaching RAM costs around 200 times more than the L1 cache, and a disk seek around 100,000 times more than RAM.

## Cache

The hardware manages the cache, but your access pattern decides how well it works. Data moves in **cache lines**, usually 64 bytes.

- **Temporal locality**: recently used data is likely to be used again.
- **Spatial locality**: data near recently used data is likely to be used next.

```cpp
// matrix stored row by row in one block
void fill(int* matrix, std::size_t rows, std::size_t cols) {
    // fast: walks memory in order
    for (std::size_t i = 0; i < rows; i++)
        for (std::size_t j = 0; j < cols; j++)
            matrix[i * cols + j] = 1;

    // slow: jumps a full row on every step
    for (std::size_t j = 0; j < cols; j++)
        for (std::size_t i = 0; i < rows; i++)
            matrix[i * cols + j] = 1;
}
```

This is also why `vector` usually beats `list`.

## Virtual memory

Each process sees its own address space. The CPU and the OS map it, in **pages** (often 4 KB), to physical memory.

Why:

- **Isolation**: processes cannot touch each other's memory.
- **No fragmentation problem**: contiguous virtual pages can be scattered in RAM.
- **More than the RAM**: rarely used pages can be moved to disk (**swap**).

A **page fault** happens when a program accesses a page that is not mapped in RAM yet. The OS loads it and the program continues. If the access is invalid, you get a segmentation fault.

```bash
free -h          # RAM and swap usage
swapon --show    # swap files and partitions
```

## Process memory layout

From high to low addresses:

| Section | Holds | Lifetime |
| --- | --- | --- |
| Kernel | Reserved for the OS | |
| **Stack** ↓ | Local variables, parameters, return addresses | Until the scope ends |
| **Heap** ↑ | Dynamic allocations | Until freed |
| BSS | Zero-initialized globals and statics | Whole program |
| Data | Globals and statics with an initial value | Whole program |
| Text | Program code, read-only | Whole program |

## Stack vs heap

| | Stack | Heap |
| --- | --- | --- |
| Allocation | Automatic, very cheap | Manual or smart pointer, slower |
| Size | Small and fixed (8 MB on Linux by default) | Limited by the system |
| Per thread | One each | Shared by all |
| Typical failure | Overflow from deep recursion or big arrays | Leaks, fragmentation, dangling pointers |

Use the stack by default. Use the heap when the size is unknown or large, or when the object must outlive its scope.

## Pointer arithmetic

A pointer moves in steps of `sizeof(T)`, not in bytes:

```cpp
int a[]{10, 20, 30};
int* p = a;          // an array decays to a pointer to its first element

int second = *(p + 1);        // 20, same as p[1]
auto count = (a + 3) - p;     // 3 elements
```

Going outside the array is undefined behavior. The one exception is forming, but not reading, the address one past the end.
