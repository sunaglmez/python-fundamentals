# Python Logical Operators

## 1. What Are Logical Operators?

Logical operators are used to combine multiple conditions or change the result of a condition.

They return a Boolean value: `True` or `False`.

Python has three main logical operators:

| Operator | Description | Example |
|:---:|---|---|
| `and` | Returns `True` when both conditions are true. | `x < 5 and x < 10` |
| `or` | Returns `True` when at least one condition is true. | `x < 5 or x < 4` |
| `not` | Reverses the Boolean result. | `not(x < 5)` |

## 2. The `and` Operator

The `and` operator checks whether **both conditions** are true.

If even one condition is false, the result will be `False`.

### Example

```python
x = 5

print(x > 0 and x < 10)
```

**Output:**
```text
True
```

**Explanation:**
- `x > 0` → True
- `x < 10` → True
- Both conditions are true, so the final result is `True`.

## 3. The `or` Operator

The `or` operator checks multiple conditions. It returns `True` if at least one condition is true.

It only returns `False` when all conditions are false.

### Example

```python
x = 5

print(x < 5 or x > 10)
```

**Output:**
```text
False
```

**Explanation:**
- `x < 5` → False
- `x > 10` → False
- Neither condition is true, so the result is `False`.

## 4. The `not` Operator

The `not` operator reverses a Boolean value.

- `True` becomes `False`.
- `False` becomes `True`.

### Example

```python
x = 5

print(not(x > 3 and x < 10))
```

**Output:**
```text
False
```

**Explanation:**

- `x > 3` → True
- `x < 10` → True
- `True and True` → True
- `not True` → False

## 5. Quick Comparison

| Condition | Result |
|---|---|
| `True and True` | `True` |
| `True and False` | `False` |
| `False or True` | `True` |
| `False or False` | `False` |
| `not True` | `False` |
| `not False` | `True` |

## 6. Important Notes

- Use `and` when every condition must be satisfied.
- Use `or` when at least one condition needs to be satisfied.
- Use `not` when you want to reverse a condition.
- Logical operators are commonly used in `if`, `elif`, and `while` statements.
