# Python Ternary Operator

## 1. What Is a Ternary Expression?

Python allows us to write a simple `if-else` condition in a single line. This is called a **ternary expression** or a **conditional expression**.

It returns one value when the condition is `True` and another value when it is `False`.

### Syntax

```python
value_if_true if condition else value_if_false
```

### Example

```python
num = 6

result = "Weekend!" if num > 5 else "Workday"

print(result)
```

**Output:**
```text
Weekend!
```

**Explanation:**
- If `num` is greater than 5, the result will be `"Weekend!"`.
- Otherwise, the result will be `"Workday"`.

## 2. Using Ternary Expressions Instead of `elif`

You can also combine multiple conditional expressions to handle several possibilities.

This can be useful when you want to assign different values based on multiple conditions.

### Example

```python
num = 6

day = "Fri" if num == 5 else "Sat" if num == 6 else "Sun" if num == 7 else "Weekday"

print(day)
```

**Output:**
```text
Sat
```

**Explanation:**

Python checks the conditions from left to right:

- If `num` equals `5`, it assigns `"Fri"`.
- Otherwise, if `num` equals `6`, it assigns `"Sat"`.
- Otherwise, if `num` equals `7`, it assigns `"Sun"`.
- If none of these conditions are true, it assigns `"Weekday"`.

## 3. Important Notes

- A ternary expression is a shorter way to write a simple `if-else` statement.
- It is technically called a **conditional expression**, not a separate Python operator.
- It is best suited for short and straightforward conditions.
- For more complicated logic, using regular `if`, `elif`, and `else` statements makes your code easier to read.

## 4. Quick Comparison

| Regular Conditional | Ternary Expression |
|---|---|
| Uses multiple lines | Usually written in one line |
| Easier for complex logic | Better for simple conditions |
| Uses `if`, `else` and optionally `elif` | Uses `if` and `else` |

### Example: Two Different Approaches

**Regular `if-else`:**

```python
age = 20

if age >= 18:
    status = "Adult"
else:
    status = "Minor"
```

**Ternary expression:**

```python
age = 20

status = "Adult" if age >= 18 else "Minor"
```

Both examples produce the same result.
