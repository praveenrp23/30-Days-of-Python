# Day 04 – Python Conditionals, Booleans & Logical Operators

## 🎯 Day's Objective

Understand how Python makes decisions using comparison operators, Boolean values, conditional statements and logical operators. Apply these concepts through practical mini-projects involving movie ticket booking and travel weather planning.

## 📚 Topics Covered

### 1. Comparison Operators

Comparison operators are used to compare two values. They return a Boolean result (`True` or `False`).

| Operator | Name | Purpose | Example |
|---|---|---|---|
| `=` | Assignment | Assigns a value to a variable | `age = 21` |
| `==` | Equal to | Checks whether two values are equal | `age == 21` |
| `!=` | Not equal to | Checks whether two values are different | `age != 18` |
| `>` | Greater than | Checks whether one value is greater | `age > 17` |
| `>=` | Greater than or equal to | Checks whether a value is greater than or equal | `age >= 21` |
| `<=` | Less than or equal to | Checks whether a value is less than or equal | `distance_mi <= 6` |

**Example:**

```python
age = 21

print(age > 17)
print(age == 21)
print(age != 18)
```

Output:

```text
True
True
True
```

### 2. Booleans & Truthy / Falsy Values

Boolean is a Python data type that represents one of two values:

- `True`
- `False`

Boolean values always begin with capital letters and are not written inside quotes.

**Truthy Values:**

Values that Python evaluates as `True`.

Examples:
- Non-zero numbers.
- Non-empty strings.
- `True`.

**Falsy Values:**

Values that Python evaluates as `False`.

Examples:
- `0`
- `None`
- Empty strings (`''`)
- `False`

**Example:**

```python
is_member = True

if is_member:
    print('User is a member')
```

Python automatically evaluates the truthiness of the variable, so writing `if is_member == True` is unnecessary.

### 3. Conditional Statements (if, elif, else)

Conditional statements allow a program to execute different blocks of code depending on whether conditions are satisfied.

**if Statement:**

Executes a block of code when the condition is `True`.

```python
age = 21

if age >= 18:
    print('Eligible')
```

**elif Statement:**

Checks another condition when the previous `if` or `elif` condition is `False`.

```python
age = 16

if age >= 18:
    print('Adult')
elif age >= 13:
    print('Teenager')
```

**else Statement:**

Executes when all previous conditions are `False`.

```python
age = 12

if age >= 18:
    print('Adult')
elif age >= 13:
    print('Teenager')
else:
    print('Child')
```

**Nested if Statements:**

An `if` statement placed inside another `if` statement is called a nested if statement.

The inner condition is evaluated only when the outer condition is satisfied.

```python
age = 21
is_member = True

if age >= 18:
    if is_member:
        print('Eligible for membership benefits')
```

**Important:** Python uses indentation (4 spaces by convention) to define code blocks.

### 4. Logical Operators

Logical operators combine or reverse conditions to control program execution.

| Operator | Meaning | Purpose |
|---|---|---|
| `and` | Logical AND | Returns `True` only when both conditions are true |
| `or` | Logical OR | Returns `True` when at least one condition is true |
| `not` | Logical NOT | Reverses the Boolean value |

**AND Operator:**

```python
age = 21
is_member = True

if age >= 21 and is_member:
    print('Discount available')
```

Both conditions must be true.

**OR Operator:**

```python
show_time = 'Evening'
is_weekend = False

if show_time == 'Evening' or is_weekend:
    print('Extra charges will be applied')
```

At least one condition must be true.

**NOT Operator:**

```python
is_raining = False

if not is_raining:
    print('Good weather for travelling')
```

The `not` operator reverses the Boolean value.

### 5. Operator Precedence

When multiple logical operators are used in the same expression, Python follows operator precedence.

**Important precedence rule:**

`not` has higher precedence than `and`, and `and` has higher precedence than `or`.

Parentheses `()` can be used to group conditions and make expressions easier to understand.

```python
age = 21
show_time = 'Evening'
is_member = False

if age >= 21 or age >= 18 and (show_time != 'Evening' or is_member):
    print('Ticket booking condition satisfied')
```

In this expression, Python evaluates the grouped conditions first, followed by `and`, and then `or`.

### 6. String Formatting – f-Strings

Practised formatting numerical values inside f-strings using the `.2f` format specifier.

It displays a floating-point number with exactly two digits after the decimal point.

**Example:**

```python
final_price = 20.5

print(f'Final price of ticket: {final_price:.2f}')
```

Output:

```text
Final price of ticket: 20.50
```

### 7. Mini-Project 1 – Movie Ticket Booking Calculator

Built a Movie Ticket Booking Calculator using comparison operators, Boolean values, conditional statements, nested conditions and logical operators.

**Concepts Applied:**

- Age-based ticket eligibility.
- Evening show eligibility.
- Membership discounts.
- Weekend and evening extra charges.
- Seat-type-based service charges.
- Final ticket price calculation.
- Conditional booking restrictions.

**Project Code:**

```python
base_price = 15
age = 21
seat_type = 'Gold'
show_time = 'Evening'

if age > 17:
    print('User is eligible to book a ticket')

if age >= 21:
    print('User is eligible for Evening shows')
else:
    print('User is not eligible for Evening shows')

is_member = False
is_weekend = False

discount = 0

if is_member and age >= 21:
    discount = 3
    print('User qualifies for membership discount')
else:
    print('User does not qualify for membership discount')

print(f'Discount: {discount:.2f}')

extra_charges = 0

if show_time == 'Evening' or is_weekend:
    extra_charges = 2
    print('Extra charges will be applied')
else:
    print('No extra charges will be applied')

print(f'Extra charges: {extra_charges:.2f}')

if age >= 21 or age >= 18 and (show_time != 'Evening' or is_member):
    print('Ticket booking condition satisfied')

    service_charges = 0

    if seat_type == 'Premium':
        service_charges = 5
    elif seat_type == 'Gold':
        service_charges = 3
    else:
        service_charges = 1

    print(f'Service charges: {service_charges:.2f}')

    final_price = base_price + extra_charges + service_charges - discount

    print(f'Final price of ticket: {final_price:.2f}')
else:
    print('Ticket booking failed due to restrictions')
```

### 8. Mini-Project 2 – Travel Weather Planner

Built a Travel Weather Planner using nested conditional statements and logical operators.

The project determines whether travelling is possible based on:

- Travel distance.
- Rain conditions.
- Availability of a bicycle.
- Availability of a car.
- Availability of a ride-sharing application.

**Project Code:**

```python
distance_mi = 5
is_raining = False
has_bike = True
has_car = False
has_ride_share_app = False

if not distance_mi:
    print(False)

elif distance_mi <= 1:
    if not is_raining:
        print(True)
    else:
        print(False)

elif distance_mi <= 6:
    if has_bike and not is_raining:
        print(True)
    else:
        print(False)

else:
    if has_car or has_ride_share_app:
        print(True)
    else:
        print(False)
```

**Project Logic:**

| Condition | Travel Decision |
|---|---|
| Distance is zero | Travel not possible |
| Distance is up to 1 mile | Travel if it is not raining |
| Distance is up to 6 miles | Travel if a bicycle is available and it is not raining |
| Distance is above 6 miles | Travel if a car or ride-sharing option is available |

## 💡 Key Learnings

By the end of Day 4, I learned:

- How comparison operators work in Python.
- The difference between assignment (`=`) and equality (`==`).
- How Boolean values represent `True` and `False`.
- The difference between truthy and falsy values.
- How to use `if`, `elif` and `else` statements.
- How nested conditional statements work.
- How logical operators `and`, `or` and `not` work.
- How Python evaluates logical expressions using operator precedence.
- How to format floating-point numbers using `.2f` in f-strings.
- How to apply conditional logic in practical programming problems.
- How to build a Movie Ticket Booking Calculator.
- How to build a Travel Weather Planner.

## 📈 Day 4 Progress

- [x] Comparison operators
- [x] Boolean values
- [x] Truthy and falsy values
- [x] Conditional statements (`if`, `elif`, `else`)
- [x] Nested if statements
- [x] Logical operators (`and`, `or`, `not`)
- [x] Operator precedence
- [x] String formatting using f-strings
- [x] Movie Ticket Booking Calculator
- [x] Travel Weather Planner

**Status:** Completed ✅

---

## 🚀 What's Next?

**Day 05:** Continue learning Python fundamentals through freeCodeCamp.

> One day at a time. One concept at a time. Building consistency through 30 Days of Python.

**Learning Resource:** [freeCodeCamp – Python Curriculum](https://www.freecodecamp.org/)

**Repository:** [30-Days-of-Python](https://github.com/praveenrp23/30-Days-of-Python)