# 🐍 Python – Escape Characters

Escape characters are special combinations used inside strings to represent characters that would otherwise cause problems or have a special meaning.

An escape sequence starts with a backslash (`\`), followed by another character.

## 1. The Problem with Quotation Marks

Imagine you want to include double quotation marks inside a string that already uses double quotes.

The following code produces a syntax error:

```python
txt = "We are the so-called "Vikings" from the north."
```

Python gets confused because it treats the quotation marks around `"Vikings"` as the end of the string.

### Using the Escape Character

To solve this issue, place a backslash (`\`) before the inner quotation marks.

```python
txt = "We are the so-called \"Vikings\" from the north."

print(txt)
```

**Output:**
```text
We are the so-called "Vikings" from the north.
```

The `\"` sequence tells Python to display a quotation mark instead of treating it as the end of the string.

## 2. Common Escape Characters

Python supports several escape sequences. Each one has a different purpose.

| Escape Sequence | Description | Example |
|---|---|---|
| `\'` | Inserts a single quotation mark. | `'It\'s Python'` |
| `\"` | Inserts a double quotation mark. | `"He said \"Hello\""` |
| `\\` | Inserts a backslash. | `"C:\\Users\\Admin"` |
| `\n` | Starts a new line. | `"Hello\nWorld"` |
| `\r` | Moves the output position to the beginning of the line. | `"Hello\rWorld"` |
| `\t` | Adds a horizontal tab. | `"Hello\tWorld"` |
| `\b` | Removes the previous character in supported output contexts. | `"Hello\b"` |
| `\f` | Inserts a form feed character. | `"Hello\fWorld"` |
| `\ooo` | Represents a character using an octal value. | `"\101"` |
| `\xhh` | Represents a character using a hexadecimal value. | `"\x41"` |

## 3. Examples of Escape Characters

### New Line – `\n`

Use `\n` when you want to display text on separate lines.

```python
txt = "Hello\nWorld"

print(txt)
```

**Output:**
```text
Hello
World
```

### Tab – `\t`

The `\t` sequence adds horizontal spacing between text.

```python
txt = "Name:\tJohn"

print(txt)
```

**Output:**
```text
Name:   John
```

### Backslash – `\\`

Since a single backslash starts an escape sequence, you need two backslashes to display one.

```python
txt = "C:\\Users\\Admin"

print(txt)
```

**Output:**
```text
C:\Users\Admin
```

### Single Quote – `\'`

You can use `\'` to include a single quotation mark inside a string.

```python
txt = 'It\'s a beautiful day!'

print(txt)
```

**Output:**
```text
It's a beautiful day!
```

## 4. Key Points

- Escape sequences begin with a backslash (`\`).
- They help you insert special characters into strings.
- Use `\"` and `\'` for quotation marks.
- Use `\\` when you want to display a backslash.
- Use `\n` to create a new line.
- Use `\t` to add horizontal spacing.

---

📚 **Further Reading:** [Python Escape Characters](https://www.w3schools.com/python/gloss_python_escape_characters.asp)
