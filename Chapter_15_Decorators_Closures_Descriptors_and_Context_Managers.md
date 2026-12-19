# Chapter 15 — Decorators, Closures, Descriptors and Context Managers

------------------------------------------------------------------------

## Chapter learning objectives

By the end of this chapter, you will be able to:

1.  Explain Python’s lexical scoping rules and the LEGB name-resolution
    model.
2.  Distinguish local, enclosing, global, and built-in namespaces.
3.  Understand nested functions, closures, free variables, and late
    binding.
4.  Use `nonlocal` and `global` correctly.
5.  Explain functions as first-class objects.
6.  Build decorators with and without arguments.
7.  Preserve wrapped-function metadata with `functools.wraps`.
8.  Understand decorator application order and stacking.
9.  Implement class decorators and callable-object decorators.
10. Use decorators for logging, timing, validation, caching, retries,
    and authorization.
11. Explain Python’s descriptor protocol.
12. Implement data and non-data descriptors.
13. Understand `__get__`, `__set__`, and `__delete__`.
14. Explain how properties, methods, and slots relate to descriptors.
15. Implement context managers with `with`.
16. Use `contextlib.contextmanager` and `asynccontextmanager`.
17. Understand context-manager exception handling and cleanup
    guarantees.
18. Use `ContextVar` for context-local state.
19. Recognize common design errors and security risks.
20. Select the simplest abstraction that safely solves a real problem.

------------------------------------------------------------------------

## 1. The big picture

Closures, decorators, descriptors, and context managers are connected by
a common Python idea: **objects can participate in behavior through
protocols and references**.

- A closure retains access to variables from an enclosing lexical scope.
- A decorator receives an object, usually a function or class, and
  returns a replacement or enhanced object.
- A descriptor controls attribute access on an object or class.
- A context manager controls setup and cleanup around a block of code.

These features are important because they let Python libraries express
reusable behavior without requiring every caller to repeat the same
implementation.

Examples from everyday Python include:

``` python
@property
def balance(self):
    return self._balance
```

``` python
@classmethod
def from_string(cls, value):
    ...
```

``` python
@functools.lru_cache
def expensive_lookup(key):
    ...
```

``` python
with open("data.txt", encoding="utf-8") as file:
    contents = file.read()
```

The syntax is compact, but the underlying mechanisms are worth
understanding carefully.

------------------------------------------------------------------------

# Part I — Scope, Nested Functions and Closures

## 2. Python name resolution and the LEGB rule

When Python evaluates a name, it searches namespaces according to the
LEGB rule:

1.  **Local** — the current function’s local namespace.
2.  **Enclosing** — namespaces of enclosing functions, from nearest
    outward.
3.  **Global** — the module’s global namespace.
4.  **Built-in** — names supplied by the `builtins` module.

Example:

``` python
message = "global"


def outer():
    message = "enclosing"

    def inner():
        message = "local"
        print(message)

    inner()


outer()  # local
```

The `message` inside `inner()` is local because assignment occurs in
that function.

### 2.1 Local variables are determined by binding operations

A name assigned anywhere in a function is generally treated as local
throughout that function unless declared `global` or `nonlocal`.

``` python
count = 10


def update():
    print(count)
    count = 20
```

Calling `update()` raises `UnboundLocalError`. Python classifies `count`
as local because of the assignment, so the earlier read tries to access
an uninitialized local variable.

Correct alternatives depend on intent:

``` python
count = 10


def read_global():
    print(count)


def update_global():
    global count
    count = 20
```

### 2.2 `global`

`global` tells Python that assignments to a name inside the function
should bind the module-level name.

``` python
status = "idle"


def activate():
    global status
    status = "active"


activate()
print(status)
```

`global` does not mean a variable is globally visible everywhere in the
program; it refers to the current module’s global namespace.

### 2.3 `nonlocal`

`nonlocal` tells Python to bind to an existing name in the nearest
enclosing function scope, excluding the global scope.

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

A `nonlocal` name must already exist in an enclosing function scope.

### 2.4 `global` versus `nonlocal`

| Keyword    | Target scope                         | Typical purpose                     |
|------------|--------------------------------------|-------------------------------------|
| `global`   | Module namespace                     | Rebind a module-level name          |
| `nonlocal` | Nearest enclosing function namespace | Rebind a closure variable           |
| Neither    | Normal LEGB lookup                   | Read names or create local bindings |

Prefer explicit objects and dependency passing over extensive global
mutable state.

------------------------------------------------------------------------

## 3. Nested functions

A nested function is defined inside another function.

``` python
def outer():
    print("outer starts")

    def inner():
        print("inner runs")

    inner()


outer()
```

The inner function is created when execution reaches its definition. It
is normally accessible only through the enclosing function unless it is
returned or otherwise exposed.

Nested functions are useful for:

- Encapsulating helper logic.
- Building closures.
- Implementing decorators.
- Creating callbacks with retained configuration.
- Hiding implementation details.

### 3.1 Functions are first-class objects

In Python, functions are objects. They can be:

- Assigned to variables.
- Passed as arguments.
- Returned from other functions.
- Stored in lists, dictionaries, or object attributes.
- Decorated and wrapped.

``` python
def greet(name):
    return f"Hello, {name}"


alias = greet
print(alias("Ada"))


def execute(function, value):
    return function(value)


print(execute(greet, "Grace"))
```

This capability makes higher-order functions and decorators possible.

### 3.2 Functions can return functions

``` python
def make_greeter():
    def greet(name):
        return f"Hello, {name}"

    return greet


greeter = make_greeter()
print(greeter("Ada"))
```

The returned function remains usable after `make_greeter()` has
finished.

------------------------------------------------------------------------

## 4. Closures

A **closure** is a function together with the environment needed to
access variables from its enclosing lexical scope.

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

The inner function retains access to `factor` after the outer function
returns.

### 4.1 Free variables

A variable referenced by a function but not bound locally or globally
within that function may be a free variable supplied by an enclosing
scope.

``` python
def outer():
    label = "Python"

    def inner():
        return label

    return inner
```

Here, `label` is free in `inner()` and belongs to the enclosing scope.

### 4.2 Inspecting closure cells

Functions expose closure information through `__closure__`, and code
objects expose free-variable names through `co_freevars`.

``` python
def make_power(exponent):
    def power(number):
        return number ** exponent
    return power


square = make_power(2)

print(square.__code__.co_freevars)
print(square.__closure__[0].cell_contents)
```

This is useful for learning and debugging. Application logic should not
normally depend on manually modifying closure cells.

### 4.3 Closures retain references, not frozen snapshots

A closure captures access to a variable binding, not necessarily a copy
of the value at function-definition time.

``` python
def make_reader():
    value = 10

    def read():
        return value

    def change(new_value):
        nonlocal value
        value = new_value

    return read, change


read, change = make_reader()
print(read())  # 10
change(50)
print(read())  # 50
```

The closure observes the updated binding.

### 4.4 Late binding in loops

A common closure bug occurs when functions created in a loop all refer
to the same loop variable.

``` python
functions = []

for number in range(3):
    functions.append(lambda: number)


print([function() for function in functions])
```

The functions are called after the loop, when `number` has its final
value. The result is `[2, 2, 2]`.

Capture the current value using a default argument:

``` python
functions = []

for number in range(3):
    functions.append(lambda number=number: number)


print([function() for function in functions])
```

Or use a factory:

``` python
def make_function(value):
    return lambda: value


functions = [make_function(number) for number in range(3)]
print([function() for function in functions])
```

### 4.5 Closure versus object instance

A closure can retain small pieces of state without defining a class:

``` python
def make_counter():
    value = 0

    def increment():
        nonlocal value
        value += 1
        return value

    return increment
```

A class may be clearer when state has multiple fields, needs several
operations, requires inheritance, or should expose a meaningful type.

| Closure                                  | Class instance                    |
|------------------------------------------|-----------------------------------|
| Compact private state                    | Explicit named state              |
| Often ideal for one or a few operations  | Better for richer behavior        |
| No custom type required                  | Defines a reusable type           |
| State accessed through captured bindings | State accessed through attributes |

------------------------------------------------------------------------

## 5. Closures in practical designs

### 5.1 Configurable validation

``` python
def make_range_validator(minimum, maximum):
    def validate(value):
        return minimum <= value <= maximum
    return validate


is_valid_age = make_range_validator(0, 120)

print(is_valid_age(35))
print(is_valid_age(150))
```

### 5.2 Stateful counter

``` python
def make_counter(start=0, step=1):
    current = start

    def next_value():
        nonlocal current
        result = current
        current += step
        return result

    return next_value


counter = make_counter(10, 5)
print(counter())  # 10
print(counter())  # 15
```

### 5.3 Closure limitations

Closures can become difficult to maintain when:

- Many variables are captured.
- State transitions are complex.
- Several related operations need access to the same state.
- Hidden mutation makes behavior difficult to trace.
- Testing requires inspecting implementation details.

In those situations, a class or an explicit state object is often more
maintainable.

------------------------------------------------------------------------

# Part II — Decorators

## 6. What is a decorator?

A decorator is a callable that takes another object and returns an
object, commonly a replacement function or class.

The `@` syntax is convenient transformation syntax.

``` python
@decorator
def target():
    pass
```

Conceptually, this is equivalent to:

``` python
def target():
    pass

target = decorator(target)
```

The decorated name refers to the returned object.

### 6.1 A minimal decorator

``` python
def announce(function):
    def wrapper():
        print("Before call")
        result = function()
        print("After call")
        return result

    return wrapper


@announce
def greet():
    print("Hello")


greet()
```

The wrapper adds behavior before and after the original function.

### 6.2 A general-purpose function wrapper

A wrapper should normally accept arbitrary positional and keyword
arguments and return the wrapped function’s result.

``` python
def announce(function):
    def wrapper(*args, **kwargs):
        print("Calling:", function.__name__)
        return function(*args, **kwargs)

    return wrapper
```

Without `*args` and `**kwargs`, the decorator may only work with a
narrow function signature.

### 6.3 Preserve metadata with `functools.wraps`

A naive wrapper replaces useful metadata such as the original function’s
name and docstring.

``` python
from functools import wraps


def announce(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        print("Calling:", function.__name__)
        return function(*args, **kwargs)

    return wrapper
```

`wraps()` copies important metadata and sets `__wrapped__`, which
supports introspection tools and signature inspection.

Use `@wraps(function)` for ordinary function wrappers unless there is a
specific reason not to.

### 6.4 Inspecting a wrapped function

``` python
import inspect


def decorator(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        return function(*args, **kwargs)
    return wrapper


@decorator
def calculate(left, right=10):
    """Add two values."""
    return left + right


print(calculate.__name__)
print(calculate.__doc__)
print(inspect.signature(calculate))
print(inspect.unwrap(calculate))
```

The `wraps` metadata helps tools see through the wrapper. It does not
make every runtime behavior identical to the original function.

------------------------------------------------------------------------

## 7. Decorators with arguments

A decorator that accepts configuration needs an additional function
layer.

``` python
def repeat(times):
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
    print(f"Hello, {name}")


greet("Ada")
```

The conceptual transformation is:

``` python
greet = repeat(3)(greet)
```

The layers are:

1.  `repeat(3)` creates a configured decorator.
2.  The decorator receives the original function.
3.  The decorator returns a wrapper.
4.  The wrapper runs when the decorated function is called.

### 7.1 Validate decorator configuration

``` python
def repeat(times):
    if not isinstance(times, int) or isinstance(times, bool) or times < 0:
        raise ValueError("times must be a non-negative integer")

    def decorator(function):
        @wraps(function)
        def wrapper(*args, **kwargs):
            result = None
            for _ in range(times):
                result = function(*args, **kwargs)
            return result
        return wrapper
    return decorator
```

Validate configuration at decoration time when possible, rather than
waiting until the first function call.

### 7.2 A decorator supporting both forms

Some decorators should work as either `@trace` or `@trace(...)`.

``` python
from functools import wraps


def trace(function=None, *, prefix="CALL"):
    def decorator(target):
        @wraps(target)
        def wrapper(*args, **kwargs):
            print(prefix, target.__qualname__)
            return target(*args, **kwargs)
        return wrapper

    if function is None:
        return decorator

    return decorator(function)


@trace
def first():
    return 1


@trace(prefix="RUN")
def second():
    return 2
```

This dual-form pattern is useful, but do not use it unless both forms
materially improve the API.

------------------------------------------------------------------------

## 8. Decorator stacking and application order

Multiple decorators are applied from the bottom upward.

``` python
@first
@second
def operation():
    pass
```

Conceptually:

``` python
operation = first(second(operation))
```

The decorator nearest the function is applied first.

### 8.1 Demonstrating order

``` python
def first(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        print("first: before")
        result = function(*args, **kwargs)
        print("first: after")
        return result
    return wrapper


def second(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        print("second: before")
        result = function(*args, **kwargs)
        print("second: after")
        return result
    return wrapper


@first
@second
def work():
    print("work")
```

Calling `work()` enters the outer `first` wrapper, then the inner
`second` wrapper, then the original function. Return paths unwind in
reverse order.

### 8.2 Order changes semantics

For example, authorization and caching should be ordered intentionally.
If caching is outside authorization, a cache hit might bypass the
authorization wrapper depending on the exact design and keying behavior.

Do not stack decorators casually when they affect security,
transactions, retries, or caching.

------------------------------------------------------------------------

## 9. Common decorator patterns

### 9.1 Timing decorator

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
            print(f"{function.__qualname__}: {elapsed:.6f}s")
    return wrapper
```

The `finally` block records elapsed time even if the wrapped function
raises. For an async function, this synchronous decorator measures only
the time required to create the coroutine if it does not await it. Async
functions need an async-aware wrapper.

### 9.2 Async-aware timing decorator

``` python
from functools import wraps
from time import perf_counter


def async_measure_time(function):
    @wraps(function)
    async def wrapper(*args, **kwargs):
        start = perf_counter()
        try:
            return await function(*args, **kwargs)
        finally:
            print(
                f"{function.__qualname__}: "
                f"{perf_counter() - start:.6f}s"
            )
    return wrapper
```

This version is for coroutine functions. A production decorator may
explicitly distinguish synchronous and asynchronous callables.

### 9.3 Logging decorator

``` python
import logging
from functools import wraps

logger = logging.getLogger(__name__)


def log_call(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        logger.info("Calling %s", function.__qualname__)
        try:
            result = function(*args, **kwargs)
        except Exception:
            logger.exception("Failed: %s", function.__qualname__)
            raise
        logger.info("Completed %s", function.__qualname__)
        return result
    return wrapper
```

Avoid logging secrets, passwords, access tokens, or sensitive arguments.

### 9.4 Retry decorator

``` python
from functools import wraps
from time import sleep


def retry(max_attempts, delay=0.0, exceptions=(Exception,)):
    if max_attempts < 1:
        raise ValueError("max_attempts must be at least 1")

    def decorator(function):
        @wraps(function)
        def wrapper(*args, **kwargs):
            for attempt in range(1, max_attempts + 1):
                try:
                    return function(*args, **kwargs)
                except exceptions:
                    if attempt == max_attempts:
                        raise
                    if delay:
                        sleep(delay)
        return wrapper
    return decorator
```

Retry only operations that are safe to retry. A network request that
changes account state may not be idempotent. Production retry policies
commonly need exponential backoff, jitter, timeouts, observability, and
a carefully selected exception list.

### 9.5 Validation decorator

``` python
from functools import wraps


def require_positive(function):
    @wraps(function)
    def wrapper(value, *args, **kwargs):
        if value <= 0:
            raise ValueError("value must be positive")
        return function(value, *args, **kwargs)
    return wrapper
```

This decorator is intentionally specialized to a function whose first
argument is the value. Generic validation should make its parameter
contract explicit.

### 9.6 Caching

Prefer the standard library’s caching tools when they fit:

``` python
from functools import lru_cache


@lru_cache(maxsize=256)
def fibonacci(number):
    if number < 2:
        return number
    return fibonacci(number - 1) + fibonacci(number - 2)
```

`lru_cache` requires hashable arguments. It retains references to cached
arguments and results until entries are evicted or the cache is cleared.
It is not suitable for every function, especially functions with side
effects or results that change over time.

### 9.7 Authorization decorator

``` python
from functools import wraps


def require_role(required_role):
    def decorator(function):
        @wraps(function)
        def wrapper(user, *args, **kwargs):
            if required_role not in user.roles:
                raise PermissionError("Insufficient permissions")
            return function(user, *args, **kwargs)
        return wrapper
    return decorator
```

This is an illustrative pattern, not a complete security system.
Authorization must be enforced at trusted boundaries, with roles and
identities obtained from authenticated, validated sources.

------------------------------------------------------------------------

## 10. Class decorators and callable objects

A decorator can also wrap or modify a class.

### 10.1 Class decorator

``` python
def add_label(cls):
    cls.label = cls.__name__.upper()
    return cls


@add_label
class Report:
    pass


print(Report.label)
```

A class decorator receives the class object and returns the class or a
replacement.

### 10.2 Callable object as decorator

An instance can act as a decorator if its class implements `__call__()`.

``` python
from functools import wraps


class CallCounter:
    def __init__(self, function):
        self.function = function
        self.calls = 0
        wraps(function)(self)

    def __call__(self, *args, **kwargs):
        self.calls += 1
        return self.function(*args, **kwargs)


@CallCounter
def add(left, right):
    return left + right


print(add(2, 3))
print(add.calls)
```

This can be useful when the decorator itself needs explicit state. Be
aware that callable instances do not automatically behave exactly like
functions in every introspection, descriptor, or typing scenario.

### 10.3 Decorating methods

A normal function stored on a class participates in the descriptor
protocol and becomes a bound method when accessed through an instance.

A well-designed function decorator usually preserves this behavior
because the wrapper is itself a function:

``` python
from functools import wraps


def log_method(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        print("method:", function.__qualname__)
        return function(*args, **kwargs)
    return wrapper


class Service:
    @log_method
    def run(self, value):
        return value * 2
```

A callable-object decorator may need additional descriptor handling if
it is intended to decorate instance methods.

------------------------------------------------------------------------

## 11. Decorators for generators and coroutines

A decorator must preserve the execution model of the object it wraps.

### 11.1 Generator function decorator

A basic wrapper that calls a generator function and returns its
generator object:

``` python
from functools import wraps


def log_generator(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        print("Creating generator:", function.__qualname__)
        return function(*args, **kwargs)
    return wrapper
```

This logs generator creation, not each yielded value. To observe
iteration, the decorator must wrap or iterate the generator
deliberately.

### 11.2 Coroutine function decorator

``` python
from functools import wraps


def log_async(function):
    @wraps(function)
    async def wrapper(*args, **kwargs):
        print("Starting:", function.__qualname__)
        return await function(*args, **kwargs)
    return wrapper
```

Using a normal `def wrapper` around an async function often changes what
calling the decorated name returns: it may return a coroutine object,
but timing and exception handling around the awaited execution will not
happen unless the wrapper itself awaits it.

### 11.3 Design rule

Know whether the target is:

- A normal function.
- A generator function.
- A coroutine function.
- An asynchronous generator function.

A generic decorator can support multiple kinds, but it must
intentionally preserve the relevant call and iteration semantics.

------------------------------------------------------------------------

# Part III — Descriptors and Attribute Access

## 12. What is a descriptor?

A descriptor is an object that defines one or more of these methods:

- `__get__(self, instance, owner=None)`
- `__set__(self, instance, value)`
- `__delete__(self, instance)`

When a descriptor is stored as a class attribute, Python can invoke
these methods during attribute access.

Descriptors are the foundation of several Python features, including:

- Properties.
- Bound instance methods.
- Class methods and static methods.
- Many ORM field implementations.
- Validation and managed attributes.
- `__slots__` member access.

### 12.1 A simple descriptor

``` python
class Descriptor:
    def __get__(self, instance, owner=None):
        print("Getting attribute")
        return 100


class Example:
    value = Descriptor()


item = Example()
print(item.value)
```

The access `item.value` invokes the descriptor’s `__get__()`.

### 12.2 Descriptor method signatures

| Method                           | Trigger              | Purpose                   |
|----------------------------------|----------------------|---------------------------|
| `__get__(self, instance, owner)` | Attribute read       | Return the managed value  |
| `__set__(self, instance, value)` | Attribute assignment | Validate or store a value |
| `__delete__(self, instance)`     | Attribute deletion   | Define deletion behavior  |

When accessed through the class, `instance` is generally `None`. When
accessed through an instance, it is that instance.

------------------------------------------------------------------------

## 13. Data descriptors and non-data descriptors

The distinction depends on which descriptor methods are implemented.

- A **data descriptor** defines `__set__()` and/or `__delete__()` in
  addition to `__get__()`.
- A **non-data descriptor** defines `__get__()` but neither `__set__()`
  nor `__delete__()`.

This distinction affects attribute lookup precedence.

### 13.1 Simplified instance attribute lookup precedence

For ordinary instance attribute access, the important precedence is:

1.  Data descriptor found on the class or its bases.
2.  Instance attribute dictionary.
3.  Non-data descriptor or other class attribute.
4.  `__getattr__()` fallback, if defined and normal lookup failed.

This is a useful model; custom `__getattribute__()` can change lookup
behavior.

### 13.2 Non-data descriptor example

``` python
class NonData:
    def __get__(self, instance, owner):
        return "descriptor value"


class Example:
    value = NonData()


item = Example()
print(item.value)  # descriptor value

item.__dict__["value"] = "instance value"
print(item.value)  # instance value
```

The instance dictionary shadows a non-data descriptor.

### 13.3 Data descriptor example

``` python
class Data:
    def __get__(self, instance, owner):
        if instance is None:
            return self
        return "descriptor value"

    def __set__(self, instance, value):
        instance.__dict__["_value"] = value


class Example:
    value = Data()


item = Example()
item.__dict__["value"] = "direct dictionary value"
print(item.value)  # descriptor value
```

A data descriptor takes precedence over the same-named instance
dictionary entry.

------------------------------------------------------------------------

## 14. Building a validating descriptor

Descriptors are useful when the same attribute rule must be reused
across many classes.

``` python
class PositiveNumber:
    def __set_name__(self, owner, name):
        self.public_name = name
        self.storage_name = f"_{name}"

    def __get__(self, instance, owner=None):
        if instance is None:
            return self
        return getattr(instance, self.storage_name)

    def __set__(self, instance, value):
        if not isinstance(value, (int, float)) or isinstance(value, bool):
            raise TypeError(f"{self.public_name} must be numeric")
        if value <= 0:
            raise ValueError(f"{self.public_name} must be positive")
        setattr(instance, self.storage_name, value)


class Product:
    price = PositiveNumber()
    weight = PositiveNumber()


product = Product()
product.price = 99.5
product.weight = 1.2
print(product.price)
```

### 14.1 `__set_name__()`

When a descriptor is assigned in a class body, Python calls its
`__set_name__(owner, name)` method during class creation if the method
exists.

It allows the descriptor to discover:

- The owning class.
- The attribute name under which it was assigned.

This is useful for deriving a private storage name.

### 14.2 Why use a separate storage name?

If `__get__()` or `__set__()` reads or writes `instance.price`, it
triggers the descriptor again and can recurse indefinitely.

Store the actual value under a different name, such as `_price`, or in a
dedicated storage structure.

### 14.3 Missing values and defaults

A descriptor may need to handle an attribute before it has been
assigned.

``` python
class ManagedValue:
    def __init__(self, default=None):
        self.default = default

    def __set_name__(self, owner, name):
        self.storage_name = f"_{name}"

    def __get__(self, instance, owner=None):
        if instance is None:
            return self
        return instance.__dict__.get(self.storage_name, self.default)

    def __set__(self, instance, value):
        instance.__dict__[self.storage_name] = value
```

Choose carefully whether a missing value should return a default, raise
`AttributeError`, or be initialized during object construction.

------------------------------------------------------------------------

## 15. Descriptors and properties

`property` is a built-in descriptor that provides managed attribute
access.

``` python
class Circle:
    def __init__(self, radius):
        self.radius = radius

    @property
    def area(self):
        return 3.141592653589793 * self.radius ** 2
```

`circle.area` looks like attribute access, but Python invokes the
property’s getter.

### 15.1 Getter, setter and deleter

``` python
class Temperature:
    def __init__(self, celsius):
        self._celsius = celsius

    @property
    def celsius(self):
        return self._celsius

    @celsius.setter
    def celsius(self, value):
        if value < -273.15:
            raise ValueError("Below absolute zero")
        self._celsius = value

    @celsius.deleter
    def celsius(self):
        del self._celsius
```

A property is usually the simplest way to manage a single class’s
attribute. A custom descriptor is useful when the same behavior should
be reused across many attributes or classes.

### 15.2 Property versus custom descriptor

| Property                              | Custom descriptor                           |
|---------------------------------------|---------------------------------------------|
| Built-in, concise API                 | User-defined reusable protocol              |
| Excellent for class-specific logic    | Excellent for shared attribute behavior     |
| Getter/setter/deleter syntax          | Full control over descriptor protocol       |
| Usually defined per managed attribute | One descriptor class can manage many fields |

------------------------------------------------------------------------

## 16. Functions are descriptors: bound methods

A function stored in a class is a non-data descriptor.

When accessed through an instance, its `__get__()` behavior creates a
bound method that supplies the instance as the first argument.

``` python
class Calculator:
    def add(self, left, right):
        return left + right


calculator = Calculator()

print(calculator.add(2, 3))
print(Calculator.add(calculator, 2, 3))
```

These calls are equivalent in their argument binding.

### 16.1 Inspecting a bound method

``` python
method = calculator.add

print(method.__self__ is calculator)
print(method.__func__ is Calculator.add)
```

A bound method exposes the instance as `__self__` and the underlying
function as `__func__`.

### 16.2 `staticmethod` and `classmethod`

Both are descriptor-based tools for changing method binding.

``` python
class Example:
    @staticmethod
    def utility(value):
        return value * 2

    @classmethod
    def create(cls):
        return cls()
```

- `staticmethod` does not automatically receive an instance or class.
- `classmethod` receives the class as its first argument.

Use `classmethod` for alternative constructors and class-aware behavior;
use `staticmethod` for a function logically namespaced inside a class
but not requiring class or instance state.

------------------------------------------------------------------------

## 17. Descriptors and `__slots__`

`__slots__` can declare a fixed set of instance attributes and may avoid
creating a normal per-instance `__dict__`.

``` python
class Point:
    __slots__ = ("x", "y")

    def __init__(self, x, y):
        self.x = x
        self.y = y
```

Slot attributes are implemented using descriptor machinery at the class
level.

Important considerations:

- A class with slots may not have an instance `__dict__`.
- Subclasses and inheritance affect slot behavior.
- Weak references require appropriate support, such as a `__weakref__`
  slot where needed.
- Slots are not a universal performance optimization; measure before
  adopting them.
- Multiple inheritance with slots requires careful design.

------------------------------------------------------------------------

## 18. Attribute access hooks and descriptors

Python also provides:

- `__getattribute__()` — called for ordinary attribute access.
- `__getattr__()` — called when normal attribute lookup fails.
- `__setattr__()` — called for attribute assignment.
- `__delattr__()` — called for attribute deletion.

These hooks are distinct from the descriptor protocol but interact with
it.

### 18.1 `__getattribute__()` recursion hazard

``` python
class Example:
    def __getattribute__(self, name):
        print("Accessing:", name)
        return object.__getattribute__(self, name)
```

Calling `self.name` inside `__getattribute__()` would recursively invoke
the same method. Use `object.__getattribute__()` to perform the standard
lookup.

### 18.2 `__getattr__()` fallback

``` python
class Settings:
    def __init__(self):
        self.theme = "dark"

    def __getattr__(self, name):
        if name.startswith("optional_"):
            return None
        raise AttributeError(name)
```

`__getattr__()` should raise `AttributeError` for names it does not
handle. Returning arbitrary defaults for every missing attribute can
hide programming errors.

------------------------------------------------------------------------

# Part IV — Context Managers

## 19. What is a context manager?

A context manager defines setup and cleanup behavior around a block of
code.

The `with` statement is commonly used for:

- Opening and closing files.
- Acquiring and releasing locks.
- Managing database transactions.
- Temporary changes to state.
- Managing resources that must be released reliably.

``` python
with open("data.txt", encoding="utf-8") as file:
    contents = file.read()
```

The file is closed when the block exits, including when an exception
occurs.

### 19.1 The context management protocol

A synchronous context manager implements:

- `__enter__()`
- `__exit__(exc_type, exc_value, traceback)`

The value returned by `__enter__()` is bound to the target after `as`.

The `__exit__()` method is called when control leaves the block.

### 19.2 A simple context manager class

``` python
class ManagedResource:
    def __enter__(self):
        print("Acquire resource")
        return self

    def __exit__(self, exc_type, exc_value, traceback):
        print("Release resource")
        return False


with ManagedResource() as resource:
    print("Use resource")
```

Returning `False` means exceptions are not suppressed.

### 19.3 Understanding `__exit__()` arguments

If the block exits normally, all three exception arguments are `None`.

If an exception is raised in the block, `__exit__()` receives:

- The exception type.
- The exception instance.
- The traceback object.

Returning a truthy value suppresses the exception. Returning a false
value, or `None`, allows it to propagate.

Do not suppress exceptions accidentally.

------------------------------------------------------------------------

## 20. Implementing a robust context manager

A resource manager should account for partial setup failures and ensure
cleanup occurs only when acquisition succeeded.

``` python
class ManagedConnection:
    def __init__(self, connection_factory):
        self.connection_factory = connection_factory
        self.connection = None

    def __enter__(self):
        connection = self.connection_factory()
        self.connection = connection
        return connection

    def __exit__(self, exc_type, exc_value, traceback):
        if self.connection is not None:
            self.connection.close()
            self.connection = None
        return False
```

In a production implementation, define what happens if `close()` itself
raises and whether cleanup errors should replace or be chained with an
exception from the block.

### 20.1 Exception-safe cleanup

A context manager’s central job is deterministic cleanup. Use
`try/finally` semantics and avoid relying on garbage collection or
object destruction for timely resource release.

### 20.2 Suppressing selected exceptions

``` python
class IgnoreNotFound:
    def __enter__(self):
        return self

    def __exit__(self, exc_type, exc_value, traceback):
        if exc_type is FileNotFoundError:
            return True
        return False
```

Suppress only the precise exception conditions that are part of the
documented contract. Broad suppression can hide defects.

------------------------------------------------------------------------

## 21. `contextlib.contextmanager`

For many context managers, a generator function decorated with
`contextmanager` is simpler than writing a class.

``` python
from contextlib import contextmanager


@contextmanager
def managed_resource():
    print("setup")
    try:
        yield "resource"
    finally:
        print("cleanup")


with managed_resource() as resource:
    print("using", resource)
```

The code before `yield` performs setup. The yielded value is assigned to
the `as` target. The code after `yield` performs cleanup.

### 21.1 Exception handling around `yield`

If the block raises an exception, that exception is thrown back into the
generator at the `yield` point.

``` python
from contextlib import contextmanager


@contextmanager
def transaction():
    print("begin")
    try:
        yield
    except Exception:
        print("rollback")
        raise
    else:
        print("commit")
```

Re-raise exceptions when the context manager is not explicitly intended
to suppress them.

### 21.2 Context manager must yield exactly once

A generator-based context manager must yield exactly one time for each
use. Yielding zero or multiple times violates the expected protocol and
causes an error.

------------------------------------------------------------------------

## 22. Standard-library context manager utilities

The `contextlib` module provides reusable context-management tools.

### 22.1 `closing()`

Calls an object’s `close()` method when the block exits.

``` python
from contextlib import closing

with closing(open("data.txt", encoding="utf-8")) as file:
    print(file.readline())
```

For files, using `open()` directly in a `with` statement is clearer.
`closing()` is useful for closeable objects that do not implement the
context manager protocol.

### 22.2 `suppress()`

Suppresses selected exception types:

``` python
from contextlib import suppress

with suppress(FileNotFoundError):
    Path("optional.txt").unlink()
```

Import `Path` from `pathlib` before using this example:

``` python
from pathlib import Path
```

Keep suppression narrow.

### 22.3 `redirect_stdout()` and `redirect_stderr()`

Temporarily redirect standard output or error:

``` python
from contextlib import redirect_stdout
from io import StringIO

buffer = StringIO()

with redirect_stdout(buffer):
    print("captured")

print(buffer.getvalue())
```

These tools change process-global stream objects and are not generally
suitable for redirecting output independently across concurrent threads.

### 22.4 `ExitStack`

`ExitStack` manages a variable number of context managers or cleanup
callbacks.

``` python
from contextlib import ExitStack


paths = ["one.txt", "two.txt", "three.txt"]

with ExitStack() as stack:
    files = [
        stack.enter_context(open(path, encoding="utf-8"))
        for path in paths
    ]

    for file in files:
        print(file.readline())
```

If a later acquisition fails, previously entered resources are still
cleaned up as the stack unwinds.

### 22.5 `nullcontext()`

`nullcontext()` provides a context manager that does nothing, useful
when a context manager is optional.

``` python
from contextlib import nullcontext


def read_data(path=None, existing_file=None):
    manager = (
        open(path, encoding="utf-8")
        if path is not None
        else nullcontext(existing_file)
    )

    with manager as file:
        return file.read()
```

The caller remains responsible for the lifetime of `existing_file`.

### 22.6 `ContextDecorator`

`ContextDecorator` allows a context manager to be used as a decorator as
well as with `with`.

``` python
from contextlib import ContextDecorator


class log_execution(ContextDecorator):
    def __enter__(self):
        print("enter")
        return self

    def __exit__(self, exc_type, exc_value, traceback):
        print("exit")
        return False


@log_execution()
def perform():
    print("performing")
```

This is useful when the same setup/cleanup behavior should surround an
entire function call.

------------------------------------------------------------------------

## 23. Asynchronous context managers

An asynchronous context manager implements:

- `__aenter__()`
- `__aexit__()`

Both methods return awaitables.

``` python
class AsyncResource:
    async def __aenter__(self):
        print("async acquire")
        return self

    async def __aexit__(self, exc_type, exc_value, traceback):
        print("async release")
        return False
```

Usage:

``` python
async def main():
    async with AsyncResource() as resource:
        print("use resource")
```

Use `async with` when setup or cleanup requires asynchronous operations.

### 23.1 `asynccontextmanager`

``` python
from contextlib import asynccontextmanager
import asyncio


@asynccontextmanager
async def managed_async_resource():
    print("async setup")
    try:
        yield "async resource"
    finally:
        await asyncio.sleep(0)
        print("async cleanup")


async def main():
    async with managed_async_resource() as resource:
        print(resource)


asyncio.run(main())
```

The asynchronous generator must yield exactly once for each
context-manager use.

### 23.2 Cancellation and cleanup

Asynchronous cleanup may itself need to await. Design it so cancellation
and exceptions do not leak resources. Avoid casually swallowing
`asyncio.CancelledError`; cleanup should generally run in `finally`,
while cancellation semantics remain visible to the caller.

------------------------------------------------------------------------

## 24. Context managers for locks and transactions

### 24.1 Lock management

``` python
import threading

lock = threading.Lock()
shared_value = 0

with lock:
    shared_value += 1
```

The lock is released when the block exits, even if an exception occurs.

For asynchronous code, use `asyncio.Lock` with `async with`.

### 24.2 Database transaction pattern

The exact API depends on the database driver, but the conceptual pattern
is:

``` python
with database.transaction():
    update_account()
    write_audit_record()
```

A transaction context manager may commit on normal exit and roll back
when an exception occurs.

Do not assume every database library uses the same commit, rollback, or
exception semantics. Consult the driver’s documentation.

### 24.3 Nested context managers

``` python
with open("input.txt", encoding="utf-8") as source:
    with open("output.txt", "w", encoding="utf-8") as destination:
        destination.write(source.read())
```

Multiple context managers can also be written in a single `with`
statement:

``` python
with (
    open("input.txt", encoding="utf-8") as source,
    open("output.txt", "w", encoding="utf-8") as destination,
):
    destination.write(source.read())
```

Parenthesized multiple context managers are supported in modern Python.

------------------------------------------------------------------------

## 25. Context-local state with `contextvars`

Thread-local storage is not sufficient for every asynchronous
application because many tasks can run on the same thread.

`ContextVar` provides context-local values that are propagated according
to asynchronous context rules.

``` python
from contextvars import ContextVar

request_id = ContextVar("request_id", default=None)


def log_request():
    print("request:", request_id.get())


token = request_id.set("req-123")
try:
    log_request()
finally:
    request_id.reset(token)
```

The token restores the previous value.

### 25.1 Why `ContextVar` matters

It is useful for values such as:

- Request identifiers.
- Trace identifiers.
- Correlation metadata.
- Contextual logging fields.

Avoid using context variables as a replacement for explicit function
parameters when the dependency is central to the function’s contract.

------------------------------------------------------------------------

# Part V — Combining the Concepts

## 26. Decorators and context managers

A decorator can use a context manager to ensure setup and cleanup around
every call.

``` python
from contextlib import contextmanager
from functools import wraps


@contextmanager
def execution_scope(name):
    print("enter", name)
    try:
        yield
    finally:
        print("exit", name)


def scoped(name):
    def decorator(function):
        @wraps(function)
        def wrapper(*args, **kwargs):
            with execution_scope(name):
                return function(*args, **kwargs)
        return wrapper
    return decorator


@scoped("report")
def generate_report():
    print("generating")
```

This separates the reusable resource lifecycle from the
function-wrapping behavior.

## 27. Descriptors and decorators

Descriptors manage attribute access; decorators transform functions or
classes. They can be combined, but ordering matters.

For example, `classmethod` and `staticmethod` are descriptors and are
commonly written as decorators.

``` python
class User:
    @classmethod
    def from_name(cls, name):
        return cls()
```

Here the function is first transformed by `classmethod`, which returns a
descriptor stored in the class namespace.

A custom decorator applied above `@classmethod` receives the
`classmethod` descriptor object, not necessarily the underlying
function. A decorator intended for methods should document whether it
supports descriptor objects and where it must appear in a stack.

## 28. Choosing the right abstraction

| Requirement                                   | Appropriate tool      |
|-----------------------------------------------|-----------------------|
| Retain a small lexical environment            | Closure               |
| Add behavior around function calls            | Decorator             |
| Reuse validation across managed attributes    | Descriptor            |
| Compute a value when an attribute is accessed | Property              |
| Guarantee setup and cleanup around a block    | Context manager       |
| Manage asynchronous setup and cleanup         | Async context manager |
| Store request/task-local metadata             | `ContextVar`          |
| Model rich state and multiple operations      | Class                 |
| Manage several dynamically acquired resources | `ExitStack`           |

Prefer the simplest tool that clearly expresses the required behavior.
Do not use descriptors or decorators merely to make code appear
advanced.

------------------------------------------------------------------------

## 29. Common mistakes and debugging guide

| Mistake                                | Cause                                       | Correction                                  |
|----------------------------------------|---------------------------------------------|---------------------------------------------|
| `UnboundLocalError`                    | Assignment makes a name local               | Use the intended scope explicitly           |
| Late-binding closure bug               | Loop variable is looked up when called      | Capture a value or use a factory            |
| Decorator loses function metadata      | Wrapper replaces original metadata          | Use `functools.wraps`                       |
| Wrapper rejects arguments              | Fixed wrapper signature                     | Use `*args, **kwargs` when appropriate      |
| Decorator changes async behavior       | Synchronous wrapper does not await target   | Use an async-aware wrapper                  |
| Retry duplicates side effects          | Operation is not idempotent                 | Retry only safe operations                  |
| Descriptor recursion                   | Descriptor accesses its own managed name    | Use separate backing storage                |
| Instance value unexpectedly ignored    | Data descriptor has higher precedence       | Understand descriptor lookup order          |
| Context manager hides errors           | `__exit__()` returns truthy unintentionally | Return false unless suppression is intended |
| Resource leak on failure               | Cleanup not protected by `finally`          | Use context management                      |
| Generator context manager yields twice | Protocol requires one yield                 | Yield exactly once                          |
| Async cleanup is skipped               | Incorrect lifecycle/cancellation handling   | Use `async with` and `finally`              |
| Context state leaks                    | Token not reset                             | Reset in `finally`                          |
| Overengineering                        | Advanced protocol used for simple logic     | Prefer ordinary functions and properties    |

------------------------------------------------------------------------

## 30. Practical labs

Complete each lab with unit tests and a brief explanation of the
underlying protocol.

### Lab 1 — LEGB scope experiments

Create nested functions that define the same variable name in local,
enclosing, global, and built-in scopes.

Requirements:

- Predict the resolved value.
- Demonstrate `UnboundLocalError`.
- Correct the examples with `global` and `nonlocal`.
- Explain why built-in names should not be shadowed unnecessarily.

### Lab 2 — Closure-based configurable validator

Implement a factory that creates validators for:

- Numeric ranges.
- Allowed string values.
- String length limits.

Requirements:

- Keep configuration private in closures.
- Reject invalid configuration early.
- Test boundary values.

### Lab 3 — Late-binding correction

Create a list of functions inside a loop.

Requirements:

- Demonstrate the late-binding result.
- Fix it using a default argument.
- Fix it again using a factory function.
- Explain the difference.

### Lab 4 — Stateful closure counter

Implement a counter supporting:

- Initial value.
- Increment step.
- Reset operation.
- Current-value inspection.

Decide whether a closure or class provides the clearer interface and
justify the choice.

### Lab 5 — Logging decorator

Implement a decorator that logs:

- Function qualified name.
- Call start and completion.
- Exceptions before re-raising.

Requirements:

- Preserve metadata.
- Support positional and keyword arguments.
- Avoid logging sensitive argument values.

### Lab 6 — Configurable retry decorator

Implement configurable retries.

Requirements:

- Maximum attempts.
- Selected exception types.
- Exponential backoff.
- Optional jitter.
- No retry after the final attempt.
- Tests for success, failure, and non-retryable exceptions.

Document why the decorated operation must be safe to retry.

### Lab 7 — Async timing decorator

Implement a decorator for coroutine functions.

Requirements:

- Preserve metadata.
- Measure actual awaited execution.
- Record elapsed time even when an exception occurs.
- Test successful and failing coroutines.

### Lab 8 — Decorator stacking

Create two decorators that record entry and exit events.

Requirements:

- Stack them in both orders.
- Record the exact call sequence.
- Explain why decorator order changes behavior.

### Lab 9 — Reusable validation descriptor

Implement a descriptor that supports:

- Type validation.
- Optional minimum and maximum.
- Per-instance values.
- Helpful error messages.
- Reuse across multiple fields.

### Lab 10 — Property and descriptor comparison

Implement the same validation rule using:

- A property.
- A custom descriptor.

Compare clarity, reuse, and testing effort.

### Lab 11 — Context manager class

Create a context manager for a simulated resource.

Requirements:

- Acquire on entry.
- Release on exit.
- Handle exceptions.
- Do not suppress exceptions.
- Test cleanup after normal and exceptional exits.

### Lab 12 — Generator context manager

Reimplement Lab 11 with `contextlib.contextmanager`.

Compare the class and generator-based implementations.

### Lab 13 — Dynamic resource management

Use `ExitStack` to open an arbitrary number of files.

Requirements:

- Handle an acquisition failure partway through.
- Ensure previously opened files close.
- Process the files without loading all contents into memory.

### Lab 14 — Async context manager

Build an asynchronous resource manager.

Requirements:

- Await acquisition and release.
- Use `async with`.
- Test normal exit, exceptions, and cancellation behavior.

### Lab 15 — Context-local request metadata

Use `ContextVar` to associate a request ID with asynchronous tasks.

Requirements:

- Run multiple tasks with distinct IDs.
- Verify each task sees the correct value.
- Reset tokens correctly.
- Explain why a simple global variable is unsafe.

------------------------------------------------------------------------

## 31. Conceptual review questions

1.  What is lexical scoping?
2.  What does LEGB stand for?
3.  Why can assignment cause `UnboundLocalError`?
4.  What does `global` do?
5.  What does `nonlocal` do?
6.  What is a nested function?
7.  What does it mean that functions are first-class objects?
8.  What is a closure?
9.  What is a free variable?
10. Does a closure capture a frozen copy of every enclosing value?
11. What is late binding?
12. How can default arguments avoid a loop closure bug?
13. When is a class preferable to a closure?
14. What is a decorator?
15. What transformation does `@decorator` perform?
16. Why should decorators generally use `functools.wraps`?
17. What is a decorator factory?
18. In what order are stacked decorators applied?
19. Why does decorator order matter?
20. How does a class decorator work?
21. How can an instance be callable?
22. Why must async functions use async-aware wrappers for awaited
    timing?
23. What is a descriptor?
24. What are `__get__`, `__set__`, and `__delete__`?
25. What is a data descriptor?
26. What is a non-data descriptor?
27. What is the simplified instance attribute lookup precedence?
28. Why does a descriptor need a separate backing attribute?
29. What does `__set_name__()` do?
30. How is `property` related to descriptors?
31. Why are functions descriptors?
32. How does a bound method receive its instance?
33. What is the difference between `staticmethod` and `classmethod`?
34. How do slots relate to descriptors?
35. What does `__getattribute__()` do?
36. When is `__getattr__()` called?
37. What is a context manager?
38. What are `__enter__()` and `__exit__()`?
39. What do the three exception arguments to `__exit__()` represent?
40. How does a truthy `__exit__()` return value affect an exception?
41. How does `contextlib.contextmanager` work?
42. Why must a generator-based context manager yield exactly once?
43. What is `ExitStack` useful for?
44. What is the purpose of `nullcontext()`?
45. What is the difference between `with` and `async with`?
46. What does `asynccontextmanager` provide?
47. Why is cleanup important during cancellation?
48. What is `ContextVar`?
49. Why is context-local state useful in asynchronous applications?
50. How can decorators and context managers be combined?

------------------------------------------------------------------------

## 32. Predict the output

Predict the output or exception before running each snippet.

### Question 1 — LEGB

``` python
value = "global"


def outer():
    value = "enclosing"

    def inner():
        print(value)

    inner()


outer()
```

### Question 2 — Local binding

``` python
value = 10


def update():
    print(value)
    value = 20


update()
```

Identify the exception and explain why it occurs.

### Question 3 — Closure state

``` python
def make_counter():
    count = 0

    def increment():
        nonlocal count
        count += 1
        return count

    return increment


counter = make_counter()
print(counter())
print(counter())
```

### Question 4 — Late binding

``` python
functions = []

for number in range(3):
    functions.append(lambda: number)

print([function() for function in functions])
```

### Question 5 — Decorator order

``` python
def first(function):
    def wrapper():
        print("first")
        return function()
    return wrapper


def second(function):
    def wrapper():
        print("second")
        return function()
    return wrapper


@first
@second
def run():
    print("run")


run()
```

### Question 6 — Metadata

``` python
from functools import wraps


def decorator(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        return function(*args, **kwargs)
    return wrapper


@decorator
def calculate():
    """Calculation function."""


print(calculate.__name__)
print(calculate.__doc__)
```

### Question 7 — Descriptor precedence

``` python
class NonData:
    def __get__(self, instance, owner):
        return "descriptor"


class Example:
    value = NonData()


item = Example()
item.value = "instance"
print(item.value)
```

### Question 8 — Context manager suppression

``` python
class Manager:
    def __enter__(self):
        return self

    def __exit__(self, exc_type, exc_value, traceback):
        print(exc_type.__name__)
        return True


with Manager():
    raise ValueError("problem")

print("continued")
```

Explain why execution reaches the final print.

------------------------------------------------------------------------

## 33. Debugging exercises

Find the defect, explain its cause, and provide a corrected
implementation.

### Exercise 1 — Incorrect closure update

``` python
def make_counter():
    count = 0

    def increment():
        count += 1
        return count

    return increment
```

Correct the scope declaration.

### Exercise 2 — Late-bound loop functions

``` python
callbacks = []

for index in range(5):
    callbacks.append(lambda: print(index))
```

Make each callback retain its own index.

### Exercise 3 — Decorator loses metadata

``` python
def trace(function):
    def wrapper(*args, **kwargs):
        print("trace")
        return function(*args, **kwargs)
    return wrapper
```

Preserve the wrapped function’s metadata and explain the purpose of
`__wrapped__`.

### Exercise 4 — Wrapper rejects keyword arguments

``` python
def decorate(function):
    def wrapper(value):
        return function(value)
    return wrapper
```

Make the wrapper compatible with the original function’s positional and
keyword arguments.

### Exercise 5 — Incorrect async timing

``` python
def timer(function):
    def wrapper(*args, **kwargs):
        start = perf_counter()
        result = function(*args, **kwargs)
        print(perf_counter() - start)
        return result
    return wrapper
```

Adapt it for a coroutine function so the timer measures awaited
execution.

### Exercise 6 — Descriptor recursion

``` python
class Field:
    def __get__(self, instance, owner):
        return instance.value

    def __set__(self, instance, value):
        instance.value = value
```

Use a backing storage name to prevent recursive descriptor access.

### Exercise 7 — Incorrect descriptor precedence assumption

A developer expects an instance dictionary entry to override a
descriptor that implements both `__get__()` and `__set__()`.

Explain why that expectation is incorrect and demonstrate the correct
lookup behavior.

### Exercise 8 — Context manager suppresses everything

``` python
class UnsafeManager:
    def __enter__(self):
        return self

    def __exit__(self, exc_type, exc_value, traceback):
        return True
```

Change it so exceptions propagate. If suppression is needed, suppress
only a documented exception type.

### Exercise 9 — Cleanup not guaranteed

``` python
def process():
    resource = acquire()
    do_work(resource)
    resource.close()
```

Refactor using a context manager or `try/finally` so cleanup occurs if
`do_work()` raises.

### Exercise 10 — Incorrect generator context manager

``` python
from contextlib import contextmanager


@contextmanager
def manager():
    yield "resource"
    yield "another resource"
```

Explain why this violates the generator context manager protocol and
correct it.

------------------------------------------------------------------------

## 34. Programming challenges

1.  Build a closure-based configurable rate limiter and document its
    concurrency limitations.
2.  Implement a closure that creates independent sequence generators
    with configurable start and step.
3.  Create a decorator that validates function arguments using an
    explicit schema.
4.  Implement a decorator that records call counts and exposes a reset
    operation.
5.  Build a retry decorator with exponential backoff, jitter, exception
    filtering, and tests.
6.  Implement a decorator that works with both synchronous and
    asynchronous functions.
7.  Create a class decorator that registers subclasses in a registry.
8.  Implement a callable-object decorator that tracks per-function
    statistics.
9.  Build a reusable descriptor for type validation and range
    constraints.
10. Implement a descriptor that lazily computes and caches an attribute.
11. Create a descriptor that prevents reassignment after initial
    assignment.
12. Implement a property-backed model with validated derived values.
13. Build a context manager that temporarily changes the working
    directory and always restores it.
14. Implement a transaction context manager with commit and rollback
    behavior using a simulated database.
15. Use `ExitStack` to manage a dynamic set of resources.
16. Create a context manager that captures output and returns the
    captured text.
17. Implement an asynchronous context manager for a simulated network
    session.
18. Use `ContextVar` to propagate trace IDs through nested asynchronous
    calls.
19. Combine a decorator with a context manager to measure and log a
    function’s execution scope.
20. Write tests for decorator metadata, descriptor precedence, exception
    propagation, cleanup, and cancellation.

------------------------------------------------------------------------

## 35. Chapter checkpoint

- [ ] Explain LEGB name resolution.
- [ ] Distinguish local, enclosing, global, and built-in names.
- [ ] Use `global` and `nonlocal` correctly.
- [ ] Explain first-class functions and nested functions.
- [ ] Create and inspect closures.
- [ ] Fix late-binding closure bugs.
- [ ] Decide when a closure should become a class.
- [ ] Implement a basic decorator.
- [ ] Preserve metadata with `functools.wraps`.
- [ ] Implement a decorator factory.
- [ ] Explain decorator stacking order.
- [ ] Write sync-aware and async-aware wrappers.
- [ ] Explain class decorators and callable-object decorators.
- [ ] Define data and non-data descriptors.
- [ ] Use `__get__`, `__set__`, `__delete__`, and `__set_name__`.
- [ ] Explain descriptor lookup precedence.
- [ ] Explain properties and bound methods as descriptor-based features.
- [ ] Understand attribute access hooks and slots.
- [ ] Implement a context manager class.
- [ ] Use `contextlib.contextmanager`.
- [ ] Explain exception propagation and suppression.
- [ ] Use `ExitStack`, `closing`, `suppress`, and `nullcontext`.
- [ ] Implement asynchronous context managers.
- [ ] Use `ContextVar` safely.
- [ ] Test cleanup on normal exit, exceptions, and cancellation.

------------------------------------------------------------------------

## 36. Summary

Python’s lexical scoping rules determine how names are resolved. Nested
functions can retain access to enclosing variables, creating closures.
Closures are useful for small pieces of retained configuration or state,
while classes are often clearer for richer stateful abstractions.

Decorators transform functions or classes and provide reusable behavior
such as logging, timing, validation, caching, retries, and
authorization. A reliable function decorator generally accepts `*args`
and `**kwargs`, preserves metadata with `functools.wraps`, and respects
whether the target is synchronous, a generator, or a coroutine.
Decorator order is significant.

Descriptors define managed attribute access through `__get__`,
`__set__`, and `__delete__`. Data descriptors take precedence over
instance dictionary entries, while non-data descriptors can be shadowed
by instance attributes. Properties, bound methods, and slot attributes
use descriptor machinery.

Context managers provide deterministic setup and cleanup around a block.
The `with` protocol uses `__enter__` and `__exit__`;
`contextlib.contextmanager` offers a generator-based alternative.
Asynchronous context managers use `async with` and asynchronous entry
and exit methods. `ExitStack` manages dynamic resource sets, and
`ContextVar` supports context-local state in asynchronous applications.

Use these abstractions to make code safer and more reusable—not merely
more sophisticated. Good design makes lifecycle, state, and behavior
explicit.

------------------------------------------------------------------------

## 37. Further reading

Official Python documentation and relevant PEPs:

- Python Tutorial — Scopes and namespaces:
  https://docs.python.org/3/tutorial/classes.html#python-scopes-and-namespaces
- Python Programming FAQ — What are closures?:
  https://docs.python.org/3/faq/programming.html
- Python Glossary — Closure:
  https://docs.python.org/3/glossary.html#term-closure
- Python Standard Library — `functools`:
  https://docs.python.org/3/library/functools.html
- Python Standard Library — `inspect`:
  https://docs.python.org/3/library/inspect.html
- Python Descriptor Guide:
  https://docs.python.org/3/howto/descriptor.html
- Python Data Model — Implementing descriptors:
  https://docs.python.org/3/reference/datamodel.html#implementing-descriptors
- Python Data Model — Customizing attribute access:
  https://docs.python.org/3/reference/datamodel.html#customizing-attribute-access
- Python Standard Library — `contextlib`:
  https://docs.python.org/3/library/contextlib.html
- Python Language Reference — The `with` statement:
  https://docs.python.org/3/reference/compound_stmts.html#the-with-statement
- Python Standard Library — `contextvars`:
  https://docs.python.org/3/library/contextvars.html
- Python Standard Library — `asyncio`:
  https://docs.python.org/3/library/asyncio.html
- PEP 227 — Statically Nested Scopes: https://peps.python.org/pep-0227/
- PEP 3104 — Access to Names in Outer Scopes:
  https://peps.python.org/pep-3104/
- PEP 318 — Decorators for Functions and Methods:
  https://peps.python.org/pep-0318/
- PEP 343 — The `with` Statement: https://peps.python.org/pep-0343/
- PEP 487 — Simpler Customization of Class Creation:
  https://peps.python.org/pep-0487/
- PEP 567 — Context Variables: https://peps.python.org/pep-0567/

------------------------------------------------------------------------

**End of Chapter 15**
