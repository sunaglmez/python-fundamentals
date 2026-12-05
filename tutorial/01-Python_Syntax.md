# 01 - Python Syntax

## Executing Python Code

Python code can be run in two primary ways:

* **Interactive Shell (REPL):** Typing statements directly into the command line for immediate execution.
* **Script Files:** Writing code in a dedicated file saved with a `.py` extension and executing it via the terminal (`python script_name.py`).

```python
>>> print("Hello, World!")
Hello, World!
```

## Indentation (Code Blocks)

In many programming languages, whitespace indentation is used purely to make code visually readable. In Python, however, **indentation is a strict syntax rule** used to define code blocks (such as loops, conditionals, and functions).

* **Minimum Requirement:** You must use at least one space, though **four spaces** per indentation level is the standard convention.
* **Consistency:** Every statement within the same code block must share the exact same number of leading spaces, or Python will raise an `IndentationError`.

### Valid Indentation

```python
if 10 > 5:
    print("Ten is greater than five!")
```

### Invalid Indentation (Syntax Error)

```python
# Missing indentation
if 10 > 5:
print("This will trigger an IndentationError")

# Inconsistent spacing within the same block
if 10 > 5:
  print("Two spaces")
      print("Six spaces - this causes an error")
```

## Variables

Python uses dynamic typing and does not require a specific keyword or command to declare a variable. A variable is instantiated the exact moment a value is assigned to it using the `=` operator.

```python
count = 10
greeting = "Welcome to Python"
```

## Comments

Comments allow you to leave notes and documentation directly inside your source code. Any line or trailing text starting with a hash symbol (`#`) is completely ignored by the Python interpreter during execution.

```python
# Print a welcome message to the console
print("Hello, World!")  # Inline comments are also supported
```

---

*Note: Core concepts summarized and adapted from the W3Schools Python Syntax guide.*
