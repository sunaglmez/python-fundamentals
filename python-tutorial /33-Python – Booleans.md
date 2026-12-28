# 🐍 Python – Booleans

Booleans are a basic data type in Python that can have only two possible values:

- `True`
- `False`

They are commonly used in comparisons, conditions, and decision-making operations.

## 1. Boolean Values

Python can check whether an expression is correct or incorrect. The result will always be either `True` or `False`.

For example, comparison operators allow us to compare two values.

```python
print(10 > 9)
print(10 == 9)
print(10 < 9)
```

**Output:**
```text
True
False
False
```

**Explanation:**

- `>` checks if the left value is greater.
- `==` checks if two values are equal.
- `<` checks if the left value is smaller.

## 2. Booleans with If-Else Statements

Boolean values are especially useful when making decisions with `if` and `else`.

Python checks the condition and executes the appropriate block of code.

```python
a = 200
b = 33

if b > a:
    print("b is greater than a")
else:
    print("b is not greater than a")
```

**Output:**
```text
b is not greater than a
```

Since `b` is smaller than `a`, the condition evaluates to `False`, so the `else` block runs.

## 3. Evaluating Values with `bool()`

The `bool()` function checks a value and converts it into a Boolean result.

It returns either `True` or `False`, depending on the value.

```python
print(bool("Hello"))
print(bool(15))
```

**Output:**
```text
True
True
```

You can also use variables as arguments:

```python
x = "Hello"
y = 15

print(bool(x))
print(bool(y))
```

**Output:**
```text
True
True
```

## 4. Values That Evaluate to True

In Python, most values are considered `True` when they contain some data.

Examples include:

- Non-empty strings
- Numbers other than zero
- Lists containing at least one item
- Non-empty tuples, sets, and dictionaries

```python
print(bool("abc"))
print(bool(123))
print(bool(["apple", "cherry", "banana"]))
```

**Output:**
```text
True
True
True
```

Even a string containing only spaces is considered `True`, because it is not empty.

## 5. Values That Evaluate to False

Certain values are treated as `False` by Python. These are commonly called *falsy values*.

The main examples are:

| Value | Result |
|---|---|
| `False` | `False` |
| `None` | `False` |
| `0` | `False` |
| `""` | `False` |
| `()` | `False` |
| `[]` | `False` |
| `{}` | `False` |
| `set()` | `False` |

**Example:**

```python
print(bool(False))
print(bool(None))
print(bool(0))
print(bool(""))
print(bool(()))
print(bool([]))
print(bool({}))
print(bool(set()))
```

**Output:**
```text
False
False
False
False
False
False
False
False
```

### Custom Objects and Boolean Values

Python can also evaluate objects created from your own classes.

If a class defines the `__len__()` method and it returns `0`, its objects are considered `False` in Boolean evaluations.

```python
class MyClass:
    def __len__(self):
        return 0

obj = MyClass()

print(bool(obj))
```

**Output:**
```text
False
```

💡 **Note:** If an object does not define `__bool__()` or `__len__()`, it normally evaluates to `True`.

## 6. Functions That Return Boolean Values

Functions can also return Boolean results.

This is useful when you want a function to check something and report whether a condition is satisfied.

```python
def my_function():
    return True

print(my_function())
```

**Output:**
```text
True
```

### Using Boolean Functions with If-Else

You can use the result of a function directly inside an `if` statement.

```python
def my_function():
    return True

if my_function():
    print("YES!")
else:
    print("NO!")
```

**Output:**
```text
YES!
```

Because the function returns `True`, Python executes the first block.

## 7. Checking Data Types with `isinstance()`

Python provides a built-in function called `isinstance()`.

It checks whether an object belongs to a particular data type and returns a Boolean result.

**Syntax:**

```python
isinstance(object, data_type)
```

**Example:**

```python
x = 200

print(isinstance(x, int))
```

**Output:**
```text
True
```

Since `x` is an integer, the result is `True`.

Another example:

```python
name = "John"

print(isinstance(name, int))
print(isinstance(name, str))
```

**Output:**
```text
False
True
```

## 📌 Quick Summary

| Concept | Description |
|---|---|
| `True` | Represents a true condition. |
| `False` | Represents a false condition. |
| `bool()` | Converts a value into a Boolean result. |
| `if / else` | Executes code depending on a condition. |
| `isinstance()` | Checks whether an object belongs to a specific data type. |
| `__len__()` | Can influence the Boolean value of a custom object. |

### Key Points to Remember

- Python has only two Boolean values: `True` and `False`.
- Boolean values are useful for making decisions.
- Most non-empty values evaluate to `True`.
- Empty values and zero generally evaluate to `False`.
- Functions can return Boolean values.
- `isinstance()` is useful for checking data types.

---

📚 **Further Reading:**
- [Python True Keyword](https://www.w3schools.com/python/ref_keyword_true.asp)
- [Python False Keyword](https://www.w3schools.com/python/ref_keyword_false.asp)
- [Python bool() Function](https://www.w3schools.com/python/ref_func_bool.asp)
- [Python isinstance() Function](https://www.w3schools.com/python/ref_func_isinstance.asp)
