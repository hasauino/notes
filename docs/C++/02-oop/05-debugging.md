# Debugging

## Sanitizers

The fastest way to find memory and threading bugs. The compiler adds run-time checks:

```bash
g++ -g -fsanitize=address,undefined main.cpp && ./a.out
g++ -g -fsanitize=thread main.cpp && ./a.out
```

| Sanitizer | Finds |
| --- | --- |
| `address` | Use after free, out of bounds, double free, leaks (on Linux) |
| `undefined` | Undefined behavior, such as signed overflow and null dereference |
| `thread` | Data races. Cannot be combined with `address` |

## Valgrind Memcheck

Needs no recompilation, but is much slower. Build with `-g` to get line numbers.

```bash
valgrind --leak-check=full --show-leak-kinds=all --track-origins=yes \
  --log-file=valgrind-out.txt ./a.out
```

## GDB

Build with debug symbols and no optimization:

```bash
g++ -g -O0 main.cpp                      # or
cmake -B build -DCMAKE_BUILD_TYPE=Debug
```

| Command | Action |
| --- | --- |
| `gdb ./a.out`, then `run` | Start |
| `break main.cpp:12` | Breakpoint. Add `if i == 5` for a condition |
| `watch x` | Stop when `x` changes |
| `next`, `step`, `finish` | Step over, into, out |
| `continue` | Run to the next breakpoint |
| `print x`, `info locals` | Inspect variables |
| `backtrace`, `frame 2` | Show the call stack, select a frame |
| `x/8xb &x` | Read memory: 8 bytes in hex at the address of `x` |
| `info threads`, `thread 2` | List threads, switch thread |

### In VS Code

`.vscode/launch.json`:

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "gdb",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/build/test",
            "args": [],
            "cwd": "${workspaceFolder}",
            "MIMode": "gdb",
            "setupCommands": [
                {
                    "description": "Enable pretty-printing",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ]
        }
    ]
}
```
