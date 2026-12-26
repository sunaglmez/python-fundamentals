# 🐍 Python – Modifying Strings

Python provides several built-in methods that allow us to change and manipulate strings easily.

## 1. Uppercase – `upper()`

The `upper()` method converts all letters in a string to uppercase.

```python
text = "Hello, World!"

print(text.upper())
```

**Output:**
```text
HELLO, WORLD!
```

## 2. Lowercase – `lower()`

The `lower()` method changes all uppercase letters into lowercase letters.

```python
text = "Hello, World!"

print(text.lower())
```

**Output:**
```text
hello, world!
```

## 3. Removing Whitespace – `strip()`

Sometimes strings contain unnecessary spaces at the beginning or end. The `strip()` method removes these extra spaces.

```python
text = "  Hello, World!  "

print(text.strip())
```

**Output:**
```text
Hello, World!
```

💡 **Note:** `strip()` removes whitespace from both ends of a string, but it does not remove spaces between words.

## 4. Replacing Text – `replace()`

The `replace()` method allows us to find a specific part of a string and replace it with something else.

```python
text = "Hello, World!"

print(text.replace("H", "J"))
```

**Output:**
```text
Jello, World!
```

You can also replace complete words or longer parts of a string.

## 5. Splitting Strings – `split()`

The `split()` method divides a string into smaller parts and stores them in a list.

You can specify which character should be used as the separator.

```python
text = "Hello, World!"

result = text.split(",")

print(result)
```

**Output:**
```python
['Hello', ' World!']
```

💡 **Note:** If you don't specify a separator, `split()` uses whitespace by default.

## 6. Quick Summary

| Method | Description |
|---|---|
| `upper()` | Converts letters to uppercase. |
| `lower()` | Converts letters to lowercase. |
| `strip()` | Removes whitespace from both ends. |
| `replace()` | Replaces specific text with new text. |
| `split()` | Divides a string into a list. |

## 📝 Practice Exercise

**Question:** Which expression correctly converts a string into uppercase letters?

- `'Welcome'.upper()` ✅
- `'Welcome'.toUpper()`
- `'Welcome'.toUpperCase()`

**Correct Answer:**
```python
print('Welcome'.upper())
```

**Output:**
```text
WELCOME
```

---

📚 **Further Reading:** [Python String Methods](https://www.w3schools.com/python/python_ref_string.asp)
