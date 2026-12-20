# Python Variables – Coding Practice

## Working with Variables

In this exercise, we practice creating variables, assigning values, and checking their data types using Python's built-in `type()` function.

### 1. Creating Variables

A variable stores a value that can be used later in a program.

```python
x = 5
y = "John"
```

- `x` stores an integer (`5`).
- `y` stores a string (`"John"`).

### 2. Checking Data Types

Python provides the `type()` function to identify the data type of a variable.

```python
x = 5

print(type(x))
```

**Output:**

```text
<class 'int'>
```

The result shows that `x` contains an integer value.

### 3. Complete Example

```python
x = 5
y = "John"

print(type(x))
print(type(y))
```

**Output:**

```text
<class 'int'>
<class 'str'>
```

### Key Takeaways

- Variables are used to store data.
- Python automatically determines the data type of a value.
- `type()` returns the data type of a variable.
- `int` represents integer numbers.
- `str` represents text values.
