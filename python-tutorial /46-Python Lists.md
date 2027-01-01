# Python Lists

## 1. What Is a List?

A **list** is a data structure that allows you to store multiple values inside a single variable.

Lists are useful when you need to keep related data together instead of creating a separate variable for every item.

In Python, lists are created using square brackets `[]`.

### Example

```python
fruits = ["apple", "banana", "cherry"]

print(fruits)
```

**Output:**
```text
['apple', 'banana', 'cherry']
```

## 2. Main Features of Lists

Python lists have four important characteristics:

- **Ordered:** Items keep their position in the list.
- **Changeable:** You can add, update, or remove items.
- **Allow duplicates:** The same value can appear more than once.
- **Indexed:** Every item has an index number.

## 3. List Items and Indexing

Each item in a list has an index that identifies its position.

Python uses zero-based indexing, which means the first item starts at index `0`.

### Example

```python
fruits = ["apple", "banana", "cherry"]

print(fruits[0])
print(fruits[1])
print(fruits[2])
```

**Output:**
```text
apple
banana
cherry
```

| Item | Index |
|---|---:|
| apple | 0 |
| banana | 1 |
| cherry | 2 |

## 4. Lists Are Ordered

A list preserves the order of its elements.

When you add a new item, Python places it at the end of the list by default.

### Example

```python
colors = ["red", "blue", "green"]

colors.append("yellow")

print(colors)
```

**Output:**
```text
['red', 'blue', 'green', 'yellow']
```

The original items keep their positions, and the new item is added at the end.

**Note:** Some list methods, such as `sort()`, can change the order of elements.

## 5. Lists Are Changeable

Lists are mutable, which means you can modify them after creating them.

You can replace existing elements with new values.

### Example

```python
fruits = ["apple", "banana", "cherry"]

fruits[1] = "orange"

print(fruits)
```

**Output:**
```text
['apple', 'orange', 'cherry']
```

The item at index `1` has been replaced with `"orange"`.

## 6. Lists Allow Duplicate Values

Unlike some other collection types, lists can contain repeated elements.

### Example

```python
fruits = ["apple", "banana", "cherry", "apple"]

print(fruits)
```

**Output:**
```text
['apple', 'banana', 'cherry', 'apple']
```

Both occurrences of `"apple"` are stored separately in the list.

## 7. Finding the Length of a List

The built-in `len()` function tells you how many elements a list contains.

### Example

```python
numbers = [10, 20, 30, 40, 50]

print(len(numbers))
```

**Output:**
```text
5
```

The list contains five elements.

## 8. List Items and Data Types

Python lists can store values of different data types.

For example, you can create lists containing strings, integers, or Boolean values.

### Example: Different Data Types

```python
fruits = ["apple", "orange", "cherry"]

numbers = [10, 25, 40, 55]

answers = [True, False, True]
```

You can also combine different data types inside one list.

### Example: Mixed Data Types

```python
mylist = ["John", 25, True, 75.5]

print(mylist)
```

**Output:**
```text
['John', 25, True, 75.5]
```

This list contains:
- A string: `"John"`
- An integer: `25`
- A Boolean: `True`
- A float: `75.5`

## 9. Checking the Type of a List

Python identifies lists with the data type `list`.

You can use the `type()` function to check the type of an object.

### Example

```python
fruits = ["apple", "banana", "cherry"]

print(type(fruits))
```

**Output:**
```text
<class 'list'>
```

## 10. Creating Lists with the `list()` Constructor

Another way to create a list is by using the built-in `list()` constructor.

It can convert an iterable, such as a tuple, into a list.

### Example

```python
mylist = list(("apple", "banana", "cherry"))

print(mylist)
```

**Output:**
```text
['apple', 'banana', 'cherry']
```

**Important:** The double parentheses are necessary here because the inner parentheses create a tuple, which is passed to `list()`.

## 11. Python Collection Data Types

Python provides four main built-in collection types. Each one has different properties and is useful for different situations.

| Collection | Ordered | Changeable | Allows Duplicates |
|---|:---:|:---:|:---:|
| List | Yes | Yes | Yes |
| Tuple | Yes | No | Yes |
| Set | No | Partially* | No |
| Dictionary | Yes** | Yes | No duplicate keys |

### List
- Stores multiple values in a single variable.
- Keeps elements in their original order.
- Supports modifications and duplicate values.

### Tuple
- Similar to a list, but cannot be modified after creation.
- Maintains its element order.
- Allows duplicate values.

### Set
- Stores unique elements without maintaining a fixed order.
- Does not allow duplicate values.
- Individual elements cannot be changed, but items can be added or removed.

### Dictionary
- Stores information as key-value pairs.
- Maintains insertion order.
- Allows values to be updated.
- Each key must be unique.

**Additional Notes:**

- *Sets are not directly changeable at the element level, but you can add or remove elements.*
- **Dictionaries maintain insertion order in Python 3.7 and later. In Python 3.6, this behavior was an implementation detail of CPython.**

## 12. Important Notes

- Use square brackets `[]` to create a list.
- List indexing starts at `0`.
- Lists can contain different data types.
- Lists are mutable, so their contents can be modified.
- The `len()` function returns the number of elements.
- The `type()` function identifies an object's data type.
- You can create lists using either `[]` or the `list()` constructor.

---

## Quick Summary

```python
# Creating a list
fruits = ["apple", "banana", "cherry"]

# Accessing an item
print(fruits[0])

# Changing an item
fruits[1] = "orange"

# Adding an item
fruits.append("grape")

# Getting the number of items
print(len(fruits))

# Checking the data type
print(type(fruits))
```

**Remember:** Lists are one of the most commonly used data structures in Python. Understanding how they work will make it easier to manage and organize data in your programs.
