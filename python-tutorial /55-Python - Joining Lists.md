# Python - Joining Lists 🔗

In Python, you can combine two or more lists into a single list. This process is also called **concatenation**.

There are several ways to join lists. Let's explore the most common methods.

---

## 1. Joining Lists with the `+` Operator

One simple way to combine two lists is by using the `+` operator.

It creates a new list containing all elements from both lists.

```python
list1 = ["a", "b", "c"]
list2 = [1, 2, 3]

list3 = list1 + list2

print(list3)
```

**Output:**
```text
['a', 'b', 'c', 1, 2, 3]
```

In this example:
- `list1` contains three string elements.
- `list2` contains three integer elements.
- `list3` stores the combined elements.

**Important:** The `+` operator does not modify the original lists. It produces a new list.

---

## 2. Joining Lists with a `for` Loop

Another approach is to take each element from the second list and add it to the first list individually.

You can achieve this with a `for` loop and the `append()` method.

```python
list1 = ["a", "b", "c"]
list2 = [1, 2, 3]

for item in list2:
    list1.append(item)

print(list1)
```

**Output:**
```text
['a', 'b', 'c', 1, 2, 3]
```

How does it work?

1. The loop visits every element in `list2`.
2. `append()` adds the current element to the end of `list1`.
3. After the loop finishes, all elements have been added.

Unlike the `+` operator, this approach modifies `list1` directly.

---

## 3. Joining Lists with `extend()`

Python also provides the `extend()` method specifically for adding elements from another iterable to an existing list.

Instead of adding elements individually with a loop, you can use a single method call.

```python
list1 = ["a", "b", "c"]
list2 = [1, 2, 3]

list1.extend(list2)

print(list1)
```

**Output:**
```text
['a', 'b', 'c', 1, 2, 3]
```

The `extend()` method takes the elements from `list2` and adds them to the end of `list1`.

**Note:** The original `list1` is modified, while `list2` remains unchanged.

---

## 4. Difference Between `append()` and `extend()`

These two methods may look similar, but they behave differently when working with another list.

### Using `append()`

The entire second list is added as a single element.

```python
list1 = [1, 2, 3]
list2 = [4, 5, 6]

list1.append(list2)

print(list1)
```

**Output:**
```text
[1, 2, 3, [4, 5, 6]]
```

### Using `extend()`

Each element from the second list is added separately.

```python
list1 = [1, 2, 3]
list2 = [4, 5, 6]

list1.extend(list2)

print(list1)
```

**Output:**
```text
[1, 2, 3, 4, 5, 6]
```

---

## 5. Summary

| Method | How It Works | Modifies Original List? |
| :--- | :--- | :--- |
| `+` | Creates a new list containing both lists. | No |
| `for` + `append()` | Adds elements one at a time. | Yes |
| `extend()` | Adds all elements from another iterable. | Yes |

💡 **Remember:**
- Use `+` when you want to create a new combined list.
- Use `extend()` when you want to add multiple elements to an existing list.
- Use `append()` when you want to add an entire list as a single nested element.

---

## 📝 Quick Exercise

What will be the output of this code?

```python
list1 = [1, 2, 3]
list2 = [4, 5]

list1.extend(list2)

print(list1)
```

**A)**
```python
[1, 2, 3, [4, 5]]
```

**B)**
```python
[1, 2, 3, 4, 5]
```

**C)**
```python
[4, 5]
```

**Correct Answer:** B

**Explanation:** `extend()` adds each element of `list2` individually to the end of `list1`.
