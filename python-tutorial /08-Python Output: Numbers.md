# Python Output: Numbers

## 1. Displaying Numeric Values

The `print()` function can display numerical data as well as text.

Unlike strings, numbers can be written directly inside the parentheses without quotation marks.

### Example

```python
print(12)
print(450)
print(9876)
```

**Output:**

```text
12
450
9876
```

Python recognizes these values as numbers because they are not enclosed in quotation marks.

---

## 2. Calculations with `print()`

You can perform mathematical operations directly inside the `print()` function.

Python calculates the expression before displaying its result.

### Example

```python
print(10 + 5)
print(8 * 4)
print(20 - 7)
print(100 / 10)
```

**Output:**

```text
15
32
13
10.0
```

This means you do not need to calculate the result separately before printing it.

---

## 3. Combining Text and Numbers

A single `print()` statement can display both strings and numerical values.

To achieve this, separate each value with a comma. Python will display them together and automatically insert spaces between the arguments.

### Example

```python
print("My age:", 25)
print("Total price:", 150)
print("I bought", 4, "apples.")
```

**Output:**

```text
My age: 25
Total price: 150
I bought 4 apples.
```

### Important Details

- Strings must be enclosed in single or double quotes.
- Integers and decimal numbers do not require quotation marks.
- Commas allow different values to be passed to the same `print()` function.
- Python automatically separates comma-separated arguments with spaces by default.

---

## 4. Strings vs. Numbers

Although both strings and numbers can be displayed using `print()`, Python treats them as different data types.

| Value | Data Type | Example |
|---|---|---|
| `"Hello"` | String (`str`) | Text |
| `25` | Integer (`int`) | Whole number |
| `3.14` | Float (`float`) | Decimal number |
| `10 + 5` | Numeric expression | Mathematical calculation |

**Remember:** Quotation marks determine whether a value is treated as text or as a numeric value.

---

## 5. Key Takeaways

- Use `print()` to display numeric values.
- Numbers do not need quotation marks.
- Mathematical expressions can be evaluated inside `print()`.
- Use commas to display text and numbers together.
- Python automatically adds spaces between separate arguments in `print()`.
