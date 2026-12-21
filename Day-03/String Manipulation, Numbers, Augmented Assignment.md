# Day 03 – String Manipulation, Numbers & Augmented Assignment

## 🎯 Day's Objective

Strengthen Python programming fundamentals by practising string manipulation, exploring integer and floating-point arithmetic, and understanding augmented assignment operators.

## 📚 Topics Covered

### 1. String Manipulation & Built-in Methods

Practised string manipulation through the **Build an Employee Profile Validator** workshop using `main.py`.

**Membership Check (`in`):**

Checks whether a character or substring exists inside a string and returns `True` or `False`.

```python
has_at = '@' in email
has_com = '.com' in email

print(f'Has @ symbol: {has_at}')
print(f'Has .com: {has_com}')
```

**F-Strings & Nested Quotes:**

Used double quotes around an f-string to display single quotes around a variable's value.

```python
messy_name = '     sARaH dAVis    '

print(f"Original name: '{messy_name}'")
```

**Common String Methods:**

| Method | What It Does | Example |
|---|---|---|
| `strip()` | Removes leading and trailing whitespace | `' Sarah '.strip()` |
| `title()` | Capitalizes the first letter of every word | `'sARaH dAVis'.title()` |
| `lower()` | Converts characters to lowercase | `'SARAH@CO.COM'.lower()` |
| `upper()` | Converts characters to uppercase | `'Sarah Davis'.upper()` |
| `capitalize()` | Capitalizes the first character | `'sOFTWARE ENGINEER'.capitalize()` |
| `find()` | Returns the starting index of a substring | `'sarah@co.com'.find('@')` |
| `replace()` | Replaces matching text | `'123-456'.replace('-', '')` |
| `split()` | Splits a string into a list | `'A, B'.split(', ')` |
| `join()` | Joins strings using a separator | `' | '.join(['A', 'B'])` |
| `startswith()` | Checks the starting characters | `'EMP-2024'.startswith('EMP')` |
| `endswith()` | Checks the ending characters | `'sarah@co.com'.endswith('.com')` |
| `isupper()` | Checks uppercase characters | `'EMP-001'.isupper()` |
| `islower()` | Checks lowercase characters | `'sarah'.islower()` |
| `count()` | Counts substring occurrences | `'banana'.count('a')` |

**Method Chaining & Slicing:**

Practised combining multiple string methods in a single expression.

```python
# Clean whitespace and capitalize
clean_name = messy_name.strip().title()
clean_email = messy_email.strip().lower()

# Extract username using find() and slicing
at_pos = clean_email.find('@')
email_user = clean_email[:at_pos]

# Replace dot with space and title-case
display_name = email_user.replace('.', ' ').title()
```

**Splitting, Joining & Validation Checks:**

```python
full_address = '123 Main Street, Springfield, IL'

address_parts = full_address.split(', ')
rejoined = ' | '.join(address_parts)

employee_code = 'EMP-2024-SD'

starts_with_emp = employee_code.startswith('EMP')
ends_with_com = clean_email.endswith('.com')
badge_is_upper = name_badge.isupper()
email_is_lower = clean_email.islower()

dot_count = clean_email.count('.')
dash_count = employee_code.count('-')
```

### 2. Working with Integers & Floats

Explored arithmetic operations involving integer and floating-point numbers.

**Mixing Integers and Floats:**

When an integer and a float are combined in an arithmetic operation, Python automatically returns a float.

```python
result = 56 + 5.4

print(result)
print(type(result))
```

Output:

```text
61.4
<class 'float'>
```

**Complex Arithmetic Operators:**

| Operator | Name | Purpose | Example | Result |
|---|---|---|---|---|
| `%` | Modulo | Returns the remainder | `56 % 12` | `8` |
| `//` | Floor Division | Divides and rounds down | `56 // 12` | `4` |
| `**` | Exponentiation | Raises a number to a power | `2 ** 3` | `8` |

Also explored arithmetic involving floating-point values.

```python
print(12.0 % 5.4)
print(12.0 // 5.4)
```

### 3. Augmented Assignment Operators

Augmented assignment operators provide a shorthand way to update a variable using its existing value.

**General Syntax:**

```python
variable <operator>= value
```

This is equivalent to:

```python
variable = variable <operator> value
```

**Operators Covered:**

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `+=` | Add and assign | `my_var = 10; my_var += 5` | `15` |
| `-=` | Subtract and assign | `count = 14; count -= 3` | `11` |
| `*=` | Multiply and assign | `product = 65; product *= 7` | `455` |
| `/=` | Divide and assign | `price = 100; price /= 4` | `25.0` |
| `//=` | Floor divide and assign | `total_pages = 23; total_pages //= 5` | `4` |
| `%=` | Modulo and assign | `bits = 35; bits %= 2` | `1` |
| `**=` | Exponentiate and assign | `power = 2; power **= 3` | `8` |

## 💡 Key Learnings

By the end of Day 3, I learned:

- How to check string membership using the `in` operator.
- How to use nested quotes inside f-strings.
- How to apply commonly used built-in string methods.
- How to combine string methods through method chaining.
- How to extract information using string slicing and `find()`.
- How to split and join strings.
- How to perform string-based validation checks.
- How Python handles operations involving integers and floats.
- The usage of modulo, floor division and exponentiation.
- How augmented assignment operators simplify variable updates.

## 📈 Day 3 Progress

- [x] String manipulation and membership checks
- [x] F-strings and nested quotes
- [x] Common built-in string methods
- [x] Method chaining and string slicing
- [x] Splitting and joining strings
- [x] String validation checks
- [x] Working with integers and floats
- [x] Modulo operator (%)
- [x] Floor division operator (//)
- [x] Exponentiation operator (**)
- [x] Augmented assignment operators
- [x] Employee Profile Validator Workshop

**Status:** Completed ✅

---

## 🚀 What's Next?

**Day 04:** Continue learning Python fundamentals through freeCodeCamp.

> One day at a time. One concept at a time. Building consistency through 30 Days of Python.

**Learning Resource:** [freeCodeCamp – Python Curriculum](https://www.freecodecamp.org/)

**Repository:** [30-Days-of-Python](https://github.com/praveenrp23/30-Days-of-Python)