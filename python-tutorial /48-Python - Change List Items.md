# Python - Change List Items

## 1. Changing a Single List Item

Python allows you to modify an existing list element by referring to its index.

Simply assign a new value to the position you want to update.

### Example

```python
fruits = ["apple", "banana", "cherry"]

fruits[1] = "blackcurrant"

print(fruits)
```

**Output:**
```text
['apple', 'blackcurrant', 'cherry']
```

**Explanation:**

The element at index `1` was originally `"banana"`. It has now been replaced with `"blackcurrant"`.

## 2. Changing Multiple Items with Slicing

You can update several elements at once by using list slicing.

Instead of changing each element individually, assign a new list of values to a specific range.

### Example

```python
fruits = ["apple", "banana", "cherry", "orange", "kiwi", "mango"]

fruits[1:3] = ["blackcurrant", "watermelon"]

print(fruits)
```

**Output:**
```text
['apple', 'blackcurrant', 'watermelon', 'orange', 'kiwi', 'mango']
```

**Explanation:**

- Index `1` refers to `"banana"`.
- Index `2` refers to `"cherry"`.
- Both elements are replaced with the new values.

Remember that the ending index (`3`) is not included.

## 3. Replacing Items with More Values

You do not have to replace the same number of elements.

If you insert more values than the number of elements being replaced, the list becomes longer.

### Example

```python
fruits = ["apple", "banana", "cherry"]

fruits[1:2] = ["blackcurrant", "watermelon"]

print(fruits)
```

**Output:**
```text
['apple', 'blackcurrant', 'watermelon', 'cherry']
```

**Explanation:**

Only one element (`"banana"`) was selected, but two new elements were assigned.

As a result, the list gained one additional element.

## 4. Replacing Items with Fewer Values

You can also replace multiple elements with a smaller number of values.

In this case, the list becomes shorter.

### Example

```python
fruits = ["apple", "banana", "cherry"]

fruits[1:3] = ["watermelon"]

print(fruits)
```

**Output:**
```text
['apple', 'watermelon']
```

**Explanation:**

Two elements (`"banana"` and `"cherry"`) were replaced with just one element.

Therefore, the total number of items decreased.

## 5. Inserting New Items with `insert()`

If you want to add an element at a particular position without replacing anything, use the `insert()` method.

### Syntax

```python
list.insert(index, item)
```

- `index`: The position where the new element should be placed.
- `item`: The value you want to add.

### Example

```python
fruits = ["apple", "banana", "cherry"]

fruits.insert(2, "watermelon")

print(fruits)
```

**Output:**
```text
['apple', 'banana', 'watermelon', 'cherry']
```

**Explanation:**

The new element `"watermelon"` is inserted at index `2`.

The existing elements are shifted to make room for it. No original elements are removed.

## 6. Important Notes

- Use an index to update a single list element.
- Use slicing to replace multiple elements at once.
- Replacing elements with more values increases the list length.
- Replacing elements with fewer values decreases the list length.
- Use `insert()` when you want to add an element at a specific position without replacing existing elements.
- Python list indexes start at `0`.

## 7. Quick Comparison

| Method | Purpose |
|---|---|
| `fruits[1] = "orange"` | Changes one existing element |
| `fruits[1:3] = ["orange", "kiwi"]` | Replaces multiple elements |
| `fruits.insert(1, "orange")` | Adds a new element at a specific position |

## 8. Quick Exercise

What will this code print?

```python
mylist = ["apple", "banana", "cherry"]

mylist[0] = "kiwi"

print(mylist[1])
```

**Answer:**
```text
banana
```

**Explanation:**

The assignment changes the element at index `0` from `"apple"` to `"kiwi"`.

However, the `print()` statement accesses index `1`, which still contains `"banana"`.
