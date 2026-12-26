# Desktop

## Desktop entries

To make a program appear in the applications window, add a `.desktop` file to one of:

- `~/.local/share/applications` (recommended, no root needed)
- `/usr/share/applications`

No `chmod +x` needed. Example:

```ini
[Desktop Entry]
Version=1.0
Type=Application
Terminal=false
Exec=/home/hassan/programs/code/bin/code
Name=vscode
Comment=run vs code
Icon=/home/hassan/programs/code/resources/app/resources/linux/code.png
```
