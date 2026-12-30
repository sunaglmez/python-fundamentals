# Python Operator Precedence

## 1. What Is Operator Precedence?

Operator precedence determines which operations Python performs first when an expression contains multiple operators.

Some operators have a higher priority than others. Python follows these priority rules to calculate expressions correctly.

## 2. Parentheses Have the Highest Priority

Expressions inside parentheses `()` are evaluated before other operations.

### Example

```python
print((6 + 3) - (6 + 3))
```

**Output:**

```text
0
```

**Explanation:**

Python calculates both expressions inside the parentheses first:

- `6 + 3` → `9`
- `9 - 9` → `0`

## 3. Multiplication Before Addition

Multiplication `*` has a higher precedence than addition `+`.

This means Python performs multiplication first, even if addition appears earlier in the expression.

### Example

```python
print(100 + 5 * 3)
```

**Output:**

```text
115
```

**Explanation:**

1. `5 * 3` → `15`
2. `100 + 15` → `115`

If you want addition to happen first, you can use parentheses:

```python
print((100 + 5) * 3)
```

**Output:**

```text
315
```

## 4. Operator Precedence Order

The following table shows Python's operator precedence, from the highest priority to the lowest.

| Operators | Description |
|:---:|---|
| `()` | Parentheses |
| `**` | Exponentiation |
| `+x`, `-x`, `~x` | Unary plus, unary minus, and bitwise NOT |
| `*`, `/`, `//`, `%` | Multiplication, division, floor division, and modulus |
| `+`, `-` | Addition and subtraction |
| `<<`, `>>` | Bitwise shift operations |
| `&` | Bitwise AND |
| `^` | Bitwise XOR |
| `\|` | Bitwise OR |
| `==`, `!=`, `>`, `>=`, `<`, `<=` | Comparison operators |
| `is`, `is not` | Identity operators |
| `in`, `not in` | Membership operators |
| `not` | Logical NOT |
| `and` | Logical AND |
| `or` | Logical OR |

**Note:** Operators near the top of the table are generally evaluated before operators near the bottom.

## 5. Left-to-Right Evaluation

When operators have the same precedence level, Python generally evaluates them from left to right.

For example, addition `+` and subtraction `-` have equal precedence.

### Example

```python
print(5 + 4 - 7 + 3)
```

**Output:**

```text
5
```

**Explanation:**

Python performs the calculations in order:

1. `5 + 4` → `9`
2. `9 - 7` → `2`
3. `2 + 3` → `5`

**Important:** Not every operator follows left-to-right associativity. For example, exponentiation (`**`) is evaluated from right to left.

```python
print(2 ** 3 ** 2)
```

**Output:**

```text
512
```

This is calculated as:

```python
2 ** (3 ** 2)
2 ** 9
512
```

## 6. Important Notes

- Operator precedence determines the order of calculations.
- Parentheses can be used to control which operation happens first.
- Multiplication and division have higher precedence than addition and subtraction.
- Operators with the same precedence generally follow their associativity rules.
- Using parentheses can make complicated expressions easier to understand.

## 7. Quick Exercise

What will this expression return?

```python
print(2 + 3 * 4)
```

**Answer:** `14`

**Explanation:**

Multiplication happens before addition:

```text
3 * 4 = 12
2 + 12 = 14
```
