# Python Comments

## 1. What Are Comments?

Comments are notes written inside source code to provide additional information about how a program works.

They are useful for several reasons:

- **Documentation:** They help explain the purpose of specific code sections.
- **Readability:** They make programs easier to understand, especially when the code becomes longer.
- **Testing:** They allow you to temporarily disable certain instructions without deleting them.

Comments are not executed as part of the program. Python simply skips them when running the code.

---

## 2. Writing Single-Line Comments

In Python, the hash symbol (`#`) is used to create a comment.

Everything written after this symbol on the same line is treated as a comment.

### Example

```python
# Display a welcome message
print("Welcome to Python!")
```

**Output:**

```text
Welcome to Python!
```

The first line is ignored by Python, while the `print()` statement is executed normally.

### Comments at the End of a Line

You can also write a comment after an instruction instead of placing it on a separate line.

```python
print("Learning Python is fun!")  # Display a message
```

Python executes the instruction before the `#` symbol and ignores everything after it.

---

## 3. Using Comments to Disable Code

Comments are not only useful for explanations. They can also temporarily prevent a line of code from running.

This technique is helpful when testing a program or debugging an issue.

### Example

```python
# print("This message will not appear.")
print("This message will be displayed.")
```

**Output:**

```text
This message will be displayed.
```

The first instruction is inactive because it starts with `#`. Removing the symbol makes the instruction executable again.

---

## 4. Multiline Comments

Python does not provide a separate syntax specifically designed for multiline comments.

However, there are two common ways to write notes across multiple lines.

### Method 1: Using `#` on Every Line

You can start each comment line with a hash symbol.

```python
# This program demonstrates
# how comments work
# across multiple lines.

print("Hello from Python!")
```

This is the standard and recommended approach for multiline comments.

### Method 2: Using Triple Quotes

You can also write multiple lines inside triple quotes (`'''` or `"""`).

```python
"""
This is a multiline string.
It contains several lines of text.
It is not assigned to a variable.
"""

print("Hello from Python!")
```

Python treats this as a string literal rather than a true comment. When such a string is not assigned or used, it generally has no effect on the program's output.

**Important:** Triple-quoted strings are commonly used for documentation strings (docstrings), but they should not be confused with actual comments.

---

## 5. Comments: Important Rules

| Rule | Description |
|---|---|
| `#` | Begins a single-line comment. |
| End-of-line comments | Can be written after Python instructions. |
| Multiline comments | Usually created by adding `#` to each line. |
| Disabled code | Placing `#` before an instruction prevents its execution. |
| Triple quotes | Create multiline strings, not technically comments. |

---

## 6. Key Takeaways

- Comments help developers understand and maintain code.
- Python ignores text following `#` on the same line.
- Comments can be used to temporarily disable instructions.
- Multiple lines can be commented out by using `#` on each line.
- Triple-quoted strings are not technically comments, even though they can sometimes be used for similar purposes.

**Remember:** The `#` symbol is the standard way to write comments in Python.
