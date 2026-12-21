# Python Numbers – Coding Challenge

## Working with Numeric Data Types

In this challenge, we practice creating variables with different numeric values and identifying their data types.

Python supports three main numeric types:

- `int` – Whole numbers
- `float` – Decimal numbers
- `complex` – Numbers with real and imaginary parts

### 1. Creating Numeric Variables

Let's assign a different numeric value to each variable.

```python
x = 5
y = 3.14
z = 2 + 3j
```

Each variable represents a different numeric type:

| Variable | Value | Data Type |
|---|---|---|
| `x` | `5` | `int` |
| `y` | `3.14` | `float` |
| `z` | `2 + 3j` | `complex` |

### 2. Identifying Data Types

We can use Python's built-in `type()` function to determine the type of each variable.

```python
print(type(x))
print(type(y))
print(type(z))
```

**Output:**

```text
<class 'int'>
<class 'float'>
<class 'complex'>
```

### 3. Complete Solution

```python
# Create numeric variables
x = 5
y = 3.14
z = 2 + 3j

# Display the data types
print(type(x))
print(type(y))
print(type(z))
```

### 4. Key Takeaways

- `int` is used for whole numbers without decimal points.
- `float` represents numbers with decimal points.
- `complex` contains real and imaginary components.
- Python uses `j` to represent the imaginary part of a complex number.
- The `type()` function helps identify the data type of a variable.

### 5. Extra Practice

Try creating three new variables with different numeric values and check their types.

```python
a = -25
b = 8.75
c = 4 + 6j

print(type(a))
print(type(b))
print(type(c))
```

**Challenge:** Can you predict the output before running the program?
