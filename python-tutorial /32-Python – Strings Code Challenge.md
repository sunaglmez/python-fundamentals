# 🐍 Python – Strings Code Challenge

## 🎯 Challenge: String Basics

This exercise covers some of the most important string operations in Python, including slicing, changing letter cases, and using f-strings.

### Tasks

Complete the following steps:

1. Create a variable called `txt` and assign it the value `"Hello, World!"`.
2. Use string slicing to print characters from index `2` up to (but not including) index `5`.
3. Convert the entire string to uppercase and display the result.
4. Create another variable named `name` and assign it the value `"Python"`.
5. Use an f-string to display the message `"I love Python"` by inserting the `name` variable.

### 💻 Example Solution

```python
txt = "Hello, World!"

# Print characters from index 2 to 4
print(txt[2:5])

# Convert the text to uppercase
print(txt.upper())

# Create a name variable
name = "Python"

# Display a message using an f-string
print(f"I love {name}")
```

### Expected Output

```text
llo
HELLO, WORLD!
I love Python
```

### 📚 Concepts Practiced

| Concept | Python Syntax |
|---|---|
| Creating a string | `txt = "Hello"` |
| String slicing | `txt[2:5]` |
| Uppercase conversion | `txt.upper()` |
| Creating variables | `name = "Python"` |
| F-string formatting | `f"I love {name}"` |

**💡 Remember:** In Python slicing, the starting index is included, but the ending index is excluded. Therefore, `txt[2:5]` returns the characters at positions 2, 3, and 4.
