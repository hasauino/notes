# Strings & I/O

## `std::string`

```cpp
std::string name{"Hassan"};

name[0];               // 'H'
name.size();           // 6
name += " Umari";      // strings are dynamic
name.substr(0, 6);     // "Hassan"
name.c_str();          // const char*, for C APIs

if (name.find("Umari") != std::string::npos) { /* found */ }

std::string s(10, 'a');  // 10 times 'a'

std::stoi("42");         // string -> int (also stod, stol, ...)
std::to_string(42);      // number -> string
```

Raw strings need no escaping and may span lines:

```cpp
std::string quoted = R"(This is a "string"
and a second line)";
```

`std::string_view` is a read-only view that copies nothing. Good for parameters, but it must not outlive the string it views.

## Formatting

C++20 has `std::format`. Before that, use the [{fmt}](https://github.com/fmtlib/fmt) library, which has the same syntax:

```cpp
std::string s = std::format("The answer is {}.", 42);
```

## Streams

| Stream | Header | For |
| --- | --- | --- |
| `cin`, `cout`, `cerr` | `<iostream>` | Terminal |
| `ifstream`, `ofstream` | `<fstream>` | Files |
| `istringstream`, `ostringstream` | `<sstream>` | Strings |

- `>>` skips whitespace and reads one token.
- `std::getline(stream, line)` reads a whole line. A third argument changes the delimiter.
- A stream is `false` once a read fails, so put the read itself in the loop condition.

## Parse a file

The pattern used in the A* and system monitor projects: read a line, then parse it with a string stream.

```cpp
#include <fstream>
#include <iostream>
#include <sstream>
#include <string>
#include <vector>

// "1,0,1,\n" per line -> grid of ints
std::vector<std::vector<int>> read_board(const std::string& path) {
    std::vector<std::vector<int>> board;
    std::ifstream file{path};
    std::string line;
    while (std::getline(file, line)) {
        std::istringstream stream{line};
        std::vector<int> row;
        int n;
        char comma;
        while (stream >> n >> comma) row.push_back(n);
        board.push_back(row);
    }
    return board;  // file closes itself (RAII)
}

int main() {
    for (const auto& row : read_board("board.txt")) {
        for (int cell : row) std::cout << cell << ' ';
        std::cout << '\n';
    }
}
```
