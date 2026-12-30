# Python Operators – Code Challenge

## Challenge: Understanding Python Operators

In this exercise, you will practice using arithmetic and assignment operators in Python.

### Tasks

Create a Python program and complete the following steps:

1. Create two variables:
   - `a = 15`
   - `b = 4`

2. Use the modulus operator (`%`) to find the remainder when `a` is divided by `b`.

3. Use the floor division operator (`//`) to divide `a` by `b` and return the integer part of the result.

4. Use the exponentiation operator (`**`) to calculate `a` raised to the power of `b`.

5. Use the `+=` assignment operator to increase the value of `a` by `10`.

### Solution

```python
a = 15
b = 4

print(a % b)
print(a // b)
print(a ** b)

a += 10

print(a)
```

### Expected Output

```text
3
3
50625
25
```

### Explanation

| Operation | Calculation | Result |
|---|---|---:|
| Modulus (`%`) | `15 % 4` | `3` |
| Floor Division (`//`) | `15 // 4` | `3` |
| Exponentiation (`**`) | `15 ** 4` | `50625` |
| Addition Assignment (`+=`) | `15 + 10` | `25` |

### Key Takeaways

- `%` returns the remainder after division.
- `//` performs floor division.
- `**` calculates a number raised to a power.
- `+=` adds a value to an existing variable and updates it.

**Remember:** After executing `a += 10`, the value of `a` changes from `15` to `25`.
