# Python Bitwise Operators

## 1. What Are Bitwise Operators?

Bitwise operators are used to perform operations on the binary representation of integers.

Computers represent numbers using binary digits, also called **bits**. Each bit can have only one of two values: `0` or `1`.

Bitwise operators compare or modify these individual bits to produce a new result.

## 2. Types of Bitwise Operators

Python provides six main bitwise operators:

| Operator | Name | Description | Example |
|:---:|---|---|---|
| `&` | AND | Sets a bit to `1` only when both corresponding bits are `1`. | `x & y` |
| `\|` | OR | Sets a bit to `1` when at least one corresponding bit is `1`. | `x \| y` |
| `^` | XOR | Sets a bit to `1` when the corresponding bits are different. | `x ^ y` |
| `~` | NOT | Inverts all bits. | `~x` |
| `<<` | Left Shift | Moves bits to the left and fills the empty positions with zeros. | `x << 2` |
| `>>` | Right Shift | Moves bits to the right while preserving the sign for signed integers. | `x >> 2` |

## 3. The AND (`&`) Operator

The AND operator compares two binary numbers bit by bit.

A resulting bit is `1` only if both input bits are `1`. Otherwise, the result is `0`.

### Example

```python
print(6 & 3)
```

**Binary representation:**

```text
6 = 0110
3 = 0011
---------
    0010
```

**Output:**

```text
2
```

The binary result `0010` represents the decimal number `2`.

## 4. The OR (`|`) Operator

The OR operator checks each pair of bits.

If at least one of the bits is `1`, the resulting bit becomes `1`. Only two zeros produce zero.

### Example

```python
print(6 | 3)
```

**Binary representation:**

```text
6 = 0110
3 = 0011
---------
    0111
```

**Output:**

```text
7
```

The binary number `0111` is equal to `7` in decimal.

## 5. The XOR (`^`) Operator

XOR stands for **Exclusive OR**.

It produces `1` when the two compared bits are different. If both bits are identical, the result is `0`.

### Example

```python
print(6 ^ 3)
```

**Binary representation:**

```text
6 = 0110
3 = 0011
---------
    0101
```

**Output:**

```text
5
```

The binary result `0101` represents the decimal number `5`.

## 6. The NOT (`~`) Operator

The NOT operator reverses the bits of an integer.

Every `0` becomes `1`, and every `1` becomes `0`.

### Example

```python
x = 6

print(~x)
```

**Output:**

```text
-7
```

**Important:** Python integers use a signed representation with effectively unlimited precision. Therefore, the result of the NOT operation follows this rule:

```python
~x == -(x + 1)
```

For example, `~6` produces `-7`.

## 7. The Left Shift (`<<`) Operator

The left shift operator moves the bits of a number to the left by a specified number of positions.

The empty positions on the right are filled with zeros.

### Example

```python
x = 5

print(x << 2)
```

**Binary representation:**

```text
5 = 0101

After shifting left by 2 positions:

    010100
```

**Output:**

```text
20
```

For non-negative integers, shifting left by two positions is equivalent to multiplying by \(2^2\).

## 8. The Right Shift (`>>`) Operator

The right shift operator moves the bits to the right.

For signed integers, Python preserves the sign by filling the empty positions with copies of the sign bit.

### Example

```python
x = 20

print(x >> 2)
```

**Binary representation:**

```text
20 = 10100

After shifting right by 2 positions:

     00101
```

**Output:**

```text
5
```

For non-negative integers, shifting right by two positions is equivalent to integer division by \(2^2\).

## 9. Quick Reference

| Operator | Example | Result |
|:---:|:---:|:---:|
| `&` | `6 & 3` | `2` |
| `\|` | `6 \| 3` | `7` |
| `^` | `6 ^ 3` | `5` |
| `~` | `~6` | `-7` |
| `<<` | `5 << 2` | `20` |
| `>>` | `20 >> 2` | `5` |

## 10. Quick Exercise

What is the result of the following binary operation?

```text
0110 & 0011
```

**Answer:**

```text
0010
```

The AND operator returns `1` only where both corresponding bits are `1`.
