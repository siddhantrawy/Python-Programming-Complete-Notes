# Chapter 12 — Exceptions, Assertions and Defensive Programming

------------------------------------------------------------------------

## Chapter learning objectives

After completing this chapter, you will be able to:

1.  Explain the difference between syntax errors, runtime exceptions,
    and logical errors.
2.  Understand Python’s exception hierarchy and common built-in
    exceptions.
3.  Use `try`, `except`, `else`, and `finally` correctly.
4.  Catch specific exceptions without hiding programming defects.
5.  Raise exceptions deliberately with `raise`.
6.  Preserve exception context and chain exceptions using
    `raise ... from ...`.
7.  Define custom exception classes and design useful exception
    hierarchies.
8.  Understand exception propagation and stack traces.
9.  Use `assert` appropriately and understand why assertions are not
    input validation.
10. Validate function arguments, external data, and application state.
11. Apply defensive programming without creating excessive complexity.
12. Use context managers and cleanup patterns for reliable resource
    management.
13. Design error boundaries for libraries, services, and command-line
    applications.
14. Log exceptions with useful diagnostic context while protecting
    sensitive data.
15. Test success paths, failure paths, and exception contracts.
16. Build robust programs that fail clearly, safely, and predictably.

------------------------------------------------------------------------

## 1. Errors and failures in Python

A program can fail in different ways. Understanding the category of a
failure helps determine the correct response.

### 1.1 Syntax errors

A syntax error occurs when Python cannot parse source code according to
the language grammar.

``` python
if True
    print("Hello")
```

The missing colon prevents the program from being parsed.

Typical syntax-related exceptions include:

- `SyntaxError`
- `IndentationError`
- `TabError`

These are generally detected before the affected code executes.

### 1.2 Runtime exceptions

An exception is an event raised while Python is executing a program.

``` python
number = 10 / 0
```

This raises `ZeroDivisionError`.

Other examples:

``` python
int("hello")          # ValueError
items = [1, 2, 3]
items[10]             # IndexError
person = {"name": "Asha"}
person["age"]         # KeyError
```

Runtime exceptions can be handled with exception-handling statements.

### 1.3 Logical errors

A logical error occurs when a program runs but produces an incorrect
result.

``` python
def calculate_area(length, width):
    return length + width  # Incorrect formula


print(calculate_area(5, 4))
```

No exception is raised, but the result is wrong. Logical errors require
correct requirements, reasoning, testing, and review. Exception handling
alone cannot fix them.

### 1.4 Error categories compared

| Category              | Meaning                                    | Example                | Typical response                         |
|-----------------------|--------------------------------------------|------------------------|------------------------------------------|
| Syntax error          | Source code cannot be parsed               | Missing colon          | Correct the source                       |
| Runtime exception     | An operation cannot complete normally      | Division by zero       | Handle or propagate appropriately        |
| Logical error         | Program executes but behavior is incorrect | Wrong formula          | Test and correct logic                   |
| Environmental failure | External resource or system is unavailable | File permission denied | Retry, report, or recover if appropriate |
| Invalid input         | Input violates an expected contract        | Negative quantity      | Validate and reject clearly              |

------------------------------------------------------------------------

## 2. The Python exception hierarchy

Python exceptions are classes arranged in an inheritance hierarchy. Most
application exceptions derive from `Exception`.

A simplified view:

``` text
BaseException
├── BaseExceptionGroup
├── GeneratorExit
├── KeyboardInterrupt
├── SystemExit
└── Exception
    ├── ArithmeticError
    │   ├── FloatingPointError
    │   ├── OverflowError
    │   └── ZeroDivisionError
    ├── AssertionError
    ├── AttributeError
    ├── BufferError
    ├── EOFError
    ├── ImportError
    │   └── ModuleNotFoundError
    ├── LookupError
    │   ├── IndexError
    │   └── KeyError
    ├── MemoryError
    ├── NameError
    │   └── UnboundLocalError
    ├── OSError
    │   ├── FileNotFoundError
    │   ├── PermissionError
    │   └── TimeoutError
    ├── RuntimeError
    │   ├── NotImplementedError
    │   └── RecursionError
    ├── SyntaxError
    │   └── IndentationError
    ├── TypeError
    ├── ValueError
    └── Warning
```

This is a simplified diagram, not a complete listing of every built-in
exception.

### 2.1 Why the hierarchy matters

Because exceptions inherit from parent classes, a handler can catch a
whole category.

``` python
try:
    result = 10 / 0
except ArithmeticError:
    print("An arithmetic operation failed")
```

`ZeroDivisionError` is a subclass of `ArithmeticError`, so this handler
catches it.

Prefer the most specific exception that the program can meaningfully
handle.

### 2.2 `BaseException` versus `Exception`

`BaseException` is the root of the built-in exception hierarchy.
`KeyboardInterrupt`, `SystemExit`, and `GeneratorExit` derive directly
from it rather than from `Exception`.

Most application code should catch `Exception`, not `BaseException`.

``` python
try:
    perform_operation()
except Exception as error:
    handle_operation_failure(error)
```

Catching `BaseException` can intercept user interruption and
process-exit signals. Only use it for specialized infrastructure that
must perform cleanup and then re-raise.

------------------------------------------------------------------------

## 3. Common built-in exceptions

| Exception             | Typical cause                            | Example                                |
|-----------------------|------------------------------------------|----------------------------------------|
| `TypeError`           | Operation receives an inappropriate type | `"5" + 2`                              |
| `ValueError`          | Correct type but unacceptable value      | `int("abc")`                           |
| `ZeroDivisionError`   | Division by zero                         | `10 / 0`                               |
| `IndexError`          | Sequence index is out of range           | `[1][5]`                               |
| `KeyError`            | Mapping key is missing                   | `{"a": 1}["b"]`                        |
| `AttributeError`      | Object lacks requested attribute         | `None.upper()`                         |
| `NameError`           | Name is not defined                      | `print(unknown)`                       |
| `UnboundLocalError`   | Local variable is used before assignment | Local scope issue                      |
| `FileNotFoundError`   | Required file does not exist             | Opening a missing file                 |
| `PermissionError`     | Operation is not permitted               | Reading a protected file               |
| `ImportError`         | Import operation cannot complete         | Requested name unavailable             |
| `ModuleNotFoundError` | Module cannot be located                 | Importing absent package               |
| `AssertionError`      | An assertion condition is false          | `assert total >= 0`                    |
| `StopIteration`       | Iterator has no next item                | Calling `next()` on exhausted iterator |
| `RecursionError`      | Maximum recursion depth is exceeded      | Unbounded recursion                    |
| `TimeoutError`        | Operation exceeds a timeout              | Timed-out system operation             |

Do not memorize examples as fixed rules: the actual exception depends on
the operation and its inputs.

### 3.1 `TypeError` versus `ValueError`

This distinction is especially useful when designing APIs.

``` python
def set_age(age):
    if not isinstance(age, int):
        raise TypeError("age must be an integer")

    if age < 0:
        raise ValueError("age cannot be negative")
```

- `TypeError`: the kind of object is inappropriate.
- `ValueError`: the object has an appropriate type, but its value is
  unacceptable.

The distinction is a convention, not an absolute rule. Follow the
contract of the operation being implemented.

------------------------------------------------------------------------

## 4. Basic exception handling with `try` and `except`

Use `try` for operations that may fail in an expected, recoverable way.

``` python
try:
    age = int(input("Enter your age: "))
except ValueError:
    print("Please enter a valid integer")
else:
    print(f"Age: {age}")
```

The `except` block runs only if a matching exception is raised in the
associated `try` suite.

### 4.1 Catch a specific exception

``` python
try:
    number = int("abc")
except ValueError:
    print("The input is not a valid integer")
```

This is preferable to catching every possible exception when only
invalid numeric text is expected.

### 4.2 Catch multiple exception types

``` python
try:
    with open("config.txt", encoding="utf-8") as file:
        value = int(file.read())
except (FileNotFoundError, PermissionError):
    print("The configuration file cannot be accessed")
except ValueError:
    print("The configuration does not contain an integer")
```

Each handler should represent a failure that the program knows how to
respond to.

### 4.3 Bind the exception object

``` python
try:
    result = 10 / 0
except ZeroDivisionError as error:
    print(type(error).__name__)
    print(error)
```

The exception object can provide a message, type, and other diagnostic
information.

### 4.4 Avoid bare `except`

Discouraged:

``` python
try:
    process_data()
except:
    print("Something failed")
```

A bare handler catches exceptions derived from `BaseException`,
including `KeyboardInterrupt` and `SystemExit`.

Prefer:

``` python
try:
    process_data()
except Exception as error:
    print(f"Processing failed: {error}")
```

Even `except Exception` is too broad if the program can handle only a
narrow set of failures. Catch what you can actually recover from.

### 4.5 Do not use exceptions for ordinary branching unnecessarily

Exceptions are appropriate for exceptional conditions, not as a
replacement for every conditional.

Less clear:

``` python
try:
    value = mapping["status"]
except KeyError:
    value = "unknown"
```

If a default is the intended behavior, this may be clearer:

``` python
value = mapping.get("status", "unknown")
```

However, if the missing key indicates a violated data contract, raising
or handling `KeyError` may be appropriate.

------------------------------------------------------------------------

## 5. `else` and `finally`

Python supports four major clauses in a `try` statement: `try`,
`except`, `else`, and `finally`.

### 5.1 The `else` clause

The `else` suite executes only if the `try` suite completes without
raising an exception.

``` python
try:
    number = int("42")
except ValueError:
    print("Invalid number")
else:
    print("Conversion succeeded:", number)
```

Put statements that should run only after successful completion in
`else`. This keeps the protected region small and avoids accidentally
catching exceptions raised by success-path code.

### 5.2 The `finally` clause

The `finally` suite executes as control leaves the `try` statement,
whether an exception occurred or not.

``` python
file = None

try:
    file = open("data.txt", encoding="utf-8")
    content = file.read()
finally:
    if file is not None:
        file.close()
```

For files, prefer `with`; the example demonstrates the cleanup role of
`finally`.

### 5.3 Execution flow

| Situation                         |                       `except` |                           `else` | `finally` |
|-----------------------------------|-------------------------------:|---------------------------------:|----------:|
| No exception                      |                             No |                              Yes |       Yes |
| Matching exception handled        |                            Yes |                               No |       Yes |
| Non-matching exception propagates |            No matching handler |                               No |       Yes |
| `return` leaves the `try` suite   | No, unless an exception occurs | Depends on successful completion |       Yes |

### 5.4 A complete example

``` python
def read_integer(path):
    try:
        with open(path, encoding="utf-8") as file:
            raw_value = file.read().strip()
    except FileNotFoundError:
        print("Input file is missing")
        raise
    else:
        return int(raw_value)
    finally:
        print("Read attempt finished")
```

If `int()` raises `ValueError`, the `finally` suite still executes. The
`except FileNotFoundError` handler does not catch that conversion error
because it occurs in the `else` suite.

### 5.5 Avoid returning from `finally`

A `return` in `finally` can suppress an exception or override an earlier
return value.

Bad:

``` python
def calculate():
    try:
        return 10 / 0
    finally:
        return 0
```

The `ZeroDivisionError` is suppressed. Do not use `return`, `break`, or
`continue` in `finally` to override pending control flow. Keep `finally`
focused on cleanup.

------------------------------------------------------------------------

## 6. Raising exceptions deliberately

Use `raise` when an operation cannot fulfill its contract.

``` python
def withdraw(balance, amount):
    if amount <= 0:
        raise ValueError("amount must be positive")

    if amount > balance:
        raise ValueError("insufficient balance")

    return balance - amount
```

### 6.1 Raise a built-in exception

Choose a type that communicates the failure:

``` python
def square_root_input(value):
    if not isinstance(value, (int, float)):
        raise TypeError("value must be numeric")

    if value < 0:
        raise ValueError("value must be non-negative")

    return value ** 0.5
```

### 6.2 Re-raise the current exception

Inside an exception handler, bare `raise` re-raises the active exception
with its traceback.

``` python
try:
    load_configuration()
except OSError:
    log_configuration_failure()
    raise
```

This records or performs a local action without pretending the failure
was resolved.

### 6.3 Raising a new exception

``` python
def parse_port(text):
    try:
        port = int(text)
    except ValueError:
        raise ValueError("port must be an integer") from None

    if not 1 <= port <= 65535:
        raise ValueError("port must be between 1 and 65535")

    return port
```

`from None` suppresses display of the original exception context. Use it
only when hiding the lower-level detail improves the public error
message and does not remove information needed for diagnosis.

------------------------------------------------------------------------

## 7. Exception chaining and context

When an exception is raised while another exception is being handled,
Python records the relationship.

### 7.1 Implicit exception context

``` python
try:
    int("not-a-number")
except ValueError:
    raise RuntimeError("Could not load numeric setting")
```

The new `RuntimeError` has the original `ValueError` as its context.
Tracebacks normally display both.

### 7.2 Explicit chaining with `raise ... from ...`

``` python
def load_port(text):
    try:
        return int(text)
    except ValueError as error:
        raise RuntimeError("Invalid port configuration") from error
```

The `__cause__` attribute points to the explicitly chained exception.

### 7.3 Suppressing context with `from None`

``` python
try:
    int("abc")
except ValueError:
    raise ValueError("Configuration field 'port' must be numeric") from None
```

This suppresses the display of the implicit context. The original
context may still be available through exception attributes.

### 7.4 When to chain exceptions

Use chaining when translating a low-level failure into a higher-level
domain error.

For example:

``` text
OSError
  └── cannot read configuration file

ConfigurationError
  └── application cannot load its configuration
```

The caller sees the domain-level problem while the traceback preserves
the underlying cause.

------------------------------------------------------------------------

## 8. Exception propagation and stack traces

If an exception is not handled in the current function, it propagates to
the caller.

``` python
def divide(a, b):
    return a / b


def calculate():
    return divide(10, 0)


def main():
    calculate()


main()
```

The traceback shows the call path that led to the exception.

### 8.1 Call stack and propagation

``` text
main()
  └── calculate()
        └── divide(10, 0)
              └── ZeroDivisionError
```

Python searches outward through the active call stack for a matching
handler. If no handler is found, the exception becomes an unhandled
exception and the program reports a traceback.

### 8.2 Read a traceback from the bottom

The final line usually identifies the exception type and message.
Earlier frames show the sequence of calls.

When diagnosing a traceback:

1.  Read the exception type and message.
2.  Find the innermost relevant application frame.
3.  Inspect the values and assumptions at that line.
4.  Trace the call path outward.
5.  Determine whether the exception should be fixed, handled, or
    propagated.

### 8.3 Preserve traceback information

Use bare `raise` to re-raise the active exception.

Avoid:

``` python
except Exception as error:
    raise error
```

This can alter the traceback presentation by adding the re-raise
location. Use `raise` when re-raising the same exception.

------------------------------------------------------------------------

## 9. Custom exception classes

Built-in exceptions cover common failure categories. Applications often
need domain-specific exceptions that express business or library
concepts.

### 9.1 Define a custom exception

``` python
class InsufficientFundsError(Exception):
    pass
```

Use it:

``` python
def withdraw(balance, amount):
    if amount > balance:
        raise InsufficientFundsError("Not enough funds")

    return balance - amount
```

### 9.2 Build an exception hierarchy

``` python
class InventoryError(Exception):
    """Base class for inventory domain failures."""


class ProductNotFoundError(InventoryError):
    """Raised when a product does not exist."""


class InsufficientStockError(InventoryError):
    """Raised when requested stock is unavailable."""


class InvalidQuantityError(InventoryError):
    """Raised when a quantity is invalid."""
```

Callers can catch one domain-level category:

``` python
try:
    reserve_product("P-100", 5)
except InventoryError as error:
    report_inventory_failure(error)
```

Or handle a specific condition:

``` python
try:
    reserve_product("P-100", 5)
except InsufficientStockError:
    offer_backorder()
except ProductNotFoundError:
    show_unknown_product()
```

### 9.3 Custom exceptions with attributes

Use attributes when callers need structured diagnostic information.

``` python
class InsufficientStockError(Exception):
    def __init__(self, sku, requested, available):
        self.sku = sku
        self.requested = requested
        self.available = available

        super().__init__(
            f"{sku}: requested {requested}, available {available}"
        )
```

Caller:

``` python
try:
    reserve_product("P-100", 8)
except InsufficientStockError as error:
    print(error.sku)
    print(error.requested)
    print(error.available)
```

Structured attributes are more reliable than forcing callers to parse an
error-message string.

### 9.4 Custom exception design guidelines

- Derive application exceptions from `Exception`.
- Use a meaningful base exception for a library or domain.
- Give each subclass a clear semantic purpose.
- Keep messages concise and actionable.
- Store structured details in attributes when useful.
- Do not create a large hierarchy for trivial distinctions.
- Document which exceptions public functions may raise.

------------------------------------------------------------------------

## 10. Assertions

An assertion checks an internal assumption that should be true if the
program is correct.

``` python
def average(values):
    assert len(values) > 0
    return sum(values) / len(values)
```

If the condition is false, Python raises `AssertionError`.

### 10.1 Assertion syntax

``` python
assert condition
assert condition, "diagnostic message"
```

Example:

``` python
assert total >= 0, "Internal invariant violated"
```

### 10.2 Assertions represent programmer assumptions

Assertions are useful for:

- Internal invariants.
- Preconditions that are guaranteed by trusted internal callers.
- Postconditions during development.
- Detecting impossible states.
- Checking assumptions in algorithms.

They are not a replacement for validating external input.

### 10.3 Assertions can be disabled

Python can run with optimization enabled:

``` bash
python -O program.py
```

Under optimization, assertion statements are removed. Therefore, this is
unsafe:

``` python
def create_user(age):
    assert age >= 0
    return User(age)
```

A caller can pass a negative age, and the check may not run under `-O`.

Use explicit validation:

``` python
def create_user(age):
    if age < 0:
        raise ValueError("age cannot be negative")

    return User(age)
```

### 10.4 Assertions versus explicit validation

| Aspect                          | Assertion                  | Explicit validation                     |
|---------------------------------|----------------------------|-----------------------------------------|
| Main purpose                    | Check internal assumptions | Enforce a runtime contract              |
| Can be disabled with `-O`       | Yes                        | No                                      |
| Appropriate for untrusted input | No                         | Yes                                     |
| Typical failure                 | `AssertionError`           | Specific exception such as `ValueError` |
| Production contract             | Should not be relied on    | Appropriate                             |

### 10.5 Do not use assertions for side effects

Bad:

``` python
assert save_record(record)
```

If assertions are disabled, `save_record()` is not called. Keep side
effects outside assertions.

Better:

``` python
saved = save_record(record)
assert saved is True
```

Even here, the assertion is only an internal diagnostic; the save
operation itself always executes.

------------------------------------------------------------------------

## 11. Defensive programming

Defensive programming means designing software to detect invalid
assumptions and handle foreseeable failures at system boundaries.

It does not mean adding a `try` block around every statement.

### 11.1 Core principles

1.  Validate data at trust boundaries.
2.  Make function contracts explicit.
3.  Reject invalid states early.
4.  Use types and domain models to represent valid states.
5.  Keep error handling close to the layer that can respond
    meaningfully.
6.  Preserve diagnostic context.
7.  Avoid silently swallowing failures.
8.  Use safe defaults only when the default is semantically correct.
9.  Keep resource ownership explicit.
10. Test both successful and failing behavior.

### 11.2 Validate external input

``` python
def create_account(username, age):
    if not isinstance(username, str):
        raise TypeError("username must be a string")

    normalized_username = username.strip()

    if not normalized_username:
        raise ValueError("username cannot be empty")

    if not isinstance(age, int) or isinstance(age, bool):
        raise TypeError("age must be an integer")

    if age < 18:
        raise ValueError("account holder must be at least 18")

    return {
        "username": normalized_username,
        "age": age,
    }
```

Notice that `bool` is a subclass of `int`, so a strict integer contract
may need to reject booleans explicitly.

### 11.3 Validate once at the boundary

If untrusted data enters through an API, file, command line, or user
interface, validate it before passing it into core business logic.

A useful architecture is:

``` text
Untrusted input
      |
      v
Parsing and validation
      |
      v
Trusted domain values
      |
      v
Business logic
      |
      v
Persistence / external systems
```

Do not repeatedly validate the same invariant in every internal function
unless the function is independently public or the invariant can change.

### 11.4 Fail fast

Fail fast means reporting an invalid condition near the point where it
is detected, rather than allowing it to create confusing downstream
behavior.

``` python
def calculate_discount(price, percentage):
    if price < 0:
        raise ValueError("price cannot be negative")

    if not 0 <= percentage <= 100:
        raise ValueError("percentage must be between 0 and 100")

    return price * percentage / 100
```

Fail-fast behavior improves diagnosis, but do not reject values that are
valid under the actual business rules.

### 11.5 Defensive checks versus defensive clutter

Too many redundant checks can make code harder to understand and
maintain.

Avoid checking the same guaranteed invariant at every line. Establish
clear boundaries and contracts, then let internal code rely on those
contracts.

------------------------------------------------------------------------

## 12. Input validation strategies

### 12.1 Type validation

``` python
def send_message(message):
    if not isinstance(message, str):
        raise TypeError("message must be a string")
```

Use `isinstance()` when subclasses are acceptable. Exact type comparison
with `type(value) is T` should be reserved for cases where subclassing
is intentionally disallowed.

### 12.2 Range validation

``` python
def set_percentage(value):
    if not 0 <= value <= 100:
        raise ValueError("percentage must be between 0 and 100")
```

If the function expects a numeric type, validate that contract as well.

### 12.3 Collection validation

``` python
def calculate_total(prices):
    if not isinstance(prices, (list, tuple)):
        raise TypeError("prices must be a list or tuple")

    if not prices:
        raise ValueError("prices cannot be empty")

    for price in prices:
        if not isinstance(price, (int, float)) or isinstance(price, bool):
            raise TypeError("every price must be numeric")

        if price < 0:
            raise ValueError("prices cannot be negative")

    return sum(prices)
```

For real financial systems, consider `decimal.Decimal` rather than
binary floating-point values.

### 12.4 Schema validation

For structured input such as JSON, validation should check:

- Required keys.
- Unexpected keys, if the contract forbids them.
- Field types.
- Allowed values.
- Numeric ranges.
- String length and format.
- Relationships between fields.
- Version and compatibility requirements.

Parsing JSON proves only that the text is syntactically valid JSON. It
does not prove that the resulting object is valid application data.

### 12.5 Validation libraries

For large data contracts, a schema or validation library can reduce
repetitive code. Examples include Pydantic and jsonschema. Choose a
library based on the project’s requirements and keep validation rules
explicit and testable.

------------------------------------------------------------------------

## 13. Resource cleanup and context managers

Resources such as files, sockets, locks, and database connections must
be released reliably.

### 13.1 Prefer `with`

``` python
with open("data.txt", encoding="utf-8") as file:
    content = file.read()
```

The context manager ensures cleanup on normal exit and exception exit.

### 13.2 Multiple resources

``` python
with (
    open("input.txt", encoding="utf-8") as source,
    open("output.txt", "w", encoding="utf-8") as destination,
):
    for line in source:
        destination.write(line.upper())
```

Parenthesized multiple context managers are supported in modern Python.
The traditional comma-separated form is also common.

### 13.3 `contextlib` utilities

`contextlib` provides tools for creating and composing context managers.

``` python
from contextlib import contextmanager


@contextmanager
def managed_resource():
    print("Acquire")
    try:
        yield "resource"
    finally:
        print("Release")


with managed_resource() as resource:
    print(resource)
```

The `finally` suite runs when the context exits, including when an
exception is raised inside the `with` block.

### 13.4 Cleanup should not hide the primary failure

If cleanup itself raises an exception, it can affect which exception is
ultimately observed. Use well-designed context managers and cleanup
methods that handle their own expected cleanup failures appropriately.

------------------------------------------------------------------------

## 14. Error handling at application boundaries

Different layers have different responsibilities.

### 14.1 Library code

A library should generally:

- Validate its public API.
- Raise documented exceptions.
- Preserve useful causes.
- Avoid printing error messages directly.
- Avoid terminating the process.
- Avoid swallowing errors without an explicit recovery contract.

Example:

``` python
def parse_quantity(text):
    try:
        quantity = int(text)
    except ValueError as error:
        raise ValueError("quantity must be an integer") from error

    if quantity <= 0:
        raise ValueError("quantity must be positive")

    return quantity
```

### 14.2 Command-line application

A CLI can translate exceptions into user-friendly messages and exit
statuses.

``` python
import sys


def main():
    try:
        run_application()
    except FileNotFoundError as error:
        print(f"Input file not found: {error}", file=sys.stderr)
        return 2
    except ValueError as error:
        print(f"Invalid input: {error}", file=sys.stderr)
        return 2

    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

The CLI boundary is an appropriate place to convert internal failures
into process exit codes.

### 14.3 Service boundary

A web or service layer should translate domain exceptions into
protocol-appropriate responses.

For example:

| Domain condition            | Possible HTTP response |
|-----------------------------|-----------------------:|
| Invalid request data        |             400 or 422 |
| Authentication required     |                    401 |
| Permission denied           |                    403 |
| Resource not found          |                    404 |
| Conflicting state           |                    409 |
| Unexpected internal failure |                    500 |

The exact status depends on the API contract. Do not expose stack traces
or internal implementation details to external clients.

### 14.4 Error boundaries

An error boundary is a layer where failures are translated, logged,
retried, or reported to the caller.

A good system has deliberate boundaries rather than arbitrary handlers
scattered throughout the code.

------------------------------------------------------------------------

## 15. Logging exceptions

Logging records diagnostic information for operators and developers.

``` python
import logging

logger = logging.getLogger(__name__)

try:
    load_data()
except OSError:
    logger.exception("Could not load application data")
    raise
```

`logger.exception()` records the current exception traceback and should
normally be called inside an exception handler.

### 15.1 Logging levels

| Level      | Typical purpose                                  |
|------------|--------------------------------------------------|
| `DEBUG`    | Detailed diagnostic information                  |
| `INFO`     | Normal application milestones                    |
| `WARNING`  | Unexpected but recoverable condition             |
| `ERROR`    | Operation failed                                 |
| `CRITICAL` | Severe failure threatening application operation |

### 15.2 Log useful context

Useful fields may include:

- Operation name.
- Resource identifier.
- Correlation or request ID.
- Error category.
- Retry attempt.
- Relevant non-sensitive parameters.

Avoid logging:

- Passwords.
- Access tokens.
- API keys.
- Full payment-card data.
- Sensitive personal data.
- Entire request bodies when they may contain secrets.

### 15.3 Avoid duplicate logging

If a lower layer logs an exception and re-raises it, and every upper
layer logs it again, one failure may produce many duplicate records.

A common strategy is to add context at lower layers and log the final
failure once at the application boundary, unless a layer is
independently responsible for recording a meaningful event.

------------------------------------------------------------------------

## 16. Retrying operations safely

Some failures are temporary, such as a transient network timeout.
Retrying may help, but retrying every exception is dangerous.

### 16.1 Retry only transient failures

Potentially retryable conditions:

- Temporary network timeouts.
- Rate limiting, when the server provides retry guidance.
- Transient service unavailability.
- Temporary lock contention.

Usually not retryable without changing the request:

- Invalid input.
- Authentication failure.
- Permission denial.
- Missing required resource.
- Programming errors such as `TypeError`.

### 16.2 Exponential backoff

A common retry delay grows exponentially:

\[ d_n = (d\_{}, d_0 ^n) \]

Jitter adds a random component to avoid many clients retrying
simultaneously.

### 16.3 Idempotency matters

An operation is idempotent if repeating it has the same intended effect
as performing it once.

A read request is often naturally idempotent. A payment or
order-creation request may not be.

Before retrying a write operation, use an idempotency key or another
deduplication mechanism so a timeout does not cause duplicate effects.

### 16.4 Bound retries

A robust retry policy specifies:

- Which exceptions are retryable.
- Maximum attempts or total elapsed time.
- Backoff and jitter.
- Per-attempt timeout.
- Cancellation behavior.
- Logging and metrics.
- Idempotency guarantees.

Never create an unbounded retry loop.

------------------------------------------------------------------------

## 17. Exception groups and concurrent failures

Modern Python supports exception groups, introduced to represent
multiple exceptions raised together, especially in concurrent code.

### 17.1 Basic `ExceptionGroup`

``` python
errors = ExceptionGroup(
    "Multiple tasks failed",
    [
        ValueError("Invalid record"),
        TypeError("Unexpected field type"),
    ],
)

raise errors
```

An exception group contains multiple exception objects.

### 17.2 Handling with `except*`

``` python
try:
    raise ExceptionGroup(
        "Batch failures",
        [
            ValueError("Bad value"),
            TypeError("Bad type"),
        ],
    )
except* ValueError as group:
    print("Value errors:", group.exceptions)
except* TypeError as group:
    print("Type errors:", group.exceptions)
```

`except*` handles matching members of an exception group. It is
different from ordinary `except`, which handles one exception object.

### 17.3 When exception groups are useful

They are useful when several independent tasks can fail and the program
needs to report multiple failures together. Ordinary sequential code
usually does not need to create exception groups manually.

------------------------------------------------------------------------

## 18. Warnings versus exceptions

Warnings report conditions that may be problematic but do not
necessarily stop execution.

``` python
import warnings

warnings.warn(
    "This function will be removed in a future release",
    DeprecationWarning,
)
```

### 18.1 Warning categories

Common categories include:

- `DeprecationWarning`
- `FutureWarning`
- `RuntimeWarning`
- `UserWarning`
- `ResourceWarning`

Warnings can be filtered, displayed, ignored, or converted into
exceptions in testing.

### 18.2 Warnings versus exceptions

| Aspect                  | Warning                                 | Exception                                     |
|-------------------------|-----------------------------------------|-----------------------------------------------|
| Normal effect           | Reports a concern                       | Interrupts normal control flow unless handled |
| Intended use            | Potential issue or compatibility notice | Operation cannot proceed normally             |
| Can be filtered         | Yes                                     | Not through warning filters                   |
| Can become an exception | Yes, through warning filters            | Already an exception                          |

Do not use warnings for conditions that must prevent unsafe or invalid
operations.

------------------------------------------------------------------------

## 19. Defensive programming anti-patterns

### 19.1 Swallowing exceptions

Bad:

``` python
try:
    save_data()
except Exception:
    pass
```

The caller receives no indication that data was not saved.

Better:

``` python
try:
    save_data()
except OSError:
    logger.exception("Could not save data")
    raise
```

If a fallback is genuinely valid, implement it explicitly and report the
degraded behavior.

### 19.2 Returning arbitrary defaults

Bad:

``` python
def load_price(path):
    try:
        return float(path.read_text())
    except Exception:
        return 0.0
```

This turns missing, malformed, or inaccessible data into a valid-looking
price.

Better: distinguish missing data, malformed data, and operational
failures. Return a default only when the application contract defines
one.

### 19.3 Catching too broadly

Bad:

``` python
try:
    validate()
    update_database()
    send_email()
except Exception:
    print("Operation failed")
```

This combines unrelated failure domains and may make recovery ambiguous.

Better: isolate operations and catch only errors that the current layer
can handle.

### 19.4 Using assertions for external input

Assertions may be disabled. Use explicit checks and specific exceptions
for user input, API requests, file contents, and configuration.

### 19.5 Over-validating internal values

Repeated checks that cannot fail under a documented internal contract
add noise. Validate at public boundaries and encode invariants in domain
types where practical.

### 19.6 Exposing internal exception details

Do not send database connection strings, stack traces, file paths,
secrets, or raw internal errors to untrusted clients. Return safe public
messages and retain protected diagnostic details in logs.

------------------------------------------------------------------------

## 20. Testing exception behavior

An exception contract is part of a function’s behavior and should be
tested.

### 20.1 Test with `pytest.raises`

``` python
import pytest


def parse_age(text):
    try:
        age = int(text)
    except ValueError as error:
        raise ValueError("age must be an integer") from error

    if age < 0:
        raise ValueError("age cannot be negative")

    return age


def test_invalid_age():
    with pytest.raises(ValueError, match="age must be an integer"):
        parse_age("unknown")
```

Install pytest separately if it is not already available.

### 20.2 Test the exception type and attributes

``` python
def test_insufficient_stock():
    with pytest.raises(InsufficientStockError) as captured:
        reserve_product("P-100", 10)

    error = captured.value
    assert error.requested == 10
```

### 20.3 Test failure paths systematically

For each public operation, consider:

- Valid input.
- Wrong input type.
- Out-of-range value.
- Missing resource.
- Permission failure.
- Malformed external data.
- Timeout or transient failure.
- Cleanup after failure.
- Whether the original cause is preserved.
- Whether sensitive information leaks.

### 20.4 Test that code does not swallow errors

A test should verify not only that expected errors are raised, but also
that unexpected errors are not silently converted into success-like
results.

------------------------------------------------------------------------

## 21. A complete defensive design example

Consider an inventory service that accepts untrusted quantities.

``` python
class InventoryError(Exception):
    """Base exception for inventory operations."""


class ProductNotFoundError(InventoryError):
    pass


class InvalidQuantityError(InventoryError):
    pass


class InsufficientStockError(InventoryError):
    def __init__(self, sku, requested, available):
        self.sku = sku
        self.requested = requested
        self.available = available
        super().__init__(
            f"{sku}: requested {requested}, available {available}"
        )


class InventoryService:
    def __init__(self, stock):
        self._stock = dict(stock)

    def reserve(self, sku, quantity):
        if not isinstance(sku, str):
            raise TypeError("sku must be a string")

        sku = sku.strip()
        if not sku:
            raise ValueError("sku cannot be empty")

        if not isinstance(quantity, int) or isinstance(quantity, bool):
            raise TypeError("quantity must be an integer")

        if quantity <= 0:
            raise InvalidQuantityError("quantity must be positive")

        if sku not in self._stock:
            raise ProductNotFoundError(sku)

        available = self._stock[sku]

        if quantity > available:
            raise InsufficientStockError(sku, quantity, available)

        self._stock[sku] = available - quantity
        return self._stock[sku]
```

Example use:

``` python
service = InventoryService({"P-100": 12})

try:
    remaining = service.reserve("P-100", 5)
except ProductNotFoundError:
    print("Product does not exist")
except InvalidQuantityError as error:
    print(f"Invalid quantity: {error}")
except InsufficientStockError as error:
    print(
        f"Cannot reserve {error.requested}; "
        f"only {error.available} available"
    )
else:
    print("Remaining stock:", remaining)
```

This design demonstrates:

- Validation at the public method boundary.
- Domain-specific exceptions.
- Structured error attributes.
- Explicit success behavior.
- No silent conversion of failure into a default value.

A production inventory system would additionally require transaction or
concurrency control so two requests cannot reserve the same stock
simultaneously.

------------------------------------------------------------------------

## 22. Practical labs

Complete each lab by implementing the code, writing tests, and
documenting the exception contract.

### Lab 1 — Safe calculator

Build a calculator that supports addition, subtraction, multiplication,
and division.

Requirements:

- Validate operand types.
- Reject booleans if the contract requires real numeric values.
- Handle division by zero.
- Raise meaningful exceptions.
- Do not hide unexpected programming errors.

### Lab 2 — Robust user input parser

Create functions to parse age, quantity, and percentage values.

Requirements:

- Distinguish `TypeError` from `ValueError` where appropriate.
- Enforce ranges.
- Normalize permitted whitespace.
- Provide clear error messages.
- Test empty, malformed, and boundary values.

### Lab 3 — File configuration loader

Build a configuration loader that:

- Handles a missing file.
- Handles permission errors.
- Detects malformed JSON.
- Validates required fields.
- Chains low-level parsing errors into a custom `ConfigurationError`.
- Does not silently return an empty configuration.

### Lab 4 — Custom exception hierarchy

Design an exception hierarchy for an e-commerce order system.

Include errors for:

- Invalid order.
- Unknown product.
- Insufficient inventory.
- Payment declined.
- Duplicate order.

Add structured attributes where useful.

### Lab 5 — Assertions and invariants

Implement a data structure with internal invariants.

Use assertions to check internal consistency during development. Add
explicit public input validation and demonstrate that correctness does
not depend on assertions being enabled.

Run the program normally and with `python -O`.

### Lab 6 — Exception propagation experiment

Create three nested functions. Raise an exception in the deepest
function and handle it at different levels.

Observe the traceback. Compare bare `raise` with `raise error`.

### Lab 7 — Resource cleanup

Create a context manager for a simulated resource.

Verify that cleanup occurs when:

- The block completes normally.
- The block raises an exception.
- The caller exits early.

### Lab 8 — Defensive CSV importer

Build an importer that validates headers and rows.

Requirements:

- Report row numbers.
- Distinguish malformed rows from invalid field values.
- Support a configurable policy: fail immediately or collect row errors.
- Never silently discard invalid records.

### Lab 9 — Retry policy

Implement a bounded retry helper for a simulated transient operation.

Requirements:

- Retry only specified exception types.
- Use exponential backoff with jitter.
- Stop after a configured maximum.
- Preserve the final exception.
- Explain why non-idempotent operations need extra protection.

### Lab 10 — CLI error boundary

Create a command-line program that maps known application exceptions to
safe messages and exit codes.

Unexpected exceptions should produce a non-zero exit status and be
logged with diagnostic details without exposing secrets.

### Lab 11 — Exception logging

Configure structured or consistently formatted logging.

Include operation names and safe identifiers. Verify that passwords and
tokens never appear in log output.

### Lab 12 — Mini project: resilient data importer

Build a data importer that reads a CSV file, validates records, and
stores accepted records.

Requirements:

- Custom exception hierarchy.
- Input validation.
- Row-level error reporting.
- Configurable fail-fast or collect-errors mode.
- Safe logging.
- Atomic output.
- Unit tests for success and failure paths.
- A documented public error contract.

------------------------------------------------------------------------

## 23. Conceptual review questions

1.  What is the difference between a syntax error, runtime exception,
    and logical error?
2.  What is the root of Python’s exception hierarchy?
3.  Why should most application code catch `Exception` rather than
    `BaseException`?
4.  What is the difference between `TypeError` and `ValueError`?
5.  How does an `except` clause select an exception?
6.  Why should exception handlers be specific?
7.  What is the purpose of the `else` clause?
8.  When does `finally` execute?
9.  Why can returning from `finally` be dangerous?
10. What is the purpose of `raise`?
11. What is the difference between `raise` and `raise error`?
12. What does `raise NewError(...) from error` do?
13. What is implicit exception context?
14. What is exception propagation?
15. How should a traceback be read?
16. Why define custom exception classes?
17. When should a custom exception contain structured attributes?
18. What is an assertion?
19. Why are assertions unsuitable for validating external input?
20. What does running Python with `-O` do to assertions?
21. What is an invariant?
22. What does defensive programming mean?
23. What is fail-fast validation?
24. Why should validation occur at trust boundaries?
25. Why should libraries generally raise rather than print errors?
26. What is an application error boundary?
27. When should `logger.exception()` be used?
28. Why can duplicate exception logging be harmful?
29. Which failures are appropriate for retry?
30. What is exponential backoff?
31. Why does idempotency matter when retrying writes?
32. What is an exception group?
33. What is the difference between `except` and `except*`?
34. How do warnings differ from exceptions?
35. How should exception behavior be tested?
36. Why is silently swallowing an exception dangerous?

------------------------------------------------------------------------

## 24. Predict the output

Predict the output or exception before executing each example.

### Question 1 — Matching handler

``` python
try:
    int("abc")
except ValueError:
    print("Invalid")
else:
    print("Success")
finally:
    print("Finished")
```

### Question 2 — Exception hierarchy

``` python
try:
    raise ZeroDivisionError("division failed")
except ArithmeticError:
    print("Arithmetic error")
```

### Question 3 — `else` behavior

``` python
try:
    value = 10
except ValueError:
    print("Error")
else:
    print("Value:", value)
finally:
    print("Done")
```

### Question 4 — Re-raise

``` python
try:
    raise ValueError("original")
except ValueError:
    print("Handling")
    raise
```

What is printed, and which exception ultimately propagates?

### Question 5 — Assertion optimization

Explain the difference between running this code normally and with
`python -O`:

``` python
assert 2 + 2 == 5, "Unexpected result"
print("Continued")
```

### Question 6 — Boolean and integer

``` python
print(isinstance(True, int))
print(type(True) is int)
```

Explain why strict integer validation may need special handling for
booleans.

### Question 7 — Finally and return

``` python
def sample():
    try:
        return "try"
    finally:
        print("cleanup")


print(sample())
```

### Question 8 — Exception chaining

``` python
try:
    int("x")
except ValueError as error:
    try:
        raise RuntimeError("conversion failed") from error
    except RuntimeError as outer:
        print(type(outer.__cause__).__name__)
```

------------------------------------------------------------------------

## 25. Debugging exercises

Identify the defect and correct each example.

### Exercise 1 — Bare exception handler

``` python
try:
    run_application()
except:
    print("Failed")
```

Replace the handler with a deliberate exception policy.

### Exercise 2 — Wrong exception type

``` python
def parse_age(text):
    try:
        return int(text)
    except TypeError:
        return None
```

The input is a string containing invalid numeric text. Correct the
exception handling and decide whether returning `None` is part of the
function contract.

### Exercise 3 — Swallowed persistence failure

``` python
try:
    save_order(order)
except Exception:
    pass

print("Order saved")
```

Refactor so the program never reports success when persistence failed.

### Exercise 4 — Assertion used as validation

``` python
def transfer(amount):
    assert amount > 0
    execute_transfer(amount)
```

Replace the assertion with explicit validation suitable for production.

### Exercise 5 — Lost exception context

``` python
try:
    load_config()
except OSError:
    raise RuntimeError("Configuration failed")
```

Preserve the original cause using exception chaining.

### Exercise 6 — Overly broad retry

``` python
while True:
    try:
        send_payment()
        break
    except Exception:
        continue
```

Design a bounded retry policy and explain the idempotency requirement.

### Exercise 7 — Return from `finally`

``` python
def operation():
    try:
        raise RuntimeError("failure")
    finally:
        return "success"
```

Explain why the exception disappears and rewrite the function.

### Exercise 8 — Leaking sensitive details

``` python
except Exception as error:
    return {"error": str(error), "debug": traceback.format_exc()}
```

Design a safe external response and protected internal logging strategy.

### Exercise 9 — Wrong validation order

``` python
def set_age(age):
    if age < 0:
        raise ValueError("invalid age")
    if not isinstance(age, int):
        raise TypeError("age must be an integer")
```

Explain why the type check should happen first and handle booleans
according to the chosen contract.

### Exercise 10 — Duplicate exception logs

A database layer logs an exception and re-raises it. The service layer
logs it again, and the CLI logs it a third time.

Choose a logging boundary and explain where context should be added.

------------------------------------------------------------------------

## 26. Programming challenges

1.  Build a calculator with a documented exception contract.
2.  Design a custom exception hierarchy for a banking application.
3.  Implement a configuration loader with exception chaining.
4.  Build a validation layer for nested JSON input.
5.  Create a reusable bounded retry decorator with exponential backoff
    and jitter.
6.  Implement a context manager that acquires and releases a simulated
    resource.
7.  Build a command-line application with clean exit codes and safe
    error messages.
8.  Create a CSV importer that collects row-level validation errors.
9.  Write tests that verify exception types, messages, attributes, and
    causes.
10. Implement a service boundary that translates domain errors into HTTP
    response categories.
11. Build a resilient batch processor that aggregates independent
    failures using exception groups.
12. Design a logging strategy that avoids duplicate logs and
    sensitive-data exposure.
13. Refactor a program that uses broad handlers and silent defaults into
    explicit error handling.
14. Create a fault-injection test suite for filesystem and network
    failures.
15. Build a mini order-processing service with validation, custom
    exceptions, retry rules, and tests.

------------------------------------------------------------------------

## 27. Chapter checkpoint

- [ ] Distinguish syntax, runtime, logical, and environmental failures.
- [ ] Explain the exception hierarchy.
- [ ] Distinguish `BaseException` from `Exception`.
- [ ] Identify common built-in exception types.
- [ ] Use specific `except` handlers.
- [ ] Use multiple handlers and exception tuples.
- [ ] Understand `else` and `finally`.
- [ ] Avoid control-flow overrides in `finally`.
- [ ] Raise built-in and custom exceptions.
- [ ] Re-raise with bare `raise`.
- [ ] Chain exceptions with `raise ... from ...`.
- [ ] Read and interpret tracebacks.
- [ ] Design useful custom exception hierarchies.
- [ ] Use assertions for internal invariants only.
- [ ] Validate untrusted input explicitly.
- [ ] Apply fail-fast and boundary validation.
- [ ] Manage resources with context managers.
- [ ] Define error boundaries for libraries and applications.
- [ ] Log failures without exposing secrets.
- [ ] Retry only suitable transient failures.
- [ ] Understand idempotency and bounded retries.
- [ ] Explain exception groups and `except*`.
- [ ] Distinguish warnings from exceptions.
- [ ] Test success and failure contracts.
- [ ] Avoid common defensive-programming anti-patterns.

------------------------------------------------------------------------

## 28. Summary

Exceptions are Python’s mechanism for reporting conditions that
interrupt normal execution. They form an inheritance hierarchy, allowing
handlers to catch specific failures or meaningful categories. Use `try`,
`except`, `else`, and `finally` deliberately: keep protected code small,
catch only failures that can be handled, place success-only logic in
`else`, and reserve `finally` for cleanup.

Raise exceptions when an operation cannot satisfy its contract. Use
custom exception classes to represent meaningful domain failures, and
use exception chaining to preserve lower-level causes when translating
errors into higher-level concepts. Bare `raise` is the correct way to
re-raise the active exception without replacing its traceback context.

Assertions are for internal assumptions and invariants. They can be
removed by optimized execution and must not enforce security, validate
untrusted input, or perform side effects. External data should be
validated explicitly with clear types, ranges, schemas, and domain
rules.

Defensive programming is about clear contracts and deliberate failure
behavior, not catching everything. Libraries should expose documented
exceptions; application boundaries should translate them into
appropriate user-facing messages, protocol responses, or exit codes.
Logging should preserve diagnostic context without leaking secrets, and
retries should be bounded, selective, and safe for the operation’s
idempotency characteristics.

Reliable software does not pretend failures never happen. It detects
them early, communicates them accurately, preserves useful evidence,
cleans up resources, and recovers only when recovery is genuinely safe.

------------------------------------------------------------------------

## 29. Further reading

Use official documentation as the primary reference:

- Python Tutorial — Errors and Exceptions:
  https://docs.python.org/3/tutorial/errors.html
- Python Language Reference — Exceptions:
  https://docs.python.org/3/reference/executionmodel.html#exceptions
- Python Standard Library — Built-in Exceptions:
  https://docs.python.org/3/library/exceptions.html
- Python Language Reference — The `assert` statement:
  https://docs.python.org/3/reference/simple_stmts.html#the-assert-statement
- Python Standard Library — `contextlib`:
  https://docs.python.org/3/library/contextlib.html
- Python Standard Library — `traceback`:
  https://docs.python.org/3/library/traceback.html
- Python Standard Library — `logging`:
  https://docs.python.org/3/library/logging.html
- Python Standard Library — `warnings`:
  https://docs.python.org/3/library/warnings.html
- Python Standard Library — Exception Groups:
  https://docs.python.org/3/library/exceptions.html#exception-groups
- pytest — Assertions and exception testing: https://docs.pytest.org/

------------------------------------------------------------------------

**End of Chapter 12**
