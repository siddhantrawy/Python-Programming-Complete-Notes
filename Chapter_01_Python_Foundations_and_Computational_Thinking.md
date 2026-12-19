# Chapter 01 — Python Foundations and Computational Thinking

------------------------------------------------------------------------

## Chapter learning objectives

By the end of this chapter, you will be able to:

1.  Explain what programming is and how software turns requirements into
    executable instructions.
2.  Break an unfamiliar problem into smaller, manageable subproblems.
3.  Design algorithms using plain language, pseudocode, and flowcharts.
4.  Explain the role of Python and its major characteristics.
5.  Distinguish source code, bytecode, the Python virtual machine, and
    the interpreter implementation.
6.  Install and verify Python on macOS, Windows, and Linux.
7.  Use the terminal, Python REPL, scripts, and an editor or IDE.
8.  Create, run, and organize Python programs.
9.  Understand Python’s syntax, indentation, comments, and naming
    conventions.
10. Work with literals, objects, values, variables, and assignment.
11. Use fundamental built-in data types.
12. Evaluate arithmetic, comparison, logical, and membership
    expressions.
13. Convert between common data types safely.
14. Read input and display formatted output.
15. Recognize syntax errors, runtime exceptions, and logical errors.
16. Debug simple programs systematically.
17. Write small programs using a disciplined development workflow.
18. Use documentation and diagnostic tools to continue learning
    independently.

------------------------------------------------------------------------

# Part I — Programming and Computational Thinking

## 1. What is programming?

Programming is the process of describing a solution as instructions that
a computer can execute.

A computer does not understand a human requirement such as:

> Calculate the total price after applying a discount.

The requirement must be translated into precise steps:

1.  Obtain the original price.
2.  Obtain the discount percentage.
3.  Calculate the discount amount.
4.  Subtract the discount from the original price.
5.  Display the final price.

A program expresses these steps in a programming language.

``` python
price = 1200
discount_percent = 10

discount = price * discount_percent / 100
final_price = price - discount

print(final_price)
```

Output:

``` text
1080.0
```

Programming is not merely memorizing syntax. It combines problem
understanding, algorithm design, representation of data, implementation,
testing, and maintenance.

### 1.1 The software problem-solving cycle

A practical development cycle is:

1.  Understand the requirement.
2.  Identify inputs and outputs.
3.  Identify constraints and assumptions.
4.  Break the problem into smaller tasks.
5.  Design an algorithm.
6.  Implement the algorithm in code.
7.  Test normal and edge cases.
8.  Debug defects.
9.  Refactor for clarity and maintainability.
10. Document and maintain the solution.

Do not start coding before you understand what the program is expected
to do.

------------------------------------------------------------------------

## 2. Computational thinking

Computational thinking is a structured approach to solving problems in a
way that can be represented and executed by a computer.

Four important ideas are:

1.  Decomposition.
2.  Pattern recognition.
3.  Abstraction.
4.  Algorithm design.

### 2.1 Decomposition

Decomposition means breaking a complex problem into smaller subproblems.

Example: an online shopping checkout.

The complete problem can be decomposed into:

- Read the cart.
- Validate each item.
- Calculate item subtotals.
- Apply eligible discounts.
- Calculate tax and shipping.
- Calculate the final amount.
- Process payment.
- Generate an order confirmation.

Each component can be designed and tested separately.

### 2.2 Pattern recognition

Pattern recognition means identifying similarities between problems that
have already been solved.

For example, these problems share a common pattern:

- Find the largest exam score.
- Find the most expensive product.
- Find the highest temperature.
- Find the maximum transaction amount.

Each requires examining values and retaining the largest value seen so
far.

### 2.3 Abstraction

Abstraction means focusing on the details relevant to the current
problem while ignoring irrelevant complexity.

Suppose a program calculates a customer’s shipping charge. It may need:

- Package weight.
- Destination zone.
- Delivery speed.

It may not need the customer’s favorite color or browser type.

Abstraction helps define a manageable model of a real-world problem.

### 2.4 Algorithm design

An algorithm is a finite, well-defined sequence of steps for solving a
problem.

A good algorithm should have:

- Clearly defined inputs.
- Clearly defined outputs.
- Unambiguous steps.
- Correctness for valid inputs.
- A termination condition, unless it is intentionally designed as a
  continuing process.
- Reasonable resource usage.

------------------------------------------------------------------------

## 3. Understanding a problem before coding

Before implementing a solution, write down the problem contract.

A useful template is:

| Element     | Question                                     |
|-------------|----------------------------------------------|
| Goal        | What must the program accomplish?            |
| Inputs      | What information is required?                |
| Outputs     | What result must be produced?                |
| Constraints | What limits or rules apply?                  |
| Assumptions | What are we taking as given?                 |
| Edge cases  | What unusual but valid situations can occur? |
| Errors      | What invalid situations must be rejected?    |

### 3.1 Example: calculate an average

Requirement:

> Read three examination marks and calculate their average.

Clarify:

- Are marks integers or decimals?
- What is the valid mark range?
- Are all three marks required?
- What should happen if input is missing?
- How many decimal places should be displayed?

A basic version assumes valid numeric inputs:

``` python
mark1 = 80
mark2 = 90
mark3 = 70

average = (mark1 + mark2 + mark3) / 3

print("Average:", average)
```

A more complete version validates the input and its range; input
validation will be developed further in later chapters.

### 3.2 Examples and counterexamples

For every requirement, create examples.

| Input         | Expected result |
|---------------|-----------------|
| 80, 90, 70    | 80              |
| 0, 0, 0       | 0               |
| 100, 100, 100 | 100             |
| 50, 50, 51    | 50.333…         |

Also consider invalid values such as a negative mark or a mark greater
than the maximum allowed score.

Examples help reveal ambiguity before code is written.

------------------------------------------------------------------------

## 4. Algorithms, pseudocode and flowcharts

An algorithm can be described without choosing a programming language.

### 4.1 Pseudocode

Pseudocode is a structured, language-independent description of an
algorithm.

Example: determine the larger of two numbers.

``` text
START
    READ first_number
    READ second_number

    IF first_number > second_number
        DISPLAY first_number
    ELSE IF second_number > first_number
        DISPLAY second_number
    ELSE
        DISPLAY "Both numbers are equal"
END
```

Pseudocode helps separate the problem-solving logic from Python syntax.

### 4.2 Flowcharts

A flowchart represents the control flow of an algorithm using standard
visual symbols.

<box>

| Symbol        | Typical meaning   |
|---------------|-------------------|
| Oval          | Start or end      |
| Parallelogram | Input or output   |
| Rectangle     | Processing step   |
| Diamond       | Decision          |
| Arrow         | Direction of flow |

</box>

Example logic for checking whether a number is even:

``` text
START
   |
READ number
   |
Is number % 2 == 0?
   | Yes             | No
DISPLAY "Even"    DISPLAY "Odd"
   |                 |
   +--------+--------+
            |
           END
```

### 4.3 Translating an algorithm into Python

``` python
number = int(input("Enter an integer: "))

if number % 2 == 0:
    print("Even")
else:
    print("Odd")
```

The algorithm and implementation express the same decision. The Python
version uses `%` for remainder and `if`/`else` for branching.

------------------------------------------------------------------------

## 5. Correctness, efficiency and trade-offs

A program can produce the correct result but still be inefficient or
difficult to maintain.

Consider two ways to calculate the sum of the first `n` positive
integers.

Repeated addition:

``` python
total = 0

for number in range(1, n + 1):
    total += number
```

Formula:

``` python
total = n * (n + 1) // 2
```

The formula uses a constant number of arithmetic operations, while the
loop performs work proportional to `n`.

The best choice depends on the problem and its constraints. Correctness
comes first; optimization should be based on evidence and expected
scale.

### 5.1 Complexity preview

Algorithm analysis often describes growth using Big-O notation.

| Complexity | Informal interpretation | Example pattern                            |
|------------|-------------------------|--------------------------------------------|
| (O(1))     | Constant work           | Access a list element by index             |
| (O(n))     | Logarithmic growth      | Binary search on sorted data               |
| (O(n))     | Linear growth           | Scan every element once                    |
| (O(n n))   | Linearithmic growth     | Efficient comparison sorting               |
| (O(n^2))   | Quadratic growth        | Compare every pair in a simple nested loop |

This course will develop complexity analysis in more depth when studying
algorithms and data structures.

------------------------------------------------------------------------

# Part II — Introduction to Python

## 6. What is Python?

Python is a high-level, general-purpose programming language known for
readable syntax and a large ecosystem of libraries.

Python is used in:

- Automation and scripting.
- Backend and web development.
- Data analysis and visualization.
- Machine learning and artificial intelligence.
- Scientific computing.
- Testing and quality engineering.
- DevOps and infrastructure tooling.
- Education and rapid prototyping.

### 6.1 Why Python is popular

Important characteristics include:

- Readable syntax.
- Dynamic typing.
- Automatic memory management.
- A large standard library.
- A broad third-party package ecosystem.
- Interactive development support.
- Cross-platform availability.
- Support for procedural, object-oriented, and functional programming
  styles.

### 6.2 Is Python interpreted or compiled?

The simple statement “Python is interpreted” is useful at an
introductory level, but it hides important implementation details.

In the standard CPython implementation, source code is compiled into
bytecode, and the Python virtual machine executes that bytecode.

A simplified process is:

<box border radius="lg" padding={3} gap={2} align="center">
<box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="100%" align="center">
**Python source code**

    <text color="secondary" size="xs">example.py</text>

</box> <icon name="arrow-down" color="secondary" size="lg"/>
<box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="100%" align="center">
**Compilation**

    <text color="secondary" size="xs">Parsing and bytecode generation</text>

</box> <icon name="arrow-down" color="secondary" size="lg"/>
<box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="100%" align="center">
**Python bytecode**

    <text color="secondary" size="xs">Code objects; cache files may be created</text>

</box> <icon name="arrow-down" color="secondary" size="lg"/>
<box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="100%" align="center">
**Python virtual machine**

    <text color="secondary" size="xs">Executes bytecode instructions</text>

</box> <icon name="arrow-down" color="secondary" size="lg"/>
<box background="rgba(34,197,94,0.10)" radius="md" padding={3} width="100%" align="center">
**Program behavior / output** </box> </box>

This describes CPython at a high level. Other Python implementations may
use different execution strategies.

### 6.3 What is CPython?

CPython is the reference implementation and the most widely used Python
implementation. It is written primarily in C.

Other implementations include:

- PyPy, which uses a just-in-time compiler.
- Jython, which targets the Java platform.
- IronPython, which targets .NET.

Implementation details and compatibility vary. Most beginners should
start with CPython unless a project requires another implementation.

### 6.4 Python versions

Python 2 is obsolete and unsupported. New projects should use a
supported Python 3 release.

Use a current stable version compatible with your dependencies. Check
the official Python release and status pages rather than relying on old
tutorials.

------------------------------------------------------------------------

## 7. Installing Python

The installation method depends on the operating system and the way you
manage development tools.

### 7.1 macOS

On macOS, check whether Python 3 is available:

``` bash
python3 --version
```

If you use Homebrew, you can install Python with:

``` bash
brew install python
```

Then verify:

``` bash
python3 --version
python3 -m pip --version
```

Do not assume that the operating system’s internal Python-related
components are intended for project development. Use a clearly managed
Python installation.

### 7.2 Windows

Download the official installer from:

https://www.python.org/downloads/windows/

During installation, select the option to add Python to PATH if
appropriate for your environment.

Verify in PowerShell or Command Prompt:

``` powershell
py --version
py -m pip --version
```

The Windows Python launcher `py` can select among installed Python
versions.

### 7.3 Linux

Many Linux distributions provide Python 3 through their package manager.

For Debian or Ubuntu-based systems:

``` bash
sudo apt update
sudo apt install python3 python3-pip python3-venv
```

Verify:

``` bash
python3 --version
python3 -m pip --version
```

Avoid replacing or deleting the system-managed Python installation.
System tools may depend on it.

### 7.4 Verify the executable path

macOS and Linux:

``` bash
which python3
```

Windows:

``` powershell
where.exe python
where.exe py
```

To inspect the interpreter from Python:

``` python
import sys

print(sys.version)
print(sys.executable)
```

Knowing which interpreter is running prevents many environment-related
errors.

------------------------------------------------------------------------

## 8. Terminal, REPL and script execution

There are several ways to run Python code.

### 8.1 Terminal

A terminal lets you interact with the operating system using commands.

Examples:

``` bash
pwd
ls
cd projects
mkdir python_course
```

On Windows PowerShell, corresponding commands include:

``` powershell
Get-Location
Get-ChildItem
Set-Location projects
New-Item -ItemType Directory python_course
```

### 8.2 Python REPL

REPL means Read–Eval–Print Loop.

Start it with:

``` bash
python3
```

You can then enter expressions interactively:

``` python
>>> 10 + 20
30
>>> print("Hello Python")
Hello Python
```

Exit using `exit()` or the platform’s end-of-file shortcut.

The REPL is useful for experiments, quick calculations, and inspecting
behavior.

### 8.3 Python script

A script is a file containing Python statements.

Create `hello.py`:

``` python
print("Hello, Python!")
```

Run it:

``` bash
python3 hello.py
```

On Windows, you may use:

``` powershell
py hello.py
```

Scripts are suitable for repeatable programs and projects.

### 8.4 REPL versus script

| REPL                             | Script                                     |
|----------------------------------|--------------------------------------------|
| Interactive                      | Runs a saved file                          |
| Good for experiments             | Good for repeatable programs               |
| Statements entered incrementally | Statements organized in a file             |
| State remains during the session | A new process normally starts for each run |
| Useful for quick exploration     | Useful for projects and automation         |

------------------------------------------------------------------------

## 9. Editors, IDEs and project setup

A text editor edits source files. An IDE provides a broader development
environment, often including code navigation, debugging, testing, and
environment management.

Common choices include:

- Visual Studio Code.
- PyCharm.
- IDLE.
- Other editors with Python support.

### 9.1 Recommended project structure

For a small learning project:

``` text
python-foundations/
├── README.md
├── hello.py
└── exercises/
    ├── variables.py
    └── expressions.py
```

As projects grow, separate application code, tests, configuration, and
documentation.

### 9.2 Create a project directory

``` bash
mkdir python-foundations
cd python-foundations
```

### 9.3 Create a virtual environment

A virtual environment isolates project packages from other Python
projects.

``` bash
python3 -m venv .venv
```

Activate it on macOS/Linux:

``` bash
source .venv/bin/activate
```

Activate it in Windows PowerShell:

``` powershell
.venv\Scripts\Activate.ps1
```

Check the active interpreter:

``` bash
python --version
python -c "import sys; print(sys.executable)"
```

Deactivate when finished:

``` bash
deactivate
```

Virtual environments will be studied more deeply in the
package-management chapter.

------------------------------------------------------------------------

# Part III — Python Syntax and the First Program

## 10. Your first Python program

Create a file named `hello.py`:

``` python
print("Hello, World!")
```

Run:

``` bash
python hello.py
```

Output:

``` text
Hello, World!
```

The `print()` function sends a textual representation of its arguments
to standard output.

### 10.1 Understanding the statement

``` python
print("Hello, World!")
```

- `print` is a built-in function.
- Parentheses contain the function argument.
- `"Hello, World!"` is a string literal.
- The statement calls the function.

### 10.2 Multiple statements

``` python
print("Starting program")
print("Learning Python")
print("Program finished")
```

By default, each `print()` call ends with a newline.

------------------------------------------------------------------------

## 11. Python syntax and indentation

Python uses indentation to define suites of statements.

``` python
temperature = 32

if temperature > 30:
    print("Hot")
    print("Stay hydrated")

print("Done")
```

The indented statements belong to the `if` suite.

### 11.1 Indentation rules

- Use consistent indentation.
- Four spaces per indentation level is the standard convention.
- Avoid mixing tabs and spaces.
- A colon introduces a suite in constructs such as `if`, `for`, `while`,
  `def`, and `class`.
- Indentation is part of Python syntax, not merely visual formatting.

Incorrect:

``` python
if True:
print("This is incorrectly indented")
```

Correct:

``` python
if True:
    print("This is correctly indented")
```

### 11.2 Case sensitivity

Python identifiers are case-sensitive.

``` python
score = 90
Score = 80

print(score)
print(Score)
```

These are two different names.

### 11.3 Comments

A comment begins with `#` outside a string literal.

``` python
# Calculate the total price
price = 100
tax = 18  # Tax amount
total = price + tax
```

Comments should explain intent or non-obvious decisions, not merely
repeat the code.

### 11.4 Docstrings

A docstring is a string literal used to document a module, class, or
function.

``` python
def calculate_area(width, height):
    """Return the area of a rectangle."""
    return width * height
```

Docstrings are accessible through the object’s `__doc__` attribute and
are used by documentation tools.

------------------------------------------------------------------------

## 12. Identifiers and naming conventions

An identifier is a name used for a variable, function, class, module, or
other object.

Rules include:

- An identifier can contain letters, digits, and underscores.
- It cannot begin with a digit.
- It cannot be a Python keyword.
- Names are case-sensitive.
- Unicode identifiers are permitted, although English ASCII names are
  common in shared codebases.

Valid:

``` python
student_name = "Asha"
total2 = 100
_private_value = 10
```

Invalid:

``` python
# 2total = 100
# student-name = "Asha"
# class = "Python"
```

### 12.1 PEP 8 naming conventions

| Element                      | Common convention    | Example             |
|------------------------------|----------------------|---------------------|
| Variable                     | `snake_case`         | `total_price`       |
| Function                     | `snake_case`         | `calculate_total()` |
| Class                        | `PascalCase`         | `ShoppingCart`      |
| Constant                     | `UPPER_SNAKE_CASE`   | `MAX_RETRIES`       |
| Module                       | Short lowercase name | `validators.py`     |
| Internal implementation name | Leading underscore   | `_cache`            |

These are conventions, not all syntax rules.

### 12.2 Keywords

Keywords have special meaning in Python syntax.

Examples include:

``` text
if, else, elif, for, while, def, class, return,
try, except, finally, with, as, import, from,
True, False, None, and, or, not, in, is,
break, continue, pass, lambda, yield, async, await
```

The exact keyword set can vary by Python version.

Inspect it with:

``` python
import keyword

print(keyword.kwlist)
print(keyword.iskeyword("class"))
```

------------------------------------------------------------------------

# Part IV — Values, Objects and Variables

## 13. Everything in Python is an object

In Python, values are objects. Objects have identity, type, and value.

Conceptually:

- **Identity** identifies a particular object during its lifetime.
- **Type** determines the object’s behavior and supported operations.
- **Value** is the data represented by the object.

``` python
number = 100

print(type(number))
print(id(number))
print(number)
```

`id()` returns an identity value that is unique and constant for an
object’s lifetime. Its exact representation is implementation-dependent.

### 13.1 Inspecting objects

``` python
value = "Python"

print(type(value))
print(isinstance(value, str))
print(repr(value))
print(str(value))
```

- `type()` reports the object’s type.
- `isinstance()` checks whether an object is an instance of a class or
  its subclasses.
- `repr()` requests a representation intended to be useful for
  debugging.
- `str()` requests a user-friendly textual representation.

### 13.2 Values and references

A variable name is a reference to an object, not a fixed memory box that
permanently contains one primitive value.

``` python
first = [1, 2, 3]
second = first

second.append(4)

print(first)
print(second)
```

Both names refer to the same list object, so mutation through one
reference is visible through the other.

This reference model is essential for understanding assignment,
mutability, function arguments, and object-oriented programming.

------------------------------------------------------------------------

## 14. Variables and assignment

A variable is a name bound to an object.

``` python
name = "Asha"
age = 25
salary = 45000.50
```

Python does not require a variable declaration with a fixed type before
assignment.

### 14.1 Assignment is binding

``` python
value = 10
value = "ten"
```

The name `value` is first bound to an integer object and later rebound
to a string object.

Python is dynamically typed: the object has a type, and a name can be
rebound to objects of different types.

### 14.2 Multiple assignment

``` python
first, second = 10, 20

print(first)
print(second)
```

The number of targets and values must match unless unpacking syntax is
used.

### 14.3 Chained assignment

``` python
a = b = c = 0
```

All three names are bound to the same object. For immutable integers
this is normally unsurprising, but chained assignment with mutable
objects can create shared-state bugs:

``` python
first = second = []
first.append("Python")

print(second)  # Also contains "Python"
```

Create independent mutable objects when independent state is intended:

``` python
first = []
second = []
```

### 14.4 Augmented assignment

``` python
count = 10
count += 5
count *= 2
```

Augmented assignment combines an operation with assignment. For mutable
objects, its behavior can differ from a simple rebinding expression
because in-place operations may mutate the existing object.

### 14.5 Deleting a name

``` python
value = 100
del value
```

`del` removes the name binding. It does not directly mean “free this
exact memory location”; object lifetime is managed by Python’s
memory-management system.

------------------------------------------------------------------------

## 15. Fundamental built-in data types

Python provides several built-in types.

| Type        | Example             | Description                    |
|-------------|---------------------|--------------------------------|
| `int`       | `42`                | Integer values                 |
| `float`     | `3.14`              | Floating-point values          |
| `complex`   | `2 + 3j`            | Complex numbers                |
| `bool`      | `True`              | Boolean truth values           |
| `str`       | `"Python"`          | Unicode text                   |
| `NoneType`  | `None`              | Absence of a value             |
| `list`      | `[1, 2, 3]`         | Mutable ordered collection     |
| `tuple`     | `(1, 2, 3)`         | Immutable ordered collection   |
| `range`     | `range(5)`          | Arithmetic progression         |
| `dict`      | `{"a": 1}`          | Key-value mapping              |
| `set`       | `{1, 2, 3}`         | Mutable set of unique elements |
| `frozenset` | `frozenset({1, 2})` | Immutable set                  |

This chapter introduces the types. Their complete behavior and methods
will be covered in later chapters.

### 15.1 Integer

``` python
age = 25
population = 1_400_000_000

print(type(age))
```

Underscores can improve readability in numeric literals.

Python integers have arbitrary precision, limited in practice by
available memory.

### 15.2 Floating-point number

``` python
price = 19.99
temperature = -2.5
```

Python’s standard `float` normally uses IEEE 754 double-precision binary
floating-point representation on common platforms.

Some decimal fractions cannot be represented exactly in binary floating
point:

``` python
print(0.1 + 0.2)
```

For exact decimal arithmetic such as many financial calculations,
consider the `decimal` module rather than assuming `float` is exact.

### 15.3 Complex number

``` python
number = 2 + 3j

print(number.real)
print(number.imag)
```

The imaginary unit is written as `j`.

### 15.4 Boolean

``` python
is_active = True
is_complete = False
```

`bool` is a subclass of `int`, but booleans should normally be used as
truth values rather than numeric quantities.

### 15.5 String

``` python
language = "Python"
message = 'Learning Python'
```

Strings are immutable sequences of Unicode code points.

### 15.6 None

`None` represents the absence of a value or a deliberate no-result
state.

``` python
result = None

if result is None:
    print("No result available")
```

Use `is None` and `is not None` for identity checks against `None`.

------------------------------------------------------------------------

## 16. Mutable and immutable objects

An object’s mutability determines whether its value can be changed in
place.

### 16.1 Immutable examples

Common immutable built-in types include:

- `int`
- `float`
- `complex`
- `bool`
- `str`
- `tuple` (although it may contain references to mutable objects)
- `frozenset`
- `bytes`

Example:

``` python
text = "Python"
# text[0] = "J"  # TypeError
```

A new string can be created and assigned to the name:

``` python
text = "J" + text[1:]
```

### 16.2 Mutable examples

Common mutable built-in types include:

- `list`
- `dict`
- `set`
- `bytearray`

``` python
numbers = [1, 2, 3]
numbers.append(4)

print(numbers)
```

### 16.3 Mutability table

| Operation                        | Mutable object                 | Immutable object            |
|----------------------------------|--------------------------------|-----------------------------|
| Change object in place           | Often possible                 | Not possible                |
| Rebind a variable                | Possible                       | Possible                    |
| Share references                 | Possible                       | Possible                    |
| Mutation visible through aliases | Yes, if same object is mutated | No in-place mutation exists |

### 16.4 A tuple can contain a mutable object

``` python
data = ([1, 2], "fixed")
data[0].append(3)

print(data)
```

The tuple’s element references cannot be reassigned, but the referenced
list can be mutated.

------------------------------------------------------------------------

# Part V — Expressions and Operators

## 17. Expressions and statements

An expression produces a value.

``` python
10 + 20
price * quantity
name.upper()
```

A statement performs an action, such as assignment, import, or a
control-flow operation.

``` python
total = 10 + 20
import math
```

Some Python constructs can be both expressions and statements in
different contexts. For now, focus on understanding whether code
computes a value or performs an operation.

------------------------------------------------------------------------

## 18. Arithmetic operators

| Operator | Meaning          | Example   | Result     |
|----------|------------------|-----------|------------|
| `+`      | Addition         | `10 + 3`  | `13`       |
| `-`      | Subtraction      | `10 - 3`  | `7`        |
| `*`      | Multiplication   | `10 * 3`  | `30`       |
| `/`      | True division    | `10 / 3`  | `3.333...` |
| `//`     | Floor division   | `10 // 3` | `3`        |
| `%`      | Modulo/remainder | `10 % 3`  | `1`        |
| `**`     | Exponentiation   | `2 ** 3`  | `8`        |

### 18.1 Division

`/` returns a floating-point result for ordinary integer operands:

``` python
print(10 / 2)  # 5.0
```

### 18.2 Floor division

Floor division rounds the mathematical quotient down toward negative
infinity:

``` python
print(10 // 3)    # 3
print(-10 // 3)   # -4
```

This behavior is important for negative values.

### 18.3 Modulo

``` python
print(10 % 3)
print(-10 % 3)
```

Python’s modulo result follows the sign of the divisor. The identity

\[ a = (a // b) b + (a % b) \]

holds for nonzero `b`.

### 18.4 Exponentiation

``` python
print(2 ** 5)
print(9 ** 0.5)
```

Be aware of precedence:

``` python
print(-2 ** 2)    # -4
print((-2) ** 2)  # 4
```

Exponentiation binds more tightly than unary minus in this expression.

------------------------------------------------------------------------

## 19. Comparison operators

Comparison expressions produce Boolean results.

| Operator | Meaning               |
|----------|-----------------------|
| `==`     | Equal                 |
| `!=`     | Not equal             |
| `>`      | Greater than          |
| `<`      | Less than             |
| `>=`     | Greater than or equal |
| `<=`     | Less than or equal    |

``` python
age = 21

print(age >= 18)
print(age == 21)
print(age != 18)
```

### 19.1 Chained comparisons

Python supports mathematical-style comparison chains:

``` python
score = 85

print(0 <= score <= 100)
```

This is equivalent in logical meaning to checking both comparisons with
`and`, while evaluating the middle expression only once.

### 19.2 Equality versus identity

- `==` asks whether values compare equal.
- `is` asks whether two references identify the same object.

``` python
first = [1, 2]
second = [1, 2]
third = first

print(first == second)  # True
print(first is second)  # False
print(first is third)   # True
```

Do not use `is` for ordinary value equality. Use it for identity checks
such as `value is None`.

------------------------------------------------------------------------

## 20. Logical operators

Python’s logical operators are:

- `and`
- `or`
- `not`

``` python
age = 25
has_id = True

print(age >= 18 and has_id)
print(age < 18 or has_id)
print(not has_id)
```

### 20.1 Short-circuit evaluation

`and` and `or` evaluate only as much as needed to determine the result.

``` python
value = None

if value is not None and value > 10:
    print("Greater than ten")
```

The second condition is not evaluated when the first condition is false.

### 20.2 Logical operators return operands

Python’s `and` and `or` do not always return literal `True` or `False`.
They return one of their operands according to truth-value rules.

``` python
print("" or "default")
print("Python" and 100)
```

This behavior is frequently used for fallback expressions, but explicit
conditionals may be clearer for complex logic.

------------------------------------------------------------------------

## 21. Truthiness

Objects can be tested in Boolean contexts.

Common false values include:

- `False`
- `None`
- Numeric zero such as `0`, `0.0`, and `0j`
- Empty strings
- Empty lists, tuples, dictionaries, and sets
- Empty ranges

Most other objects are truthy by default, although custom classes can
define `__bool__()` or `__len__()` to control truth testing.

``` python
items = []

if not items:
    print("No items")
```

### 21.1 `bool()`

``` python
print(bool(0))
print(bool(1))
print(bool(""))
print(bool("0"))
print(bool([]))
print(bool([0]))
```

The string `"0"` is non-empty and therefore truthy. It is not
numerically equal to zero.

### 21.2 Avoid confusing `None` with false values

``` python
value = 0

if value is None:
    print("Missing")
else:
    print("Present")
```

A value of zero may be valid data. Use an explicit `None` check when
testing for absence.

------------------------------------------------------------------------

## 22. Membership operators

`in` and `not in` test membership.

``` python
print("P" in "Python")
print(3 in [1, 2, 3])
print("name" in {"name": "Asha", "age": 25})
```

For dictionaries, membership checks keys by default, not values.

``` python
person = {"name": "Asha"}

print("name" in person)
print("Asha" in person.values())
```

------------------------------------------------------------------------

## 23. Identity operators

`is` and `is not` test object identity.

``` python
value = None

print(value is None)
print(value is not None)
```

Do not rely on implementation details such as small-integer caching or
string interning to predict identity for arbitrary values.

------------------------------------------------------------------------

## 24. Operator precedence

Operator precedence determines how expressions are grouped when
parentheses are absent.

A simplified selection of precedence levels, from higher to lower:

| Operators               | Description              |
|-------------------------|--------------------------|
| `()`                    | Grouping and call syntax |
| `**`                    | Exponentiation           |
| `+x`, `-x`, `~x`        | Unary operations         |
| `*`, `/`, `//`, `%`     | Multiplicative           |
| `+`, `-`                | Additive                 |
| Comparisons, `in`, `is` | Comparisons              |
| `not`                   | Logical NOT              |
| `and`                   | Logical AND              |
| `or`                    | Logical OR               |

When readability matters, use parentheses rather than relying on readers
to remember precedence.

``` python
result = (a + b) * c
```

Consult the official precedence table for the complete rules.

------------------------------------------------------------------------

# Part VI — Type Conversion, Input and Output

## 25. Type conversion

Type conversion creates a value of another type when the conversion is
supported.

Common constructors include:

``` python
int("42")
float("3.14")
str(100)
bool(1)
list("abc")
tuple([1, 2])
set([1, 1, 2])
```

### 25.1 Integer conversion

``` python
print(int("25"))
print(int(3.9))
```

Converting a float to an integer truncates toward zero; it does not
round to the nearest integer.

### 25.2 Float conversion

``` python
print(float("12.5"))
print(float(10))
```

### 25.3 String conversion

``` python
age = 25
message = "Age: " + str(age)
print(message)
```

### 25.4 Boolean conversion

``` python
print(bool(""))
print(bool("False"))
print(bool(0))
print(bool(-1))
```

A non-empty string such as `"False"` is truthy. `bool()` does not parse
textual Boolean words.

### 25.5 Conversion errors

``` python
# int("hello")  # ValueError
# int(None)     # TypeError
```

Conversions can fail. Validate untrusted input and handle expected
exceptions.

------------------------------------------------------------------------

## 26. Reading user input

The built-in `input()` function reads a line from standard input and
returns a string.

``` python
name = input("Enter your name: ")
print("Hello,", name)
```

Even if the user types digits, `input()` returns text.

``` python
age_text = input("Enter your age: ")
age = int(age_text)

print(age + 1)
```

### 26.1 Common input mistake

Incorrect:

``` python
number = input("Enter a number: ")
print(number + 10)
```

This attempts to combine a string with an integer and raises
`TypeError`.

Correct:

``` python
number = int(input("Enter a number: "))
print(number + 10)
```

### 26.2 Handle invalid input

``` python
try:
    age = int(input("Enter your age: "))
except ValueError:
    print("Please enter a valid whole number.")
else:
    print("Next year you will be", age + 1)
```

Exception handling will be studied in detail in a later chapter.

------------------------------------------------------------------------

## 27. Displaying output with `print()`

The `print()` function accepts multiple objects.

``` python
name = "Asha"
age = 25

print("Name:", name, "Age:", age)
```

Useful parameters:

- `sep` controls the separator between arguments.
- `end` controls what is written after the final argument.
- `file` selects the output stream.
- `flush` requests flushing of the stream.

``` python
print("2026", "12", "19", sep="-")
print("Loading", end="...")
print("done")
```

### 27.1 String concatenation

``` python
first_name = "Ada"
last_name = "Lovelace"

full_name = first_name + " " + last_name
```

Concatenation joins strings. Convert non-string values explicitly or use
formatted strings.

### 27.2 f-strings

Formatted string literals are often the clearest way to embed values.

``` python
name = "Asha"
age = 25

print(f"{name} is {age} years old.")
```

Expressions can appear inside braces:

``` python
price = 100
quantity = 3

print(f"Total: {price * quantity}")
```

### 27.3 Numeric formatting

``` python
price = 1234.56789

print(f"{price:.2f}")
print(f"{price:,.2f}")
```

The first formats two digits after the decimal point. The second also
adds thousands separators.

### 27.4 `format()` and `str.format()`

``` python
name = "Python"
version = 3

print("{} {}".format(name, version))
print("{language} {version}".format(language=name, version=version))
```

f-strings are generally convenient for new code, while `format()`
remains useful for reusable format templates.

------------------------------------------------------------------------

# Part VII — Errors, Debugging and Development Discipline

## 28. Categories of programming errors

Three broad categories are useful for beginners.

### 28.1 Syntax errors

The code does not follow Python’s grammar.

``` python
# if True
#     print("Hello")
```

A missing colon causes a syntax error.

### 28.2 Runtime errors (exceptions)

The code is syntactically valid but an operation fails during execution.

``` python
number = 10 / 0
```

This raises `ZeroDivisionError`.

Other examples include:

- `NameError`
- `TypeError`
- `ValueError`
- `IndexError`
- `KeyError`
- `AttributeError`
- `FileNotFoundError`

### 28.3 Logical errors

The program runs but produces an incorrect result.

``` python
length = 10
width = 5

area = length + width  # Logical error
```

The correct rectangle area formula is multiplication.

Logical errors can be difficult to detect because Python may raise no
exception.

### 28.4 Error categories

| Error type        | When detected        | Example          |
|-------------------|----------------------|------------------|
| Syntax error      | Parsing/compilation  | Missing colon    |
| Runtime exception | During execution     | Division by zero |
| Logical error     | By testing or review | Wrong formula    |

------------------------------------------------------------------------

## 29. Debugging systematically

Debugging is the process of identifying, understanding, and correcting
defects.

Use a repeatable process:

1.  Reproduce the problem.
2.  Read the complete traceback or failure message.
3.  Identify the line where the failure occurs.
4.  Inspect relevant values and types.
5.  Form a hypothesis about the cause.
6.  Make one focused change.
7.  Run the failing case again.
8.  Run related tests to check for regressions.

### 29.1 Use diagnostic output

``` python
value = "42"

print("value:", value)
print("type:", type(value))
```

### 29.2 Use assertions during development

``` python
def calculate_area(width, height):
    assert width >= 0
    assert height >= 0
    return width * height
```

Assertions are useful for internal invariants and development checks. Do
not use `assert` for validating untrusted user input or security
conditions because assertions can be disabled.

### 29.3 Use the debugger

Python includes the `pdb` debugger.

``` python
breakpoint()
```

When execution reaches this line, Python enters the configured debugger.

Common `pdb` commands include:

| Command        | Meaning               |
|----------------|-----------------------|
| `n`            | Execute the next line |
| `s`            | Step into a function  |
| `c`            | Continue execution    |
| `p expression` | Print an expression   |
| `l`            | List nearby source    |
| `q`            | Quit the debugger     |

Editors such as VS Code and PyCharm provide graphical debugging
interfaces.

------------------------------------------------------------------------

## 30. Reading tracebacks

A traceback shows the chain of calls that led to an exception.

Example:

``` text
Traceback (most recent call last):
  File "example.py", line 8, in <module>
    result = calculate()
  File "example.py", line 5, in calculate
    return 10 / 0
ZeroDivisionError: division by zero
```

Read it from the bottom for the exception type and message, then inspect
the frames above it to understand how execution reached the failing
line.

Do not automatically assume the final line shown is the root cause. The
underlying defect may originate earlier in the call chain.

------------------------------------------------------------------------

## 31. Writing maintainable beginner programs

Good habits should start with the first program.

### 31.1 Use meaningful names

Less clear:

``` python
x = 500
y = 18
z = x * y / 100
```

Clearer:

``` python
price = 500
tax_percent = 18
tax_amount = price * tax_percent / 100
```

### 31.2 Keep one responsibility per function

As programs grow, group related steps into functions.

``` python
def calculate_tax(price, tax_percent):
    return price * tax_percent / 100


def calculate_total(price, tax_percent):
    return price + calculate_tax(price, tax_percent)
```

Functions will be covered in a dedicated chapter.

### 31.3 Avoid unexplained constants

``` python
TAX_RATE = 0.18

price = 1000
tax = price * TAX_RATE
```

A named constant communicates meaning more clearly than an unexplained
literal.

### 31.4 Format consistently

Use a consistent style, meaningful whitespace, and the conventions
described in PEP 8.

Tools such as formatters and linters can automate much of this work;
they will be covered in the tooling chapter.

------------------------------------------------------------------------

## 32. A complete beginner program

The following program combines variables, input, conversion, arithmetic,
and formatted output.

``` python
print("Simple Bill Calculator")

product_name = input("Product name: ")
unit_price = float(input("Unit price: "))
quantity = int(input("Quantity: "))

subtotal = unit_price * quantity
tax_rate = 0.18
tax_amount = subtotal * tax_rate
grand_total = subtotal + tax_amount

print()
print("----- BILL -----")
print(f"Product: {product_name}")
print(f"Unit price: {unit_price:.2f}")
print(f"Quantity: {quantity}")
print(f"Subtotal: {subtotal:.2f}")
print(f"Tax: {tax_amount:.2f}")
print(f"Grand total: {grand_total:.2f}")
```

This is a learning example, not a production billing system. A
production implementation would need input validation, currency-safe
arithmetic, tax rules, rounding policy, and appropriate error handling.

### 32.1 Improve the program

Consider:

- What if the product name is empty?
- What if the unit price is negative?
- What if quantity is zero?
- What if the user enters text instead of a number?
- Should tax be calculated before or after discounts?
- What rounding policy should be applied?

These questions illustrate why problem analysis and requirements matter.

------------------------------------------------------------------------

## 33. Documentation and help

Python includes tools for exploring objects and documentation.

### 33.1 `help()`

``` python
help(print)
help(str)
```

### 33.2 `dir()`

``` python
text = "Python"
print(dir(text))
```

`dir()` lists names associated with an object, often including methods
and attributes.

### 33.3 `type()`

``` python
print(type(10))
print(type("hello"))
print(type([1, 2, 3]))
```

### 33.4 Official documentation

Use official documentation as the primary reference:

- Python Tutorial: https://docs.python.org/3/tutorial/
- Python Library Reference: https://docs.python.org/3/library/
- Python Language Reference: https://docs.python.org/3/reference/
- Python FAQ: https://docs.python.org/3/faq/
- PEP 8: https://peps.python.org/pep-0008/

Documentation should be consulted alongside experimentation, not
replaced by guesswork.

------------------------------------------------------------------------

## 34. Practical labs

Complete these labs in separate `.py` files. For every lab, write down
the problem, inputs, expected outputs, edge cases, and tests before
implementing it.

### Lab 1 — Development environment verification

Create a script that prints:

- Python version.
- Python implementation.
- Executable path.
- Operating system platform.

Use `sys` and `platform`.

### Lab 2 — Personal introduction

Ask for a person’s name, city, and learning goal. Print a formatted
introduction using f-strings.

### Lab 3 — Basic arithmetic calculator

Read two numeric values and display:

- Sum.
- Difference.
- Product.
- Quotient, when the divisor is nonzero.
- Floor division.
- Remainder.
- First value raised to the power of the second.

Consider the behavior of negative values and zero.

### Lab 4 — Temperature converter

Convert Celsius to Fahrenheit and Fahrenheit to Celsius.

Use:

\[ F = C + 32 \]

\[ C = (F - 32) \]

Display results to two decimal places.

### Lab 5 — Rectangle calculator

Read width and height. Calculate area and perimeter.

Requirements:

- Use meaningful names.
- Explain the formulas.
- Consider zero and negative dimensions.

### Lab 6 — Simple interest calculator

Read principal, annual rate, and time. Calculate simple interest:

\[ SI = \]

Display the interest and total amount.

### Lab 7 — Discount calculator

Read product price and discount percentage. Calculate discount amount
and final price.

Test 0%, 100%, and invalid discount percentages.

### Lab 8 — Even or odd

Read an integer and determine whether it is even or odd using the modulo
operator.

### Lab 9 — Swap two variables

Swap two values using:

- A temporary variable.
- Python tuple unpacking.

Explain why Python’s unpacking syntax works.

### Lab 10 — Data type inspector

Read or define values of several built-in types. Display each value, its
type, and whether it is truthy.

### Lab 11 — Unit conversion

Build a converter for kilometers and miles.

Use:

\[ 1 \]

Explain the difference between an exact conversion factor and a rounded
approximation.

### Lab 12 — Bill generator

Extend the bill calculator to include:

- Multiple products.
- Subtotals.
- Tax.
- Discount.
- Grand total.

For this lab, use a small fixed set of products; lists and dictionaries
will be studied in later chapters.

### Lab 13 — Debug the supplied program

Find and correct all defects:

``` python
name = input("Enter name: ")
age = input("Enter age: ")

next_age = age + 1

print("Hello " + name)
print("Next year:", next_age)
```

Explain each error and test a valid and invalid age input.

### Lab 14 — Algorithm before code

Write pseudocode and a flowchart for finding the largest of three
numbers. Then implement it in Python and test equal values and negative
values.

### Lab 15 — Program requirements

Choose a small real-world problem. Write a requirement specification
containing:

- Goal.
- Inputs.
- Outputs.
- Constraints.
- Assumptions.
- At least five test cases.

Do not implement it until the specification is clear.

------------------------------------------------------------------------

## 35. Conceptual review questions

1.  What is programming?
2.  Why is programming more than learning syntax?
3.  What are the stages of a basic software problem-solving cycle?
4.  What is computational thinking?
5.  Explain decomposition with an example.
6.  What is pattern recognition?
7.  What is abstraction?
8.  What is an algorithm?
9.  What properties should a well-defined algorithm have?
10. What is pseudocode?
11. Why are flowcharts useful?
12. What is the difference between correctness and efficiency?
13. What does Big-O notation describe?
14. What is Python?
15. Name several domains in which Python is used.
16. What does dynamically typed mean?
17. What is CPython?
18. What is bytecode?
19. What is the Python virtual machine?
20. Is every Python implementation internally identical to CPython?
21. What is the difference between the REPL and a script?
22. Why should you verify `sys.executable`?
23. What is a virtual environment?
24. Why should project dependencies be isolated?
25. What is indentation used for in Python?
26. Is Python case-sensitive?
27. What is an identifier?
28. What are Python keywords?
29. What is the difference between a comment and a docstring?
30. What are object identity, type, and value?
31. Is a variable a fixed memory box?
32. What does assignment do?
33. What is dynamic typing?
34. What is the difference between mutable and immutable objects?
35. Can a tuple contain a mutable object?
36. What is the difference between `==` and `is`?
37. What is the difference between `/` and `//`?
38. How does floor division behave with negative values?
39. What does the modulo operator calculate?
40. What is short-circuit evaluation?
41. Do `and` and `or` always return Boolean objects?
42. What values are false in Boolean contexts?
43. Why is `None` checked with `is None`?
44. What does membership testing with `in` do for a dictionary?
45. What does `input()` return?
46. Why might `int(input())` raise `ValueError`?
47. What do `sep` and `end` control in `print()`?
48. What is an f-string?
49. What is the difference between a syntax error and a logical error?
50. How should you read a traceback?
51. What is the purpose of `breakpoint()`?
52. When should assertions be used?
53. Why should assertions not be used for input validation or security
    checks?
54. Why are meaningful names important?
55. Why should a program be tested with edge cases?

------------------------------------------------------------------------

## 36. Predict the output

Predict each output before running the code. If an exception occurs,
identify its type and explain why.

### Question 1 — Dynamic typing

``` python
value = 10
value = "Python"

print(value)
print(type(value).__name__)
```

### Question 2 — Assignment and shared references

``` python
first = [1, 2]
second = first
second.append(3)

print(first)
print(second)
print(first is second)
```

### Question 3 — Integer and float division

``` python
print(7 / 2)
print(7 // 2)
print(-7 // 2)
print(7 % 2)
```

### Question 4 — Exponentiation precedence

``` python
print(-3 ** 2)
print((-3) ** 2)
```

### Question 5 — Truthiness

``` python
values = ["", "0", 0, 1, [], [0], None]

for value in values:
    print(repr(value), bool(value))
```

### Question 6 — Logical operand result

``` python
print("" or "Python")
print("Python" and 10)
print(None or 0 or "fallback")
```

### Question 7 — Equality and identity

``` python
first = [1, 2]
second = [1, 2]
third = first

print(first == second)
print(first is second)
print(first is third)
```

### Question 8 — Input conversion

``` python
text = "25"
number = int(text)

print(number + 5)
print(text + "5")
```

------------------------------------------------------------------------

## 37. Debugging exercises

For each exercise:

1.  Identify the error category.
2.  Explain the cause.
3.  Correct the program.
4.  Add at least one test case.

### Exercise 1 — Missing colon

``` python
if age >= 18
    print("Adult")
```

### Exercise 2 — Incorrect indentation

``` python
for number in range(3):
print(number)
```

### Exercise 3 — String and integer addition

``` python
age = input("Age: ")
print(age + 1)
```

### Exercise 4 — Wrong formula

``` python
length = 10
width = 4

area = length + width
print(area)
```

### Exercise 5 — Division by zero

``` python
numerator = 10
denominator = 0

print(numerator / denominator)
```

Define the expected behavior when the denominator is zero.

### Exercise 6 — Incorrect equality test

``` python
value = None

if value == None:
    print("Missing")
```

Rewrite using the recommended identity comparison and explain why.

### Exercise 7 — Mutable aliasing

``` python
first = second = []
first.append("item")

print(second)
```

Correct the code if two independent lists are required.

### Exercise 8 — Invalid identifier

``` python
2nd_value = 10
print(2nd_value)
```

### Exercise 9 — Incorrect Boolean assumption

``` python
answer = "False"

if answer:
    print("The answer is false")
```

Explain why the condition executes and implement explicit parsing for
accepted textual values.

### Exercise 10 — Incorrect float comparison assumption

``` python
print(0.1 + 0.2 == 0.3)
```

Explain the result and show an appropriate comparison using
`math.isclose()` for approximate numeric equality.

------------------------------------------------------------------------

## 38. Programming challenges

1.  Build a command-line calculator that supports the seven arithmetic
    operations introduced in this chapter.
2.  Build a salary calculator that computes gross pay from basic salary
    and allowances.
3.  Build a percentage calculator that reports the percentage obtained
    from marks.
4.  Build a currency conversion program using a clearly documented fixed
    exchange rate.
5.  Build a distance and speed calculator.
6.  Build a time converter that converts seconds into hours, minutes,
    and seconds.
7.  Build a shopping bill calculator with discount and tax.
8.  Build a geometry calculator for rectangle, square, and circle.
9.  Build a simple BMI calculator, clearly documenting the formula and
    units.
10. Build a program that converts a number of days into weeks and
    remaining days.
11. Build a program that calculates the average of four values and
    reports the difference of each value from the average.
12. Build a basic unit converter with a text-based menu.
13. Build a program that accepts a value and reports its type and
    truthiness.
14. Build a program that compares two values and reports equality and
    identity where meaningful.
15. Choose a real-world task and write its requirements, pseudocode,
    flowchart, implementation, and test cases.

------------------------------------------------------------------------

## 39. Chapter checkpoint

- [ ] Explain programming and computational thinking.
- [ ] Decompose a problem into smaller parts.
- [ ] Identify inputs, outputs, constraints, assumptions, and edge
  cases.
- [ ] Write algorithms in pseudocode.
- [ ] Interpret a basic flowchart.
- [ ] Explain Python’s major characteristics.
- [ ] Distinguish CPython, bytecode, and the Python virtual machine.
- [ ] Install and verify Python.
- [ ] Run code in the REPL and from a script.
- [ ] Create and activate a virtual environment.
- [ ] Understand indentation, comments, docstrings, and identifiers.
- [ ] Apply common PEP 8 naming conventions.
- [ ] Explain objects, identity, type, and value.
- [ ] Understand names, references, and assignment.
- [ ] Distinguish mutable and immutable objects.
- [ ] Recognize fundamental built-in types.
- [ ] Use arithmetic, comparison, logical, membership, and identity
  operators.
- [ ] Understand truthiness and short-circuit evaluation.
- [ ] Convert common data types.
- [ ] Read input and format output.
- [ ] Use f-strings and numeric formatting.
- [ ] Distinguish syntax, runtime, and logical errors.
- [ ] Read tracebacks and use basic debugging tools.
- [ ] Write and test a small complete Python program.

------------------------------------------------------------------------

## 40. Summary

Programming transforms requirements into precise instructions that a
computer can execute. Good programming begins with problem understanding
and computational thinking: decomposition, pattern recognition,
abstraction, and algorithm design.

Python is a high-level, general-purpose language with readable syntax,
dynamic typing, automatic memory management, and a broad ecosystem. In
CPython, source code is compiled into bytecode and executed by the
Python virtual machine. Developers can work interactively in the REPL or
create repeatable programs in script files.

Python uses indentation to define code blocks. Names follow identifier
rules and common PEP 8 conventions. Values are objects with identity,
type, and value; variable names are bindings to objects. Understanding
references and mutability is essential because multiple names can refer
to the same object.

The chapter introduced fundamental data types, assignment, arithmetic,
comparison, logical, membership, and identity operators, truthiness,
type conversion, input, output, and formatted strings. It also
introduced error categories, tracebacks, assertions, and systematic
debugging.

The central habit to develop is a disciplined workflow: understand the
problem, specify inputs and outputs, design the algorithm, implement
clearly, test normal and edge cases, and debug based on evidence.

------------------------------------------------------------------------

## 41. Further reading

Use official documentation as the authoritative reference for language
behavior.

- Python official downloads: https://www.python.org/downloads/
- Python Tutorial: https://docs.python.org/3/tutorial/
- Python Beginner’s Guide: https://wiki.python.org/moin/BeginnersGuide
- Python Language Reference: https://docs.python.org/3/reference/
- Python Built-in Functions:
  https://docs.python.org/3/library/functions.html
- Python Built-in Types: https://docs.python.org/3/library/stdtypes.html
- Python Expressions:
  https://docs.python.org/3/reference/expressions.html
- Python Execution Model:
  https://docs.python.org/3/reference/executionmodel.html
- Python `sys` module: https://docs.python.org/3/library/sys.html
- Python `venv` module: https://docs.python.org/3/library/venv.html
- Python `pdb` debugger: https://docs.python.org/3/library/pdb.html
- Python `math` module: https://docs.python.org/3/library/math.html
- PEP 8 — Style Guide for Python Code: https://peps.python.org/pep-0008/
- PEP 20 — The Zen of Python: https://peps.python.org/pep-0020/

------------------------------------------------------------------------

**End of Chapter 01**
