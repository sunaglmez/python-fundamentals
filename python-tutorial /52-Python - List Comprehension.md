# Python - List Comprehension 🍃

List Comprehension is a concise way to create a new list from an existing iterable. Instead of writing multiple lines with a `for` loop and `append()`, you can often perform the same task in a single line.

## 1. What Is List Comprehension?

Imagine you have a list of fruits and want to create another list containing only fruits whose names include the letter `"a"`.

You can achieve this with a regular `for` loop:

```python
fruits = ["apple", "banana", "cherry", "kiwi", "mango"]

newlist = []

for fruit in fruits:
    if "a" in fruit:
        newlist.append(fruit)

print(newlist)
```

**Output:**
```text
['apple', 'banana', 'mango']
```

The same result can be achieved using List Comprehension:

```python
fruits = ["apple", "banana", "cherry", "kiwi", "mango"]

newlist = [fruit for fruit in fruits if "a" in fruit]

print(newlist)
```

**Output:**
```text
['apple', 'banana', 'mango']
```

As you can see, List Comprehension allows you to write the operation more compactly.

---

## 2. List Comprehension Syntax

The general structure looks like this:

```python
newlist = [expression for item in iterable if condition]
```

Each part has a different purpose:

| Part | Description |
| :--- | :--- |
| `expression` | Determines what will be added to the new list. |
| `item` | Represents the current element. |
| `iterable` | The collection being processed. |
| `condition` | Determines which elements should be included. |

**Important:** The `if` condition is optional. You can create a new list without filtering its elements.

Also, List Comprehension creates a new list. It does not automatically modify the original list.

---

## 3. Using Conditions

Conditions allow you to select specific elements from an existing collection.

For example, you can create a list that contains everything except `"apple"`:

```python
fruits = ["apple", "banana", "cherry", "kiwi"]

newlist = [fruit for fruit in fruits if fruit != "apple"]

print(newlist)
```

**Output:**
```text
['banana', 'cherry', 'kiwi']
```

Here, `fruit != "apple"` checks whether the current element is different from `"apple"`.

Only elements that satisfy the condition (`True`) are included.

### Using List Comprehension Without a Condition

You don't always need an `if` statement.

```python
fruits = ["apple", "banana", "cherry"]

newlist = [fruit for fruit in fruits]

print(newlist)
```

**Output:**
```text
['apple', 'banana', 'cherry']
```

In this example, every element is copied into a new list without filtering.

---

## 4. Working with Different Iterables

List Comprehension is not limited to lists. You can also use other iterable objects, such as tuples, sets, and ranges.

For example, `range()` can generate numbers for a new list:

```python
numbers = [number for number in range(10)]

print(numbers)
```

**Output:**
```text
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

You can combine `range()` with a condition to select specific numbers.

```python
numbers = [number for number in range(10) if number < 5]

print(numbers)
```

**Output:**
```text
[0, 1, 2, 3, 4]
```

Only numbers smaller than `5` are added to the new list.

---

## 5. Modifying Elements with Expressions

The expression part of List Comprehension can also transform elements before adding them to the new list.

### Converting Strings to Uppercase

You can use the `upper()` method to convert every fruit name into uppercase letters.

```python
fruits = ["apple", "banana", "cherry"]

newlist = [fruit.upper() for fruit in fruits]

print(newlist)
```

**Output:**
```text
['APPLE', 'BANANA', 'CHERRY']
```

### Replacing Every Element with the Same Value

You can also generate a new list containing a specific value for every iteration.

```python
fruits = ["apple", "banana", "cherry"]

newlist = ["hello" for fruit in fruits]

print(newlist)
```

**Output:**
```text
['hello', 'hello', 'hello']
```

The expression `"hello"` is added to the new list each time the loop runs.

---

## 6. Using `if` and `else` Together

You can use conditional expressions to change elements instead of filtering them out.

For example, let's replace `"banana"` with `"orange"` while keeping all other fruits unchanged.

```python
fruits = ["apple", "banana", "cherry"]

newlist = [
    fruit if fruit != "banana" else "orange"
    for fruit in fruits
]

print(newlist)
```

**Output:**
```text
['apple', 'orange', 'cherry']
```

Let's break down the expression:

```python
fruit if fruit != "banana" else "orange"
```

- If the element is not `"banana"`, keep its original value.
- If the element is `"banana"`, replace it with `"orange"`.

**Remember the difference:**

- `if` at the end of the comprehension filters elements.
- `if ... else` inside the expression determines what value should be added.

---

## 7. Quick Summary

| Feature | Example | Purpose |
| :--- | :--- | :--- |
| Basic comprehension | `[x for x in fruits]` | Copies elements into a new list. |
| Filtering | `[x for x in fruits if x != "apple"]` | Selects elements based on a condition. |
| Using range | `[x for x in range(5)]` | Generates a list of numbers. |
| Transforming values | `[x.upper() for x in fruits]` | Changes elements before adding them. |
| Conditional expression | `[x if x != "banana" else "orange" for x in fruits]` | Replaces selected values. |

---

## 📝 Quick Exercise

Consider this code:

```python
fruits = ["apple", "banana", "cherry"]

newlist = [x for x in fruits if x == "banana"]
```

What will be stored in `newlist`?

**A)**
```python
["apple", "cherry"]
```

**B)**
```python
["banana"]
```

**C)**
```python
True
```

**Correct Answer:** B

**Explanation:** The condition `x == "banana"` only accepts the element whose value is `"banana"`. Therefore, the new list contains only that element.
