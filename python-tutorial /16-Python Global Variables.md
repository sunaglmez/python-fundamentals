# Python Global Variables

## 1. What Are Global Variables?

A **global variable** is a variable created outside any function. It can be accessed from different parts of a program, including inside functions.

Global variables are useful when the same information needs to be available in multiple places.

### Example

```python
message = "Python is powerful"

def show_message():
    print(message)

show_message()
```

**Output:**

```text
Python is powerful
```

In this example:

- `message` is defined outside the function.
- The function `show_message()` can access this variable.
- Python uses the existing global value when executing the function.

---

## 2. Local Variables vs. Global Variables

A variable created inside a function is called a **local variable**.

Local variables can only be accessed within the function where they are defined.

If a local variable has the same name as a global variable, the local variable does not replace the global one.

### Example

```python
x = "great"

def my_function():
    x = "amazing"
    print("Python is " + x)

my_function()

print("Python is " + x)
```

**Output:**

```text
Python is amazing
Python is great
```

### Explanation

There are two separate variables named `x` in this example:

- The global `x` contains `"great"`.
- The local `x` contains `"amazing"`.

Inside the function, Python uses the local variable because it has been defined within that function.

Outside the function, the original global variable remains unchanged.

---

## 3. The `global` Keyword

Normally, assigning a value to a variable inside a function creates a local variable.

However, Python provides the `global` keyword to indicate that a variable should belong to the global scope.

This allows you to create a global variable from inside a function.

### Example

```python
def create_variable():
    global language
    language = "Python"

create_variable()

print(language)
```

**Output:**

```text
Python
```

### Explanation

- `global language` tells Python that `language` refers to a global variable.
- The assignment creates the variable in the global scope.
- After the function runs, the variable can also be accessed outside the function.

---

## 4. Modifying Global Variables Inside Functions

The `global` keyword is also necessary when you want to change the value of an existing global variable through an assignment inside a function.

### Example

```python
status = "offline"

def update_status():
    global status
    status = "online"

update_status()

print(status)
```

**Output:**

```text
online
```

### Explanation

1. Initially, `status` contains `"offline"`.
2. The function uses `global status` to refer to the global variable.
3. Its value is updated to `"online"`.
4. When the variable is printed, the updated value is displayed.

Without the `global` keyword, assigning a new value to `status` inside the function would create a local variable instead.

---

## 5. Local Scope vs. Global Scope

Understanding the difference between these two scopes is important when working with functions.

| Feature | Global Variable | Local Variable |
|---|---|---|
| Defined | Outside functions | Inside functions |
| Accessibility | Available throughout the module, subject to scope rules | Limited to its function |
| Lifetime | Generally exists while the module is running | Exists during the function's execution |
| Can be modified inside a function? | Yes, using `global` for reassignment | Yes, directly inside its scope |

---

## 6. Key Takeaways

- Global variables are defined outside functions.
- They can be accessed from inside and outside functions.
- Local variables are created inside functions and have a limited scope.
- A local variable can have the same name as a global variable without replacing it.
- The `global` keyword allows a function to create or reassign a global variable.
- Without `global`, assigning a value to a variable inside a function normally creates a local variable.

**Remember:** The `global` keyword tells Python that you want to work with a variable in the global scope rather than creating a new local variable.

---

## 7. Practice Question

Consider the following code:

```python
x = "awesome"

def my_function():
    x = "fantastic"

my_function()

print("Python is " + x)
```

**What will Python display?**

<details>
<summary>Show Answer</summary>

```text
Python is awesome
```

**Explanation:** The variable `x` inside the function is local. It does not change the global variable, so the original value `"awesome"` is printed.

</details>
