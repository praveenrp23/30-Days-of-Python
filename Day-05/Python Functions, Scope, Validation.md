# Day 05 – Python Functions, Scope, Validation & Mini-Projects

## 🎯 Day's Objective

Understand how Python functions work, learn how variable scope is resolved, and apply these concepts through a Caesar Cipher workshop and the RPG Character lab. Day 5 also included a review of Python fundamentals and a 20-question knowledge check.

## 📚 Topics Covered

### 1. Understanding Functions

Functions are reusable blocks of code defined with the `def` keyword. Defining a function does not execute it; the function must be called by its name followed by parentheses.

```python
def calculate_sum(a, b):
    return a + b

result = calculate_sum(3, 1)
print(result)
```

- **Parameters** are placeholders in a function definition, such as `a` and `b`.
- **Arguments** are the actual values supplied when calling a function, such as `3` and `1`.
- `return` sends a value back to the caller and exits the function immediately.
- A function without a `return` statement implicitly returns `None`.
- Python uses indentation to define the function body; four spaces are the standard convention.
- Built-in functions reviewed included `print()`, `input()`, `int()`, `float()`, `str()`, `len()`, `type()`, and `isinstance()`.

### 2. Variable Scope and the LEGB Rule

Scope determines where a variable can be accessed. Python looks up names in this order:

| Scope | Meaning |
|---|---|
| **L – Local** | Names defined inside the current function. |
| **E – Enclosing** | Names in an outer function when functions are nested. |
| **G – Global** | Names defined at the top level of a module. |
| **B – Built-in** | Predefined Python names such as `print`, `len`, and `int`. |

Other scope concepts covered:

- `global` allows a function to modify a module-level variable.
- `nonlocal` allows a nested function to modify a name in its enclosing function.
- **Name shadowing** occurs when a local name has the same name as a global name. Assigning to the local name does not change the global variable.

### 3. Workshop – Build a Caesar Cipher

The workshop developed a Caesar Cipher in 26 steps, progressing from a simple alphabet shift to reusable encryption and decryption functions.

**Concepts practiced:**

1. Creating the alphabet string and setting a shift value.
2. Using slicing and concatenation to create a shifted alphabet.
3. Building a character mapping with `str.maketrans()`.
4. Applying the mapping with `.translate()`.
5. Moving the logic into a function and accepting `text` and `shift` as parameters.
6. Using `return` instead of `print()` so the result can be stored and reused.
7. Supporting uppercase letters.
8. Validating the shift using `isinstance()` and rejecting booleans, zero, negative values, and values greater than 25.
9. Using a default parameter, `encrypt=True`, to support both encryption and decryption.
10. Creating `encrypt()` and `decrypt()` wrapper functions and testing a ROT13 message.

#### Complete Caesar Cipher Code

```python
def caesar(text, shift, encrypt=True):
    if not isinstance(shift, int) or isinstance(shift, bool):
        return 'Shift must be an integer value.'
    if shift < 1 or shift > 25:
        return 'Shift must be an integer between 1 and 25.'

    alphabet = 'abcdefghijklmnopqrstuvwxyz'
    if not encrypt:
        shift = -shift

    shifted_alphabet = alphabet[shift:] + alphabet[:shift]
    translation_table = str.maketrans(
        alphabet + alphabet.upper(),
        shifted_alphabet + shifted_alphabet.upper()
    )
    return text.translate(translation_table)


def encrypt(text, shift):
    return caesar(text, shift)


def decrypt(text, shift):
    return caesar(text, shift, False)


encrypted_text = 'Pbhentr vf sbhaq va hayvxryl cynprf.'
decrypted_text = decrypt(encrypted_text, 13)
print(decrypted_text)
```

**ROT13 result:** `Courage is found in unlikely places.`

The translation table maps lowercase and uppercase letters. Characters that are not in the table, such as spaces and punctuation, remain unchanged.

### 4. Python Basics Review

The review covered the following concepts from the earlier days:

| Area | Concepts Reviewed |
|---|---|
| Variables and data types | Assignment, naming rules, comments, dynamic typing, `int`, `float`, `str`, `bool`, `type()`, and `isinstance()` |
| Strings | Immutability, indexing, slicing, concatenation, repetition, f-strings, common string methods, `str.maketrans()`, and `.translate()` |
| Numbers and operators | Arithmetic operators, floor division, modulo, exponentiation, augmented assignment, built-in math functions, and number formatting with `.2f` |
| Conditionals and logic | Comparisons, `if`/`elif`/`else`, truthiness, `and`/`or`/`not`, short-circuit evaluation, operator precedence, and `is`/`is not` |
| Functions and scope | Parameters, arguments, default parameters, return values, local and global scope, and name shadowing |

A Python basics quiz containing **20 questions with explanations** was also completed. It tested these fundamentals, including built-in functions, strings, number operations, function syntax, and type checking.

### 5. Lab – Build an RPG Character

The `create_character()` function validates a character's name and statistics before generating a character sheet.

#### Validation Rules

**Name validation (checked in order):**

| Check | Returned message |
|---|---|
| Name is not a string | `The character name should be a string` |
| Name is empty | `The character should have a name` |
| Name contains more than 10 characters | `The character name is too long` |
| Name contains a space | `The character name should not contain spaces` |

**Stats validation (strength, intelligence, charisma):**

| Check | Returned message |
|---|---|
| A stat is not an integer or is a boolean | `All stats should be integers` |
| A stat is less than 1 | `All stats should be no less than 1` |
| A stat is greater than 4 | `All stats should be no more than 4` |
| The three stats do not add up to 7 | `The character should start with 7 points` |

The type checks are performed before the range checks so that invalid types are handled before numeric comparisons.

#### Complete Solution

```python
full_dot = '●'
empty_dot = '○'


def create_character(name, strength, intelligence, charisma):
    # Name validation
    if not isinstance(name, str):
        return 'The character name should be a string'
    if name == '':
        return 'The character should have a name'
    if len(name) > 10:
        return 'The character name is too long'
    if ' ' in name:
        return 'The character name should not contain spaces'

    # Stats validation
    stats = [strength, intelligence, charisma]
    for stat in stats:
        if not isinstance(stat, int) or isinstance(stat, bool):
            return 'All stats should be integers'
    for stat in stats:
        if stat < 1:
            return 'All stats should be no less than 1'
    for stat in stats:
        if stat > 4:
            return 'All stats should be no more than 4'
    if sum(stats) != 7:
        return 'The character should start with 7 points'

    # Build the character sheet
    str_line = f'STR {full_dot * strength}{empty_dot * (10 - strength)}'
    int_line = f'INT {full_dot * intelligence}{empty_dot * (10 - intelligence)}'
    cha_line = f'CHA {full_dot * charisma}{empty_dot * (10 - charisma)}'

    return f'{name}\n{str_line}\n{int_line}\n{cha_line}'
```

**Sample output:**

```text
ren
STR ●●●●○○○○○○
INT ●●○○○○○○○○
CHA ●○○○○○○○○○
```

## 💡 Key Learnings

- Defining a function and calling it are two separate steps.
- Parameters receive values through arguments; `return` makes a function's result available to the caller.
- Python resolves variable names using the LEGB scope order.
- `str.maketrans()` and `.translate()` can be combined to map and replace characters.
- `bool` is a subclass of `int`, so `isinstance(value, int)` alone also accepts `True` and `False`.
- Validation order matters: check types before performing operations that expect a particular type.
- Functions can combine validation and reusable logic to solve practical problems.

## ✅ Day 05 Progress

- [x] Studied functions and variable scope.
- [x] Completed the Caesar Cipher workshop (Steps 1–26).
- [x] Reviewed Python fundamentals.
- [x] Completed the 20-question Python basics quiz.
- [x] Completed the RPG Character lab.

**Status:** Completed ✅

---

## 🚀 What's Next?

**Day 06:** Continue learning Python fundamentals through freeCodeCamp.

> One day at a time. One concept at a time. Building consistency through 30 Days of Python.

**Learning Resource:** [freeCodeCamp – Python Curriculum](https://www.freecodecamp.org/)

**Repository:** [30-Days-of-Python](https://github.com/praveenrp23/30-Days-of-Python)
