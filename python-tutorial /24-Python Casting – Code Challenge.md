# Python Casting – Code Challenge 💻

## Challenge: Type Casting

In this challenge, you will practice converting a variable from one data type to another using Python's casting functions.

### Instructions

Complete the following steps:

1. Create a variable `x` and assign the integer value `1`.
2. Convert `x` into a float and store the result in `a`.
3. Convert `x` into a string and store the result in `b`.
4. Print both `a` and `b`.

---

## Solution

```python
x = 1

a = float(x)
b = str(x)

print(a)
print(b)
```

### Output

```text
1.0
1
```

---

## Explanation

**1. Create an integer variable**

```python
x = 1
```

The variable `x` stores the integer value `1`.

**2. Convert the integer into a float**

```python
a = float(x)
```

The `float()` function converts `1` into `1.0`.

**3. Convert the integer into a string**

```python
b = str(x)
```

The `str()` function converts the number `1` into the text value `"1"`.

**4. Print the results**

```python
print(a)
print(b)
```

Python displays both values. Although they look similar, they have different data types.

---

## Key Takeaways

- `float(x)` converts `x` into a floating-point number.
- `str(x)` converts `x` into a string.
- The original variable `x` remains an integer.
- Casting allows you to use the same value in different data types.

### Extra Practice 🚀

Try checking the data types of `a` and `b`:

```python
print(type(a))
print(type(b))
```

**Expected output:**

```text
<class 'float'>
<class 'str'>
```
