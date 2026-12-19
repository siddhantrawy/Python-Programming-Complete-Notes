# Chapter 14 — Iterators, Generators, Coroutines and Lazy Evaluation

------------------------------------------------------------------------

## Chapter learning objectives

After completing this chapter, you will be able to:

1.  Distinguish an iterable, an iterator, and an iteration operation.
2.  Explain Python’s iterator protocol using `iter()` and `next()`.
3.  Build custom iterators with `__iter__()` and `__next__()`.
4.  Understand iterator exhaustion and `StopIteration`.
5.  Create generator functions with `yield`.
6.  Use generator expressions and lazy comprehensions appropriately.
7.  Delegate iteration with `yield from`.
8.  Understand generator state, suspension, resumption, and cleanup.
9.  Use generator methods such as `send()`, `throw()`, and `close()`.
10. Distinguish ordinary generators, native coroutines, and asynchronous
    generators.
11. Understand `async def`, `await`, `async for`, and `async with`.
12. Apply lazy evaluation to large files, data pipelines, and streaming
    workloads.
13. Understand iterator consumption, one-shot behavior, and common bugs.
14. Measure memory and runtime trade-offs between eager and lazy
    approaches.
15. Design composable, testable iteration pipelines.

------------------------------------------------------------------------

## 1. Why iteration matters

Iteration is the process of accessing items from a sequence or stream
one at a time.

Python uses iteration throughout the language:

``` python
for item in [10, 20, 30]:
    print(item)

for character in "Python":
    print(character)

for number in range(5):
    print(number)
```

The same `for` statement works with lists, strings, ranges, files,
dictionaries, generators, and many custom objects. This is possible
because Python defines a common iteration protocol.

Iteration provides a uniform way to consume data without requiring every
data source to expose the same internal representation.

### 1.1 Why not always use a list?

A list stores all its elements in memory:

``` python
numbers = [x * x for x in range(1_000_000)]
```

A lazy iterator can produce values as needed:

``` python
numbers = (x * x for x in range(1_000_000))
```

The first expression constructs a list containing one million results.
The second constructs a generator object that computes each result when
requested.

Lazy evaluation can reduce memory use and avoid unnecessary work,
especially when a consumer stops early.

------------------------------------------------------------------------

## 2. Iterable versus iterator

These terms are related but not interchangeable.

### 2.1 Iterable

An **iterable** is an object from which an iterator can be obtained.

Conceptually, an iterable supports:

``` python
iterator = iter(iterable)
```

Common iterables include:

- Lists
- Tuples
- Strings
- Dictionaries
- Sets
- Ranges
- Files
- Generator objects
- Many objects from the standard library

An iterable does not necessarily store all its values. A `range`
represents a range of integers compactly, and a file object reads data
as it is iterated.

### 2.2 Iterator

An **iterator** is an object that represents a stream of values and
remembers its current iteration state.

An iterator supports:

- `__iter__()` — returns the iterator itself.
- `__next__()` — returns the next value or signals exhaustion.

The built-in functions are:

``` python
iterator = iter([10, 20, 30])

print(next(iterator))  # 10
print(next(iterator))  # 20
print(next(iterator))  # 30
```

### 2.3 Core distinction

| Concept                   | Iterable                  | Iterator                     |
|---------------------------|---------------------------|------------------------------|
| Main purpose              | Provides an iterator      | Produces successive values   |
| `iter(obj)`               | Returns an iterator       | Usually returns itself       |
| `next(obj)`               | Not necessarily supported | Supported                    |
| Maintains iteration state | Not necessarily           | Yes                          |
| Typical example           | List                      | Iterator created from a list |
| Reusable                  | Often, but not always     | Usually one-shot             |

### 2.4 Inspect an object

``` python
values = [10, 20, 30]
iterator = iter(values)

print(iter(values) is values)       # False
print(iter(iterator) is iterator)  # True
print(next(iterator))              # 10
```

A list is iterable but is not itself an iterator. The iterator created
from it maintains the current position.

### 2.5 Iterable does not always mean repeatable

Many containers can create a fresh iterator each time:

``` python
values = [1, 2, 3]

print(list(values))
print(list(values))
```

But a generator object is a one-shot iterator:

``` python
values = (x for x in range(3))

print(list(values))  # [0, 1, 2]
print(list(values))  # []
```

The second conversion sees an exhausted generator.

------------------------------------------------------------------------

## 3. The iterator protocol

Python’s `for` loop uses the iterator protocol.

A simplified conceptual translation of:

``` python
for item in iterable:
    process(item)
```

is:

``` python
iterator = iter(iterable)

while True:
    try:
        item = next(iterator)
    except StopIteration:
        break
    process(item)
```

This is a conceptual model of the language behavior. The actual
interpreter may use optimized internal operations.

### 3.1 `iter()`

`iter(obj)` requests an iterator from an iterable.

``` python
numbers = [4, 5, 6]
iterator = iter(numbers)
```

For a normal iterable, repeated calls can create independent iterators:

``` python
first = iter(numbers)
second = iter(numbers)

print(next(first))   # 4
print(next(first))   # 5
print(next(second))  # 4
```

### 3.2 `next()`

`next(iterator)` requests the next item.

``` python
iterator = iter(["a", "b"])

print(next(iterator))
print(next(iterator))
```

When no values remain, `next()` raises `StopIteration`.

### 3.3 The default argument to `next()`

You can provide a default value:

``` python
iterator = iter([10])

print(next(iterator, "finished"))  # 10
print(next(iterator, "finished"))  # finished
```

When the iterator is exhausted, the default is returned instead of
raising `StopIteration`.

### 3.4 `StopIteration`

`StopIteration` is the normal signal that an iterator has no more
values.

``` python
iterator = iter([1])

print(next(iterator))

try:
    next(iterator)
except StopIteration:
    print("No more values")
```

Do not treat ordinary iterator exhaustion as an application failure.

------------------------------------------------------------------------

## 4. Building a custom iterator

A custom iterator is useful when an object needs to produce values
according to its own stateful rules.

### 4.1 Basic custom iterator

``` python
class CountUp:
    def __init__(self, start, stop):
        self.current = start
        self.stop = stop

    def __iter__(self):
        return self

    def __next__(self):
        if self.current >= self.stop:
            raise StopIteration

        value = self.current
        self.current += 1
        return value


counter = CountUp(1, 4)

for number in counter:
    print(number)
```

Output:

``` text
1
2
3
```

### 4.2 Why return `self` from `__iter__()`?

An iterator is itself iterable. Returning `self` ensures that:

``` python
iter(iterator) is iterator
```

This is a core part of the iterator protocol.

### 4.3 Iterator exhaustion is permanent

Once `CountUp` reaches its stopping condition, subsequent calls continue
raising `StopIteration`.

A normal iterator does not restart automatically. To start again, create
a new iterator object.

### 4.4 Iterable container plus separate iterator

Often, it is better to separate the reusable collection from the
iterator state.

``` python
class Countdown:
    def __init__(self, start):
        self.start = start

    def __iter__(self):
        return CountdownIterator(self.start)


class CountdownIterator:
    def __init__(self, current):
        self.current = current

    def __iter__(self):
        return self

    def __next__(self):
        if self.current <= 0:
            raise StopIteration

        value = self.current
        self.current -= 1
        return value


countdown = Countdown(3)

print(list(countdown))
print(list(countdown))
```

Each call to `iter(countdown)` creates a fresh iterator, so the iterable
can be traversed repeatedly.

### 4.5 When to build a custom iterator

Use a custom iterator when:

- Iteration needs a specialized state machine.
- You need explicit control over advancement.
- The iterator has meaningful reusable configuration.
- The iteration logic is complex enough to justify a class.

For simple sequential production, a generator is usually shorter and
easier to maintain.

------------------------------------------------------------------------

## 5. Generator functions

A generator function is a function that uses `yield`. Calling it returns
a generator object; its body does not run to completion immediately.

``` python
def count_up_to(limit):
    number = 1

    while number <= limit:
        yield number
        number += 1


generator = count_up_to(3)

print(type(generator))
print(next(generator))
print(next(generator))
print(next(generator))
```

The generator suspends at each `yield` and resumes when the next value
is requested.

### 5.1 `return` versus `yield`

- `return` exits a function and returns its final result.
- `yield` produces a value and suspends a generator, preserving its
  execution state.

A generator can use both:

``` python
def sample():
    yield "first"
    yield "second"
    return "finished"
```

The `return` value becomes the value carried by the `StopIteration`
exception that signals generator completion. A normal `for` loop
consumes the completion signal and does not expose that return value as
an ordinary item.

### 5.2 Generator state

When a generator suspends, Python preserves its local variables and
execution position.

``` python
def running_total():
    total = 0

    while True:
        total += 1
        yield total


counter = running_total()

print(next(counter))  # 1
print(next(counter))  # 2
print(next(counter))  # 3
```

The local variable `total` survives between calls to `next()`.

### 5.3 Generator lifecycle

A generator commonly moves through these states:

1.  Created — function called, body not yet executed.
2.  Running — generator body is executing.
3.  Suspended — execution paused at a `yield`.
4.  Closed — generator has completed or has been closed.

The `inspect` module can help inspect generator state:

``` python
import inspect


def values():
    yield 1


generator = values()

print(inspect.getgeneratorstate(generator))
next(generator)
print(inspect.getgeneratorstate(generator))
```

Possible state names include `GEN_CREATED`, `GEN_RUNNING`,
`GEN_SUSPENDED`, and `GEN_CLOSED`.

------------------------------------------------------------------------

## 6. Generator expressions

A generator expression is a compact way to create a generator.

``` python
squares = (number * number for number in range(10))
```

Compare it with a list comprehension:

``` python
squares_list = [number * number for number in range(10)]
squares_generator = (number * number for number in range(10))
```

| Expression                  | Result    | Evaluation                 |
|-----------------------------|-----------|----------------------------|
| `[x * x for x in data]`     | List      | Eager                      |
| `(x * x for x in data)`     | Generator | Lazy                       |
| `list(x * x for x in data)` | List      | Consumes generator eagerly |
| `sum(x * x for x in data)`  | Number    | Consumes values as needed  |

### 6.1 Generator expressions in function calls

Parentheses around a generator expression can often be omitted when it
is the only function argument:

``` python
total = sum(number * number for number in range(10))
```

### 6.2 Lazy does not mean free

A generator avoids storing all generated results at once, but it still
has:

- A generator object.
- Execution state.
- Per-item computation.
- References to objects needed by its suspended frame.

A generator can be slower than a list in workloads where all values are
consumed and memory is not a concern. Measure the actual workload.

### 6.3 Generator expressions are one-shot

``` python
squares = (x * x for x in range(4))

print(sum(squares))
print(sum(squares))  # 0: already exhausted
```

If repeated traversal is required, create a fresh generator each time or
use a reusable iterable.

------------------------------------------------------------------------

## 7. `yield from` and generator delegation

`yield from` delegates part or all of a generator’s iteration to another
iterable or iterator.

### 7.1 Basic delegation

``` python
def combined():
    yield from [1, 2, 3]
    yield from ("a", "b")


print(list(combined()))
```

This is equivalent in broad effect to yielding each value from the
supplied iterables, but `yield from` also supports delegation of
generator control operations and return values.

### 7.2 Composing generators

``` python
def numbers():
    yield from range(1, 4)


def letters():
    yield from "abc"


def combined():
    yield from numbers()
    yield from letters()
```

This makes generator pipelines easier to compose.

### 7.3 Capturing a delegated generator’s return value

``` python
def child():
    yield 10
    yield 20
    return "child complete"


def parent():
    result = yield from child()
    yield result


print(list(parent()))
```

The value returned by the delegated generator is assigned to `result`.
It is not emitted automatically as an item.

### 7.4 When to use `yield from`

Use it to:

- Delegate iteration to another iterable.
- Compose generator functions.
- Flatten nested iteration logic.
- Forward generator control operations when building generator-based
  abstractions.
- Retrieve a subgenerator’s return value.

------------------------------------------------------------------------

## 8. Generator methods: `send()`, `throw()` and `close()`

Generators are not limited to producing values. They can also receive
values and exceptions.

### 8.1 `send()`

`send(value)` resumes a suspended generator and makes `value` the result
of the suspended `yield` expression.

``` python
def receiver():
    received = yield "ready"
    yield f"received: {received}"


generator = receiver()

print(next(generator))          # ready
print(generator.send("hello"))  # received: hello
```

A non-`None` value cannot be sent to a generator that has not started.
Start it with `next(generator)` or `send(None)`.

### 8.2 A generator as a coroutine-like data receiver

``` python
def accumulator():
    total = 0

    while True:
        value = yield total
        if value is None:
            return total
        total += value


acc = accumulator()

print(next(acc))       # Start generator; yields 0
print(acc.send(10))    # 10
print(acc.send(5))     # 15

try:
    acc.send(None)
except StopIteration as exc:
    print("Final total:", exc.value)
```

This is a generator-based coroutine pattern. Modern asynchronous
programming generally uses native coroutines created with `async def`.

### 8.3 `throw()`

`throw()` injects an exception at the generator’s suspension point.

``` python
def worker():
    try:
        yield "working"
    except ValueError:
        yield "recovered"


generator = worker()

print(next(generator))
print(generator.throw(ValueError))
```

The generator can catch the injected exception and continue, or allow it
to propagate.

### 8.4 `close()`

`close()` requests generator termination. It injects `GeneratorExit` at
the suspension point.

``` python
def resource_generator():
    try:
        yield "resource in use"
        yield "still in use"
    finally:
        print("cleanup")


generator = resource_generator()

print(next(generator))
generator.close()
```

Use `try/finally` for cleanup that must run when a generator completes
or is closed.

A generator should not yield another value after receiving
`GeneratorExit`; doing so causes a `RuntimeError`.

### 8.5 Generator method summary

| Method            | Purpose                                            |
|-------------------|----------------------------------------------------|
| `next(generator)` | Resume and request the next yielded value          |
| `send(value)`     | Resume and send a value into the suspended `yield` |
| `throw(exc)`      | Inject an exception at the suspension point        |
| `close()`         | Request termination by injecting `GeneratorExit`   |

------------------------------------------------------------------------

## 9. `StopIteration` and generator correctness

A generator finishes when its function returns or reaches the end of its
body.

``` python
def values():
    yield 1
    yield 2


iterator = values()

print(next(iterator))
print(next(iterator))

try:
    next(iterator)
except StopIteration:
    print("Finished")
```

### 9.1 PEP 479: accidental `StopIteration` inside a generator

A `StopIteration` escaping from inside a generator body is transformed
into a `RuntimeError` in modern Python.

Problematic pattern:

``` python
def broken():
    value = next(iter([]))
    yield value
```

The inner `next()` raises `StopIteration`. If it escapes the generator
body, Python converts it to `RuntimeError`.

Handle exhaustion explicitly or use a normal `for` loop:

``` python
def safe():
    iterator = iter([])

    try:
        value = next(iterator)
    except StopIteration:
        return

    yield value
```

This rule helps distinguish normal generator completion from an
accidental internal exhaustion error.

------------------------------------------------------------------------

## 10. Lazy evaluation

Lazy evaluation delays computation until a result is needed.

Eager evaluation computes values immediately:

``` python
values = [x * x for x in range(1_000_000)]
```

Lazy evaluation creates a computation that produces values on demand:

``` python
values = (x * x for x in range(1_000_000))
```

### 10.1 Benefits

- Lower peak memory for many streaming workloads.
- Avoids computing values that are never requested.
- Supports infinite sequences.
- Enables pipeline composition.
- Can begin producing results before the entire source is processed.

### 10.2 Costs and trade-offs

- Values may be computed repeatedly if the pipeline is rebuilt.
- Debugging deferred execution can be less straightforward.
- Iterators are often one-shot.
- Per-item generator overhead can matter in tight loops.
- Errors may occur during consumption rather than pipeline construction.
- Some algorithms require all values and therefore cannot avoid storing
  state.

### 10.3 Infinite iterators

A lazy iterator can represent an unbounded stream:

``` python
def natural_numbers():
    number = 1

    while True:
        yield number
        number += 1
```

Never convert an infinite iterator directly to a list. Use a bounded
consumer:

``` python
from itertools import islice

first_ten = list(islice(natural_numbers(), 10))
```

### 10.4 Lazy pipeline

``` python
numbers = range(1, 1_000_001)

pipeline = (
    number * number
    for number in numbers
    if number % 2 == 0
)

first_five = list(islice(pipeline, 5))
```

Only enough source items are processed to produce the requested five
outputs.

------------------------------------------------------------------------

## 11. The `itertools` module

The `itertools` module provides efficient building blocks for iterator
pipelines.

Import commonly used tools:

``` python
from itertools import (
    chain,
    count,
    cycle,
    repeat,
    islice,
    takewhile,
    dropwhile,
    filterfalse,
    accumulate,
    product,
    permutations,
    combinations,
    groupby,
    zip_longest,
)
```

### 11.1 `count()`

Produces an arithmetic progression indefinitely:

``` python
from itertools import count

for number in count(10, 2):
    if number > 16:
        break
    print(number)
```

### 11.2 `cycle()`

Repeats an iterable indefinitely:

``` python
from itertools import cycle, islice

print(list(islice(cycle(["red", "green"]), 5)))
```

`cycle()` may save values from the input iterable so it can repeat them.
Do not assume every infinite iterator has constant memory use.

### 11.3 `repeat()`

Repeats a value indefinitely or a specified number of times:

``` python
from itertools import repeat

print(list(repeat("Python", 3)))
```

### 11.4 `chain()`

Combines iterables sequentially without first creating a combined list:

``` python
from itertools import chain

combined = chain([1, 2], (3, 4), "56")
print(list(combined))
```

### 11.5 `islice()`

Takes a bounded slice from an iterator:

``` python
from itertools import count, islice

print(list(islice(count(), 5, 10)))
```

It is useful for sampling a finite portion of an infinite or very large
iterator.

### 11.6 `takewhile()` and `dropwhile()`

``` python
from itertools import takewhile, dropwhile

values = [1, 2, 3, 0, 4, 5]

print(list(takewhile(lambda x: x > 0, values)))
print(list(dropwhile(lambda x: x < 3, values)))
```

`takewhile()` stops at the first item that fails the predicate. It does
not resume if a later item would pass.

### 11.7 `accumulate()`

Produces running accumulated results:

``` python
from itertools import accumulate

print(list(accumulate([1, 2, 3, 4])))
```

An optional function can define a different accumulation operation.

### 11.8 `groupby()`

Groups consecutive items with the same key. It does not automatically
group all equal keys across an unsorted input.

``` python
from itertools import groupby

records = [
    ("A", 10),
    ("A", 20),
    ("B", 30),
    ("A", 40),
]

for key, group in groupby(records, key=lambda row: row[0]):
    print(key, list(group))
```

If all equal keys must be grouped together, sort by the grouping key
first or use a different data structure.

### 11.9 `zip_longest()`

Continues until the longest input is exhausted, filling missing
positions:

``` python
from itertools import zip_longest

print(list(zip_longest([1, 2, 3], ["a"], fillvalue=None)))
```

### 11.10 `product()`, `permutations()` and `combinations()`

These generate combinatorial iterators:

``` python
from itertools import product, permutations, combinations

print(list(product("AB", repeat=2)))
print(list(permutations("ABC", 2)))
print(list(combinations("ABC", 2)))
```

Be cautious: the number of results can grow extremely quickly.

### 11.11 Iterator tools summary

| Tool            | Behavior                        | Typical use                      |
|-----------------|---------------------------------|----------------------------------|
| `count()`       | Infinite arithmetic progression | Sequence IDs                     |
| `cycle()`       | Repeats input                   | Rotating schedules               |
| `repeat()`      | Repeats one value               | Constant arguments               |
| `chain()`       | Sequentially combines iterables | Flattening known iterable groups |
| `islice()`      | Takes a bounded portion         | Sampling streams                 |
| `takewhile()`   | Takes while predicate is true   | Prefix filtering                 |
| `dropwhile()`   | Skips while predicate is true   | Discarding an initial prefix     |
| `accumulate()`  | Running accumulation            | Running totals                   |
| `groupby()`     | Groups consecutive equal keys   | Ordered event grouping           |
| `zip_longest()` | Zips to the longest input       | Unequal-length records           |

------------------------------------------------------------------------

## 12. Asynchronous programming: the motivation

Ordinary generators and iterators are synchronous. A call to `next()`
runs synchronously until it produces a value or finishes.

Asynchronous programming is useful when tasks spend time waiting for
external operations such as:

- Network responses.
- Database queries.
- Socket reads.
- Timers.
- Asynchronous file or stream operations.

An asynchronous program can suspend one task while another task makes
progress.

`asyncio` is Python’s standard-library framework for asynchronous I/O.

### 12.1 Concurrency versus parallelism

- **Concurrency** means multiple tasks can make progress during
  overlapping periods.
- **Parallelism** means multiple computations execute at the same
  instant, typically on multiple CPU cores.

Async I/O primarily provides concurrency. It does not automatically make
CPU-bound Python code run in parallel.

### 12.2 Blocking calls inside async functions

A blocking call can stall the event loop:

``` python
import time


async def bad_task():
    time.sleep(2)  # Blocks the event loop
```

Use an asynchronous wait when appropriate:

``` python
import asyncio


async def good_task():
    await asyncio.sleep(2)
```

`await` suspends the current coroutine while the awaited operation is
pending, allowing the event loop to run other ready tasks.

------------------------------------------------------------------------

## 13. Native coroutines: `async def` and `await`

A native coroutine function is defined with `async def`.

``` python
async def fetch_data():
    return {"status": "ok"}
```

Calling it creates a coroutine object; it does not execute the coroutine
to completion immediately.

``` python
coroutine = fetch_data()
print(type(coroutine))
```

A coroutine must be awaited or scheduled to run.

### 13.1 Awaiting a coroutine

``` python
import asyncio


async def fetch_data():
    await asyncio.sleep(1)
    return {"status": "ok"}


async def main():
    result = await fetch_data()
    print(result)


asyncio.run(main())
```

`asyncio.run()` creates and manages an event loop for the top-level
coroutine in a normal standalone program. It should not be called from a
thread that is already running an event loop.

### 13.2 What can be awaited?

An `await` expression requires an awaitable object. Common awaitables
include:

- Native coroutine objects.
- `asyncio.Task` objects.
- `asyncio.Future` objects.
- Objects implementing the await protocol.

A normal list or ordinary generator is not directly awaitable.

### 13.3 Sequential awaits

``` python
async def main():
    first = await operation_a()
    second = await operation_b()
    return first, second
```

The second operation begins only after the first has completed in this
structure.

### 13.4 Concurrent task execution

``` python
import asyncio


async def operation(name, delay):
    await asyncio.sleep(delay)
    return f"{name} completed"


async def main():
    results = await asyncio.gather(
        operation("A", 2),
        operation("B", 1),
    )
    print(results)


asyncio.run(main())
```

The operations can overlap while waiting. `asyncio.gather()` returns
results in the order of the awaitables supplied, not necessarily
completion order.

------------------------------------------------------------------------

## 14. Tasks, cancellation and structured concurrency

### 14.1 Creating a task

``` python
task = asyncio.create_task(operation("background", 2))
```

A task schedules a coroutine to run on the event loop.

### 14.2 Waiting for a task

``` python
result = await task
```

### 14.3 Cancellation

A task can be cancelled:

``` python
task.cancel()
```

Cancellation is delivered to the coroutine as `asyncio.CancelledError`
at an appropriate suspension point. Coroutines should generally perform
cleanup in `finally` and should not swallow cancellation accidentally.

``` python
async def worker():
    try:
        await asyncio.sleep(10)
    finally:
        print("cleanup")
```

### 14.4 Task groups

On supported Python versions, `asyncio.TaskGroup` provides structured
management of related tasks:

``` python
import asyncio


async def work(number):
    await asyncio.sleep(0.1)
    return number * 2


async def main():
    async with asyncio.TaskGroup() as group:
        tasks = [group.create_task(work(i)) for i in range(3)]

    print([task.result() for task in tasks])


asyncio.run(main())
```

A task group waits for its child tasks when the context exits and
provides structured failure handling. Task groups were added in Python
3.11.

------------------------------------------------------------------------

## 15. Asynchronous iterators

An asynchronous iterator produces values through asynchronous
advancement.

The asynchronous iteration protocol uses:

- `__aiter__()` — returns an asynchronous iterator.
- `__anext__()` — returns an awaitable that resolves to the next item.
- `StopAsyncIteration` — signals exhaustion.

### 15.1 Custom asynchronous iterator

``` python
import asyncio


class AsyncCounter:
    def __init__(self, limit):
        self.current = 0
        self.limit = limit

    def __aiter__(self):
        return self

    async def __anext__(self):
        if self.current >= self.limit:
            raise StopAsyncIteration

        await asyncio.sleep(0.1)
        self.current += 1
        return self.current


async def main():
    async for value in AsyncCounter(3):
        print(value)


asyncio.run(main())
```

### 15.2 `async for`

An `async for` loop repeatedly awaits asynchronous advancement until
`StopAsyncIteration` is raised.

Use it when each next item may require asynchronous work.

### 15.3 Synchronous versus asynchronous iteration

| Feature        | Synchronous iteration  | Asynchronous iteration   |
|----------------|------------------------|--------------------------|
| Protocol       | `__iter__`, `__next__` | `__aiter__`, `__anext__` |
| Loop syntax    | `for`                  | `async for`              |
| Exhaustion     | `StopIteration`        | `StopAsyncIteration`     |
| Advancement    | Synchronous            | Awaitable                |
| Typical source | List, file, generator  | Network or async stream  |

------------------------------------------------------------------------

## 16. Asynchronous generators

An asynchronous generator is defined using `async def` with `yield`.

``` python
import asyncio


async def async_numbers(limit):
    for number in range(limit):
        await asyncio.sleep(0.1)
        yield number


async def main():
    async for number in async_numbers(3):
        print(number)


asyncio.run(main())
```

An asynchronous generator combines asynchronous suspension with value
production.

### 16.1 Asynchronous generator methods

Asynchronous generators provide methods including:

- `__anext__()` — obtain an awaitable for the next value.
- `asend(value)` — send a value to the suspended asynchronous generator.
- `athrow(exc)` — inject an exception.
- `aclose()` — request asynchronous closure.

These operations are asynchronous and normally used with `await`.

### 16.2 Asynchronous generator cleanup

``` python
import asyncio


async def stream():
    try:
        yield "first"
        yield "second"
    finally:
        print("async cleanup")


async def main():
    generator = stream()
    print(await generator.__anext__())
    await generator.aclose()


asyncio.run(main())
```

When an asynchronous generator may be abandoned early, close it
appropriately so that asynchronous cleanup can run.

------------------------------------------------------------------------

## 17. Asynchronous context managers

An asynchronous context manager supports `async with`.

Its protocol uses:

- `__aenter__()`
- `__aexit__()`

Both return awaitables.

``` python
class AsyncResource:
    async def __aenter__(self):
        print("Opening resource")
        return self

    async def __aexit__(self, exc_type, exc_value, traceback):
        print("Closing resource")
        return False


async def main():
    async with AsyncResource():
        print("Using resource")
```

Asynchronous context managers are useful when resource acquisition or
release itself requires awaiting.

------------------------------------------------------------------------

## 18. Generator-based coroutines versus native coroutines

Historically, generator-based coroutines used `yield` and `yield from`
for cooperative scheduling. Modern Python uses native coroutines defined
with `async def`.

| Feature           | Generator                   | Native coroutine            | Asynchronous generator                      |
|-------------------|-----------------------------|-----------------------------|---------------------------------------------|
| Definition        | `def` with `yield`          | `async def` without `yield` | `async def` with `yield`                    |
| Call returns      | Generator object            | Coroutine object            | Async-generator object                      |
| Consumption       | `for`, `next()`             | `await` or task scheduling  | `async for`                                 |
| Main role         | Lazy synchronous production | Asynchronous computation    | Lazy asynchronous production                |
| Completion signal | `StopIteration`             | Coroutine completion        | `StopAsyncIteration` during async iteration |

A native coroutine is not an ordinary generator, even though both have
suspension and resumption behavior.

------------------------------------------------------------------------

## 19. Streaming files with iterators and generators

Large files should often be processed incrementally rather than loaded
entirely into memory.

### 19.1 File iteration

``` python
with open("large.log", encoding="utf-8") as file:
    for line in file:
        process(line)
```

A file object is iterable. Iterating it reads lines incrementally.

### 19.2 Generator-based filtering

``` python
def error_lines(path):
    with open(path, encoding="utf-8") as file:
        for line in file:
            if "ERROR" in line:
                yield line.rstrip("\n")
```

The file is opened when the generator starts executing and remains open
while the generator is suspended. The `with` block closes the file when
iteration completes or the generator is closed.

If a consumer may stop early, close the generator deterministically:

``` python
from contextlib import closing

with closing(error_lines("large.log")) as lines:
    for line in lines:
        print(line)
        if "FATAL" in line:
            break
```

`contextlib.closing()` calls the object’s `close()` method when leaving
the context.

### 19.3 Streaming pipeline

``` python
def read_lines(path):
    with open(path, encoding="utf-8") as file:
        yield from file


def parse_records(lines):
    for line in lines:
        fields = line.rstrip("\n").split(",")
        yield fields


def valid_records(records):
    for record in records:
        if record and record[0]:
            yield record


pipeline = valid_records(parse_records(read_lines("records.csv")))

for record in pipeline:
    process(record)
```

This example illustrates generator composition. For real CSV files, use
the `csv` module rather than splitting on commas, because quoted fields
can contain commas and newlines.

------------------------------------------------------------------------

## 20. Backpressure and bounded processing

In streaming systems, a producer may generate data faster than a
consumer can process it. If the system buffers without limits, memory
usage can grow.

**Backpressure** is a way for downstream demand or capacity to influence
upstream production.

A simple synchronous iterator naturally advances when the consumer
requests the next item:

``` python
for item in source:
    process(item)
```

The producer is not asked for the next item until the consumer advances
the loop.

In asynchronous systems, queues can be bounded:

``` python
import asyncio


async def producer(queue):
    for item in range(10):
        await queue.put(item)
    await queue.put(None)


async def consumer(queue):
    while True:
        item = await queue.get()
        try:
            if item is None:
                return
            await process_async(item)
        finally:
            queue.task_done()


async def process_async(item):
    await asyncio.sleep(0.01)


async def main():
    queue = asyncio.Queue(maxsize=3)
    async with asyncio.TaskGroup() as group:
        group.create_task(producer(queue))
        group.create_task(consumer(queue))


asyncio.run(main())
```

When the bounded queue is full, `queue.put()` waits until space becomes
available. This limits buffered work.

For production systems, define shutdown signaling, error propagation,
cancellation, and queue task accounting carefully.

------------------------------------------------------------------------

## 21. Performance and memory considerations

Lazy evaluation can reduce memory, but performance depends on the
workload.

### 21.1 Measuring elapsed time

``` python
from time import perf_counter


start = perf_counter()
result = sum(x * x for x in range(1_000_000))
elapsed = perf_counter() - start

print(result, elapsed)
```

`perf_counter()` is suitable for measuring short-duration elapsed time.

### 21.2 Measuring memory

``` python
import tracemalloc


tracemalloc.start()

values = (x * x for x in range(1_000_000))
first = next(values)

current, peak = tracemalloc.get_traced_memory()
print("Current:", current)
print("Peak:", peak)

tracemalloc.stop()
```

This measures Python memory allocations tracked by `tracemalloc`; it is
not a complete measure of process resident memory or every native
allocation.

### 21.3 Eager versus lazy comparison

| Concern             | Eager list                                | Lazy generator                    |
|---------------------|-------------------------------------------|-----------------------------------|
| Initial computation | Usually immediate                         | Deferred                          |
| Retains all results | Yes                                       | Usually no                        |
| Repeated traversal  | Yes                                       | Usually requires a new generator  |
| Early termination   | All list elements may already be computed | Can avoid generating later values |
| Random access       | Efficient by index                        | Not generally supported           |
| Memory              | Proportional to stored results            | Often bounded by pipeline state   |
| Debugging           | Values are readily inspectable            | Values appear during consumption  |

### 21.4 Avoid unsupported performance assumptions

Do not assume a generator is always faster or that its memory usage is
always constant. A generator may retain large referenced objects, and
tools such as `cycle()` may cache input values. Benchmark representative
inputs.

------------------------------------------------------------------------

## 22. Common iterator and generator pitfalls

| Pitfall                                          | Why it happens                                   | Better approach                                                 |
|--------------------------------------------------|--------------------------------------------------|-----------------------------------------------------------------|
| Consuming an iterator twice                      | Iterators are usually one-shot                   | Create a fresh iterator or materialize intentionally            |
| Calling `list()` on an infinite iterator         | It never finishes                                | Use `islice()` or a bounded loop                                |
| Returning a list from a supposedly lazy function | All values are materialized                      | Use `yield` or a generator expression                           |
| Assuming generator body runs at call time        | Generator execution is deferred                  | Remember execution begins on advancement                        |
| Losing a generator’s return value                | `for` hides completion `StopIteration`           | Capture it through `yield from` when needed                     |
| Letting `StopIteration` escape generator code    | PEP 479 transforms it                            | Handle exhaustion explicitly                                    |
| Mutating a source while iterating                | Iterator semantics may be surprising             | Avoid mutation or iterate over a stable snapshot                |
| Keeping a file open after early exit             | Generator is suspended inside a resource context | Close it deterministically                                      |
| Blocking inside an async function                | Event loop cannot run other tasks                | Use non-blocking async APIs or offload blocking work            |
| Treating async as parallel CPU execution         | Async primarily coordinates waiting              | Use multiprocessing or suitable native code for CPU parallelism |
| Unbounded async queue                            | Producer can outpace consumer                    | Use bounded queues and backpressure                             |
| Assuming `groupby()` groups globally             | It groups consecutive runs                       | Sort by key or use another grouping strategy                    |

------------------------------------------------------------------------

## 23. Testing iterators and generators

Test both yielded values and lifecycle behavior.

### 23.1 Test generated values

``` python
def squares(limit):
    for number in range(limit):
        yield number * number


def test_squares():
    assert list(squares(4)) == [0, 1, 4, 9]
```

### 23.2 Test laziness

``` python
def tracked():
    print("started")
    yield 1


generator = tracked()
# No output yet.
first = next(generator)
# "started" is printed now.
```

A test can verify that expensive work is not performed until consumption
begins.

### 23.3 Test exhaustion

``` python
import pytest


def test_iterator_exhaustion():
    iterator = iter([1])

    assert next(iterator) == 1

    with pytest.raises(StopIteration):
        next(iterator)
```

### 23.4 Test cleanup

``` python
def resource():
    try:
        yield "open"
    finally:
        cleanup_resource()
```

Use a fake resource or spy to verify cleanup after normal completion,
exceptions, and explicit closure.

### 23.5 Test asynchronous generators

Use an asynchronous test framework or `asyncio.run()` in a standalone
test to consume the asynchronous iterator and verify both output and
cleanup.

------------------------------------------------------------------------

## 24. Practical labs

Complete each lab with tests and a short explanation of the iteration
model used.

### Lab 1 — Manual iterator

Implement a `RangeIterator` class that accepts `start`, `stop`, and
`step`.

Requirements:

- Validate that `step` is not zero.
- Support positive and negative steps.
- Implement `__iter__()` and `__next__()`.
- Raise `StopIteration` correctly.
- Test empty and non-empty ranges.

### Lab 2 — Reusable iterable

Create a `Dataset` class that stores records and returns a fresh
iterator on each traversal.

Requirements:

- Keep iterator state separate from the dataset.
- Support repeated traversal.
- Demonstrate that two iterators advance independently.

### Lab 3 — Generator-based Fibonacci sequence

Implement a Fibonacci generator.

Requirements:

- Produce an unbounded sequence.
- Use `islice()` to retrieve a finite prefix.
- Explain why converting the full generator to a list is unsafe.

### Lab 4 — Generator expression pipeline

Given a large range of integers:

- Filter even values.
- Square them.
- Keep values above a threshold.
- Retrieve only the first 20 results.
- Avoid intermediate lists.

### Lab 5 — File log streaming

Create a log-processing generator.

Requirements:

- Read a file line by line.
- Yield only selected severity levels.
- Include line numbers.
- Handle encoding errors deliberately.
- Close the file correctly when iteration stops early.

### Lab 6 — `yield from` composition

Create separate generators for:

- Header records.
- Data records.
- Footer records.

Combine them with `yield from` and test the output order.

### Lab 7 — Generator communication

Build a running-average generator that receives observations through
`send()`.

Requirements:

- Prime the generator.
- Send multiple numeric values.
- Yield the updated average.
- Define a clear termination protocol.

### Lab 8 — Generator cleanup

Create a generator that manages a resource.

Requirements:

- Use `try/finally`.
- Test normal completion.
- Test early closure.
- Test exception propagation.
- Verify cleanup occurs exactly once.

### Lab 9 — `itertools` exercises

Use `chain`, `islice`, `accumulate`, `groupby`, and `zip_longest` to
solve practical data-processing problems.

Explain the consumption behavior of each tool.

### Lab 10 — Async counter

Implement an asynchronous iterator.

Requirements:

- Use `__aiter__()` and `__anext__()`.
- Await a simulated delay.
- Raise `StopAsyncIteration`.
- Consume it using `async for`.

### Lab 11 — Async data stream

Create an asynchronous generator that simulates paginated API responses.

Requirements:

- Yield one page at a time.
- Include an asynchronous delay.
- Stop when no more pages remain.
- Handle cancellation and cleanup.

### Lab 12 — Bounded producer-consumer pipeline

Build a producer-consumer application with `asyncio.Queue(maxsize=...)`.

Requirements:

- One producer and multiple consumers.
- Bounded buffering.
- Correct task completion accounting.
- A shutdown protocol.
- Cancellation and exception handling.

------------------------------------------------------------------------

## 25. Conceptual review questions

1.  What is iteration?
2.  What is an iterable?
3.  What is an iterator?
4.  Can an object be iterable without being an iterator?
5.  What does `iter()` do?
6.  What does `next()` do?
7.  What is the iterator protocol?
8.  Why does an iterator return itself from `__iter__()`?
9.  What does `StopIteration` represent?
10. What is the difference between a reusable iterable and a one-shot
    iterator?
11. What is a generator function?
12. What does calling a generator function return?
13. When does a generator function begin executing?
14. What is the difference between `return` and `yield`?
15. How does a generator preserve local state?
16. What is a generator expression?
17. How does a generator expression differ from a list comprehension?
18. What does `yield from` do?
19. How can `yield from` retrieve a subgenerator’s return value?
20. What does `send()` do?
21. Why must a generator be started before a non-`None` value is sent?
22. What does `throw()` do?
23. What does `close()` do?
24. Why is `try/finally` important in resource-managing generators?
25. What is PEP 479?
26. What is lazy evaluation?
27. Why can lazy evaluation reduce peak memory?
28. Can a generator have unbounded memory use?
29. Why is `cycle()` not necessarily constant-memory?
30. What does `itertools.islice()` do?
31. How does `groupby()` behave?
32. What is the difference between concurrency and parallelism?
33. What is a native coroutine?
34. What does `await` do?
35. Why is `time.sleep()` problematic inside an async function?
36. What is an event loop?
37. What is an `asyncio.Task`?
38. What does `asyncio.gather()` do?
39. What is asynchronous iteration?
40. What are `__aiter__()` and `__anext__()`?
41. What is an asynchronous generator?
42. What is the difference between `StopIteration` and
    `StopAsyncIteration`?
43. What is backpressure?
44. Why are bounded queues useful?
45. When should a generator be closed explicitly?
46. When is an eager list preferable to a lazy generator?

------------------------------------------------------------------------

## 26. Predict the output

Predict each result before running the code.

### Question 1 — Iterator consumption

``` python
values = [1, 2, 3]
iterator = iter(values)

print(next(iterator))
print(list(iterator))
print(list(iterator))
```

### Question 2 — Generator execution timing

``` python
def sample():
    print("start")
    yield 10
    print("resume")
    yield 20


generator = sample()
print("created")
print(next(generator))
print("between")
print(next(generator))
```

### Question 3 — Generator exhaustion

``` python
generator = (x for x in range(2))

print(list(generator))
print(list(generator))
```

### Question 4 — `yield from`

``` python
def child():
    yield 1
    yield 2
    return 99


def parent():
    result = yield from child()
    yield result


print(list(parent()))
```

### Question 5 — `send()`

``` python
def receiver():
    value = yield "ready"
    yield value * 2


generator = receiver()

print(next(generator))
print(generator.send(5))
```

### Question 6 — `islice()`

``` python
from itertools import count, islice

print(list(islice(count(10, 3), 4)))
```

### Question 7 — `groupby()`

``` python
from itertools import groupby

values = [1, 1, 2, 1]

print([(key, list(group)) for key, group in groupby(values)])
```

### Question 8 — Async execution order

``` python
import asyncio


async def task(name):
    print("start", name)
    await asyncio.sleep(0)
    print("end", name)


async def main():
    await asyncio.gather(task("A"), task("B"))


asyncio.run(main())
```

Explain why both start messages can appear before the end messages.

------------------------------------------------------------------------

## 27. Debugging exercises

Identify the defect and correct the code.

### Exercise 1 — Iterator missing `__iter__()`

``` python
class Counter:
    def __init__(self):
        self.value = 0

    def __next__(self):
        self.value += 1
        return self.value
```

Make this a valid iterator and decide whether it should be bounded.

### Exercise 2 — Incorrect exhaustion

``` python
class Limited:
    def __init__(self):
        self.values = [1, 2]
        self.index = 0

    def __iter__(self):
        return self

    def __next__(self):
        value = self.values[self.index]
        self.index += 1
        return value
```

Correct it so iteration terminates with `StopIteration`.

### Exercise 3 — Eager result in a generator pipeline

``` python
def squares(values):
    return [value * value for value in values]
```

Change it to a lazy generator and explain when the list-returning
version might still be preferable.

### Exercise 4 — Reusing an exhausted generator

``` python
numbers = (x for x in range(5))

first = sum(numbers)
second = sum(numbers)
```

Correct the design if two independent traversals are required.

### Exercise 5 — Infinite materialization

``` python
def natural_numbers():
    number = 1
    while True:
        yield number
        number += 1


values = list(natural_numbers())
```

Make the consumer bounded.

### Exercise 6 — Incorrect generator communication

``` python
def receiver():
    value = yield
    print(value)


generator = receiver()
generator.send("hello")
```

Explain the startup error and correct the sequence.

### Exercise 7 — Resource cleanup on early exit

A generator opens a file and yields matching records, but callers may
stop after the first match.

Design a deterministic cleanup strategy and test it.

### Exercise 8 — `StopIteration` escaping a generator

``` python
def broken():
    item = next(iter([]))
    yield item
```

Correct the exhaustion handling and explain PEP 479.

### Exercise 9 — Blocking async code

``` python
import asyncio
import time


async def worker():
    time.sleep(2)
    return "done"
```

Replace the blocking wait and explain its effect on the event loop.

### Exercise 10 — Unbounded queue

An asynchronous producer puts millions of records into a queue while a
slow consumer processes them.

Add a queue capacity and explain how backpressure changes producer
behavior.

------------------------------------------------------------------------

## 28. Programming challenges

1.  Implement a reusable iterable that creates independent iterators.
2.  Implement a custom iterator for a two-dimensional matrix in
    row-major order.
3.  Write an infinite prime-number generator and consume a bounded
    prefix.
4.  Create a generator that reads JSON Lines records from a large file.
5.  Build a composable pipeline for filtering, mapping, and batching
    records.
6.  Implement a generator-based running average using `send()`.
7.  Use `yield from` to compose a nested report-generation pipeline.
8.  Build a resource-safe generator that can be stopped early.
9.  Implement a paginated asynchronous data source.
10. Build an asynchronous generator that polls a simulated event source.
11. Implement a bounded producer-consumer system with graceful shutdown.
12. Compare eager and lazy processing using runtime and memory
    measurements.
13. Write a custom iterator that supports reverse traversal.
14. Implement a batching generator that emits fixed-size batches and a
    final partial batch.
15. Build a streaming log analyzer that reports counts without loading
    the entire file.
16. Design an async pipeline with cancellation-safe cleanup.
17. Create a test suite for iterator exhaustion, generator closure, and
    asynchronous iteration.

------------------------------------------------------------------------

## 29. Chapter checkpoint

- [ ] Explain iterable versus iterator.
- [ ] Use `iter()` and `next()`.
- [ ] Explain `StopIteration`.
- [ ] Implement a custom iterator.
- [ ] Separate reusable iterable state from iterator state.
- [ ] Write generator functions using `yield`.
- [ ] Explain generator suspension and resumption.
- [ ] Create generator expressions.
- [ ] Explain one-shot consumption.
- [ ] Compose generators with `yield from`.
- [ ] Use `send()`, `throw()`, and `close()`.
- [ ] Handle generator cleanup and PEP 479 correctly.
- [ ] Explain lazy evaluation and its trade-offs.
- [ ] Use important `itertools` functions.
- [ ] Distinguish generators from native coroutines.
- [ ] Use `async def`, `await`, and `asyncio.run()`.
- [ ] Understand tasks, concurrency, cancellation, and task groups.
- [ ] Implement asynchronous iterators and generators.
- [ ] Use `async for` and `async with`.
- [ ] Apply streaming and bounded producer-consumer patterns.
- [ ] Measure performance rather than assuming lazy is always faster.
- [ ] Test iterator behavior and resource cleanup.

------------------------------------------------------------------------

## 30. Summary

An iterable is an object from which Python can obtain an iterator. An
iterator produces values one at a time through `__next__()` and signals
completion with `StopIteration`. The `for` loop is built around this
protocol.

Generators provide a concise way to implement iterators. A generator
function uses `yield` to produce a value and suspend execution while
preserving local state. Generator expressions create lazy pipelines,
while `yield from` delegates iteration and generator control to another
iterable or generator. Generator methods such as `send()`, `throw()`,
and `close()` support two-way communication, exception injection, and
cleanup.

Lazy evaluation delays work until values are requested. It can reduce
peak memory, support infinite streams, and avoid unnecessary
computation, but it also introduces one-shot consumption and deferred
errors. The `itertools` module provides composable tools for efficient
iterator processing.

Native coroutines use `async def` and `await` to coordinate asynchronous
work. Asynchronous iterators and generators extend the same
value-at-a-time model to sources whose advancement may require waiting.
Async programming is especially useful for I/O-bound concurrency; it
does not automatically provide CPU parallelism. Bounded queues and
backpressure help prevent producers from overwhelming consumers.

The professional goal is to select the right abstraction: a collection
for reusable stored data, an iterator for stateful traversal, a
generator for concise lazy production, and a coroutine or asynchronous
generator when operations must suspend around asynchronous work.

------------------------------------------------------------------------

## 31. Further reading

Official documentation and language references:

- Python Tutorial — Iterators:
  https://docs.python.org/3/tutorial/classes.html#iterators
- Python Glossary — Iterable:
  https://docs.python.org/3/glossary.html#term-iterable
- Python Glossary — Iterator:
  https://docs.python.org/3/glossary.html#term-iterator
- Python Glossary — Generator:
  https://docs.python.org/3/glossary.html#term-generator
- Python Language Reference — Yield expressions:
  https://docs.python.org/3/reference/expressions.html#yield-expressions
- Python Language Reference — Generator expressions:
  https://docs.python.org/3/reference/expressions.html#generator-expressions
- Python Standard Library — `itertools`:
  https://docs.python.org/3/library/itertools.html
- Python Standard Library — `inspect`:
  https://docs.python.org/3/library/inspect.html
- Python Standard Library — `contextlib`:
  https://docs.python.org/3/library/contextlib.html
- Python Standard Library — `asyncio`:
  https://docs.python.org/3/library/asyncio.html
- Python Language Reference — Coroutines:
  https://docs.python.org/3/reference/datamodel.html#coroutines
- Python Language Reference — Asynchronous iterator methods:
  https://docs.python.org/3/reference/datamodel.html#asynchronous-iterators
- PEP 255 — Simple Generators: https://peps.python.org/pep-0255/
- PEP 342 — Coroutines via Enhanced Generators:
  https://peps.python.org/pep-0342/
- PEP 380 — Syntax for Delegating to a Subgenerator:
  https://peps.python.org/pep-0380/
- PEP 479 — Change StopIteration handling inside generators:
  https://peps.python.org/pep-0479/
- PEP 492 — Coroutines with async and await syntax:
  https://peps.python.org/pep-0492/
- PEP 525 — Asynchronous Generators: https://peps.python.org/pep-0525/
- PEP 530 — Asynchronous Comprehensions:
  https://peps.python.org/pep-0530/
- PEP 654 — Exception Groups and except\*:
  https://peps.python.org/pep-0654/

------------------------------------------------------------------------

**End of Chapter 14**
