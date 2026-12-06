# 01 - Python Introduction & Getting Started

---

## Overview

Python is a high-level, general-purpose programming language created by Guido van Rossum and first released in 1991. Thanks to its clean design and flexibility, it is widely used across several core domains:

* **Backend Web Development**
* **Data Science, Mathematics & Big Data**
* **System Scripting & Automation**
* **Software Prototyping & Production Applications**

---

## Key Characteristics

* **Cross-Platform:** Runs smoothly on Windows, macOS, Linux, and embedded devices (such as Raspberry Pi).
* **Interpreted Execution:** Source files (`.py`) are executed line by line directly through the Python interpreter without a separate compilation step, making testing and prototyping fast.
* **Multi-Paradigm:** Supports procedural, object-oriented, and functional programming styles.
* **Rich Ecosystem:** Connects effortlessly to databases, local file systems, and external APIs.

---

## Syntax Highlights

* **Readability First:** Designed to mirror plain English, enabling complex logic to be written in fewer lines of code.
* **Newlines Over Semicolons:** Statements conclude with a new line rather than semicolons (`;`).
* **Indentation for Scope:** Relies on whitespace indentation instead of curly braces (`{}`) to define code blocks in loops, functions, and classes.

---

## Environment Setup & Verification

Many macOS and Linux systems come with Python pre-installed, while Windows users may need to install it manually from [python.org](https://www.python.org/).

To verify your installation and check the active version from your terminal or command prompt:

```bash
python --version
# Alternative command on some Windows setups:
py --version
```

You can also inspect the exact runtime version directly inside a script using the built-in `sys` module:

```python
import sys

print(sys.version)
```

---

## Running Python Code

### 1. Executing a Script File

Write your code in any text editor, save it with a `.py` extension (e.g., `hello.py`), and run it via the command line:

```python
# hello.py
print("Hello, World!")
```

```bash
python hello.py
```

### 2. Interactive Command Line (REPL)

For quick tests and single-line experiments without creating a file, launch the Python interactive shell directly from your terminal:

```bash
python
```

```python
>>> print("Hello, World!")
Hello, World!
>>> exit()
```

---

*Note: Core concepts summarized and adapted from the W3Schools Python Introduction & Getting Started guides.*
