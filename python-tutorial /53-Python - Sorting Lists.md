# Python - Sorting Lists 🔢

Python provides built-in methods to arrange list elements in a specific order. You can sort strings alphabetically, numbers numerically, or customize the sorting process using your own functions.

---

## 1. Sorting a List (`sort()`)

The `sort()` method arranges the elements of a list in ascending order by default.

For strings, this means alphabetical order.

```python
fruits = ["orange", "mango", "kiwi", "pineapple", "banana"]

fruits.sort()

print(fruits)
```

**Output:**
```text
['banana', 'kiwi', 'mango', 'orange', 'pineapple']
```

The same method can be used with numbers. In this case, the smallest number comes first.

```python
numbers = [100, 50, 65, 82, 23]

numbers.sort()

print(numbers)
```

**Output:**
```text
[23, 50, 65, 82, 100]
```

💡 **Remember:** `sort()` changes the original list. It does not create a separate sorted list.

---

## 2. Sorting in Descending Order

If you want to arrange elements from largest to smallest, or reverse alphabetical order, use `reverse=True`.

```python
numbers = [100, 50, 65, 82, 23]

numbers.sort(reverse=True)

print(numbers)
```

**Output:**
```text
[100, 82, 65, 50, 23]
```

You can also apply this to strings:

```python
fruits = ["orange", "mango", "kiwi", "pineapple", "banana"]

fruits.sort(reverse=True)

print(fruits)
```

**Output:**
```text
['pineapple', 'orange', 'mango', 'kiwi', 'banana']
```

**Difference:**

| Option | Sorting Order |
| :--- | :--- |
| `sort()` | Ascending |
| `sort(reverse=True)` | Descending |

---

## 3. Custom Sorting with `key`

Sometimes the default sorting method is not enough. You may want to arrange elements according to a particular rule.

Python allows you to do this with the `key` parameter.

The `key` parameter accepts a function that determines how each element should be evaluated during sorting.

### Example: Sorting by Distance from 50

```python
def calculate_distance(n):
    return abs(n - 50)

numbers = [100, 50, 65, 82, 23]

numbers.sort(key=calculate_distance)

print(numbers)
```

**Output:**
```text
[50, 65, 23, 82, 100]
```

**How does it work?**

The `abs()` function returns the absolute value of a number. Here, it calculates how far each number is from 50.

| Number | Distance from 50 |
| :---: | :---: |
| 100 | 50 |
| 50 | 0 |
| 65 | 15 |
| 82 | 32 |
| 23 | 27 |

Python sorts the numbers according to these distances, starting with the smallest distance.

---

## 4. Case-Insensitive Sorting

By default, Python considers uppercase and lowercase letters when sorting strings.

This can produce results that may not match the alphabetical order you expect.

```python
fruits = ["banana", "Orange", "Kiwi", "cherry"]

fruits.sort()

print(fruits)
```

**Output:**
```text
['Kiwi', 'Orange', 'banana', 'cherry']
```

Notice that uppercase letters are placed before lowercase letters.

### Using `str.lower`

To ignore letter case during sorting, pass `str.lower` to the `key` parameter.

```python
fruits = ["banana", "Orange", "Kiwi", "cherry"]

fruits.sort(key=str.lower)

print(fruits)
```

**Output:**
```text
['banana', 'cherry', 'Kiwi', 'Orange']
```

The `str.lower` function allows Python to compare the lowercase versions of the strings while sorting.

The original capitalization of the elements remains unchanged.

---

## 5. Reversing a List (`reverse()`)

The `reverse()` method changes the current order of elements by placing them in the opposite direction.

Unlike `sort()`, it does not arrange elements alphabetically or numerically.

```python
fruits = ["banana", "Orange", "Kiwi", "cherry"]

fruits.reverse()

print(fruits)
```

**Output:**
```text
['cherry', 'Kiwi', 'Orange', 'banana']
```

For example, if a list is:

```python
numbers = [10, 30, 20, 50]
```

After using `reverse()`:

```python
numbers.reverse()

print(numbers)
```

**Output:**
```text
[50, 20, 30, 10]
```

The existing order is simply flipped.

---

## 6. `sort()` vs `reverse()`

These two methods have different purposes.

| Method | Description |
| :--- | :--- |
| `sort()` | Arranges elements in ascending order. |
| `sort(reverse=True)` | Arranges elements in descending order. |
| `sort(key=function)` | Sorts elements according to a custom rule. |
| `sort(key=str.lower)` | Sorts strings without considering letter case. |
| `reverse()` | Reverses the current order of elements. |

**Important:** Both `sort()` and `reverse()` modify the original list.

---

## 📝 Quick Exercise

Which of the following is the correct way to sort a Python list?

**A)**
```python
mylist.orderby(0)
```

**B)**
```python
mylist.order()
```

**C)**
```python
mylist.sort()
```

**Correct Answer:** C

**Explanation:** `sort()` is the built-in list method used to arrange elements in ascending order by default.
