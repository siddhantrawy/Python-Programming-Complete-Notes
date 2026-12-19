# Chapter 05 — Conditional Statements and Structural Pattern Matching

---

## Learning objectives

By the end of this chapter, you will be able to:

1.  Explain how Python decides which statements to execute.
2.  Use `if`, `elif`, and `else` correctly and read nested conditions.
3.  Build compound conditions with `and`, `or`, and `not`.
4.  Understand truth-value testing, short-circuit evaluation, and
    comparison chaining.
5.  Avoid common Boolean-expression and conditional-design bugs.
6.  Use conditional expressions and assignment expressions
    appropriately.
7.  Apply structural pattern matching with `match` and `case`.
8.  Match literals, alternatives, sequences, mappings, classes, and
    guards.
9.  Choose between ordinary conditionals and pattern matching.
10. Design, test, debug, and refactor decision logic in maintainable
    Python programs.

## 1. Why conditional statements matter

A program normally executes statements in sequence. Real programs,
however, must make decisions:

-   If a password is valid, allow login; otherwise reject it.
-   If an order total crosses a threshold, apply a discount.
-   If a file is missing, create it or report an error.
-   If an API response represents success, process its data; otherwise
    handle the failure.
-   If an incoming command has a particular structure, dispatch it to
    the appropriate operation.

A **conditional statement** changes the normal sequential flow by
selecting a code path according to a Boolean condition.

```python
temperature = 34

if temperature > 30:
    print("It is hot.")
```

The expression `temperature > 30` is evaluated. It produces `True` or
`False`. The indented suite runs only when the result is truthy.

Conditional logic is one of the foundations of algorithms. Searching,
validation, authentication, pricing, scheduling, state machines, and
error handling all rely on it.

---

## 2. Boolean values and Boolean expressions

Python has two Boolean singleton values:

```python
is_valid = True
has_error = False

print(type(is_valid))  # <class 'bool'>
```

The type is `bool`. It is a subclass of `int`, so `True` behaves numerically like `1` and `False` like `0` in arithmetic:

```python
print(True + True)  # 2
print(False + 10)   # 10
```

This is a language fact, not a recommendation. In application logic, use Booleans to represent truth rather than relying on their numeric behavior.

### 2.1 Comparison operators

Comparisons produce Boolean results.

| Operator | Meaning | Example |
|:--|:--|:--|
| `==` | Equal | `age == 18` |
| `!=` | Not equal | `status != "closed"` |
| `>` | Greater than | `score > 80` |
| `<` | Less than | `price < 100` |
| `>=` | Greater than or equal | `age >= 18` |
| `<=` | Less than or equal | `attempts <= 3` |
| `is` | Object identity | `value is None` |
| `is not` | Not identical | `value is not None` |
| `in` | Membership | `"a" in "cat"` |
| `not in` | Non-membership | `3 not in [1, 2]` |

Equality and identity are different:

```python
a = [1, 2]
b = [1, 2]
c = a

print(a == b)  # True: values compare equal
print(a is b)  # False: distinct list objects
print(a is c)  # True: same object
```

Use `==` for value equality. Use `is` when identity is the actual
question, especially for singleton checks such as `value is None`.

### 2.2 `None` checks

`None` represents the absence of a value. Prefer:

```python
if result is None:
    print("No result was produced.")
```

Avoid `result == None`. Identity expresses the intended singleton check
directly.

### 2.3 Comparison chaining

Python allows mathematical-style chained comparisons:

```python
age = 25
if 18 <= age < 60:
    print("Eligible for this category.")
```

This is equivalent in meaning to:

```python
if age >= 18 and age < 60:
    print("Eligible for this category.")
```

The middle expression is evaluated only once in a chained comparison. Do
not write `18 <= age and age < 60` merely out of habit when a chain is
clearer.

Chaining is also possible with equality:

```python
x = y = z = 10
print(x == y == z)  # True
```

It does **not** mean every comparison operator can be freely combined to
express arbitrary logic. Read the chain as adjacent comparisons joined
by logical AND.

---

## 3. The `if` statement

### 3.1 Basic syntax

```python
if condition:
    statement_1
    statement_2
```

Execution:

1.  Evaluate `condition`.
2.  Convert its result to a truth value.
3.  If truthy, execute the indented suite.
4.  Continue after the suite.

Example:

```python
balance = 2500

if balance >= 1000:
    print("Minimum balance requirement met.")
```

The colon (`:`) starts the suite. Indentation defines the suite's
boundary.

### 3.2 Indentation is syntax

Python uses indentation to group statements. Four spaces per indentation
level is the conventional style.

```python
is_logged_in = True

if is_logged_in:
    print("Welcome")
    print("Loading dashboard")

print("This line is outside the if block")
```

The last line always executes because it is not indented under the `if`.

Do not mix tabs and spaces. Configure your editor to insert four spaces.

### 3.3 A suite can contain multiple statements

```python
marks = 91

if marks >= 90:
    grade = "A"
    message = "Excellent performance"
    print(grade, message)
```

All three indented statements belong to the same suite.

### 3.4 The `pass` statement

A suite cannot be empty. Use `pass` temporarily when a block is
intentionally left unimplemented:

```python
if user_is_admin:
    pass  # TODO: implement administrative actions
```

`pass` does nothing. It is not a substitute for a meaningful
implementation.

---

## 4. The `if-else` statement

Use `else` when exactly one of two paths should be selected.

```python
age = 17

if age >= 18:
    print("Adult")
else:
    print("Minor")
```

Exactly one suite runs: the `if` suite if the condition is truthy,
otherwise the `else` suite.

### Practical example: even or odd

```python
number = 27

if number % 2 == 0:
    print("Even")
else:
    print("Odd")
```

The modulo operator `%` returns the remainder. An integer is even when
its remainder after division by two is zero.

### Practical example: login validation

```python
stored_password = "python@123"
entered_password = "python@123"

if entered_password == stored_password:
    print("Login successful")
else:
    print("Invalid credentials")
```

This is only a teaching example. Real systems must not store plaintext
passwords; use a dedicated password-hashing scheme and secure
authentication framework.

---

## 5. The `if-elif-else` ladder

When multiple mutually exclusive cases exist, use `elif` (short for
"else if").

```python
marks = 76

if marks >= 90:
    grade = "A"
elif marks >= 80:
    grade = "B"
elif marks >= 70:
    grade = "C"
elif marks >= 60:
    grade = "D"
else:
    grade = "F"

print(grade)
```

Python evaluates conditions from top to bottom:

1.  The first `if` condition is tested.
2.  If false, the first `elif` is tested.
3.  This continues until a condition is true.
4.  The first matching suite executes; later conditions are skipped.
5.  If none match, `else` executes, if present.

### 5.1 Ordering conditions correctly

Order matters. Consider this incorrect code:

```python
marks = 95

if marks >= 60:
    print("Pass")
elif marks >= 90:
    print("Excellent")
```

The first condition is already true for 95, so `"Excellent"` is
unreachable.

Correct:

```python
if marks >= 90:
    print("Excellent")
elif marks >= 60:
    print("Pass")
else:
    print("Fail")
```

A useful rule: when ranges overlap, test the most specific or
highest-priority case first.

### 5.2 Boundary analysis

For range-based logic, explicitly decide what happens at every boundary.

For example:

    Marks Result
  ------- --------
      100 A
       90 A
       89 B
       80 B
       79 C
       70 C
       69 Fail

If marks must be in the interval 0--100, validate that separately:

```python
if not 0 <= marks <= 100:
    print("Invalid marks")
elif marks >= 90:
    print("A")
elif marks >= 80:
    print("B")
elif marks >= 70:
    print("C")
else:
    print("Fail")
```

Input validation should not be confused with grading logic.

---

## 6. Nested conditional statements

A conditional can appear inside another conditional.

```python
age = 22
has_license = True

if age >= 18:
    if has_license:
        print("Allowed to drive")
    else:
        print("A valid license is required")
else:
    print("Must be at least 18")
```

The inner condition is evaluated only if execution enters the outer
suite.

### 6.1 When nesting is useful

Nesting is useful when a later decision depends on an earlier decision,
such as:

-   Check whether a user is authenticated, then check authorization.
-   Check whether a file exists, then inspect its permissions.
-   Check whether an order is paid, then check whether inventory is
    available.

### 6.2 Avoid unnecessary nesting

This:

```python
if is_active:
    if has_permission:
        perform_action()
```

can often be expressed as:

```python
if is_active and has_permission:
    perform_action()
```

The second form is compact and clear when both conditions are equally
important. Keep nesting when it communicates a genuine decision
hierarchy or when the inner branch needs its own `else`.

### 6.3 The dangling-`else` concept

In Python, indentation makes the association explicit: an `else` aligns
with the `if` it belongs to.

```python
if outer_condition:
    if inner_condition:
        print("A")
    else:
        print("B")  # Belongs to inner if
else:
    print("C")      # Belongs to outer if
```

Always inspect indentation when debugging nested decisions.

---

## 7. Logical operators: `and`, `or`, and `not`

Logical operators combine or invert truth values.

### 7.1 `and`

`A and B` requires both operands to be truthy.

```python
age = 24
has_id = True

if age >= 18 and has_id:
    print("Entry permitted")
```

Truth table:

| A | B | `A and B` |
|:--:|:--:|:--:|
| False | False | False |
| False | True | False |
| True | False | False |
| True | True | True |

### 7.2 `or`

`A or B` is truthy when at least one operand is truthy.

```python
is_admin = False
is_owner = True

if is_admin or is_owner:
    print("Can manage this resource")
```

Truth table:

| A | B | `A or B` |
|:--:|:--:|:--:|
| False | False | False |
| False | True | True |
| True | False | True |
| True | True | True |

### 7.3 `not`

`not` reverses truth value.

```python
is_blocked = False

if not is_blocked:
    print("Account can proceed")
```

Truth table:

| A | `not A` |
|:--:|:--:|
| False | True |
| True | False |

### 7.4 Operator precedence

For these operators, `not` has higher precedence than `and`, and `and`
has higher precedence than `or`.

```python
result = not A or B and C
```

It groups as:

```python
result = (not A) or (B and C)
```

Even when precedence is known, use parentheses when they improve
readability:

```python
if (is_admin or is_owner) and account_is_active:
    ...
```

### 7.5 Short-circuit evaluation

Python does not always evaluate both operands.

-   `A and B`: if `A` is false, Python returns `A` without evaluating
    `B`.
-   `A or B`: if `A` is true, Python returns `A` without evaluating `B`.

Example:

```python
items = []

if items and items[0] == "admin":
    print("Administrator item found")
```

An empty list is false, so `items[0]` is never evaluated. This safely
avoids an `IndexError`.

Short-circuiting is also used for guarded operations:

```python
user = None

if user is not None and user.is_active:
    print("Active user")
```

The second operand is evaluated only if the first is true.

**Important:** `and` and `or` return one of their operands, not
necessarily a literal `True` or `False`.

```python
print("" or "default")       # default
print("hello" and 42)        # 42
print(0 and "unreachable")   # 0
```

In an `if` statement, the returned operand is tested for truthiness.
This behavior is useful but can be surprising; do not assume the
result's type is always `bool`.

---

## 8. Truth-value testing and truthiness

Python permits many objects in conditions. An object is generally
considered false when:

-   It is `False` or `None`.
-   It is numeric zero: `0`, `0.0`, `0j`.
-   It is an empty collection or sequence: `''`, `()`, `[]`, `{}`,
    `set()`, `range(0)`.
-   Its class defines `__bool__()` returning `False`, or defines
    `__len__()` returning zero.

Most other objects are truthy, including non-empty collections and
nonzero numbers.

```python
values = [0, "", None, [], [1], "Python", 10]

for value in values:
    if value:
        print(repr(value), "is truthy")
    else:
        print(repr(value), "is falsy")
```

### 8.1 Empty versus `None`

These values are not interchangeable:

```python
value = []

if value is None:
    print("No value was supplied")
elif not value:
    print("A value was supplied, but it is empty")
```

Use the condition that matches the business meaning:

-   `value is None`: no value / missing value.
-   `not value`: any falsy value, including empty and zero.
-   `len(value) == 0`: explicitly test emptiness of a sized object.

### 8.2 Custom truthiness

A class can define its own truth value:

```python
class ShoppingCart:
    def __init__(self, items):
        self.items = items

    def __bool__(self):
        return bool(self.items)


cart = ShoppingCart([])

if cart:
    print("Cart has items")
else:
    print("Cart is empty")
```

`__bool__` must return a Boolean. If it is absent, Python may use
`__len__`; a zero length is false and a nonzero length is true. If
neither is defined, instances are normally truthy.

Custom truthiness should represent an intuitive, stable property. Avoid
making it perform expensive work or surprising side effects.

---

## 9. Membership conditions

Use `in` and `not in` to test membership.

```python
allowed_roles = {"admin", "editor", "owner"}
role = "editor"

if role in allowed_roles:
    print("Permission group accepted")
```

Membership works with strings, lists, tuples, sets, dictionaries, and
other containers.

```python
print("py" in "python")          # True
print(3 in [1, 2, 3])            # True
print("name" in {"name": "Ada"}) # True: dictionary keys
```

For dictionaries, `in` checks keys, not values:

```python
user = {"name": "Ada", "role": "admin"}

print("role" in user)       # True
print("admin" in user)      # False
print("admin" in user.values())  # True
```

Sets are generally a good choice for repeated membership checks because
average lookup is efficient.

---

## 10. Conditional expressions (the ternary expression)

A conditional expression selects one of two values and returns the
selected value.

```python
age = 20
category = "adult" if age >= 18 else "minor"
```

General syntax:

```python
value_if_true if condition else value_if_false
```

It is an **expression**, so it can be used where a value is expected:

```python
print("Pass" if marks >= 40 else "Fail")
```

### 10.1 When to use it

Use it for a short, simple choice:

```python
discount = 10 if is_member else 0
```

Prefer a normal `if-else` when either branch has multiple statements,
complex logic, or side effects.

Avoid deeply nested conditional expressions:

```python
# Hard to read
label = "A" if score >= 90 else "B" if score >= 80 else "C"
```

Prefer:

```python
if score >= 90:
    label = "A"
elif score >= 80:
    label = "B"
else:
    label = "C"
```

---

## 11. Assignment expressions (`:=`) in conditions

The assignment expression, often called the **walrus operator**, assigns
a value and produces that value as an expression. It was introduced in
Python 3.8.

```python
if (length := len("Python")) > 5:
    print(f"Length is {length}")
```

A practical input example:

```python
while (command := input("Command (q to quit): ").strip().lower()) != "q":
    print("You entered:", command)
```

Use it when it avoids repeating an expensive or meaningful expression
and makes the code clearer.

Do not use it merely to compress code. Parentheses are often required
for clarity and in some syntactic contexts.

---

## 12. `match` / `case`: structural pattern matching

Structural pattern matching was introduced in **Python 3.10**. It
compares a subject against a sequence of patterns and executes the suite
belonging to the first successful case.

```python
command = "start"

match command:
    case "start":
        print("Starting...")
    case "stop":
        print("Stopping...")
    case "pause":
        print("Pausing...")
    case _:
        print("Unknown command")
```

`match` is not simply a switch statement. It can inspect the structure
of sequences, mappings, and class instances, and can bind parts of the
matched value to names.

### 12.1 Basic syntax and execution

```python
match subject:
    case pattern_1:
        suite_1
    case pattern_2:
        suite_2
    case _:
        default_suite
```

Python tries cases in source order. The first successful pattern whose
guard (if present) is true is selected. Later cases are not considered.

`case _` is the wildcard pattern. It matches anything and does not bind
a variable. It is conventionally placed last.

### 12.2 Literal patterns

Literal patterns match values such as strings, integers, Booleans,
bytes, and `None`.

```python
status_code = 404

match status_code:
    case 200:
        message = "OK"
    case 201:
        message = "Created"
    case 400:
        message = "Bad Request"
    case 404:
        message = "Not Found"
    case 500:
        message = "Internal Server Error"
    case _:
        message = "Unknown status"

print(message)
```

Literal matching is useful for command names, protocol values, status
codes, and finite categories.

**Nuance:** `True`, `False`, and `None` are singleton patterns. Numeric
literal patterns compare values, so avoid assuming that `case 1` and
`case True` are interchangeable in every situation. Put special
singleton cases explicitly where needed.

### 12.3 OR patterns (`|`)

Use `|` to accept alternatives in one case:

```python
match status:
    case "queued" | "pending":
        print("Waiting")
    case "running" | "processing":
        print("In progress")
    case "completed":
        print("Finished")
    case _:
        print("Unknown status")
```

All alternatives in an OR pattern must bind the same set of names.

### 12.4 Capture patterns

A bare name in a pattern generally captures the subject into that name:

```python
match response:
    case result:
        print("Captured:", result)
```

This case matches every subject. It is effectively a catch-all, so cases
after it are unreachable.

This is a frequent beginner mistake:

```python
# Incorrect if the intention was to compare against the variable `expected`
expected = "ready"

match actual:
    case expected:
        print("Matched")
```

`case expected` is a capture pattern, not a comparison to the existing
variable. It binds the subject to `expected`.

For a constant-like value, use a qualified name:

```python
class States:
    READY = "ready"

match actual:
    case States.READY:
        print("Matched ready")
```

A dotted name is treated as a value pattern. For ordinary comparisons,
an `if` statement may be clearer.

### 12.5 Wildcard pattern (`_`)

```python
match command:
    case "start":
        start()
    case "stop":
        stop()
    case _:
        print("Unsupported command")
```

`_` means "match anything; do not capture it." It is not a normal
variable assignment in this context.

---

## 13. Sequence patterns

Sequence patterns match sequence structures and can unpack their
elements.

```python
point = (10, 20)

match point:
    case (x, y):
        print(f"x={x}, y={y}")
```

The pattern binds `x` and `y` to the corresponding elements.

Lists and tuples can be matched by sequence patterns:

```python
match [1, 2, 3]:
    case [first, second, third]:
        print(first, second, third)
```

A sequence pattern requires the appropriate sequence protocol; strings,
bytes, and bytearray are deliberately not treated as sequences for this
pattern-matching purpose.

### 13.1 Fixed-length patterns

```python
match data:
    case [x, y]:
        print("Exactly two elements:", x, y)
    case _:
        print("Different shape")
```

The two-element pattern matches a sequence of exactly two elements.

### 13.2 Star patterns

A starred name captures the remaining elements into a list:

```python
numbers = [10, 20, 30, 40, 50]

match numbers:
    case [first, *middle, last]:
        print("First:", first)
        print("Middle:", middle)
        print("Last:", last)
```

Possible forms:

```python
case [first, *rest]:
    ...

case [*initial, last]:
    ...

case [first, *middle, last]:
    ...
```

Only one starred subpattern is allowed at a given sequence-pattern
level. The star can capture zero or more elements.

### 13.3 Matching a command represented as a sequence

```python
command = ["move", 10, 20]

match command:
    case ["move", x, y]:
        print(f"Move to ({x}, {y})")
    case ["quit"]:
        print("Quit requested")
    case _:
        print("Invalid command")
```

This is useful when a message is naturally represented as a structured
sequence.

---

## 14. Mapping patterns

Mapping patterns match dictionaries and mapping-like objects by keys.

```python
user = {
    "name": "Ada",
    "role": "admin",
    "active": True
}

match user:
    case {"role": "admin", "active": True}:
        print("Active administrator")
    case {"role": "admin"}:
        print("Administrator")
    case _:
        print("Other user")
```

A mapping pattern does not normally require the mapping to contain only
the listed keys. It checks that the specified keys exist and their
values match.

### 14.1 Capture values from a mapping

```python
match user:
    case {"name": name, "role": role}:
        print(name, role)
```

The values are captured into `name` and `role`.

### 14.2 The `**rest` pattern

Capture additional, unmatched mapping entries:

```python
record = {
    "id": 101,
    "name": "Ada",
    "department": "Engineering",
    "active": True
}

match record:
    case {"id": user_id, "name": name, **remaining}:
        print(user_id, name)
        print(remaining)
```

`remaining` is a dictionary containing keys not consumed by the other
mapping subpatterns. A mapping pattern may contain at most one `**name`,
and `**_` is not permitted.

### 14.3 Nested mapping patterns

```python
event = {
    "type": "user.created",
    "payload": {
        "user_id": 42,
        "email": "ada@example.com"
    }
}

match event:
    case {
        "type": "user.created",
        "payload": {"user_id": user_id, "email": email}
    }:
        print("New user:", user_id, email)
    case _:
        print("Different event")
```

Nested patterns are particularly useful for JSON-like event payloads
after parsing them into Python objects.

---

## 15. Class patterns

Class patterns inspect instances and can match selected attributes.

```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y


point = Point(3, 4)

match point:
    case Point(x=0, y=0):
        print("Origin")
    case Point(x=x, y=y):
        print(f"Point at ({x}, {y})")
    case _:
        print("Not a Point")
```

`Point(x=x, y=y)` checks that the subject is an instance of `Point` (or
a compatible subclass) and matches the named attributes. The right-hand
`x` and `y` names capture their attribute values.

### 15.1 Positional class patterns and `__match_args__`

Some classes support positional matching through `__match_args__`.
Dataclasses provide this conveniently:

```python
from dataclasses import dataclass

@dataclass
class Employee:
    name: str
    department: str
    salary: int


employee = Employee("Ada", "Engineering", 120000)

match employee:
    case Employee("Ada", department, salary):
        print(department, salary)
    case _:
        print("Other employee")
```

For a dataclass, positional patterns correspond to its declared fields
in order by default.

Named patterns are often more robust because they make the meaning
explicit and are less sensitive to field ordering.

### 15.2 Matching types

```python
match value:
    case int(number):
        print("Integer:", number)
    case str(text):
        print("String:", text)
    case list(items):
        print("List:", items)
    case _:
        print("Other type")
```

Be aware that `bool` is a subclass of `int`; therefore,
`case int(number)` can also match `True` and `False`. If Boolean values
need separate treatment, place `case True` and `case False` before the
integer case.

---

## 16. Guards: adding conditions to patterns

A guard is an additional Boolean condition introduced by `if` after a
pattern.

```python
match score:
    case value if value >= 90:
        print("Excellent")
    case value if value >= 70:
        print("Good")
    case value if value >= 40:
        print("Pass")
    case _:
        print("Fail")
```

The pattern first matches and binds `value`. The guard is then
evaluated. If the guard is false, Python tries the next case.

A guard is useful when a condition cannot or should not be encoded in
the pattern itself.

### 16.1 Guard with a mapping pattern

```python
match user:
    case {"role": role, "active": active} if role == "admin" and active:
        print("Active admin")
    case _:
        print("Not an active admin")
```

Keep guards readable. If a guard becomes long or involves multiple
operations, consider extracting a named predicate function.

---

## 17. Matching `None`, Booleans, and optional values

Use singleton patterns for `None`, `True`, and `False`:

```python
match result:
    case None:
        print("No result")
    case True:
        print("Successful")
    case False:
        print("Unsuccessful")
    case _:
        print("Result:", result)
```

Do not confuse `None` with false values such as `0`, `""`, or `[]`. They
are distinct values.

For optional data, explicit `None` handling is often clearer than a
broad truthiness check.

---

## 18. Matching JSON-like data and API events

Structural matching is useful when an application receives structured
messages.

```python
def handle_event(event):
    match event:
        case {"type": "user.created", "data": {"id": user_id, "name": name}}:
            print(f"Create user {user_id}: {name}")

        case {"type": "user.deleted", "data": {"id": user_id}}:
            print(f"Delete user {user_id}")

        case {"type": "order.paid", "data": {"order_id": order_id, "amount": amount}}:
            print(f"Order {order_id} paid: {amount}")

        case {"type": event_type}:
            print(f"Unhandled event type: {event_type}")

        case _:
            print("Malformed event")
```

Example calls:

```python
handle_event({
    "type": "user.created",
    "data": {"id": 10, "name": "Ada"}
})

handle_event({
    "type": "order.paid",
    "data": {"order_id": "ORD-9", "amount": 250}
})
```

In production, matching is not a replacement for validating untrusted
input. Validate required fields, types, ranges, and security
constraints. A pattern that does not match should lead to a deliberate
error or rejection path.

---

## 19. `if-elif` versus `match-case`

Both mechanisms express branching, but they solve somewhat different
problems.

| Situation | Usually clearer choice |
|:--|:--|
| Arbitrary Boolean conditions | `if` / `elif` |
| Numeric ranges | `if` / `elif` |
| A few equality checks | Either; choose the clearest |
| Many literal command alternatives | `match` |
| Unpacking a sequence by shape | `match` |
| Inspecting required keys in a mapping | `match` |
| Matching object attributes or class structure | `match` |
| Complex business predicates | Usually `if` / `elif` |
| Older Python versions before 3.10 | `if` / `elif` |

Example using `if-elif`:

```python
if command == "start":
    start()
elif command == "stop":
    stop()
else:
    unknown_command()
```

Equivalent `match` version:

```python
match command:
    case "start":
        start()
    case "stop":
        stop()
    case _:
        unknown_command()
```

Use `match` when the structure of the subject matters. Use `if` when the
decision is fundamentally a set of Boolean predicates. Neither is
automatically faster or more professional; clarity and correctness are
the criteria.

---

## 20. Conditional logic design principles

### 20.1 Make conditions readable

Prefer:

```python
if account_is_active and has_permission:
    ...
```

over cryptic expressions with multiple negations.

### 20.2 Extract complex predicates

```python
def can_place_order(user, product):
    return (
        user.is_active
        and user.has_verified_email
        and product.is_available
    )


if can_place_order(user, product):
    place_order(user, product)
```

A well-named predicate documents the rule and is easy to test.

### 20.3 Avoid repeated conditions

Instead of recalculating the same complex expression in several
branches, assign it once or extract a function.

### 20.4 Prefer positive conditions when practical

Hard-to-read:

```python
if not (not is_active or is_suspended):
    ...
```

Clearer:

```python
if is_active and not is_suspended:
    ...
```

### 20.5 Handle every meaningful case

A missing `else` is not always wrong. But for commands, status values,
and user input, decide what should happen for unexpected values.

### 20.6 Keep side effects out of conditions

Avoid conditions that modify application state or perform surprising
work. A condition should normally answer a question, not secretly change
the system.

### 20.7 Do not use `== True`

Prefer:

```python
if is_valid:
    ...
```

rather than:

```python
if is_valid == True:
    ...
```

Use `is True` only when you specifically need to distinguish the literal
Boolean `True` from other truthy values.

---

## 21. Common mistakes and debugging

### Mistake 1: Using assignment instead of comparison

Python does not allow ordinary assignment with `=` inside a condition:

```python
# Invalid syntax
# if age = 18:
#     ...
```

Use `==` for equality:

```python
if age == 18:
    ...
```

### Mistake 2: Incorrect `or` logic

Incorrect:

```python
if role == "admin" or "owner":
    print("Allowed")
```

The non-empty string `"owner"` is truthy, so the condition is always
true.

Correct:

```python
if role == "admin" or role == "owner":
    print("Allowed")
```

Or:

```python
if role in {"admin", "owner"}:
    print("Allowed")
```

### Mistake 3: Confusing `and` with `or`

```python
if age >= 18 and age <= 60:
    ...
```

This requires both limits. Replacing `and` with `or` would make the
condition true for almost every integer.

### Mistake 4: Checking a collection against `None` when you mean empty

```python
items = []

if items is None:
    print("No items")
```

This does not run because the list exists; it is simply empty.

Use `if not items:` if both `None` and an empty collection should be
treated alike, or `if len(items) == 0:` when the value is guaranteed to
be a collection.

### Mistake 5: Unreachable branches

```python
if score >= 50:
    print("Pass")
elif score >= 80:
    print("Distinction")
```

The second branch can never execute. Reorder the conditions.

### Mistake 6: Treating a capture pattern as a constant

```python
# `case expected` captures; it does not compare to an existing variable.
```

Use a dotted constant name, a literal pattern, or an ordinary `if`.

### Mistake 7: Forgetting a catch-all case

A `match` statement does not require `case _`, but omitting it means
unmatched values simply cause no case suite to run. Add an explicit
fallback when the application needs one.

### Mistake 8: Overusing nested conditionals

Deep nesting increases cognitive load. Combine independent predicates,
use early returns, or extract helper functions where appropriate.

### Debugging checklist

-   What exact value does each condition evaluate?
-   Is the value `None`, empty, zero, or a non-empty object?
-   Are `and` and `or` being used correctly?
-   Is operator precedence changing the intended grouping?
-   Are branches ordered from highest priority to lowest?
-   Is a branch unreachable?
-   Does indentation associate each `else` with the intended `if`?
-   In `match`, is a bare name accidentally capturing the subject?
-   Are guards and pattern bindings doing what you expect?
-   Have boundary values and unexpected inputs been tested?

---

## 22. Testing conditional logic

Decision logic should be tested at boundaries, not only with typical
values.

For a rule `18 <= age < 60`, test:

    Input Expected
  ------- ----------
       17 False
       18 True
       19 True
       59 True
       60 False

A simple assertion-based test:

```python
def is_eligible(age):
    return 18 <= age < 60


assert is_eligible(17) is False
assert is_eligible(18) is True
assert is_eligible(19) is True
assert is_eligible(59) is True
assert is_eligible(60) is False

print("All tests passed")
```

Assertions are useful for learning and internal checks. For a production
test suite, use `unittest` or `pytest` and test invalid input behavior
explicitly.

### 22.1 Truth-table testing

For a condition involving two Boolean variables, test all four
combinations:

```python
def may_access(is_active, has_permission):
    return is_active and has_permission


cases = [
    (False, False, False),
    (False, True,  False),
    (True,  False, False),
    (True,  True,  True),
]

for active, permission, expected in cases:
    assert may_access(active, permission) is expected
```

### 22.2 Decision coverage

For a compound condition, test each important component both true and
false where possible. This helps expose mistakes hidden by a single
happy-path test.

---

# Practical Labs

Complete the labs in order. Write the program yourself before looking at
the suggested solution. Each lab should be saved as a separate `.py`
file or as a clearly separated exercise in a practice repository.

## Lab 1 --- Positive, negative, or zero

**Requirements**

-   Read a number from the user.
-   Convert it to a numeric type.
-   Print whether it is positive, negative, or zero.
-   Handle invalid numeric input.

**Suggested solution**

```python
raw_value = input("Enter a number: ")

try:
    number = float(raw_value)
except ValueError:
    print("Please enter a valid number.")
else:
    if number > 0:
        print("Positive")
    elif number < 0:
        print("Negative")
    else:
        print("Zero")
```

**Concepts:** `if-elif-else`, comparisons, input conversion,
exception-aware control flow.

## Lab 2 --- Even or odd with input validation

**Requirements**

-   Accept an integer.
-   Reject non-integer input.
-   Print even or odd.
-   Test negative integers and zero too.

```python
try:
    number = int(input("Enter an integer: "))
except ValueError:
    print("Invalid integer.")
else:
    if number % 2 == 0:
        print("Even")
    else:
        print("Odd")
```

**Challenge:** Explain why `-4` is even and why `0` is even.

## Lab 3 --- Grade calculator

**Requirements**

-   Accept marks from 0 to 100.
-   Reject values outside the range.
-   Apply these rules: A = 90--100, B = 80--89, C = 70--79, D = 60--69,
    F = below 60.
-   Print a useful message.

```python
try:
    marks = float(input("Enter marks (0-100): "))
except ValueError:
    print("Marks must be numeric.")
else:
    if not 0 <= marks <= 100:
        print("Marks must be between 0 and 100.")
    elif marks >= 90:
        print("Grade A")
    elif marks >= 80:
        print("Grade B")
    elif marks >= 70:
        print("Grade C")
    elif marks >= 60:
        print("Grade D")
    else:
        print("Grade F")
```

**Challenge:** Decide whether decimal marks are permitted. If not,
enforce integer input.

## Lab 4 --- Leap year

A Gregorian leap year is:

-   Divisible by 400, or
-   Divisible by 4 but not divisible by 100.

```python
try:
    year = int(input("Enter a year: "))
except ValueError:
    print("Enter a valid whole-number year.")
else:
    if year <= 0:
        print("Year must be positive.")
    elif year % 400 == 0:
        print("Leap year")
    elif year % 100 == 0:
        print("Not a leap year")
    elif year % 4 == 0:
        print("Leap year")
    else:
        print("Not a leap year")
```

**Test:** 2000, 1900, 2024, 2025.

## Lab 5 --- Login and account access

**Requirements**

-   Store a sample username and password in variables.
-   Ask for both.
-   Check both values.
-   Display a generic failure message if either is wrong.
-   After successful login, check whether the account is active.

```python
stored_username = "admin"
stored_password = "demo-password"
account_active = True

username = input("Username: ")
password = input("Password: ")

if username == stored_username and password == stored_password:
    if account_active:
        print("Login successful")
    else:
        print("Account is inactive")
else:
    print("Invalid username or password")
```

**Security note:** This is a control-flow exercise only. Never store
real passwords in source code or plaintext storage.

## Lab 6 --- Discount engine

**Rules**

-   Order total below 1,000: no discount.
-   1,000--4,999.99: 5%.
-   5,000--9,999.99: 10%.
-   10,000 and above: 15%.
-   A premium member receives an additional 2 percentage points.
-   Reject negative totals.

```python
try:
    total = float(input("Order total: "))
except ValueError:
    print("Enter a valid amount.")
else:
    is_premium = input("Premium member? (yes/no): ").strip().lower() == "yes"

    if total < 0:
        print("Order total cannot be negative.")
    elif total < 1000:
        rate = 0
    elif total < 5000:
        rate = 5
    elif total < 10000:
        rate = 10
    else:
        rate = 15

    if total >= 0:
        if is_premium:
            rate += 2

        discount = total * rate / 100
        payable = total - discount

        print(f"Discount rate: {rate}%")
        print(f"Discount: {discount:.2f}")
        print(f"Payable: {payable:.2f}")
```

**Challenge:** Add a maximum discount cap and test every boundary value.

## Lab 7 --- Access-control predicate

Write a function:

```python
def can_access(is_authenticated, is_active, role, resource_owner):
    ...
```

Rules:

-   The user must be authenticated and active.
-   An admin can access any resource.
-   A non-admin can access only their own resource.

**One possible solution**

```python
def can_access(is_authenticated, is_active, role, resource_owner):
    if not is_authenticated or not is_active:
        return False

    if role == "admin":
        return True

    return resource_owner


assert can_access(False, True, "admin", True) is False
assert can_access(True, False, "admin", True) is False
assert can_access(True, True, "admin", False) is True
assert can_access(True, True, "user", True) is True
assert can_access(True, True, "user", False) is False
```

**Challenge:** Replace `resource_owner` with an explicit comparison
between the current user's ID and the resource owner's ID.

## Lab 8 --- Command interpreter using `match`

**Requirements**

Recognize:

-   `"start"`
-   `"stop"`
-   `"restart"`
-   `"status"`

```python
command = input("Command: ").strip().lower()

match command:
    case "start":
        print("Service starting")
    case "stop":
        print("Service stopping")
    case "restart":
        print("Service restarting")
    case "status":
        print("Service status requested")
    case _:
        print("Unknown command")
```

**Challenge:** Add aliases such as `"run"` for `"start"` using an OR
pattern.

## Lab 9 --- Coordinate parser using sequence patterns

**Requirements**

Accept a tuple or list representing a coordinate:

-   `(x, y)` should print a 2D coordinate.
-   `(x, y, z)` should print a 3D coordinate.
-   Other shapes should be rejected.

```python
def describe_coordinate(value):
    match value:
        case (x, y):
            print(f"2D coordinate: x={x}, y={y}")
        case (x, y, z):
            print(f"3D coordinate: x={x}, y={y}, z={z}")
        case _:
            print("Invalid coordinate")


describe_coordinate((10, 20))
describe_coordinate([1, 2, 3])
describe_coordinate((1, 2, 3, 4))
```

**Challenge:** Validate that every coordinate is numeric using guards.

## Lab 10 --- API response classifier using mapping patterns

**Requirements**

Classify dictionaries representing API responses:

-   `{"status": "success", "data": ...}`
-   `{"status": "error", "message": ...}`
-   Any other structure is unknown or malformed.

```python
def classify_response(response):
    match response:
        case {"status": "success", "data": data}:
            return ("success", data)
        case {"status": "error", "message": message}:
            return ("error", message)
        case _:
            return ("invalid", None)


print(classify_response({"status": "success", "data": [1, 2, 3]}))
print(classify_response({"status": "error", "message": "Not found"}))
print(classify_response({"status": "pending"}))
```

**Challenge:** Add a numeric HTTP code and use a guard to classify
successful 2xx responses.

## Lab 11 --- Employee classification with class patterns

Create a `dataclass` called `Employee` with `name`, `department`, and
`salary`.

Use `match` to:

-   Identify employees in Engineering.
-   Identify employees earning at least 100,000.
-   Identify employees meeting both conditions.
-   Provide a fallback for other employees.

```python
from dataclasses import dataclass

@dataclass
class Employee:
    name: str
    department: str
    salary: int


def classify_employee(employee):
    match employee:
        case Employee(department="Engineering", salary=salary) if salary >= 100_000:
            return "Senior-paid Engineering employee"
        case Employee(department="Engineering"):
            return "Engineering employee"
        case Employee(salary=salary) if salary >= 100_000:
            return "High-paid employee"
        case Employee():
            return "Other employee"
        case _:
            return "Invalid object"


person = Employee("Ada", "Engineering", 120_000)
print(classify_employee(person))
```

## Lab 12 --- Mini project: command-line banking simulator

Build a menu-driven program with these features:

1.  Show balance.
2.  Deposit money.
3.  Withdraw money.
4.  Exit.

Rules:

-   Starting balance is 10,000.
-   Deposit must be positive.
-   Withdrawal must be positive and cannot exceed the balance.
-   Invalid menu options must be handled.
-   Use `match-case` for command dispatch.
-   Use `if` statements for amount validation.
-   Keep the program running until the user chooses exit.

**Reference implementation**

```python
balance = 10_000.0

while True:
    print("\n--- Banking Menu ---")
    print("1. Show balance")
    print("2. Deposit")
    print("3. Withdraw")
    print("4. Exit")

    choice = input("Choose an option: ").strip()

    match choice:
        case "1":
            print(f"Balance: {balance:.2f}")

        case "2":
            try:
                amount = float(input("Deposit amount: "))
            except ValueError:
                print("Enter a valid amount.")
                continue

            if amount <= 0:
                print("Deposit must be positive.")
            else:
                balance += amount
                print(f"Deposited {amount:.2f}")

        case "3":
            try:
                amount = float(input("Withdrawal amount: "))
            except ValueError:
                print("Enter a valid amount.")
                continue

            if amount <= 0:
                print("Withdrawal must be positive.")
            elif amount > balance:
                print("Insufficient balance.")
            else:
                balance -= amount
                print(f"Withdrawn {amount:.2f}")

        case "4":
            print("Thank you.")
            break

        case _:
            print("Invalid option.")
```

**Extension tasks**

-   Add transaction history.
-   Add a daily withdrawal limit.
-   Add a PIN verification step (do not treat this demonstration as
    secure authentication).
-   Move deposit and withdrawal logic into functions.
-   Add tests for all validation boundaries.
-   Represent transactions as dictionaries and use mapping patterns to
    classify them.

---

# Advanced Practice Questions

Try these without looking at the earlier examples.

## A. Conceptual questions

1.  What is a Boolean expression?
2.  What is the difference between a conditional statement and a
    conditional expression?
3.  Explain the execution order of an `if-elif-else` ladder.
4.  Why does condition ordering matter?
5.  What is the difference between `==` and `is`?
6.  Why should `None` normally be checked with `is None`?
7.  What values are falsy in Python?
8.  What is truthiness? How can a custom class define it?
9.  Explain short-circuit evaluation with one `and` and one `or`
    example.
10. Why does `and` sometimes return a non-Boolean value?
11. What is the difference between `if not items` and
    `if items is None`?
12. Explain comparison chaining.
13. What is a nested conditional? When is it appropriate?
14. What does the conditional expression return?
15. What is the walrus operator, and when should it be avoided?
16. In which Python version was structural pattern matching introduced?
17. How is `match-case` more expressive than a traditional switch
    statement?
18. What does `case _` mean?
19. What is a capture pattern?
20. Why does `case expected` not compare against an existing variable?
21. What are OR patterns and what restriction applies to their captured
    names?
22. What is a sequence pattern?
23. What does a starred sequence pattern capture?
24. How does a mapping pattern behave when the dictionary has extra
    keys?
25. What does `**rest` capture in a mapping pattern?
26. What is a class pattern?
27. What is `__match_args__`?
28. What is a guard in structural pattern matching?
29. When should `if-elif` be preferred over `match-case`?
30. Why is a fallback case important when processing external data?

## B. Predict the output

For each snippet, predict the output before running it.

**1.**

```python
print(bool([]), bool([0]), bool(""), bool(" "))
```

**2.**

```python
x = 0
print(x or 100)
print(x and 100)
```

**3.**

```python
age = 18
print(18 <= age < 60)
```

**4.**

```python
value = None
print(value is None)
print(value == False)
```

**5.**

```python
role = "user"
if role == "admin" or "owner":
    print("Allowed")
else:
    print("Denied")
```

**6.**

```python
value = [1, 2, 3]
match value:
    case [first, *rest]:
        print(first, rest)
    case _:
        print("No match")
```

**7.**

```python
payload = {"type": "created", "id": 10, "extra": True}
match payload:
    case {"type": "created", "id": item_id}:
        print(item_id)
```

**8.**

```python
number = 5
match number:
    case 1 | 2 | 3:
        print("Small")
    case n if n > 3:
        print("Large")
    case _:
        print("Other")
```

## C. Find and fix the bug

1.  `if age = 18:`
2.  `if role == "admin" or "owner":`
3.  A grade ladder checks `marks >= 40` before `marks >= 90`.
4.  A program uses `items is None` to test whether a list is empty.
5.  A `match` statement places `case value:` before all specific cases.
6.  A program uses `case expected:` intending to compare against an
    existing variable.
7.  A nested `else` is aligned with the wrong `if`.
8.  A condition uses `or` where both requirements must be true.

## D. Programming challenges

1.  Find the largest of three numbers without using `max()`.
2.  Find the middle value of three distinct numbers.
3.  Determine whether a year is a leap year.
4.  Build a calculator for `+`, `-`, `*`, `/`, `//`, `%`, and `**`.
5.  Validate a date's month and day range (for full calendar validity,
    account for month lengths and leap years).
6.  Build a shipping-cost calculator using order amount and delivery
    region.
7.  Create a role-based permission system.
8.  Build a traffic-light controller using `match-case`.
9.  Parse commands such as `["create", "user", 42]` with sequence
    patterns.
10. Parse nested event dictionaries with mapping patterns.
11. Model a set of geometric shapes with dataclasses and class patterns.
12. Write unit tests for a discount calculator, including every
    boundary.

---

## Knowledge checkpoint

You are ready to move on when you can do all of the following without
copying examples:

-   [ ] Explain Boolean evaluation and truthiness.
-   [ ] Write correct `if`, `if-else`, and `if-elif-else` structures.
-   [ ] Design nested conditions without confusing indentation.
-   [ ] Combine conditions with `and`, `or`, and `not`.
-   [ ] Use short-circuit evaluation safely.
-   [ ] Distinguish `None`, empty values, zero, and `False`.
-   [ ] Use membership and comparison chaining.
-   [ ] Write readable conditional expressions.
-   [ ] Explain and use assignment expressions responsibly.
-   [ ] Match literals, alternatives, and wildcard patterns.
-   [ ] Unpack sequences and mappings with patterns.
-   [ ] Use class patterns and guards.
-   [ ] Select the right tool between `if` and `match`.
-   [ ] Test boundary values and unexpected inputs.
-   [ ] Complete the banking mini project and explain every decision
    branch.

## Chapter summary

Conditional logic controls which path a program follows. `if`, `elif`,
and `else` handle Boolean decisions; logical operators combine
conditions; truthiness allows Python objects to be tested directly; and
short-circuit evaluation can prevent unnecessary or unsafe evaluation.
Conditional expressions provide compact value selection.

Structural pattern matching (`match` / `case`, Python 3.10+) goes
further than simple equality dispatch: it can inspect and unpack the
shape of sequences, mappings, and class instances, while guards add
extra conditions. Use it when the structure of incoming data is central
to the decision. Use ordinary conditionals for ranges and general
Boolean predicates.

Professional conditional code is not code with the fewest lines. It is
code whose cases, boundaries, fallbacks, and intent are easy to
understand, test, and maintain.

---

## Further reading

-   Python Language Reference --- Compound statements:
    https://docs.python.org/3/reference/compound_stmts.html
-   Python Tutorial --- More Control Flow Tools:
    https://docs.python.org/3/tutorial/controlflow.html
-   Python Language Reference --- Expressions:
    https://docs.python.org/3/reference/expressions.html
-   PEP 634 --- Structural Pattern Matching: Specification:
    https://peps.python.org/pep-0634/
-   PEP 635 --- Structural Pattern Matching: Motivation and Rationale:
    https://peps.python.org/pep-0635/
-   PEP 636 --- Structural Pattern Matching: Tutorial:
    https://peps.python.org/pep-0636/
