# Chapter 09 — Functions, Scope, Recursion and Functional Techniques

> **Course:** Professional Python Programming  
> **Level:** Beginner to Advanced  
> **Python version:** Python 3.10+  
> **Focus:** Function design, parameters, argument binding, return
> values, scope, closures, recursion, decorators, functional
> programming, type hints, testing, and production-quality function
> design

------------------------------------------------------------------------

## Chapter learning objectives

After completing this chapter, you will be able to:

1.  Explain why functions are fundamental units of abstraction and
    reuse.
2.  Define functions and distinguish function definitions, calls,
    objects, and return values.
3.  Use positional, keyword-only, default, variadic, and positional-only
    parameters.
4.  Understand argument binding, unpacking, and Python’s
    parameter-passing model.
5.  Design functions with clear contracts, return values, and
    side-effect boundaries.
6.  Explain local, enclosing, global, and built-in scopes using the LEGB
    rule.
7.  Use `global` and `nonlocal` correctly and understand when to avoid
    them.
8.  Build closures and understand late binding.
9.  Apply recursion safely and reason about base cases and recursive
    cases.
10. Compare recursion with iteration and understand recursion limits.
11. Use first-class functions, higher-order functions, and functional
    composition.
12. Apply `lambda`, `map()`, `filter()`, `reduce()`, and comprehensions
    appropriately.
13. Understand pure functions, immutability, referential transparency,
    and side effects.
14. Write decorators, preserve metadata, and support decorator
    arguments.
15. Use annotations and type hints to document function interfaces.
16. Test, debug, profile, and refactor functions for production use.

------------------------------------------------------------------------

## 1. Introduction to functions

A **function** is a named or anonymous callable unit of code that
performs a particular task. It can receive input through parameters,
execute statements, and optionally return a result.

Functions help us divide a large program into smaller, understandable,
testable units.

### 1.1 Why functions matter

Consider a program that calculates tax in several places. Copying the
same calculation everywhere creates duplication. If the rule changes,
every copy must be updated.

A function centralizes the rule:

``` python
def calculate_tax(amount, rate):
    return amount * rate


tax_a = calculate_tax(5000, 0.18)
tax_b = calculate_tax(12000, 0.18)
```

Benefits include:

- **Reuse:** implement a behavior once and call it many times.
- **Abstraction:** callers use an interface without needing internal
  details.
- **Modularity:** divide a program into cohesive units.
- **Testability:** test a function independently.
- **Maintainability:** fix or improve behavior in one location.
- **Readability:** meaningful names communicate intent.
- **Composition:** build complex behavior from smaller operations.

### 1.2 Function definition and function call

The `def` statement creates a function object and binds it to a name.

``` python
def greet():
    print("Hello, Python!")


greet()  # Function call
```

The function body does not run when Python executes the `def` statement.
It runs when the function is called.

Important terms:

| Term                | Meaning                                                   |
|---------------------|-----------------------------------------------------------|
| Function definition | The `def` statement and its body                          |
| Function name       | Name bound to the created function object                 |
| Parameter           | Name in the function definition that receives an argument |
| Argument            | Value or object supplied in a function call               |
| Function call       | Expression that invokes a callable                        |
| Return value        | Value produced by a function call                         |
| Function body       | Statements executed when the function is called           |

### 1.3 Function objects

Functions are objects in Python. They can be assigned to variables,
stored in collections, passed to other functions, and returned from
functions.

``` python
def say_hello():
    return "Hello"


another_name = say_hello

print(another_name())  # Hello
print(say_hello is another_name)  # True
```

The assignment does not copy the function. Both names refer to the same
function object.

### 1.4 Inspecting a function

``` python
def multiply(a, b):
    """Return the product of two values."""
    return a * b


print(multiply.__name__)  # multiply
print(multiply.__doc__)   # Return the product of two values.
print(callable(multiply)) # True
```

The `callable()` built-in checks whether an object appears callable. It
does not guarantee that calling it with a particular argument list will
succeed.

------------------------------------------------------------------------

## 2. Parameters, arguments and return values

### 2.1 Parameters versus arguments

Parameters are names declared in a function definition. Arguments are
the values supplied by the caller.

``` python
def welcome(name):       # name is a parameter
    return f"Welcome, {name}!"


message = welcome("Asha")  # "Asha" is an argument
```

### 2.2 The `return` statement

`return` ends the current function call and optionally sends a value
back to the caller.

``` python
def square(number):
    result = number ** 2
    return result


value = square(7)
print(value)  # 49
```

Statements after an executed `return` are not reached:

``` python
def example():
    return "finished"
    print("This line never executes")
```

### 2.3 Returning multiple values

Python functions can return a tuple. Multiple assignment can unpack it.

``` python
def calculate_statistics(values):
    return min(values), max(values), sum(values) / len(values)


minimum, maximum, average = calculate_statistics([10, 20, 30])
print(minimum, maximum, average)
```

This is tuple packing and unpacking, not three independent return
channels.

For a larger or more descriptive result, consider a dictionary or a
dataclass:

``` python
from dataclasses import dataclass


@dataclass
class Statistics:
    minimum: float
    maximum: float
    average: float


def statistics(values):
    return Statistics(
        minimum=min(values),
        maximum=max(values),
        average=sum(values) / len(values),
    )
```

### 2.4 Functions that return `None`

A function without an explicit `return` returns `None`.

``` python
def log_message(message):
    print(message)


result = log_message("System started")
print(result)  # None
```

An empty `return` also returns `None`:

``` python
def stop_if_invalid(value):
    if value < 0:
        return
    print(value)
```

Do not confuse printing with returning. `print()` writes text to an
output stream; `return` provides a value to the caller.

### 2.5 Early returns and guard clauses

Guard clauses handle invalid or exceptional cases near the beginning of
a function.

``` python
def percentage(part, total):
    if total == 0:
        raise ValueError("total must not be zero")

    return part / total * 100
```

Guard clauses reduce deeply nested conditionals and make the main path
easier to read.

------------------------------------------------------------------------

## 3. Function parameter types

Python supports several parameter kinds. Understanding their order and
calling rules is essential for designing reliable APIs.

### 3.1 Positional-or-keyword parameters

These can be supplied by position or by name.

``` python
def describe_person(name, age):
    return f"{name} is {age} years old"


print(describe_person("Ravi", 25))
print(describe_person(name="Ravi", age=25))
print(describe_person("Ravi", age=25))
```

### 3.2 Positional arguments

Positional arguments are matched to parameters by their order.

``` python
def subtract(a, b):
    return a - b


print(subtract(10, 3))  # 7
```

Order matters: `subtract(3, 10)` returns `-7`.

### 3.3 Keyword arguments

Keyword arguments identify parameters by name.

``` python
def create_user(username, active, role):
    return {
        "username": username,
        "active": active,
        "role": role,
    }


user = create_user(
    role="admin",
    username="neha",
    active=True,
)
```

Keyword arguments improve readability when a function has several
parameters.

### 3.4 Default parameter values

A default value is used when the caller omits that argument.

``` python
def greet(name, greeting="Hello"):
    return f"{greeting}, {name}!"


print(greet("Aman"))             # Hello, Aman!
print(greet("Aman", "Namaste"))  # Namaste, Aman!
```

Parameters with defaults must follow parameters without defaults among
positional-or-keyword parameters.

``` python
# Invalid syntax:
# def connect(timeout=10, host):
#     pass
```

Use:

``` python
def connect(host, timeout=10):
    ...
```

### 3.5 The mutable default argument problem

Default argument expressions are evaluated once, when the `def`
statement executes—not each time the function is called.

This can cause unexpected state sharing:

``` python
def add_item(item, items=[]):
    items.append(item)
    return items


print(add_item("pen"))   # ['pen']
print(add_item("book"))  # ['pen', 'book']
```

Both calls use the same list object.

**Preferred pattern:** use `None` as the sentinel and create a new
mutable object inside the function.

``` python
def add_item(item, items=None):
    if items is None:
        items = []

    items.append(item)
    return items


print(add_item("pen"))   # ['pen']
print(add_item("book"))  # ['book']
```

If a caller intentionally supplies a list, the function above mutates
that supplied list. Decide whether mutation is part of the function’s
contract.

### 3.6 Keyword-only parameters

A `*` in the parameter list makes following parameters keyword-only.

``` python
def create_connection(host, *, port=5432, timeout=10):
    return host, port, timeout


create_connection("localhost", port=3306)
# create_connection("localhost", 3306)  # TypeError
```

Keyword-only parameters make important configuration explicit and
prevent accidental positional mistakes.

### 3.7 Positional-only parameters

A `/` marks parameters before it as positional-only.

``` python
def divide(numerator, denominator, /):
    return numerator / denominator


print(divide(10, 2))
# divide(numerator=10, denominator=2)  # TypeError
```

Positional-only parameters are useful when parameter names are
implementation details or when an API wants to prevent keyword use.

### 3.8 Combining parameter kinds

A function can use positional-only, positional-or-keyword, variadic, and
keyword-only parameters.

``` python
def configure(host, /, username, *roles, timeout=30, **options):
    return {
        "host": host,
        "username": username,
        "roles": roles,
        "timeout": timeout,
        "options": options,
    }


config = configure(
    "db.internal",
    "service_user",
    "reader",
    "writer",
    timeout=15,
    tls=True,
    retries=3,
)
```

Parameter ordering rules:

1.  Positional-only parameters appear before `/`.
2.  Positional-or-keyword parameters follow `/` and precede `*` or
    `*args`.
3.  `*args` collects additional positional arguments.
4.  Parameters after a bare `*` or `*args` are keyword-only.
5.  `**kwargs` collects additional keyword arguments and appears last.

### 3.9 Parameter-kind reference

| Parameter form   | Kind                               | How caller supplies it                      |
|------------------|------------------------------------|---------------------------------------------|
| `x`              | Positional-or-keyword              | By position or keyword                      |
| `x=10`           | Positional-or-keyword with default | By position, keyword, or omitted            |
| `/`              | Separator                          | Makes preceding parameters positional-only  |
| `*args`          | Variadic positional                | Extra positional arguments become a tuple   |
| `*`              | Separator                          | Makes following parameters keyword-only     |
| `x` after `*`    | Keyword-only                       | Must be supplied by keyword                 |
| `x=10` after `*` | Keyword-only with default          | Keyword or omitted                          |
| `**kwargs`       | Variadic keyword                   | Extra keyword arguments become a dictionary |

------------------------------------------------------------------------

## 4. `*args`, `**kwargs` and argument unpacking

### 4.1 `*args`: variable positional arguments

The name `args` is conventional; the asterisks provide the behavior.
Extra positional arguments are collected into a tuple.

``` python
def total(*numbers):
    return sum(numbers)


print(total(10, 20))       # 30
print(total(1, 2, 3, 4))   # 10
print(total())             # 0
```

The tuple is local to the function call.

### 4.2 `**kwargs`: variable keyword arguments

Extra keyword arguments are collected into a dictionary.

``` python
def build_profile(**details):
    for key, value in details.items():
        print(f"{key}: {value}")


build_profile(name="Meera", city="Pune", profession="Engineer")
```

### 4.3 Combining `*args` and `**kwargs`

``` python
def inspect_request(method, *paths, **options):
    print("Method:", method)
    print("Paths:", paths)
    print("Options:", options)


inspect_request(
    "GET",
    "/users",
    "/orders",
    timeout=5,
    retry=True,
)
```

### 4.4 Unpacking iterables with `*`

The `*` operator can unpack an iterable into positional arguments.

``` python
def add(a, b, c):
    return a + b + c


values = [10, 20, 30]
print(add(*values))  # 60
```

It also works in collection displays:

``` python
first = [1, 2]
second = [3, 4]

combined = [*first, *second]
print(combined)  # [1, 2, 3, 4]
```

### 4.5 Unpacking mappings with `**`

``` python
def connect(host, port, secure):
    return host, port, secure


settings = {
    "host": "localhost",
    "port": 8443,
    "secure": True,
}

print(connect(**settings))
```

Dictionary displays can merge mappings:

``` python
defaults = {"timeout": 10, "retries": 2}
custom = {"timeout": 30, "debug": True}

options = {**defaults, **custom}
print(options)
# {'timeout': 30, 'retries': 2, 'debug': True}
```

When duplicate keys occur in a dictionary display, later values override
earlier ones.

### 4.6 Duplicate and unexpected arguments

``` python
def send(message, priority):
    ...


# Invalid: priority is supplied twice.
# send("Hello", 1, priority=2)

# Invalid: unknown keyword.
# send("Hello", urgency=1)
```

Python raises `TypeError` when argument binding cannot satisfy the
function signature.

------------------------------------------------------------------------

## 5. Argument passing and object identity

Python’s argument-passing model is often described as **call by object
sharing** or **call by assignment**.

A function parameter becomes a local name bound to the object supplied
by the caller. Python does not automatically copy the object.

### 5.1 Rebinding a parameter

``` python
def replace_value(value):
    value = 100


number = 10
replace_value(number)

print(number)  # 10
```

The local name `value` is rebound. The caller’s name `number` is
unaffected.

### 5.2 Mutating a shared mutable object

``` python
def append_value(items):
    items.append(100)


numbers = [1, 2, 3]
append_value(numbers)

print(numbers)  # [1, 2, 3, 100]
```

The parameter and caller name refer to the same list, so mutation is
visible to the caller.

### 5.3 Rebinding versus mutation

| Operation                  | Example                  | Visible through caller’s reference? |
|----------------------------|--------------------------|-------------------------------------|
| Rebind local parameter     | `items = []`             | No, not by itself                   |
| Mutate shared list         | `items.append(5)`        | Yes                                 |
| Mutate shared dictionary   | `config["debug"] = True` | Yes                                 |
| Rebind immutable parameter | `count = count + 1`      | No                                  |
| Return a new object        | `return items + [5]`     | Caller can use returned object      |

### 5.4 Design implications

A function should make its mutation behavior clear.

Prefer one of these deliberate contracts:

- **Pure transformation:** accept input and return a new result without
  changing the input.
- **In-place operation:** intentionally mutate a supplied object and
  document it.
- **Command:** perform an action, such as writing a file, and return a
  useful status or result.

Avoid surprising callers by silently mutating objects that appear to be
inputs only.

------------------------------------------------------------------------

## 6. Function design, contracts and documentation

### 6.1 One clear responsibility

A function should generally perform one cohesive task.

Less clear:

``` python
def process_user(data):
    # Validate, save to database, send email, print report,
    # calculate statistics, and update unrelated state.
    ...
```

A more maintainable design separates responsibilities:

``` python
def validate_user(data):
    ...


def save_user(data):
    ...


def send_welcome_email(user):
    ...


def register_user(data):
    validate_user(data)
    user = save_user(data)
    send_welcome_email(user)
    return user
```

### 6.2 Function contract

A function contract describes:

- **Purpose:** what the function does.
- **Inputs:** accepted parameters and constraints.
- **Outputs:** return value and its meaning.
- **Side effects:** changes to external state, files, databases, or
  objects.
- **Errors:** exceptions that may be raised.
- **Invariants:** conditions that must remain true.

### 6.3 Docstrings

A docstring is a string literal placed first in a function body. It
documents the function and is available through `__doc__`.

``` python
def calculate_discount(price, percentage):
    """Return the price after applying a percentage discount.

    Args:
        price: Original non-negative price.
        percentage: Discount percentage from 0 through 100.

    Returns:
        The discounted price.

    Raises:
        ValueError: If price or percentage is outside its valid range.
    """
    if price < 0:
        raise ValueError("price cannot be negative")
    if not 0 <= percentage <= 100:
        raise ValueError("percentage must be between 0 and 100")

    return price * (1 - percentage / 100)
```

A useful docstring explains behavior that is not obvious from the
function name and signature. Do not merely restate every line of code.

### 6.4 Avoid excessive parameters

A function with many unrelated parameters can be difficult to call and
maintain. Group related configuration into a dataclass or configuration
object when appropriate.

``` python
from dataclasses import dataclass


@dataclass
class RetryPolicy:
    attempts: int = 3
    delay_seconds: float = 1.0
    backoff: float = 2.0


def run_with_policy(operation, policy: RetryPolicy):
    ...
```

Do not introduce a class merely to avoid a small, clear parameter list.
Choose the simplest interface that communicates the domain.

------------------------------------------------------------------------

## 7. Scope and namespaces

A **namespace** maps names to objects. A **scope** is the region in
which a name can be resolved.

Python resolves names using the LEGB rule.

### 7.1 LEGB rule

| Letter | Scope     | Description                                |
|--------|-----------|--------------------------------------------|
| L      | Local     | Names assigned inside the current function |
| E      | Enclosing | Names in enclosing function scopes         |
| G      | Global    | Names defined at the module level          |
| B      | Built-in  | Names provided by the `builtins` module    |

Python searches these scopes in this order when resolving an ordinary
unqualified name.

### 7.2 Local scope

``` python
def calculate():
    result = 25
    print(result)


calculate()
# print(result)  # NameError
```

`result` is local to the function.

### 7.3 Global scope

A module-level name is global to functions defined in that module.

``` python
tax_rate = 0.18


def calculate_tax(amount):
    return amount * tax_rate


print(calculate_tax(1000))
```

Reading a global name does not require a declaration.

### 7.4 Assignment creates a local binding by default

If a name is assigned anywhere in a function body, Python generally
treats it as local throughout that function unless declared `global` or
`nonlocal`.

``` python
count = 10


def update():
    # print(count)  # UnboundLocalError
    count = 20
    return count
```

The assignment makes `count` local inside `update()`. The earlier read
would attempt to read the uninitialized local variable, producing
`UnboundLocalError`.

### 7.5 The `global` statement

`global` tells Python that assignments to a name in the current function
should bind the module-level name.

``` python
counter = 0


def increment():
    global counter
    counter += 1


increment()
print(counter)  # 1
```

Use `global` sparingly. Shared mutable module state makes behavior
harder to test and reason about.

### 7.6 The `nonlocal` statement

`nonlocal` refers to a binding in the nearest enclosing function scope
where that name exists. It does not refer to the module-level global
scope.

``` python
def make_counter():
    count = 0

    def increment():
        nonlocal count
        count += 1
        return count

    return increment


counter = make_counter()
print(counter())  # 1
print(counter())  # 2
```

A `nonlocal` name must already be bound in an enclosing function scope.
Otherwise Python raises `SyntaxError`.

### 7.7 `global` versus `nonlocal`

| Feature                        | `global`                             | `nonlocal`                          |
|--------------------------------|--------------------------------------|-------------------------------------|
| Refers to                      | Module-level binding                 | Nearest enclosing function binding  |
| Typical use                    | Module state                         | Closure state                       |
| Requires existing binding?     | Assignment can create module binding | Yes, in an enclosing function scope |
| Changes local name resolution? | Yes                                  | Yes                                 |

### 7.8 Built-in scope and shadowing

``` python
print(len("Python"))  # Uses built-in len

len = 100
# print(len("Python"))  # TypeError: 'int' object is not callable
```

Avoid naming variables after built-ins such as `list`, `str`, `sum`,
`id`, or `max`. Such shadowing hides the built-in name in the current
scope.

------------------------------------------------------------------------

## 8. Names, bindings and lifetime

A variable is a name bound to an object; it is not a box that
permanently contains a value.

``` python
first = [1, 2]
second = first

second.append(3)
print(first)  # [1, 2, 3]
```

Both names refer to the same list.

### 8.1 Local names and object lifetime

When a function returns, its local names cease to be available through
that function’s local scope. Objects referenced only by those names may
become eligible for garbage collection, but objects can remain alive if
references escape.

``` python
def create_message():
    message = "Hello"
    return message


saved = create_message()
print(saved)  # Hello
```

The returned string remains available through `saved`.

### 8.2 `locals()` and `globals()`

These built-ins expose mappings related to the current local and global
namespaces.

``` python
language = "Python"


def inspect_names():
    version = 3
    print(locals())
    print("language" in globals())


inspect_names()
```

Treat these primarily as inspection tools. Do not build ordinary
application logic around modifying the dictionary returned by
`locals()`.

------------------------------------------------------------------------

## 9. Nested functions and closures

A nested function is defined inside another function.

``` python
def outer():
    message = "Hello from outer"

    def inner():
        print(message)

    inner()


outer()
```

The inner function can access names from its enclosing function scope.

### 9.1 What is a closure?

A **closure** is a function together with references to variables from
its enclosing lexical scope. It allows a function to retain access to
those variables after the outer function has returned.

``` python
def make_multiplier(factor):
    def multiply(number):
        return number * factor

    return multiply


double = make_multiplier(2)
triple = make_multiplier(3)

print(double(10))  # 20
print(triple(10))  # 30
```

Each returned function retains access to its own `factor` binding.

### 9.2 Inspecting closure variables

``` python
def make_power(exponent):
    def power(base):
        return base ** exponent

    return power


square = make_power(2)

print(square.__closure__)
print(square.__code__.co_freevars)
```

`__closure__` contains closure cells when free variables are captured.
`co_freevars` lists the relevant free-variable names.

These attributes are useful for learning and debugging; normal
application code should not depend on low-level closure internals.

### 9.3 Late binding in closures

Closures capture bindings, not a snapshot of the value at the exact
moment a nested function is created.

A common loop example:

``` python
functions = []

for number in range(3):
    functions.append(lambda: number)


print([function() for function in functions])
# [2, 2, 2]
```

All three lambdas look up the same `number` binding when called, after
the loop has completed.

Capture the current value using a default argument:

``` python
functions = []

for number in range(3):
    functions.append(lambda number=number: number)


print([function() for function in functions])
# [0, 1, 2]
```

Or use a helper function to create a separate enclosing scope for each
value.

### 9.4 Practical closure: configurable validation

``` python
def minimum_length(limit):
    def validate(value):
        return len(value) >= limit

    return validate


at_least_8 = minimum_length(8)

print(at_least_8("Python"))       # False
print(at_least_8("Programming"))  # True
```

Closures are useful for callbacks, configuration, decorators, and
lightweight stateful behavior.

------------------------------------------------------------------------

## 10. Recursion

**Recursion** occurs when a function calls itself directly or indirectly
to solve a problem by reducing it into smaller instances of the same
problem.

A recursive solution needs:

1.  **Base case:** a condition that stops recursion.
2.  **Recursive case:** a step that reduces the problem toward the base
    case.
3.  **Progress:** each recursive call must move closer to termination.

### 10.1 Factorial using recursion

For a non-negative integer (n):

\[ n! =
\]

``` python
def factorial(n):
    if n < 0:
        raise ValueError("n must be non-negative")

    if n == 0:
        return 1

    return n * factorial(n - 1)


print(factorial(5))  # 120
```

The base case is `n == 0`. The recursive case reduces `n` by one.

### 10.2 Call-stack trace

For `factorial(4)`, calls are nested:

``` text
factorial(4)
    4 * factorial(3)
        3 * factorial(2)
            2 * factorial(1)
                1 * factorial(0)
                    returns 1
                returns 1
            returns 2
        returns 6
    returns 24
```

Each active call has its own local execution state. The runtime must
remember where to resume after the nested call returns.

### 10.3 Sum of the first n natural numbers

``` python
def recursive_sum(n):
    if n < 0:
        raise ValueError("n must be non-negative")

    if n == 0:
        return 0

    return n + recursive_sum(n - 1)


print(recursive_sum(5))  # 15
```

For this problem, an iterative loop or the formula (n(n+1)/2) is usually
more efficient. The recursive version is useful for understanding
recursion.

### 10.4 Fibonacci sequence

A simple mathematical definition is:

\[ F(n) =
\]

Naive implementation:

``` python
def fibonacci(n):
    if n < 0:
        raise ValueError("n must be non-negative")

    if n < 2:
        return n

    return fibonacci(n - 1) + fibonacci(n - 2)
```

This implementation repeats many calculations. Its time complexity grows
exponentially, approximately (O(2^n)).

### 10.5 Memoization improves recursive Fibonacci

Memoization stores results so repeated subproblems do not need to be
recomputed.

``` python
from functools import lru_cache


@lru_cache(maxsize=None)
def fibonacci_memoized(n):
    if n < 0:
        raise ValueError("n must be non-negative")

    if n < 2:
        return n

    return fibonacci_memoized(n - 1) + fibonacci_memoized(n - 2)


print(fibonacci_memoized(40))
```

With caching, the time complexity becomes (O(n)), with (O(n)) cached
results and recursion depth.

### 10.6 Recursion on nested structures

Recursion is natural when data is recursively structured, such as nested
lists or trees.

``` python
def flatten(nested):
    result = []

    for item in nested:
        if isinstance(item, list):
            result.extend(flatten(item))
        else:
            result.append(item)

    return result


print(flatten([1, [2, [3, 4]], 5]))
# [1, 2, 3, 4, 5]
```

This example handles lists as nested containers. A production
implementation should define how it treats tuples, strings,
dictionaries, cycles, and custom iterables.

### 10.7 Recursion depth and `RecursionError`

Python limits interpreter recursion depth to protect the interpreter
stack.

``` python
import sys

print(sys.getrecursionlimit())
```

Excessive recursion can raise `RecursionError`. Do not increase the
recursion limit casually: a very high value can risk a crash due to the
underlying stack.

Python does not generally perform tail-call optimization. A
tail-recursive function still consumes Python call frames.

### 10.8 Tail recursion

A recursive call is in tail position when its result is returned
directly, without further work by the current call.

``` python
def factorial_tail(n, accumulator=1):
    if n < 0:
        raise ValueError("n must be non-negative")

    if n == 0:
        return accumulator

    return factorial_tail(n - 1, accumulator * n)
```

This is tail-recursive, but Python does not optimize it into a loop. For
large inputs, use iteration.

### 10.9 Recursion versus iteration

| Aspect               | Recursion                                       | Iteration                                  |
|----------------------|-------------------------------------------------|--------------------------------------------|
| Repetition mechanism | Function calls                                  | Loops                                      |
| State                | Call frames and parameters                      | Variables in the current frame             |
| Stack usage          | Usually grows with recursion depth              | Usually constant for simple loops          |
| Natural fit          | Trees, divide-and-conquer, recursive structures | Sequential repetition and accumulation     |
| Main risk            | Recursion depth and repeated work               | Incorrect loop conditions or state updates |
| Python performance   | Function-call overhead                          | Usually faster for simple repetition       |

### 10.10 When to choose recursion

Choose recursion when it makes the structure of the problem
substantially clearer—for example, tree traversal or divide-and-conquer
algorithms. Prefer iteration when recursion depth may be large or the
iterative form is simpler and more efficient.

------------------------------------------------------------------------

## 11. First-class functions and higher-order functions

Python treats functions as first-class objects.

A function can be:

- Assigned to a variable.
- Passed as an argument.
- Returned from another function.
- Stored in a list, tuple, or dictionary.
- Created dynamically as a closure or lambda.

### 11.1 Passing a function as an argument

``` python
def apply_operation(operation, value):
    return operation(value)


def double(number):
    return number * 2


print(apply_operation(double, 10))  # 20
```

Notice that `double` is passed without parentheses. `double(10)` would
call it immediately.

### 11.2 Returning a function

``` python
def get_operation(name):
    if name == "square":
        return lambda value: value ** 2
    if name == "cube":
        return lambda value: value ** 3
    raise ValueError("Unknown operation")


operation = get_operation("square")
print(operation(5))  # 25
```

### 11.3 Higher-order functions

A **higher-order function** accepts one or more functions as arguments,
returns a function, or both.

Examples from Python’s standard library include `sorted()` with `key=`,
`map()`, `filter()`, and decorators.

``` python
names = ["zara", "Aman", "neha"]

result = sorted(names, key=str.casefold)
print(result)
```

The `key` parameter receives a function that computes a comparison key
for each item.

------------------------------------------------------------------------

## 12. Lambda expressions

A `lambda` expression creates a small anonymous function.

Syntax:

``` python
lambda parameters: expression
```

A lambda body must be a single expression. It cannot contain ordinary
statements such as `return`, `for`, or `while`.

``` python
square = lambda number: number ** 2

print(square(6))  # 36
```

Equivalent named function:

``` python
def square(number):
    return number ** 2
```

### 12.1 Lambda with multiple parameters

``` python
add = lambda a, b: a + b
print(add(10, 20))  # 30
```

### 12.2 Lambda with `sorted()`

``` python
students = [
    {"name": "Aman", "score": 82},
    {"name": "Neha", "score": 95},
    {"name": "Ravi", "score": 88},
]

ranked = sorted(students, key=lambda student: student["score"], reverse=True)
```

### 12.3 When to use lambda

Use lambda for short, local expressions where a named function would add
unnecessary ceremony.

Prefer `def` when:

- The logic needs multiple statements.
- The behavior deserves a meaningful reusable name.
- A docstring or annotations would improve the interface.
- Debugging and stack traces benefit from a descriptive function name.

------------------------------------------------------------------------

## 13. Functional programming techniques

Functional programming emphasizes composing computations from functions
and managing state and side effects deliberately. Python is a
multi-paradigm language: it supports functional techniques without
requiring every program to be purely functional.

### 13.1 Pure functions

A pure function has two important properties:

1.  Its result depends only on its explicit inputs.
2.  It has no observable side effects.

``` python
def area_rectangle(width, height):
    return width * height
```

For the same inputs, this function returns the same result and does not
modify external state.

A function that reads the current time or a global variable is not pure
because its output may depend on hidden external state.

### 13.2 Side effects

A side effect is an observable interaction beyond returning a value.

Examples:

- Modifying a global variable.
- Mutating an object supplied by the caller.
- Writing to a file.
- Sending a network request.
- Printing to the console.
- Updating a database.

Side effects are necessary in real applications. Good design isolates
them at clear boundaries.

### 13.3 Referential transparency

An expression is referentially transparent when it can be replaced by
its value without changing program behavior.

For a pure function:

``` python
result = area_rectangle(5, 4)
```

The call can be replaced by `20` without changing the meaning of the
surrounding computation, assuming the function definition remains
unchanged.

### 13.4 Immutability and functional style

Avoiding mutation can make data flow easier to reason about.

``` python
def add_tag(tags, new_tag):
    return [*tags, new_tag]


original = ["python", "backend"]
updated = add_tag(original, "automation")

print(original)  # ['python', 'backend']
print(updated)   # ['python', 'backend', 'automation']
```

This creates a new list rather than modifying the input.

### 13.5 Function composition

Function composition combines small functions so that the output of one
becomes the input of another.

``` python
def strip_text(value):
    return value.strip()


def normalize_case(value):
    return value.casefold()


def normalize_name(value):
    return normalize_case(strip_text(value))


print(normalize_name("  PyThOn  "))  # python
```

A reusable composition helper:

``` python
def compose(*functions):
    def composed(value):
        for function in reversed(functions):
            value = function(value)
        return value

    return composed


normalize = compose(str.casefold, str.strip)
print(normalize("  PyThOn  "))  # python
```

Here `compose(f, g)` means apply `g` first, then `f`.

### 13.6 `map()`

`map(function, iterable)` applies a function to each item and returns an
iterator.

``` python
numbers = [1, 2, 3, 4]

squares = map(lambda number: number ** 2, numbers)

print(list(squares))  # [1, 4, 9, 16]
```

`map()` is lazy: values are produced as the iterator is consumed.

A list comprehension is often more readable in Python:

``` python
squares = [number ** 2 for number in numbers]
```

### 13.7 `filter()`

`filter(function, iterable)` yields items for which the predicate
returns a truthy value.

``` python
numbers = [1, 2, 3, 4, 5, 6]

even_numbers = filter(lambda number: number % 2 == 0, numbers)

print(list(even_numbers))  # [2, 4, 6]
```

Equivalent comprehension:

``` python
even_numbers = [number for number in numbers if number % 2 == 0]
```

### 13.8 `functools.reduce()`

`reduce()` repeatedly combines items using a two-argument function.

``` python
from functools import reduce

numbers = [1, 2, 3, 4]

product = reduce(lambda accumulated, item: accumulated * item, numbers, 1)
print(product)  # 24
```

The optional initial value is the starting accumulator. Prefer built-ins
such as `sum()`, `min()`, `max()`, or `math.prod()` when they express
the operation directly.

### 13.9 Functional tools comparison

| Tool                 | Purpose                                       | Result                   |
|----------------------|-----------------------------------------------|--------------------------|
| `map()`              | Transform each item                           | Iterator                 |
| `filter()`           | Keep items passing a predicate                | Iterator                 |
| `reduce()`           | Accumulate items into one result              | Single accumulated value |
| List comprehension   | Transform or filter into a list               | List                     |
| Generator expression | Lazily produce transformed or filtered values | Generator iterator       |
| `sorted()`           | Return a sorted list                          | List                     |

### 13.10 `any()` and `all()`

`any()` returns `True` if at least one item is truthy. `all()` returns
`True` if every item is truthy.

``` python
scores = [70, 82, 91]

print(any(score >= 90 for score in scores))  # True
print(all(score >= 40 for score in scores))  # True
```

Both short-circuit: they stop as soon as the result is determined.

### 13.11 `itertools` for functional iteration

The `itertools` module provides efficient iterator-building tools.

``` python
from itertools import chain, islice

combined = chain([1, 2], [3, 4])
print(list(combined))  # [1, 2, 3, 4]

first_three = islice(range(100), 3)
print(list(first_three))  # [0, 1, 2]
```

Use iterator tools when they make data flow clearer or avoid unnecessary
intermediate collections.

------------------------------------------------------------------------

## 14. Decorators

A **decorator** is a callable that takes a function (or another
callable) and returns a replacement or wrapper callable. Decorators
provide a reusable way to add behavior around existing functions.

The `@decorator` syntax is equivalent to rebinding the function name to
the result of the decorator call.

### 14.1 A simple decorator

``` python
def announce(function):
    def wrapper():
        print("Starting function")
        result = function()
        print("Function completed")
        return result

    return wrapper


@announce
def greet():
    print("Hello!")


greet()
```

Conceptually:

``` python
def greet():
    print("Hello!")


greet = announce(greet)
```

### 14.2 General-purpose decorator with `*args` and `**kwargs`

A reusable wrapper should usually accept arbitrary positional and
keyword arguments.

``` python
def announce(function):
    def wrapper(*args, **kwargs):
        print(f"Calling {function.__name__}")
        result = function(*args, **kwargs)
        print("Call finished")
        return result

    return wrapper


@announce
def add(a, b):
    return a + b


print(add(10, 20))
```

The wrapper forwards the caller’s arguments and returns the wrapped
function’s result.

### 14.3 Preserve metadata with `functools.wraps`

Without metadata preservation, the decorated function’s visible name and
docstring may be replaced by those of `wrapper`.

``` python
from functools import wraps


def announce(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        print(f"Calling {function.__name__}")
        return function(*args, **kwargs)

    return wrapper
```

`@wraps` copies important metadata and sets `__wrapped__`, helping
documentation tools and introspection.

### 14.4 Timing decorator

``` python
from functools import wraps
from time import perf_counter


def measure_time(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        start = perf_counter()
        try:
            return function(*args, **kwargs)
        finally:
            elapsed = perf_counter() - start
            print(f"{function.__name__}: {elapsed:.6f} seconds")

    return wrapper


@measure_time
def compute():
    return sum(range(1_000_000))


compute()
```

The `finally` block ensures timing is reported even if the wrapped
function raises an exception. The exception still propagates.

### 14.5 Decorators with arguments

A decorator with configuration requires an outer function that accepts
the configuration and returns the actual decorator.

``` python
from functools import wraps


def repeat(times):
    if times < 0:
        raise ValueError("times must be non-negative")

    def decorator(function):
        @wraps(function)
        def wrapper(*args, **kwargs):
            result = None
            for _ in range(times):
                result = function(*args, **kwargs)
            return result

        return wrapper

    return decorator


@repeat(3)
def greet(name):
    print(f"Hello, {name}!")


greet("Asha")
```

### 14.6 Stacking decorators

Decorators can be stacked:

``` python
@decorator_a
@decorator_b
def task():
    pass
```

This is equivalent to:

``` python
task = decorator_a(decorator_b(task))
```

The decorator closest to the function is applied first.

### 14.7 Class-based decorators

A class instance can act as a decorator when it implements `__call__`.

``` python
from functools import update_wrapper


class CountCalls:
    def __init__(self, function):
        self.function = function
        self.calls = 0
        update_wrapper(self, function)

    def __call__(self, *args, **kwargs):
        self.calls += 1
        return self.function(*args, **kwargs)


@CountCalls
def greet(name):
    return f"Hello, {name}"


print(greet("Asha"))
print(greet.calls)  # 1
```

A class-based decorator is useful when the decorator needs to maintain
state. Be aware that a stateful decorator instance is shared wherever
that decorated function object is shared.

### 14.8 Decorator design cautions

- Use `functools.wraps` for ordinary function wrappers.
- Preserve return values and exception behavior unless intentionally
  changing the contract.
- Avoid hiding expensive or surprising behavior inside decorators.
- Document decorator order when stacking changes semantics.
- Consider concurrency if a decorator stores mutable shared state.
- Ensure wrappers preserve the intended signature when introspection is
  important.

------------------------------------------------------------------------

## 15. Type hints and function annotations

Type hints document expected types and help static analysis tools.
Python does not automatically enforce ordinary annotations at runtime.

### 15.1 Basic annotations

``` python
def greet(name: str) -> str:
    return f"Hello, {name}!"
```

`name: str` annotates the parameter. `-> str` annotates the return
value.

### 15.2 Common annotations

``` python
def calculate_total(prices: list[float]) -> float:
    return sum(prices)


def find_user(user_id: int) -> dict[str, str] | None:
    ...
```

The union operator `|` expresses alternatives in modern Python versions.

### 15.3 Optional values

In modern Python, `str | None` means a value may be a string or `None`.

``` python
def display_name(name: str | None) -> str:
    if name is None:
        return "Anonymous"
    return name
```

### 15.4 Type aliases

``` python
UserId = int


def load_user(user_id: UserId) -> dict[str, object]:
    ...
```

A type alias gives a domain-specific name to a type expression. For more
complex aliases, `typing.TypeAlias` can make the intent explicit.

### 15.5 `Any` versus `object`

- `Any` disables many static type checks for that value.
- `object` represents an arbitrary Python object, but operations
  generally require narrowing or validation.

Use `Any` only when dynamic typing is genuinely necessary. Prefer
precise types where practical.

### 15.6 `TypeVar` and generic functions

A type variable expresses a relationship between input and output types.

``` python
from typing import TypeVar

T = TypeVar("T")


def first_item(items: list[T]) -> T:
    return items[0]
```

A type checker can infer that the returned item has the same element
type as the input list.

For empty lists, this function raises `IndexError`; the type annotation
does not remove the need to define runtime behavior.

### 15.7 `Callable`

`Callable` describes a callable interface.

``` python
from collections.abc import Callable


def apply_twice(function: Callable[[int], int], value: int) -> int:
    return function(function(value))


def increment(number: int) -> int:
    return number + 1


print(apply_twice(increment, 5))  # 7
```

### 15.8 Runtime annotations

``` python
def add(a: int, b: int) -> int:
    return a + b


print(add.__annotations__)
```

Annotations are metadata. They are not a substitute for runtime
validation at trust boundaries such as user input, files, or network
requests.

------------------------------------------------------------------------

## 16. Function introspection and signatures

Python provides tools for inspecting callable objects.

``` python
import inspect


def create_user(name: str, active: bool = True) -> dict:
    return {"name": name, "active": active}


print(inspect.signature(create_user))
print(inspect.getdoc(create_user))
```

### 16.1 Binding arguments to a signature

``` python
signature = inspect.signature(create_user)
bound = signature.bind("Asha", active=False)

print(bound.arguments)
```

`Signature.bind()` checks whether arguments fit the callable signature
and raises `TypeError` if they do not. `bind_partial()` allows required
parameters to remain unbound.

### 16.2 Useful function attributes

| Attribute         | Purpose                                |
|-------------------|----------------------------------------|
| `__name__`        | Function name                          |
| `__qualname__`    | Qualified name                         |
| `__doc__`         | Docstring                              |
| `__annotations__` | Annotation mapping                     |
| `__defaults__`    | Tuple of positional parameter defaults |
| `__kwdefaults__`  | Mapping of keyword-only defaults       |
| `__module__`      | Module where the function was defined  |
| `__code__`        | Code object                            |
| `__closure__`     | Closure cells, if present              |

Treat implementation-level attributes carefully. Prefer `inspect` for
supported introspection tasks.

------------------------------------------------------------------------

## 17. Error handling in functions

Functions should communicate failure clearly. Choose between returning a
documented result, raising an exception, or using a result object based
on the API contract.

### 17.1 Validate inputs and raise meaningful exceptions

``` python
def withdraw(balance: float, amount: float) -> float:
    if amount <= 0:
        raise ValueError("amount must be positive")

    if amount > balance:
        raise ValueError("insufficient funds")

    return balance - amount
```

### 17.2 Do not hide errors

Avoid broad exception handling that silently turns every failure into a
plausible value:

``` python
def unsafe_convert(value):
    try:
        return int(value)
    except Exception:
        return 0
```

This hides programming errors and makes invalid input indistinguishable
from a valid zero.

Prefer handling the expected exception:

``` python
def safe_convert(value: str) -> int | None:
    try:
        return int(value)
    except ValueError:
        return None
```

The `None` result is appropriate only if the caller’s contract treats
conversion failure as an expected absence. Otherwise, let the exception
propagate.

### 17.3 Exception boundaries

Catch exceptions at the layer that can make a meaningful decision—such
as a user-interface boundary, job runner, or request handler—not
indiscriminately inside every helper function.

------------------------------------------------------------------------

## 18. Testing functions

Small functions are easier to test because they have limited
responsibilities and explicit inputs and outputs.

### 18.1 Basic assertions

``` python
def is_even(number):
    return number % 2 == 0


assert is_even(2) is True
assert is_even(3) is False
```

Assertions are useful for simple checks and internal invariants. They
are not a replacement for a test framework in a production test suite.

### 18.2 Unit tests with `unittest`

``` python
import unittest


def is_even(number):
    return number % 2 == 0


class TestIsEven(unittest.TestCase):
    def test_even_number(self):
        self.assertTrue(is_even(8))

    def test_odd_number(self):
        self.assertFalse(is_even(7))


if __name__ == "__main__":
    unittest.main()
```

Run the file directly or discover tests using the standard `unittest`
tooling.

### 18.3 Test categories

| Test category  | What it checks                                  |
|----------------|-------------------------------------------------|
| Happy path     | Typical valid inputs                            |
| Boundary       | Minimum, maximum, empty, or zero values         |
| Invalid input  | Expected exceptions or error results            |
| Type-related   | Inputs of supported and unsupported types       |
| Regression     | Previously fixed defects remain fixed           |
| Property-based | General properties across many generated inputs |

### 18.4 Test pure functions and side effects separately

Pure functions are straightforward to test using input-output
assertions. For functions that write files, call APIs, or mutate shared
state, isolate dependencies and test the observable behavior.

------------------------------------------------------------------------

## 19. Performance and optimization

Do not optimize functions based only on intuition. Measure
representative workloads.

### 19.1 Use `timeit`

``` python
from timeit import timeit


loop_time = timeit(
    "sum(range(1000))",
    number=10_000,
)

print(loop_time)
```

`timeit` is useful for small, repeatable timing comparisons. Benchmark
equivalent work under comparable conditions.

### 19.2 Use `cProfile`

``` python
import cProfile


def workload():
    return sum(number * number for number in range(100_000))


cProfile.run("workload()")
```

Profiling helps identify where a program spends time. Optimize the
actual bottleneck, not the most visually complicated function.

### 19.3 Memoization with `lru_cache`

``` python
from functools import lru_cache


@lru_cache(maxsize=256)
def expensive_calculation(number):
    return number ** 5


print(expensive_calculation(12))
print(expensive_calculation.cache_info())
```

Caching is appropriate when repeated calls with the same hashable
arguments can reuse a valid result. Do not cache functions whose results
depend on changing external state unless the cache is invalidated
correctly.

### 19.4 Performance considerations

- Prefer clear built-ins and standard-library functions.
- Avoid unnecessary work and repeated conversions.
- Use generators when streaming is useful.
- Avoid deep recursion for large input sizes.
- Cache only when repeated computation justifies memory use.
- Consider algorithmic complexity before micro-optimizing syntax.

------------------------------------------------------------------------

## 20. Common mistakes and best practices

| Mistake                                   | Why it is problematic                       | Better approach                                         |
|-------------------------------------------|---------------------------------------------|---------------------------------------------------------|
| Using mutable default values              | State leaks across calls                    | Use `None` and create a new object                      |
| Confusing `print()` with `return`         | Caller receives `None`                      | Return the value when it is part of the function result |
| Mutating input unexpectedly               | Caller state changes silently               | Document mutation or return a new object                |
| Using many global variables               | Hidden dependencies                         | Pass dependencies explicitly                            |
| Forgetting a recursion base case          | Infinite recursion until failure            | Define and test base cases                              |
| Using recursion for huge linear workloads | Recursion depth and call overhead           | Use iteration                                           |
| Writing complex lambdas                   | Hard to read and debug                      | Use a named `def`                                       |
| Using `map()` for side effects            | Obscures intent and lazy execution          | Use a loop                                              |
| Catching every exception                  | Hides defects                               | Catch specific expected exceptions                      |
| Omitting `functools.wraps`                | Wrapper metadata replaces original metadata | Apply `@wraps`                                          |
| Treating type hints as runtime validation | Invalid values can still arrive             | Validate untrusted inputs                               |
| Creating oversized functions              | Difficult to test and maintain              | Extract cohesive helpers                                |

### 20.1 A practical function-design checklist

Before finalizing a function, ask:

1.  Does its name describe the behavior?
2.  Does it have one cohesive responsibility?
3.  Are required parameters and defaults sensible?
4.  Are mutable defaults avoided?
5.  Is mutation intentional and documented?
6.  Does it return a useful value?
7.  Are invalid inputs handled consistently?
8.  Are exceptions meaningful?
9.  Are type hints useful and accurate?
10. Is the docstring focused on the contract?
11. Can it be tested independently?
12. Is its performance appropriate for expected input sizes?

------------------------------------------------------------------------

## 21. Practical labs

Complete these labs by writing the code yourself before checking the
examples. Use descriptive names, type hints where useful, docstrings for
public functions, and tests for edge cases.

### Lab 1 — Basic function toolkit

Create functions for:

- Addition, subtraction, multiplication, and division.
- Maximum of two values.
- Checking whether a number is even.
- Converting Celsius to Fahrenheit.

Requirements:

- Use parameters and return values.
- Raise `ValueError` for division by zero.
- Test positive, negative, and zero inputs.

### Lab 2 — Parameter binding laboratory

Create a function with:

- One positional-only parameter.
- Two positional-or-keyword parameters.
- One `*args` parameter.
- Two keyword-only parameters.
- One `**kwargs` parameter.

Call it using valid argument combinations. Then write examples that
intentionally cause `TypeError` and explain why.

### Lab 3 — Mutable default argument investigation

1.  Implement a function with a list default.
2.  Call it multiple times.
3.  Inspect the surprising shared state.
4.  Rewrite it using `None`.
5.  Add a test proving independent calls receive independent lists.

### Lab 4 — Scope experiments

Write examples that demonstrate:

- Local variables.
- Global reads.
- A `global` assignment.
- An enclosing variable.
- A `nonlocal` assignment.
- Built-in name shadowing.

For each example, predict the output or exception before running it.

### Lab 5 — Closure-based counter

Implement `make_counter(start=0, step=1)`.

Requirements:

- Return a function that increments and returns the current count.
- Use `nonlocal`.
- Support independent counters.
- Add a reset operation or design a closure that returns both
  `increment` and `reset` functions.

### Lab 6 — Recursive algorithms

Implement and test:

- Factorial.
- Sum of digits.
- Greatest common divisor using Euclid’s algorithm.
- Recursive string reversal.
- Recursive binary search over a sorted list.

For each function, define the base case and state the time and space
complexity.

### Lab 7 — Fibonacci comparison

Implement:

1.  Naive recursive Fibonacci.
2.  Memoized recursive Fibonacci.
3.  Iterative Fibonacci.

Compare correctness and runtime for increasing values. Explain why naive
recursion repeats work and why memoization changes the complexity.

### Lab 8 — Functional data pipeline

Given a list of dictionaries representing employees:

- Filter active employees.
- Select employees with salary above a threshold.
- Normalize names.
- Sort by salary descending.
- Produce a list of display strings.

Implement the pipeline once using comprehensions and built-ins, and once
using `map()` and `filter()`. Compare readability.

### Lab 9 — Function composition

Implement a generic `compose()` helper. Use it to combine:

- Whitespace trimming.
- Case folding.
- Punctuation removal.
- Token normalization.

Test the order of composition and explain why order matters.

### Lab 10 — Decorator toolkit

Implement decorators for:

- Logging function calls.
- Measuring execution time.
- Counting calls.
- Retrying a function a limited number of times after a selected
  exception.

Requirements:

- Use `functools.wraps`.
- Preserve return values.
- Preserve exception behavior after the retry limit.
- Test with functions that succeed and fail.

### Lab 11 — Typed utility library

Create a small module containing:

- `clamp(value, minimum, maximum)`.
- `mean(values)`.
- `first_or_none(values)`.
- `group_by(items, key_function)`.

Add type hints and docstrings. Define behavior for empty input and
invalid ranges.

### Lab 12 — Mini project: command-line text analyzer

Build a text analyzer with separate functions:

- Read a UTF-8 text file.
- Count lines, words, and code points.
- Find the most frequent words.
- Search for a phrase.
- Return a structured report.
- Display the report.

Requirements:

- Keep file I/O separate from analysis logic.
- Make analysis functions independently testable.
- Handle missing files and decoding errors.
- Avoid global mutable state.
- Use type hints and clear exception handling.

------------------------------------------------------------------------

## 22. Conceptual review questions

1.  What problem does a function solve in a program?
2.  What is the difference between a parameter and an argument?
3.  What does a function return when it has no explicit `return`?
4.  Why is `print()` not equivalent to `return`?
5.  What is the difference between positional and keyword arguments?
6.  What does `/` mean in a function signature?
7.  What does a bare `*` mean in a function signature?
8.  What are `*args` and `**kwargs`?
9.  Why are mutable default arguments dangerous?
10. Explain call by object sharing.
11. What is the difference between rebinding and mutation?
12. Explain the LEGB name-resolution rule.
13. Why can a local assignment cause `UnboundLocalError`?
14. What is the difference between `global` and `nonlocal`?
15. What is a closure?
16. Explain late binding in closures.
17. What are the base case and recursive case?
18. Why is naive recursive Fibonacci inefficient?
19. Why does Python not make tail recursion constant-space?
20. What makes a function higher-order?
21. What is the difference between `map()` and a list comprehension?
22. What does `reduce()` do?
23. What is a pure function?
24. What is a side effect?
25. What does `functools.wraps` preserve?
26. Why are type hints not runtime validation?
27. When should a function raise an exception instead of returning
    `None`?
28. Why should performance be measured before optimization?

------------------------------------------------------------------------

## 23. Predict the output

Predict each result before executing the code.

### Question 1

``` python
def show(value):
    value = value + 5
    return value


number = 10
print(show(number))
print(number)
```

### Question 2

``` python
def collect(item, values=None):
    if values is None:
        values = []
    values.append(item)
    return values


print(collect("A"))
print(collect("B"))
```

### Question 3

``` python
x = 10


def example():
    x = 20
    return x


print(example())
print(x)
```

### Question 4

``` python
def outer():
    count = 0

    def inner():
        nonlocal count
        count += 1
        return count

    return inner


counter = outer()
print(counter(), counter(), counter())
```

### Question 5

``` python
functions = []

for value in range(3):
    functions.append(lambda value=value: value)


print([function() for function in functions])
```

### Question 6

``` python
def operation(a, /, b, *, c):
    return a + b + c


print(operation(1, 2, c=3))
```

### Question 7

``` python
from functools import reduce

print(reduce(lambda a, b: a + b, [1, 2, 3, 4], 10))
```

### Question 8

``` python
def outer():
    message = "Python"

    def inner():
        return message.lower()

    return inner


function = outer()
print(function())
```

------------------------------------------------------------------------

## 24. Debugging exercises

Identify the problem and correct each snippet.

### Exercise 1 — Missing return

``` python
def square(number):
    result = number ** 2


print(square(5))
```

### Exercise 2 — Mutable default

``` python
def add_name(name, names=[]):
    names.append(name)
    return names
```

### Exercise 3 — Local/global confusion

``` python
count = 0


def increment():
    count += 1
```

### Exercise 4 — Infinite recursion

``` python
def countdown(number):
    print(number)
    return countdown(number - 1)
```

### Exercise 5 — Decorator drops the result

``` python
def logger(function):
    def wrapper(*args, **kwargs):
        print("Calling")
        function(*args, **kwargs)

    return wrapper
```

### Exercise 6 — Metadata loss

``` python
def decorate(function):
    def wrapper(*args, **kwargs):
        return function(*args, **kwargs)
    return wrapper
```

Improve this decorator so the wrapped function’s name and docstring are
preserved.

### Exercise 7 — Wrong function passed

``` python
def apply(function, value):
    return function(value)


def double(number):
    return number * 2


print(apply(double(5), 10))
```

Explain why the call fails and correct it.

### Exercise 8 — Unsafe exception handling

``` python
def parse_number(value):
    try:
        return int(value)
    except:
        return 0
```

Replace the bare handler with a deliberate error policy.

------------------------------------------------------------------------

## 25. Programming challenges

Complete these without looking at a solution first.

1.  Write a function that returns the second-largest distinct number in
    a sequence.
2.  Write a function that checks whether a string is a palindrome under
    a clearly defined normalization policy.
3.  Write a function that groups words by their first letter.
4.  Implement binary search recursively and iteratively.
5.  Implement merge sort recursively.
6.  Implement quicksort and analyze its average and worst-case
    complexity.
7.  Write a closure that creates a configurable tax calculator.
8.  Write a decorator that validates argument values before calling a
    function.
9.  Write a decorator that caches results and explain how it differs
    from `lru_cache`.
10. Implement a retry decorator with configurable attempts and exception
    types.
11. Build a pipeline that transforms records using small pure functions.
12. Implement a tree traversal using recursion, then compare it with an
    explicit stack.
13. Write a function that accepts another function and applies it to
    each item while preserving input order.
14. Design a typed API for a shopping-cart total calculator.
15. Refactor a long procedural program into small functions with
    explicit dependencies.

------------------------------------------------------------------------

## 26. Chapter checkpoint

You should now be able to:

- [ ] Define and call functions.
- [ ] Distinguish parameters from arguments.
- [ ] Return values and multiple results.
- [ ] Use positional and keyword arguments.
- [ ] Define default, positional-only, and keyword-only parameters.
- [ ] Use `*args` and `**kwargs`.
- [ ] Unpack sequences and mappings into calls.
- [ ] Explain object sharing, rebinding, and mutation.
- [ ] Avoid mutable default argument bugs.
- [ ] Explain local, enclosing, global, and built-in scopes.
- [ ] Use `global` and `nonlocal` appropriately.
- [ ] Create and inspect closures.
- [ ] Explain late binding and capture loop values correctly.
- [ ] Design recursive functions with valid base cases.
- [ ] Compare recursion and iteration.
- [ ] Use higher-order functions and lambda expressions.
- [ ] Apply `map()`, `filter()`, `reduce()`, `any()`, and `all()`.
- [ ] Write decorators with `functools.wraps`.
- [ ] Add useful type hints and docstrings.
- [ ] Test, debug, and profile functions.
- [ ] Build a modular text analyzer using functions.

------------------------------------------------------------------------

## 27. Summary

Functions are the foundation of modular Python programming. A
well-designed function has a clear responsibility, an understandable
signature, explicit inputs and outputs, and predictable side effects.

Python’s parameter system supports positional-only,
positional-or-keyword, keyword-only, and variadic arguments. Default
values are evaluated once at function definition time, which is why
mutable defaults should generally be avoided.

Name resolution follows LEGB: local, enclosing, global, and built-in.
Nested functions can retain access to enclosing bindings through
closures. The `nonlocal` statement allows a nested function to rebind an
enclosing function’s variable.

Recursion solves a problem through smaller instances of itself. It is
especially natural for recursive structures, but Python does not
optimize tail calls, so iteration is often safer for deep repetition.

Functions are first-class objects. Higher-order functions, closures,
lambdas, iterators, and decorators enable powerful functional
techniques. Pure functions and deliberate side-effect boundaries improve
testability and reasoning. Type hints and docstrings communicate
interfaces, while tests and profiling validate behavior and performance.

The goal is not to use every advanced feature. The goal is to select the
simplest function design that makes behavior explicit, reliable,
testable, and maintainable.

------------------------------------------------------------------------

## 28. Further reading

Use the official documentation as the primary reference:

- Python Tutorial — Defining Functions:
  https://docs.python.org/3/tutorial/controlflow.html#defining-functions
- Python Tutorial — More on Defining Functions:
  https://docs.python.org/3/tutorial/controlflow.html#more-on-defining-functions
- Python Execution Model — Naming and Binding:
  https://docs.python.org/3/reference/executionmodel.html
- Python Language Reference — Function Definitions:
  https://docs.python.org/3/reference/compound_stmts.html#function-definitions
- Python Standard Library — `functools`:
  https://docs.python.org/3/library/functools.html
- Python Standard Library — `inspect`:
  https://docs.python.org/3/library/inspect.html
- Python Standard Library — `itertools`:
  https://docs.python.org/3/library/itertools.html
- Python Standard Library — `typing`:
  https://docs.python.org/3/library/typing.html
- Python Standard Library — `unittest`:
  https://docs.python.org/3/library/unittest.html
- Python Standard Library — `timeit`:
  https://docs.python.org/3/library/timeit.html
- Python Standard Library — `cProfile`:
  https://docs.python.org/3/library/profile.html

------------------------------------------------------------------------

**End of Chapter 09**
