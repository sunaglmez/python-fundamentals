# Python - Add List Items

Python provides several methods for adding new elements to a list. You can add an item at the end, place it at a specific position, or combine two collections.

## 1. `append()` – Add an Item to the End

The `append()` method adds a single element to the end of a list.

```python
fruits = ["apple", "banana", "cherry"]

fruits.append("orange")

print(fruits)
```

**Output:**
```text
['apple', 'banana', 'cherry', 'orange']
```

**Remember:**
- `append()` always adds the item at the end.
- It adds only one element at a time.
- The original list is modified.

## 2. `insert()` – Add an Item at a Specific Position

Use `insert()` when you want to choose where a new item should appear.

**Syntax:**
```python
list.insert(index, item)
```

- `index`: The position where the item will be added.
- `item`: The new element.

```python
fruits = ["apple", "banana", "cherry"]

fruits.insert(1, "orange")

print(fruits)
```

**Output:**
```text
['apple', 'orange', 'banana', 'cherry']
```

The new item is placed at index `1`. Existing elements move one position to the right.

## 3. `extend()` – Add Multiple Items

The `extend()` method adds elements from another iterable to the end of the current list.

```python
fruits = ["apple", "banana", "cherry"]
tropical = ["mango", "pineapple", "papaya"]

fruits.extend(tropical)

print(fruits)
```

**Output:**
```text
['apple', 'banana', 'cherry', 'mango', 'pineapple', 'papaya']
```

Unlike `append()`, `extend()` adds each element separately rather than adding the entire collection as one element.

## 4. Using `extend()` with Other Iterables

`extend()` is not limited to lists. It also works with other iterable objects, such as tuples, sets, and dictionaries.

### Example with a Tuple

```python
fruits = ["apple", "banana", "cherry"]
more_fruits = ("kiwi", "orange")

fruits.extend(more_fruits)

print(fruits)
```

**Output:**
```text
['apple', 'banana', 'cherry', 'kiwi', 'orange']
```

### Example with a String

A string is also iterable. Therefore, `extend()` adds its characters one by one.

```python
letters = ["a", "b"]

letters.extend("cat")

print(letters)
```

**Output:**
```text
['a', 'b', 'c', 'a', 't']
```

**Important:** When you use `extend()` with a dictionary, Python adds its keys to the list, not its values.

## Quick Comparison

| Method | What it does |
|---|---|
| `append(item)` | Adds one item to the end |
| `insert(index, item)` | Adds one item at a chosen position |
| `extend(iterable)` | Adds elements from another iterable |

## Practice

What will the following code print?

```python
numbers = [10, 20, 30]

numbers.append(40)
numbers.insert(1, 15)
numbers.extend([50, 60])

print(numbers)
```

**Output:**
```text
[10, 15, 20, 30, 40, 50, 60]
```

**Key takeaway:** Use `append()` for one new item, `insert()` when position matters, and `extend()` when you want to add multiple elements.
