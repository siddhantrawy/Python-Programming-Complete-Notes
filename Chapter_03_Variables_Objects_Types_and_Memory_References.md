# Chapter 03 — Variables, Objects, Types and Memory References

------------------------------------------------------------------------

## Chapter learning objectives

By the end of this chapter, you will be able to:

1.  Explain why Python variables are names bound to objects rather than
    fixed typed storage boxes.
2.  Distinguish an object’s identity, type, and value.
3.  Explain object references and how multiple names can refer to one
    object.
4.  Understand assignment, rebinding, aliasing, and object mutation.
5.  Distinguish mutable and immutable objects and recognize nested
    mutability.
6.  Predict the effect of mutations through shared references.
7.  Use `id()`, `type()`, `isinstance()`, `is`, and `==` correctly.
8.  Understand the difference between equality and identity.
9.  Explain how Python arguments pass object references into function
    calls.
10. Understand local, global, and nonlocal name bindings at a conceptual
    level.
11. Explain object lifetime and the role of reference counting in
    CPython.
12. Understand cyclic garbage collection and its limitations.
13. Use `del` correctly and distinguish deleting a name from destroying
    an object.
14. Explain shallow copies and deep copies.
15. Recognize common aliasing, mutable-default, and shared-state bugs.
16. Understand hashing requirements and why mutable objects are
    generally unsuitable as dictionary keys.
17. Explain interning and why identity must not be inferred from it.
18. Inspect memory behavior using `sys.getsizeof()`, `gc`,
    `tracemalloc`, and other diagnostic tools.
19. Write code that manages references and mutable state deliberately.
20. Apply memory-aware practices without depending on CPython
    implementation details unnecessarily.

------------------------------------------------------------------------

# Part I — The Python Object Model

## 1. The central mental model: names refer to objects

In many introductory explanations, a variable is described as a box that
stores a value. This model is convenient for simple arithmetic, but it
becomes misleading when working with lists, dictionaries, functions,
classes, and shared state.

A more accurate Python model is:

- An object exists at runtime.
- A name can be bound to that object.
- Multiple names can refer to the same object.
- A name can later be rebound to a different object.
- A mutable object can change while its identity remains the same.

Consider:

``` python
number = 100
```

Conceptually, Python creates or obtains an integer object and binds the
name `number` to it.

Now:

``` python
first = [10, 20, 30]
second = first
```

`first` and `second` refer to the same list object. The assignment does
not create a second list.

### 1.1 A reference diagram

The diagram below shows the correct reference relationship after these
two statements execute:

```python
first = [10, 20, 30]
second = first
```

```mermaid
flowchart LR
    A["Name: first"] --> L["One list object<br/>[10, 20, 30]"]
    B["Name: second"] --> L
```

**How to read the diagram:**

- `first` is a name bound to the list object.
- `second = first` binds `second` to that same object.
- There is only **one list object**, not two separate lists.
- Both arrows point directly to the same object. `second` does not point
  to the name `first`; names are bindings, not containers that point to
  one another.
- Because lists are mutable, changing the list through either name is
  visible when the object is accessed through the other name.


Verify it:

``` python
first = [10, 20, 30]
second = first

print(first is second)  # True
```

Mutation through either reference is visible through the other:

``` python
second.append(40)

print(first)   # [10, 20, 30, 40]
print(second)  # [10, 20, 30, 40]
```

This is one of the most important concepts in Python programming.

------------------------------------------------------------------------

## 2. Objects have identity, type and value

Every Python object has three fundamental conceptual properties.

### 2.1 Identity

Identity distinguishes one object from another during that object’s
lifetime.

Use `id()` to inspect an identity value:

``` python
items = [1, 2, 3]
print(id(items))
```

The exact integer returned by `id()` is implementation-dependent. In
CPython it is commonly related to the object’s memory address, but
portable Python code should not assume that representation.

### 2.2 Type

An object’s type determines the operations it supports and how it
behaves.

``` python
value = 42

print(type(value))            # <class 'int'>
print(isinstance(value, int)) # True
```

Use `isinstance()` for most runtime type checks because it recognizes
subclass relationships.

### 2.3 Value

The value is the data represented by the object.

``` python
name = "Python"
score = 95
```

The string object represents the text `"Python"`; the integer object
represents the integer value `95`.

### 2.4 Summary

| Property | Question                     | Common inspection             |
|----------|------------------------------|-------------------------------|
| Identity | Is this the same object?     | `id()`, `is`                  |
| Type     | What kind of object is it?   | `type()`, `isinstance()`      |
| Value    | What data does it represent? | `print()`, `repr()`, equality |

Two distinct objects can have equal values and the same type.

``` python
a = [1, 2]
b = [1, 2]

print(a == b)       # True
print(type(a) is type(b))  # True
print(a is b)       # False
```

------------------------------------------------------------------------

## 3. Names, bindings and assignment

A name is an identifier used to access an object through the current
namespace.

Assignment binds a name to an object.

``` python
language = "Python"
version = 3
```

Python does not require a declaration such as `int version` before
assignment. The object has a type; the name is a binding.

### 3.1 Rebinding

A name can be rebound:

``` python
value = 10
print(type(value))

value = "ten"
print(type(value))
```

The name `value` first refers to an integer and later refers to a
string.

This does not mean that the integer object changes its type. The binding
changes.

### 3.2 Rebinding versus mutation

Rebinding:

``` python
items = [1, 2]
items = [3, 4]
```

The name `items` is rebound to another list object. The original list
may remain alive if another reference still points to it.

Mutation:

``` python
items = [1, 2]
items.append(3)
```

The existing list object changes.

### 3.3 Assignment does not normally copy

``` python
original = [1, 2, 3]
alias = original
```

This creates another reference to the same list, not an independent
list.

### 3.4 Multiple assignment

``` python
a, b = 10, 20
```

This is unpacking assignment. The right-hand side is evaluated and its
values are assigned to the targets.

### 3.5 Chained assignment and mutable objects

``` python
a = b = []
a.append("shared")

print(a)
print(b)
```

Both names refer to the same list.

For independent lists:

``` python
a = []
b = []
```

Do not use chained assignment for mutable values when independent state
is intended.

------------------------------------------------------------------------

## 4. Namespaces and name lookup

A namespace is a mapping from names to objects.

Examples include:

- The built-in namespace.
- A module’s global namespace.
- A function’s local namespace.
- A class namespace.

Python’s LEGB rule describes the usual lookup order for names:

1.  Local.
2.  Enclosing function scopes.
3.  Global module scope.
4.  Built-in scope.

Example:

``` python
message = "global"

def outer():
    message = "enclosing"

    def inner():
        message = "local"
        print(message)

    inner()

outer()
```

Output:

``` text
local
```

Scope and namespaces will be studied in depth in the functions and
modules chapters. Here, the key point is that names are resolved through
namespaces and then provide access to objects.

### 4.1 Inspecting a namespace

``` python
value = 100

print(globals()["value"])
print("value" in globals())
```

Inside a function, `locals()` can inspect local bindings, but modifying
the dictionary returned by `locals()` is not a reliable way to change
optimized local variables.

------------------------------------------------------------------------

# Part II — Mutability and Aliasing

## 5. Mutable and immutable objects

Mutability describes whether an object’s value can be changed in place.

### 5.1 Common immutable built-in types

Examples:

- `int`
- `float`
- `complex`
- `bool`
- `str`
- `bytes`
- `tuple` (the tuple’s own item references cannot be reassigned)
- `frozenset`
- `range`

Example:

``` python
text = "Python"

# text[0] = "J"  # TypeError: strings are immutable
```

Operations that appear to modify immutable objects actually produce new
objects:

``` python
text = "Python"
text = "J" + text[1:]

print(text)  # Jython
```

### 5.2 Common mutable built-in types

Examples:

- `list`
- `dict`
- `set`
- `bytearray`

``` python
numbers = [1, 2, 3]
numbers[0] = 100
numbers.append(4)

print(numbers)
```

### 5.3 Mutability table

| Type        | Mutable?              | Example of behavior                |
|-------------|-----------------------|------------------------------------|
| `int`       | No                    | Arithmetic produces a value        |
| `float`     | No                    | A new float value is produced      |
| `str`       | No                    | Concatenation creates a new string |
| `tuple`     | No, for its own slots | Items cannot be reassigned         |
| `list`      | Yes                   | Append, remove, item assignment    |
| `dict`      | Yes                   | Add, update, delete keys           |
| `set`       | Yes                   | Add and remove elements            |
| `frozenset` | No                    | Membership set cannot be changed   |

### 5.4 Immutable does not mean every referenced object is immutable

A tuple can contain a mutable list:

``` python
record = ("Asha", [80, 90])

record[1].append(95)

print(record)
```

The tuple still refers to the same list, but the list’s contents have
changed.

Therefore, immutability is not necessarily deep or recursive.

------------------------------------------------------------------------

## 6. Aliasing

Aliasing occurs when multiple names or references refer to the same
object.

``` python
first = {"language": "Python"}
second = first

second["version"] = 3

print(first)
```

The change is visible through `first` because both names refer to one
dictionary.

### 6.1 Aliasing is not inherently bad

Aliasing is common and useful:

- Passing a list to a function.
- Sharing a configuration object.
- Storing an object in multiple data structures.
- Maintaining references to a shared cache.

The danger is unintended mutation.

### 6.2 Detecting aliasing

Identity checks can help during debugging:

``` python
print(first is second)
```

Do not use identity as a substitute for understanding ownership and
mutation contracts.

### 6.3 Independent outer containers

Use a copy when you need an independent outer container:

``` python
original = [1, 2, 3]
copy_of_list = original.copy()

print(original is copy_of_list)  # False
```

For nested data, a shallow copy may still share inner objects.

------------------------------------------------------------------------

## 7. Shallow copy and deep copy

Python’s `copy` module provides common copying operations.

### 7.1 Shallow copy

A shallow copy creates a new outer object but inserts references to the
same contained objects.

``` python
original = [[1, 2], [3, 4]]
shallow = original.copy()

print(original is shallow)       # False
print(original[0] is shallow[0]) # True
```

Mutating an inner list is visible through both containers:

``` python
shallow[0].append(99)

print(original)
print(shallow)
```

### 7.2 Deep copy

A deep copy recursively copies objects where supported by the copy
protocol.

``` python
import copy

original = [[1, 2], [3, 4]]
deep = copy.deepcopy(original)

print(original is deep)           # False
print(original[0] is deep[0])     # False
```

Now an inner mutation is independent:

``` python
deep[0].append(99)

print(original)
print(deep)
```

### 7.3 Copying comparison

| Operation                 | New outer object? |        Nested objects copied? |
|---------------------------|------------------:|------------------------------:|
| `alias = original`        |                No |                            No |
| `original.copy()`         |               Yes |                            No |
| `list(original)`          |               Yes |                            No |
| `copy.copy(original)`     |       Usually yes |                   No, shallow |
| `copy.deepcopy(original)` | Yes, as supported | Recursively, with memoization |

### 7.4 Deep copy is not always appropriate

Deep copying can:

- Consume substantial time and memory.
- Copy objects that were intended to be shared.
- Behave specially for files, sockets, locks, and custom objects.
- Preserve certain shared-reference relationships using an internal memo
  dictionary.
- Fail for objects that do not support copying.

Choose copying based on the data model, not as a reflex.

### 7.5 Custom copy behavior

Classes can customize copying through methods such as `__copy__()` and
`__deepcopy__()`. These are advanced object-model hooks and should be
implemented only when the class has a clear copying contract.

------------------------------------------------------------------------

## 8. Function arguments and object references

Python’s argument-passing model is often described as **call by object
sharing** or **call by assignment**.

When a function is called, its parameter names become bound to the
objects supplied by the caller.

### 8.1 Rebinding a parameter does not rebind the caller’s name

``` python
def replace_value(value):
    value = 100

number = 10
replace_value(number)

print(number)  # 10
```

The parameter name `value` is local to the function. Rebinding it does
not change the caller’s `number` binding.

### 8.2 Mutating a shared mutable argument

``` python
def add_item(items):
    items.append("new")

values = ["old"]
add_item(values)

print(values)  # ['old', 'new']
```

The parameter and caller’s name refer to the same list, so mutation is
visible to the caller.

### 8.3 Rebinding a parameter to a new list

``` python
def replace_list(items):
    items = ["new", "list"]

values = ["old", "list"]
replace_list(values)

print(values)  # ['old', 'list']
```

The local parameter is rebound. The caller’s binding is unchanged.

### 8.4 Design APIs deliberately

A function should make its mutation behavior clear.

Prefer one of these contracts:

- Pure function: returns a result without mutating input.
- Mutating function: explicitly documents that it changes the supplied
  object.
- Copying function: creates an independent result.

Example of a non-mutating transformation:

``` python
def with_item(items, item):
    result = items.copy()
    result.append(item)
    return result
```

------------------------------------------------------------------------

## 9. Mutable default argument trap

Default argument expressions are evaluated when the function definition
executes, not each time the function is called.

Incorrect for independent per-call state:

``` python
def add_item(item, items=[]):
    items.append(item)
    return items
```

Calls share the same default list:

``` python
print(add_item("A"))
print(add_item("B"))
```

Output:

``` text
['A']
['A', 'B']
```

### 9.1 Correct pattern using `None`

``` python
def add_item(item, items=None):
    if items is None:
        items = []

    items.append(item)
    return items
```

Now each call that omits `items` creates a new list.

### 9.2 When a mutable default is intentional

A mutable default can be intentional if shared state is explicitly part
of the function’s design. Such APIs must document the behavior clearly.
In ordinary application code, use `None` or another sentinel when each
call should receive independent state.

------------------------------------------------------------------------

# Part III — Identity, Equality and Hashing

## 10. Equality versus identity

These concepts answer different questions.

- Equality (`==`) asks whether two objects compare equal according to
  their type’s equality behavior.
- Identity (`is`) asks whether two references point to the exact same
  object.

``` python
a = [1, 2, 3]
b = [1, 2, 3]
c = a

print(a == b)  # True
print(a is b)  # False
print(a is c)  # True
```

### 10.1 Custom equality

A class can define `__eq__()` to control equality behavior.

``` python
class User:
    def __init__(self, user_id):
        self.user_id = user_id

    def __eq__(self, other):
        if not isinstance(other, User):
            return NotImplemented
        return self.user_id == other.user_id


first = User(10)
second = User(10)

print(first == second)  # True
print(first is second)  # False
```

This example defines value equality based on `user_id`, while the
instances remain distinct objects.

### 10.2 Do not use `is` for ordinary value comparison

Incorrect:

``` python
# if status is "ready":
#     ...
```

Correct:

``` python
if status == "ready":
    ...
```

Identity is appropriate for singleton checks such as:

``` python
if result is None:
    ...
```

------------------------------------------------------------------------

## 11. Hashability and dictionary keys

A hashable object has a hash value that remains stable during its
lifetime and supports equality comparisons consistently.

Hashable objects can be used as:

- Dictionary keys.
- Set elements.

Common hashable built-in values include integers, strings, bytes, and
many tuples whose elements are all hashable.

### 11.1 Inspecting a hash

``` python
print(hash("Python"))
print(hash(42))
```

Hash values are not guaranteed to be stable across processes or Python
versions for every type. Do not use Python’s built-in `hash()` as a
persistent identifier or cryptographic digest.

### 11.2 Why mutable lists cannot be dictionary keys

``` python
# key = [1, 2, 3]
# data = {key: "value"}  # TypeError: unhashable type: 'list'
```

If a key’s hash-relevant state changed after insertion, dictionary
lookup could become inconsistent. Python therefore makes mutable
built-in containers such as lists and dictionaries unhashable.

### 11.3 Tuples and hashability

A tuple is hashable only if all of its elements are hashable.

``` python
valid_key = (1, "python")
data = {valid_key: "value"}
```

This tuple is not hashable:

``` python
# invalid_key = (1, [2, 3])
# data = {invalid_key: "value"}
```

The nested list is mutable and unhashable.

### 11.4 Equality and hash contract

For objects that compare equal, their hash values must be equal:

\[ a == b hash(a) == hash(b) \]

The reverse implication is not required. Different objects can have the
same hash because hash collisions are possible.

When implementing custom `__eq__()`, consider the corresponding
`__hash__()` behavior. Python may make a class unhashable when equality
is customized without a compatible hash implementation.

------------------------------------------------------------------------

## 12. Interning and object identity

Some Python implementations may reuse certain immutable objects. This is
commonly called interning.

CPython may intern some strings and reuse some integer objects, but the
exact rules are implementation details and can vary.

Do not write application logic that depends on these optimizations.

``` python
a = 1000
b = 1000

print(a == b)  # Value equality
print(a is b)  # Do not rely on a particular result
```

For strings:

``` python
first = "python"
second = "python"

print(first == second)  # True
```

Whether the two names refer to the same object is not a meaningful
correctness requirement.

### 12.1 Correct rule

- Use `==` for value equality.
- Use `is` for identity.
- Use `is None` for a `None` check.
- Never rely on string or integer interning for program correctness.

------------------------------------------------------------------------

# Part IV — Object Lifetime and Memory Management

## 13. Object lifetime

An object’s lifetime is the period during which it exists as a Python
object.

An object remains usable while reachable through references and other
runtime mechanisms. When it is no longer needed, its resources may be
reclaimed according to the implementation’s memory-management strategy.

Important distinction:

- Removing a name binding does not necessarily destroy the object.
- An object can remain alive while another reference points to it.
- An object can become unreachable even if no explicit `del` statement
  was used.

### 13.1 Demonstrating object reachability

``` python
first = [1, 2, 3]
second = first

del first

print(second)
```

The list remains accessible through `second`.

### 13.2 `del` removes a binding or reference

``` python
value = 100
del value
```

After deletion, evaluating `value` raises `NameError` unless another
binding is created.

For a list:

``` python
items = [10, 20, 30]
del items[0]

print(items)  # [20, 30]
```

Here, `del` removes an item from the list. The statement’s effect
depends on the target.

------------------------------------------------------------------------

## 14. Reference counting in CPython

CPython primarily uses reference counting for prompt reclamation of many
objects.

Conceptually, an object’s reference count tracks references to it. When
the count reaches zero, CPython can reclaim the object immediately in
ordinary cases.

Example:

``` python
import sys

items = []
print(sys.getrefcount(items))
```

`sys.getrefcount()` itself temporarily adds a reference to the object,
so the reported value is usually one higher than a naive count of
visible names.

### 14.1 Reference count demonstration

``` python
import sys

items = []
print(sys.getrefcount(items))

alias = items
print(sys.getrefcount(items))

del alias
print(sys.getrefcount(items))
```

The exact values can vary because temporary references and
implementation details affect the count.

### 14.2 Reference counting is not the language specification

Do not assume all Python implementations use CPython’s
reference-counting strategy.

Portable code should rely on documented object behavior and explicit
resource-management tools rather than exact destruction timing.

------------------------------------------------------------------------

## 15. Cyclic references and garbage collection

Reference counting alone cannot reclaim a group of objects that refer to
one another if the group has no external references.

Example:

``` python
class Node:
    pass

first = Node()
second = Node()

first.other = second
second.other = first

del first
del second
```

The two objects form a reference cycle. Neither object’s reference count
may reach zero merely because the external names were deleted.

CPython includes a cyclic garbage collector that can detect many
unreachable reference cycles.

### 15.1 The `gc` module

``` python
import gc

print(gc.isenabled())
print(gc.get_threshold())
print(gc.get_count())
```

Useful functions include:

- `gc.collect()` — request a collection.
- `gc.isenabled()` — inspect whether automatic cyclic collection is
  enabled.
- `gc.disable()` and `gc.enable()` — control automatic cyclic
  collection.
- `gc.get_stats()` — inspect collection statistics where supported.

Manual collection is usually unnecessary in ordinary applications.

### 15.2 Weak references

A weak reference refers to an object without keeping it alive solely
because of that reference.

The `weakref` module is useful for caches and observer relationships
where ownership should not be extended.

``` python
import weakref


class Item:
    pass


item = Item()
reference = weakref.ref(item)

print(reference() is item)
```

Not every object type supports weak references. Built-in lists and
dictionaries, for example, generally do not support direct weak
references.

### 15.3 Finalizers and `__del__`

A class may define `__del__()`, but finalization timing and behavior are
subtle, especially with reference cycles and interpreter shutdown.

Do not rely on `__del__()` for deterministic cleanup of files, sockets,
locks, or transactions. Prefer context managers and explicit
resource-management APIs.

------------------------------------------------------------------------

## 16. Memory allocation and object size

Python objects require memory for their data and runtime metadata.
Containers also store references to other objects.

### 16.1 `sys.getsizeof()`

``` python
import sys

number = 100
text = "Python"
items = [1, 2, 3]

print(sys.getsizeof(number))
print(sys.getsizeof(text))
print(sys.getsizeof(items))
```

`sys.getsizeof()` reports the memory footprint directly attributed to an
object by the implementation. It does not recursively include the memory
used by referenced objects.

### 16.2 Shallow versus total memory

For:

``` python
items = [[1, 2, 3], [4, 5, 6]]
```

The size of the outer list does not include the full size of both inner
lists and all their elements.

A recursive memory estimator is difficult to implement correctly
because:

- Objects can be shared.
- Cycles can exist.
- Some allocations are native.
- Object sizes vary by implementation.
- Allocator overhead is not fully represented by `getsizeof()`.

Use memory profilers for realistic application measurements.

### 16.3 `tracemalloc`

`tracemalloc` tracks many memory allocations made through Python’s
memory allocation domains.

``` python
import tracemalloc

tracemalloc.start()

data = [number for number in range(100_000)]

current, peak = tracemalloc.get_traced_memory()

print("Current:", current)
print("Peak:", peak)

tracemalloc.stop()
```

It is useful for comparing allocation behavior, but it does not report
every native allocation or total process resident memory.

### 16.4 Snapshot comparison

``` python
import tracemalloc

tracemalloc.start()

before = tracemalloc.take_snapshot()

data = [str(number) for number in range(50_000)]

after = tracemalloc.take_snapshot()

for statistic in after.compare_to(before, "lineno")[:5]:
    print(statistic)

tracemalloc.stop()
```

Snapshots help locate source lines associated with allocation changes.

------------------------------------------------------------------------

# Part V — Practical Reference and Memory Patterns

## 17. Common aliasing bugs

### 17.1 Shared nested lists

Incorrect:

``` python
matrix = [[0] * 3] * 3
matrix[0][0] = 1

print(matrix)
```

All rows refer to the same inner list.

Correct:

``` python
matrix = [[0] * 3 for _ in range(3)]
matrix[0][0] = 1

print(matrix)
```

The comprehension creates a separate row list for each iteration.

### 17.2 Shared dictionaries in a list

Incorrect:

``` python
records = [{}] * 3
records[0]["status"] = "done"

print(records)
```

Correct:

``` python
records = [{} for _ in range(3)]
records[0]["status"] = "done"
```

### 17.3 Accidental mutation through a function

If a function modifies an input collection, document it or return a new
collection.

``` python
def normalize_in_place(values):
    values.sort()
```

The name indicates mutation. An alternative is:

``` python
def normalized(values):
    return sorted(values)
```

`sorted()` returns a new list and does not mutate the input iterable.

------------------------------------------------------------------------

## 18. Choosing between mutation and new objects

Mutation can be efficient, but it creates shared-state considerations.

| Situation                                    | Often suitable approach                              |
|----------------------------------------------|------------------------------------------------------|
| Large list updated in one controlled owner   | In-place mutation                                    |
| Shared input should remain unchanged         | Return a new object                                  |
| Immutable configuration                      | Tuple, frozen dataclass, or immutable mapping design |
| Nested structure needs independent ownership | Deliberate deep or custom copy                       |
| Shared cache                                 | Explicit shared ownership and synchronization policy |
| Function should be easy to test              | Prefer clear input/output behavior                   |

There is no universal rule that mutation is always bad or copying is
always safe. Make ownership and side effects explicit.

------------------------------------------------------------------------

## 19. Memory-aware coding practices

1.  Avoid retaining large objects longer than necessary.
2.  Do not create unnecessary copies of large collections.
3.  Use iterators and generators when streaming is appropriate.
4.  Process large files incrementally rather than reading everything at
    once when possible.
5.  Avoid unbounded caches.
6.  Remove references to obsolete data when it is no longer needed.
7.  Use context managers for external resources.
8.  Measure memory before optimizing.
9.  Avoid relying on `del` to force immediate operating-system memory
    release.
10. Consider object sharing and mutation when designing APIs.

Python’s allocator may retain memory for reuse even after objects are
reclaimed. A reduction in live Python objects does not necessarily cause
the process’s resident memory to shrink immediately.

------------------------------------------------------------------------

## 20. External resources versus Python objects

Files, sockets, database connections, locks, and other operating-system
resources require deliberate lifecycle management.

Deleting the last Python reference is not a reliable substitute for
closing a resource at the correct time.

Use a context manager:

``` python
with open("example.txt", "w", encoding="utf-8") as file:
    file.write("Hello")
```

The context manager ensures that the file is closed when control leaves
the block, including when an exception occurs.

Resource management and context managers are covered in detail in a
later chapter.

------------------------------------------------------------------------

## 21. A complete object-reference experiment

Run this program and predict every result before execution.

``` python
import copy

original = {
    "name": "Asha",
    "scores": [80, 90],
}

alias = original
shallow = original.copy()
deep = copy.deepcopy(original)

alias["name"] = "Ravi"
alias["scores"].append(95)
shallow["city"] = "Prayagraj"
deep["scores"].append(100)

print("Original:", original)
print("Alias:", alias)
print("Shallow:", shallow)
print("Deep:", deep)

print(original is alias)
print(original is shallow)
print(original["scores"] is shallow["scores"])
print(original["scores"] is deep["scores"])
```

Explain:

- Which names refer to the same outer dictionary?
- Which dictionaries share the nested score list?
- Why does changing `alias["name"]` affect `original`?
- Why does adding `shallow["city"]` not add a key to `original`?
- Why does appending to the shallow copy’s nested list affect the
  original?
- Why is the deep copy independent in this example?

------------------------------------------------------------------------

## 22. Best practices and anti-patterns

### Recommended practices

- Treat names as bindings to objects.
- Use `is None` for `None` checks.
- Use `==` for value comparisons.
- Understand whether an API mutates its inputs.
- Use explicit copies when independent state is required.
- Use immutable objects for stable value-like data where appropriate.
- Avoid mutable default arguments unless shared state is intentional.
- Use `weakref` only when weak ownership is part of the design.
- Use context managers for external resources.
- Profile memory behavior instead of guessing.

### Anti-patterns

- Assuming assignment copies a list or dictionary.
- Assuming equal objects must be identical.
- Assuming `id()` is always a memory address.
- Using `is` for strings or integers.
- Depending on string or integer interning.
- Using a mutable default argument for per-call state.
- Building matrices with repeated references unintentionally.
- Using `deepcopy()` for every object without considering semantics.
- Depending on `__del__()` for critical cleanup.
- Assuming `del` immediately returns memory to the operating system.
- Treating `sys.getsizeof()` as total recursive memory usage.

------------------------------------------------------------------------

## 23. Practical labs

Complete each lab in a separate file. Draw reference diagrams where
appropriate and record the identity checks before and after mutation.

### Lab 1 — Identity, type and value inspector

Create variables for an integer, string, list, tuple, dictionary, and
set.

For each, display:

- Value using `repr()`.
- Type.
- Identity.
- Whether it is an instance of its expected type.

Explain which outputs are implementation-specific.

### Lab 2 — Rebinding versus mutation

Create a list and assign it to two names.

Perform one mutation and one rebinding. Predict and then explain the
output of both names and their identity checks.

### Lab 3 — Aliasing experiment

Create three names referring to one dictionary. Mutate it through each
name. Draw the reference graph.

### Lab 4 — Mutable and immutable behavior

Attempt to modify a string, tuple, list, and dictionary. Record which
operations succeed and which raise exceptions.

### Lab 5 — Nested mutability

Create a tuple containing a list and a dictionary. Mutate the nested
objects and explain why the tuple can still be considered immutable.

### Lab 6 — Shallow copy experiment

Create a nested list. Compare assignment, `list.copy()`, slicing, and
`copy.copy()`. Inspect both outer and inner identities.

### Lab 7 — Deep copy experiment

Use `copy.deepcopy()` on a nested dictionary. Mutate nested values in
the copy and verify that the original remains unchanged for the chosen
structure.

### Lab 8 — Function argument behavior

Write three functions:

- One rebinds its parameter.
- One mutates its parameter.
- One returns a modified copy.

Call all three and explain the caller-visible behavior.

### Lab 9 — Mutable default argument

Create a deliberately incorrect function with a list default.
Demonstrate shared state, then fix it with `None`.

### Lab 10 — Matrix aliasing bug

Create a 3-by-3 matrix using list multiplication. Demonstrate the
shared-row bug and fix it with a comprehension.

### Lab 11 — Equality and identity

Compare separate but equal lists, a shared list, equal strings, and two
custom class instances. Explain every `==` and `is` result.

### Lab 12 — Hashability investigation

Try using integers, strings, tuples, lists, and dictionaries as
dictionary keys. Explain which are hashable and why.

### Lab 13 — Reference count observation

Use `sys.getrefcount()` to observe changes when adding and deleting
aliases. Explain temporary references and why exact values should not be
hardcoded.

### Lab 14 — Cyclic garbage collection

Create two objects that refer to each other. Remove external references
and use `gc` to investigate collection. Avoid assuming exact collection
timing.

### Lab 15 — Memory measurement

Use `sys.getsizeof()` and `tracemalloc` to compare a flat list and a
nested list. Explain why shallow object size differs from total
allocation behavior.

### Lab 16 — Weak references

Create a custom class that supports weak references. Observe what
happens to a weak reference after the last strong reference is removed
and collection occurs.

### Lab 17 — API mutation contract

Design two functions: one sorts a list in place and one returns a sorted
copy. Document their mutation behavior and test that contract.

### Lab 18 — Memory retention investigation

Create a large collection, retain an alias, delete one name, and observe
reachability. Delete the remaining alias and compare tracked allocations
with `tracemalloc`.

------------------------------------------------------------------------

## 24. Conceptual review questions

1.  What is an object in Python?
2.  What is a name?
3.  What does assignment do?
4.  Why is a variable better understood as a name binding than a fixed
    box?
5.  What are identity, type, and value?
6.  What does `id()` return?
7.  Why should `id()` not be assumed to be a memory address in portable
    code?
8.  What is rebinding?
9.  What is mutation?
10. How does rebinding differ from mutation?
11. What is aliasing?
12. Why can two names observe the same mutation?
13. What is a namespace?
14. Explain the LEGB name lookup rule.
15. What is the difference between mutable and immutable objects?
16. Name common mutable built-in types.
17. Name common immutable built-in types.
18. Can a tuple contain a mutable object?
19. What is a shallow copy?
20. What is a deep copy?
21. Why can deep copying be expensive?
22. What is call by object sharing?
23. Why does rebinding a function parameter not rebind the caller’s
    name?
24. Why can mutation of a function argument be visible to the caller?
25. Why are mutable default arguments dangerous?
26. When might shared mutable default state be intentional?
27. What is the difference between equality and identity?
28. When should `is` be used?
29. What is hashability?
30. Why are lists unhashable?
31. Under what condition can a tuple be hashable?
32. What is the equality/hash contract?
33. What is string interning?
34. Why should code not depend on interning?
35. What is object lifetime?
36. What does `del` do?
37. Does deleting one name necessarily destroy an object?
38. What is reference counting?
39. Which memory-management strategy is commonly used by CPython?
40. Why can cyclic references defeat simple reference counting?
41. What is cyclic garbage collection?
42. What is a weak reference?
43. Why is `__del__()` not suitable for deterministic resource cleanup?
44. What does `sys.getsizeof()` measure?
45. Why does it not report the complete recursive size of a container?
46. What does `tracemalloc` track?
47. Why might process memory remain high after Python objects are
    reclaimed?
48. What is the shared-row bug in `[[0] * 3] * 3`?
49. When should a function mutate an input versus return a new object?
50. Why should external resources be managed with context managers?

------------------------------------------------------------------------

## 25. Predict the output

Predict each result before running the code. Explain object identity and
mutation, not just the printed values.

### Question 1 — Rebinding

``` python
a = 10
b = a
a = 20

print(a, b)
```

### Question 2 — Shared mutable object

``` python
a = [1, 2]
b = a
b.append(3)

print(a)
print(a is b)
```

### Question 3 — Equal but distinct

``` python
a = [1, 2]
b = [1, 2]

print(a == b)
print(a is b)
```

### Question 4 — Shallow copy

``` python
a = [[1], [2]]
b = a.copy()

b[0].append(9)

print(a)
print(b)
print(a is b)
print(a[0] is b[0])
```

### Question 5 — Deep copy

``` python
import copy

a = [[1], [2]]
b = copy.deepcopy(a)

b[0].append(9)

print(a)
print(b)
```

### Question 6 — Mutable default

``` python
def collect(value, result=[]):
    result.append(value)
    return result

print(collect(1))
print(collect(2))
print(collect(3))
```

### Question 7 — Function mutation

``` python
def update(values):
    values.append(4)
    values = [100]

items = [1, 2, 3]
update(items)

print(items)
```

### Question 8 — Tuple with mutable member

``` python
data = ([1, 2], "fixed")
data[0].append(3)

print(data)
```

### Question 9 — Chained mutable assignment

``` python
a = b = {}
a["x"] = 1

print(b)
```

### Question 10 — Matrix aliasing

``` python
matrix = [[0] * 2] * 3
matrix[1][0] = 7

print(matrix)
```

### Question 11 — Hashability

``` python
key = (1, "python")
data = {key: "valid"}

print(data[key])
```

Explain why changing the tuple to `(1, [2, 3])` would make it unusable
as a dictionary key.

### Question 12 — Identity and `None`

``` python
value = None

print(value is None)
print(value == None)
```

Explain why the first comparison is preferred.

------------------------------------------------------------------------

## 26. Debugging exercises

For each exercise, identify the object-model mistake, fix it, and add a
test that proves the intended behavior.

### Exercise 1 — Unexpected shared list

``` python
first = [1, 2, 3]
second = first

second.append(4)

# The programmer expected first to remain unchanged.
```

Fix the code to create independent state.

### Exercise 2 — Mutable default argument

``` python
def add_user(user, users=[]):
    users.append(user)
    return users
```

Make each call independent unless a collection is explicitly supplied.

### Exercise 3 — Shallow copy mistaken for deep copy

``` python
import copy

original = {"scores": [80, 90]}
duplicate = copy.copy(original)

duplicate["scores"].append(100)
```

Fix the implementation if nested data must be independent.

### Exercise 4 — Incorrect identity comparison

``` python
status = "ready"

if status is "ready":
    print("Ready")
```

Replace identity comparison with value comparison and explain the
difference.

### Exercise 5 — Mutable matrix rows

``` python
matrix = [[0] * 4] * 4
matrix[0][0] = 1
```

Construct four independent rows.

### Exercise 6 — Function changes caller state

``` python
def remove_completed(tasks):
    tasks[:] = [task for task in tasks if not task["done"]]
```

The caller did not expect mutation. Redesign the function to return a
new list and document the alternative in-place contract.

### Exercise 7 — Unhashable dictionary key

``` python
coordinates = [10, 20]
locations = {coordinates: "office"}
```

Choose an appropriate immutable key representation.

### Exercise 8 — Unintended alias in records

``` python
template = {"status": "new", "tags": []}
records = [template] * 5
```

Create five independent record structures, including independent tag
lists.

### Exercise 9 — Incorrect memory assumption

``` python
large_data = [0] * 1_000_000
del large_data
```

A developer assumes the process’s resident memory must immediately drop
by the exact list size. Explain why this assumption is incorrect and
propose a better measurement approach.

### Exercise 10 — Resource cleanup through object deletion

``` python
file = open("data.txt", "w", encoding="utf-8")
file.write("data")
del file
```

Rewrite using deterministic resource management and explain why
reference deletion is not the preferred cleanup contract.

------------------------------------------------------------------------

## 27. Programming challenges

1.  Build an object inspector that reports type, identity,
    representation, and hashability where supported.
2.  Create a reference-aliasing demonstration with a list, dictionary,
    and nested structure.
3.  Implement a function that returns a shallow copy and another that
    returns a deep copy; test both on nested data.
4.  Build a matrix constructor that guarantees every row is independent.
5.  Create a record factory that returns independent nested dictionaries
    and lists.
6.  Design an API with explicit mutating and non-mutating variants.
7.  Implement a small immutable value object and explain its equality
    and hashing behavior.
8.  Create a custom class with value-based `__eq__()` and a compatible
    hashing policy, or make it intentionally unhashable.
9.  Build a cache that uses weak references where the object type and
    ownership model support them.
10. Create a cyclic object graph and investigate its collection with
    `gc`.
11. Write a memory experiment comparing list comprehensions, repeated
    references, and independent nested lists.
12. Use `tracemalloc` snapshots to identify the source of growing
    allocations in a controlled program.
13. Implement a function that safely copies a nested configuration while
    preserving documented shared objects.
14. Create a test suite that catches a mutable-default-argument bug.
15. Review a small application and document ownership, aliasing,
    mutation, and copy behavior for each public function.

------------------------------------------------------------------------

## 28. Chapter checkpoint

- [ ] Explain the object-reference model.
- [ ] Distinguish names, bindings, objects, identity, type, and value.
- [ ] Explain assignment and rebinding.
- [ ] Distinguish mutation from rebinding.
- [ ] Understand namespaces and LEGB lookup.
- [ ] Identify mutable and immutable built-in types.
- [ ] Explain nested mutability.
- [ ] Recognize aliasing.
- [ ] Predict shared mutation through aliases.
- [ ] Distinguish shallow and deep copies.
- [ ] Explain call by object sharing.
- [ ] Avoid accidental mutable default arguments.
- [ ] Use equality and identity correctly.
- [ ] Understand hashability and dictionary-key requirements.
- [ ] Avoid relying on interning.
- [ ] Explain object lifetime and `del`.
- [ ] Understand CPython reference counting at a high level.
- [ ] Explain cyclic garbage collection.
- [ ] Understand weak references and finalization limitations.
- [ ] Use `sys.getsizeof()` with its limitations.
- [ ] Use `tracemalloc` for allocation investigation.
- [ ] Recognize common aliasing and shared-state bugs.
- [ ] Manage external resources explicitly.

------------------------------------------------------------------------

## 29. Summary

Python variables are best understood as names bound to objects. Objects
have identity, type, and value. Assignment normally creates or changes a
binding; it does not automatically copy the referenced object. Multiple
names can therefore refer to the same mutable object, and a mutation
through one reference is visible through the others.

Mutability determines whether an object can change in place. Lists,
dictionaries, and sets are common mutable objects, while integers,
strings, and tuples are immutable in their own structure. A shallow copy
creates an independent outer container but may preserve references to
nested objects. A deep copy recursively copies supported nested
structures, although it may be expensive or semantically inappropriate.

Function parameters are bound to the objects supplied by callers.
Rebinding a local parameter does not rebind the caller’s name, but
mutating a shared mutable argument can affect caller-visible state.
Mutable default arguments are evaluated once when the function is
defined, so they can unintentionally share state across calls.

Equality and identity are different: `==` compares values according to
an object’s equality behavior, while `is` tests identity. Hashability is
required for dictionary keys and set elements. Objects that compare
equal must have equal hashes. Never depend on implementation-specific
interning behavior.

Object lifetime and memory management depend partly on the Python
implementation. CPython uses reference counting together with cyclic
garbage collection, but portable programs should not rely on exact
object destruction timing. `del` removes a binding or reference; it does
not guarantee immediate operating-system memory release. Use
`tracemalloc` and appropriate profiling tools to investigate real memory
behavior.

The central engineering discipline is to make ownership, mutation,
sharing, and copying explicit. This prevents subtle bugs and makes APIs
easier to understand, test, and maintain.

------------------------------------------------------------------------

## 30. Further reading

Use official documentation as the authoritative reference.

- Python data model: https://docs.python.org/3/reference/datamodel.html
- Python execution model:
  https://docs.python.org/3/reference/executionmodel.html
- Built-in functions (`id`, `type`, `isinstance`, `hash`, `globals`,
  `locals`): https://docs.python.org/3/library/functions.html
- Built-in types: https://docs.python.org/3/library/stdtypes.html
- `copy` module: https://docs.python.org/3/library/copy.html
- `gc` module: https://docs.python.org/3/library/gc.html
- `weakref` module: https://docs.python.org/3/library/weakref.html
- `sys` module: https://docs.python.org/3/library/sys.html
- `tracemalloc` module:
  https://docs.python.org/3/library/tracemalloc.html
- Python FAQ — programming:
  https://docs.python.org/3/faq/programming.html
- Python C API — object protocol:
  https://docs.python.org/3/c-api/object.html
- CPython source code: https://github.com/python/cpython

------------------------------------------------------------------------

**End of Chapter 03**
