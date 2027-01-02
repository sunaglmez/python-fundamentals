# Python - Copying Lists 📋

Python provides different ways to create a copy of an existing list. However, assigning one list variable directly to another does not create an independent copy.

Let's look at the different methods.

---

## 1. Why Doesn't Direct Assignment Work?

You might think that you can copy a list simply by assigning it to another variable.

```python
fruits = ["apple", "banana", "cherry"]

new_fruits = fruits
```

But this does not create a new list. Both variables refer to the same list in memory.

For example:

```python
fruits = ["apple", "banana", "cherry"]

new_fruits = fruits

fruits.append("orange")

print(fruits)
print(new_fruits)
```

**Output:**
```text
['apple', 'banana', 'cherry', 'orange']
['apple', 'banana', 'cherry', 'orange']
```

Even though we added `"orange"` using `fruits`, the change is also visible through `new_fruits`.

This happens because both variables point to the same list.

---

## 2. Copying a List with `copy()`

The `copy()` method creates a separate list containing the same elements as the original one.

```python
fruits = ["apple", "banana", "cherry"]

new_fruits = fruits.copy()

print(new_fruits)
```

**Output:**
```text
['apple', 'banana', 'cherry']
```

Now let's modify the original list:

```python
fruits = ["apple", "banana", "cherry"]

new_fruits = fruits.copy()

fruits.append("orange")

print(fruits)
print(new_fruits)
```

**Output:**
```text
['apple', 'banana', 'cherry', 'orange']
['apple', 'banana', 'cherry']
```

As you can see, the change in the original list does not affect the copied list.

---

## 3. Copying a List with `list()`

Another option is to use the built-in `list()` function.

You can pass an existing list to this function to create a new list with the same elements.

```python
fruits = ["apple", "banana", "cherry"]

new_fruits = list(fruits)

print(new_fruits)
```

**Output:**
```text
['apple', 'banana', 'cherry']
```

This method also creates an independent list.

---

## 4. Copying a List with Slicing (`[:]`)

You can also use the slice operator to copy all elements of a list.

```python
fruits = ["apple", "banana", "cherry"]

new_fruits = fruits[:]

print(new_fruits)
```

**Output:**
```text
['apple', 'banana', 'cherry']
```

The `[:]` expression selects the entire list, from beginning to end, and creates a new list containing those elements.

---

## 5. Comparison of List Copying Methods

Python offers three common ways to create a separate copy of a list.

| Method | Example |
| :--- | :--- |
| `copy()` | `new_list = old_list.copy()` |
| `list()` | `new_list = list(old_list)` |
| Slicing | `new_list = old_list[:]` |

All three methods create a **shallow copy**.

💡 **Note:** A shallow copy creates a new outer list, but nested mutable objects inside it are still shared between the original and copied lists. For lists containing other lists or mutable objects, you may need `copy.deepcopy()` to create a fully independent copy.

---

## 📝 Quick Exercise

Which option correctly creates a separate copy of an existing list?

**A)**
```python
list2 = list1
```

**B)**
```python
list2 = list1.copy()
```

**C)**
```python
list2.copy(list1)
```

**Correct Answer:** B

**Explanation:** `copy()` creates a new list with the same elements. Direct assignment (`list2 = list1`) only creates another reference to the existing list.
