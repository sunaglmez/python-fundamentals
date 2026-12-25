# Python String Methods – Modify Strings 🔤

## Introduction

Python provides several built-in methods that allow you to modify and work with strings.

These methods can change letter cases, remove unnecessary spaces, replace text, and split strings into smaller parts.

In this lesson, we will explore five useful string methods:

| Method | Purpose |
|---|---|
| `upper()` | Converts text to uppercase |
| `lower()` | Converts text to lowercase |
| `strip()` | Removes whitespace from the beginning and end |
| `replace()` | Replaces part of a string |
| `split()` | Splits a string into a list |

---

## 1. Convert to Uppercase – `upper()`

The `upper()` method converts all letters in a string to uppercase.

### Example

```python
a = "Hello, World!"

print(a.upper())
```

**Output:**

```text
HELLO, WORLD!
```

All lowercase letters become uppercase.

---

## 2. Convert to Lowercase – `lower()`

The `lower()` method converts all letters in a string to lowercase.

### Example

```python
a = "Hello, World!"

print(a.lower())
```

**Output:**

```text
hello, world!
```

This method is useful when you want to compare text without worrying about uppercase or lowercase differences.

### Example

```python
name = "ALICE"

print(name.lower() == "alice")
```

**Output:**

```text
True
```

---

## 3. Remove Whitespace – `strip()`

Whitespace includes spaces and other characters such as tabs and newline characters.

Sometimes a string contains unnecessary spaces at the beginning or end. The `strip()` method removes them.

### Example

```python
a = " Hello, World! "

print(a.strip())
```

**Output:**

```text
Hello, World!
```

**Important:** `strip()` removes whitespace from both ends of a string. It does not remove spaces between words.

```python
text = "  Hello Python  "

print(text.strip())
```

**Output:**

```text
Hello Python
```

---

## 4. Replace Text – `replace()`

The `replace()` method searches for a specific part of a string and replaces it with another value.

### Syntax

```python
string.replace(old_value, new_value)
```

- `old_value`: The text you want to replace.
- `new_value`: The replacement text.

### Example

```python
a = "Hello, World!"

print(a.replace("H", "J"))
```

**Output:**

```text
Jello, World!
```

You can also replace complete words:

```python
text = "I like Java"

print(text.replace("Java", "Python"))
```

**Output:**

```text
I like Python
```

You can optionally specify how many replacements to make:

```python
text = "apple apple apple"

print(text.replace("apple", "orange", 1))
```

**Output:**

```text
orange apple apple
```

Only the first occurrence is replaced.

---

## 5. Split a String – `split()`

The `split()` method divides a string into smaller pieces and returns them as a **list**.

By default, it separates text using whitespace. You can also specify your own separator.

### Example

```python
a = "Hello, World!"

print(a.split(","))
```

**Output:**

```python
['Hello', ' World!']
```

The comma is used as the separator, so Python divides the string at that position.

### Another Example

```python
text = "Python is easy to learn"

words = text.split()

print(words)
```

**Output:**

```python
['Python', 'is', 'easy', 'to', 'learn']
```

Notice that the result is a list, not a string.

You will learn more about lists in the Python Lists chapter.

---

## 6. Important: String Methods Do Not Change the Original String

Python strings are **immutable**, which means their contents cannot be changed directly after creation.

Methods such as `upper()`, `lower()`, and `replace()` return a new string instead of modifying the original one.

### Example

```python
text = "Hello"

text.upper()

print(text)
```

**Output:**

```text
Hello
```

The original variable remains unchanged.

To keep the modified result, assign it to a variable:

```python
text = "Hello"

text = text.upper()

print(text)
```

**Output:**

```text
HELLO
```

---

## 7. Quick Comparison

| Method | Example | Result |
|---|---|---|
| `upper()` | `"hello".upper()` | `"HELLO"` |
| `lower()` | `"HELLO".lower()` | `"hello"` |
| `strip()` | `" hello ".strip()` | `"hello"` |
| `replace()` | `"Hello".replace("H", "J")` | `"Jello"` |
| `split()` | `"a,b".split(",")` | `['a', 'b']` |

---

## 8. Practice Exercise 🧠

Which syntax correctly converts a string into uppercase letters?

**Options:**

1. `'Welcome'.upper()`
2. `'Welcome'.toUpper()`
3. `'Welcome'.toUpperCase()`

### Correct Answer

```python
'Welcome'.upper()
```

**Output:**

```text
WELCOME
```

Python uses `upper()` for uppercase conversion. Methods such as `toUpper()` and `toUpperCase()` are not standard Python string methods.

---

## 9. Extra Practice 🚀

Try to predict the output before running this code:

```python
text = "  I Love Python  "

a = text.strip()
b = a.upper()
c = b.replace("PYTHON", "PROGRAMMING")
d = c.split()

print(a)
print(b)
print(c)
print(d)
```

### Solution

```text
I Love Python
I LOVE PYTHON
I LOVE PROGRAMMING
['I', 'LOVE', 'PROGRAMMING']
```

---

## Key Takeaways

- `upper()` converts letters to uppercase.
- `lower()` converts letters to lowercase.
- `strip()` removes whitespace from both ends.
- `replace()` substitutes one part of a string with another.
- `split()` divides a string into a list.
- String methods return new values; they do not directly modify the original string.
- Python strings are immutable.
