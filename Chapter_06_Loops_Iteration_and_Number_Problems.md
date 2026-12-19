# Chapter 06 --- Loops, Iteration and Number Problems

------------------------------------------------------------------------

## Chapter learning objectives

After completing this chapter, you will be able to:

1.  Explain why loops are essential and distinguish iteration from
    recursion.
2.  Use `while` and `for` loops correctly.
3.  Understand iterable objects, iterators, and the iteration protocol.
4.  Control loop execution with `break`, `continue`, and `pass`.
5.  Use `range()` precisely, including start, stop, and step.
6.  Traverse strings, lists, tuples, dictionaries, sets, files, and
    nested data.
7.  Use `enumerate()`, `zip()`, and other iteration utilities
    effectively.
8.  Understand nested loops, loop invariants, and common complexity
    patterns.
9.  Avoid infinite loops and mutation-during-iteration bugs.
10. Solve number problems using digit extraction, divisibility, factors,
    primes, and arithmetic algorithms.
11. Write reusable, tested functions for numerical problems.
12. Analyze the time and space complexity of loop-based solutions.

## 1. Introduction: why loops are necessary

A loop executes a block of code repeatedly. Without loops, a program
would need repeated statements for repetitive work.

For example, printing the numbers from 1 to 5 without a loop requires
five print statements:

``` python
print(1)
print(2)
print(3)
print(4)
print(5)
```

A loop expresses the repetition once:

``` python
for number in range(1, 6):
    print(number)
```

Loops are used for:

-   Processing every item in a collection.
-   Reading records from files or databases.
-   Repeating a task until a condition is satisfied.
-   Validating user input.
-   Searching and sorting data.
-   Running simulations.
-   Performing mathematical calculations.
-   Implementing algorithms such as prime testing, binary search, and
    numerical approximations.

A loop is not merely a shortcut for repeated code. It is a fundamental
control-flow structure.

## 2. Iteration fundamentals

### 2.1 What is iteration?

**Iteration** is the process of repeatedly obtaining or processing
elements from a source, or repeatedly executing a block of statements.

A loop usually has four conceptual parts:

1.  **Initialization:** establish the initial state.
2.  **Continuation condition or next-item request:** determine whether
    another iteration should occur.
3.  **Loop body:** perform the work for the current iteration.
4.  **Progress/update:** move toward completion.

Example:

``` python
counter = 1                 # Initialization

while counter <= 5:         # Continuation condition
    print(counter)          # Loop body
    counter += 1            # Progress/update
```

If the update is omitted, the condition may remain true forever.

### 2.2 Iteration versus repetition

These terms are related but not identical:

-   Repetition describes executing instructions more than once.
-   Iteration commonly describes each pass through a loop or traversal
    of an iterable.

For a loop that executes five times, there are five iterations.

### 2.3 Iteration versus recursion

Iteration uses loops. Recursion solves a problem by a function calling
itself.

Iterative factorial:

``` python
def factorial_iterative(n):
    if n < 0:
        raise ValueError("n must be non-negative")

    result = 1
    for number in range(2, n + 1):
        result *= number

    return result
```

Recursive factorial:

``` python
def factorial_recursive(n):
    if n < 0:
        raise ValueError("n must be non-negative")
    if n in (0, 1):
        return 1

    return n * factorial_recursive(n - 1)
```

  -----------------------------------------------------------------------
  Aspect                  Iteration               Recursion
  ----------------------- ----------------------- -----------------------
  Main mechanism          Loop                    Function calls itself

  State                   Usually explicit        Often represented by
                          variables               call frames

  Termination             Loop condition or       Base case
                          iterator exhaustion     

  Memory                  Often constant          Uses call stack frames
                          auxiliary space         

  Typical risk            Infinite loop           Missing base case or
                                                  recursion-depth error

  Common use              Traversal, counting,    Trees,
                          repeated processing     divide-and-conquer,
                                                  recursive definitions
  -----------------------------------------------------------------------

Neither approach is universally superior. Choose the one that makes the
algorithm easiest to understand and maintain. Python does not optimize
tail recursion, so deep recursion can raise `RecursionError`.

------------------------------------------------------------------------

## 3. The `while` loop

A `while` loop repeats its suite while its condition is truthy.

### 3.1 Syntax

``` python
while condition:
    statement_1
    statement_2
```

Execution sequence:

1.  Evaluate the condition.
2.  If it is false, skip the body and continue after the loop.
3.  If it is true, execute the body.
4.  Return to step 1.

Example:

``` python
count = 1

while count <= 5:
    print(count)
    count += 1
```

Output:

``` text
1
2
3
4
5
```

### 3.2 Why the update matters

This loop terminates because `count` increases on every pass:

``` python
count = 1

while count <= 5:
    print(count)
    count += 1
```

This loop does not terminate under normal circumstances:

``` python
count = 1

while count <= 5:
    print(count)
    # Missing update: count remains 1
```

The condition remains true. This is an **infinite loop**.

### 3.3 A condition can become false before the first iteration

``` python
temperature = -5

while temperature > 0:
    print("Above freezing")
```

The body executes zero times because the condition is false initially.

### 3.4 Sentinel-controlled loops

A sentinel is a special input value that signals the end of input.

``` python
while True:
    command = input("Enter command (quit to stop): ").strip().lower()

    if command == "quit":
        break

    print("Processing:", command)
```

This is useful when the number of inputs is not known in advance.

### 3.5 Input validation with `while`

``` python
while True:
    raw_value = input("Enter an integer from 1 to 10: ")

    try:
        value = int(raw_value)
    except ValueError:
        print("Please enter a whole number.")
        continue

    if 1 <= value <= 10:
        break

    print("The value must be between 1 and 10.")

print("Accepted:", value)
```

The loop continues until valid input is received.

### 3.6 The `while-else` construct

Python permits an `else` suite on a `while` loop:

``` python
count = 1

while count <= 3:
    print(count)
    count += 1
else:
    print("Loop completed normally")
```

The loop's `else` suite runs when the loop terminates because its
condition becomes false. It does **not** run if the loop exits through
`break`.

``` python
number = 1

while number <= 5:
    if number == 3:
        break
    print(number)
    number += 1
else:
    print("Completed without break")
```

The `else` suite is skipped here.

Use loop `else` when it communicates a meaningful "no early termination
occurred" condition. Avoid it if it makes control flow harder to follow.

------------------------------------------------------------------------

## 4. The `for` loop

A `for` loop iterates over the items produced by an iterable.

### 4.1 Syntax

``` python
for variable in iterable:
    statements
```

Example:

``` python
languages = ["Python", "Java", "Rust"]

for language in languages:
    print(language)
```

Python obtains each item in sequence and assigns it to `language` before
executing the body.

### 4.2 How a `for` loop works conceptually

A `for` loop uses the iteration protocol:

1.  Obtain an iterator from the iterable.
2.  Request the next item.
3.  Assign that item to the loop target.
4.  Execute the loop body.
5.  Request another item.
6.  Stop when the iterator raises `StopIteration`.

The language handles this protocol automatically.

A simplified conceptual equivalent is:

``` python
iterator = iter(languages)

while True:
    try:
        language = next(iterator)
    except StopIteration:
        break

    print(language)
```

This is a conceptual illustration of the protocol, not a recommendation
to replace ordinary `for` loops with manual iterator handling.

### 4.3 Iterating over strings

``` python
word = "Python"

for character in word:
    print(character)
```

A string is iterable and yields its characters.

### 4.4 Iterating over tuples and lists

``` python
coordinates = (10, 20, 30)

for coordinate in coordinates:
    print(coordinate)
```

``` python
scores = [82, 91, 76, 88]

for score in scores:
    print(score)
```

### 4.5 Iterating over dictionaries

A dictionary iterates over its keys by default:

``` python
student = {
    "name": "Ada",
    "age": 25,
    "grade": "A"
}

for key in student:
    print(key)
```

Use the appropriate dictionary view:

``` python
for key in student.keys():
    print(key)

for value in student.values():
    print(value)

for key, value in student.items():
    print(key, value)
```

`student.keys()` is often unnecessary when iterating over keys because
`for key in student:` already does that.

### 4.6 Iterating over sets

``` python
skills = {"Python", "SQL", "Linux"}

for skill in skills:
    print(skill)
```

A set is unordered in the sense that it does not provide a positional
indexing contract. Do not rely on a particular iteration order. If a
stable presentation order is required, use `sorted(skills)`.

------------------------------------------------------------------------

## 5. The `range()` function

`range()` represents an immutable arithmetic progression of integers. It
is commonly used to control the number of loop iterations.

### 5.1 Forms of `range()`

  -----------------------------------------------------------------------
  Form                                Generated values
  ----------------------------------- -----------------------------------
  `range(stop)`                       `0` through `stop - 1`

  `range(start, stop)`                `start` through `stop - 1`

  `range(start, stop, step)`          Values from `start`, advancing by
                                      `step`, stopping before `stop`
  -----------------------------------------------------------------------

Examples:

``` python
for number in range(5):
    print(number)
# 0, 1, 2, 3, 4

for number in range(2, 6):
    print(number)
# 2, 3, 4, 5

for number in range(2, 11, 2):
    print(number)
# 2, 4, 6, 8, 10
```

The `stop` value is exclusive.

### 5.2 Counting backward

A negative step counts downward:

``` python
for number in range(5, 0, -1):
    print(number)
```

Output:

``` text
5
4
3
2
1
```

A negative step is required when the start is greater than the stop and
you want a descending sequence.

### 5.3 Step cannot be zero

``` python
# Raises ValueError:
# range(1, 10, 0)
```

The step determines progress and must not be zero.

### 5.4 `range()` is not a list

``` python
numbers = range(1, 6)

print(numbers)         # range(1, 6)
print(list(numbers))   # [1, 2, 3, 4, 5]
print(len(numbers))    # 5
```

A range object represents the sequence compactly. It does not need to
store every generated integer as a list would.

### 5.5 Common off-by-one errors

Incorrect when you want 1 through 10:

``` python
for number in range(1, 10):
    print(number)  # Stops at 9
```

Correct:

``` python
for number in range(1, 11):
    print(number)
```

Always translate the requirement into the inclusive or exclusive
endpoint carefully.

------------------------------------------------------------------------

## 6. Iterables, iterators, and the iteration protocol

These concepts are central to Python and will be used throughout the
language.

### 6.1 Iterable

An **iterable** is an object from which an iterator can be obtained
using `iter()`.

Common iterables include:

-   `list`
-   `tuple`
-   `str`
-   `dict`
-   `set`
-   `range`
-   File objects
-   Generator objects

``` python
values = [10, 20, 30]

iterator = iter(values)
print(iterator)
```

### 6.2 Iterator

An **iterator** is an object that produces values one at a time. It
supports:

-   `__iter__()`, which returns the iterator itself.
-   `__next__()`, which returns the next item or raises `StopIteration`
    when exhausted.

The built-in `next()` function calls the iterator's next-item operation.

``` python
values = [10, 20, 30]
iterator = iter(values)

print(next(iterator))  # 10
print(next(iterator))  # 20
print(next(iterator))  # 30
```

The next request raises `StopIteration`:

``` python
# next(iterator)  # Raises StopIteration
```

You can provide a default value:

``` python
iterator = iter([10])

print(next(iterator, "finished"))  # 10
print(next(iterator, "finished"))  # finished
```

### 6.3 Iterable versus iterator

  -----------------------------------------------------------------------
  Property                Iterable                Iterator
  ----------------------- ----------------------- -----------------------
  Purpose                 Provides an iterator    Produces successive
                                                  items

  `iter(obj)`             Returns an iterator     Usually returns itself

  `next(obj)`             Not necessarily         Supported
                          supported               

  Reusability             Often can create a      Usually consumed as it
                          fresh iterator          advances

  Example                 A list                  An iterator created
                                                  from that list
  -----------------------------------------------------------------------

A list is reusable:

``` python
numbers = [1, 2, 3]

for number in numbers:
    print(number)

for number in numbers:
    print(number)  # A fresh traversal is possible
```

A list iterator is stateful and becomes exhausted:

``` python
iterator = iter([1, 2, 3])

print(list(iterator))  # [1, 2, 3]
print(list(iterator))  # []
```

### 6.4 Build a custom iterator

``` python
class Countdown:
    def __init__(self, start):
        self.current = start

    def __iter__(self):
        return self

    def __next__(self):
        if self.current < 0:
            raise StopIteration

        value = self.current
        self.current -= 1
        return value


for number in Countdown(3):
    print(number)
```

Output:

``` text
3
2
1
0
```

This class is both an iterable and its own iterator. Because it stores
iteration state in the instance, a second traversal of the same instance
will not restart it.

### 6.5 Why iteration matters

The iteration protocol makes `for` loops work consistently across
built-in collections, files, generators, and custom objects. It also
enables lazy data processing: values can be produced only when requested
instead of being materialized all at once.

Generators and generator expressions are covered in greater depth in the
chapter on iterators and generators.

------------------------------------------------------------------------

## 7. Loop control statements

Python provides three statements that affect loop execution: `break`,
`continue`, and `pass`.

### 7.1 `break`

`break` immediately terminates the nearest enclosing loop.

``` python
for number in range(1, 10):
    if number == 5:
        break

    print(number)
```

Output:

``` text
1
2
3
4
```

Typical uses:

-   Stop a search when the target is found.
-   Exit a menu when the user selects quit.
-   Stop processing when a termination condition is reached.

### 7.2 `continue`

`continue` skips the remainder of the current iteration and proceeds to
the next iteration.

``` python
for number in range(1, 6):
    if number == 3:
        continue

    print(number)
```

Output:

``` text
1
2
4
5
```

With a `while` loop, ensure that the update still occurs on every path.
Otherwise, `continue` may accidentally create an infinite loop.

Incorrect:

``` python
counter = 0

while counter < 5:
    if counter == 2:
        continue  # counter never changes; loop never progresses

    counter += 1
```

Correct:

``` python
counter = 0

while counter < 5:
    current = counter
    counter += 1

    if current == 2:
        continue

    print(current)
```

### 7.3 `pass`

`pass` is a null operation. It does not skip an iteration or terminate a
loop.

``` python
for number in range(3):
    pass
```

It is useful as a placeholder when Python syntax requires a suite.

### 7.4 Comparing loop-control statements

  Statement    Effect
  ------------ -------------------------------------------
  `break`      Exits the nearest enclosing loop
  `continue`   Skips the rest of the current iteration
  `pass`       Does nothing; execution proceeds normally

### 7.5 `break` in nested loops

`break` exits only the nearest enclosing loop:

``` python
for row in range(3):
    for column in range(3):
        if column == 1:
            break

        print(row, column)
```

The outer loop continues after the inner loop breaks.

To stop multiple nested loops, use a function with `return`, a clearly
named flag, or another explicit design. Do not rely on confusing
control-flow tricks.

------------------------------------------------------------------------

## 8. Loop `else` clauses

Both `for` and `while` can have an `else` suite.

The `else` suite runs when the loop finishes normally, including when a
`for` iterator is exhausted. It is skipped when the loop is terminated
by `break`.

### 8.1 Search example

``` python
numbers = [4, 8, 12, 16]
target = 10

for number in numbers:
    if number == target:
        print("Found")
        break
else:
    print("Not found")
```

Since the target is absent, the loop exhausts normally and the `else`
suite runs.

### 8.2 Prime-checking example

``` python
number = 29

if number < 2:
    print("Not prime")
else:
    for divisor in range(2, int(number ** 0.5) + 1):
        if number % divisor == 0:
            print("Not prime")
            break
    else:
        print("Prime")
```

The `else` belongs to the `for`, not the inner `if`. It executes only if
no divisor caused a `break`.

------------------------------------------------------------------------

## 9. Useful iteration tools

Python's built-ins make loops clearer and reduce manual index
management.

### 9.1 `enumerate()`

Use `enumerate()` when both the index and value are needed.

``` python
languages = ["Python", "Java", "Rust"]

for index, language in enumerate(languages):
    print(index, language)
```

Start indexing from a different value:

``` python
for position, language in enumerate(languages, start=1):
    print(position, language)
```

Prefer this over manually maintaining a counter when traversing an
iterable.

### 9.2 `zip()`

`zip()` combines corresponding elements from multiple iterables.

``` python
names = ["Ada", "Grace", "Linus"]
scores = [95, 91, 89]

for name, score in zip(names, scores):
    print(name, score)
```

By default, `zip()` stops when the shortest iterable is exhausted.

In Python 3.10+, use `strict=True` when unequal lengths should be
treated as an error:

``` python
for name, score in zip(names, scores, strict=True):
    print(name, score)
```

If lengths differ, strict zip raises `ValueError`.

### 9.3 `reversed()`

``` python
numbers = [1, 2, 3, 4]

for number in reversed(numbers):
    print(number)
```

`reversed()` requests reverse iteration from a reversible object. It
does not necessarily create a reversed copy.

### 9.4 `sorted()`

``` python
scores = [70, 95, 82, 60]

for score in sorted(scores):
    print(score)
```

`sorted()` returns a new sorted list. It is useful when a deterministic
order is required.

### 9.5 `any()` and `all()`

These functions consume an iterable and test its elements.

``` python
scores = [70, 85, 92]

print(any(score >= 90 for score in scores))  # True
print(all(score >= 40 for score in scores))  # True
```

-   `any()` returns `True` if at least one element is truthy.
-   `all()` returns `True` if every element is truthy.
-   Both short-circuit when the result is already determined.
-   For an empty iterable, `any()` returns `False` and `all()` returns
    `True`.

### 9.6 `sum()`, `min()`, and `max()`

Use built-ins instead of writing loops when they express the operation
directly:

``` python
numbers = [10, 20, 30]

total = sum(numbers)
smallest = min(numbers)
largest = max(numbers)
```

You should still understand loop-based implementations because they
teach algorithmic state and are needed for more complex tasks.

------------------------------------------------------------------------

## 10. Nested loops

A nested loop is a loop inside another loop.

``` python
for row in range(3):
    for column in range(4):
        print(row, column)
```

For every outer iteration, the inner loop runs to completion.

### 10.1 Multiplication table

``` python
for number in range(1, 6):
    for multiplier in range(1, 6):
        print(f"{number} x {multiplier} = {number * multiplier}")
    print()
```

### 10.2 Matrix traversal

``` python
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]

for row in matrix:
    for value in row:
        print(value, end=" ")
    print()
```

### 10.3 Pattern printing

``` python
for row in range(1, 6):
    for column in range(row):
        print("*", end=" ")
    print()
```

Output:

``` text
*
* *
* * *
* * * *
* * * * *
```

### 10.4 Iteration count and complexity

If the outer loop runs `n` times and the inner loop runs `m` times per
outer iteration, the body runs `n × m` times.

If both loops run `n` times, the body runs `n²` times.

  ------------------------------------------------------------------------
  Loop structure         Approximate body executions Typical time
                                                     complexity
  --------------------- ---------------------------- ---------------------
  One loop over `n`                              `n` `O(n)`
  items                                              

  Two independent                               `n²` `O(n²)`
  nested loops of size                               
  `n`                                                

  Three nested loops of                         `n³` `O(n³)`
  size `n`                                           

  Outer loop `n`, inner                        `10n` `O(n)`
  loop fixed at 10                                   
  ------------------------------------------------------------------------

These are common patterns, not universal rules. The actual complexity
depends on loop bounds and the work performed inside each iteration.

------------------------------------------------------------------------

## 11. Traversal strategies and loop patterns

### 11.1 Accumulator pattern

An accumulator stores a result that grows as the loop processes items.

``` python
numbers = [10, 20, 30, 40]
total = 0

for number in numbers:
    total += number

print(total)
```

The variable `total` is the accumulator.

### 11.2 Counter pattern

A counter records how many times a condition is satisfied.

``` python
numbers = [2, 5, 8, 11, 14]
even_count = 0

for number in numbers:
    if number % 2 == 0:
        even_count += 1

print(even_count)
```

### 11.3 Search pattern

``` python
names = ["Ada", "Grace", "Linus"]
target = "Grace"
found = False

for name in names:
    if name == target:
        found = True
        break

print(found)
```

### 11.4 Minimum and maximum pattern

``` python
numbers = [14, 3, 27, 8, 19]

if not numbers:
    raise ValueError("numbers must not be empty")

largest = numbers[0]

for number in numbers[1:]:
    if number > largest:
        largest = number

print(largest)
```

Initializing from the first element avoids inventing an arbitrary
starting maximum. Empty input must be handled explicitly.

### 11.5 Filtering pattern

``` python
numbers = [1, 2, 3, 4, 5, 6]
evens = []

for number in numbers:
    if number % 2 == 0:
        evens.append(number)

print(evens)
```

### 11.6 Transformation pattern

``` python
numbers = [1, 2, 3, 4]
squares = []

for number in numbers:
    squares.append(number ** 2)

print(squares)
```

List comprehensions provide a concise alternative for simple
transformations and filters; they are covered in the chapter on
comprehensions.

------------------------------------------------------------------------

## 12. Modifying collections during iteration

Changing a collection while iterating over it can lead to skipped
elements, confusing behavior, or errors.

Risky example:

``` python
numbers = [1, 2, 3, 4, 5]

for number in numbers:
    if number % 2 == 0:
        numbers.remove(number)
```

Removing an item shifts later elements, while the iterator advances.
Some values may be skipped.

Safer alternatives:

**Build a new list:**

``` python
numbers = [1, 2, 3, 4, 5]
odd_numbers = []

for number in numbers:
    if number % 2 != 0:
        odd_numbers.append(number)
```

**Use a list comprehension:**

``` python
odd_numbers = [number for number in numbers if number % 2 != 0]
```

**Iterate over a copy when in-place modification is required:**

``` python
numbers = [1, 2, 3, 4, 5]

for number in numbers.copy():
    if number % 2 == 0:
        numbers.remove(number)
```

For dictionaries and sets, changing their size during iteration can
raise `RuntimeError`. Iterate over a list of keys or a copy when
structural mutation is necessary.

------------------------------------------------------------------------

## 13. Common loop errors

### 13.1 Off-by-one errors

Incorrect:

``` python
for number in range(1, 10):
    print(number)  # Does not include 10
```

Correct:

``` python
for number in range(1, 11):
    print(number)
```

### 13.2 Accumulator initialized in the wrong place

Incorrect:

``` python
for number in range(1, 6):
    total = 0
    total += number
```

`total` is reset on every iteration.

Correct:

``` python
total = 0

for number in range(1, 6):
    total += number
```

### 13.3 Accidental infinite loop

Check that the loop state changes or that the iterator progresses toward
exhaustion.

### 13.4 Incorrect `continue` placement

In a `while` loop, a `continue` placed before the counter update may
prevent progress.

### 13.5 Reusing an exhausted iterator

``` python
iterator = iter([1, 2, 3])

for item in iterator:
    print(item)

for item in iterator:
    print(item)  # No output: iterator is exhausted
```

Create a new iterator from a reusable iterable if a second traversal is
needed.

### 13.6 Using an index when the value is sufficient

Less direct:

``` python
for index in range(len(names)):
    print(names[index])
```

Usually clearer:

``` python
for name in names:
    print(name)
```

Use indices when the index itself is required or when updating
positions.

### 13.7 Confusing `break` and `continue`

-   `break` exits the loop.
-   `continue` skips only the current iteration.

### 13.8 Forgetting that sets have no positional indexing

A set is iterable but does not support list-style indexing. Convert it
to a sorted list if positional access or stable ordering is needed.

------------------------------------------------------------------------

# Part II --- Number Problems and Mathematical Programming

Number problems are a practical way to develop algorithmic thinking.
They teach how to translate mathematical definitions into executable
steps, manage loop state, handle boundaries, and reason about
complexity.

## 14. Numeric types and arithmetic operators

Python's main built-in numeric types are:

-   `int`: integers of arbitrary precision, limited in practice by
    available memory.
-   `float`: floating-point numbers, generally implemented using
    double-precision binary floating point.
-   `complex`: complex numbers with real and imaginary components.

Common arithmetic operators:

  Operator   Operation            Example      Result
  ---------- -------------------- ---------- --------
  `+`        Addition             `7 + 3`        `10`
  `-`        Subtraction          `7 - 3`         `4`
  `*`        Multiplication       `7 * 3`        `21`
  `/`        True division        `7 / 2`       `3.5`
  `//`       Floor division       `7 // 2`        `3`
  `%`        Modulo / remainder   `7 % 2`         `1`
  `**`       Exponentiation       `2 ** 3`        `8`

### 14.1 Floor division and modulo

For integers, Python's floor division rounds the quotient down toward
negative infinity. The remainder is consistent with the identity:

``` text
a == (a // b) * b + (a % b)
```

For example:

``` python
print(17 // 5)  # 3
print(17 % 5)   # 2

print(-17 // 5) # -4
print(-17 % 5)  # 3
```

This matters when handling negative numbers. Do not assume `%` always
produces a negative remainder for negative inputs.

### 14.2 Integer division by zero

Division, floor division, and modulo by zero raise `ZeroDivisionError`.

``` python
# 10 / 0   # ZeroDivisionError
# 10 // 0  # ZeroDivisionError
# 10 % 0   # ZeroDivisionError
```

Validate divisors before performing these operations.

------------------------------------------------------------------------

## 15. Extracting digits from an integer

Two operations are central to many digit problems:

-   `number % 10` obtains the last decimal digit.
-   `number // 10` removes the last decimal digit for a non-negative
    integer.

Example:

``` python
number = 4827

last_digit = number % 10
remaining = number // 10

print(last_digit)  # 7
print(remaining)   # 482
```

Repeatedly applying these operations processes digits from right to
left.

``` python
number = 4827

while number > 0:
    digit = number % 10
    print(digit)
    number //= 10
```

Output:

``` text
7
2
8
4
```

### 15.1 Handle zero and negative values

The loop `while number > 0` performs zero iterations for input zero.
Many digit algorithms must treat zero as a one-digit number.

For negative integers, decide whether the sign should be ignored or
treated separately. A common approach is to use `abs(number)` for digit
processing.

``` python
number = -4827
working_number = abs(number)
```

### 15.2 Digit count

``` python
def count_digits(number):
    number = abs(number)

    if number == 0:
        return 1

    count = 0

    while number > 0:
        count += 1
        number //= 10

    return count
```

This uses integer arithmetic and works for arbitrarily large Python
integers.

### 15.3 Sum of digits

``` python
def sum_of_digits(number):
    number = abs(number)
    total = 0

    while number > 0:
        total += number % 10
        number //= 10

    return total
```

For zero, the result is correctly zero.

### 15.4 Product of digits

``` python
def product_of_digits(number):
    number = abs(number)

    if number == 0:
        return 0

    product = 1

    while number > 0:
        product *= number % 10
        number //= 10

    return product
```

The initial product is `1`, the multiplicative identity.

### 15.5 Reverse a number

``` python
def reverse_number(number):
    sign = -1 if number < 0 else 1
    number = abs(number)
    reversed_number = 0

    while number > 0:
        digit = number % 10
        reversed_number = reversed_number * 10 + digit
        number //= 10

    return sign * reversed_number
```

Leading zeros disappear in an integer representation. For example,
reversing `1200` returns `21`, not `0021`.

------------------------------------------------------------------------

## 16. Palindrome numbers

A palindrome reads the same forward and backward.

Examples:

-   `121` is a palindrome.
-   `1331` is a palindrome.
-   `123` is not a palindrome.
-   Negative values are usually not treated as palindromes in the common
    integer definition.

``` python
def is_palindrome_number(number):
    if number < 0:
        return False

    original = number
    reversed_value = 0

    while number > 0:
        digit = number % 10
        reversed_value = reversed_value * 10 + digit
        number //= 10

    return original == reversed_value
```

Zero is correctly identified as a palindrome because the original and
reversed values are both zero.

An alternative is to compare string representations:

``` python
def is_palindrome_string(number):
    text = str(number)
    return text == text[::-1]
```

The arithmetic approach reinforces digit manipulation. The string
approach is concise and can be useful when the task is about textual
representation rather than numeric arithmetic.

------------------------------------------------------------------------

## 17. Armstrong (narcissistic) numbers

A non-negative integer with `k` decimal digits is an Armstrong number if
it equals the sum of each digit raised to the power `k`.

For a three-digit number:

\[ 153 = 1\^3 + 5\^3 + 3\^3 = 1 + 125 + 27 \]

Other examples include `370`, `371`, and `407`.

``` python
def is_armstrong(number):
    if number < 0:
        return False

    digits = str(number)
    power = len(digits)

    total = 0
    for character in digits:
        digit = int(character)
        total += digit ** power

    return total == number
```

An arithmetic digit-extraction version:

``` python
def is_armstrong_arithmetic(number):
    if number < 0:
        return False

    power = count_digits(number)
    working_number = number
    total = 0

    while working_number > 0:
        digit = working_number % 10
        total += digit ** power
        working_number //= 10

    return total == number
```

The arithmetic version also handles zero correctly because its digit
count is one and the accumulated sum is zero.

------------------------------------------------------------------------

## 18. Factorial

The factorial of a non-negative integer `n` is:

\[ n! = n `\times `{=tex}(n-1)
`\times `{=tex}`\cdots `{=tex}`\times 2`{=tex} `\times 1`{=tex} \]

By definition:

\[ 0! = 1 \]

Iterative implementation:

``` python
def factorial(number):
    if number < 0:
        raise ValueError("Factorial is not defined for negative integers")

    result = 1

    for value in range(2, number + 1):
        result *= value

    return result
```

Examples:

``` python
print(factorial(0))  # 1
print(factorial(5))  # 120
print(factorial(6))  # 720
```

Time complexity is `O(n)` multiplications. The output becomes very
large, so the cost of big-integer arithmetic also grows with the input.

Python also provides `math.factorial()` for production use:

``` python
import math

print(math.factorial(5))
```

The manual implementation is useful for learning loops and accumulators.

------------------------------------------------------------------------

## 19. Prime numbers

A prime number is an integer greater than 1 that has exactly two
positive divisors: 1 and itself.

Examples: `2`, `3`, `5`, `7`, `11`, `13`.

Non-prime examples: `0`, `1`, `4`, `6`, `8`, `9`.

### 19.1 Basic prime-checking algorithm

``` python
def is_prime(number):
    if number < 2:
        return False

    for divisor in range(2, number):
        if number % divisor == 0:
            return False

    return True
```

This checks every possible divisor from 2 through `number - 1`.

Its worst-case time complexity is `O(n)` modulo operations.

### 19.2 Optimized prime checking using the square root

If `n = a × b` and both factors were greater than `√n`, their product
would be greater than `n`. Therefore, every composite integer greater
than 1 has at least one factor no larger than its square root.

We only need to test divisors up to `√n`.

``` python
from math import isqrt

def is_prime(number):
    if number < 2:
        return False

    for divisor in range(2, isqrt(number) + 1):
        if number % divisor == 0:
            return False

    return True
```

`math.isqrt()` computes the exact integer square root and avoids
floating-point boundary issues.

Time complexity is `O(√n)` divisibility checks in the worst case.

### 19.3 Prime numbers in a range

``` python
def primes_in_range(start, stop):
    primes = []

    for number in range(max(2, start), stop + 1):
        if is_prime(number):
            primes.append(number)

    return primes


print(primes_in_range(1, 30))
```

This simple method is appropriate for modest ranges. For generating many
primes in a large interval, use the Sieve of Eratosthenes.

### 19.4 Sieve of Eratosthenes

The sieve finds all primes up to a limit by repeatedly marking multiples
of each prime as composite.

``` python
def sieve_of_eratosthenes(limit):
    if limit < 2:
        return []

    is_prime_value = [True] * (limit + 1)
    is_prime_value[0] = False
    is_prime_value[1] = False

    for candidate in range(2, isqrt(limit) + 1):
        if is_prime_value[candidate]:
            for multiple in range(candidate * candidate, limit + 1, candidate):
                is_prime_value[multiple] = False

    return [
        number
        for number, prime_flag in enumerate(is_prime_value)
        if prime_flag
    ]
```

The sieve has time complexity approximately `O(n log log n)` and space
complexity `O(n)`.

Add `from math import isqrt` before running this implementation.

------------------------------------------------------------------------

## 20. Factors and divisors

A positive divisor of `n` is a positive integer that divides `n` without
a remainder.

For example, positive divisors of 12 are:

``` text
1, 2, 3, 4, 6, 12
```

### 20.1 Find all positive divisors

``` python
def find_divisors(number):
    if number <= 0:
        raise ValueError("Enter a positive integer")

    divisors = []

    for candidate in range(1, number + 1):
        if number % candidate == 0:
            divisors.append(candidate)

    return divisors
```

This takes `O(n)` divisibility checks.

### 20.2 Optimized divisor search

Divisors occur in pairs. If `d` divides `n`, then `n // d` is also a
divisor.

``` python
from math import isqrt

def find_divisors_optimized(number):
    if number <= 0:
        raise ValueError("Enter a positive integer")

    small = []
    large = []

    for divisor in range(1, isqrt(number) + 1):
        if number % divisor == 0:
            small.append(divisor)

            paired = number // divisor
            if paired != divisor:
                large.append(paired)

    return small + large[::-1]
```

This uses `O(√n)` divisibility checks. The result is returned in
ascending order.

### 20.3 Count divisors

``` python
def count_divisors(number):
    return len(find_divisors_optimized(number))
```

For positive integers, this counts positive divisors only.

------------------------------------------------------------------------

## 21. Perfect numbers

A positive integer is perfect if the sum of its positive proper divisors
(all positive divisors except itself) equals the number.

For example:

\[ 6 = 1 + 2 + 3 \]

So 6 is perfect. Another example is 28:

\[ 28 = 1 + 2 + 4 + 7 + 14 \]

``` python
def is_perfect(number):
    if number <= 1:
        return False

    divisor_sum = 1

    for divisor in range(2, isqrt(number) + 1):
        if number % divisor == 0:
            divisor_sum += divisor

            paired = number // divisor
            if paired != divisor:
                divisor_sum += paired

    return divisor_sum == number
```

Add `from math import isqrt` before using this function.

The algorithm checks divisor pairs up to the square root. Its time
complexity is `O(√n)`.

------------------------------------------------------------------------

## 22. Strong numbers

A Strong number (also called a factorion in the decimal representation)
equals the sum of the factorials of its digits.

Example:

\[ 145 = 1! + 4! + 5! = 1 + 24 + 120 \]

``` python
from math import factorial

def is_strong_number(number):
    if number < 0:
        return False

    total = 0

    for character in str(number):
        total += factorial(int(character))

    return total == number
```

For zero, the function returns `False` because `0! = 1`, so the
digit-factorial sum is 1.

For repeated testing, precompute the factorials of digits 0 through 9
rather than recalculating them.

------------------------------------------------------------------------

## 23. Automorphic numbers

A non-negative integer is automorphic if its square ends with the same
digits as the number.

Examples:

-   `5² = 25`, which ends in 5.
-   `6² = 36`, which ends in 6.
-   `25² = 625`, which ends in 25.
-   `76² = 5776`, which ends in 76.

``` python
def is_automorphic(number):
    if number < 0:
        return False

    digit_count = count_digits(number)
    modulus = 10 ** digit_count

    return (number * number) % modulus == number
```

The modulus selects the last `digit_count` decimal digits.

------------------------------------------------------------------------

## 24. GCD and LCM

### 24.1 Greatest common divisor (GCD)

The GCD of two integers is the greatest positive integer that divides
both, when at least one input is nonzero.

The Euclidean algorithm uses the identity:

\[ `\gcd`{=tex}(a, b) = `\gcd`{=tex}(b, a `\bmod `{=tex}b) \]

Repeat until the second value becomes zero.

``` python
def gcd_iterative(a, b):
    a = abs(a)
    b = abs(b)

    while b != 0:
        a, b = b, a % b

    return a
```

Examples:

``` python
print(gcd_iterative(48, 18))  # 6
print(gcd_iterative(17, 13))  # 1
```

The algorithm runs in `O(log(min(|a|, |b|)))` arithmetic iterations in
the standard analysis.

Python provides `math.gcd()`:

``` python
import math

print(math.gcd(48, 18))
```

### 24.2 Least common multiple (LCM)

For two nonzero integers:

\[ `\operatorname{lcm}`{=tex}(a,b) =
`\frac{|a \times b|}{\gcd(a,b)}`{=tex} \]

If either input is zero, the LCM is zero.

``` python
def lcm(a, b):
    if a == 0 or b == 0:
        return 0

    return abs(a // gcd_iterative(a, b) * b)
```

Dividing before multiplying helps reduce the intermediate product.

Python also provides `math.lcm()`.

------------------------------------------------------------------------

## 25. Fibonacci sequence

The Fibonacci sequence is defined by:

\[ F_0 = 0,`\quad `{=tex}F_1 = 1 \]

\[ F_n = F\_{n-1} + F\_{n-2} \]

The beginning is:

``` text
0, 1, 1, 2, 3, 5, 8, 13, 21, ...
```

### 25.1 Generate the first `n` terms iteratively

``` python
def fibonacci_terms(count):
    if count < 0:
        raise ValueError("count must be non-negative")

    a, b = 0, 1
    terms = []

    for _ in range(count):
        terms.append(a)
        a, b = b, a + b

    return terms
```

The algorithm takes `O(n)` iterations and stores `O(n)` output values.

### 25.2 Find the nth Fibonacci number

This version uses `F_0 = 0`:

``` python
def fibonacci_n(n):
    if n < 0:
        raise ValueError("n must be non-negative")

    a, b = 0, 1

    for _ in range(n):
        a, b = b, a + b

    return a
```

It uses `O(1)` auxiliary variables, although the integer values
themselves grow in size.

------------------------------------------------------------------------

## 26. Decimal to binary conversion

A binary number uses base 2. Repeated division by 2 produces binary
digits from right to left.

For example:

``` text
13 / 2 = 6 remainder 1
 6 / 2 = 3 remainder 0
 3 / 2 = 1 remainder 1
 1 / 2 = 0 remainder 1

Read remainders upward: 1101
```

Implementation:

``` python
def decimal_to_binary(number):
    if number < 0:
        raise ValueError("This function accepts non-negative integers")

    if number == 0:
        return "0"

    bits = []

    while number > 0:
        bits.append(str(number % 2))
        number //= 2

    return "".join(reversed(bits))
```

Python also provides:

``` python
print(bin(13))  # '0b1101'
```

The manual method is useful for understanding base conversion.

------------------------------------------------------------------------

## 27. Decimal to another base

The same repeated-division method can convert a non-negative integer to
bases 2 through 36.

``` python
def decimal_to_base(number, base):
    digits = "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ"

    if number < 0:
        raise ValueError("number must be non-negative")
    if not 2 <= base <= 36:
        raise ValueError("base must be between 2 and 36")
    if number == 0:
        return "0"

    result = []

    while number > 0:
        remainder = number % base
        result.append(digits[remainder])
        number //= base

    return "".join(reversed(result))
```

Examples:

``` python
print(decimal_to_base(13, 2))   # 1101
print(decimal_to_base(255, 16)) # FF
print(decimal_to_base(35, 36))  # Z
```

This function uses uppercase letters for digits above 9.

------------------------------------------------------------------------

## 28. Multiplication without the `*` operator

Repeated addition can implement multiplication for integers.

``` python
def multiply_by_addition(a, b):
    negative = (a < 0) != (b < 0)

    a = abs(a)
    b = abs(b)

    result = 0

    for _ in range(b):
        result += a

    return -result if negative else result
```

This simple algorithm uses `O(|b|)` additions. A more advanced method
can use doubling and halving to reduce the number of iterations to
`O(log |b|)`.

------------------------------------------------------------------------

## 29. Number patterns

Pattern-printing problems develop nested-loop reasoning.

### 29.1 Right triangle

``` python
def right_triangle(rows):
    for row in range(1, rows + 1):
        print("* " * row)
```

### 29.2 Inverted right triangle

``` python
def inverted_triangle(rows):
    for row in range(rows, 0, -1):
        print("* " * row)
```

### 29.3 Number triangle

``` python
def number_triangle(rows):
    for row in range(1, rows + 1):
        for number in range(1, row + 1):
            print(number, end=" ")
        print()
```

### 29.4 Repeated-row number triangle

``` python
def repeated_number_triangle(rows):
    for row in range(1, rows + 1):
        for _ in range(row):
            print(row, end=" ")
        print()
```

### 29.5 Pyramid

``` python
def pyramid(rows):
    for row in range(1, rows + 1):
        spaces = rows - row
        stars = 2 * row - 1

        print(" " * spaces + "* " * row)
```

Pattern problems are primarily exercises in identifying row and column
relationships. Before coding, write down how the number of spaces,
stars, or values changes from one row to the next.

------------------------------------------------------------------------

## 30. Loop invariants and correctness

A **loop invariant** is a property that remains true before and after
each iteration of a loop. It is a useful technique for reasoning about
algorithm correctness.

For example, in a running sum:

``` python
numbers = [2, 4, 6, 8]
total = 0

for number in numbers:
    total += number
```

A useful invariant is:

> Before processing each next element, `total` equals the sum of all
> elements processed so far.

At termination, every element has been processed, so `total` equals the
sum of the entire collection.

A formal loop-correctness argument commonly uses:

1.  **Initialization:** the invariant is true before the first
    iteration.
2.  **Maintenance:** if it is true before an iteration, it remains true
    after that iteration.
3.  **Termination:** the loop eventually stops.
4.  **Postcondition:** the invariant and termination condition imply the
    desired result.

This reasoning is especially valuable for searching, sorting, numerical
algorithms, and interview problems.

------------------------------------------------------------------------

## 31. Complexity analysis for loops

Complexity analysis estimates how resource use grows as input size
grows.

### 31.1 Single loop

``` python
for number in range(n):
    process(number)
```

The body runs `n` times: `O(n)`.

### 31.2 Two consecutive loops

``` python
for number in range(n):
    process(number)

for number in range(n):
    process(number)
```

The total work is `n + n = 2n`, which is `O(n)`.

### 31.3 Nested loops

``` python
for row in range(n):
    for column in range(n):
        process(row, column)
```

The body runs `n²` times: `O(n²)`.

### 31.4 A loop that halves the problem

``` python
value = n

while value > 1:
    value //= 2
```

The number of iterations grows logarithmically: `O(log n)` for positive
integer `n`.

### 31.5 Triangular loop

``` python
for row in range(n):
    for column in range(row):
        process(row, column)
```

The total body executions are:

\[ 0 + 1 + 2 + `\cdots `{=tex}+ (n-1) = `\frac{n(n-1)}{2}`{=tex} \]

Therefore, the complexity is `O(n²)`.

### 31.6 Complexity summary

  Pattern                                       Typical complexity
  --------------------------------------------- --------------------
  Constant number of operations                 `O(1)`
  One traversal                                 `O(n)`
  Two consecutive traversals                    `O(n)`
  Two full nested loops                         `O(n²)`
  Three full nested loops                       `O(n³)`
  Repeated halving or doubling                  `O(log n)`
  Outer traversal with logarithmic inner work   `O(n log n)`

Always consider the actual number of iterations and the cost of
operations inside the loop. For arbitrary-precision integers, arithmetic
operations are not strictly constant-time as the number of digits grows.

------------------------------------------------------------------------

# Practical Labs

Work through the labs in order. First implement each task independently,
then compare your solution with the reference implementation. Run the
test cases and explain why they pass.

## Lab 1 --- Print a number sequence

**Requirements**

-   Print integers from 1 to 100.
-   Print only multiples of 5.
-   Print the sequence in descending order.

**Reference solution**

``` python
for number in range(1, 101):
    if number % 5 == 0:
        print(number)

for number in range(100, 0, -1):
    print(number)
```

**Concepts:** `for`, `range`, modulo, descending iteration.

## Lab 2 --- Sum of first `n` natural numbers

**Requirements**

-   Read a non-negative integer `n`.
-   Calculate `1 + 2 + ... + n` using a loop.
-   Handle invalid and negative input.

``` python
def sum_natural_numbers(n):
    if n < 0:
        raise ValueError("n must be non-negative")

    total = 0

    for number in range(1, n + 1):
        total += number

    return total


try:
    n = int(input("Enter n: "))
    print("Sum:", sum_natural_numbers(n))
except ValueError as error:
    print("Invalid input:", error)
```

**Challenge:** Implement the mathematical formula `n * (n + 1) // 2` and
compare the approaches.

## Lab 3 --- Multiplication table

**Requirements**

-   Accept an integer.
-   Print its multiplication table from 1 through 10.
-   Format each line clearly.

``` python
number = int(input("Enter a number: "))

for multiplier in range(1, 11):
    print(f"{number} x {multiplier} = {number * multiplier}")
```

**Challenge:** Print tables for 1 through 10 using nested loops.

## Lab 4 --- Count digits and sum digits

**Requirements**

-   Accept an integer.
-   Count its decimal digits.
-   Calculate the sum of its digits.
-   Treat a negative number by ignoring its sign.
-   Treat zero as one digit.

``` python
def digit_statistics(number):
    number = abs(number)

    if number == 0:
        return 1, 0

    count = 0
    total = 0

    while number > 0:
        digit = number % 10
        count += 1
        total += digit
        number //= 10

    return count, total


count, total = digit_statistics(-4827)
print("Digit count:", count)
print("Digit sum:", total)
```

## Lab 5 --- Reverse and palindrome checker

**Requirements**

-   Reverse an integer using arithmetic.
-   Check whether the original non-negative integer is a palindrome.
-   Do not use string slicing for the main solution.

``` python
def reverse_integer(number):
    if number < 0:
        raise ValueError("Use a non-negative integer")

    reversed_value = 0

    while number > 0:
        digit = number % 10
        reversed_value = reversed_value * 10 + digit
        number //= 10

    return reversed_value


def is_palindrome(number):
    if number < 0:
        return False

    return number == reverse_integer(number)


print(reverse_integer(12340))
print(is_palindrome(12321))
print(is_palindrome(12345))
```

## Lab 6 --- Armstrong numbers in a range

**Requirements**

-   Write an Armstrong-number function.
-   Print every Armstrong number from 1 through a user-provided limit.
-   Test 153, 370, 371, and 407.

``` python
def is_armstrong(number):
    if number < 0:
        return False

    digits = str(number)
    power = len(digits)

    return sum(int(digit) ** power for digit in digits) == number


limit = int(input("Enter upper limit: "))

for number in range(1, limit + 1):
    if is_armstrong(number):
        print(number)
```

## Lab 7 --- Prime checker and prime range

**Requirements**

-   Check whether an integer is prime.
-   Print all primes up to a limit.
-   Handle integers less than 2 correctly.
-   Use square-root optimization.

``` python
from math import isqrt


def is_prime(number):
    if number < 2:
        return False

    for divisor in range(2, isqrt(number) + 1):
        if number % divisor == 0:
            return False

    return True


limit = int(input("Enter upper limit: "))

for number in range(2, limit + 1):
    if is_prime(number):
        print(number)
```

**Challenge:** Implement the Sieve of Eratosthenes and compare its
performance with repeated prime testing.

## Lab 8 --- Find factors and classify a number

**Requirements**

-   Print all positive divisors of a positive integer.
-   Count its divisors.
-   Determine whether it is perfect.

``` python
from math import isqrt


def divisors(number):
    if number <= 0:
        raise ValueError("Enter a positive integer")

    result = []

    for candidate in range(1, isqrt(number) + 1):
        if number % candidate == 0:
            result.append(candidate)

            paired = number // candidate
            if paired != candidate:
                result.append(paired)

    return sorted(result)


def is_perfect(number):
    if number <= 1:
        return False

    return sum(divisors(number)) - number == number


number = int(input("Enter a positive integer: "))
all_divisors = divisors(number)

print("Divisors:", all_divisors)
print("Divisor count:", len(all_divisors))
print("Perfect:", is_perfect(number))
```

## Lab 9 --- GCD and LCM calculator

**Requirements**

-   Accept two integers.
-   Calculate their GCD using the Euclidean algorithm.
-   Calculate their LCM.
-   Handle zero and negative inputs.

``` python
def gcd(a, b):
    a, b = abs(a), abs(b)

    while b:
        a, b = b, a % b

    return a


def lcm(a, b):
    if a == 0 or b == 0:
        return 0

    return abs((a // gcd(a, b)) * b)


print(gcd(48, 18))  # 6
print(lcm(48, 18))  # 144
```

## Lab 10 --- Fibonacci generator using a loop

**Requirements**

-   Accept the number of terms.
-   Print the first `n` Fibonacci terms.
-   Support zero terms.
-   Reject negative term counts.

``` python
def fibonacci(count):
    if count < 0:
        raise ValueError("count must be non-negative")

    a, b = 0, 1

    for _ in range(count):
        print(a, end=" ")
        a, b = b, a + b

    print()


fibonacci(10)
```

**Challenge:** Return a list rather than printing inside the function.

## Lab 11 --- Number base converter

**Requirements**

-   Convert a non-negative decimal integer to base 2, 8, or 16.
-   Use repeated division and remainder extraction.
-   Validate the requested base.

``` python
def convert_base(number, base):
    symbols = "0123456789ABCDEF"

    if number < 0:
        raise ValueError("number must be non-negative")
    if base not in (2, 8, 16):
        raise ValueError("Supported bases are 2, 8, and 16")
    if number == 0:
        return "0"

    result = []

    while number:
        result.append(symbols[number % base])
        number //= base

    return "".join(reversed(result))


print(convert_base(25, 2))
print(convert_base(25, 8))
print(convert_base(255, 16))
```

## Lab 12 --- Pattern printing collection

Implement these patterns for a user-provided positive row count:

1.  Right triangle.
2.  Inverted right triangle.
3.  Number triangle.
4.  Repeated-row number triangle.
5.  Pyramid.
6.  Inverted pyramid.
7.  Diamond.

For each pattern, document the relationship between row number, spaces,
and printed symbols. Avoid writing one large function with many
unrelated branches; create a separate function for each pattern.

## Lab 13 --- Menu-driven number toolkit

Build a menu-driven program with these operations:

1.  Count digits.
2.  Sum digits.
3.  Reverse a number.
4.  Check palindrome.
5.  Check Armstrong number.
6.  Check prime.
7.  Find divisors.
8.  Calculate factorial.
9.  Return to the menu or exit.

**Requirements**

-   Use a `while` loop for the menu.
-   Use `match-case` for menu dispatch (Python 3.10+).
-   Put each operation in a separate function.
-   Validate user input.
-   Handle invalid menu choices.
-   Do not duplicate algorithms unnecessarily.
-   Include tests for zero, one, negative values, and ordinary positive
    values.

**Suggested architecture**

``` python
def count_digits(number):
    ...

def sum_digits(number):
    ...

def reverse_number(number):
    ...

def is_palindrome(number):
    ...

def is_armstrong(number):
    ...

def is_prime(number):
    ...

def find_divisors(number):
    ...

def factorial(number):
    ...

def main():
    while True:
        print("\n--- Number Toolkit ---")
        print("1. Count digits")
        print("2. Sum digits")
        print("3. Reverse number")
        print("4. Palindrome check")
        print("5. Armstrong check")
        print("6. Prime check")
        print("7. Find divisors")
        print("8. Factorial")
        print("9. Exit")

        choice = input("Choose: ").strip()

        match choice:
            case "1":
                ...
            case "2":
                ...
            case "3":
                ...
            case "4":
                ...
            case "5":
                ...
            case "6":
                ...
            case "7":
                ...
            case "8":
                ...
            case "9":
                print("Goodbye")
                break
            case _:
                print("Invalid choice")


if __name__ == "__main__":
    main()
```

Complete every placeholder yourself. The purpose is to combine
functions, loops, validation, number algorithms, and structural pattern
matching into one maintainable program.

------------------------------------------------------------------------

# Advanced Practice and Assessment

## A. Conceptual questions

1.  What is iteration?
2.  What are the four conceptual parts of a typical loop?
3.  Explain the difference between iteration and recursion.
4.  When should `while` be preferred over `for`?
5.  What makes an object iterable?
6.  What is an iterator?
7.  Explain the roles of `iter()` and `next()`.
8.  What is `StopIteration`?
9.  Why can a list be traversed more than once while a list iterator is
    consumed?
10. Explain the three forms of `range()`.
11. Why is the stop value excluded from `range()`?
12. What happens when the step argument is zero?
13. What is the difference between `break` and `continue`?
14. What does `pass` do?
15. Under what circumstances does a loop's `else` suite execute?
16. How does `enumerate()` simplify traversal?
17. What does `zip()` do when input iterables have different lengths?
18. What does `zip(..., strict=True)` do?
19. What is a nested loop?
20. How do you calculate the number of executions in two nested loops?
21. Why is modifying a list during iteration risky?
22. What is an accumulator?
23. What is a loop invariant?
24. What is an off-by-one error?
25. What is the time complexity of a loop that halves a value on each
    iteration?
26. Why is `math.isqrt()` useful in integer algorithms?
27. Why is checking divisors only up to the square root sufficient for
    primality?
28. What is the Sieve of Eratosthenes?
29. Explain the Euclidean algorithm.
30. What is the difference between a divisor and a proper divisor?
31. Define a perfect number.
32. Define an Armstrong number.
33. Why does reversing an integer remove leading zeros?
34. What is the time complexity of generating the first `n` Fibonacci
    terms iteratively?
35. Why is algorithmic complexity only an approximation of real
    execution cost?

## B. Predict the output

Predict each result before running the code.

**1.**

``` python
for value in range(2, 10, 3):
    print(value, end=" ")
```

**2.**

``` python
number = 5

while number > 0:
    print(number, end=" ")
    number -= 2
```

**3.**

``` python
for number in range(5):
    if number == 2:
        continue
    print(number, end=" ")
```

**4.**

``` python
for number in range(5):
    if number == 2:
        break
else:
    print("Completed")
```

**5.**

``` python
numbers = [1, 2, 3]
iterator = iter(numbers)

print(next(iterator))
print(next(iterator))
print(list(iterator))
print(list(iterator))
```

**6.**

``` python
for row in range(1, 4):
    for column in range(1, row + 1):
        print(column, end="")
    print()
```

**7.**

``` python
number = 4827
total = 0

while number:
    total += number % 10
    number //= 10

print(total)
```

**8.**

``` python
print(-17 // 5)
print(-17 % 5)
```

## C. Find and fix the bug

1.  A `while` loop never changes the variable used in its condition.
2.  A `continue` statement skips the counter update in a `while` loop.
3.  A loop intended to print 1 through 100 uses `range(1, 100)`.
4.  An accumulator is initialized inside the loop instead of before it.
5.  A program assumes `next()` can be called forever without
    `StopIteration`.
6.  A program removes elements from a list while iterating over that
    same list.
7.  A prime checker incorrectly identifies 1 as prime.
8.  A digit-count function returns zero digits for input zero.
9.  A divisor algorithm counts the square root twice when the input is a
    perfect square.
10. An LCM implementation divides by the GCD without handling the case
    where both inputs are zero.

## D. Programming challenges

1.  Print all numbers divisible by both 3 and 5 in a given range.
2.  Find the sum of even digits and odd digits separately.
3.  Find the largest and smallest digit in an integer.
4.  Count occurrences of a particular digit in an integer.
5.  Determine whether a number is a neon number (sum of the digits of
    its square equals the number).
6.  Determine whether a number is a Harshad/Niven number (divisible by
    the sum of its digits).
7.  Find all perfect numbers up to a limit.
8.  Find all Strong numbers in a range.
9.  Find the prime factors of a positive integer.
10. Calculate the power of an integer using repeated multiplication.
11. Calculate integer exponentiation using exponentiation by squaring.
12. Convert a decimal integer to binary, octal, and hexadecimal without
    built-in conversion functions.
13. Convert a binary string to a decimal integer using a loop.
14. Find the GCD of multiple integers.
15. Find the first `n` prime numbers.
16. Generate Pascal's triangle using nested loops.
17. Print a hollow square and a hollow pyramid.
18. Implement linear search using a loop.
19. Implement bubble sort and count comparisons and swaps.
20. Implement matrix addition and matrix multiplication using nested
    loops.
21. Find duplicate elements in a list without using `set()`.
22. Find the frequency of every element in a collection.
23. Simulate a simple ATM with a transaction limit and transaction
    history.
24. Build a command-line quiz that repeats until the user chooses to
    exit.
25. Benchmark two prime-generation strategies for increasing input
    sizes.

------------------------------------------------------------------------

## Knowledge checkpoint

Before moving to the next chapter, make sure you can:

-   [ ] Explain iteration, iterables, and iterators.
-   [ ] Use `while` and `for` loops confidently.
-   [ ] Use all forms of `range()`, including negative steps.
-   [ ] Explain `iter()`, `next()`, and `StopIteration`.
-   [ ] Use `break`, `continue`, `pass`, and loop `else`.
-   [ ] Traverse strings, collections, dictionaries, and files.
-   [ ] Use `enumerate()`, `zip()`, `reversed()`, and `sorted()`.
-   [ ] Write nested loops and estimate their execution counts.
-   [ ] Recognize infinite loops and off-by-one errors.
-   [ ] Avoid unsafe collection mutation during iteration.
-   [ ] Extract digits with `% 10` and `// 10`.
-   [ ] Implement factorial, palindrome, Armstrong, and Strong-number
    checks.
-   [ ] Implement prime checking and the Sieve of Eratosthenes.
-   [ ] Find divisors and identify perfect numbers.
-   [ ] Implement GCD, LCM, and Fibonacci algorithms.
-   [ ] Convert numbers between bases using repeated division.
-   [ ] Explain loop invariants and basic Big-O analysis.
-   [ ] Complete the Number Toolkit mini project.

## Chapter summary

Loops let Python programs repeat operations without duplicating code. A
`while` loop is condition-controlled, while a `for` loop traverses an
iterable through Python's iteration protocol. `range()` is useful for
integer progressions; `break`, `continue`, and `pass` affect loop
execution; and loop `else` provides a path for normal completion without
an early `break`.

Professional loop design requires clear initialization, guaranteed
progress, correct termination, and careful handling of collection state.
Tools such as `enumerate()`, `zip()`, `any()`, and `all()` make
iteration more expressive.

Number problems turn these ideas into algorithms. Digit extraction,
divisibility, factor pairs, repeated addition, and Euclid's algorithm
demonstrate how mathematical definitions become loops. Complexity
analysis helps estimate how an algorithm scales, while loop invariants
provide a systematic way to reason about correctness.

The goal is not to memorize solutions to individual number problems. It
is to recognize reusable patterns---counting, accumulation, searching,
filtering, digit processing, and divisor analysis---and apply them to
unfamiliar problems.

------------------------------------------------------------------------

## Further reading and official references

-   Python Tutorial --- `for` statements:
    https://docs.python.org/3/tutorial/controlflow.html#for-statements
-   Python Tutorial --- `while` statements:
    https://docs.python.org/3/reference/compound_stmts.html#the-while-statement
-   Python Language Reference --- `for` statements:
    https://docs.python.org/3/reference/compound_stmts.html#the-for-statement
-   Python Built-in Functions --- `range`, `iter`, `next`, `enumerate`,
    `zip`, `any`, `all`:
    https://docs.python.org/3/library/functions.html
-   Python Data Model --- Iterators:
    https://docs.python.org/3/library/stdtypes.html#iterator-types
-   Python `math` module --- `factorial`, `gcd`, `lcm`, `isqrt`:
    https://docs.python.org/3/library/math.html
-   Python `itertools` module:
    https://docs.python.org/3/library/itertools.html
