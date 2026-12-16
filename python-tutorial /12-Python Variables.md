# Python Variables

## 1. Understanding Variables

A **variable** is a named storage location used to hold information in a program.

Variables allow you to save values and use them whenever they are needed. Instead of writing the same value repeatedly, you can store it in a variable and refer to it by its name.

For example:

```python
name = "Alice"
age = 25

print(name)
print(age)
```

**Output:**

```text
Alice
25
```

Here:
- `name` is a variable containing the text `"Alice"`.
- `age` is a variable containing the number `25`.

The `=` symbol is called the **assignment operator**. It assigns a value to a variable.

---

## 2. Creating Variables

Python does not require a separate declaration step before using a variable.

A variable comes into existence when you assign its first value.

### Example

```python
city = "Berlin"
year = 2026
temperature = 18.5

print(city)
print(year)
print(temperature)
```

**Output:**

```text
Berlin
2026
18.5
```

Python automatically determines the data type based on the assigned value.

### Changing Variable Values

You can assign a different value to an existing variable whenever necessary. Python also allows the variable to hold a completely different data type.

```python
score = 100
score = "Excellent"

print(score)
```

**Output:**

```text
Excellent
```

Initially, `score` contains an integer. Later, its value is replaced with a string.

---

## 3. Type Conversion (Casting)

Sometimes you may need to convert a value from one data type into another. Python provides built-in functions for this process, which is called **casting** or **type conversion**.

Three commonly used conversion functions are:

| Function | Purpose | Example Result |
|---|---|---|
| `str()` | Converts a value into a string. | `"7"` |
| `int()` | Converts a value into an integer. | `7` |
| `float()` | Converts a value into a floating-point number. | `7.0` |

### Example

```python
a = str(7)
b = int(7.8)
c = float(7)

print(a)
print(b)
print(c)
```

**Output:**

```text
7
7
7.0
```

Notice that `int(7.8)` removes the decimal part rather than rounding the number.

---

## 4. Checking Variable Types

Python provides the `type()` function to identify the data type stored in a variable.

This is particularly useful when working with different kinds of values.

### Example

```python
username = "Alex"
quantity = 15
price = 9.99
is_active = True

print(type(username))
print(type(quantity))
print(type(price))
print(type(is_active))
```

**Output:**

```text
<class 'str'>
<class 'int'>
<class 'float'>
<class 'bool'>
```

### Common Data Types

- `str`: Used for text.
- `int`: Used for whole numbers.
- `float`: Used for decimal numbers.
- `bool`: Represents either `True` or `False`.

---

## 5. Single Quotes and Double Quotes

When storing text in a variable, you can use either single quotes (`' '`) or double quotes (`" "`).

Both approaches create a string, so there is no difference in their basic functionality.

### Example

```python
first_name = "Emma"
last_name = 'Smith'

print(first_name)
print(last_name)
```

**Output:**

```text
Emma
Smith
```

You can choose either quotation style, but it is good practice to stay consistent throughout your code.

---

## 6. Variable Names Are Case-Sensitive

Python distinguishes between uppercase and lowercase letters when reading variable names.

This means that two names with different capitalization are treated as separate variables.

### Example

```python
age = 25
Age = 30
AGE = 35

print(age)
print(Age)
print(AGE)
```

**Output:**

```text
25
30
35
```

All three variables are independent of each other.

Changing the capitalization of a variable name does not overwrite the value of another variable.

---

## 7. Important Rules for Variable Names

Python variable names must follow certain naming rules.

- A variable name must begin with a letter or an underscore (`_`).
- It cannot start with a number.
- It can contain letters, numbers, and underscores.
- Spaces and special characters such as `$` are not allowed.
- Variable names are case-sensitive.
- Python reserved keywords cannot be used as variable names.

### Examples

| Variable Name | Valid? |
|---|---|
| `username` | Yes |
| `_score` | Yes |
| `user_age` | Yes |
| `age2` | Yes |
| `2age` | No |
| `user name` | No |
| `$price` | No |

---

## 8. Key Takeaways

- Variables store values that can be reused throughout a program.
- Python creates a variable when a value is assigned to it.
- The assignment operator (`=`) is used to store values.
- A variable can hold different data types over time.
- Casting allows values to be converted between data types.
- The `type()` function identifies the type of a variable.
- Strings can use either single or double quotes.
- Variable names are case-sensitive.
- Following naming rules helps prevent syntax errors.

**Remember:** Variables are fundamental to programming because they allow your code to store, manage, and manipulate information.
