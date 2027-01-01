# Python - Looping Through Lists 🔄

Python allows you to access and process list elements using different types of loops. You can use `for`, `while`, or even List Comprehension to work with list items.

---

## 1. Using a `for` Loop

The easiest way to go through a list is with a `for` loop.

Python automatically takes each element from the list and assigns it to the loop variable.

```python
fruits = ["apple", "banana", "cherry"]

for fruit in fruits:
    print(fruit)
```

**Output:**
```text
apple
banana
cherry
```

In this example:
- `fruit` represents the current element.
- The loop processes each item from beginning to end.
- The loop stops automatically when there are no more elements.

---

## 2. Looping Through List Indexes

You can also access list elements through their index numbers instead of using their values directly.

To do this, combine `range()` with `len()`.

```python
fruits = ["apple", "banana", "cherry"]

for i in range(len(fruits)):
    print(fruits[i])
```

**Output:**
```text
apple
banana
cherry
```

Let's understand how it works:

- `len(fruits)` returns the number of elements in the list (3).
- `range(3)` generates the numbers `0, 1, 2`.
- `fruits[i]` accesses the element at the current index.

**Remember:** List indexes start at `0`, not `1`.

---

## 3. Using a `while` Loop

A `while` loop can also be used to visit every element in a list.

However, you need to manage the index manually.

```python
fruits = ["apple", "banana", "cherry"]

i = 0

while i < len(fruits):
    print(fruits[i])
    i += 1
```

**Output:**
```text
apple
banana
cherry
```

How does this work?

1. `i = 0` sets the starting index.
2. `i < len(fruits)` checks whether the index is still valid.
3. `fruits[i]` prints the current element.
4. `i += 1` moves to the next index.

⚠️ **Important:** Don't forget to increase `i`. Otherwise, the loop may continue forever because the condition will never change.

---

## 4. Looping with List Comprehension

List Comprehension provides a shorter way to write certain operations involving lists.

You can also use it to execute an expression for every element.

```python
fruits = ["apple", "banana", "cherry"]

[print(fruit) for fruit in fruits]
```

**Output:**
```text
apple
banana
cherry
```

This is a compact alternative to a regular `for` loop.

The general structure is:

```python
[expression for item in iterable]
```

- `expression`: The operation performed on each item.
- `item`: The variable representing the current element.
- `iterable`: The collection being processed.

💡 List Comprehension is especially useful when you want to create a new list based on existing elements. We will explore that in more detail in the next topic.

---

## 5. Comparison of Looping Methods

| Method | How It Works |
| :--- | :--- |
| `for item in list` | Directly accesses each element. |
| `for i in range(len(list))` | Uses index numbers to access elements. |
| `while` | Repeats while a condition is true. |
| List Comprehension | Provides a compact way to process elements. |

---

## 📝 Quick Exercise

Which option shows the correct syntax for looping through a list?

**A)**
```python
for x in ["apple", "banana", "cherry"]:
    print(x)
```

**B)**
```python
for x in ["apple", "banana", "cherry"]
    print(x)
```

**C)**
```python
foreach x in ["apple", "banana", "cherry"]
    print(x)
```

**Correct Answer:** A

Python requires a colon (`:`) at the end of the `for` statement, followed by an indented code block.
