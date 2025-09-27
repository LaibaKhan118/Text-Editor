# Kilo Text Editor (C Implementation)

This is a minimal, terminal-based text editor written in C, following the popular [“Build Your Own Text Editor”](https://viewsourcecode.org/snaptoken/kilo/) tutorial by [Antirez](https://github.com/antirez).

It mimics features found in editors like `nano` or `vim`, using low-level terminal handling through `termios` and other Unix system calls.

## ✨ Features

- Raw mode terminal handling
- Cursor movement with arrow keys
- Text editing: insert, delete, and save
- File loading and saving
- Status bar
- Syntax highlighting (for C files)
- Tab handling and soft-wrapping
- Search functionality

## 🛠️ Build & Run

**Requirements:**
- GCC or Clang
- Unix-like environment (Linux/macOS or WSL on Windows)
- Make (optional, but recommended)

### Compile using `gcc`:

```bash
gcc -o kilo kilo.c -Wall
````

Or using `make`:

```bash
make
```

### Run:

```bash
./kilo filename.txt
```

Replace `filename.txt` with the file you want to edit. If the file does not exist, it will be created on save.

## 📂 File Structure

```
kilo.c           # Main editor code
README.md        # You're here!
Makefile         # Optional make support
```

## ⌨️ Controls

| Key          | Action                  |
| ------------ | ----------------------- |
| Ctrl + Q     | Quit editor             |
| Ctrl + S     | Save file               |
| Arrow Keys   | Move cursor             |
| Page Up/Down | Scroll through the file |
| Ctrl + F     | Search                  |

## 🧠 What I Learned

* Low-level terminal control using `termios`
* Raw input mode handling
* Memory management in C
* ANSI escape sequences for terminal output
* Implementing features like tab expansion, search, and syntax highlighting from scratch

## Images
### New Text File
<img width="1354" height="705" alt="image" src="https://github.com/user-attachments/assets/ae66cc87-aa15-443b-9023-583a70102949" />
<img width="1354" height="697" alt="image (1)" src="https://github.com/user-attachments/assets/eab43a77-e08e-4709-a751-3757d30ebe6f" />

### C Code File
<img width="1353" height="708" alt="image (2)" src="https://github.com/user-attachments/assets/8c3eaa7c-3b67-4671-b403-f4f2302bce8c" />


## 🔗 Credits

* Based on [Kilo by Salvatore Sanfilippo (Antirez)](https://github.com/antirez/kilo)
* Step-by-step guidance from [View Source Code](https://viewsourcecode.org/snaptoken/kilo/)
