# Python Casting 🔄

## What Is Casting?

Casting means **converting a value from one data type to another**.

Sometimes Python automatically handles data types, but in other situations, you may need to convert a value manually.

Python provides three commonly used constructor functions for casting:

| Function | Converts a value into |
|---|---|
| `int()` | Integer (`int`) |
| `float()` | Floating-point number (`float`) |
| `str()` | String (`str`) |

---

## 1. Converting Values to Integers – `int()`

The `int()` function converts a compatible value into an integer.

It can convert:
- An integer into an integer.
- A float into an integer by removing the decimal part.
- A string containing a whole number into an integer.

### Examples

```python
x = int(1)
y = int(2.8)
z = int("3")

print(x)  # 1
print(y)  # 2
print(z)  # 3
```

**Important:** `int()` does not round a decimal number. It removes the decimal part.

```python
print(int(5.9))   # 5
print(int(5.1))   # 5
print(int(-5.9))  # -5
```

A string containing a decimal point cannot be directly converted using `int()`:

```python
# int("3.5")  # ValueError
```

---

## 2. Converting Values to Floats – `float()`

The `float()` function converts a compatible value into a floating-point number.

It can convert:
- An integer into a float.
- A float into a float.
- A string containing a valid integer or decimal number into a float.

### Examples

```python
x = float(1)
y = float(2.8)
z = float("3")
w = float("4.2")

print(x)  # 1.0
print(y)  # 2.8
print(z)  # 3.0
print(w)  # 4.2
```

Notice that even whole numbers have a decimal point after conversion.

---

## 3. Converting Values to Strings – `str()`

The `str()` function converts a value into a string.

It is useful when you want to work with numbers as text or combine them with other strings.

### Examples

```python
x = str("hello")
y = str(2)
z = str(3.0)

print(x)  # hello
print(y)  # 2
print(z)  # 3.0
```

Although `y` and `z` look like numbers, they are actually strings.

You can check their types:

```python
print(type(y))  # <class 'str'>
print(type(z))  # <class 'str'>
```

---

## 4. Comparing the Casting Functions

| Original value | Function | Result | New type |
|---|---|---|---|
| `2.8` | `int(2.8)` | `2` | `int` |
| `"10"` | `int("10")` | `10` | `int` |
| `5` | `float(5)` | `5.0` | `float` |
| `"3.5"` | `float("3.5")` | `3.5` | `float` |
| `25` | `str(25)` | `"25"` | `str` |
| `4.2` | `str(4.2)` | `"4.2"` | `str` |

---

## 5. Checking the Resulting Data Type

You can use the `type()` function to check whether a conversion worked as expected.

```python
number = int("25")
decimal = float("3.14")
text = str(100)

print(type(number))
print(type(decimal))
print(type(text))
```

**Output:**

```text
<class 'int'>
<class 'float'>
<class 'str'>
```

---

## 6. Important Things to Remember ⚠️

- Casting creates a value of a different data type.
- `int()` removes the decimal part; it does not round.
- `float()` can convert whole numbers and decimal numbers into floats.
- `str()` converts values into text.
- Not every string can be converted into a number.

For example:

```python
int("hello")   # ValueError
float("abc")   # ValueError
```

Python raises a `ValueError` when a string does not contain a valid numeric value for the requested conversion.

---

## 7. Practice Exercises 💻

Try these examples before checking the solutions.

**Exercise 1:** Convert the string `"50"` into an integer.

**Exercise 2:** Convert the integer `15` into a float.

**Exercise 3:** Convert the float `9.8` into an integer.

**Exercise 4:** Convert the number `100` into a string and check its type.

### Solutions

```python
# Exercise 1
a = int("50")
print(a)  # 50

# Exercise 2
b = float(15)
print(b)  # 15.0

# Exercise 3
c = int(9.8)
print(c)  # 9

# Exercise 4
d = str(100)
print(d)         # 100
print(type(d))   # <class 'str'>
```

---

## Key Takeaways

- **Casting** is the process of changing a value's data type.
- Use `int()` to convert values into integers.
- Use `float()` to convert values into floating-point numbers.
- Use `str()` to convert values into strings.
- Use `type()` to check the resulting data type.

