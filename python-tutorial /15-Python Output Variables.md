# Python Output Variables

## 1. Displaying Variables

The `print()` function can be used to display the contents of variables.

Instead of writing a value directly inside `print()`, you can pass a variable name to display the value stored in it.

### Example

```python
language = "Python is interesting!"
print(language)
```

**Output:**

```text
Python is interesting!
```

Python reads the variable and displays its current value.

---

## 2. Printing Multiple Variables with Commas

You can display several variables in a single `print()` statement by separating them with commas.

### Example

```python
a = "Learning"
b = "Python"
c = "is fun!"

print(a, b, c)
```

**Output:**

```text
Learning Python is fun!
```

Python automatically inserts a space between the values when commas are used.

This method is particularly useful when working with variables that contain different data types.

---

## 3. Combining Variables with the `+` Operator

Another way to display multiple variables together is to use the `+` operator.

When used with strings, `+` joins the text values together. This operation is called **string concatenation**.

### Example

```python
first = "Good "
second = "morning!"
 
print(first + second)
```

**Output:**

```text
Good morning!
```

### Understanding Spaces

Unlike commas, the `+` operator does not automatically insert spaces between strings.

If you want a space between words, you must include it in one of the string values.

```python
a = "Python"
b = "is"
c = "awesome"

print(a + " " + b + " " + c)
```

**Output:**

```text
Python is awesome
```

Without the additional spaces, the result would be:

```text
Pythonisawesome
```

---

## 4. Using `+` with Numbers

The behavior of the `+` operator changes depending on the data types involved.

When both values are numbers, Python performs mathematical addition instead of joining them as text.

### Example

```python
x = 15
y = 25

print(x + y)
```

**Output:**

```text
40
```

Here, Python adds the two numerical values and displays their sum.

---

## 5. Mixing Strings and Numbers with `+`

You cannot directly use the `+` operator to combine a string and a number.

Python raises a `TypeError` because these two data types cannot be concatenated directly.

### Incorrect Example

```python
age = 25
name = "Alex"

print(age + name)
```

**Error:**

```text
TypeError: unsupported operand type(s) for +: 'int' and 'str'
```

### Correct Approach: Using Commas

A simple way to display different data types together is to separate them with commas.

```python
age = 25
name = "Alex"

print(name, age)
```

**Output:**

```text
Alex 25
```

The `print()` function automatically handles the different data types and adds a space between the values.

---

## 6. Comma vs. Plus Operator

Both methods can display multiple variables, but they work differently.

| Feature | Comma (`,`) | Plus (`+`) |
|---|---|---|
| Combines strings | Yes | Yes |
| Adds numbers | No | Yes |
| Automatically inserts spaces | Yes | No |
| Supports different data types together | Yes | Not directly |

### Example

```python
a = "Hello"
b = "World"

print(a, b)
print(a + b)
```

**Output:**

```text
Hello World
HelloWorld
```

Notice how the comma automatically adds a space, while the `+` operator joins the strings without one.

---

## 7. Key Takeaways

- The `print()` function can display variables directly.
- Multiple variables can be printed together using commas.
- Commas automatically add spaces between printed values.
- The `+` operator joins strings through concatenation.
- The `+` operator performs addition when used with numbers.
- Directly combining strings and numbers with `+` causes a `TypeError`.
- Using commas is a convenient way to display values with different data types.

**Remember:** Use commas when you want to display different types of values together. Use `+` when you want to perform numerical addition or concatenate strings.
