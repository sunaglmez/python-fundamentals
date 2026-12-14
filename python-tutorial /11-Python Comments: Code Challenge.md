# Python Comments: Code Challenge

## Practice: Working with Comments

### Objective

Practice creating single-line comments, disabling code execution, and writing multiline comments in Python.

### Instructions

Complete the following tasks:

1. Create a single-line comment containing the text `This is a comment`.
2. Use the `#` symbol to prevent the following instruction from running:
   ```python
   print("This should not run")
   ```
3. Write a multiline comment using triple double quotes (`"""`) with the following text:

   ```text
   This is
   a multiline
   comment
   ```

### Solution

```python
# This is a comment

# print("This should not run")

"""
This is
a multiline
comment
"""
```

### Explanation

- **Single-line comment:** The `#` symbol tells Python to ignore the rest of that line.
- **Disabled code:** Adding `#` before a Python instruction prevents it from being executed.
- **Multiline text:** Triple quotes allow text to span multiple lines. In this example, the string is not assigned to a variable, so it does not produce any output.

### Key Takeaway

Comments are useful for documenting code, improving readability, and temporarily disabling instructions during testing.
