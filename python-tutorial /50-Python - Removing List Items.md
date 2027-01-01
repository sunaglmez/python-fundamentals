# Python - Removing List Items 🗑️

Python provides several ways to delete elements from a list. You can remove an item by its value, its index, or empty the entire list.

---

## 1. Remove an Item by Value (`remove()`)

The `remove()` method deletes an element by specifying its value.

```python
fruits = ["apple", "banana", "cherry"]

fruits.remove("banana")

print(fruits)
```

**Output:**
```text
['apple', 'cherry']
```

**Important:** If the same value appears multiple times, `remove()` only deletes its first occurrence.

```python
fruits = ["apple", "banana", "cherry", "banana"]

fruits.remove("banana")

print(fruits)
```

**Output:**
```text
['apple', 'cherry', 'banana']
```

---

## 2. Remove an Item by Index (`pop()`)

The `pop()` method removes an element using its index number.

```python
fruits = ["apple", "banana", "cherry"]

fruits.pop(1)

print(fruits)
```

**Output:**
```text
['apple', 'cherry']
```

If you call `pop()` without an index, Python automatically removes the last element.

```python
fruits = ["apple", "banana", "cherry"]

fruits.pop()

print(fruits)
```

**Output:**
```text
['apple', 'banana']
```

💡 **Tip:** The `pop()` method also returns the removed element, so you can store it in a variable.

```python
fruits = ["apple", "banana", "cherry"]

removed_item = fruits.pop(1)

print(removed_item)
```

**Output:**
```text
banana
```

---

## 3. Delete an Item Using `del`

The `del` keyword can remove an element by its index.

```python
fruits = ["apple", "banana", "cherry"]

del fruits[0]

print(fruits)
```

**Output:**
```text
['banana', 'cherry']
```

You can also use `del` to delete the entire list instead of removing individual elements.

```python
fruits = ["apple", "banana", "cherry"]

del fruits
```

After this operation, the `fruits` variable no longer exists.

---

## 4. Empty a List (`clear()`)

If you want to remove every element but keep the list itself, use the `clear()` method.

```python
fruits = ["apple", "banana", "cherry"]

fruits.clear()

print(fruits)
```

**Output:**
```text
[]
```

The list still exists, but it contains no elements.

---

## 5. Comparison of List Removal Methods

| Method | Description |
| :--- | :--- |
| `remove(value)` | Removes the first matching value. |
| `pop(index)` | Removes an element at a specific index. |
| `pop()` | Removes the last element. |
| `del list[index]` | Deletes an element using its index. |
| `del list` | Deletes the entire list variable. |
| `clear()` | Removes all elements but keeps the list. |

---

## 📝 Quick Exercise

Which method removes an element from a list using its index and can also return the removed value?

- `pop()`
- `push()`
- `delete()`

**Correct Answer:** `pop()`
