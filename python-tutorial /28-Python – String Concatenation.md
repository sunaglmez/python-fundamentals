# 🐍 Python – String Concatenation

String concatenation means joining two or more strings together to create a single string.

In Python, we can use the `+` operator to combine strings.

## 1. Joining Two Strings

You can use `+` to connect the values of two string variables.

```python
a = "Hello"
b = "World"

c = a + b

print(c)
```

**Output:**
```text
HelloWorld
```

💡 **Note:** Python joins the strings exactly as they are. It does not automatically add spaces between them.

## 2. Adding a Space Between Strings

If you want to separate the words, you can add a space using `" "` between the strings.

```python
a = "Hello"
b = "World"

c = a + " " + b

print(c)
```

**Output:**
```text
Hello World
```

## 3. Key Points

- The `+` operator combines strings.
- You can join multiple strings in a single expression.
- Use `" "` when you need a space between words.
- String concatenation creates a new combined string.

## 📝 Practice Exercise

Try combining these three variables into one sentence:

```python
first = "Python"
second = "is"
third = "awesome"

result = first + " " + second + " " + third

print(result)
```

**Expected Output:**
```text
Python is awesome
```
