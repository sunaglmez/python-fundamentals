# Python - Assignment Operators

Assignment operators are used to **assign values to variables** or update their existing values.

They help us write shorter and cleaner code.

## 1. Basic Assignment Operator (`=`)

The `=` operator assigns a value to a variable.

```python
x = 10
print(x)
```

**Output:**
```text
10
```

Here, the value `10` is assigned to the variable `x`.

## 2. Compound Assignment Operators

Compound assignment operators combine an arithmetic or bitwise operation with assignment.

For example:

```python
x = 5
x += 3
print(x)
```

**Output:**
```text
8
```

`x += 3` is a shorter way of writing `x = x + 3`.

### Common Assignment Operators

| Operator | Example | Same As | Description |
|---|---|---|---|
| `=` | `x = 5` | `x = 5` | Assigns a value |
| `+=` | `x += 3` | `x = x + 3` | Adds and assigns |
| `-=` | `x -= 3` | `x = x - 3` | Subtracts and assigns |
| `*=` | `x *= 3` | `x = x * 3` | Multiplies and assigns |
| `/=` | `x /= 3` | `x = x / 3` | Divides and assigns |
| `%=` | `x %= 3` | `x = x % 3` | Calculates remainder and assigns |
| `//=` | `x //= 3` | `x = x // 3` | Floor divides and assigns |
| `**=` | `x **= 3` | `x = x ** 3` | Raises to a power and assigns |
| `&=` | `x &= 3` | `x = x & 3` | Bitwise AND and assigns |
| `\|=` | `x \|= 3` | `x = x \| 3` | Bitwise OR and assigns |
| `^=` | `x ^= 3` | `x = x ^ 3` | Bitwise XOR and assigns |
| `>>=` | `x >>= 3` | `x = x >> 3` | Right shifts and assigns |
| `<<=` | `x <<= 3` | `x = x << 3` | Left shifts and assigns |

### Example: Using Different Operators

```python
x = 10

x += 5
print(x)  # 15

x -= 3
print(x)  # 12

x *= 2
print(x)  # 24

x //= 5
print(x)  # 4
```

Each operation updates the current value of `x`.

## 3. The Walrus Operator (`:=`)

The **walrus operator** was introduced in Python 3.8.

It allows you to assign a value to a variable **inside an expression**.

Normally, you would write:

```python
numbers = [1, 2, 3, 4, 5]

count = len(numbers)

if count > 3:
    print(f"List has {count} elements")
```

Using the walrus operator, you can write:

```python
numbers = [1, 2, 3, 4, 5]

if (count := len(numbers)) > 3:
    print(f"List has {count} elements")
```

**Output:**
```text
List has 5 elements
```

### How Does It Work?

Let's look at this expression:

```python
count := len(numbers)
```

1. `len(numbers)` calculates the number of elements in the list.
2. `:=` assigns that result to `count`.
3. The assigned value can immediately be used in the condition.

**Important:** Unlike `=`, the walrus operator can be used inside an expression.

## 4. Quick Summary

- `=` assigns a value to a variable.
- `+=`, `-=`, `*=`, and similar operators update an existing variable.
- Compound assignment operators make code shorter.
- `:=` assigns a value inside an expression.
- The walrus operator is available from Python 3.8.

## 5. Practice Exercise

What will be the value of `x` after this code?

```python
x = 10
x += 5
```

**Answer:** `15`

**Why?**

`x += 5` means `x = x + 5`.

So, `10 + 5 = 15`.
