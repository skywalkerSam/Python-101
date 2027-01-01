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

  - if account*balance were `12.0`, `isinstance()` would still return `True` because you are checking for \_integer* or _float_.

&nbsp;

## Strings

A **string** is a sequence of characters surrounded by either single(`''`) or double quotation(`""`) marks.

```py
my_str_1 = 'Hello'
my_str_2 = "World"
```

&nbsp;

### Multiline Strings

Triple double quotes(`""" """`) or triple single quotes(`''' '''`) make up a multiline string.

```py
my_str_3 = """Multiline
string"""
my_str_4 = '''Another
multiline
string'''
```

&nbsp;

### Quotation Marks inside Strings

if your string contains either single or double quotation marks, then you have two options:

- Use the **opposite kind of quotes**.
  - i.e., if your string contains single quotes(`'`), use double quote(`""`)s to wrap the string, and _**vice-versa**_:

  ```py
  msg = "It's a sunny day"
  quote = 'She said, "Hello World!"'
  ```

- **Escape** the single or double quotation mark in the string with a backslash (`\`).
  - With this method, you can use either single or double quotation marks to wrap the string itself:

  ```py
  msg = 'It\'s a sunny day'
  quote = "She said, \"Hello!\""
  ```

&nbsp;

### The `in` Operator

Sometimes, you may need to **check if a string contains one _or_ more characters**.

For that, Python provides the `in` operator, which **returns** a **boolean** that specifies whether the character or characters exist in the string or not.

```py
my_str = 'Hello world'

print('Hello' in my_str)  # True
print('hey' in my_str)    # False
print('hi' in my_str)    # False
print('e' in my_str)  # True
print('f' in my_str)  # False
```

&nbsp;

### The `len()` Function

To get the **length of a string**, you can use the _built-in_ `len()` function.

```py
my_str = 'Hello world'
print(len(my_str))  # 11
```

&nbsp;

### indexing Strings

Each character in a string has a _position_ called an **index**.

Accessing individual characters by their _index_ is called **indexing**.

The index is **_zero-based_**, meaning that the index of the **first** character of a string is `0`, the index of the **second** character is `1`, and so on...

To **access a character by its index**, you use square brackets (`[]`) with the _index_ of the character you want to access inside.

```PY
my_str = "Hello world"

print(my_str[0])  # H
print(my_str[6])  # w
```

- **Negative indexing** is also allowed, so you can get the **last** character of any string with `-1`, the _**second-to-last**_ character with `-2`, and so on...

  ```py
  my_str = 'Hello world'
  print(my_str[-1])  # d
  print(my_str[-2]) # l
  ```

&nbsp;

### String immutability

in Python, values can be _mutable_ or _immutable_.

- A **mutable** value **can be changed** after it is created, while an **immutable** value **cannot**.

&nbsp;

You can point a variable at a _new value_, which is called **reassignment**.

- But you **cannot change an immutable value** itself by _adding_, _removing_, or _replacing_ any of its elements.

&nbsp;

**Strings are immutable** in Python, but you can still _reassign a variable_ to a different string:

```py
greeting = 'hi'
greeting = 'hello'
print(greeting) # hello
```

But **direct modification** of a _string_ is **NOT allowed**:

```py
greeting = 'hi'
greeting[0] = 'H' # TypeError: 'str' object does not support item assignment
```

&nbsp;

`NOTE:` **integers**, **floats**, and **booleans** are also **immutable**.

&nbsp;

## Escape Sequences

```text
'('.')__/'
```

if you try to assign the above string to a variable, Python would treat the second apostrophe(`'`) as the end of the string and the rest of the text would cause an _error_.

To include a quote inside a string, one needs to add a backslash (`\`) in front of it. This is called _escaping_.

&nbsp;

The backslash (`\`) and quote (`'`) together form an **escape sequence**.

The backslash can also be combined with other characters to **represent characters that are hard to type directly in a string**.

&nbsp;

Here's the resulted string you need to enter in order to get the desired string above:

```text
'(\'.\')__/'
```

- The backslashes won't be displayed on to the terminal. Only the apostrophes will.

- Or you can just use double quotes(`""`).

&nbsp;

### Escape Sequence Characters

```py
print('Hello\nworld')
# Hello
# world

print('Name:\tAlice')  # Name:   Alice
print('C:\\Users\\Alice')  # C:\Users\Alice
```

- `\n`: A new line

- `\t`: A Tab

- `\\`: A single backslash

&nbsp;

## String Concatenation

in Python, you can **combine multiple strings together** with the plus (`+`) operator. This process is called _string concatenation_.

```py
my_str_1 = 'Hello'
my_str_2 = "World"

str_plus_str = my_str_1 + ' ' + my_str_2
print(str_plus_str) # Hello World
```

- An `' '` because concatenating the two strings together displays them _without_ a space.

&nbsp;

### Concatenating Strings with Numbers is NOT Allowed!

Concatenation only works with strings.

if you try to concatenate a _string_ with a _number_, you'll get a `TypeError`:

```py
name = 'John Doe'
age = 26

name_and_age = name + age # TypeError: can only concatenate str (not "int") to str
```

- This happens because unlike JavaScript, Python does NOT automatically convert other data types like _integers_ into _strings_ when you concatenate them.
  - Python requires all elements to be strings before concatenation.

&nbsp;

### The `str()` Function (String Typecasting)

To fix that, you can **convert** the number **into a string** with the _built-in_ `str()` function.

```py
name = 'John Doe'
age = 26

name_and_age = name + str(age)
print(name_and_age) # John Doe26
```

- it **_returns_ the string representation of the given value** _without_ modifying the original value:

&nbsp;

### Repeating Strings

String repetition lets you **repeat a string a specified number of times** using the asterisk (`*`) operator.

```python
sound = 'ha'
repeated_sound = sound * 3
print(repeated_sound) # hahaha
```

&nbsp;

## Augmented Assignment Operator (`*=`, `+=`, `-=`, etc.)

it performs both the **operation and assignment in one step**.

```py
name = 'John Doe'
age = 26

name_and_age = name  # Start with the name
name_and_age += str(age)  # Append the age as string

print(name_and_age)  # John Doe26
```

```py
sound = 'ha'
sound *= 3
print(sound) # hahaha
```

- `sound *= 3` is equivalent to `sound = sound * 3`.

- Both `+=` and `*=` **create a new string** and **assign it to the variable**.
  - They do NOT modify the "original string".

&nbsp;

## String interpolation

The process of **inserting variables and expressions into a string** is called _string interpolation_.

Python has a category of string called _f-strings_ (short for formatted string literals), which allows you to handle interpolation with a compact and readable syntax.

&nbsp;

### Formatted String Literals OR F-String (`f'{}'`)

F-strings start with `f` (either lowercase or uppercase) **before the quotes**, and allow you to embed variables or expressions inside _replacement fields_ indicated by curly braces (`{}`).

```py
name = 'John Doe'
age = 26
name_and_age = f'My name is {name} and I am {age} years old'
print(name_and_age) # My name is John Doe and I am 26 years old

num1 = 5
num2 = 10
print(f'The sum of {num1} and {num2} is {num1 + num2}') # The sum of 5 and 10 is 15
```

- Note how you don't need to convert _non-string_ types with the `str()` function.

- The value of the `age`, `num1`, and `num2` variables is _converted into a string_ under the hood during the interpolation process.

&nbsp;

## String Slicing 

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;
