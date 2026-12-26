# C++

## IntelliSense

<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd>, then `C/C++: Edit Configurations (UI)`. The C++ standard is set there as well. See the [docs](https://code.visualstudio.com/docs/cpp/config-linux).

`.vscode/c_cpp_properties.json`:

```json
{
    "configurations": [
        {
            "name": "Linux",
            "includePath": ["${workspaceFolder}/**"],
            "compilerPath": "/usr/bin/g++",
            "cStandard": "c17",
            "cppStandard": "c++17",
            "intelliSenseMode": "linux-gcc-x64",
            "compileCommands": "${config:cmake.buildDirectory}/compile_commands.json"
        }
    ],
    "version": 4
}
```

- `compileCommands` lets VS Code find the project's headers. CMake writes the file with `-DCMAKE_EXPORT_COMPILE_COMMANDS=ON`.
- `compilerPath` lets it find the standard library.

## Formatting

Add a `.clang-format` file to the workspace. For a global one, search the settings for `clang_format_style` and set its path:

```
file:/home/hassan/.clang-format
```

## Debugging

See [Debugging with GDB in VS Code](../C++/02-oop/05-debugging.md#in-vs-code).
