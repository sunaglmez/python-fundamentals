# Python Identity Operators

## 1. What Are Identity Operators?

Identity operators are used to check whether two variables refer to the **same object in memory**.

They do not simply compare the values of variables. Instead, they check whether both variables point to the exact same object.

Python provides two identity operators:

| Operator | Description | Example |
|:---:|---|---|
| `is` | Returns `True` if both variables refer to the same object. | `x is y` |
| `is not` | Returns `True` if the variables refer to different objects. | `x is not y` |

## 2. The `is` Operator

The `is` operator checks whether two variables reference the same object.

### Example

```python
x = ["apple", "banana"]
y = ["apple", "banana"]
z = x

print(x is z)
print(x is y)
print(x == y)
```

**Output:**

```text
True
False
True
```

**Explanation:**

- `x is z` → `True`, because `z` refers to the same object as `x`.
- `x is y` → `False`, because `x` and `y` are separate list objects.
- `x == y` → `True`, because both lists contain the same values.

## 3. The `is not` Operator

The `is not` operator checks whether two variables refer to different objects.

### Example

```python
x = ["apple", "banana"]
y = ["apple", "banana"]

print(x is not y)
```

**Output:**

```text
True
```

Even though both lists contain identical elements, they are two separate objects in memory.

## 4. Difference Between `is` and `==`

These two operators may look similar, but they perform different comparisons.

| Operator | What It Checks |
|:---:|---|
| `is` | Whether two variables reference the same object. |
| `==` | Whether two objects have equal values. |

### Example

```python
x = [1, 2, 3]
y = [1, 2, 3]

print(x == y)
print(x is y)
```

**Output:**

```text
True
False
```

**Why?**

Both lists contain the same numbers, so `x == y` returns `True`.

However, they are stored as separate list objects, so `x is y` returns `False`.

## 5. Important Notes

- `is` compares object identity, not the contents of an object.
- `==` compares values.
- Two variables can have equal values without referring to the same object.
- Use `is` when checking object identity, not as a replacement for `==`.
- A common use of `is` is checking whether a variable is `None`:

```python
result = None

if result is None:
    print("No result available")
```

## 6. Quick Exercise

What does the `is` operator check?

**Answer:** Whether two variables refer to the same object in memory.
