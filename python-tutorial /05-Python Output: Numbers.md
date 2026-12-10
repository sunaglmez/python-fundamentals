# Python Output: Numbers

## 1. Displaying Numbers

Python's `print()` function is not limited to displaying text. It can also be used to show numeric values directly in the output.

An important difference between text and numbers is that **numeric values do not need quotation marks**.

### Example

```python
print(10)
print(250)
print(75000)
```

**Output:**

```text
10
250
75000
```

When Python encounters a number inside `print()`, it treats it as a numeric value rather than a string.

---

## 2. Performing Calculations Inside `print()`

You can use mathematical expressions directly inside the `print()` function.

Python evaluates the expression first and then displays the calculated result.

### Example

```python
print(8 + 4)
print(6 * 7)
print(20 - 5)
print(30 / 3)
```

**Output:**

```text
12
42
15
10.0
```

This allows you to perform calculations without creating separate variables.

---

## 3. Printing Text and Numbers Together

Sometimes you may want to display a sentence that contains both text and numeric values.

Python allows you to do this by separating the individual values with commas inside `print()`.

### Example

```python
print("My age is", 25)
print("The price is", 150)
print("I have", 3, "books.")
```

**Output:**

```text
My age is 25
The price is 150
I have 3 books.
```

Python automatically inserts a space between the values separated by commas.

Notice that:
- Text must be enclosed in quotation marks.
- Numbers can be written without quotation marks.
- Commas separate the different elements passed to `print()`.

---

## 4. Important Notes

| Data | Example | Quotation Marks |
|---|---|---|
| Text | `"Hello"` | Required |
| Integer | `25` | Not required |
| Decimal number | `3.14` | Not required |
| Mathematical expression | `5 + 10` | Not required |

**Remember:** Python can display text, numbers, and calculation results using the same `print()` function.

You will explore more advanced ways of combining text and numeric values when learning about **Variables** and **Strings**.
