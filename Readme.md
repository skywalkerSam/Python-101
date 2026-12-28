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

in Python, variable names are all **lowercase** words separated by underscores (`_`).

- This is known as **snake case**.

&nbsp;

Variable names in Python can only contain **letters**, **numbers**, and **underscores** (`_`), and CANNOT start with a _number_. 

- Using "special characters" or starting with a number will cause an _error_.

&nbsp;

Good variable names **describe the value they hold**.

- Avoid names that make your code harder to understand.

&nbsp;

### Dynamic Variables

in Python, One can assign one variable to the value of another variable.

&nbsp;

## Comments

Comments are used to leave notes and explanations in your code.

Comments in Python start with the hash symbol (`#`).

They look like this:

```python
# This is a comment
```

- Python interpreter ignores commented lines when running the code.

&nbsp;

## String Concatenation

Strings can be joined together with the plus (`+`) operator. This is known as _concatenation_.

- Concatenating the two strings together displays them _without_ a space.

&nbsp;

## String Repetition

String repetition lets you **repeat a string a specified number of times** using the asterisk (`*`) operator.

```python
'-' * 34
```

- This will repeat the string (`-`), 34 times.

&nbsp;

##  Escape Sequence Characters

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
