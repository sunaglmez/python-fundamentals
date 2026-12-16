# Python Variable Names

## 1. Choosing Variable Names

In Python, variables can have short names or more meaningful names depending on their purpose.

For example:

```python
x = 25
username = "Alex"
total_price = 150
```

Although short names are allowed, descriptive names make code easier to understand and maintain.

A good variable name should clearly indicate what kind of information it stores.

---

## 2. Rules for Naming Variables

Python has specific rules that must be followed when creating variable names.

### Naming Rules

1. **Start with a letter or underscore:** A variable name must begin with a letter (`A-Z`, `a-z`) or an underscore (`_`).

2. **Do not start with a number:** Numbers are allowed in variable names, but they cannot appear as the first character.

3. **Use permitted characters:** Variable names can contain letters, digits, and underscores. Spaces and special characters are not allowed.

4. **Respect capitalization:** Python treats uppercase and lowercase letters as different characters.

5. **Avoid reserved keywords:** Words that already have a special meaning in Python cannot be used as variable names.

### Valid Variable Names

```python
name = "Alex"
user_name = "Alex"
_user_name = "Alex"
userName = "Alex"
USERNAME = "Alex"
user2 = "Alex"
```

All these names follow Python's naming rules.

### Invalid Variable Names

```python
2user = "Alex"
user-name = "Alex"
user name = "Alex"
```

These names are invalid because:

- `2user` begins with a number.
- `user-name` contains a hyphen.
- `user name` contains a space.

---

## 3. Variable Names Are Case-Sensitive

Python distinguishes between uppercase and lowercase letters when identifying variables.

As a result, names that look similar but have different capitalization represent separate variables.

### Example

```python
name = "Alex"
Name = "John"
NAME = "Emma"

print(name)
print(Name)
print(NAME)
```

**Output:**

```text
Alex
John
Emma
```

Even though the names contain the same letters, Python considers them three different variables.

---

## 4. Naming Variables with Multiple Words

When a variable name contains several words, writing everything together can make it difficult to read.

Python programmers commonly use three naming conventions to improve readability.

### 4.1 Camel Case

In camel case, the first word starts with a lowercase letter, while every following word begins with an uppercase letter.

```python
firstName = "John"
totalPrice = 250
userAccountNumber = 12345
```

### 4.2 Pascal Case

In Pascal case, every word starts with an uppercase letter, including the first one.

```python
FirstName = "John"
TotalPrice = 250
UserAccountNumber = 12345
```

### 4.3 Snake Case

In snake case, all words are usually written in lowercase and separated by underscores (`_`).

```python
first_name = "John"
total_price = 250
user_account_number = 12345
```

### Comparison

| Naming Style | Example |
|---|---|
| Camel Case | `firstName` |
| Pascal Case | `FirstName` |
| Snake Case | `first_name` |

**Python convention:** Snake case is generally preferred for ordinary variable and function names according to PEP 8, Python's official style guide.

---

## 5. Good Naming Practices

Following a few simple practices can make your code more organized:

- Choose names that describe the stored information.
- Avoid unnecessarily short or unclear names.
- Use underscores to separate words when following snake case.
- Keep capitalization consistent.
- Avoid Python keywords and built-in names when choosing identifiers.

**Example:**

```python
# Less descriptive
x = 500
y = 20

# More descriptive
product_price = 500
discount_rate = 20
```

The second version makes the purpose of each variable much easier to understand.

---

## 6. Key Takeaways

- Variable names can contain letters, numbers, and underscores.
- A variable name cannot begin with a number.
- Spaces and hyphens are not allowed.
- Python treats uppercase and lowercase letters differently.
- Reserved keywords cannot be used as variable names.
- Camel case, Pascal case, and snake case are common naming conventions.
- Snake case is the recommended style for regular Python variables.

**Remember:** Good variable names make your code easier to read, understand, and maintain.
