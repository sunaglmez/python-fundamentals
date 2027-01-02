# Python - List Methods 📚

Python provides several built-in methods for working with lists. These methods allow you to add, remove, search, copy, and rearrange list elements.

Below is a reference guide to the most commonly used list methods.

---

## 1. Adding Elements

| Method | Description |
| :--- | :--- |
| `append()` | Adds a new element to the end of a list. |
| `extend()` | Adds multiple elements from another iterable. |
| `insert()` | Places an element at a specific index. |

**Example:**

```python
fruits = ["apple", "banana"]

fruits.append("cherry")
fruits.insert(1, "orange")

print(fruits)
```

**Output:**
```text
['apple', 'orange', 'banana', 'cherry']
```

---

## 2. Removing Elements

| Method | Description |
| :--- | :--- |
| `remove()` | Deletes the first element matching a given value. |
| `pop()` | Removes an element using its index. |
| `clear()` | Removes every element but keeps the list. |

**Example:**

```python
fruits = ["apple", "banana", "cherry"]

fruits.remove("banana")

print(fruits)
```

**Output:**
```text
['apple', 'cherry']
```

---

## 3. Searching and Counting

| Method | Description |
| :--- | :--- |
| `index()` | Finds the index of the first matching element. |
| `count()` | Calculates how many times a value appears. |

**Example:**

```python
fruits = ["apple", "banana", "cherry", "banana"]

print(fruits.index("banana"))
print(fruits.count("banana"))
```

**Output:**
```text
1
2
```

- `index()` returns `1` because the first `"banana"` is at index 1.
- `count()` returns `2` because `"banana"` appears twice.

---

## 4. Copying Lists

| Method | Description |
| :--- | :--- |
| `copy()` | Creates a shallow copy of the existing list. |

**Example:**

```python
fruits = ["apple", "banana", "cherry"]

new_fruits = fruits.copy()

print(new_fruits)
```

**Output:**
```text
['apple', 'banana', 'cherry']
```

The new list is separate from the original list, although nested mutable objects are still shared.

---

## 5. Changing the Order of Elements

| Method | Description |
| :--- | :--- |
| `sort()` | Arranges elements in ascending order by default. |
| `reverse()` | Flips the current order of list elements. |

**Example:**

```python
numbers = [40, 10, 30, 20]

numbers.sort()

print(numbers)
```

**Output:**
```text
[10, 20, 30, 40]
```

---

## 6. Complete List Methods Reference

Here is a quick overview of all the methods covered in this section.

| Method | Main Purpose |
| :--- | :--- |
| `append()` | Add one element at the end. |
| `clear()` | Empty the list. |
| `copy()` | Create a shallow copy. |
| `count()` | Count matching elements. |
| `extend()` | Add elements from another iterable. |
| `index()` | Find the first matching index. |
| `insert()` | Add an element at a chosen position. |
| `pop()` | Remove an element by index. |
| `remove()` | Remove an element by value. |
| `reverse()` | Reverse the current order. |
| `sort()` | Sort the elements. |

---

## 💡 Important Notes

- List indexes start at `0`.
- `remove()` searches by value, while `pop()` removes by index.
- `append()` adds one object, whereas `extend()` adds elements individually.
- `sort()` and `reverse()` modify the original list.
- `index()` raises a `ValueError` if the requested value does not exist.
- Most list methods modify the existing list and return `None`. Methods such as `copy()`, `count()`, and `index()` return useful results.

---

## 📝 Quick Exercise

Which method is used to find how many times a specific value appears in a list?

**A)** `index()`

**B)** `count()`

**C)** `append()`

**Correct Answer:** B

**Explanation:** The `count()` method returns the number of occurrences of a specified element in a list.
