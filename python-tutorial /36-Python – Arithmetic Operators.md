# 🐍 Python – Arithmetic Operators

Arithmetic operators are used to perform mathematical calculations with numeric values. They allow us to add, subtract, multiply, divide, and perform other operations.

## 1. Types of Arithmetic Operators

Python provides seven main arithmetic operators:

| Operator | Name | Description | Example |
|---|---|---|---|
| `+` | Addition | Adds two values together. | `10 + 5 = 15` |
| `-` | Subtraction | Subtracts one value from another. | `10 - 5 = 5` |
| `*` | Multiplication | Multiplies two values. | `10 * 5 = 50` |
| `/` | Division | Divides one value by another. | `10 / 5 = 2.0` |
| `%` | Modulus | Returns the remainder after division. | `10 % 3 = 1` |
| `**` | Exponentiation | Raises a number to a power. | `2 ** 3 = 8` |
| `//` | Floor Division | Divides two values and rounds the result down. | `10 // 3 = 3` |

## 2. Using Arithmetic Operators

Let's see how these operators work together in a Python program.

```python
x = 15
y = 4

print(x + y)   # Addition
print(x - y)   # Subtraction
print(x * y)   # Multiplication
print(x / y)   # Division
print(x % y)   # Modulus
print(x ** y)  # Exponentiation
print(x // y)  # Floor Division
```

**Output:**

```text
19
11
60
3.75
3
50625
3
```

### Understanding the Results

- `x + y`: Adds 15 and 4.
- `x - y`: Subtracts 4 from 15.
- `x * y`: Multiplies 15 by 4.
- `x / y`: Divides 15 by 4.
- `x % y`: Returns the remainder, which is 3.
- `x ** y`: Calculates 15 to the power of 4.
- `x // y`: Divides 15 by 4 and rounds the result down to 3.

## 3. Division vs. Floor Division

Python provides two different operators for division. Although they perform similar calculations, their results are different.

### Regular Division – `/`

The `/` operator performs regular division and returns a floating-point number (`float`), even when the result is a whole number.

```python
x = 12
y = 5

print(x / y)
```

**Output:**

```text
2.4
```

Another example:

```python
print(10 / 2)
print(type(10 / 2))
```

**Output:**

```text
5.0
<class 'float'>
```

### Floor Division – `//`

The `//` operator performs floor division. It rounds the result down to the nearest integer when working with integers.

```python
x = 12
y = 5

print(x // y)
```

**Output:**

```text
2
```

Another example:

```python
print(10 // 2)
print(type(10 // 2))
```

**Output:**

```text
5
<class 'int'>
```

💡 **Important:** Floor division does not always return an integer. If one of the operands is a float, the result will also be a float.

```python
print(12.0 // 5)
```

**Output:**

```text
2.0
```

### A Special Case: Negative Numbers

Floor division always rounds down, not simply towards zero.

```python
print(12 // 5)
print(-12 // 5)
```

**Output:**

```text
2
-3
```

The second result is `-3` because `-2.4` is rounded down to the next smaller integer.

## 4. Understanding the Modulus Operator – `%`

The modulus operator returns the remainder after a division.

For example:

```python
print(10 % 3)
```

**Output:**

```text
1
```

Why?

```text
10 ÷ 3 = 3 remainder 1
```

The `%` operator is useful in situations such as checking whether a number is even or odd.

**Example:**

```python
number = 10

if number % 2 == 0:
    print("Even number")
else:
    print("Odd number")
```

**Output:**

```text
Even number
```

If a number divided by 2 has no remainder, it is an even number.

## 5. Understanding Exponentiation – `**`

The exponentiation operator calculates powers.

For example, `2 ** 3` means multiplying 2 by itself three times.

```python
print(2 ** 3)
print(5 ** 2)
print(10 ** 3)
```

**Output:**

```text
8
25
1000
```

- `2 ** 3` = 2 × 2 × 2
- `5 ** 2` = 5 × 5
- `10 ** 3` = 10 × 10 × 10

## 📌 Quick Summary

| Operator | Main Purpose |
|---|---|
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Regular division (returns a float) |
| `%` | Finds the remainder |
| `**` | Calculates powers |
| `//` | Floor division (rounds down) |

### Key Points to Remember

- Arithmetic operators are used for mathematical calculations.
- `/` returns a float.
- `//` rounds the division result down.
- `%` gives you the remainder.
- `**` is used for exponentiation.
- Floor division with negative numbers rounds towards negative infinity, not towards zero.

---

📚 **Further Reading:** [Python Arithmetic Operators – W3Schools](https://www.w3schools.com/python/python_operators.asp)
