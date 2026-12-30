# Python Membership Operators

## 1. What Are Membership Operators?

Membership operators are used to check whether a specific value exists inside a sequence or collection, such as a list, tuple, or string.

They return either `True` or `False`, depending on whether the value is found.

Python has two membership operators:

| Operator | Description | Example |
|:---:|---|---|
| `in` | Returns `True` if the specified value exists in an object. | `x in y` |
| `not in` | Returns `True` if the specified value does not exist in an object. | `x not in y` |

## 2. The `in` Operator

The `in` operator checks whether a particular value can be found inside a collection.

### Example

```python
fruits = ["apple", "banana", "cherry"]

print("banana" in fruits)
```

**Output:**

```text
True
```

**Explanation:**

The value `"banana"` exists in the `fruits` list, so Python returns `True`.

## 3. The `not in` Operator

The `not in` operator does the opposite. It checks whether a value is missing from a collection.

### Example

```python
fruits = ["apple", "banana", "cherry"]

print("pineapple" not in fruits)
```

**Output:**

```text
True
```

**Explanation:**

There is no `"pineapple"` in the list, so the condition returns `True`.

## 4. Using Membership Operators with Strings

Membership operators can also be used to search for characters or smaller strings inside a larger string.

### Example

```python
text = "Hello World"

print("H" in text)
print("hello" in text)
print("z" not in text)
```

**Output:**

```text
True
False
True
```

**Explanation:**

- `"H" in text` → `True`, because the character `H` exists.
- `"hello" in text` → `False`, because Python string comparisons are case-sensitive. The original text contains `"Hello"`, not `"hello"`.
- `"z" not in text` → `True`, because the character `z` cannot be found.

## 5. Important Notes

- `in` checks whether a value exists inside an object.
- `not in` checks whether a value is absent.
- Both operators return a Boolean result (`True` or `False`).
- Membership operators work with strings, lists, tuples, sets, and dictionaries.
- String membership checks are case-sensitive.
- When used with dictionaries, membership operators check the keys, not the values.

### Example with a Dictionary

```python
person = {
    "name": "John",
    "age": 25
}

print("name" in person)
print("John" in person)
```

**Output:**

```text
True
False
```

The first result is `True` because `"name"` is a dictionary key. The second is `False` because `"John"` is a value, not a key.

## 6. Quick Exercise

What does the `in` operator do?

**Answer:** Checks whether a specific value exists inside a sequence or collection.
