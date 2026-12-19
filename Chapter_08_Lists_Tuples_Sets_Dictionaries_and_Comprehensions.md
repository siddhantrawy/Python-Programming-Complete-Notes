# Chapter 08 --- Lists, Tuples, Sets, Dictionaries and Comprehensions

------------------------------------------------------------------------

## Chapter learning objectives

By the end of this chapter, you will be able to:

1.  Explain Python's built-in collection types and select the right one
    for a problem.
2.  Create, access, update, traverse, and delete list elements.
3.  Understand list mutability, aliasing, shallow copies, and
    nested-list pitfalls.
4.  Use list methods and sequence operations correctly.
5.  Understand tuples, immutability, packing, unpacking, and tuple-based
    records.
6.  Understand sets, uniqueness, hashing, membership, and mathematical
    set operations.
7.  Use dictionaries as key-value mappings and work with their views and
    methods.
8.  Explain hashability, equality, and dictionary/set key constraints.
9.  Build list, set, and dictionary comprehensions, including nested and
    conditional forms.
10. Use comprehensions without sacrificing readability or memory
    efficiency.
11. Choose between lists, tuples, sets, dictionaries, and specialized
    collection types.
12. Analyze common collection operation costs.
13. Avoid common bugs involving mutation, copying, iteration, and
    dictionary updates.
14. Build practical applications using collections and write tests for
    edge cases.

------------------------------------------------------------------------

# Part 1 --- Understanding Python Collections

## 1. What is a collection?

A **collection** is an object that groups multiple values and provides
operations to store, access, or process them.

Python's four fundamental built-in collection types are:

| Type | Example | Ordered? | Mutable? | Allows duplicates? |
|---|---|---|---|---|
| `list` | `[10, 20, 10]` | Yes | Yes | Yes |
| `tuple` | `(10, 20, 10)` | Yes | No | Yes |
| `set` | `{10, 20}` | No positional order | Yes | No |
| `dict` | `{"a": 10}` | Yes, insertion order | Yes | Keys: no duplicates |

Important distinctions:

-   A list is a mutable sequence.
-   A tuple is an immutable sequence.
-   A set is a mutable collection of unique, hashable elements.
-   A dictionary is a mutable mapping from unique, hashable keys to
    values.

Dictionary insertion order is guaranteed in modern Python (language
guarantee since Python 3.7). Sets do not provide a positional ordering
contract. Do not rely on the iteration order of a set.

## 2. Choosing the correct collection

Choose a collection based on the operations and semantics your program
needs.

| Requirement | Usually suitable |
|---|---|
| Preserve order and allow changes | List |
| Fixed record or immutable sequence | Tuple |
| Remove duplicates / fast membership checks | Set |
| Associate keys with values | Dictionary |
| FIFO queue | `collections.deque` |
| Count occurrences | `collections.Counter` |
| Read-only view of a mapping | `types.MappingProxyType` |
| Efficient numeric arrays | A suitable array or numerical library |

Example:

``` python
students = ["Ada", "Grace", "Linus"]       # Ordered sequence
coordinates = (10.5, 20.3)                 # Fixed pair
unique_tags = {"python", "backend"}        # Unique values
student_scores = {"Ada": 95, "Grace": 98}  # Key-value mapping
```

------------------------------------------------------------------------

# Part 2 --- Lists

## 3. Introduction to lists

A **list** is an ordered, mutable sequence. It can contain values of
different types and can contain duplicates.

``` python
numbers = [10, 20, 30, 40]
mixed = [10, "Python", 3.14, True]
empty = []

print(type(numbers))  # <class 'list'>
```

Although mixed-type lists are permitted, production code is often easier
to maintain when a list has a consistent conceptual element type.

### 3.1 Creating lists

``` python
numbers = [1, 2, 3]
names = ["Ada", "Grace", "Linus"]
empty = []
```

Use `list()` to construct a list from an iterable:

``` python
letters = list("Python")
values = list(range(5))

print(letters)
print(values)
```

A list constructor consumes its iterable. For a generator, this means
the generator is exhausted as its values are collected.

### 3.2 Nested lists

A list can contain other lists:

``` python
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]

print(matrix[1][2])  # 6
```

Nested lists are useful for grids, tables, matrices, and structured
records.

## 4. Accessing list elements

### 4.1 Positive indexing

List indexing starts at zero:

``` python
languages = ["Python", "Java", "Rust"]

print(languages[0])  # Python
print(languages[1])  # Java
print(languages[2])  # Rust
```

### 4.2 Negative indexing

Negative indices count from the end:

``` python
languages = ["Python", "Java", "Rust"]

print(languages[-1])  # Rust
print(languages[-2])  # Java
```

### 4.3 Index errors

An invalid index raises `IndexError`:

``` python
values = [10, 20, 30]

# values[5]  # IndexError
```

Check the list length or use an appropriate safe access strategy.

## 5. List slicing

General syntax:

``` python
sequence[start:stop:step]
```

The start is included and the stop is excluded.

``` python
numbers = [0, 1, 2, 3, 4, 5, 6]

print(numbers[1:4])   # [1, 2, 3]
print(numbers[:3])    # [0, 1, 2]
print(numbers[3:])    # [3, 4, 5, 6]
print(numbers[::2])   # [0, 2, 4, 6]
print(numbers[::-1])  # [6, 5, 4, 3, 2, 1, 0]
```

Slices clip out-of-range boundaries instead of raising `IndexError`.

### 5.1 Slice assignment

Lists are mutable, so slices can be assigned:

``` python
numbers = [10, 20, 30, 40]

numbers[1:3] = [200, 300, 400]

print(numbers)
# [10, 200, 300, 400, 40]
```

The replacement length does not need to equal the selected slice length
when the step is 1.

With an extended slice (step other than 1), the replacement iterable
must have exactly the same number of elements as the selected positions:

``` python
numbers = [0, 1, 2, 3, 4, 5]
numbers[::2] = [10, 20, 30]

print(numbers)
```

### 5.2 Deleting a slice

``` python
numbers = [10, 20, 30, 40, 50]
del numbers[1:4]

print(numbers)  # [10, 50]
```

------------------------------------------------------------------------

## 6. Modifying lists

### 6.1 Updating an element

``` python
languages = ["Python", "Java", "Rust"]
languages[1] = "Go"

print(languages)
```

### 6.2 `append()`

Adds one object to the end:

``` python
numbers = [10, 20]
numbers.append(30)

print(numbers)
```

If the object is itself a list, it is added as one nested element:

``` python
numbers = [1, 2]
numbers.append([3, 4])

print(numbers)  # [1, 2, [3, 4]]
```

### 6.3 `extend()`

Adds elements from an iterable:

``` python
numbers = [1, 2]
numbers.extend([3, 4])

print(numbers)  # [1, 2, 3, 4]
```

`extend()` consumes the iterable and appends its elements individually.

### 6.4 `insert()`

Inserts an item at a specified index:

``` python
numbers = [10, 30, 40]
numbers.insert(1, 20)

print(numbers)
```

Insertion may shift many existing elements, so it is O(n) in the general
case.

### 6.5 `remove()`

Removes the first matching value:

``` python
numbers = [10, 20, 30, 20]
numbers.remove(20)

print(numbers)  # [10, 30, 20]
```

If the value is absent, `remove()` raises `ValueError`.

### 6.6 `pop()`

Removes and returns an element. Without an index, it removes the last
item:

``` python
numbers = [10, 20, 30]

last = numbers.pop()
first = numbers.pop(0)

print(last)
print(first)
print(numbers)
```

`pop()` on an empty list raises `IndexError`.

Removing from the end is O(1) amortized. Removing from the front or
middle generally requires shifting elements and is O(n).

### 6.7 `clear()`

Removes all elements:

``` python
numbers = [1, 2, 3]
numbers.clear()

print(numbers)  # []
```

### 6.8 `del`

Deletes an indexed element, slice, or variable binding:

``` python
numbers = [10, 20, 30, 40]

del numbers[1]
del numbers[1:3]

print(numbers)
```

`del numbers` removes the name binding; it does not mean "call a list
method that empties the list."

------------------------------------------------------------------------

## 7. Searching and counting in lists

### 7.1 Membership with `in`

``` python
languages = ["Python", "Java", "Rust"]

print("Python" in languages)
print("Go" not in languages)
```

A list membership check compares elements sequentially and is O(n) in
the general case.

### 7.2 `index()`

Returns the index of the first matching value:

``` python
numbers = [10, 20, 30, 20]

print(numbers.index(20))  # 1
```

It raises `ValueError` if the value is absent.

### 7.3 `count()`

Counts occurrences:

``` python
numbers = [1, 2, 2, 3, 2]

print(numbers.count(2))  # 3
```

Both `index()` and `count()` may inspect many elements.

------------------------------------------------------------------------

## 8. Sorting lists

### 8.1 `sort()`

Sorts a list in place and returns `None`:

``` python
numbers = [40, 10, 30, 20]

result = numbers.sort()

print(numbers)
print(result)  # None
```

Do not write `numbers = numbers.sort()`. That replaces the list
reference with `None`.

### 8.2 `sorted()`

Returns a new sorted list and leaves the original iterable unchanged:

``` python
numbers = [40, 10, 30, 20]

ordered = sorted(numbers)

print(numbers)
print(ordered)
```

`sorted()` accepts any iterable, not just lists.

### 8.3 Reverse sorting

``` python
numbers = [10, 40, 20, 30]

print(sorted(numbers, reverse=True))

numbers.sort(reverse=True)
```

### 8.4 Sorting strings

``` python
names = ["grace", "Ada", "linus"]

print(sorted(names))
print(sorted(names, key=str.casefold))
```

The `key` function produces the value used for comparisons. It does not
change the original elements.

### 8.5 Sorting dictionaries or records

``` python
students = [
    {"name": "Ada", "score": 95},
    {"name": "Grace", "score": 98},
    {"name": "Linus", "score": 90},
]

by_score = sorted(
    students,
    key=lambda student: student["score"],
    reverse=True
)

for student in by_score:
    print(student)
```

Python sorting is stable: elements with equal keys preserve their
relative order from the input.

### 8.6 `reverse()`

Reverses a list in place:

``` python
numbers = [1, 2, 3]
numbers.reverse()

print(numbers)
```

For a reversed copy, use `numbers[::-1]` or `list(reversed(numbers))`.

------------------------------------------------------------------------

## 9. Copying lists and aliasing

This is one of the most important collection concepts.

### 9.1 Assignment does not copy a list

``` python
original = [10, 20, 30]
alias = original

alias.append(40)

print(original)  # [10, 20, 30, 40]
```

Both names refer to the same list object.

### 9.2 Identity versus equality

-   `==` tests value equality.
-   `is` tests object identity.

``` python
first = [1, 2, 3]
second = [1, 2, 3]
third = first

print(first == second)  # True
print(first is second)  # False
print(first is third)   # True
```

Use `is` for identity checks, especially for singleton objects such as
`None`. Do not use `is` to compare ordinary list values.

### 9.3 Shallow copies

A shallow copy creates a new outer list but retains references to nested
objects.

``` python
original = [[1, 2], [3, 4]]
copied = original.copy()

copied.append([5, 6])
copied[0].append(99)

print(original)
print(copied)
```

The outer lists are distinct, but the first nested list is shared.

Common shallow-copy techniques:

``` python
copy_a = original.copy()
copy_b = original[:]
copy_c = list(original)
```

### 9.4 Deep copies

A deep copy recursively copies nested objects where supported:

``` python
import copy

original = [[1, 2], [3, 4]]
deep_copied = copy.deepcopy(original)

deep_copied[0].append(99)

print(original)
print(deep_copied)
```

Deep copying can be expensive and may not be appropriate for objects
with external resources, custom copy behavior, or intentional shared
references. Choose copying semantics deliberately.

### 9.5 The nested-list multiplication trap

This code is dangerous when independent rows are intended:

``` python
matrix = [[0] * 3] * 3
matrix[0][0] = 99

print(matrix)
```

All rows refer to the same inner list.

Correct approach:

``` python
matrix = [[0] * 3 for _ in range(3)]
matrix[0][0] = 99

print(matrix)
```

Each iteration creates a separate row.

------------------------------------------------------------------------

## 10. Iterating over lists

### 10.1 Direct iteration

``` python
languages = ["Python", "Java", "Rust"]

for language in languages:
    print(language)
```

### 10.2 Index-based iteration

``` python
for index in range(len(languages)):
    print(index, languages[index])
```

### 10.3 `enumerate()`

Prefer `enumerate()` when both index and value are needed:

``` python
for index, language in enumerate(languages, start=1):
    print(index, language)
```

### 10.4 Iterating over two sequences with `zip()`

``` python
names = ["Ada", "Grace", "Linus"]
scores = [95, 98, 90]

for name, score in zip(names, scores):
    print(name, score)
```

By default, `zip()` stops at the shortest input. In Python 3.10+,
`zip(..., strict=True)` can raise `ValueError` when lengths differ:

``` python
for name, score in zip(names, scores, strict=True):
    print(name, score)
```

Use `strict=True` when equal lengths are an invariant.

### 10.5 Modifying a list during iteration

Avoid structurally modifying a list while iterating over that same list:

``` python
# Risky: elements may be skipped.
numbers = [1, 2, 3, 4, 5]

for number in numbers:
    if number % 2 == 0:
        numbers.remove(number)
```

Safer: create a filtered list:

``` python
numbers = [1, 2, 3, 4, 5]
numbers = [number for number in numbers if number % 2 != 0]
```

Or iterate over a copy when in-place mutation is genuinely required:

``` python
for number in numbers[:]:
    if number % 2 == 0:
        numbers.remove(number)
```

------------------------------------------------------------------------

# Part 3 --- Tuples

## 11. Introduction to tuples

A **tuple** is an ordered, immutable sequence. It can contain duplicates
and values of different types.

``` python
coordinates = (10, 20)
record = ("Ada", 25, "Engineering")
empty = ()

print(type(coordinates))
```

Use tuples for fixed groups of values, records, and values that should
not be structurally modified.

### 11.1 Creating tuples

``` python
numbers = (10, 20, 30)
empty = ()
```

Parentheses are often optional; commas create the tuple:

``` python
coordinates = 10, 20
```

### 11.2 Single-element tuple

A trailing comma is required:

``` python
single = (10,)
not_a_tuple = (10)

print(type(single))       # <class 'tuple'>
print(type(not_a_tuple))  # <class 'int'>
```

### 11.3 Tuple constructor

``` python
letters = tuple("Python")
values = tuple(range(5))
```

## 12. Tuple operations

Tuples support sequence operations such as indexing, slicing, iteration,
membership, concatenation, and repetition.

``` python
values = (10, 20, 30, 40)

print(values[0])
print(values[-1])
print(values[1:3])
print(20 in values)
print(values + (50, 60))
print(values * 2)
```

Tuples provide two commonly used methods:

``` python
values = (10, 20, 10, 30)

print(values.count(10))
print(values.index(20))
```

Tuples do not support item assignment, append, remove, or in-place
sorting.

## 13. Tuple packing and unpacking

### 13.1 Packing

Grouping multiple values into a tuple is called packing:

``` python
student = "Ada", 25, "Engineering"
```

### 13.2 Unpacking

Assign each tuple element to a corresponding variable:

``` python
name, age, department = student

print(name)
print(age)
print(department)
```

The number of variables must match the number of values unless starred
unpacking is used.

### 13.3 Extended unpacking

``` python
numbers = (10, 20, 30, 40, 50)

first, *middle, last = numbers

print(first)
print(middle)
print(last)
```

The starred target receives a list.

### 13.4 Swapping variables

``` python
a = 10
b = 20

a, b = b, a

print(a, b)
```

This uses tuple packing and unpacking semantics.

### 13.5 Unpacking in loops

``` python
students = [
    ("Ada", 95),
    ("Grace", 98),
    ("Linus", 90),
]

for name, score in students:
    print(name, score)
```

## 14. Tuple immutability: an important nuance

A tuple's element references cannot be reassigned, but a tuple can
contain a mutable object whose contents can change.

``` python
data = ([1, 2], "Python")

data[0].append(3)

print(data)
```

The tuple still refers to the same list object, but that list has
changed.

Therefore, "tuple is immutable" does not mean every object reachable
through it is immutable.

## 15. Tuples as dictionary keys

A tuple can be a dictionary key if all its elements are hashable:

``` python
locations = {
    (10, 20): "Point A",
    (30, 40): "Point B",
}

print(locations[(10, 20)])
```

A tuple containing a list is not hashable:

``` python
# invalid_key = ([1, 2], 3)
# mapping = {invalid_key: "value"}  # TypeError
```

------------------------------------------------------------------------

# Part 4 --- Sets

## 16. Introduction to sets

A **set** is a mutable collection of unique, hashable elements.

``` python
numbers = {10, 20, 30}
empty = set()

print(type(numbers))
print(type(empty))
```

Important:

``` python
not_a_set = {}
print(type(not_a_set))  # dict
```

Use `set()` to create an empty set. `{}` creates an empty dictionary.

### 16.1 Duplicate removal

``` python
values = [1, 2, 2, 3, 3, 3]
unique_values = set(values)

print(unique_values)
```

A set removes duplicates, but it does not promise to preserve the
original sequence order.

If order must be preserved while removing duplicates, a dictionary or an
explicit seen-set approach can be used:

``` python
values = [3, 1, 3, 2, 1]
unique_in_order = list(dict.fromkeys(values))

print(unique_in_order)
```

This works for hashable values.

## 17. Adding and removing set elements

### 17.1 `add()`

``` python
languages = {"Python", "Java"}
languages.add("Rust")
```

Adding an existing element does not create a duplicate.

### 17.2 `update()`

Adds elements from one or more iterables:

``` python
languages = {"Python"}
languages.update(["Java", "Rust"])
languages.update(("Go", "C"))

print(languages)
```

### 17.3 `remove()`

Removes an element or raises `KeyError` if it is absent:

``` python
languages = {"Python", "Java"}
languages.remove("Java")
```

### 17.4 `discard()`

Removes an element if present and does nothing if absent:

``` python
languages = {"Python", "Java"}
languages.discard("Go")
```

### 17.5 `pop()`

Removes and returns an arbitrary set element:

``` python
values = {10, 20, 30}
removed = values.pop()
```

Do not assume which element will be returned.

### 17.6 `clear()`

``` python
values = {1, 2, 3}
values.clear()
```

## 18. Set mathematical operations

Sets directly support common mathematical operations.

Let:

``` python
A = {1, 2, 3, 4}
B = {3, 4, 5, 6}
```

### 18.1 Union

Elements in A or B or both:

``` python
print(A | B)
print(A.union(B))
```

### 18.2 Intersection

Elements present in both:

``` python
print(A & B)
print(A.intersection(B))
```

### 18.3 Difference

Elements in A but not B:

``` python
print(A - B)
print(A.difference(B))
```

Difference is directional: `A - B` is not generally equal to `B - A`.

### 18.4 Symmetric difference

Elements in exactly one of the two sets:

``` python
print(A ^ B)
print(A.symmetric_difference(B))
```

### 18.5 Subset and superset

``` python
small = {1, 2}
large = {1, 2, 3, 4}

print(small <= large)  # Subset
print(large >= small)  # Superset
print(small < large)   # Proper subset
print(large > small)   # Proper superset
```

### 18.6 Disjoint sets

Sets are disjoint if they have no common elements:

``` python
A = {1, 2}
B = {3, 4}

print(A.isdisjoint(B))
```

## 19. Membership and set performance

``` python
allowed_roles = {"admin", "editor", "viewer"}

if "admin" in allowed_roles:
    print("Access role exists")
```

Set membership is O(1) on average under normal hashing assumptions, but
can degrade in pathological collision scenarios. Sets require hashable
elements.

For repeated membership checks against a large collection, converting a
list to a set can improve performance when the conversion cost is
amortized across enough lookups.

## 20. Frozen sets

A `frozenset` is an immutable set:

``` python
permissions = frozenset({"read", "write"})

print(permissions)
```

It supports set operations but not mutating methods. A frozenset is
hashable if its elements are hashable, so it can be used as a dictionary
key or set element.

``` python
roles = {
    frozenset({"read", "write"}): "editor",
    frozenset({"read"}): "viewer",
}
```

------------------------------------------------------------------------

# Part 5 --- Dictionaries

## 21. Introduction to dictionaries

A **dictionary** is a mutable mapping from unique, hashable keys to
values.

``` python
student = {
    "name": "Ada",
    "age": 25,
    "department": "Engineering",
}

print(type(student))
```

Dictionaries preserve insertion order. Updating an existing key does not
create a second entry.

### 21.1 Creating dictionaries

``` python
empty = {}
student = {"name": "Ada", "score": 95}

another = dict(name="Grace", score=98)
pairs = dict([("a", 1), ("b", 2)])
```

Dictionary keys must be hashable. Values can be any Python objects.

### 21.2 Dictionary from keys and values

``` python
keys = ["name", "age", "city"]
values = ["Ada", 25, "London"]

record = dict(zip(keys, values, strict=True))

print(record)
```

In Python 3.10+, `strict=True` detects mismatched iterable lengths.

## 22. Accessing dictionary values

### 22.1 Square-bracket access

``` python
student = {"name": "Ada", "score": 95}

print(student["name"])
```

A missing key raises `KeyError`.

### 22.2 `get()`

Returns a default when a key is absent:

``` python
print(student.get("name"))
print(student.get("city"))
print(student.get("city", "Unknown"))
```

`get()` does not insert a missing key.

### 22.3 Distinguish missing keys from stored `None`

``` python
data = {"result": None}

print(data.get("result"))  # None
print(data.get("missing")) # None
```

These results are ambiguous. Use membership when the distinction
matters:

``` python
if "result" in data:
    print("The key exists")
```

Or use a unique sentinel:

``` python
MISSING = object()
value = data.get("result", MISSING)

if value is MISSING:
    print("Missing")
else:
    print("Present:", value)
```

## 23. Adding and updating dictionary entries

### 23.1 Insert or replace

``` python
student = {"name": "Ada"}

student["score"] = 95
student["name"] = "Ada Lovelace"

print(student)
```

Assignment creates a new key or replaces the value for an existing key.

### 23.2 `update()`

``` python
student = {"name": "Ada", "score": 90}

student.update({"score": 95, "city": "London"})

print(student)
```

### 23.3 Dictionary union operator

Python 3.9+ supports `|` and `|=` for dictionaries:

``` python
defaults = {"theme": "dark", "language": "en"}
settings = {"language": "hi", "font_size": 14}

merged = defaults | settings

print(merged)
```

When keys overlap, the right-hand mapping's value wins. `|=` updates the
left-hand dictionary in place:

``` python
defaults |= settings
```

## 24. Removing dictionary entries

### 24.1 `pop()`

Removes a key and returns its value:

``` python
student = {"name": "Ada", "score": 95}

score = student.pop("score")
```

A default can prevent `KeyError`:

``` python
city = student.pop("city", "Unknown")
```

### 24.2 `popitem()`

Removes and returns the last inserted key-value pair:

``` python
student = {"name": "Ada", "score": 95}

item = student.popitem()
print(item)
```

### 24.3 `del`

``` python
student = {"name": "Ada", "score": 95}

del student["score"]
```

### 24.4 `clear()`

``` python
student.clear()
```

## 25. Dictionary views and iteration

Dictionaries provide dynamic views:

-   `keys()`: keys view.
-   `values()`: values view.
-   `items()`: key-value pairs view.

``` python
student = {"name": "Ada", "score": 95}

print(student.keys())
print(student.values())
print(student.items())
```

Views reflect changes to the underlying dictionary:

``` python
data = {"a": 1}
keys = data.keys()

data["b"] = 2

print(keys)
```

### 25.1 Iterate over keys

``` python
for key in student:
    print(key)
```

This is equivalent to iterating over `student.keys()`.

### 25.2 Iterate over values

``` python
for value in student.values():
    print(value)
```

### 25.3 Iterate over key-value pairs

``` python
for key, value in student.items():
    print(key, value)
```

### 25.4 Avoid changing dictionary size during iteration

Adding or removing keys while iterating over a dictionary can raise
`RuntimeError` or lead to incorrect logic. Iterate over a snapshot when
structural changes are needed:

``` python
data = {"a": 1, "b": 2, "c": 3}

for key in list(data):
    if data[key] % 2 != 0:
        del data[key]

print(data)
```

## 26. Dictionary methods

| Method | Purpose |
|---|---|
| `get(key, default)` | Retrieve a value safely |
| `keys()` | Dynamic view of keys |
| `values()` | Dynamic view of values |
| `items()` | Dynamic view of key-value pairs |
| `update(mapping)` | Insert or overwrite entries |
| `setdefault(key, default)` | Return existing value or insert default |
| `pop(key[, default])` | Remove key and return its value |
| `popitem()` | Remove last inserted pair |
| `clear()` | Remove all entries |
| `copy()` | Create a shallow copy |
| `fromkeys(iterable, value)` | Create a dictionary with specified keys |

### 26.1 `setdefault()`

``` python
student = {"name": "Ada"}

score = student.setdefault("score", 0)

print(score)
print(student)
```

If the key exists, its current value is returned. Otherwise, the default
is inserted and returned.

### 26.2 `fromkeys()` and mutable-value pitfalls

``` python
keys = ["a", "b", "c"]
data = dict.fromkeys(keys, 0)
```

Be careful when the default is mutable:

``` python
data = dict.fromkeys(["a", "b", "c"], [])

data["a"].append(1)

print(data)
```

All keys refer to the same list object. Use a comprehension to create
independent lists:

``` python
data = {key: [] for key in ["a", "b", "c"]}
```

------------------------------------------------------------------------

# Part 6 --- Hashability, Equality and Collection Semantics

## 27. What is hashability?

An object is **hashable** when it has a hash value that remains stable
during its lifetime and supports equality comparisons consistently.

Hashable objects can be used as dictionary keys and set elements.

Common examples:

| Object | Hashable? |
|---|---|
| `int` | Yes |
| `float` | Yes |
| `str` | Yes |
| `bytes` | Yes |
| `bool` | Yes |
| `None` | Yes |
| Tuple of hashable elements | Yes |
| Tuple containing a list | No |
| `list` | No |
| `dict` | No |
| `set` | No |
| `frozenset` of hashable elements | Yes |

### 27.1 Why mutable lists cannot be set elements

``` python
# values = {[1, 2], [3, 4]}  # TypeError: unhashable type: 'list'
```

A mutable list can change its value-based equality and therefore cannot
safely serve as a hash-table key.

### 27.2 Hash and equality contract

If two objects compare equal, they must have equal hash values:

``` python
print(hash(10) == hash(10))
print(hash("Python") == hash("Python"))
```

Different objects can have the same hash. A hash collision does not
imply equality; the collection uses equality checks to distinguish keys.

Do not depend on specific hash numbers across program runs. Hash
randomization can make some hash values vary between processes.

### 27.3 Booleans and integers as keys

In Python, `True == 1` and `False == 0`, and their hashes are equal.
Therefore they address the same dictionary key:

``` python
data = {True: "yes"}
data[1] = "one"

print(data)
print(data[True])
```

This behavior is important when designing keys and validating types.

### 27.4 Custom hashable objects

Custom objects can define `__eq__()` and `__hash__()`. If equality is
value-based, the hash must be consistent with that equality. Mutable
objects whose equality-relevant state changes should generally not be
hashable.

For many record-like types, frozen dataclasses can be useful:

``` python
from dataclasses import dataclass


@dataclass(frozen=True)
class Point:
    x: int
    y: int


point = Point(10, 20)
locations = {point: "Entrance"}

print(locations[point])
```

------------------------------------------------------------------------

# Part 7 --- Comprehensions

## 28. What is a comprehension?

A comprehension is a concise syntax for constructing a collection from
an iterable, optionally filtering or transforming its elements.

Python provides:

-   List comprehensions.
-   Set comprehensions.
-   Dictionary comprehensions.
-   Generator expressions (which produce values lazily rather than
    building a collection immediately).

Comprehensions are useful when the transformation is clear. Prefer an
ordinary loop when the logic is complex, has multiple side effects, or
becomes difficult to read.

## 29. List comprehensions

General form:

``` python
[expression for item in iterable]
```

Example:

``` python
squares = [number ** 2 for number in range(1, 6)]

print(squares)
```

Equivalent loop:

``` python
squares = []

for number in range(1, 6):
    squares.append(number ** 2)
```

### 29.1 Filtering with `if`

``` python
even_numbers = [
    number
    for number in range(1, 11)
    if number % 2 == 0
]

print(even_numbers)
```

The `if` clause filters elements; it does not choose an alternative
output value.

### 29.2 Conditional expressions

``` python
labels = [
    "even" if number % 2 == 0 else "odd"
    for number in range(1, 6)
]

print(labels)
```

The conditional expression selects the value for each element.

### 29.3 Transform and filter

``` python
squares_of_even = [
    number ** 2
    for number in range(1, 11)
    if number % 2 == 0
]
```

### 29.4 Nested loops

``` python
pairs = [
    (x, y)
    for x in [1, 2, 3]
    for y in ["a", "b"]
]

print(pairs)
```

The order of `for` clauses matches the nesting order of equivalent
loops.

### 29.5 Flatten a nested list

``` python
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9],
]

flat = [value for row in matrix for value in row]

print(flat)
```

### 29.6 Multiple conditions

``` python
numbers = [
    number
    for number in range(1, 31)
    if number % 2 == 0
    if number % 3 == 0
]

print(numbers)
```

Multiple `if` clauses act as successive filters.

### 29.7 Comprehension readability

Avoid deeply nested comprehensions with several conditions and
transformations. A normal loop with named intermediate variables is
often clearer.

------------------------------------------------------------------------

## 30. Set comprehensions

General form:

``` python
{expression for item in iterable}
```

Example:

``` python
squares = {number ** 2 for number in range(1, 6)}

print(squares)
```

Duplicates are automatically removed.

Filter values:

``` python
unique_lengths = {
    len(word)
    for word in ["Python", "Java", "Rust", "Go"]
}

print(unique_lengths)
```

A set comprehension is useful when uniqueness is part of the
requirement.

------------------------------------------------------------------------

## 31. Dictionary comprehensions

General form:

``` python
{key_expression: value_expression for item in iterable}
```

Example:

``` python
squares = {
    number: number ** 2
    for number in range(1, 6)
}

print(squares)
```

### 31.1 Filtering dictionary entries

``` python
scores = {
    "Ada": 95,
    "Grace": 98,
    "Linus": 90,
}

passed = {
    name: score
    for name, score in scores.items()
    if score >= 95
}

print(passed)
```

### 31.2 Transform keys and values

``` python
prices = {"apple": 100, "banana": 40}

discounted = {
    product.upper(): price * 0.9
    for product, price in prices.items()
}

print(discounted)
```

### 31.3 Invert a dictionary

``` python
original = {"a": 1, "b": 2, "c": 3}

inverted = {
    value: key
    for key, value in original.items()
}

print(inverted)
```

This is safe only when values are unique and hashable. If multiple keys
share a value, later entries overwrite earlier ones.

### 31.4 Group values

``` python
words = ["apple", "ant", "banana", "berry", "cherry"]

grouped = {}

for word in words:
    first_letter = word[0]
    grouped.setdefault(first_letter, []).append(word)

print(grouped)
```

For more complex grouping, `collections.defaultdict` can be clearer.

------------------------------------------------------------------------

## 32. Generator expressions

A generator expression resembles a list comprehension but uses
parentheses:

``` python
squares = (number ** 2 for number in range(1, 6))

print(next(squares))
print(list(squares))
```

A generator expression produces values lazily. It does not construct the
complete result list at creation time.

Compare:

``` python
list_values = [number ** 2 for number in range(1_000_000)]
generator_values = (number ** 2 for number in range(1_000_000))
```

The list stores all computed results. The generator computes values as
they are requested.

Generators are useful for large streams and pipelines, but they are
one-pass iterators: once exhausted, they do not automatically restart.

### 32.1 Use generators with aggregation functions

``` python
numbers = range(1, 1_000_001)

total = sum(number * number for number in numbers)
print(total)
```

This avoids building an intermediate list of one million squares.

------------------------------------------------------------------------

# Part 8 --- Collection Patterns and Advanced Techniques

## 33. Unpacking collections

### 33.1 Unpack a list

``` python
values = [10, 20, 30]

first, second, third = values
```

### 33.2 Starred unpacking

``` python
values = [10, 20, 30, 40, 50]

first, *middle, last = values
```

The starred variable receives a new list.

### 33.3 Merge iterables with unpacking

``` python
first = [1, 2]
second = [3, 4]

combined = [*first, *second]
print(combined)
```

### 33.4 Dictionary unpacking

``` python
defaults = {"theme": "dark", "language": "en"}
overrides = {"language": "hi", "font_size": 14}

settings = {**defaults, **overrides}
print(settings)
```

Later entries overwrite earlier entries with the same key.

## 34. Sorting dictionaries

Dictionaries preserve insertion order, but sorting produces a separate
ordered representation.

Sort keys:

``` python
scores = {"Grace": 98, "Ada": 95, "Linus": 90}

for name in sorted(scores):
    print(name, scores[name])
```

Sort by values:

``` python
for name, score in sorted(
    scores.items(),
    key=lambda item: item[1],
    reverse=True
):
    print(name, score)
```

Create a new dictionary in sorted iteration order:

``` python
sorted_scores = dict(
    sorted(scores.items(), key=lambda item: item[1])
)
```

The dictionary's insertion order now reflects the sorted item sequence.

## 35. Counting with `Counter`

`collections.Counter` is a dictionary subclass designed for counting
hashable values.

``` python
from collections import Counter

words = ["python", "java", "python", "rust", "python", "java"]

counts = Counter(words)

print(counts)
print(counts["python"])
print(counts.most_common(2))
```

A missing key returns zero when accessed with subscription on a Counter.

Counter supports useful arithmetic and multiset-style operations:

``` python
first = Counter(a=3, b=1)
second = Counter(a=1, b=2)

print(first + second)
print(first - second)
print(first & second)
print(first | second)
```

Subtraction omits zero and negative counts in the resulting Counter.

## 36. Grouping with `defaultdict`

`collections.defaultdict` creates a default value for a missing key
using a factory.

``` python
from collections import defaultdict

groups = defaultdict(list)

records = [
    ("engineering", "Ada"),
    ("design", "Grace"),
    ("engineering", "Linus"),
]

for department, name in records:
    groups[department].append(name)

print(dict(groups))
```

Common factories include `list`, `set`, and `int`.

## 37. Queues and stacks with `deque`

A list is efficient for appending and popping at the end, but removing
from the front is O(n). For queues, use `collections.deque`.

``` python
from collections import deque

queue = deque()

queue.append("task-1")
queue.append("task-2")

print(queue.popleft())
print(queue)
```

A deque also supports efficient operations at both ends:

``` python
items = deque([2, 3])

items.appendleft(1)
items.append(4)

print(items)
```

For a simple stack, list `append()` and `pop()` are usually suitable.

## 38. Read-only dictionary views

`types.MappingProxyType` provides a read-only dynamic view of a mapping:

``` python
from types import MappingProxyType

configuration = {"host": "localhost", "port": 8000}
readonly = MappingProxyType(configuration)

print(readonly["host"])

# readonly["port"] = 9000  # TypeError
```

The proxy prevents modification through that view, but it reflects
changes made to the underlying dictionary. It is not a deep immutable
snapshot.

------------------------------------------------------------------------

# Part 9 --- Complexity and Performance

## 39. Common operation complexity

The following are typical average-case or amortized costs for CPython's
built-in collections. Exact performance depends on implementation,
workload, and object behavior.

### 39.1 List complexity

| Operation | Typical time |
|---|---|
| Index access `items[i]` | O(1) |
| Update by index | O(1) |
| Append at end | O(1) amortized |
| Pop from end | O(1) |
| Insert at front or middle | O(n) |
| Pop from front or middle | O(n) |
| Membership `x in list` | O(n) |
| Search with `index()` | O(n) |
| Count occurrences | O(n) |
| Copy a list | O(n) |
| Sort | O(n log n) worst case |

### 39.2 Set complexity

| Operation | Typical average time |
|---|---|
| Membership | O(1) |
| Add | O(1) |
| Remove / discard | O(1) |
| Copy | O(n) |
| Union | Depends on input sizes |
| Intersection | Depends on input sizes |
| Difference | Depends on input sizes |

Hash collisions and expensive hashing/equality can affect performance.

### 39.3 Dictionary complexity

| Operation | Typical average time |
|---|---|
| Lookup by key | O(1) |
| Insert or update | O(1) |
| Delete by key | O(1) |
| Membership by key | O(1) |
| Iterate over entries | O(n) |
| Copy | O(n) |

These are average-case expectations, not unconditional worst-case
guarantees.

### 39.4 Tuple complexity

Tuple indexing is O(1). Membership and searching are O(n). Concatenation
creates a new tuple and takes time proportional to the resulting size.

## 40. Choosing performance-appropriate structures

Bad for repeated membership checks:

``` python
allowed_users = ["ada", "grace", "linus"]

if username in allowed_users:
    print("Allowed")
```

For many lookups, a set may be better:

``` python
allowed_users = {"ada", "grace", "linus"}

if username in allowed_users:
    print("Allowed")
```

Bad queue implementation for large workloads:

``` python
queue = [1, 2, 3]
first = queue.pop(0)
```

Prefer:

``` python
from collections import deque

queue = deque([1, 2, 3])
first = queue.popleft()
```

Do not optimize prematurely. Choose structures based first on
correctness and semantics, then measure performance with representative
data.

------------------------------------------------------------------------

# Part 10 --- Common Mistakes and Debugging

## 41. Common collection mistakes

### Mistake 1: Confusing `append()` and `extend()`

``` python
values = [1, 2]
values.append([3, 4])
print(values)  # [1, 2, [3, 4]]
```

Use `extend()` when the elements should be added individually.

### Mistake 2: Assigning the result of `sort()`

``` python
values = [3, 1, 2]
result = values.sort()

print(result)  # None
```

Use `sort()` for in-place sorting or `sorted()` for a new list.

### Mistake 3: Assuming assignment copies a list

``` python
a = [1, 2]
b = a
b.append(3)

print(a)
```

Use `.copy()` or `copy.deepcopy()` when the required copy semantics call
for them.

### Mistake 4: Using `{}` for an empty set

``` python
empty_dict = {}
empty_set = set()
```

### Mistake 5: Using a mutable object as a set element or dictionary key

Lists, dictionaries, and sets are unhashable. Use an immutable, hashable
representation where appropriate.

### Mistake 6: Modifying a collection during iteration

Use a filtered copy, a snapshot of keys, or build a new collection.

### Mistake 7: Assuming sets preserve insertion order

Sets do not provide a positional ordering contract. Use a list or
dictionary when order matters.

### Mistake 8: Using a mutable dictionary default

``` python
# Incorrect for independent values:
# data = dict.fromkeys(["a", "b"], [])

# Correct:
data = {key: [] for key in ["a", "b"]}
```

### Mistake 9: Using `is` instead of `==`

Use `==` for value equality and `is` for identity.

### Mistake 10: Assuming a tuple makes nested objects immutable

A tuple can contain mutable lists or dictionaries. The nested objects
can still change.

### Mistake 11: Ignoring `zip()` truncation

Default `zip()` stops at the shortest iterable. Use `strict=True` when
lengths must match.

### Mistake 12: Writing unreadable comprehensions

A comprehension should make transformation and filtering easier to
understand. Use a normal loop for complex logic.

------------------------------------------------------------------------

# Practical Labs

Complete the labs in order. For each one, implement the requirements,
test edge cases, and explain why the chosen collection type is
appropriate.

## Lab 1 --- Student marks manager

**Requirements**

-   Store student names and marks in a dictionary.
-   Add or update a student's marks.
-   Display all students.
-   Find the highest and lowest marks.
-   Calculate the class average.
-   Handle an empty collection.

``` python
students = {
    "Ada": 95,
    "Grace": 98,
    "Linus": 90,
}


def display_students(records):
    for name, marks in records.items():
        print(f"{name}: {marks}")


def class_statistics(records):
    if not records:
        return None

    marks = list(records.values())

    return {
        "highest": max(marks),
        "lowest": min(marks),
        "average": sum(marks) / len(marks),
    }


students["Alan"] = 96
display_students(students)
print(class_statistics(students))
```

**Challenges**

1.  Reject marks outside a defined range.
2.  Display students in descending score order.
3.  Display all students tied for the highest score.
4.  Persist the records as JSON.

## Lab 2 --- Remove duplicates while preserving order

**Requirements**

-   Accept a list.
-   Return a new list.
-   Keep only the first occurrence of each hashable value.
-   Preserve original order.

``` python
def unique_preserving_order(values):
    seen = set()
    result = []

    for value in values:
        if value not in seen:
            seen.add(value)
            result.append(value)

    return result


print(unique_preserving_order([3, 1, 3, 2, 1, 4]))
```

**Challenge:** Explain why this implementation requires hashable
elements. Design an alternative for unhashable values if needed.

## Lab 3 --- Word frequency counter

``` python
from collections import Counter
import re


def word_frequency(text):
    words = re.findall(r"\b\w+\b", text.casefold())
    return Counter(words)


text = "Python is powerful. Python is readable. Python is popular."
counts = word_frequency(text)

print(counts)
print(counts.most_common(3))
```

**Challenges**

1.  Ignore punctuation.
2.  Define how Unicode words are handled.
3.  Exclude stop words.
4.  Analyze a UTF-8 text file line by line.

## Lab 4 --- Matrix operations with nested lists

**Requirements**

-   Create a matrix from rows.
-   Display it neatly.
-   Calculate row sums and column sums.
-   Transpose a rectangular matrix.
-   Validate that all rows have equal length.

``` python
def row_sums(matrix):
    return [sum(row) for row in matrix]


def column_sums(matrix):
    if not matrix:
        return []

    columns = len(matrix[0])

    if any(len(row) != columns for row in matrix):
        raise ValueError("Matrix must be rectangular")

    return [
        sum(matrix[row][column] for row in range(len(matrix)))
        for column in range(columns)
    ]


def transpose(matrix):
    if not matrix:
        return []

    columns = len(matrix[0])

    if any(len(row) != columns for row in matrix):
        raise ValueError("Matrix must be rectangular")

    return [list(column) for column in zip(*matrix, strict=True)]


matrix = [
    [1, 2, 3],
    [4, 5, 6],
]

print(row_sums(matrix))
print(column_sums(matrix))
print(transpose(matrix))
```

**Challenge:** Implement matrix addition and multiplication with
dimension validation.

## Lab 5 --- Set-based course enrollment system

**Requirements**

Represent each course's enrolled students as a set.

``` python
python_students = {"Ada", "Grace", "Linus", "Alan"}
java_students = {"Grace", "Alan", "Dennis"}

print("Both courses:", python_students & java_students)
print("At least one:", python_students | java_students)
print("Only Python:", python_students - java_students)
print("Exactly one:", python_students ^ java_students)
```

**Challenges**

1.  Find students enrolled in all courses.
2.  Find students enrolled in exactly one course.
3.  Add and remove enrollment.
4.  Determine whether one course's enrollment is a subset of another.

## Lab 6 --- Inventory management with dictionaries

**Requirements**

-   Store product name to quantity.
-   Add stock.
-   Sell stock only when sufficient quantity exists.
-   Remove discontinued products.
-   Display low-stock products.

``` python
inventory = {
    "keyboard": 15,
    "mouse": 25,
    "monitor": 8,
}


def add_stock(stock, product, quantity):
    if quantity <= 0:
        raise ValueError("Quantity must be positive")

    stock[product] = stock.get(product, 0) + quantity


def sell_stock(stock, product, quantity):
    if quantity <= 0:
        raise ValueError("Quantity must be positive")

    if product not in stock:
        raise KeyError("Unknown product")

    if stock[product] < quantity:
        raise ValueError("Insufficient stock")

    stock[product] -= quantity


def low_stock(stock, threshold):
    return {
        product: quantity
        for product, quantity in stock.items()
        if quantity < threshold
    }


add_stock(inventory, "keyboard", 10)
sell_stock(inventory, "mouse", 5)

print(inventory)
print(low_stock(inventory, 10))
```

**Challenges**

1.  Add product prices.
2.  Calculate total inventory value.
3.  Record stock movements.
4.  Prevent negative stock.
5.  Add automated tests.

## Lab 7 --- Comprehension practice

Create each result using the appropriate comprehension:

1.  Squares from 1 to 20.
2.  Even numbers from 1 to 100.
3.  Words longer than five characters.
4.  Uppercase versions of a list of names.
5.  A set of unique word lengths.
6.  A dictionary mapping numbers to cubes.
7.  A dictionary of students who scored at least 90.
8.  A flattened two-dimensional list.
9.  A dictionary mapping each word to its length.
10. A set of common characters across two strings.

Example:

``` python
numbers = range(1, 21)

squares = [number ** 2 for number in numbers]
evens = [number for number in numbers if number % 2 == 0]
cubes = {number: number ** 3 for number in numbers}

print(squares)
print(evens)
print(cubes)
```

## Lab 8 --- Employee directory

Represent each employee as a dictionary and store employees in a list.

``` python
employees = [
    {"id": 101, "name": "Ada", "department": "Engineering", "salary": 90000},
    {"id": 102, "name": "Grace", "department": "Research", "salary": 95000},
    {"id": 103, "name": "Linus", "department": "Engineering", "salary": 85000},
]
```

Implement functions to:

-   Find an employee by ID.
-   Filter by department.
-   Sort by salary.
-   Calculate average salary.
-   Find the highest-paid employee.
-   Update an employee's salary.
-   Reject duplicate employee IDs.

**Design challenge:** Explain when a dictionary keyed by employee ID
would be better than a list of dictionaries.

## Lab 9 --- Shopping cart

Use a dictionary to map product names to quantities and another mapping
for prices.

Requirements:

-   Add an item.
-   Increase or decrease quantity.
-   Remove an item.
-   Calculate subtotal.
-   Apply a percentage discount.
-   Print an invoice using f-string formatting.
-   Reject negative quantities and unknown products.

## Lab 10 --- Group records with `defaultdict`

``` python
from collections import defaultdict

records = [
    ("Engineering", "Ada"),
    ("Design", "Grace"),
    ("Engineering", "Linus"),
    ("Research", "Alan"),
    ("Design", "Margaret"),
]

groups = defaultdict(list)

for department, employee in records:
    groups[department].append(employee)

print(dict(groups))
```

**Challenges**

1.  Group products by category.
2.  Group words by their first letter.
3.  Count records per group.
4.  Sort each group's values.

## Lab 11 --- Queue and stack simulator

Implement:

-   A stack using a list.
-   A FIFO queue using `collections.deque`.
-   Push/enqueue.
-   Pop/dequeue.
-   Peek at the next item.
-   Empty-structure handling.

``` python
from collections import deque

stack = []
queue = deque()

stack.append("task-A")
stack.append("task-B")

queue.append("request-A")
queue.append("request-B")

print("Stack:", stack.pop())
print("Queue:", queue.popleft())
```

Explain why removing the first element of a large list is less efficient
than `deque.popleft()`.

## Lab 12 --- Mini project: command-line collection manager

Build a menu-driven application with these modules:

1.  List manager.
2.  Tuple record viewer.
3.  Set operations calculator.
4.  Dictionary manager.
5.  Comprehension playground.
6.  Student or employee directory.
7.  Inventory manager.
8.  Exit.

**Requirements**

-   Separate each feature into functions.
-   Validate user input.
-   Handle empty collections.
-   Avoid accidental aliasing.
-   Use shallow or deep copies only when justified.
-   Use comprehensions where they improve clarity.
-   Use `Counter`, `defaultdict`, or `deque` where appropriate.
-   Add automated tests for core operations.
-   Document the complexity of important operations.

Suggested structure:

``` text
collection_manager/
├── main.py
├── list_tools.py
├── tuple_tools.py
├── set_tools.py
├── dictionary_tools.py
├── reports.py
├── inventory.py
└── tests/
    ├── test_lists.py
    ├── test_sets.py
    └── test_dictionaries.py
```

------------------------------------------------------------------------

# Advanced Practice and Assessment

## A. Conceptual questions

1.  What is a collection in Python?
2.  Compare list, tuple, set, and dictionary.
3.  Which collection types are mutable?
4.  Why are lists called sequences?
5.  What is the difference between `append()` and `extend()`?
6.  Compare `remove()` and `pop()`.
7.  Compare `sort()` and `sorted()`.
8.  Why does `list.sort()` return `None`?
9.  What is list slicing?
10. Explain slice assignment.
11. What is aliasing?
12. Compare `==` and `is`.
13. Explain shallow copy and deep copy.
14. Why does `[[0] * 3] * 3` create shared rows?
15. What is tuple packing?
16. Why does a one-element tuple require a comma?
17. Can a tuple contain a mutable object?
18. Under what conditions can a tuple be a dictionary key?
19. Why does `{}` create a dictionary rather than a set?
20. Compare `remove()` and `discard()` for sets.
21. Explain union, intersection, difference, and symmetric difference.
22. What is a `frozenset`?
23. What does hashable mean?
24. Why must dictionary keys be hashable?
25. Explain the relationship between `__eq__()` and `__hash__()`.
26. Why can `True` and `1` address the same dictionary key?
27. What is the difference between dictionary keys, values, and items
    views?
28. Compare `get()` and square-bracket dictionary access.
29. What does `setdefault()` do?
30. Why can `dict.fromkeys(keys, [])` be dangerous?
31. What is a list comprehension?
32. Compare a comprehension filter with a conditional expression.
33. Explain nested comprehensions.
34. What is a set comprehension?
35. What is a dictionary comprehension?
36. Compare a list comprehension and a generator expression.
37. Why are generators useful for large data streams?
38. When should you use `Counter`?
39. When should you use `defaultdict`?
40. Why is `deque` useful for queues?
41. Explain average-case membership complexity for sets and
    dictionaries.
42. Why is front insertion in a list O(n)?
43. What does stable sorting mean?
44. Why should a collection not be structurally modified during
    iteration?
45. When should a comprehension be replaced with an ordinary loop?

## B. Predict the output

**1.**

``` python
values = [10, 20, 30]
values.append([40, 50])
print(values)
```

**2.**

``` python
values = [10, 20]
values.extend([30, 40])
print(values)
```

**3.**

``` python
values = [1, 2, 3, 4]
print(values[::-1])
print(values[1:3])
```

**4.**

``` python
values = [3, 1, 2]
result = values.sort()
print(values)
print(result)
```

**5.**

``` python
first = [1, 2]
second = first
second.append(3)
print(first)
```

**6.**

``` python
first = [[1], [2]]
second = first.copy()
second[0].append(99)
print(first)
```

**7.**

``` python
single = (10,)
print(type(single))
```

**8.**

``` python
values = {1, 2, 2, 3}
values.add(3)
print(values)
```

**9.**

``` python
A = {1, 2, 3}
B = {3, 4}
print(A | B)
print(A & B)
print(A - B)
print(A ^ B)
```

**10.**

``` python
data = {"a": 1}
print(data.get("b", 0))
print("b" in data)
```

**11.**

``` python
data = {True: "yes"}
data[1] = "one"
print(len(data))
print(data[True])
```

**12.**

``` python
squares = [number ** 2 for number in range(5) if number % 2 == 0]
print(squares)
```

**13.**

``` python
values = [1, 2, 3]
generator = (value * 2 for value in values)

print(next(generator))
print(list(generator))
```

**14.**

``` python
data = dict.fromkeys(["x", "y"], [])
data["x"].append(10)
print(data)
```

## C. Find and fix the bug

1.  A program uses `append()` when it intends to append each element of
    an iterable.
2.  A program assigns the return value of `sort()` back to the list
    variable.
3.  A program assumes `b = a` creates an independent list.
4.  A program uses a shallow copy but expects nested lists to be
    independent.
5.  A matrix is created using repeated references to one inner list.
6.  A program uses `{}` when it needs an empty set.
7.  A program uses a list as a set element.
8.  A program assumes `set.pop()` removes the smallest value.
9.  A dictionary lookup raises `KeyError` for optional keys.
10. A dictionary is modified structurally during iteration.
11. A program uses a mutable list as the shared default in
    `dict.fromkeys()`.
12. A comprehension performs complex side effects and is difficult to
    read.
13. A program assumes `zip()` rejects different input lengths by
    default.
14. A queue uses `list.pop(0)` for a large workload.
15. A program uses `is` to compare two separately created lists by
    value.

## D. Programming challenges

1.  Find the second-largest distinct number in a list.
2.  Rotate a list left and right by `k` positions.
3.  Merge two sorted lists.
4.  Find common elements between two lists while preserving the first
    list's order.
5.  Remove duplicates while preserving order.
6.  Find all pairs whose sum equals a target.
7.  Split a list into chunks of a given size.
8.  Flatten a nested list by one level.
9.  Transpose a rectangular matrix.
10. Find row and column sums of a matrix.
11. Create a frequency table using a dictionary.
12. Group words by their first letter.
13. Invert a dictionary while handling duplicate values.
14. Merge dictionaries with a defined conflict policy.
15. Find the top `k` most frequent values.
16. Compare two sets and report all four major set operations.
17. Determine whether a list contains duplicate values.
18. Implement a stack with a list.
19. Implement a queue with a deque.
20. Build a shopping cart using dictionaries.
21. Build a student gradebook.
22. Build an inventory manager.
23. Convert a list of records into a dictionary keyed by ID.
24. Create a dictionary comprehension that filters and transforms
    records.
25. Use a generator expression to calculate a large aggregate without an
    intermediate list.
26. Design a collection-based cache with a documented eviction policy.
27. Build a department-wise employee report using `defaultdict`.
28. Implement a multiset comparison using `Counter`.
29. Write tests for aliasing and nested mutable values.
30. Benchmark list membership against set membership for representative
    data.

------------------------------------------------------------------------

## Knowledge checkpoint

-   [ ] Explain the differences between lists, tuples, sets, and
    dictionaries.
-   [ ] Create and manipulate lists.
-   [ ] Use indexing, slicing, and slice assignment.
-   [ ] Apply list methods correctly.
-   [ ] Sort in place and create sorted copies.
-   [ ] Explain aliasing, shallow copying, and deep copying.
-   [ ] Avoid nested-list shared-reference bugs.
-   [ ] Iterate with `enumerate()` and `zip()`.
-   [ ] Create tuples and unpack values.
-   [ ] Explain tuple immutability and nested mutability.
-   [ ] Perform set operations.
-   [ ] Use `frozenset`.
-   [ ] Create, update, access, and delete dictionary entries.
-   [ ] Work with dictionary views and methods.
-   [ ] Explain hashability and the equality/hash contract.
-   [ ] Write list, set, and dictionary comprehensions.
-   [ ] Use generator expressions appropriately.
-   [ ] Apply `Counter`, `defaultdict`, and `deque`.
-   [ ] Analyze common collection complexities.
-   [ ] Complete the collection manager mini project.

## Chapter summary

Python's core collections provide different data models. Lists and
tuples are ordered sequences; lists are mutable while tuples are
immutable. Sets store unique hashable values and support mathematical
set operations. Dictionaries map unique hashable keys to values and
preserve insertion order.

Understanding references is essential. Assignment creates another
reference, not a copy. Shallow copies duplicate only the outer
container, while deep copies recursively copy nested structures where
supported. Nested mutable objects can therefore create subtle aliasing
bugs.

Hashability explains why immutable values such as strings and suitable
tuples can be dictionary keys or set elements, while lists and
dictionaries cannot. Equality and hashing must obey a consistent
contract.

Comprehensions provide concise collection construction, while generator
expressions produce values lazily. Specialized standard-library tools
such as `Counter`, `defaultdict`, and `deque` solve common counting,
grouping, and queue problems efficiently.

Choose a collection based on the required semantics and access patterns.
Understand its complexity, avoid mutation during unsafe iteration, and
prioritize clear, correct data modeling over clever syntax.

------------------------------------------------------------------------

## Further reading and official references

-   Python Tutorial --- Data Structures:
    https://docs.python.org/3/tutorial/datastructures.html
-   Python Standard Library --- Built-in Types:
    https://docs.python.org/3/library/stdtypes.html
-   Python Standard Library --- List methods:
    https://docs.python.org/3/tutorial/datastructures.html
-   Python Standard Library --- `collections`:
    https://docs.python.org/3/library/collections.html
-   Python Standard Library --- `copy`:
    https://docs.python.org/3/library/copy.html
-   Python Standard Library --- `itertools`:
    https://docs.python.org/3/library/itertools.html
-   Python Standard Library --- `types.MappingProxyType`:
    https://docs.python.org/3/library/types.html#types.MappingProxyType
-   Python Data Model --- `__hash__`:
    https://docs.python.org/3/reference/datamodel.html#object.\_\_hash\_\_
-   Python Language Reference --- Displays for lists, sets and
    dictionaries:
    https://docs.python.org/3/reference/expressions.html#displays-for-lists-sets-and-dictionaries
