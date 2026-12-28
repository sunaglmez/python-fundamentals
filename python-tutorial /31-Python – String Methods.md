# 🐍 Python – String Methods

Python includes many built-in string methods that help us search, format, check, and manipulate text.

These methods make working with strings much easier without writing everything from scratch.

## 💡 Important Note

String methods do not modify the original string. Instead, they return a new value.

For example:

```python
text = "hello"

result = text.upper()

print(result)  # HELLO
print(text)    # hello
```

As you can see, the original variable remains unchanged.

---

## 1. Changing Letter Cases

These methods allow you to control how uppercase and lowercase letters appear.

| Method | Description |
|---|---|
| `capitalize()` | Makes the first character uppercase and the remaining characters lowercase. |
| `casefold()` | Converts text into a lowercase form suitable for case-insensitive comparisons. |
| `lower()` | Changes all letters to lowercase. |
| `upper()` | Changes all letters to uppercase. |
| `swapcase()` | Changes uppercase letters to lowercase and vice versa. |
| `title()` | Makes the first letter of each word uppercase. |

**Example:**

```python
text = "hello WORLD"

print(text.capitalize())
print(text.lower())
print(text.upper())
print(text.swapcase())
print(text.title())
```

---

## 2. Searching and Counting

These methods help you find specific characters or determine how often something appears in a string.

| Method | Description |
|---|---|
| `count()` | Counts how many times a specific value appears. |
| `find()` | Returns the position of the first match, or `-1` if it cannot find it. |
| `index()` | Finds the position of a value. Raises an error if it does not exist. |
| `rfind()` | Searches for a value starting from the right side. |
| `rindex()` | Returns the last matching position. Raises an error if no match exists. |
| `startswith()` | Checks whether a string begins with a specific value. |
| `endswith()` | Checks whether a string finishes with a specific value. |

**Example:**

```python
text = "Python is easy to learn"

print(text.count("o"))       
print(text.find("easy"))     
print(text.startswith("Python"))
print(text.endswith("learn"))
```

---

## 3. Checking String Content

These methods return either `True` or `False` depending on the characters inside the string.

| Method | Description |
|---|---|
| `isalnum()` | Checks whether all characters are letters or numbers. |
| `isalpha()` | Checks whether all characters are alphabetic letters. |
| `isascii()` | Checks whether all characters belong to the ASCII character set. |
| `isdecimal()` | Checks whether all characters are decimal digits. |
| `isdigit()` | Checks whether all characters are digits. |
| `isnumeric()` | Checks whether all characters represent numeric values. |
| `isidentifier()` | Checks whether the string is a valid Python identifier. |
| `islower()` | Checks whether all cased letters are lowercase. |
| `isupper()` | Checks whether all cased letters are uppercase. |
| `isspace()` | Checks whether all characters are whitespace. |
| `istitle()` | Checks whether the string follows title-case formatting. |
| `isprintable()` | Checks whether all characters can be displayed as printable characters. |

**Example:**

```python
text = "Python123"

print(text.isalnum())  # True
print(text.isalpha())  # False
print(text.isupper())  # False

number = "12345"

print(number.isdigit())  # True
print(number.isdecimal())  # True
```

---

## 4. Removing and Replacing Characters

These methods are useful when you need to clean up or modify text.

| Method | Description |
|---|---|
| `strip()` | Removes whitespace from both ends of a string. |
| `lstrip()` | Removes whitespace from the left side. |
| `rstrip()` | Removes whitespace from the right side. |
| `replace()` | Replaces one part of a string with another. |

**Example:**

```python
text = "  Hello Python  "

print(text.strip())
print(text.lstrip())
print(text.rstrip())

message = "I like Java"
print(message.replace("Java", "Python"))
```

---

## 5. Splitting and Joining Strings

These methods allow you to divide text into smaller pieces or combine multiple values into one string.

| Method | Description |
|---|---|
| `split()` | Divides a string into a list using a separator. |
| `rsplit()` | Splits a string starting from the right side. |
| `splitlines()` | Divides text into separate lines. |
| `join()` | Combines iterable elements into one string using a separator. |
| `partition()` | Divides a string into three parts around the first match. |
| `rpartition()` | Divides a string into three parts around the last match. |

**Example – split():**

```python
text = "apple,banana,orange"

result = text.split(",")

print(result)
```

**Output:**
```text
['apple', 'banana', 'orange']
```

**Example – join():**

```python
fruits = ["apple", "banana", "orange"]

result = " - ".join(fruits)

print(result)
```

**Output:**
```text
apple - banana - orange
```

---

## 6. Formatting and Alignment

These methods help organize text and control its appearance.

| Method | Description |
|---|---|
| `center()` | Places text in the middle of a specified width. |
| `ljust()` | Aligns text to the left within a given width. |
| `rjust()` | Aligns text to the right within a given width. |
| `zfill()` | Adds zeros to the beginning until the required length is reached. |
| `format()` | Inserts values into placeholders inside a string. |
| `format_map()` | Formats placeholders using a mapping, such as a dictionary. |
| `expandtabs()` | Replaces tab characters with a specified number of spaces. |

**Example:**

```python
text = "Python"

print(text.center(12, "-"))
print(text.ljust(12, "-"))
print(text.rjust(12, "-"))
print(text.zfill(10))
```

**Output:**
```text
---Python---
Python------
------Python
0000Python
```

---

## 7. Encoding and Translation

These methods are useful for converting text into different representations or replacing characters through translation rules.

| Method | Description |
|---|---|
| `encode()` | Converts a string into a bytes object using a selected encoding. |
| `maketrans()` | Creates a translation table for replacing characters. |
| `translate()` | Applies a translation table to a string. |

**Example:**

```python
text = "Hello World"

encoded = text.encode("utf-8")

print(encoded)
```

**Output:**
```text
b'Hello World'
```

---

## 📌 Quick Summary

Python provides many methods for working with strings. Here are some of the most commonly used ones:

| Task | Method |
|---|---|
| Convert to uppercase | `upper()` |
| Convert to lowercase | `lower()` |
| Capitalize text | `capitalize()` |
| Remove extra spaces | `strip()` |
| Replace text | `replace()` |
| Split text into a list | `split()` |
| Combine list elements | `join()` |
| Find a word | `find()` |
| Count characters | `count()` |
| Check if text contains only letters | `isalpha()` |
| Check if text contains only digits | `isdigit()` |

📚 **Further Reading:** [Python String Methods Reference](https://www.w3schools.com/python/python_ref_string.asp)

