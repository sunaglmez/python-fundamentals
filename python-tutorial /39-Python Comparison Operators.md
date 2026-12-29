# Python Comparison Operators

## 1. What Are Comparison Operators?

Comparison operators are used to check the relationship between two values.

They compare the values and return a Boolean result: either `True` or `False`.

### List of Comparison Operators

| Operator | Description | Example |
|:---:|---|---|
| `==` | Checks if two values are equal | `x == y` |
| `!=` | Checks if two values are different | `x != y` |
| `>` | Checks if the left value is greater | `x > y` |
| `<` | Checks if the left value is smaller | `x < y` |
| `>=` | Checks if the left value is greater than or equal to the right value | `x >= y` |
| `<=` | Checks if the left value is smaller than or equal to the right value | `x <= y` |

## 2. Using Comparison Operators

Let's see how these operators work with some numbers.

### Example

```python
x = 5
y = 3

print(x == y)
print(x != y)
print(x > y)
print(x < y)
print(x >= y)
print(x <= y)
```

**Output:**

```text
False
True
True
False
True
False
```

**Explanation:**

- `x == y` → False, because 5 is not equal to 3.
- `x != y` → True, because the values are different.
- `x > y` → True, because 5 is greater than 3.
- `x < y` → False, because 5 is not smaller than 3.
- `x >= y` → True, because 5 is greater than 3.
- `x <= y` → False, because 5 is not smaller than or equal to 3.

## 3. Chaining Comparison Operators

Python lets you combine multiple comparisons in a single expression. This is known as **chained comparison**.

### Example

```python
x = 5

print(1 < x < 10)
```

**Output:**

```text
True
```

This checks whether `x` is greater than 1 and smaller than 10.

You can write the same condition using the `and` keyword:

```python
x = 5

print(1 < x and x < 10)
```

**Output:**

```text
True
```

Both expressions perform the same check.

## 4. Important Notes

- Comparison operators always produce a Boolean result (`True` or `False`).
- `==` checks equality, while `=` assigns a value to a variable.
- You can combine multiple comparisons using `and`.
- Chained comparisons can make conditions shorter and easier to read.

## 5. Quick Exercise

What will this expression return?

```python
print(5 == 5)
```

**Answer:** `True`

Both values are equal, so the condition is true.
