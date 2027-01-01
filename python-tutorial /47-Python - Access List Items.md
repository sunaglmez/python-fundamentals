# Python - Access List Items

## 1. Accessing List Items

You can retrieve individual elements from a list by using their index numbers.

Python uses zero-based indexing, which means the first element is at index `0`, the second at index `1`, and so on.

### Example

```python
fruits = ["apple", "banana", "cherry"]

print(fruits[1])
```

**Output:**
```text
banana
```

**Explanation:**

The element at index `1` is `"banana"`.

| Item | Index |
|---|---:|
| apple | 0 |
| banana | 1 |
| cherry | 2 |

## 2. Negative Indexing

Python also supports negative indexes, which allow you to access elements starting from the end of a list.

- `-1` → Last element
- `-2` → Second-to-last element
- `-3` → Third-to-last element

### Example

```python
fruits = ["apple", "banana", "cherry"]

print(fruits[-1])
```

**Output:**
```text
cherry
```

Negative indexing is especially useful when you want to access the last elements without knowing the exact length of the list.

## 3. Accessing a Range of Items (Slicing)

You can retrieve multiple elements from a list by specifying a range of indexes.

This operation is called **list slicing**.

### Syntax

```python
list[start:end]
```

- `start`: The index where the selection begins (included).
- `end`: The index where the selection stops (not included).

### Example

```python
fruits = ["apple", "banana", "cherry", "orange", "kiwi", "melon", "mango"]

print(fruits[2:5])
```

**Output:**
```text
['cherry', 'orange', 'kiwi']
```

**Explanation:**

Python starts at index `2` and stops before index `5`.

Therefore, the elements at indexes `2`, `3`, and `4` are returned.

## 4. Omitting the Starting Index

If you leave the starting index empty, Python automatically begins slicing from the first element.

### Example

```python
fruits = ["apple", "banana", "cherry", "orange", "kiwi", "melon", "mango"]

print(fruits[:4])
```

**Output:**
```text
['apple', 'banana', 'cherry', 'orange']
```

The slice begins at index `0` and stops before index `4`.

## 5. Omitting the Ending Index

If you do not specify an ending index, Python continues until the end of the list.

### Example

```python
fruits = ["apple", "banana", "cherry", "orange", "kiwi", "melon", "mango"]

print(fruits[2:])
```

**Output:**
```text
['cherry', 'orange', 'kiwi', 'melon', 'mango']
```

All elements starting from index `2` are included.

## 6. Slicing with Negative Indexes

Negative indexes can also be used when selecting a range of elements.

This allows you to define a slice by counting positions from the end of the list.

### Example

```python
fruits = ["apple", "banana", "cherry", "orange", "kiwi", "melon", "mango"]

print(fruits[-4:-1])
```

**Output:**
```text
['orange', 'kiwi', 'melon']
```

**Explanation:**

- `-4` points to `"orange"`.
- `-1` points to `"mango"`.
- The ending position is excluded.

Therefore, `"mango"` is not included in the result.

## 7. Checking Whether an Item Exists

You can use the `in` keyword to check whether a particular value is present in a list.

It returns `True` if the element exists and `False` otherwise.

### Example

```python
fruits = ["apple", "banana", "cherry"]

if "apple" in fruits:
    print("Apple was found in the list!")
```

**Output:**
```text
Apple was found in the list!
```

**Explanation:**

Since `"apple"` exists in the list, the condition evaluates to `True`, and Python executes the `print()` statement.

### Another Example

```python
fruits = ["apple", "banana", "cherry"]

print("orange" in fruits)
```

**Output:**
```text
False
```

The value `"orange"` does not exist in the list.

## 8. Important Notes

- List indexes start at `0`.
- Negative indexing starts from the end of the list.
- `list[start:end]` returns a new list containing the selected elements.
- The starting index is included, but the ending index is excluded.
- Leaving the start empty begins slicing from the first element.
- Leaving the end empty selects elements until the end.
- Use `in` to check whether an element exists in a list.

## 9. Quick Reference

| Syntax | Meaning |
|---|---|
| `fruits[0]` | First element |
| `fruits[-1]` | Last element |
| `fruits[1:4]` | Elements from index 1 to 3 |
| `fruits[:3]` | First three elements |
| `fruits[2:]` | Elements from index 2 to the end |
| `fruits[-3:-1]` | Elements from the third-to-last up to, but excluding, the last |
| `"apple" in fruits` | Checks whether `"apple"` exists |

## 10. Quick Exercise

What will this code print?

```python
mylist = ["apple", "banana", "cherry"]

print(mylist[-1])
```

**Answer:**
```text
cherry
```

**Explanation:** The index `-1` always refers to the last element of the list.
