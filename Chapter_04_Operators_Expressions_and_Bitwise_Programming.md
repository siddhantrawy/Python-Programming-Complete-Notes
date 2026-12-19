# Chapter 04 — Operators, Expressions and Bitwise Programming

------------------------------------------------------------------------

## Chapter learning objectives

By the end of this chapter, you will be able to:

1.  Explain what operators and operands are and how Python evaluates
    expressions.
2.  Classify Python operators and select the appropriate operator for a
    task.
3.  Distinguish arithmetic division, floor division, modulo, and
    exponentiation.
4.  Predict the behavior of operators with integers, floats, booleans,
    strings, and custom objects.
5.  Apply operator precedence and associativity without relying on
    guesswork.
6.  Use parentheses to make expressions explicit and maintainable.
7.  Understand comparison chaining and the difference between equality
    and identity.
8.  Use `and`, `or`, and `not` with Python’s truth-value rules and
    short-circuit evaluation.
9.  Understand why Boolean operators return operands rather than always
    returning `True` or `False`.
10. Use membership, identity, and assignment expressions correctly.
11. Distinguish bitwise operators from logical operators.
12. Convert between decimal, binary, octal, and hexadecimal
    representations.
13. Use bitwise AND, OR, XOR, NOT, left shift, and right shift.
14. Construct, test, set, clear, and toggle individual bits using masks.
15. Apply bitwise operations to permissions, flags, compact state, and
    low-level data.
16. Understand augmented assignment and its interaction with mutable
    objects.
17. Explain operator overloading and implement special methods safely.
18. Avoid common precedence, floating-point, truthiness, and bitwise
    mistakes.
19. Test expressions systematically and reason about edge cases.
20. Write readable, correct, and efficient expression-heavy Python code.

------------------------------------------------------------------------

# Part I — Foundations of Operators and Expressions

## 1. What is an operator?

An **operator** is syntax that performs an operation on one or more
values. The values on which an operator acts are called **operands**.

``` python
result = 10 + 5
```

In this expression:

- `+` is the operator.
- `10` and `5` are operands.
- `10 + 5` is an expression.
- `result` is a name bound to the resulting integer object.

An expression is a combination of literals, names, operators, and
function calls that Python evaluates to produce a value.

``` python
price = 120
quantity = 3
total = price * quantity
```

The expression `price * quantity` is evaluated, and its result is bound
to `total`.

### 1.1 Unary, binary, and conditional operators

Operators can be classified by the number of operands they use.

| Operator form          |          Operand count | Example                 | Meaning                       |
|------------------------|-----------------------:|-------------------------|-------------------------------|
| Unary                  |                    One | `-value`                | Negate a value                |
| Binary                 |                    Two | `left + right`          | Combine two operands          |
| Conditional expression | Three expression parts | `a if condition else b` | Select one of two expressions |

Python’s conditional expression is not normally called a ternary
*operator* in the language reference, but the term is commonly used
informally.

``` python
temperature = 28
label = "hot" if temperature >= 30 else "moderate"
```

### 1.2 Operators are part of Python’s data model

Operators are not merely fixed arithmetic symbols. Their behavior is
determined by the operand types and, for user-defined classes, special
methods.

``` python
print(10 + 20)          # 30
print("Py" + "thon")    # Python
print([1, 2] + [3, 4])  # [1, 2, 3, 4]
```

The same `+` syntax performs numeric addition or sequence concatenation
depending on the types involved.

------------------------------------------------------------------------

## 2. Categories of Python operators

Python provides several operator families.

| Category               | Operators                                | Typical purpose                                    |
|------------------------|------------------------------------------|----------------------------------------------------|
| Arithmetic             | `+`, `-`, `*`, `/`, `//`, `%`, `**`, `@` | Numeric calculations and matrix multiplication     |
| Comparison             | `==`, `!=`, `<`, `<=`, `>`, `>=`         | Compare values                                     |
| Boolean                | `and`, `or`, `not`                       | Combine truth values with short-circuit behavior   |
| Bitwise                | `&`, `\|`, `^`, `~`, `<<`, `>>`           | Operate on integer bits                            |
| Assignment             | `=`, `+=`, `-=`, `*=`, `/=`, etc.        | Bind or update names and targets                   |
| Identity               | `is`, `is not`                           | Test whether two references denote the same object |
| Membership             | `in`, `not in`                           | Test containment                                   |
| Conditional expression | `x if condition else y`                  | Choose a value based on a condition                |
| Assignment expression  | `:=`                                     | Assign and produce a value inside an expression    |

The `@` operator is used by types that implement matrix multiplication,
including many numerical libraries. It is not ordinary exponentiation or
element-wise multiplication.

------------------------------------------------------------------------

## 3. Arithmetic operators

Arithmetic operators perform numeric operations. Their exact behavior
depends on operand types.

### 3.1 Addition: `+`

``` python
print(12 + 8)       # 20
print(12.5 + 2.5)   # 15.0
print("data" + "base")  # database
print([1, 2] + [3])     # [1, 2, 3]
```

For sequences such as strings and lists, `+` generally creates a
concatenated sequence rather than modifying either operand.

``` python
items = [1, 2]
combined = items + [3]

print(items)     # [1, 2]
print(combined)  # [1, 2, 3]
```

### 3.2 Subtraction: `-`

``` python
print(20 - 7)     # 13
print(7 - 20)     # -13
print(-5 - 3)     # -8
```

The unary form negates a numeric value:

``` python
value = 15
print(-value)  # -15
print(+value)  # 15
```

Unary `+` usually leaves a numeric value unchanged, though custom types
may define their own behavior.

### 3.3 Multiplication: `*`

``` python
print(6 * 7)          # 42
print(2.5 * 4)        # 10.0
print("ha" * 3)       # hahaha
print([0, 1] * 2)     # [0, 1, 0, 1]
```

Sequence repetition repeats references to contained objects; it does not
deep-copy nested objects.

``` python
rows = [[0] * 3] * 2
rows[0][0] = 99

print(rows)  # [[99, 0, 0], [99, 0, 0]]
```

Both outer positions refer to the same inner list. Create independent
rows with a comprehension:

``` python
rows = [[0] * 3 for _ in range(2)]
rows[0][0] = 99

print(rows)  # [[99, 0, 0], [0, 0, 0]]
```

### 3.4 True division: `/`

The `/` operator performs true division.

``` python
print(10 / 2)  # 5.0
print(7 / 2)   # 3.5
print(1 / 4)   # 0.25
```

For ordinary built-in numeric operands, true division produces a
`float`, even when the mathematical result is integral.

Division by zero raises `ZeroDivisionError`:

``` python
# print(10 / 0)  # ZeroDivisionError
```

### 3.5 Floor division: `//`

Floor division rounds the mathematical quotient down toward negative
infinity.

``` python
print(7 // 2)     # 3
print(-7 // 2)    # -4
print(7.0 // 2)   # 3.0
```

A frequent misconception is that `//` always truncates toward zero. It
does not.

For positive values, floor and truncation often look identical. For
negative non-integral quotients, they differ:

``` python
print(-7 / 2)   # -3.5
print(-7 // 2)  # -4
```

### 3.6 Modulo: `%`

The modulo operator returns the remainder associated with floor
division.

For integers `a` and nonzero `b`, Python satisfies:

\[ a = (a // b) b + (a % b) \]

Examples:

``` python
print(17 % 5)    # 2
print(20 % 5)    # 0
print(-7 % 3)    # 2
print(7 % -3)    # -2
```

The result of `%` has the sign of the divisor when the result is
nonzero.

Use modulo for recurring positions and divisibility:

``` python
number = 42

print(number % 2 == 0)  # True: even
print(number % 3 == 0)  # True: divisible by 3

index = 17
slot = index % 5
print(slot)  # 2
```

Be careful with floating-point modulo. Floating-point representation can
introduce rounding effects. For decimal money calculations, use
`decimal.Decimal` rather than assuming binary floating-point represents
every decimal fraction exactly.

### 3.7 Exponentiation: `**`

``` python
print(2 ** 3)       # 8
print(9 ** 0.5)     # 3.0
print(2 ** -2)      # 0.25
print(5 ** 0)       # 1
```

Exponentiation is right-associative:

``` python
print(2 ** 3 ** 2)      # 512
print(2 ** (3 ** 2))    # 512
print((2 ** 3) ** 2)    # 64
```

Unary operators interact with exponentiation in a special way:

``` python
print(-2 ** 2)    # -4
print((-2) ** 2)  # 4
```

The first expression is interpreted as `-(2 ** 2)`. Use parentheses
whenever the intended base includes a sign.

### 3.8 Matrix multiplication: `@`

Python reserves `@` for matrix multiplication behavior.

``` python
# With a library such as NumPy:
# result = matrix_a @ matrix_b
```

The built-in scalar numeric types do not provide ordinary matrix
multiplication. Libraries and custom classes can implement it using
`__matmul__()` and related methods.

------------------------------------------------------------------------

## 4. Division, floor division, and modulo together

These three operators are related but answer different questions.

``` python
a = 17
b = 5

print(a / b)   # 3.4
print(a // b)  # 3
print(a % b)   # 2
```

Interpretation:

- `/`: What is the exact quotient as true division?
- `//`: What is the floor of the quotient?
- `%`: What remainder satisfies the floor-division identity?

A practical example is splitting 17 items into groups of 5:

``` python
items = 17
group_size = 5

complete_groups = items // group_size
remaining_items = items % group_size

print(complete_groups)  # 3
print(remaining_items)  # 2
```

For positive integers, this gives three complete groups and two
remaining items.

------------------------------------------------------------------------

## 5. Arithmetic with different numeric types

Python supports `int`, `float`, `complex`, and `bool` as built-in
numeric types, although `bool` is primarily intended to represent truth
values.

``` python
print(5 + 2.5)       # 7.5
print(5 * 2.0)       # 10.0
print(3 + 2j)        # (3+2j)
print(True + 4)      # 5
```

### 5.1 Numeric type promotion

When built-in numeric types are mixed, Python may produce a result of a
broader numeric type.

| Expression | Typical result type | Reason                        |
|------------|---------------------|-------------------------------|
| `3 + 4`    | `int`               | Integer operands              |
| `3 + 4.0`  | `float`             | Mixed integer and float       |
| `3 + 4j`   | `complex`           | Complex operand               |
| `True + 4` | `int`               | `bool` is a subclass of `int` |

Do not use booleans as a substitute for explicit integer counts merely
because they can participate in arithmetic.

### 5.2 Floating-point precision

Most decimal fractions cannot be represented exactly in binary
floating-point.

``` python
print(0.1 + 0.2)
# Commonly displays: 0.30000000000000004
```

Do not compare computed floating-point results using exact equality when
rounding error is possible.

``` python
import math

actual = 0.1 + 0.2
expected = 0.3

print(math.isclose(actual, expected))  # True
```

For decimal arithmetic requiring exact decimal semantics:

``` python
from decimal import Decimal

total = Decimal("0.1") + Decimal("0.2")
print(total)  # 0.3
```

Construct `Decimal` from strings when decimal intent matters.
`Decimal(0.1)` imports the already-approximated binary float value.

------------------------------------------------------------------------

# Part II — Comparisons, Boolean Logic and Evaluation

## 6. Comparison operators

Comparison operators compare values and ordinarily produce a Boolean
result.

| Operator | Meaning               | Example  |
|----------|-----------------------|----------|
| `==`     | Equal                 | `5 == 5` |
| `!=`     | Not equal             | `5 != 3` |
| `<`      | Less than             | `3 < 5`  |
| `<=`     | Less than or equal    | `5 <= 5` |
| `>`      | Greater than          | `8 > 2`  |
| `>=`     | Greater than or equal | `8 >= 8` |

``` python
age = 21

print(age >= 18)  # True
print(age == 21)  # True
print(age != 30)  # True
```

Different types may or may not support ordering comparisons:

``` python
# 10 < "20"  # TypeError in Python 3
```

Equality comparisons across different types are permitted but do not
necessarily imply numeric conversion:

``` python
print(1 == True)   # True
print(1 == 1.0)    # True
print(1 == "1")    # False
```

### 6.1 Equality is not identity

`==` asks whether values compare equal. `is` asks whether two references
identify the same object.

``` python
left = [1, 2, 3]
right = [1, 2, 3]
alias = left

print(left == right)  # True
print(left is right)  # False

print(left == alias)  # True
print(left is alias)  # True
```

Use `is` for singleton checks such as `None`:

``` python
result = None

if result is None:
    print("No result")
```

Do not use `is` for ordinary string or number value comparisons.

### 6.2 Rich comparison behavior

User-defined classes can implement comparison methods:

- `__eq__()` for `==`
- `__ne__()` for `!=`
- `__lt__()` for `<`
- `__le__()` for `<=`
- `__gt__()` for `>`
- `__ge__()` for `>=`

Comparison methods should have consistent semantics. If objects are
sortable, define a meaningful ordering rather than relying on arbitrary
object identity.

------------------------------------------------------------------------

## 7. Chained comparisons

Python allows mathematical-style comparison chains.

``` python
score = 82

print(0 <= score <= 100)  # True
```

This is not simply textual shorthand for a comparison that returns a
Boolean and then compares that Boolean. Python evaluates the middle
expression only once and applies the chain semantics.

``` python
x = 15

if 10 < x < 20:
    print("x is between 10 and 20")
```

A chain such as:

``` python
a < b < c
```

is conceptually similar to:

``` python
a < b and b < c
```

with the important detail that `b` is evaluated only once.

Chained comparisons can be difficult to read when combined with
unrelated operators. Prefer explicit parentheses or separate conditions
when clarity is reduced.

------------------------------------------------------------------------

## 8. Boolean values and truthiness

Python has two Boolean singleton values:

``` python
is_active = True
has_error = False

print(type(is_active))  # <class 'bool'>
```

Many objects can be evaluated in a Boolean context. This property is
called **truthiness**.

Common false values include:

- `False`
- `None`
- Numeric zero: `0`, `0.0`, `0j`
- Empty strings: `""`
- Empty containers: `[]`, `{}`, `()`, `set()`, `range(0)`

Most other objects are truthy by default.

``` python
values = [0, "", [], None, "hello", [1]]

for value in values:
    print(repr(value), bool(value))
```

### 8.1 Custom truth-value behavior

A user-defined object can control truthiness with:

- `__bool__()`, which should return `True` or `False`.
- `__len__()`, used when `__bool__()` is absent; zero length is false
  and nonzero length is true.

``` python
class JobQueue:
    def __init__(self, jobs):
        self.jobs = list(jobs)

    def __len__(self):
        return len(self.jobs)


queue = JobQueue(["job-1"])
empty_queue = JobQueue([])

print(bool(queue))        # True
print(bool(empty_queue))  # False
```

Avoid surprising truthiness rules in domain objects. An object being
empty, missing, invalid, or unsuccessful may be different concepts in a
business domain.

------------------------------------------------------------------------

## 9. Boolean operators: `and`, `or`, and `not`

### 9.1 `and`

`and` evaluates the left operand first. If the left operand is false,
Python returns it without evaluating the right operand. Otherwise,
Python evaluates and returns the right operand.

``` python
print(True and True)    # True
print(True and False)   # False
print(False and True)   # False

print("ready" and 42)   # 42
print("" and 42)        # ''
```

### 9.2 `or`

`or` evaluates the left operand first. If it is truthy, Python returns
it without evaluating the right operand. Otherwise, Python evaluates and
returns the right operand.

``` python
print(False or True)     # True
print(True or False)     # True

print("configured" or "default")  # configured
print("" or "default")            # default
```

### 9.3 `not`

`not` converts truthiness into a Boolean result and reverses it.

``` python
print(not True)   # False
print(not False)  # True
print(not [])     # True
print(not [1])    # False
```

Unlike `and` and `or`, `not` always returns a Boolean.

### 9.4 Boolean operator truth table

| A     | B     | `A and B` | `A or B` |
|-------|-------|-----------|----------|
| False | False | False     | False    |
| False | True  | False     | True     |
| True  | False | False     | True     |
| True  | True  | True      | True     |

The table describes Boolean operands. With non-Boolean operands, `and`
and `or` return one of their operands.

------------------------------------------------------------------------

## 10. Short-circuit evaluation

Short-circuit evaluation means Python does not evaluate an operand when
the result is already determined.

``` python
def check_right():
    print("Right side evaluated")
    return True

print(False and check_right())
print(True or check_right())
```

Neither call to `check_right()` executes.

Short-circuiting is useful for guarding operations:

``` python
user = None

if user is not None and user.is_active:
    print("Active user")
```

The second condition is evaluated only when `user is not None`.

### 10.1 Guarding against empty collections

``` python
items = []

if items and items[0] == "admin":
    print("Admin item found")
```

The index expression is not evaluated when the list is empty.

### 10.2 Do not confuse short-circuiting with validation

``` python
raw_value = ""

value = raw_value or "fallback"
```

This selects the fallback for every false-like value, including `0`,
`False`, and empty containers. If only `None` means “missing,” write an
explicit `is None` test:

``` python
raw_value = 0
value = "fallback" if raw_value is None else raw_value

print(value)  # 0
```

------------------------------------------------------------------------

## 11. Membership operators: `in` and `not in`

Membership tests whether an item is contained in a container or
otherwise supported by the right-hand operand.

``` python
print("py" in "python")        # True
print(3 in [1, 2, 3])          # True
print("name" in {"name": 1})   # True: dictionary keys
print(9 not in {1, 2, 3})      # True
```

For dictionaries, membership tests keys, not values:

``` python
profile = {"name": "Asha", "role": "engineer"}

print("name" in profile)             # True
print("Asha" in profile)             # False
print("Asha" in profile.values())   # True
```

Membership performance depends on the container:

- Lists and tuples generally perform linear searches.
- Sets and dictionaries generally provide average-case constant-time
  membership.
- Strings perform substring search.

Use a set for repeated membership tests when the data model permits it:

``` python
allowed_roles = {"admin", "editor", "viewer"}

if requested_role in allowed_roles:
    print("Role accepted")
```

------------------------------------------------------------------------

## 12. Identity operators: `is` and `is not`

Identity checks whether two references point to the same object.

``` python
data = []
alias = data
copy_of_data = []

print(data is alias)        # True
print(data is copy_of_data) # False
```

The most common identity test is for `None`:

``` python
if value is None:
    ...
```

`None` is a singleton, so identity is the correct semantic test.

Avoid this:

``` python
# if value == None:
#     ...
```

Prefer `is None` because it directly tests the sentinel object and
avoids invoking custom equality behavior.

------------------------------------------------------------------------

## 13. Conditional expressions

The conditional expression selects one of two expressions.

``` python
status = "adult" if age >= 18 else "minor"
```

General syntax:

``` python
value_if_true if condition else value_if_false
```

It is an expression, so it can appear where a value is expected:

``` python
maximum = a if a > b else b
```

Avoid deeply nested conditional expressions:

``` python
# Difficult to read:
# label = "high" if score > 80 else "medium" if score > 50 else "low"
```

For multiple branches, use ordinary `if` / `elif` / `else` statements.

------------------------------------------------------------------------

## 14. Assignment expressions: `:=`

The assignment expression, also called the **walrus operator**, assigns
a value to a name and evaluates to that value.

``` python
if (length := len("Python")) > 5:
    print(length)  # 6
```

It can avoid repeating an expensive or verbose expression:

``` python
while (line := input("Command (blank to stop): ")):
    print("Received:", line)
```

Important rules:

- The target is a name, not an arbitrary assignment target.
- Parentheses are often required or strongly recommended in larger
  expressions.
- It does not replace ordinary assignment statements.
- Use it only when it improves clarity.

A common use is filtering while retaining the computed value:

``` python
numbers = [2, 5, 8, 11, 14]

squares = [
    square
    for number in numbers
    if (square := number * number) > 50
]

print(squares)  # [64, 121, 196]
```

Do not introduce assignment expressions merely to make code shorter.
Readability is the primary criterion.

------------------------------------------------------------------------

# Part III — Precedence and Associativity

## 15. Operator precedence

When an expression contains multiple operators, precedence determines
which operations bind more tightly.

``` python
result = 2 + 3 * 4
print(result)  # 14
```

Multiplication has higher precedence than addition, so Python evaluates
the expression as `2 + (3 * 4)`.

Use parentheses to communicate intent:

``` python
result = (2 + 3) * 4
print(result)  # 20
```

### 15.1 Python operator precedence table

The following table is ordered from higher precedence to lower
precedence. Operators on the same row generally share a precedence
level; associativity and special language rules still matter.

| Precedence | Operators / constructs                                                               | Notes                                                 |
|------------|--------------------------------------------------------------------------------------|-------------------------------------------------------|
| Highest    | `(expressions...)`, `[... ]`, `{...}`, attribute access, subscription, slicing, call | Primary expressions                                   |
|            | `await x`                                                                            | Await expression                                      |
|            | `**`                                                                                 | Exponentiation; right-associative                     |
|            | `+x`, `-x`, `~x`                                                                     | Unary arithmetic and bitwise operators                |
|            | `*`, `@`, `/`, `//`, `%`                                                             | Multiplicative                                        |
|            | `+`, `-`                                                                             | Additive                                              |
|            | `<<`, `>>`                                                                           | Shifts                                                |
|            | `&`                                                                                  | Bitwise AND                                           |
|            | `^`                                                                                  | Bitwise XOR                                           |
|            | `\|`                                                                                  | Bitwise OR                                            |
|            | `in`, `not in`, `is`, `is not`, `<`, `<=`, `>`, `>=`, `!=`, `==`                     | Comparisons, membership, identity; chaining supported |
|            | `not x`                                                                              | Boolean NOT                                           |
|            | `and`                                                                                | Boolean AND                                           |
|            | `or`                                                                                 | Boolean OR                                            |
|            | `x if condition else y`                                                              | Conditional expression                                |
|            | `lambda`                                                                             | Lambda expression                                     |
| Lowest     | `:=`                                                                                 | Assignment expression                                 |

For complete language-version-specific details, consult the official
Python expression reference.

### 15.2 Precedence examples

``` python
print(10 + 2 * 3)       # 16
print((10 + 2) * 3)     # 36

print(2 ** 3 * 2)       # 16
print(2 ** (3 * 2))     # 64

print(5 > 2 and 8 > 4)  # True
print(not 5 > 2)       # False
```

### 15.3 Parentheses as documentation

Even when precedence is known, parentheses can make business rules
easier to review.

Less explicit:

``` python
eligible = age >= 18 and has_id or is_verified
```

More explicit:

``` python
eligible = (age >= 18 and has_id) or is_verified
```

The second version communicates the intended grouping. If the policy is
different, parentheses make that difference visible.

------------------------------------------------------------------------

## 16. Associativity

Precedence determines which operator group binds first when operators
have different precedence. **Associativity** determines grouping when
operators at the same precedence level occur together.

### 16.1 Left associativity

Most arithmetic binary operators group from left to right.

``` python
print(20 - 5 - 3)
# Equivalent to:
print((20 - 5) - 3)  # 12
```

Division also groups from left to right:

``` python
print(100 / 10 / 2)  # 5.0
```

### 16.2 Right associativity

Exponentiation groups from right to left:

``` python
print(2 ** 3 ** 2)  # 512
```

Equivalent grouping:

``` python
print(2 ** (3 ** 2))
```

### 16.3 Associativity is not evaluation order in every sense

Associativity describes syntactic grouping. Python’s evaluation order
rules determine when subexpressions are evaluated. For ordinary
expressions, operands are evaluated from left to right, subject to
short-circuit rules and other language-defined behavior.

``` python
def mark(label, value):
    print(label)
    return value

result = mark("left", 10) + mark("right", 20)
```

The output is:

``` text
left
right
```

------------------------------------------------------------------------

# Part IV — Bitwise Programming

## 17. What is a bit?

A **bit** is a binary digit: either `0` or `1`. Computers represent
integer values using binary patterns.

Decimal 13 is binary `1101`:

\[ 13 = 8 + 4 + 1 = 2^3 + 2^2 + 2^0 \]

A fixed-width illustration using eight bits:

``` text
Decimal:  13
Binary:   00001101
Position: 76543210
```

Each bit position represents a power of two:

| Bit position | Value |
|-------------:|------:|
|            0 |     1 |
|            1 |     2 |
|            2 |     4 |
|            3 |     8 |
|            4 |    16 |
|            5 |    32 |
|            6 |    64 |
|            7 |   128 |

Python integers have arbitrary precision. The eight-bit layout is a
teaching representation, not a statement that Python integers are always
stored in eight bits.

### 17.1 Binary, octal, decimal, and hexadecimal literals

Python supports several integer literal bases:

``` python
decimal_value = 13
binary_value = 0b1101
octal_value = 0o15
hex_value = 0xD

print(decimal_value == binary_value == octal_value == hex_value)  # True
```

Prefixes:

- `0b` or `0B`: binary
- `0o` or `0O`: octal
- `0x` or `0X`: hexadecimal

Convert an integer to a textual representation:

``` python
number = 255

print(bin(number))  # 0b11111111
print(oct(number))  # 0o377
print(hex(number))  # 0xff
```

Format without the prefix:

``` python
print(format(255, "08b"))  # 11111111
print(format(255, "04x"))  # 00ff
print(format(255, "X"))    # FF
```

------------------------------------------------------------------------

## 18. Bitwise AND: `&`

Bitwise AND compares corresponding bits. A result bit is `1` only when
both input bits are `1`.

|   A |   B | A `&` B |
|----:|----:|--------:|
|   0 |   0 |       0 |
|   0 |   1 |       0 |
|   1 |   0 |       0 |
|   1 |   1 |       1 |

Example:

``` text
  12 = 1100
  10 = 1010
       ----
  8  = 1000
```

``` python
print(12 & 10)  # 8
```

### 18.1 Test whether a bit is set

To test bit position `k`, construct a mask with only that bit set:

``` python
number = 0b1101
k = 2
mask = 1 << k

is_set = (number & mask) != 0
print(is_set)  # True
```

Bit positions are counted from the right, starting at zero.

------------------------------------------------------------------------

## 19. Bitwise OR: `\|`

Bitwise OR produces `1` when either corresponding input bit is `1`.

|   A |   B | A `\|` B |
|----:|----:|--------:|
|   0 |   0 |       0 |
|   0 |   1 |       1 |
|   1 |   0 |       1 |
|   1 |   1 |       1 |

Example:

``` text
  12 = 1100
  10 = 1010
       ----
  14 = 1110
```

``` python
print(12 | 10)  # 14
```

OR is commonly used to set one or more bits without changing unrelated
bits.

``` python
permissions = 0b0100
READ = 0b0001
WRITE = 0b0010

permissions |= READ | WRITE

print(bin(permissions))  # 0b111
```

------------------------------------------------------------------------

## 20. Bitwise XOR: `^`

Bitwise XOR (exclusive OR) produces `1` when the corresponding bits
differ.

|   A |   B | A `^` B |
|----:|----:|--------:|
|   0 |   0 |       0 |
|   0 |   1 |       1 |
|   1 |   0 |       1 |
|   1 |   1 |       0 |

Example:

``` text
  12 = 1100
  10 = 1010
       ----
   6 = 0110
```

``` python
print(12 ^ 10)  # 6
```

XOR has useful properties:

- `x ^ 0 == x`
- `x ^ x == 0`
- `x ^ y == y ^ x`
- `(x ^ y) ^ z == x ^ (y ^ z)`

XOR is useful for toggling flags and comparing bit patterns. It should
not be treated as encryption by itself.

------------------------------------------------------------------------

## 21. Bitwise NOT: `~`

Bitwise NOT inverts the bits according to Python’s integer semantics.

For Python integers:

\[ x = -(x + 1) \]

Examples:

``` python
print(~0)    # -1
print(~1)    # -2
print(~5)    # -6
print(~-1)   # 0
```

Why does `~5` produce `-6` rather than a positive fixed-width bit
pattern? Python integers are arbitrary precision and use an integer
model equivalent to an unbounded signed representation for bitwise
operations.

For a fixed-width unsigned illustration, mask the result to the desired
width:

``` python
value = 0b00000101
width_mask = 0b11111111

inverted_8bit = (~value) & width_mask

print(format(inverted_8bit, "08b"))  # 11111010
```

The mask limits the visible result to eight bits.

------------------------------------------------------------------------

## 22. Left shift: `<<`

Left shift moves the binary representation to the left by a number of
bit positions. For nonnegative integers, shifting left by `n` is
equivalent to multiplying by (2^n).

``` python
print(3 << 1)  # 6
print(3 << 2)  # 12
print(5 << 3)  # 40
```

Binary illustration:

``` text
3       = 00000011
3 << 2  = 00001100  (12)
```

Use left shifts to construct bit masks:

``` python
bit_position = 5
mask = 1 << bit_position

print(bin(mask))  # 0b100000
```

A negative shift count raises `ValueError`.

------------------------------------------------------------------------

## 23. Right shift: `>>`

Right shift moves bits to the right. For nonnegative integers, it is
equivalent to floor division by a power of two.

``` python
print(20 >> 1)  # 10
print(20 >> 2)  # 5
print(19 >> 2)  # 4
```

For negative integers, Python’s right shift is arithmetic in effect and
corresponds to floor division by (2^n):

``` python
print(-7 >> 1)  # -4
print(-7 // 2)  # -4
```

Do not assume that right shift of a negative Python integer behaves like
a logical shift that fills with zero bits.

------------------------------------------------------------------------

## 24. Logical operators versus bitwise operators

This distinction is essential.

| Logical operator              | Bitwise operator | Typical use                                       |
|-------------------------------|------------------|---------------------------------------------------|
| `and`                         | `&`              | Truth-value combination vs bit-level AND          |
| `or`                          | `\|`              | Truth-value selection vs bit-level OR             |
| `not`                         | `~`              | Boolean negation vs bit inversion                 |
| No direct logical XOR keyword | `^`              | Bitwise XOR; also used by some Boolean-like types |

Example with booleans:

``` python
a = True
b = False

print(a and b)  # False
print(a & b)    # False
```

The results happen to match for these Boolean operands, but the
semantics differ. `and` short-circuits and returns an operand; `&`
invokes bitwise behavior and evaluates both operands.

``` python
def first():
    print("first called")
    return False

def second():
    print("second called")
    return True

print(first() and second())  # second() is not called
print(first() & second())    # both functions are called
```

For conditions, use `and`, `or`, and `not`. Use `&`, `\|`, `^`, and `~`
when bitwise behavior is intended.

------------------------------------------------------------------------

## 25. Bit masks

A **bit mask** is an integer pattern used to inspect or modify selected
bits.

Suppose an application stores three independent permissions:

``` python
READ    = 0b001
WRITE   = 0b010
EXECUTE = 0b100
```

Each flag occupies one bit.

### 25.1 Set a bit

Use OR:

``` python
permissions = 0
permissions |= READ

print(bin(permissions))  # 0b1
```

### 25.2 Check a bit

Use AND:

``` python
if permissions & READ:
    print("Read permission enabled")
```

For an explicit Boolean result:

``` python
has_read = (permissions & READ) != 0
```

### 25.3 Clear a bit

Invert the mask and AND it with the value:

``` python
permissions = READ | WRITE | EXECUTE
permissions &= ~WRITE

print(bin(permissions))  # 0b101
```

For a fixed-width representation, constrain the inversion to the
intended width if needed.

### 25.4 Toggle a bit

Use XOR:

``` python
permissions = READ
permissions ^= WRITE

print(bin(permissions))  # 0b11

permissions ^= WRITE
print(bin(permissions))  # 0b1
```

### 25.5 Complete flag example

``` python
READ = 1 << 0
WRITE = 1 << 1
EXECUTE = 1 << 2

permissions = 0

# Set flags
permissions |= READ
permissions |= WRITE

# Test a flag
can_read = bool(permissions & READ)
can_execute = bool(permissions & EXECUTE)

# Clear a flag
permissions &= ~WRITE

# Toggle a flag
permissions ^= EXECUTE

print("can_read:", can_read)
print("can_execute:", can_execute)
print("final:", format(permissions, "03b"))
```

Expected output:

``` text
can_read: True
can_execute: False
final: 101
```

The final state has READ and EXECUTE enabled.

------------------------------------------------------------------------

## 26. Practical bitwise patterns

### 26.1 Check whether an integer is even

The least significant bit is zero for even nonnegative integers and one
for odd nonnegative integers.

``` python
number = 42
is_even = (number & 1) == 0

print(is_even)  # True
```

The ordinary expression `number % 2 == 0` is often clearer for general
application code. Use bitwise parity checks when bit-level reasoning is
already part of the task.

### 26.2 Check whether a positive integer is a power of two

A positive power of two has exactly one set bit.

``` python
def is_power_of_two(number: int) -> bool:
    return number > 0 and (number & (number - 1)) == 0


print(is_power_of_two(1))   # True
print(is_power_of_two(16))  # True
print(is_power_of_two(18))  # False
print(is_power_of_two(0))   # False
```

The `number > 0` condition is necessary because zero would otherwise
satisfy the bit expression.

### 26.3 Extract the lowest set bit

For a positive integer:

``` python
number = 0b1011000
lowest_set_bit = number & -number

print(bin(lowest_set_bit))  # 0b1000
```

This pattern is useful in low-level algorithms and bitset processing.
Explain the representation assumptions when teaching it.

### 26.4 Count set bits

Python integers provide `int.bit_count()`:

``` python
number = 0b10110100

print(number.bit_count())  # 4
```

It counts the number of ones in the absolute value’s binary
representation.

### 26.5 Rotate bits within a fixed width

Python does not provide a built-in integer rotate operator. A rotation
must specify a width:

``` python
def rotate_left(value: int, amount: int, width: int = 8) -> int:
    if width <= 0:
        raise ValueError("width must be positive")

    mask = (1 << width) - 1
    amount %= width
    value &= mask

    return ((value << amount) | (value >> (width - amount))) & mask


print(format(rotate_left(0b10010001, 1), "08b"))
# 00100011
```

The width mask is essential: a rotation is defined over a fixed-width
bit pattern, not an unbounded integer.

### 26.6 Pack multiple small values into one integer

Packing is useful in compact protocols and storage formats. Each field
needs a defined width and position.

``` python
version = 3       # 4 bits
status = 5        # 3 bits
priority = 2      # 2 bits

packed = (version << 5) | (status << 2) | priority

print(bin(packed))
```

Unpack with shifts and masks:

``` python
decoded_version = (packed >> 5) & 0b1111
decoded_status = (packed >> 2) & 0b111
decoded_priority = packed & 0b11

print(decoded_version, decoded_status, decoded_priority)
```

Production code should validate that each input fits its assigned field
width before packing.

------------------------------------------------------------------------

# Part V — Assignment and Augmented Assignment

## 27. Assignment is a statement, not an ordinary expression

The assignment statement binds a target name to an object:

``` python
count = 10
```

Unlike languages where assignment commonly returns a value, ordinary
Python assignment is a statement and cannot be used as a general
expression:

``` python
# if count = 10:  # SyntaxError
#     ...
```

Use `:=` when assignment inside an expression is genuinely useful.

### 27.1 Multiple assignment

``` python
x, y = 10, 20
```

Python evaluates the right-hand side and unpacks values into the
targets.

### 27.2 Chained assignment

``` python
a = b = 100
```

Both names are bound to the same object. For immutable integers this is
usually harmless, but chained assignment with a mutable object can
create shared state:

``` python
first = second = []

first.append("shared")

print(second)  # ['shared']
```

For independent mutable containers, create each separately:

``` python
first = []
second = []
```

------------------------------------------------------------------------

## 28. Augmented assignment

Augmented assignment combines an operation with assignment.

``` python
count = 10
count += 5

print(count)  # 15
```

Common forms:

| Augmented form | Rough equivalent                 |
|----------------|----------------------------------|
| `x += y`       | `x = x + y`                      |
| `x -= y`       | `x = x - y`                      |
| `x *= y`       | `x = x * y`                      |
| `x /= y`       | `x = x / y`                      |
| `x //= y`      | `x = x // y`                     |
| `x %= y`       | `x = x % y`                      |
| `x **= y`      | `x = x ** y`                     |
| `x &= y`       | `x = x & y`                      |
| `x \|= y`       | `x = x \| y`                      |
| `x ^= y`       | `x = x ^ y`                      |
| `x <<= y`      | `x = x << y`                     |
| `x >>= y`      | `x = x >> y`                     |
| `x @= y`       | Matrix multiplication assignment |

The “rough equivalent” is not always behaviorally identical for mutable
objects or custom classes.

### 28.1 In-place behavior

For mutable objects, augmented assignment may update the existing object
in place.

``` python
items = [1, 2]
alias = items

items += [3]

print(items)       # [1, 2, 3]
print(alias)       # [1, 2, 3]
print(items is alias)  # True
```

For lists, `+=` commonly extends the existing list.

Compare with ordinary concatenation and rebinding:

``` python
items = [1, 2]
alias = items

items = items + [3]

print(items)       # [1, 2, 3]
print(alias)       # [1, 2]
print(items is alias)  # False
```

### 28.2 Augmented assignment is not always in-place

For immutable integers:

``` python
number = 10
alias = number

number += 5

print(number)  # 15
print(alias)   # 10
```

The integer object is immutable. The name `number` is rebound to the
result.

### 28.3 Evaluation of the target

Augmented assignment evaluates its target only once. This matters for
indexed or attribute targets with side effects.

Prefer simple targets and avoid expressions whose evaluation order is
hard to reason about.

------------------------------------------------------------------------

# Part VI — Operator Overloading and the Data Model

## 29. What is operator overloading?

Operator overloading allows a class to define how operators behave with
its objects by implementing special methods.

For example:

- `a + b` may call `a.__add__(b)`.
- `a == b` may call `a.__eq__(b)`.
- `a < b` may call `a.__lt__(b)`.
- `a & b` may call `a.__and__(b)`.

The exact dispatch process includes reflected methods and fallback
rules. The important design principle is that an overloaded operator
should have an intuitive meaning for the domain.

### 29.1 Implementing addition

``` python
class Vector2D:
    def __init__(self, x: float, y: float):
        self.x = x
        self.y = y

    def __add__(self, other):
        if not isinstance(other, Vector2D):
            return NotImplemented

        return Vector2D(self.x + other.x, self.y + other.y)

    def __repr__(self):
        return f"Vector2D({self.x}, {self.y})"


first = Vector2D(2, 3)
second = Vector2D(4, 5)

print(first + second)
# Vector2D(6, 8)
```

Return `NotImplemented` when an operand type is unsupported. This gives
Python an opportunity to try reflected dispatch or raise an appropriate
`TypeError`.

### 29.2 Reflected arithmetic methods

A class can define reflected methods for operations where it appears on
the right:

- `__radd__()`
- `__rsub__()`
- `__rmul__()`
- `__rtruediv__()`
- `__rfloordiv__()`
- `__rmod__()`
- `__rpow__()`

Example:

``` python
class Score:
    def __init__(self, value):
        self.value = value

    def __add__(self, other):
        if isinstance(other, Score):
            return Score(self.value + other.value)
        if isinstance(other, (int, float)):
            return Score(self.value + other)
        return NotImplemented

    def __radd__(self, other):
        return self.__add__(other)

    def __repr__(self):
        return f"Score({self.value})"


score = Score(10)

print(score + 5)  # Score(15)
print(5 + score)  # Score(15)
```

### 29.3 In-place special methods

Augmented assignment may use in-place methods such as:

- `__iadd__()`
- `__isub__()`
- `__imul__()`
- `__itruediv__()`
- `__iand__()`
- `__ior__()`
- `__ixor__()`

If an in-place method is unavailable or returns `NotImplemented`, Python
can fall back to ordinary binary operation behavior and assignment.

### 29.4 Comparison methods

A class can implement rich comparisons:

``` python
class Version:
    def __init__(self, major, minor):
        self.major = major
        self.minor = minor

    def __eq__(self, other):
        if not isinstance(other, Version):
            return NotImplemented
        return (self.major, self.minor) == (other.major, other.minor)

    def __lt__(self, other):
        if not isinstance(other, Version):
            return NotImplemented
        return (self.major, self.minor) < (other.major, other.minor)


v1 = Version(3, 10)
v2 = Version(3, 12)

print(v1 < v2)   # True
print(v1 == v2)  # False
```

For production value objects, consider `functools.total_ordering` or a
dataclass with `order=True` when its generated semantics match the
domain. Do not generate an ordering that is not meaningful.

------------------------------------------------------------------------

## 30. Special methods for bitwise operators

Custom classes can define bitwise behavior:

| Syntax    | Special method |
|-----------|----------------|
| `a & b`   | `__and__()`    |
| `a \| b`  | `__or__()`     |
| `a ^ b`   | `__xor__()`    |
| `~a`      | `__invert__()` |
| `a << b`  | `__lshift__()` |
| `a >> b`  | `__rshift__()` |
| `a &= b`  | `__iand__()`   |
| `a \|= b` | `__ior__()`    |
| `a ^= b`  | `__ixor__()`   |

Example: a small flag-set abstraction.

``` python
class FeatureFlags:
    BETA = 1 << 0
    EXPORT = 1 << 1
    AUDIT = 1 << 2

    def __init__(self, bits=0):
        self.bits = bits

    def __or__(self, other):
        if not isinstance(other, FeatureFlags):
            return NotImplemented
        return FeatureFlags(self.bits | other.bits)

    def has(self, flag):
        return (self.bits & flag) == flag

    def __repr__(self):
        return f"FeatureFlags({self.bits:#05b})"


current = FeatureFlags(FeatureFlags.BETA)
extra = FeatureFlags(FeatureFlags.EXPORT)

combined = current | extra

print(combined)
print(combined.has(FeatureFlags.EXPORT))  # True
```

For many real applications, `enum.IntFlag` is a better standard-library
abstraction for named bit flags.

------------------------------------------------------------------------

# Part VII — Practical Design and Common Errors

## 31. Common operator mistakes

### 31.1 Using `=` instead of `==`

``` python
# if status = "ready":  # SyntaxError
#     ...
```

Use assignment as a statement and equality in comparisons:

``` python
status = "ready"

if status == "ready":
    print("Proceed")
```

### 31.2 Confusing `and` with `&`

``` python
age = 25
has_id = True

# Correct for conditions:
if age >= 18 and has_id:
    print("Allowed")
```

Use `&` for bit patterns or APIs that explicitly define element-wise
logical operations.

### 31.3 Incorrect membership logic

This expression does not mean “value is either 2 or 5”:

``` python
# if value == 2 or 5:
#     ...
```

The literal `5` is truthy, so the condition is always true.

Correct alternatives:

``` python
if value == 2 or value == 5:
    print("Matched")

if value in (2, 5):
    print("Matched")
```

### 31.4 Misunderstanding negative floor division

``` python
print(-7 // 2)  # -4, not -3
```

Floor division rounds toward negative infinity.

### 31.5 Floating-point equality

``` python
# Fragile:
# if 0.1 + 0.2 == 0.3:
#     ...
```

Use `math.isclose()` with an appropriate tolerance for approximate
numeric comparisons.

### 31.6 Assuming `not` has the same precedence as comparisons

``` python
x = 5

print(not x == 5)  # False
```

This is interpreted as `not (x == 5)`, not `(not x) == 5`.

### 31.7 Confusing bitwise NOT with Boolean NOT

``` python
print(not 5)  # False
print(~5)     # -6
```

These operators have different purposes and semantics.

### 31.8 Forgetting bit positions start at zero

``` python
mask = 1 << 3
print(bin(mask))  # 0b1000
```

This sets the fourth bit from the right, whose position index is 3.

### 31.9 Shifting by an invalid count

A negative shift count raises `ValueError`.

``` python
# 1 << -1  # ValueError: negative shift count
```

Validate shift counts when they come from external input.

### 31.10 Assuming `+=` always creates a new object

For mutable types, augmented assignment can mutate in place. Check the
type’s semantics and document ownership when aliases may exist.

------------------------------------------------------------------------

## 32. Readability and maintainability rules

1.  Use parentheses when precedence is not immediately obvious.
2.  Prefer `and`, `or`, and `not` for ordinary conditions.
3.  Reserve bitwise operators for bit-level operations or APIs that
    explicitly require them.
4.  Use `is None` and `is not None` for `None` checks.
5.  Use `==` for value equality.
6.  Avoid relying on exact floating-point equality.
7.  Do not compress complex business rules into one long expression.
8.  Avoid chained comparisons when the operands or policy are not
    obvious.
9.  Use named constants for bit masks and flags.
10. Validate bit widths and shift counts when processing untrusted
    values.
11. Implement operator overloads only when their meaning is intuitive
    and consistent.
12. Return `NotImplemented` for unsupported operand types in binary
    special methods.
13. Document whether augmented operations mutate objects or produce new
    ones when that distinction matters.
14. Prefer standard-library abstractions such as `enum.IntFlag` over
    hand-rolled flag systems when appropriate.

------------------------------------------------------------------------

## 33. Testing operator-heavy code

Expressions can look simple while containing edge cases. Test normal
values, boundaries, invalid values, and type combinations.

### 33.1 Unit tests for a bit flag helper

``` python
def set_flag(value: int, flag: int) -> int:
    return value | flag


def clear_flag(value: int, flag: int) -> int:
    return value & ~flag


def has_flag(value: int, flag: int) -> bool:
    return (value & flag) == flag


def test_flags():
    READ = 1 << 0
    WRITE = 1 << 1

    value = set_flag(0, READ)
    assert has_flag(value, READ)
    assert not has_flag(value, WRITE)

    value = set_flag(value, WRITE)
    assert has_flag(value, READ | WRITE)

    value = clear_flag(value, WRITE)
    assert has_flag(value, READ)
    assert not has_flag(value, WRITE)
```

### 33.2 Property-oriented checks

Some operator relationships should hold across many inputs.

``` python
def verify_division_identity(a: int, b: int) -> bool:
    if b == 0:
        raise ValueError("b must not be zero")

    return a == (a // b) * b + (a % b)


for a in range(-20, 21):
    for b in range(-5, 6):
        if b != 0:
            assert verify_division_identity(a, b)
```

### 33.3 Boundary cases worth testing

- Zero and negative numbers.
- Very large integers.
- Empty containers.
- `None` and false-like values.
- Division by zero.
- Negative shift counts.
- Bit positions at the lowest and highest supported field positions.
- Values that do not fit a packed field.
- Mixed numeric types.
- Custom objects with unsupported operand types.
- Aliases to mutable objects used with augmented assignment.

------------------------------------------------------------------------

# Part VIII — Practical Labs

## Lab 1 — Arithmetic operator explorer

**Objective:** Practice all arithmetic operators and inspect result
types.

Requirements:

1.  Read two numbers from the user.
2.  Convert them to numeric types.
3.  Display addition, subtraction, multiplication, true division, floor
    division, and modulo.
4.  Handle division by zero.
5.  Display each result’s type.

Starter:

``` python
first = float(input("First number: "))
second = float(input("Second number: "))

print("Addition:", first + second)
print("Subtraction:", first - second)
print("Multiplication:", first * second)

if second != 0:
    print("True division:", first / second)
    print("Floor division:", first // second)
    print("Modulo:", first % second)
else:
    print("Division operations are undefined for a zero divisor.")
```

Extension: Compare the output for integer inputs converted to `int`
versus `float`.

## Lab 2 — Quotient and remainder calculator

**Objective:** Apply the relationship between `//` and `%`.

Requirements:

1.  Accept a nonnegative item count.
2.  Accept a positive group size.
3.  Calculate complete groups and remaining items.
4.  Verify the reconstruction identity.
5.  Reject invalid input.

Expected property:

``` python
items == (items // group_size) * group_size + (items % group_size)
```

## Lab 3 — Eligibility expression

**Objective:** Combine comparisons and Boolean operators.

A customer is eligible if:

- They are at least 18 years old, and
- They have a verified account or a valid invitation.

Implement the rule using parentheses. Add tests for each boundary and
branch.

## Lab 4 — Truthiness inspector

**Objective:** Observe truth values for different objects.

Inspect:

``` python
samples = [
    False, True, None,
    0, 1, 0.0, -1,
    "", "Python",
    [], [0],
    {}, {"x": 1},
    (), (0,),
    set(), {0},
]
```

Print each value with `repr()` and `bool()`.

Extension: Create a class with `__len__()` and another with
`__bool__()`.

## Lab 5 — Short-circuit execution tracer

**Objective:** Prove which expressions are evaluated.

Create functions that print their names before returning values. Test:

- `False and function()`
- `True and function()`
- `True or function()`
- `False or function()`

Explain each output.

## Lab 6 — Precedence visualizer

**Objective:** Understand grouping.

For each expression, predict the result before running it:

``` python
a = 2 + 3 * 4
b = (2 + 3) * 4
c = 2 ** 3 ** 2
d = -2 ** 2
e = (-2) ** 2
f = 10 - 4 - 2
```

Write the fully parenthesized equivalent of each expression.

## Lab 7 — Number base converter

**Objective:** Convert integers between binary, octal, decimal, and
hexadecimal.

Requirements:

1.  Accept an integer.
2.  Display `bin()`, `oct()`, and `hex()`.
3.  Display fixed-width binary using `format()`.
4.  Explain why a negative integer’s formatted binary representation
    needs a width or explicit representation convention.

## Lab 8 — Permission bit flags

**Objective:** Implement set, clear, toggle, and test operations.

Define `READ`, `WRITE`, and `EXECUTE` flags. Implement functions:

``` python
def enable_flag(value, flag):
    ...

def disable_flag(value, flag):
    ...

def toggle_flag(value, flag):
    ...

def has_flag(value, flag):
    ...
```

Test every operation and ensure unrelated flags remain unchanged.

## Lab 9 — Bit field packer

**Objective:** Pack and unpack multiple values.

Create a format containing:

- 4-bit version
- 3-bit status
- 5-bit category

Requirements:

1.  Validate each field’s range.
2.  Pack the fields into an integer.
3.  Unpack them.
4.  Verify round-trip equality.
5.  Reject negative and out-of-range field values.

## Lab 10 — Power-of-two detector

**Objective:** Use bitwise properties.

Implement:

``` python
def is_power_of_two(number):
    ...
```

Test zero, one, negative values, powers of two, and nearby non-powers.

Explain why `n & (n - 1)` removes the lowest set bit for positive
integers.

## Lab 11 — Fixed-width bit rotation

**Objective:** Work with explicit-width integer representations.

Implement left and right rotation for an 8-bit value. Test rotations by:

- 0 positions
- 1 position
- 7 positions
- 8 positions
- More than 8 positions

Explain why the shift amount is reduced modulo the width.

## Lab 12 — Custom vector arithmetic

**Objective:** Implement operator overloading.

Create a `Vector2D` class supporting:

- Addition
- Subtraction
- Equality
- Scalar multiplication
- Useful representation with `__repr__()`

Return `NotImplemented` for unsupported operand types. Add tests for
valid and invalid combinations.

## Lab 13 — Expression-based discount engine

**Objective:** Build readable business rules.

Rules:

- Premium members receive a 15% discount.
- Other members receive 5%.
- Orders above a threshold receive an additional fixed discount.
- Discounts cannot reduce the final price below zero.

Use named intermediate variables rather than one complicated expression.
Test boundary amounts and membership types.

## Lab 14 — Floating-point tolerance tester

**Objective:** Compare approximate numeric values safely.

Use `math.isclose()` to compare:

- `0.1 + 0.2` with `0.3`
- Two computed percentages
- Values with different absolute and relative tolerances

Explain why the tolerance must reflect the scale and requirements of the
problem.

## Lab 15 — Operator behavior test suite

**Objective:** Write tests for a small module containing arithmetic
helpers and bit flag functions.

Include:

- Typical cases
- Boundary cases
- Invalid inputs
- Negative integers
- Very large integers
- Aliasing behavior
- Custom operator behavior

Use `pytest` or Python’s built-in `unittest`.

------------------------------------------------------------------------

# Part IX — Review and Assessment

## 34. Conceptual review questions

Answer in your own words. Use examples where appropriate.

1.  What is an operator?
2.  What are operands?
3.  What is the difference between an expression and a statement?
4.  Why can the `+` operator behave differently for integers and
    strings?
5.  What is the difference between `/` and `//`?
6.  Why does `-7 // 2` evaluate to `-4`?
7.  How are `//` and `%` mathematically related?
8.  What does the `%` operator return for negative operands?
9.  What is the difference between `*` on integers and `*` on lists?
10. Why can list repetition create shared nested objects?
11. What is exponentiation associativity?
12. Why does `-2 ** 2` evaluate differently from `(-2) ** 2`?
13. What does the `@` operator represent?
14. Why can `0.1 + 0.2` differ from `0.3`?
15. When should `Decimal` be preferred over `float`?
16. What is the difference between `==` and `is`?
17. Why should `is None` be preferred for a `None` check?
18. What are chained comparisons?
19. Does Python evaluate the middle expression in a comparison chain
    more than once?
20. What is truthiness?
21. Name five false-like values in Python.
22. How can a custom class control its truth value?
23. What does `and` return when its left operand is false?
24. What does `or` return when its left operand is true?
25. What is short-circuit evaluation?
26. Why is short-circuiting useful for guarding an indexed access?
27. Why do `and` and `or` not always return Boolean objects?
28. How does dictionary membership work?
29. What is the difference between `not` and `~`?
30. What does a conditional expression do?
31. What does the walrus operator `:=` do?
32. What is operator precedence?
33. What is associativity?
34. Why are parentheses valuable even when precedence is known?
35. What is a bit?
36. How do binary and hexadecimal representations relate?
37. What does bitwise AND do?
38. What does bitwise OR do?
39. What does bitwise XOR do?
40. Why does `~5` evaluate to `-6` in Python?
41. What is the relationship between left shift and multiplication by
    powers of two for nonnegative integers?
42. What is the relationship between right shift and floor division for
    nonnegative integers?
43. Why is right shift of negative Python integers not a zero-filling
    logical shift?
44. What is a bit mask?
45. How can you test whether a bit is set?
46. How can you set, clear, and toggle a bit?
47. Why must a bit rotation specify a width?
48. What is the difference between logical and bitwise operators?
49. What is augmented assignment?
50. Why is `x += y` not always equivalent in behavior to `x = x + y`?
51. What is operator overloading?
52. What does returning `NotImplemented` communicate?
53. Name special methods for addition, equality, and bitwise AND.
54. When should a class implement reflected arithmetic methods?
55. Why should operator-heavy code have boundary tests?

## 35. Output prediction questions

Predict the exact output before running each snippet.

### Question 1

``` python
print(17 / 5)
print(17 // 5)
print(17 % 5)
```

### Question 2

``` python
print(-7 // 3)
print(-7 % 3)
print(7 // -3)
print(7 % -3)
```

### Question 3

``` python
print(2 ** 3 ** 2)
print(-2 ** 2)
print((-2) ** 2)
```

### Question 4

``` python
print(1 == True)
print(1 is True)
print(0 == False)
```

### Question 5

``` python
print("" or "fallback")
print("ready" and 100)
print([] and "next")
print([1] and "next")
```

### Question 6

``` python
def show():
    print("called")
    return True

print(False and show())
print(True or show())
```

### Question 7

``` python
x = 5
print(not x == 5)
print(~x)
print(x & 3)
print(x | 2)
print(x ^ 3)
```

### Question 8

``` python
number = 0b101101
print(number >> 2)
print(number << 1)
print(number.bit_count())
```

### Question 9

``` python
first = [[1], [2]]
second = first
first += [[3]]
print(second)
print(first is second)
```

### Question 10

``` python
first = [[1], [2]]
second = first
first = first + [[3]]
print(second)
print(first)
print(first is second)
```

### Question 11

``` python
print(3 < 5 < 7)
print(3 < 5 > 7)
print(3 == 3.0 == True)
```

### Question 12

``` python
mask = 0b0010
mask |= 0b1000
mask ^= 0b0010
mask &= ~0b1000
print(bin(mask))
```

## 36. Debugging exercises

Each snippet contains a bug, a misleading assumption, or a design
problem. Identify and correct it.

### Exercise 1 — Incorrect alternative check

``` python
choice = "B"

if choice == "A" or "B":
    print("Accepted")
```

### Exercise 2 — Wrong operator for a condition

``` python
age = 20
has_permission = True

if age >= 18 & has_permission:
    print("Allowed")
```

### Exercise 3 — Incorrect floor division expectation

``` python
result = -9 // 2
assert result == -4
```

Explain whether the assertion is correct and why.

### Exercise 4 — Float equality

``` python
total = 0.1 + 0.2

if total == 0.3:
    print("Exact match")
else:
    print("No match")
```

Rewrite the comparison appropriately.

### Exercise 5 — Incorrect identity comparison

``` python
name = "Python"

if name is "Python":
    print("Matched")
```

Explain the issue and correct it.

### Exercise 6 — Unsafe indexing

``` python
items = []

if items[0] == "admin" and items:
    print("Admin")
```

Reorder or redesign the condition safely.

### Exercise 7 — Wrong bit test

``` python
number = 0b1010
bit_position = 1

if number & bit_position:
    print("Bit is set")
```

Construct the correct mask for the requested bit position.

### Exercise 8 — Clearing a bit incorrectly

``` python
value = 0b1111
value &= 0b0010

print(bin(value))
```

This retains only the selected bit instead of clearing it. Correct the
operation.

### Exercise 9 — Incorrect power-of-two function

``` python
def is_power_of_two(n):
    return (n & (n - 1)) == 0
```

Fix the zero and negative input behavior.

### Exercise 10 — Shared list mutation

``` python
matrix = [[0] * 3] * 4
matrix[0][0] = 1
```

Create four independent rows.

## 37. Programming challenges

Complete these without copying a solution from the chapter.

1.  **Advanced calculator:** Implement arithmetic operations with input
    validation, clear error handling, and a command loop.
2.  **Number decomposition:** Given a positive integer, calculate
    quotient and remainder for several divisors and explain each result.
3.  **Range validator:** Validate a value against inclusive and
    exclusive lower and upper bounds using chained comparisons.
4.  **Access policy engine:** Implement a readable rule combining age,
    verification, role, and account status.
5.  **Truthiness-aware configuration:** Merge configuration defaults
    while distinguishing missing values (`None`) from valid false-like
    values such as `0`, `False`, and `""`.
6.  **Binary inspector:** Display each set bit’s position and decimal
    weight for an integer.
7.  **Permission manager:** Implement a reusable permission system using
    named bit flags.
8.  **Feature registry:** Store feature states in an integer and support
    enable, disable, toggle, and query operations.
9.  **Bit field protocol:** Pack and unpack a structured integer header
    with validated field widths.
10. **Fixed-width complement:** Implement an `invert_bits(value, width)`
    function that returns the width-limited complement.
11. **Rotate and reverse:** Implement fixed-width left rotation, right
    rotation, and bit reversal.
12. **Power-of-two utilities:** Implement power-of-two validation and
    the next power of two for positive inputs.
13. **Vector class:** Build a two-dimensional vector with addition,
    subtraction, scalar multiplication, equality, and magnitude.
14. **Money value object:** Design a money class using `Decimal`, with
    safe addition, subtraction, equality, and currency validation.
15. **Expression test suite:** Build parameterized tests covering
    arithmetic, comparisons, truthiness, bitwise operations, and edge
    cases.

------------------------------------------------------------------------

# Part X — Professional Engineering Notes

## 38. Choosing the right numeric representation

Choose a numeric type based on the problem’s semantics:

| Requirement                                          | Suitable representation |
|------------------------------------------------------|-------------------------|
| General whole-number counts                          | `int`                   |
| Scientific measurements and approximate calculations | `float`                 |
| Exact decimal monetary arithmetic                    | `decimal.Decimal`       |
| Rational fractions                                   | `fractions.Fraction`    |
| Complex-valued mathematics                           | `complex`               |
| Named bit flags                                      | `enum.IntFlag`          |
| Fixed-width byte sequences                           | `bytes` or `bytearray`  |

No single numeric type is ideal for every calculation. Make precision,
range, and rounding requirements explicit.

## 39. Bitwise programming and portability

Python’s integer bitwise operations work with arbitrary-precision
integers. This differs from fixed-width integer types in languages such
as C, C++, or Java.

When interoperating with binary protocols, hardware registers, files, or
network formats:

1.  Define the width of every field.
2.  Define byte order (endianness) separately from bit numbering.
3.  Mask values to the required width.
4.  Validate values before packing.
5.  Test boundary values.
6.  Use `int.to_bytes()` and `int.from_bytes()` when converting between
    integers and byte sequences.
7.  Do not assume Python’s `~x` is a fixed-width complement without
    applying a width mask.

Example:

``` python
value = 0x1234

encoded = value.to_bytes(2, byteorder="big")
decoded = int.from_bytes(encoded, byteorder="big")

print(encoded)  # b'\\x12\\x34'
print(decoded)  # 4660
```

## 40. Security considerations

Bitwise operations are useful for flags and binary formats, but they do
not automatically make data secure.

- XOR with a fixed key is not secure encryption.
- Bit packing is not a substitute for input validation.
- Do not trust external values to fit a bit field.
- Avoid leaking secrets through error messages or debug output.
- Use established cryptographic libraries and protocols rather than
  designing cryptography from bitwise primitives.
- Validate permissions on the server side; hiding a UI option is not
  authorization.

## 41. Performance considerations

For built-in integers, bitwise operations are efficient, but performance
should be measured in the context of the complete application.

- Prefer clear expressions over clever micro-optimizations.
- Use sets and dictionaries for repeated membership checks when
  appropriate.
- Avoid building huge intermediate lists when an iterator or generator
  is more suitable.
- Profile real workloads before optimizing.
- Use vectorized numerical libraries for large array computations rather
  than Python-level loops when appropriate.
- Remember that Python integers can grow to arbitrary precision, so
  operation cost can increase with operand size.

------------------------------------------------------------------------

## 42. Chapter summary

Operators provide the syntax through which Python expressions perform
calculations, comparisons, logical decisions, membership tests, identity
checks, and bit-level transformations.

Arithmetic operators have distinct semantics: `/` performs true
division, `//` floors the quotient toward negative infinity, `%` returns
the corresponding remainder, and `**` performs right-associative
exponentiation. Floating-point values are approximate, so
tolerance-based comparison or decimal arithmetic may be required.

Comparison operators usually produce Boolean values, while `and` and
`or` short-circuit and return one of their operands. Truthiness allows
many objects to participate in conditions. Use `is` for identity and
singleton checks such as `None`, and use `==` for value equality.

Operator precedence and associativity determine expression grouping.
Parentheses make intent explicit and reduce maintenance risk. The
assignment expression `:=` can bind a name while producing a value, but
it should be used selectively.

Bitwise operators manipulate integer bit patterns. AND tests bits, OR
sets bits, XOR toggles bits, NOT inverts according to Python’s integer
semantics, and shifts move bit positions. Masks provide a systematic way
to manage flags and compact fields. Fixed-width operations must
explicitly define and enforce a width.

Augmented assignment may mutate mutable objects in place or rebind names
for immutable values. Operator overloading connects syntax to special
methods in Python’s data model. Implement it only when the behavior is
intuitive, consistent, and tested.

The central engineering discipline is to choose operators according to
their exact semantics, make expression grouping readable, define numeric
assumptions, and test edge cases.

------------------------------------------------------------------------

## 43. Further reading

Use the official documentation as the authoritative reference.

- Expressions and operator precedence:
  https://docs.python.org/3/reference/expressions.html
- Operator precedence table:
  https://docs.python.org/3/reference/expressions.html#operator-precedence
- Numeric types:
  https://docs.python.org/3/library/stdtypes.html#numeric-types-int-float-complex
- Boolean operations:
  https://docs.python.org/3/library/stdtypes.html#boolean-operations-and-or-not
- Comparisons:
  https://docs.python.org/3/reference/expressions.html#comparisons
- Bitwise operations:
  https://docs.python.org/3/reference/expressions.html#binary-bitwise-operations
- Assignment expressions:
  https://docs.python.org/3/reference/expressions.html#assignment-expressions
- Data model and special methods:
  https://docs.python.org/3/reference/datamodel.html
- `decimal`: https://docs.python.org/3/library/decimal.html
- `fractions`: https://docs.python.org/3/library/fractions.html
- `enum.IntFlag`:
  https://docs.python.org/3/library/enum.html#enum.IntFlag
- `math.isclose()`:
  https://docs.python.org/3/library/math.html#math.isclose

------------------------------------------------------------------------

**End of Chapter 04**
