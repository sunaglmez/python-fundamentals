# 🐍 Python – Formatting Strings

String formatting allows us to insert variables and other values into text. It is especially useful when we need to combine strings with numbers.

## 1. The Problem with Combining Strings and Numbers

Python does not allow us to directly join a string and an integer using the `+` operator.

```python
age = 36

# This causes a TypeError
txt = "My name is John, I am " + age

print(txt)
```

**Why does this happen?**

Because `"My name is John, I am "` is a string, while `age` is an integer. Python cannot directly concatenate these two different data types.

There are different ways to solve this problem. One of the easiest methods is using **f-strings**.

## 2. F-Strings

F-strings provide a simple way to insert variables and expressions directly into a string.

They were introduced in Python 3.6.

To create an f-string:
- Add the letter `f` before the opening quotation mark.
- Put variables or expressions inside curly brackets `{}`.

```python
age = 36

txt = f"My name is John, I am {age}"

print(txt)
```

**Output:**
```text
My name is John, I am 36
```

💡 **Remember:** Python automatically converts the variable value into text when using an f-string.

## 3. Using Variables as Placeholders

You can insert different variables into a string by placing their names inside `{}`.

```python
price = 59

txt = f"The price is {price} dollars"

print(txt)
```

**Output:**
```text
The price is 59 dollars
```

This makes it easier to create dynamic messages without manually joining multiple strings.

## 4. Formatting Values with Modifiers

Sometimes displaying a value in its original form is not enough. You may want to control how numbers appear.

F-strings allow you to use formatting modifiers after a colon (`:`).

For example, `.2f` displays a floating-point number with exactly two decimal places.

```python
price = 59

txt = f"The price is {price:.2f} dollars"

print(txt)
```

**Output:**
```text
The price is 59.00 dollars
```

**Some useful formatting examples:**

| Format | Description | Example |
|---|---|---|
| `.2f` | Two decimal places | `59.00` |
| `.1f` | One decimal place | `59.0` |
| `.0f` | No decimal places | `59` |
| `%` | Percentage format | `0.5` → `50.000000%` |

## 5. Performing Calculations Inside F-Strings

You can also write mathematical expressions directly inside the curly brackets.

Python calculates the expression and inserts the result into the string.

```python
txt = f"The price is {20 * 59} dollars"

print(txt)
```

**Output:**
```text
The price is 1180 dollars
```

You can use different mathematical operations inside placeholders, such as:

```python
a = 10
b = 5

print(f"Addition: {a + b}")
print(f"Subtraction: {a - b}")
print(f"Multiplication: {a * b}")
print(f"Division: {a / b}")
```

**Output:**
```text
Addition: 15
Subtraction: 5
Multiplication: 50
Division: 2.0
```

## 6. Key Points

- F-strings make it easy to combine text with different data types.
- Use `f` before the quotation marks to create an f-string.
- Place variables and expressions inside `{}`.
- Use `:` to apply formatting rules.
- `.2f` displays a number with two decimal places.
- You can perform calculations directly inside placeholders.

---

📚 **Further Reading:** [Python String format() Method](https://www.w3schools.com/python/ref_string_format.asp)
