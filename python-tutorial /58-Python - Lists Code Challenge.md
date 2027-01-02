# Python - Lists Code Challenge 🎯

## Challenge: Working with Lists

In this challenge, we will practise the basic operations that can be performed on Python lists.

The goal is to create a list, access its elements, update values, add new items, and remove existing ones.

---

## 1. Challenge Instructions

Complete the following tasks in Python:

1. Create a list named `colors` containing `"red"`, `"green"`, and `"blue"`.
2. Display the first element of the list.
3. Replace the second element with `"yellow"`.
4. Add `"purple"` to the end using `append()`.
5. Delete `"red"` using `remove()`.
6. Print the final list.

---

## 2. Solution

```python
# Create a list
colors = ["red", "green", "blue"]

# Display the first element
print(colors[0])

# Update the second element
colors[1] = "yellow"

# Add a new color
colors.append("purple")

# Remove red from the list
colors.remove("red")

# Display the updated list
print(colors)
```

**Output:**
```text
red
['yellow', 'blue', 'purple']
```

---

## 3. Understanding the Code

| Operation | Code | Explanation |
| :--- | :--- | :--- |
| Create | `colors = ["red", "green", "blue"]` | Creates a list containing three colors. |
| Access | `colors[0]` | Gets the first element. |
| Update | `colors[1] = "yellow"` | Changes the second element. |
| Add | `colors.append("purple")` | Adds a new element at the end. |
| Remove | `colors.remove("red")` | Deletes the element with the value `"red"`. |
| Print | `print(colors)` | Displays the final list. |

---

## 4. Key Points to Remember

- Python list indexes start at `0`.
- Use square brackets (`[]`) to access or update elements.
- `append()` adds an element to the end of a list.
- `remove()` deletes an element by its value.
- Changes made to a list are reflected when you print it again.

---

## 🧠 Practice Challenge

Try solving this similar exercise without looking at the solution.

1. Create a list called `animals` with `"cat"`, `"dog"`, and `"bird"`.
2. Print the last element.
3. Change `"dog"` to `"rabbit"`.
4. Add `"horse"` to the list.
5. Remove `"cat"`.
6. Print the final list.

**Expected Output:**
```text
bird
['rabbit', 'bird', 'horse']
```

