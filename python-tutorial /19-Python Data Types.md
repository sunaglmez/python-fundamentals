# Python Data Types

## 1. What Are Data Types?

A data type defines the kind of value that a variable can hold. Python uses different data types to represent numbers, text, collections, logical values, and other kinds of information.

For example:

```python
name = "Alice"
age = 25
height = 1.68
is_student = True
```

Each variable stores a different kind of value:

- `name` → Text (`str`)
- `age` → Integer (`int`)
- `height` → Decimal number (`float`)
- `is_student` → Boolean (`bool`)

**Why are data types important?**

Different types support different operations. For example, mathematical calculations can be performed with numbers, while strings are mainly used to work with text.

---

## 2. Python's Built-in Data Types

Python provides several built-in data types. They can be organized into the following groups:

| Category | Data Types                         | Purpose                                |
| -------- | ---------------------------------- | -------------------------------------- |
| Text     | `str`                              | Stores text                            |
| Numeric  | `int`, `float`, `complex`          | Represents numbers                     |
| Sequence | `list`, `tuple`, `range`           | Stores or represents ordered sequences |
| Mapping  | `dict`                             | Stores key-value pairs                 |
| Set      | `set`, `frozenset`                 | Stores unique elements                 |
| Boolean  | `bool`                             | Represents True or False               |
| Binary   | `bytes`, `bytearray`, `memoryview` | Works with binary data                 |
| None     | `NoneType`                         | Represents the absence of a value      |

Let's examine these types individually.

---

## 3. Numeric Data Types

Numeric types are used when working with numbers and mathematical operations.

### 3.1 Integer (`int`)

An integer is a whole number without a decimal part. It can be positive, negative, or zero.

```python
age = 25
temperature = -10
score = 0

print(type(age))
```

**Output:**

```text
<class 'int'>
```

More examples:

```python
a = 100
b = -45
c = 0
```

### 3.2 Float (`float`)

A float represents a number with a decimal point.

```python
price = 19.99
height = 1.75
temperature = -3.5

print(type(price))
```

**Output:**

```text
<class 'float'>
```

**Important:** Python uses a dot (`.`), not a comma, to represent decimal numbers.

```python
x = 10.5  # Correct
```

### 3.3 Complex (`complex`)

Complex numbers contain two parts: a real part and an imaginary part. Python uses `j` to represent the imaginary component.

```python
number = 3 + 4j

print(number)
print(type(number))
```

**Output:**

```text
(3+4j)
<class 'complex'>
```

Complex numbers are commonly used in scientific and mathematical applications.

---

## 4. Text Data Type (`str`)

A string represents a sequence of characters, such as names, sentences, and other text.

Strings can be written using single or double quotation marks.

```python
first_name = "John"
last_name = 'Smith'
message = "Welcome to Python!"

print(type(first_name))
```

**Output:**

```text
<class 'str'>
```

### Working with Strings

You can combine strings using the `+` operator.

```python
first_name = "John"
last_name = "Smith"

full_name = first_name + " " + last_name

print(full_name)
```

**Output:**

```text
John Smith
```

You can also repeat a string using the `*` operator.

```python
word = "Hello "

print(word * 3)
```

**Output:**

```text
Hello Hello Hello
```

**Important:** Even if a value contains numbers, it is still a string when it is enclosed in quotation marks.

```python
a = 100
b = "100"

print(type(a))
print(type(b))
```

The first variable is an integer, while the second is a string.

---

## 5. Sequence Data Types

Sequence types represent collections of values in a particular order.

Python has three important sequence types: `list`, `tuple`, and `range`.

### 5.1 List (`list`)

A list stores multiple values in a single variable. Lists are ordered and mutable, meaning their contents can be changed after creation.

Lists are written using square brackets `[]`.

```python
fruits = ["apple", "banana", "orange"]

print(fruits)
print(type(fruits))
```

**Output:**

```text
['apple', 'banana', 'orange']
<class 'list'>
```

**Accessing list elements:**

You can access individual elements using their index. Python indexing starts at `0`.

```python
fruits = ["apple", "banana", "orange"]

print(fruits[0])
print(fruits[1])
```

**Output:**

```text
apple
banana
```

**Changing list elements:**

```python
fruits[1] = "grape"

print(fruits)
```

**Output:**

```text
['apple', 'grape', 'orange']
```

You can also add new elements using `append()`.

```python
fruits.append("kiwi")
print(fruits)
```

### 5.2 Tuple (`tuple`)

A tuple is similar to a list because it can contain multiple ordered values. However, tuples are immutable, which means their elements cannot be changed after creation.

Tuples use parentheses `()`.

```python
colors = ("red", "green", "blue")

print(colors)
print(type(colors))
```

**Output:**

```text
('red', 'green', 'blue')
<class 'tuple'>
```

Accessing an element works just like with lists:

```python
print(colors[0])
```

**Output:**

```text
red
```

**List vs Tuple:**

| Feature           | List | Tuple |
| ----------------- | ---- | ----- |
| Syntax            | `[]` | `()`  |
| Ordered           | Yes  | Yes   |
| Mutable           | Yes  | No    |
| Allows duplicates | Yes  | Yes   |

Use a list when you need to modify a collection. Use a tuple when the collection should remain unchanged.

### 5.3 Range (`range`)

The `range()` function generates a sequence of integers. It is commonly used in loops.

```python
numbers = range(5)

print(list(numbers))
```

**Output:**

```text
[0, 1, 2, 3, 4]
```

Notice that the ending number (`5`) is not included.

The function can also accept three arguments:

```python
range(start, stop, step)
```

- `start`: The first number (default is `0`).
- `stop`: The number where the sequence ends (not included).
- `step`: The difference between consecutive numbers (default is `1`).

Example:

```python
numbers = range(2, 11, 2)

print(list(numbers))
```

**Output:**

```text
[2, 4, 6, 8, 10]
```

---

## 6. Mapping Data Type (`dict`)

A dictionary stores information as key-value pairs. Each key is associated with a value.

Dictionaries are created using curly brackets `{}`.

```python
person = {
    "name": "Alice",
    "age": 25,
    "city": "London"
}

print(person)
print(type(person))
```

**Output:**

```text
{'name': 'Alice', 'age': 25, 'city': 'London'}
<class 'dict'>
```

### Accessing Dictionary Values

Instead of using numerical indexes, you can retrieve values through their keys.

```python
print(person["name"])
print(person["age"])
```

**Output:**

```text
Alice
25
```

### Modifying Dictionary Values

You can update an existing value or add a new key-value pair.

```python
person["age"] = 26
person["job"] = "Developer"

print(person)
```

**Important points:**

- Dictionary keys must be unique.
- Values can have different data types.
- Dictionaries are mutable.
- Dictionaries preserve insertion order in modern Python.

---

## 7. Set Data Types

Sets are collections that contain unique elements. They do not support indexing and do not guarantee a particular element order.

### 7.1 Set (`set`)

A set is mutable, so you can add or remove elements.

Sets use curly brackets `{}`.

```python
numbers = {1, 2, 3, 3, 4, 4}

print(numbers)
print(type(numbers))
```

**Possible output:**

```text
{1, 2, 3, 4}
<class 'set'>
```

Notice that repeated values are automatically removed.

### Adding and Removing Elements

```python
fruits = {"apple", "banana"}

fruits.add("orange")
fruits.remove("banana")

print(fruits)
```

### 7.2 Frozenset (`frozenset`)

A frozenset is an immutable version of a set. Once created, its elements cannot be added or removed.

```python
colors = frozenset(["red", "green", "blue"])

print(colors)
print(type(colors))
```

**Set vs Frozenset:**

| Feature             | Set | Frozenset |
| ------------------- | --- | --------- |
| Mutable             | Yes | No        |
| Unique elements     | Yes | Yes       |
| Add/remove elements | Yes | No        |

---

## 8. Boolean Data Type (`bool`)

The Boolean type represents one of two logical values:

- `True`
- `False`

Boolean values are commonly used in conditions and decision-making.

```python
is_logged_in = True
has_permission = False

print(type(is_logged_in))
```

**Output:**

```text
<class 'bool'>
```

### Boolean Expressions

Comparisons produce Boolean results.

```python
age = 20

print(age >= 18)
print(age < 18)
```

**Output:**

```text
True
False
```

You can also combine conditions using logical operators:

```python
age = 25
has_id = True

print(age >= 18 and has_id)
```

**Output:**

```text
True
```

The main logical operators are:

| Operator | Meaning                                  |
| -------- | ---------------------------------------- |
| `and`    | True when both conditions are True       |
| `or`     | True when at least one condition is True |
| `not`    | Reverses a Boolean value                 |

---

## 9. Binary Data Types

Binary types are used to work with data represented as bytes rather than ordinary text. They are especially useful when handling files, images, network communication, and other low-level data operations.

### 9.1 Bytes (`bytes`)

A `bytes` object stores an immutable sequence of byte values.

```python
data = b"Hello"

print(data)
print(type(data))
```

**Output:**

```text
b'Hello'
<class 'bytes'>
```

The `b` prefix indicates that the value is a bytes object.

### 9.2 Bytearray (`bytearray`)

A bytearray is similar to bytes, but it is mutable.

```python
data = bytearray(5)

print(data)
print(type(data))
```

**Output:**

```text
bytearray(b'\x00\x00\x00\x00\x00')
<class 'bytearray'>
```

You can modify individual elements:

```python
data = bytearray(b"Hello")

data[0] = 74

print(data)
```

**Output:**

```text
bytearray(b'Jello')
```

### 9.3 Memoryview (`memoryview`)

A memoryview provides access to the underlying data of an object that supports the buffer protocol without creating a separate copy of that data.

```python
data = bytes(5)
view = memoryview(data)

print(view)
print(type(view))
```

This type is useful when working with binary data efficiently.

**Binary Types Comparison:**

| Type         | Mutable                          | Main Purpose                   |
| ------------ | -------------------------------- | ------------------------------ |
| `bytes`      | No                               | Immutable binary data          |
| `bytearray`  | Yes                              | Modifiable binary data         |
| `memoryview` | Depends on the underlying object | Accessing existing binary data |

---

## 10. None Type (`NoneType`)

Python uses `None` to represent the absence of a value.

It is often used when a variable has no assigned meaningful value yet or when a function does not explicitly return anything.

```python
result = None

print(result)
print(type(result))
```

**Output:**

```text
None
<class 'NoneType'>
```

### Checking for None

The recommended way to check whether a variable contains `None` is with the `is` operator.

```python
result = None

if result is None:
    print("There is no result yet.")
```

**Output:**

```text
There is no result yet.
```

Remember: `None` is not the same as `0`, `False`, or an empty string.

---

## 11. Checking Data Types with `type()`

Python provides the built-in `type()` function to determine the type of an object or variable.

**Syntax:**

```python
type(object)
```

Example:

```python
name = "Alice"
age = 25
price = 12.50
is_active = True

print(type(name))
print(type(age))
print(type(price))
print(type(is_active))
```

**Output:**

```text
<class 'str'>
<class 'int'>
<class 'float'>
<class 'bool'>
```

The output identifies the Python class associated with each value.

### Checking Multiple Variables

You can use `type()` to inspect different variables in the same program.

```python
values = [10, 3.14, "Python", True]

for value in values:
    print(value, "->", type(value))
```

**Output:**

```text
10 -> <class 'int'>
3.14 -> <class 'float'>
Python -> <class 'str'>
True -> <class 'bool'>
```

---

## 12. Assigning Specific Data Types

Python automatically determines a variable's type based on the value assigned to it. However, you can also use built-in constructor functions to create values of particular types.

Examples:

```python
text = str(100)
integer = int(15.8)
decimal = float(20)
complex_number = complex(2, 3)

print(text)
print(integer)
print(decimal)
print(complex_number)
```

**Output:**

```text
100
15
20.0
(2+3j)
```

Notice that `int(15.8)` removes the decimal part rather than rounding the number.

### More Type Constructors

```python
# String
x = str(25)

# Integer
y = int("50")

# Float
z = float("12.5")

# List
a = list(("red", "blue", "green"))

# Tuple
b = tuple(["red", "blue", "green"])

# Set
c = set([1, 2, 2, 3])

# Dictionary
d = dict(name="Alice", age=25)

# Boolean
e = bool(1)
```

**Important:** Not every conversion is valid. For example, converting a non-numeric string into an integer causes a `ValueError`.

```python
number = int("hello")
```

This code produces an error because `"hello"` cannot be interpreted as an integer.

---

## 13. Important Concept: Mutable vs Immutable

One important distinction between Python data types is whether their values can be modified after creation.

### Mutable Types

Mutable objects can be changed without creating a completely new object.

Examples:

- `list`
- `dict`
- `set`
- `bytearray`

```python
numbers = [1, 2, 3]

numbers.append(4)

print(numbers)
```

Output:

```text
[1, 2, 3, 4]
```

### Immutable Types

Immutable objects cannot be modified after they are created. Operations that appear to change them actually produce new objects.

Examples:

- `int`
- `float`
- `complex`
- `str`
- `tuple`
- `frozenset`
- `bytes`
- `bool`

```python
name = "Alice"

name = name + " Smith"

print(name)
```

A new string value is created and assigned to `name`.

**Quick Comparison:**

| Mutable     | Immutable   |
| ----------- | ----------- |
| `list`      | `int`       |
| `dict`      | `float`     |
| `set`       | `str`       |
| `bytearray` | `tuple`     |
|             | `bool`      |
|             | `bytes`     |
|             | `frozenset` |

---

## 14. Practice Exercises

Try answering these questions before checking the solutions.

### Exercise 1: Identify the Data Types

Determine the data type of each variable.

```python
a = 42
b = 8.75
c = "Python"
d = False
e = [1, 2, 3]
```

### Exercise 2: Use the `type()` Function

Write a program that prints the data type of all five variables from Exercise 1.

### Exercise 3: Convert Data Types

Convert the following values into the requested types:

```python
# Convert a string into an integer
number = "100"

# Convert an integer into a float
price = 25

# Convert a list into a tuple
colors = ["red", "green", "blue"]
```

### Exercise 4: Find the Difference

What is the difference between these two variables?

```python
a = 50
b = "50"

print(type(a))
print(type(b))
```

### Exercise 5: Predict the Output

What will this code display?

```python
numbers = [10, 20, 30]
numbers.append(40)

print(numbers)
print(type(numbers))
```

---

## 15. Exercise Solutions

\<details> \<summary>Click to reveal the answers\</summary>

### Exercise 1

| Variable | Data Type |
| -------- | --------- |
| `a`      | `int`     |
| `b`      | `float`   |
| `c`      | `str`     |
| `d`      | `bool`    |
| `e`      | `list`    |

### Exercise 2

```python
print(type(a))
print(type(b))
print(type(c))
print(type(d))
print(type(e))
```

### Exercise 3

```python
number = int("100")
price = float(25)
colors = tuple(["red", "green", "blue"])
```

### Exercise 4

`a` is an integer, whereas `b` is a string. Although both contain the number 50, their data types are different.

### Exercise 5

```text
[10, 20, 30, 40]
<class 'list'>
```

The `append()` method adds a new element to the end of the list.

\</details>

---

## Summary

- A data type determines what kind of value a variable represents.
- Python has several built-in data types, including numeric, text, sequence, mapping, set, Boolean, binary, and None types.
- The `type()` function identifies the type of an object.
- Python automatically assigns a data type when a value is stored in a variable.
- Constructor functions such as `int()`, `str()`, and `float()` can be used for type conversion.
- Mutable objects can be modified, while immutable objects cannot be changed after creation.
