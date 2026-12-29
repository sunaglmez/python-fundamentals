# 🐍 Python – Operators

Operators are special symbols or keywords that tell Python to perform an operation on one or more values.

They are commonly used for mathematical calculations, comparing values, assigning data to variables, and making decisions in programs.

## 1. How Do Operators Work?

Let's start with a simple example using the addition operator (`+`).

```python
print(10 + 5)
```

**Output:**
```text
15
```

Here, Python adds the two numbers and displays the result.

Operators can also work with variables instead of directly written values.

```python
sum1 = 100 + 50
sum2 = sum1 + 250
sum3 = sum2 + sum2

print(sum1)
print(sum2)
print(sum3)
```

**Output:**
```text
150
400
800
```

**Explanation:**

- `sum1` stores the result of `100 + 50`.
- `sum2` adds `250` to the value stored in `sum1`.
- `sum3` adds the value of `sum2` to itself.

As you can see, operators allow us to perform calculations using both values and variables.

---

## 2. Types of Python Operators

Python operators are divided into seven main categories:

| Category | Purpose |
|---|---|
| Arithmetic Operators | Perform mathematical calculations. |
| Assignment Operators | Assign or update variable values. |
| Comparison Operators | Compare two values. |
| Logical Operators | Combine or reverse conditions. |
| Identity Operators | Check whether two variables refer to the same object. |
| Membership Operators | Check whether a value exists inside a sequence or collection. |
| Bitwise Operators | Perform operations on individual binary bits. |

### 1. Arithmetic Operators

Arithmetic operators are used to perform mathematical operations such as addition, subtraction, multiplication, and division.

| Operator | Name | Example | Result |
|---|---|---|---|
| `+` | Addition | `10 + 5` | `15` |
| `-` | Subtraction | `10 - 5` | `5` |
| `*` | Multiplication | `10 * 5` | `50` |
| `/` | Division | `10 / 5` | `2.0` |
| `%` | Modulus | `10 % 3` | `1` |
| `**` | Exponentiation | `2 ** 3` | `8` |
| `//` | Floor Division | `10 // 3` | `3` |

**Example:**

```python
a = 10
b = 3

print(a + b)
print(a - b)
print(a * b)
print(a / b)
print(a % b)
print(a ** b)
print(a // b)
```

**Output:**
```text
13
7
30
3.3333333333333335
1
1000
3
```

💡 **Important:**

- `%` returns the remainder after division.
- `**` calculates a number raised to a power.
- `//` performs floor division, meaning the result is rounded down to the nearest whole number.

### 2. Assignment Operators

Assignment operators are used to store values in variables or update their existing values.

| Operator | Example | Equivalent Expression |
|---|---|---|
| `=` | `x = 10` | Assigns `10` to `x`. |
| `+=` | `x += 5` | `x = x + 5` |
| `-=` | `x -= 5` | `x = x - 5` |
| `*=` | `x *= 5` | `x = x * 5` |
| `/=` | `x /= 5` | `x = x / 5` |
| `%=` | `x %= 5` | `x = x % 5` |
| `//=` | `x //= 5` | `x = x // 5` |
| `**=` | `x **= 5` | `x = x ** 5` |
| `&=` | `x &= 5` | `x = x & 5` |
| `\|=` | `x \|= 5` | `x = x \| 5` |
| `^=` | `x ^= 5` | `x = x ^ 5` |
| `>>=` | `x >>= 5` | `x = x >> 5` |
| `<<=` | `x <<= 5` | `x = x << 5` |
| `:=` | `x := 10` | Assigns a value inside an expression (assignment expression). |

**Example:**

```python
x = 10

x += 5
print(x)

x *= 2
print(x)

x -= 5
print(x)
```

**Output:**
```text
15
30
25
```

Instead of writing `x = x + 5`, you can simply use `x += 5`.

### 3. Comparison Operators

Comparison operators check the relationship between two values.

The result of a comparison is always a Boolean value: `True` or `False`.

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `==` | Equal to | `10 == 10` | `True` |
| `!=` | Not equal to | `10 != 5` | `True` |
| `>` | Greater than | `10 > 5` | `True` |
| `<` | Less than | `5 < 10` | `True` |
| `>=` | Greater than or equal to | `10 >= 10` | `True` |
| `<=` | Less than or equal to | `5 <= 10` | `True` |

**Example:**

```python
a = 10
b = 5

print(a == b)
print(a != b)
print(a > b)
print(a < b)
print(a >= 10)
print(b <= 10)
```

**Output:**
```text
False
True
True
False
True
True
```

💡 **Remember:** Do not confuse `=` with `==`.

- `=` assigns a value to a variable.
- `==` checks whether two values are equal.

### 4. Logical Operators

Logical operators allow you to combine multiple conditions or reverse a condition.

Python has three main logical operators:

| Operator | Description |
|---|---|
| `and` | Returns `True` when both conditions are true. |
| `or` | Returns `True` when at least one condition is true. |
| `not` | Reverses the Boolean result. |

**Example:**

```python
x = 10

print(x > 5 and x < 20)
print(x > 15 or x == 10)
print(not(x > 5))
```

**Output:**
```text
True
True
False
```

**Explanation:**

- `and`: Both conditions must be true.
- `or`: Only one condition needs to be true.
- `not`: Changes `True` to `False` and `False` to `True`.

### 5. Identity Operators

Identity operators check whether two variables refer to the exact same object in memory.

Python provides two identity operators:

| Operator | Description |
|---|---|
| `is` | Returns `True` if both variables refer to the same object. |
| `is not` | Returns `True` if they refer to different objects. |

**Example:**

```python
a = [1, 2, 3]
b = a
c = [1, 2, 3]

print(a is b)
print(a is c)
print(a is not c)
```

**Output:**
```text
True
False
True
```

**Explanation:**

- `a` and `b` refer to the same list object.
- `c` contains the same values, but it is a separate list object.
- Therefore, `a is c` returns `False`.

💡 **Important:** `is` checks object identity, while `==` checks whether values are equal.

```python
print(a == c)  # True
print(a is c)  # False
```

### 6. Membership Operators

Membership operators check whether a particular value exists inside a sequence or collection, such as a string, list, or tuple.

| Operator | Description |
|---|---|
| `in` | Checks whether a value exists in a collection. |
| `not in` | Checks whether a value does not exist in a collection. |

**Example:**

```python
fruits = ["apple", "banana", "orange"]

print("apple" in fruits)
print("grape" in fruits)
print("grape" not in fruits)
```

**Output:**
```text
True
False
True
```

You can also use membership operators with strings:

```python
text = "Hello Python"

print("Python" in text)
print("Java" not in text)
```

**Output:**
```text
True
True
```

### 7. Bitwise Operators

Bitwise operators work directly with the binary representation of numbers (their individual bits).

They are commonly used in low-level programming and situations involving binary data.

| Operator | Name | Description |
|---|---|---|
| `&` | AND | Returns 1 when both bits are 1. |
| `\|` | OR | Returns 1 when at least one bit is 1. |
| `^` | XOR | Returns 1 when the bits are different. |
| `~` | NOT | Inverts the bits. |
| `<<` | Left Shift | Shifts bits to the left. |
| `>>` | Right Shift | Shifts bits to the right. |

**Example:**

```python
a = 6
b = 3

print(a & b)
print(a | b)
print(a ^ b)
print(~a)
print(a << 1)
print(a >> 1)
```

**Output:**
```text
2
7
5
-7
12
3
```

**How does it work?**

The binary representation of these numbers is:

```text
6 = 110
3 = 011
```

For example, the AND (`&`) operation compares each bit:

```text
  110
& 011
-----
  010
```

The binary result `010` represents the decimal number `2`.

---

## 📌 Final Summary

Python operators help us perform different operations while writing programs.

| Operator Category | Common Operators |
|---|---|
| Arithmetic | `+`, `-`, `*`, `/`, `%`, `**`, `//` |
| Assignment | `=`, `+=`, `-=`, `*=`, `/=` |
| Comparison | `==`, `!=`, `>`, `<`, `>=`, `<=` |
| Logical | `and`, `or`, `not` |
| Identity | `is`, `is not` |
| Membership | `in`, `not in` |
| Bitwise | `&`, `\|`, `^`, `~`, `<<`, `>>` |

### 💡 What Should You Focus on First?

If you are new to Python, start with these operators:

1. **Arithmetic:** Learn how to perform calculations.
2. **Assignment:** Understand how to store and update values.
3. **Comparison:** Learn how to compare different values.
4. **Logical:** Practice combining multiple conditions.

The other operator groups will become easier as you gain more programming experience.

---

📚 **Further Reading:** [Python Operators – W3Schools](https://www.w3schools.com/python/python_operators.asp)
