# Python Numbers

## 1. Introduction to Numeric Data Types

Python provides three main numeric data types for working with numbers:

- `int` – Integer numbers
- `float` – Decimal numbers
- `complex` – Complex numbers

Python automatically determines the numeric type when a value is assigned to a variable.

```python
a = 15
b = 4.75
c = 2 + 3j

print(type(a))
print(type(b))
print(type(c))
```

**Output:**

```text
<class 'int'>
<class 'float'>
<class 'complex'>
```

Each variable has a different numeric type depending on the value it stores.

---

## 2. Integer (`int`)

An integer represents a whole number without a decimal part.

Integers can be:

- Positive: `25`
- Negative: `-15`
- Zero: `0`

```python
age = 25
temperature = -8
score = 0

print(type(age))
print(type(temperature))
```

**Output:**

```text
<class 'int'>
<class 'int'>
```

### Important Characteristics

Python integers can represent numbers with an extremely large number of digits. Unlike some programming languages, Python's standard integer type does not have a fixed maximum size imposed by a 32-bit or 64-bit integer representation.

```python
small_number = 100
large_number = 987654321098765432109876543210

print(small_number)
print(large_number)
print(type(large_number))
```

**Output:**

```text
100
987654321098765432109876543210
<class 'int'>
```

### Basic Integer Operations

Python supports several mathematical operations with integers.

```python
a = 20
b = 6

print(a + b)   # Addition
print(a - b)   # Subtraction
print(a * b)   # Multiplication
print(a / b)   # Division
print(a // b)  # Floor division
print(a % b)   # Modulus
print(a ** b)  # Exponentiation
```

**Output:**

```text
26
14
120
3.3333333333333335
3
2
64000000
```

**Useful operators:**

| Operator | Description | Example | Result |
|---|---|---|---|
| `+` | Addition | `10 + 5` | `15` |
| `-` | Subtraction | `10 - 5` | `5` |
| `*` | Multiplication | `10 * 5` | `50` |
| `/` | Division | `10 / 5` | `2.0` |
| `//` | Floor division | `10 // 3` | `3` |
| `%` | Remainder | `10 % 3` | `1` |
| `**` | Power | `2 ** 3` | `8` |

**Note:** The `/` operator returns a float, even when the result is a whole number.

---

## 3. Float (`float`)

A float represents a number that contains a decimal point. It can also represent positive and negative values.

```python
price = 19.99
height = 1.80
temperature = -12.5
number = 10.0

print(type(price))
print(type(number))
```

**Output:**

```text
<class 'float'>
<class 'float'>
```

Notice that `10` and `10.0` have different data types:

```python
a = 10
b = 10.0

print(type(a))
print(type(b))
```

**Output:**

```text
<class 'int'>
<class 'float'>
```

Even though both represent the same numerical value, Python treats them as different types.

### 3.1 Scientific Notation

Python also supports scientific notation for representing very large or very small numbers.

Instead of writing many zeros, you can use the letter `e` or `E` to represent a power of 10.

**Syntax:**

```python
number = a e b
```

Here, `e` means that the number before it is multiplied by 10 raised to the power after it.

For example:

```python
x = 3e3
y = 2E4
z = 5.5e-2

print(x)
print(y)
print(z)
```

**Output:**

```text
3000.0
20000.0
0.055
```

Let's understand these values:

- `3e3` = 3 × 10³ = 3000
- `2E4` = 2 × 10⁴ = 20000
- `5.5e-2` = 5.5 × 10⁻² = 0.055

Scientific notation is especially useful when working with extremely large or small numbers.

### 3.2 Floating-Point Precision

One important detail about floats is that some decimal numbers cannot be represented exactly in binary.

This can sometimes produce unexpected results.

```python
a = 0.1
b = 0.2

print(a + b)
```

**Output:**

```text
0.30000000000000004
```

Why does this happen?

Computers store floating-point numbers using binary representations. Some decimal fractions cannot be represented exactly in this format.

If you need to display a result with a specific number of decimal places, you can use `round()`.

```python
result = 0.1 + 0.2

print(round(result, 2))
```

**Output:**

```text
0.3
```

For financial calculations requiring exact decimal arithmetic, Python also provides the `decimal` module.

---

## 4. Complex (`complex`)

Complex numbers contain two components:

1. Real part
2. Imaginary part

Python uses the letter `j` to represent the imaginary component.

**General form:**

```python
a + bj
```

Here:

- `a` represents the real part.
- `b` represents the imaginary part.
- `j` represents the imaginary unit.

### Examples

```python
x = 3 + 5j
y = 7j
z = -4j

print(x)
print(type(x))
```

**Output:**

```text
(3+5j)
<class 'complex'>
```

### Accessing Real and Imaginary Parts

Python provides two attributes to access the components of a complex number:

- `.real`
- `.imag`

```python
number = 4 + 6j

print(number.real)
print(number.imag)
```

**Output:**

```text
4.0
6.0
```

Notice that both components are returned as floats.

### Mathematical Operations with Complex Numbers

Complex numbers support mathematical operations such as addition, subtraction, and multiplication.

```python
a = 2 + 3j
b = 4 + 2j

print(a + b)
print(a - b)
print(a * b)
```

**Output:**

```text
(6+5j)
(-2+1j)
(2+16j)
```

Complex numbers are commonly used in engineering, physics, signal processing, and advanced mathematics.

---

## 5. Type Conversion

Type conversion means changing a value from one data type to another.

Python provides three important constructor functions for numeric conversions:

| Function | Purpose |
|---|---|
| `int()` | Converts a compatible value into an integer |
| `float()` | Converts a compatible value into a float |
| `complex()` | Creates a complex number |

### 5.1 Converting Integer to Float

You can use `float()` to convert an integer into a decimal number.

```python
number = 15

result = float(number)

print(result)
print(type(result))
```

**Output:**

```text
15.0
<class 'float'>
```

### 5.2 Converting Float to Integer

The `int()` function converts a float into an integer by removing its decimal part.

```python
number = 12.89

result = int(number)

print(result)
print(type(result))
```

**Output:**

```text
12
<class 'int'>
```

**Important:** `int()` does not round the number. It truncates the decimal part towards zero.

```python
print(int(8.99))
print(int(-8.99))
```

**Output:**

```text
8
-8
```

### 5.3 Converting Integer to Complex

You can use `complex()` to create a complex number from an integer.

```python
number = 10

result = complex(number)

print(result)
print(type(result))
```

**Output:**

```text
(10+0j)
<class 'complex'>
```

### 5.4 Using Multiple Conversions

You can perform several conversions in the same program.

```python
x = 10
y = 7.8

a = float(x)
b = int(y)
c = complex(x)

print(a)
print(b)
print(c)

print(type(a))
print(type(b))
print(type(c))
```

**Output:**

```text
10.0
7
(10+0j)
<class 'float'>
<class 'int'>
<class 'complex'>
```

### 5.5 Invalid Conversions

Not every value can be converted into every numeric type.

For example:

```python
number = int("Python")
```

This produces a `ValueError` because the string does not contain a valid integer representation.

**Important:** Python does not allow direct conversion from a complex number to an integer or float.

```python
number = 5 + 3j

# These conversions are invalid:
# print(int(number))
# print(float(number))
```

However, you can access the real or imaginary part separately:

```python
number = 5 + 3j

print(int(number.real))
print(float(number.imag))
```

**Output:**

```text
5
3.0
```

---

## 6. Generating Random Numbers

Python has a built-in module called `random` that provides functions for generating pseudo-random values.

To use it, you first need to import the module.

```python
import random
```

### 6.1 Using `randrange()`

The `randrange()` function returns a randomly selected number from a specified range.

```python
import random

number = random.randrange(1, 10)

print(number)
```

The result will be an integer from `1` to `9`.

**Important:** The ending value (`10`) is excluded.

### 6.2 Using `randint()`

Another useful function is `randint()`.

Unlike `randrange()`, `randint()` includes both the starting and ending values.

```python
import random

number = random.randint(1, 10)

print(number)
```

The result can be any integer from `1` to `10`, including both endpoints.

### 6.3 Generating Random Decimal Numbers

You can use `random.random()` to generate a floating-point number between `0.0` and `1.0`.

```python
import random

number = random.random()

print(number)
```

The result is greater than or equal to `0.0` and less than `1.0`.

### Comparison of Random Functions

| Function | Return Type | Range |
|---|---|---|
| `randrange(1, 10)` | `int` | 1–9 |
| `randint(1, 10)` | `int` | 1–10 |
| `random()` | `float` | 0.0–less than 1.0 |

### Mini Project: Dice Simulator 🎲

Let's create a simple program that simulates rolling a six-sided dice.

```python
import random

dice = random.randint(1, 6)

print("You rolled:", dice)
```

Every time you run the program, it can produce a different result between 1 and 6.

---

## 7. Quick Comparison of Numeric Types

| Feature | `int` | `float` | `complex` |
|---|---|---|---|
| Represents | Whole numbers | Decimal numbers | Real and imaginary numbers |
| Decimal point | No | Yes | Can contain one |
| Negative values | Yes | Yes | Yes |
| Example | `25` | `25.5` | `2 + 3j` |
| Scientific notation | Not directly as an integer literal | Yes | Yes, in components |

---

## 8. Practice Exercises

Try solving these exercises without looking at the answers.

### Exercise 1: Identify the Data Types

What are the data types of the following variables?

```python
a = 100
b = 45.67
c = 8 + 2j
d = -25
e = 7.0
```

### Exercise 2: Predict the Output

What will this program display?

```python
x = 15
y = 4

print(x / y)
print(x // y)
print(x % y)
```

### Exercise 3: Scientific Notation

Convert the following scientific notation values into ordinary numbers.

```python
a = 4e3
b = 6e-2
c = 2.5e4

print(a)
print(b)
print(c)
```

### Exercise 4: Type Conversion

Complete the program by converting each variable into the requested type.

```python
x = 20
y = 15.75

# Convert x into a float
a = ...

# Convert y into an integer
b = ...

# Convert x into a complex number
c = ...

print(a, type(a))
print(b, type(b))
print(c, type(c))
```

### Exercise 5: Random Number Generator

Write a program that:

1. Imports the `random` module.
2. Generates a random integer between 1 and 100.
3. Prints the generated number.
4. Prints its data type.

---

## 9. Exercise Solutions

<details>
<summary>Click here to reveal the answers</summary>

### Exercise 1

| Variable | Data Type |
|---|---|
| `a` | `int` |
| `b` | `float` |
| `c` | `complex` |
| `d` | `int` |
| `e` | `float` |

### Exercise 2

```text
3.75
3
3
```

- `/` performs regular division.
- `//` returns the floor division result.
- `%` returns the remainder.

### Exercise 3

```text
4000.0
0.06
25000.0
```

### Exercise 4

```python
x = 20
y = 15.75

a = float(x)
b = int(y)
c = complex(x)

print(a, type(a))
print(b, type(b))
print(c, type(c))
```

### Exercise 5

```python
import random

number = random.randint(1, 100)

print(number)
print(type(number))
```

The generated number will be an integer between 1 and 100.

</details>

---

## Summary

- Python has three main numeric data types: `int`, `float`, and `complex`.
- Integers represent whole numbers and support very large values.
- Floats represent decimal numbers and support scientific notation.
- Complex numbers contain real and imaginary components, with `j` representing the imaginary unit.
- `int()`, `float()`, and `complex()` are used for numeric type conversion.
- Converting a float to an integer removes the decimal part rather than rounding it.
- Complex numbers cannot be directly converted into integers or floats.
- The `random` module provides functions such as `randint()`, `randrange()`, and `random()` for generating pseudo-random values.
