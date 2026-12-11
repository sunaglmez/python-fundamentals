# Python Output: Print Function

## 1. Displaying Text with `print()`

The `print()` function is one of the most commonly used functions in Python. Its main purpose is to display information in the output area.

To show a message, place the text inside the parentheses and surround it with quotation marks.

```python
print("Welcome to Python!")
```

**Output:**

```text
Welcome to Python!
```

You can call `print()` multiple times to display different messages.

### Example

```python
print("Hello!")
print("I am studying Python.")
print("Programming is interesting.")
```

**Output:**

```text
Hello!
I am studying Python.
Programming is interesting.
```

By default, every `print()` call moves the output to the next line. This happens because Python automatically adds a newline character after each call.

---

## 2. Single Quotes and Double Quotes

Python allows you to represent text using two different quotation styles:

- Double quotes: `"..."`
- Single quotes: `'...'`

Both are valid ways to define a string.

### Example

```python
print("Python is a programming language.")
print('Python is easy to understand.')
```

**Output:**

```text
Python is a programming language.
Python is easy to understand.
```

There is no difference in how Python processes these two forms of quotation marks.

### What If You Forget the Quotes?

Text must be written as a string. If you leave out the quotation marks, Python may interpret the text as code instead of a string.

**Incorrect example:**

```python
print(Hello World)
```

**Result:**

```text
SyntaxError: invalid syntax
```

**Correct example:**

```python
print("Hello World")
```

---

## 3. Printing Multiple Messages on the Same Line

Normally, Python starts a new line after executing `print()`.

However, you can change this behavior with the `end` parameter.

The `end` parameter determines what Python adds at the end of a printed message. Its default value is a newline character (`\n`).

### Example: Default Behavior

```python
print("Good morning!")
print("How are you?")
```

**Output:**

```text
Good morning!
How are you?
```

### Example: Using `end`

```python
print("Good morning!", end=" ")
print("How are you?")
```

**Output:**

```text
Good morning! How are you?
```

In this example, `end=" "` replaces the default newline with a space. As a result, the second message continues on the same line.

### Other `end` Values

You can use different characters or strings with the `end` parameter.

```python
print("Python", end="-")
print("Programming")
```

**Output:**

```text
Python-Programming
```

---

## 4. Key Concepts

| Concept | Description |
|---|---|
| `print()` | Displays information in the output. |
| `"text"` | Defines a string using double quotes. |
| `'text'` | Defines a string using single quotes. |
| `end` | Controls what is added after printed content. |
| `end=" "` | Keeps the next output on the same line with a space. |
| `end=""` | Continues without adding a space or newline. |
| `\n` | Represents a new line. |

**Remember:** The `print()` function starts a new line by default, but the `end` parameter allows you to customize how consecutive outputs are displayed.
