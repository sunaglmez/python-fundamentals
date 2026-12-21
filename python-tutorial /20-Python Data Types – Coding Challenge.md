# Python Data Types – Coding Challenge

## Understanding Variable Data Types

In this exercise, we explore how Python assigns different data types to variables and how to identify them using the `type()` function.

### 1. Creating Variables

Python automatically determines the data type based on the value assigned to a variable.

```python
x = 5
y = 3.14
z = "Hello"
```

Each variable represents a different data type:

| Variable | Value | Data Type |
|---|---|---|
| `x` | `5` | `int` |
| `y` | `3.14` | `float` |
| `z` | `"Hello"` | `str` |

### 2. Checking Data Types with `type()`

The `type()` function allows us to find out what kind of data a variable contains.

```python
print(type(x))
print(type(y))
print(type(z))
```

**Output:**

```text
<class 'int'>
<class 'float'>
<class 'str'>
```

### 3. Complete Solution

```python
# Create variables
x = 5
y = 3.14
z = "Hello"

# Display their data types
print(type(x))
print(type(y))
print(type(z))
```

### 4. Key Takeaways

- `int` represents whole numbers.
- `float` represents decimal numbers.
- `str` represents text enclosed in quotation marks.
- Python automatically assigns data types when variables are created.
- `type()` can be used to inspect the data type of any variable.

### 5. Extra Practice

Try changing the values and predicting their data types before running the code.

```python
a = 100
b = "100"
c = True
d = 10.0

print(type(a))
print(type(b))
print(type(c))
print(type(d))
```

**Remember:** Two variables can contain similar-looking values but have completely different data types. For example, `100` is an integer, while `"100"` is a string.
