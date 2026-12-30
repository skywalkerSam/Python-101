# [introduction to Python](https://www.freecodecamp.org/learn/python-v9/)

w/ freeCodeCamp.org

&nbsp;

Python is a _general-purpose_ programming language known for its **simplicity** and **flexibility**.

Python is generally used for **automating repetitive tasks** like extracting data from spreadsheets, sending emails, and managing files.

- **Data scientists** use Python to _clean data_, _calculate statistics_, find _patterns_, and create _charts_.

- in **web development**, it's used to handle _server-side_ tasks like user accounts, form submissions, and saving information.

- in **DevOps** and **system administration**, it's used to _automate_ deployments, _manage_ infrastructure, _monitor_ servers, and process _logs_.

- **Cybersecurity** professionals use it to _detect_ vulnerabilities, _analyze_ threats, and _automate_ security scans.

- Python runs well on _micro-computers_, making it useful for **IoT** projects.

- Python is also widely used to build and train **machine learning** models.

&nbsp;

## The `print()` function

The `print()` function is used to display text on to a terminal.

- A _function_ is a reusable piece of code that performs a task.
  - When you use a _function_, it's known as a _function call_.

&nbsp;

## Variables

Variables are like labeled **boxes for storing and referencing data** of different types.

```py
name = 'John Doe'
age = 25
```

&nbsp;

### Variable Naming Rules

- Variable names can only **start with a letter _or_ an underscore** (`_`).
  - NOT with a **number**.

- Variable names can contain letters (`a-z, A-Z`), digits (`0-9`), and underscores (`_`).
- Variable names are **_case-sensitive_**.
  - `age`, `Age`, and `AGE` are all considered _unique_.

- Variable names cannot be one of Python's **reserved keywords** such as `if`, `class`, or `def`.

&nbsp;

### Variable Naming Conventions

- Variable names should be in **lowercase**, with words **separated by an underscore** (`_`).
  - This is called _snake case_.

    ```py
    my_variable_name = 'freeCodeCamp'
    ```

- Use **descriptive names** for variables.
  - For example, if you want to save a _user's age_ as a variable, `user_age` is better than `age` or an abbreviation like `ua`.

    ```py
    user_age = 30
    ```

    - Good variable names **describe the value they hold**.

- Avoid using _single-letter_ variable names.
  - _Single-letter_ names are common in Python, but they should be avoided because they communicate NO purpose or meaning.

    ```py
    x = 56 # What do you mean by x?
    ```

    - Avoid names that make your code _harder to understand_.

    &nbsp;

&nbsp;

## Comments

Comments are used to leave **notes** and **explanations** in your code.

Comments in Python start with the hash or pound symbol (`#`).

```python
# This is a comment
```

- Python interpreter ignores commented lines when running the code.

&nbsp;

_Multi-line_ comments can be created by using consecutive _single-line_ comments:

```py
# This is a
# multi-line
# comment
```

&nbsp;

## Data Types

Programming languages use _data types_ so they know how to store and work with different kinds of information.

A data type describes **the kind of value a variable holds**.

- For example, a _number_ or a piece of text (_string_).

&nbsp;

Python is a **dynamically typed language**.

This means you do not specify a variable's data type when you create it.

```py
name = 'John Doe' # Python knows this is a string
age = 25 # Python knows this is an integer
```

- **Python determines the data type** based on the assigned value.

&nbsp;

This also means that a variable can be easily _re-assigned_ to another value of a different type.

```py
age = 25
age = 'Twenty-five'
```

- After the second assignment, `age` contains a _string_ instead of an _integer_.

&nbsp;

### Common Data Types

**integer**

- A whole number _without_ decimals, for example, `10` or `-5`.

**Float**

- A number with a decimal point, like `4.41` or `-0.4`.

**String**

- A sequence of characters enclosed in single(`''`) or double quotation(`""`) marks, like `'Hello!'` or `"Hello!"`.

**Boolean**

- A _true_ or _false_ type, written as `True` or `False`.

&nbsp;

### `type()`

it is used to know/print the variable's type.

```py
my_integer_var = 10
print(type(my_integer_var))  # <class 'int'>

my_float_var = 4.50
print(type(my_float_var))  # <class 'float'>

my_string_var = 'hello'
print(type(my_string_var))  # <class 'str'>

my_boolean_var = True
print(type(my_boolean_var))  # <class 'bool'>
```

&nbsp;

### `isinstance()`

it lets you **check if a variable matches a specific data type**.

- it takes a _value_ and the _type_ you want to check it against, then **returns** a **boolean**.

  ```py
  account_balance = '12'
  isinstance(account_balance, int) # False
  ```

- it also allows you to **check for multiple types** at once.

  ```py
  account_balance = 12
  isinstance(account_balance, (int, float)) # True
  ```

  - if account_balance were `12.0`, `isinstance()` would still return `True` because you are checking for _integer_ or _float_.

&nbsp;

## Working w/ Strings

&nbsp;

### String Concatenation

Strings can be joined together with the plus (`+`) operator. This is known as _concatenation_.

- Concatenating the two strings together displays them _without_ a space.

&nbsp;

### String Repetition

String repetition lets you **repeat a string a specified number of times** using the asterisk (`*`) operator.

```python
'-' * 34
```

- This will repeat the string (`-`), 34 times.

&nbsp;

## Escape Sequence Characters

```text
'('.')__/'
```

if you try to assign the above string to a variable, Python would treat the second apostrophe(`'`) as the end of the string and the rest of the text would cause an _error_.

To include a quote inside a string, one needs to add a backslash (`\`) in front of it. This is called _escaping_.

The backslash (`\`) and quote (`'`) together form an **escape sequence**.

Here's the resulted string you need to enter in order to get the desired string above:

```text
'(\'.\')__/'
```

- The backslashes won't be displayed on to the terminal. Only the apostrophes will.

&nbsp;

`NOTE:` Or you can just use double quotes(`"`).

&nbsp;

### Special Characters

`\n`: New line

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;
