# Python String Slicing ✂️

## What Is Slicing?

Slicing allows you to **extract a specific part of a string** instead of using the entire text.

You can select a range of characters by specifying their start and end positions.

### Basic Syntax

```python
string[start:end]
```

- `start`: The index where the slice begins (included).
- `end`: The index where the slice stops (not included).

**Important:** Python starts counting indexes from `0`, not `1`.

---

## 1. Basic Slicing

Let's look at an example:

```python
b = "Hello, World!"

print(b[2:5])
```

**Output:**

```text
llo
```

Why?

Each character has an index:

| Character | H | e | l | l | o | , | (space) | W | o | r | l | d | ! |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |

`b[2:5]` selects characters at indexes `2`, `3`, and `4`.

The character at index `5` is excluded.

---

## 2. Slice From the Start

You can leave the start index empty.

Python will automatically begin from the first character (index `0`).

### Example

```python
b = "Hello, World!"

print(b[:5])
```

**Output:**

```text
Hello
```

This is equivalent to:

```python
print(b[0:5])
```

Both expressions return characters from the beginning up to, but not including, index `5`.

---

## 3. Slice To the End

You can also leave the end index empty.

Python will continue selecting characters until the end of the string.

### Example

```python
b = "Hello, World!"

print(b[2:])
```

**Output:**

```text
llo, World!
```

This is equivalent to:

```python
print(b[2:13])
```

However, you don't need to know the exact length of the string. Python handles that automatically.

---

## 4. Negative Indexing

Python also allows you to access characters using negative indexes.

Negative indexing starts counting from the end of the string.

- `-1`: Last character
- `-2`: Second-to-last character
- `-3`: Third-to-last character
- And so on...

### Example

```python
b = "Hello, World!"

print(b[-5:-2])
```

**Output:**

```text
orl
```

Let's understand the indexes:

| Character | W | o | r | l | d | ! |
|---|---|---|---|---|---|---|
| Negative index | -6 | -5 | -4 | -3 | -2 | -1 |

`b[-5:-2]` starts at `o` and stops before `d`.

Therefore, the result is `"orl"`.

---

## 5. Slicing Summary

| Syntax | Meaning |
|---|---|
| `text[2:5]` | Characters from index 2 to 4 |
| `text[:5]` | From the beginning to index 4 |
| `text[2:]` | From index 2 to the end |
| `text[-5:-2]` | Slice using negative indexes |
| `text[:]` | The entire string |

**Remember:** The ending index is always excluded.

---

## 6. Practice Exercise 🧠

What will be the output of this code?

```python
x = "Welcome"

print(x[3:5])
```

### Answer

```text
co
```

**Explanation:**

Here are the indexes:

| Character | W | e | l | c | o | m | e |
|---|---|---|---|---|---|---|---|
| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 |

`x[3:5]` selects:
- Index `3` → `c`
- Index `4` → `o`

Index `5` is excluded.

So the result is `"co"`.

---

## 7. Extra Practice 🚀

Try to predict the output before running the code.

```python
text = "Programming"

print(text[0:4])
print(text[4:])
print(text[-3:])
print(text[:6])
```

### Solutions

```text
Prog
ramming
ing
Progra
```

---

## Key Takeaways

- Slicing extracts a section of a string.
- The basic syntax is `string[start:end]`.
- The start index is included, but the end index is excluded.
- Leaving the start index empty begins slicing from the beginning.
- Leaving the end index empty continues slicing to the end.
- Negative indexes count backward from the end of a string.
- Slicing does not modify the original string; it returns a new string.
