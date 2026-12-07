# Python Output – The `print()` Function

## 1. Displaying Text with `print()`

In Python, the `print()` function is used to show information in the output screen. It can display text, numbers, and other values.

### Example

```python
print("Welcome to my Python program!")
```

**Output:**

```text
Welcome to my Python program!
```

You can also use `print()` multiple times in the same program. By default, every function call displays its content on a separate line.

### Example

```python
print("My name is Alex.")
print("I am studying programming.")
print("Python is easy to understand.")
```

**Output:**

```text
My name is Alex.
I am studying programming.
Python is easy to understand.
```

---

## 2. Using Single and Double Quotes

When displaying text in Python, you must enclose the string in quotation marks.

Python supports two types of quotation marks:

- Double quotes: `" "`
- Single quotes: `' '`

Both options work in the same way when defining a string.

### Example

```python
print("Python is a programming language.")
print('I enjoy writing Python code.')
```

**Output:**

```text
Python is a programming language.
I enjoy writing Python code.
```

You must remember to include quotation marks around text. Otherwise, Python may interpret the text as an identifier or invalid syntax.

### Incorrect Example

```python
print(Welcome to programming)
```

**Result:**

```text
SyntaxError
```

The error occurs because the text is not enclosed in quotation marks.

---

## 3. Printing Multiple Values on the Same Line

Normally, each `print()` statement moves the cursor to the next line after displaying its content.

However, you can change this behavior by using the `end` parameter.

The `end` parameter specifies what Python should display at the end of a `print()` statement. Its default value is a newline character (`\n`).

### Example

```python
print("Good morning!", end=" ")
print("How are you today?")
```

**Output:**

```text
Good morning! How are you today?
```

In this example, `end=" "` replaces the default newline with a space. Therefore, both messages appear on the same line.

### Another Example

```python
print("Python", end="-")
print("Programming", end="-")
print("Language")
```

**Output:**

```text
Python-Programming-Language
```

---

## Key Points to Remember

- The `print()` function displays information in the output.
- Multiple `print()` statements normally produce separate lines.
- Strings must be enclosed in single or double quotation marks.
- Missing quotation marks can cause a `SyntaxError`.
- The `end` parameter controls what appears after the printed content.
- Using `end=" "` allows multiple outputs to appear on the same line.
