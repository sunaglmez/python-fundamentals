# Python Variables: Assign Multiple Values

## 1. Assigning Different Values to Multiple Variables

Python allows you to initialize several variables within a single statement.

Instead of writing a separate assignment for each variable, you can place the variable names and their corresponding values on the same line.

### Example

```python
first_name, age, city = "Emma", 24, "Berlin"

print(first_name)
print(age)
print(city)
```

**Output:**

```text
Emma
24
Berlin
```

Python assigns each value to the variable in the same position:

- `first_name` receives `"Emma"`.
- `age` receives `24`.
- `city` receives `"Berlin"`.

**Important:** The number of variables on the left side must match the number of values on the right side. Otherwise, Python raises a `ValueError`.

### Incorrect Example

```python
a, b, c = 10, 20
```

**Error:**

```text
ValueError: not enough values to unpack
```

---

## 2. Assigning the Same Value to Multiple Variables

You can also initialize multiple variables with an identical value using a single assignment statement.

To do this, place the variable names on the left side and connect them with the assignment operator (`=`).

### Example

```python
a = b = c = 100

print(a)
print(b)
print(c)
```

**Output:**

```text
100
100
100
```

All three variables receive the same value.

This approach is useful when several variables need to start with an identical value.

---

## 3. Unpacking Collections

Python provides another useful feature called **unpacking**.

Unpacking means extracting individual elements from a collection and assigning them to separate variables.

For example, you can take values from a list or tuple and store each element in its own variable.

### Example: Unpacking a List

```python
colors = ["red", "green", "blue"]

first, second, third = colors

print(first)
print(second)
print(third)
```

**Output:**

```text
red
green
blue
```

### How Does It Work?

- `colors` contains three elements.
- Python extracts the elements in their original order.
- Each element is assigned to its corresponding variable.

The first variable receives the first element, the second variable receives the second element, and so on.

### Unpacking a Tuple

The same technique also works with tuples.

```python
coordinates = (10, 20, 30)

x, y, z = coordinates

print(x)
print(y)
print(z)
```

**Output:**

```text
10
20
30
```

---

## 4. Comparing Assignment Methods

| Method | Example | Purpose |
|---|---|---|
| Multiple assignment | `a, b = 10, 20` | Assign different values to different variables. |
| Same value assignment | `a = b = 10` | Give multiple variables the same value. |
| Unpacking | `a, b = [10, 20]` | Extract values from a collection. |

---

## 5. Key Takeaways

- Python allows multiple variables to be assigned in one statement.
- Different values can be assigned to different variables simultaneously.
- One value can be assigned to several variables using chained assignment.
- Unpacking extracts elements from collections such as lists and tuples.
- The number of variables must match the number of values during basic unpacking.
- Values are assigned according to their positions.

**Remember:** Multiple assignment and unpacking make Python code shorter and help you work with several values more efficiently.
