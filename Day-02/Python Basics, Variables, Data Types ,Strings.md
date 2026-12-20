# Day 02 – Python Basics, Variables, Data Types & Strings


## 🎯 Day's Objective

Understand Python fundamentals, work with variables and data types, explore string operations, and practise programming concepts through a Report Card Printer Workshop.

## 📚 Topics Covered

### 1. Introduction to Python & Its Applications

Python is a general-purpose, beginner-friendly programming language known for its simplicity and readability.

Explored its applications in:

- **Data Science & Machine Learning:** Data analysis, visualization and model development.
- **Web Development:** Backend development and handling user data.
- **Cybersecurity:** Vulnerability analysis and security automation.
- **IoT:** Programming embedded devices and microcomputers.
- **DevOps:** Deployment automation and server monitoring.
- **Automation:** Automating repetitive tasks such as file management and spreadsheet operations.

### 2. Variables, Naming Rules & Comments

A variable stores a value that can be accessed and reused using its name.

**Example:**

```python
name = 'John Doe'
age = 25
```

**Variable Naming Rules:**

- Must start with a letter or underscore.
- Cannot start with a number.
- Can contain letters, numbers and underscores.
- Variable names are case-sensitive.
- Python reserved keywords cannot be used as variable names.

**Naming Conventions:**

- Follow snake_case.
- Use descriptive variable names.
- Avoid unnecessary single-letter variable names.

**Comments:**

Comments are written using the `#` symbol and are ignored during execution.

```python
# This is a single-line comment
name = 'Praveen'
```

### 3. The print() Function

The `print()` function displays information in the terminal.

```python
print('Hello world!')

print('My favorite colors are', 'blue', 'green', 'red')
```

**Output:**

```text
Hello world!
My favorite colors are blue green red
```

When multiple arguments are passed using commas, Python automatically inserts spaces between them.

### 4. Core Data Types & Dynamic Typing

Python is dynamically typed, meaning we don't need to explicitly declare a variable's data type.

| Data Type | Python Class | Example         |
| --------- | ------------ | --------------- |
| Integer   | `int`        | `10`, `-5`      |
| Float     | `float`      | `4.50`, `-0.4`  |
| String    | `str`        | `'Hello'`       |
| Boolean   | `bool`       | `True`, `False` |

**Example:**

```python
name = 'Praveen'
age = 20
score = 80.5
is_student = True
```

### 5. Inspecting Data Types – type() & isinstance()

**type()**

Returns the exact class of a value.

```python
developer = 'Devin'
print(type(developer))
```

Output:

```text
<class 'str'>
```

**isinstance()**

Checks whether a value belongs to a particular data type.

```python
account_balance = '12'

print(isinstance(account_balance, int))
# False

account_balance = 12

print(isinstance(account_balance, (int, float)))
# True
```

### 6. Workshop – Build a Report Card Printer

Practised variables, data types, indentation, `type()`, `isinstance()` and formatted terminal output through a 10-step guided workshop.

**Example:**

```python
name = 'Alice'
print(name, type(name))

is_student = True
print(is_student, type(is_student))

age = 20
print(age, type(age))

score = 80.5
print(isinstance(score, float))
print(score, type(score))
```

**Output:**

```text
Alice <class 'str'>
True <class 'bool'>
20 <class 'int'>
True
80.5 <class 'float'>
```

### 7. Python Strings – Creation, Indexing & Immutability

Explored different ways of creating and accessing strings.

**String Creation:**

```python
name = 'Praveen'
greeting = "Hello"
message = """This is
a multiline string."""
```

**Quotes Inside Strings:**

```python
print("It's a sunny day")
print('It\'s a sunny day')
```

**Escape Sequences:**

| Sequence | Meaning           |
| -------- | ----------------- |
| `\n`     | New line          |
| `\t`     | Tab               |
| `\\`     | Literal backslash |

**String Membership & Length:**

```python
my_str = 'Hello world'

print('Hello' in my_str)
print(len(my_str))
```

**String Indexing:**

Python uses zero-based indexing.

```python
my_str = 'Hello world'

print(my_str[0])   # H
print(my_str[1])   # e
print(my_str[-1])  # d
```

**String Immutability:**

Strings cannot be modified in place. We can create a new string and reassign it to the variable.

### 8. String Concatenation, Repetition & f-Strings

**Concatenation (+):**

Combines two or more strings.

```python
my_str_1 = 'Hello'
my_str_2 = 'World'

print(my_str_1 + ' ' + my_str_2)
```

Output: `Hello World`

**Repetition (\*):**

```python
print('ha' * 3)
```

Output: `hahaha`

**String Conversion:**

```python
name = 'John Doe'
age = 26

print(name + str(age))
```

**Augmented Assignment:**

```python
name_and_age = name
name_and_age += str(age)
```

**f-Strings (String Interpolation):**

```python
num1, num2 = 5, 10

print(f'My name is {name} and I am {age} years old')

print(f'The sum of {num1} and {num2} is {num1 + num2}')
```

f-Strings allow variables and expressions to be included directly inside strings.

### 9. String Slicing

String slicing extracts a portion of a string without modifying the original string.

**Syntax:**

```python
string[start:stop:step]
```

The stop index is non-inclusive.

```python
my_str = 'Hello world'

print(my_str[1:4])    # ell
print(my_str[:7])     # Hello w
print(my_str[8:])     # rld
print(my_str[:])      # Hello world
print(my_str[0:11:2]) # Hlowrd
print(my_str[::-1])   # dlrow olleH
```

### 10. Common Python String Methods

Explored commonly used built-in string methods.

| Category             | Methods                                                | Purpose                                 |
| -------------------- | ------------------------------------------------------ | --------------------------------------- |
| Case Conversion      | `upper()`, `lower()`, `capitalize()`, `title()`        | Changes letter casing                   |
| Cleaning & Replacing | `strip()`, `replace()`                                 | Removes whitespace and replaces text    |
| Splitting & Joining  | `split()`, `join()`                                    | Splits and combines strings             |
| Searching & Counting | `find()`, `count()`                                    | Finds substrings and counts occurrences |
| Boolean Checks       | `startswith()`, `endswith()`, `isupper()`, `islower()` | Checks string properties                |

## 💡 Key Learnings

By the end of Day 2, I learned:

- Python's real-world applications.
- How variables work and how to name them properly.
- How to use comments and the `print()` function.
- Python's four fundamental data types.
- The concept of dynamic typing.
- How to inspect data types using `type()` and `isinstance()`.
- How to create and manipulate strings.
- String indexing and slicing.
- String immutability.
- Concatenation, repetition and f-strings.
- Commonly used Python string methods.
- Practical application of these concepts through the Report Card Printer Workshop.

## 📈 Day 2 Progress

- [x] Introduction to Python
- [x] Variables and naming conventions
- [x] Comments and print()
- [x] Core data types
- [x] Dynamic typing
- [x] type() and isinstance()
- [x] Report Card Printer Workshop
- [x] String creation and indexing
- [x] String immutability
- [x] String concatenation and repetition
- [x] f-Strings
- [x] String slicing
- [x] Common string methods

**Status:** Completed ✅

---

## 🚀 What's Next?

**Day 03:** Continue learning Python fundamentals through freeCodeCamp.

> One day at a time. One concept at a time. Building consistency through 30 Days of Python.

**Learning Resource:** [freeCodeCamp – Python Curriculum](https://www.freecodecamp.org/)

**Repository:** [30-Days-of-Python](https://github.com/praveenrp23/30-Days-of-Python.git)