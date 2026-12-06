# Python Statements

## 1. Introduction to Statements

A **statement** is a single instruction that Python can understand and execute.

A Python program is built by combining these instructions to perform different tasks, such as displaying information, calculating values, or storing data.

For example:

```python
print("Welcome to Python!")
```

The `print()` function tells Python to display the given message in the output.

### How Does Python Separate Statements?

Python uses line breaks to distinguish one statement from another. This means you can normally write a statement without adding any special ending character.

For example:

```python
print("First statement")
print("Second statement")
```

Unlike programming languages such as C and Java, Python does not require a semicolon (`;`) at the end of each line.

---

## 2. Executing Multiple Statements

You can write as many statements as needed in a Python program.

Python follows the **top-to-bottom execution order**, meaning that instructions are processed in the same sequence as they appear in the source code.

### Example

```python
print("Starting the program...")
print("Python is easy to learn.")
print("Program finished.")
```

**Output:**

```text
Starting the program...
Python is easy to learn.
Program finished.
```

### Understanding the Execution Order

In this example, Python performs three operations:

1. Displays a message indicating that the program has started.
2. Prints a sentence about Python.
3. Displays a final message.

Each instruction is executed separately, and Python moves to the next statement after completing the previous one.

---

## 3. Using Semicolons (`;`)

Although Python separates statements using line breaks, it also allows you to write multiple statements on the same line.

To do this, you can use a semicolon (`;`) as a separator.

### Example

```python
print("Apple"); print("Banana"); print("Orange")
```

**Output:**

```text
Apple
Banana
Orange
```

This approach works, but it is not commonly preferred in Python.

Keeping statements on separate lines makes programs easier to read, debug, and maintain.

---

## 4. Syntax Errors When Separating Statements

Python needs a valid separator between statements.

If two instructions are placed next to each other on the same line without a newline or semicolon, Python cannot interpret the code correctly.

### Incorrect Example

```python
print("Hello") print("World")
```

**Error:**

```text
SyntaxError: invalid syntax
```

### Correct Example

```python
print("Hello")
print("World")
```

Alternatively, you can use a semicolon:

```python
print("Hello"); print("World")
```

---

## 5. Key Points to Remember

- A statement represents an instruction that Python executes.
- Python generally separates statements using line breaks.
- Statements are normally executed sequentially, from top to bottom.
- Semicolons can separate multiple statements on a single line.
- Using one statement per line is the recommended coding style.
- Writing statements without proper separators results in a syntax error.
