# Chapter 13 — Object-Oriented Programming and Data Modeling

------------------------------------------------------------------------

## Chapter learning objectives

After completing this chapter, you will be able to:

1.  Explain the object-oriented programming (OOP) paradigm and its
    trade-offs.
2.  Distinguish classes, objects, instances, attributes, and methods.
3.  Understand instance creation, initialization, and object lifecycle.
4.  Use instance, class, and static methods appropriately.
5.  Model state and behavior with encapsulation and properties.
6.  Understand abstraction, inheritance, polymorphism, and composition.
7.  Choose between inheritance and composition based on relationships
    and responsibilities.
8.  Use `super()` and understand Python’s method resolution order (MRO).
9.  Implement special methods and Python’s data model.
10. Understand equality, identity, hashing, and object representation.
11. Use `dataclasses` for structured data models.
12. Design immutable objects and understand shallow versus deep
    immutability.
13. Use abstract base classes and structural protocols.
14. Model domain concepts with value objects and entities.
15. Avoid common OOP design mistakes and unnecessary complexity.
16. Test, document, and evolve object-oriented systems.

------------------------------------------------------------------------

## 1. What is object-oriented programming?

Object-oriented programming is a programming paradigm in which software
is organized around objects that combine **state** and **behavior**.

- **State** is represented by data stored in attributes.
- **Behavior** is represented by methods that operate on that data.
- **Objects** are runtime instances created from classes.
- **Classes** define the structure and behavior shared by their
  instances.

Consider an inventory product:

``` python
class Product:
    def __init__(self, name, price):
        self.name = name
        self.price = price

    def apply_discount(self, percentage):
        self.price *= 1 - percentage / 100


keyboard = Product("Mechanical Keyboard", 2500)
keyboard.apply_discount(10)

print(keyboard.price)  # 2250.0
```

The object stores product data and exposes an operation that changes its
state.

### 1.1 Procedural versus object-oriented organization

A procedural design may keep data and operations separate:

``` python
product = {"name": "Keyboard", "price": 2500}


def apply_discount(product, percentage):
    product["price"] *= 1 - percentage / 100
```

An object-oriented design groups related state and behavior:

``` python
class Product:
    def __init__(self, name, price):
        self.name = name
        self.price = price

    def apply_discount(self, percentage):
        self.price *= 1 - percentage / 100
```

Neither style is universally superior. Small transformations and scripts
may be clearer as functions. OOP becomes useful when a system has
meaningful entities, state transitions, interchangeable implementations,
or collaborating components.

### 1.2 When OOP is useful

OOP can help when:

- Several operations act on the same state.
- The system models domain entities with identity and lifecycle.
- Different implementations share a common interface.
- State transitions need to be controlled.
- Components collaborate through explicit responsibilities.
- A codebase benefits from substitutable abstractions.

Avoid introducing classes merely to wrap one function or one value
without a meaningful modeling benefit.

------------------------------------------------------------------------

## 2. Classes and objects

A **class** is a user-defined type. An **object** is an instance of a
type.

``` python
class Student:
    pass


student_a = Student()
student_b = Student()

print(type(student_a))
print(isinstance(student_a, Student))
print(student_a is student_b)
```

`student_a` and `student_b` are distinct objects created from the same
class.

### 2.1 Class definition

A class statement creates a class object and executes its body in a new
namespace.

``` python
class Employee:
    department = "Engineering"

    def introduce(self):
        return "I am an employee"
```

The class object is itself a runtime object:

``` python
print(type(Employee))
print(Employee.__name__)
print(Employee.__module__)
```

### 2.2 Instantiation

Calling a class creates an instance:

``` python
employee = Employee()
```

At a high level, Python’s instance-creation process involves `__new__()`
creating the instance and `__init__()` initializing it. Most application
classes customize `__init__()` and do not need to override `__new__()`.

### 2.3 Instance attributes

Attributes attached to an individual object are instance attributes.

``` python
class Student:
    def __init__(self, name, score):
        self.name = name
        self.score = score


first = Student("Asha", 92)
second = Student("Ravi", 85)

print(first.name)
print(second.name)
```

Each instance stores its own `name` and `score`.

### 2.4 Class attributes

Attributes defined in the class body are class attributes.

``` python
class Employee:
    company = "Northstar Systems"

    def __init__(self, name):
        self.name = name


a = Employee("Asha")
b = Employee("Ravi")

print(a.company)
print(b.company)
print(Employee.company)
```

The instances can access the class attribute through attribute lookup,
but the value is defined on the class.

### 2.5 Class attribute shadowing

Assigning an attribute through an instance normally creates or updates
an instance attribute:

``` python
a.company = "Independent"

print(a.company)        # Independent
print(b.company)        # Northstar Systems
print(Employee.company) # Northstar Systems
```

The instance attribute shadows the class attribute during lookup. It
does not change the class-level value.

### 2.6 Mutable class-attribute trap

Do not use a mutable class attribute when each instance needs
independent mutable state.

Incorrect:

``` python
class Team:
    members = []

    def add_member(self, name):
        self.members.append(name)


team_a = Team()
team_b = Team()

team_a.add_member("Asha")
print(team_b.members)  # Also contains Asha
```

Both instances access the same list.

Correct:

``` python
class Team:
    def __init__(self):
        self.members = []

    def add_member(self, name):
        self.members.append(name)
```

Use class attributes for genuinely shared configuration or metadata, not
per-instance collections.

------------------------------------------------------------------------

## 3. The `self` parameter

`self` refers to the instance on which an instance method is called.
It is a conventional parameter name, not a reserved keyword.

``` python
class Counter:
    def __init__(self):
        self.value = 0

    def increment(self):
        self.value += 1


counter = Counter()
counter.increment()
```

The call:

``` python
counter.increment()
```

is conceptually similar to:

``` python
Counter.increment(counter)
```

Python binds the instance as the first argument when an ordinary
function is accessed through an instance.

### 3.1 Why `self` is explicit

Python makes the instance parameter visible in the method definition.
This helps make object state access explicit and distinguishes instance
methods from static methods.

### 3.2 `self` is not the class

Inside an instance method:

``` python
class Example:
    def show(self):
        print(self)
        print(type(self))
```

`self` is the particular instance, not the class object. Use
`type(self)` or `self.__class__` when the runtime class is needed.

------------------------------------------------------------------------

## 4. Constructors and object initialization

Python object creation and initialization are related but separate
stages.

### 4.1 `__new__()` and `__init__()`

- `__new__(cls, ...)` creates and returns a new instance.
- `__init__(self, ...)` initializes an already-created instance.
- `__init__()` must return `None`.

Typical application classes only need `__init__()`:

``` python
class Account:
    def __init__(self, owner, opening_balance=0):
        self.owner = owner
        self.balance = opening_balance
```

### 4.2 Validate during initialization

``` python
class Account:
    def __init__(self, owner, opening_balance=0):
        if not isinstance(owner, str):
            raise TypeError("owner must be a string")

        owner = owner.strip()
        if not owner:
            raise ValueError("owner cannot be empty")

        if opening_balance < 0:
            raise ValueError("opening balance cannot be negative")

        self.owner = owner
        self.balance = opening_balance
```

An object should not be left in an invalid state if its constructor can
reasonably reject the input.

### 4.3 Default mutable arguments

Avoid mutable default arguments:

``` python
class Playlist:
    def __init__(self, tracks=[]):  # Avoid
        self.tracks = tracks
```

The default list is created once when the function is defined and may be
shared between instances.

Use `None` as a sentinel:

``` python
class Playlist:
    def __init__(self, tracks=None):
        self.tracks = list(tracks) if tracks is not None else []
```

This also makes a defensive copy of the supplied iterable when it is a
list.

### 4.4 When to override `__new__()`

`__new__()` is mainly relevant when:

- Subclassing immutable built-in types such as `int`, `str`, or `tuple`.
- Controlling instance creation.
- Implementing specialized object caching or singleton-like behavior.
- Working with metaprogramming or advanced frameworks.

Do not override it for ordinary data initialization.

------------------------------------------------------------------------

## 5. Methods: instance, class and static

Python supports three common method forms.

### 5.1 Instance methods

An instance method receives the instance as its first argument.

``` python
class Circle:
    def __init__(self, radius):
        self.radius = radius

    def area(self):
        return 3.141592653589793 * self.radius ** 2
```

Use instance methods when behavior depends on or changes instance state.

### 5.2 Class methods

A class method receives the class object as its first argument,
conventionally named `cls`.

``` python
class Employee:
    company = "Northstar Systems"

    def __init__(self, name):
        self.name = name

    @classmethod
    def from_record(cls, record):
        return cls(record["name"])
```

Class methods are useful for alternative constructors and behavior tied
to the class rather than a particular instance.

The use of `cls(...)` supports subclasses that inherit the class method.

### 5.3 Static methods

A static method receives no automatically bound instance or class
argument.

``` python
class Temperature:
    @staticmethod
    def celsius_to_fahrenheit(value):
        return value * 9 / 5 + 32
```

Use a static method when a function is conceptually grouped with a class
but does not need instance or class state. If it has no meaningful
relationship to the class, a module-level function may be clearer.

### 5.4 Method comparison

| Method type     | Decorator       | First automatic argument | Typical purpose                                   |
|-----------------|-----------------|--------------------------|---------------------------------------------------|
| Instance method | None            | Instance (`self`)        | Read or change instance state                     |
| Class method    | `@classmethod`  | Class (`cls`)            | Alternative constructors and class-level behavior |
| Static method   | `@staticmethod` | None                     | Related utility with no automatic state           |

### 5.5 Alternative constructors

``` python
class DateLabel:
    def __init__(self, year, month, day):
        self.year = year
        self.month = month
        self.day = day

    @classmethod
    def from_iso(cls, text):
        year, month, day = map(int, text.split("-"))
        return cls(year, month, day)


date = DateLabel.from_iso("2026-12-19")
```

A class method can provide a named construction path for a different
input representation. Production code should also validate calendar
correctness, for example by delegating to `datetime.date`.

------------------------------------------------------------------------

## 6. Encapsulation and controlled state

Encapsulation groups state and behavior and defines how callers interact
with an object.

Python does not enforce private instance fields in the same way as some
languages. Instead, it uses naming conventions and attribute-access
mechanisms.

### 6.1 Public attributes

``` python
class User:
    def __init__(self, username):
        self.username = username
```

A public attribute is part of the object’s accessible interface.

### 6.2 Single leading underscore

A leading underscore communicates that an attribute is intended for
internal use:

``` python
class Account:
    def __init__(self, balance):
        self._balance = balance
```

This is a convention, not access control. Callers can still access
`_balance`.

### 6.3 Double leading underscore and name mangling

A double leading underscore triggers name mangling in class-defined
identifiers:

``` python
class Account:
    def __init__(self, balance):
        self.__balance = balance
```

Python transforms the attribute name approximately to
`_Account__balance`.

Name mangling helps avoid accidental name collisions in subclasses. It
does not make an attribute truly private or secure.

### 6.4 Encapsulation through methods

``` python
class BankAccount:
    def __init__(self, opening_balance=0):
        if opening_balance < 0:
            raise ValueError("opening balance cannot be negative")
        self._balance = opening_balance

    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("deposit must be positive")
        self._balance += amount

    def withdraw(self, amount):
        if amount <= 0:
            raise ValueError("withdrawal must be positive")
        if amount > self._balance:
            raise ValueError("insufficient funds")
        self._balance -= amount

    def get_balance(self):
        return self._balance
```

The methods protect the balance invariant. Callers use meaningful
operations rather than directly implementing state changes.

------------------------------------------------------------------------

## 7. Properties

A property provides attribute-style access while allowing validation or
computed behavior.

### 7.1 Basic `@property`

``` python
class Rectangle:
    def __init__(self, width, height):
        self.width = width
        self.height = height

    @property
    def area(self):
        return self.width * self.height


rectangle = Rectangle(5, 4)
print(rectangle.area)
```

The caller uses `rectangle.area`, not `rectangle.area()`.

### 7.2 Getter and setter

``` python
class Temperature:
    def __init__(self, celsius):
        self.celsius = celsius

    @property
    def celsius(self):
        return self._celsius

    @celsius.setter
    def celsius(self, value):
        if not isinstance(value, (int, float)):
            raise TypeError("temperature must be numeric")
        if value < -273.15:
            raise ValueError("temperature is below absolute zero")
        self._celsius = float(value)
```

The property setter centralizes the invariant regardless of whether the
value is assigned during initialization or later.

### 7.3 Read-only properties

A property with no setter is read-only through the normal attribute
interface:

``` python
class Circle:
    def __init__(self, radius):
        self._radius = radius

    @property
    def radius(self):
        return self._radius

    @property
    def area(self):
        return 3.141592653589793 * self._radius ** 2
```

A caller cannot assign `circle.area` unless a setter is defined.

### 7.4 When to use properties

Use properties when:

- A value is derived from other state.
- Assignment needs validation.
- You want to preserve attribute-style access while changing
  implementation.
- A computed value is inexpensive and conceptually behaves like an
  attribute.

Do not hide expensive I/O or surprising side effects behind a property.
A method is clearer for operations that perform substantial work.

------------------------------------------------------------------------

## 8. Abstraction

Abstraction exposes essential behavior while hiding implementation
details.

A caller should depend on what an object promises to do, not on the
internal steps used to do it.

For example, a storage interface might expose:

``` python
class Storage:
    def save(self, key, value):
        raise NotImplementedError

    def load(self, key):
        raise NotImplementedError
```

A caller can use `save()` and `load()` without knowing whether the
implementation uses files, memory, or a remote service.

Python supports abstraction through:

- Well-defined public APIs.
- Abstract base classes.
- Protocols and structural typing.
- Dependency injection.
- Encapsulation and composition.

Abstraction is a design property, not simply the presence of a class.

------------------------------------------------------------------------

## 9. Inheritance

Inheritance allows a class to derive behavior and attributes from
another class.

``` python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        return "Some sound"


class Dog(Animal):
    def speak(self):
        return "Woof"


dog = Dog("Milo")
print(dog.name)
print(dog.speak())
```

`Dog` inherits from `Animal` and overrides `speak()`.

### 9.1 Base class and subclass

| Term                      | Meaning                                                       |
|---------------------------|---------------------------------------------------------------|
| Base class / parent class | Class whose behavior is inherited                             |
| Derived class / subclass  | Class that inherits from another class                        |
| Inheritance               | Relationship that reuses or specializes behavior              |
| Override                  | Subclass provides a new implementation of an inherited method |
| Extension                 | Subclass adds behavior while retaining inherited behavior     |

### 9.2 The `super()` function

`super()` delegates method lookup to the next class in the method
resolution order.

``` python
class Employee:
    def __init__(self, name):
        self.name = name


class Manager(Employee):
    def __init__(self, name, team_size):
        super().__init__(name)
        self.team_size = team_size
```

Using `super()` avoids hard-coding a parent class name and supports
cooperative multiple inheritance.

### 9.3 Method overriding

``` python
class Notification:
    def send(self, message):
        return f"Sending: {message}"


class EmailNotification(Notification):
    def send(self, message):
        return f"Email: {message}"
```

A subclass override should preserve the behavioral expectations of the
inherited interface.

### 9.4 Inheritance and substitutability

If a function accepts a base type, a subclass should be usable without
breaking the function’s expected behavior.

This idea is associated with the Liskov Substitution Principle (LSP).

A subclass should not strengthen preconditions, weaken postconditions,
or violate invariants expected from the base class.

For example, if a base class promises that `withdraw()` can withdraw any
positive amount up to the balance, a subclass should not unexpectedly
reject valid withdrawals for unrelated reasons.

### 9.5 Inheritance is not always the best choice

Use inheritance when there is a genuine *is-a* relationship and the
subtype can honor the base contract.

Do not inherit merely to reuse a few methods. Composition is often more
flexible.

------------------------------------------------------------------------

## 10. Multiple inheritance and method resolution order

Python supports multiple inheritance.

``` python
class Logger:
    def log(self, message):
        print("LOG:", message)


class Serializer:
    def serialize(self, value):
        return str(value)


class Service(Logger, Serializer):
    pass
```

`Service` inherits from both `Logger` and `Serializer`.

### 10.1 Method resolution order (MRO)

When an attribute is accessed, Python searches classes according to the
method resolution order.

``` python
print(Service.__mro__)
print(Service.mro())
```

Python uses the C3 linearization algorithm to produce a consistent MRO.

### 10.2 Cooperative multiple inheritance

Classes designed for cooperative multiple inheritance use `super()`
consistently and accept compatible constructor arguments.

``` python
class Root:
    def __init__(self, **kwargs):
        super().__init__(**kwargs)


class Named(Root):
    def __init__(self, name, **kwargs):
        self.name = name
        super().__init__(**kwargs)


class Tagged(Root):
    def __init__(self, tag, **kwargs):
        self.tag = tag
        super().__init__(**kwargs)


class Item(Named, Tagged):
    def __init__(self, name, tag):
        super().__init__(name=name, tag=tag)
```

Every participating class cooperates with the MRO. In real designs, use
this pattern only when multiple inheritance genuinely improves the
model.

### 10.3 Diamond inheritance

A diamond occurs when two parent classes inherit from the same base and
a child inherits from both.

``` text
        Root
       /    \
    Left    Right
       \    /
       Child
```

Python’s MRO determines a consistent method lookup order. `super()`
follows that order; it does not simply mean “call my direct parent.”

------------------------------------------------------------------------

## 11. Polymorphism

Polymorphism means that different objects can be used through a common
operation or interface while providing their own behavior.

### 11.1 Duck typing

Python commonly uses duck typing: an object is suitable if it supports
the operations required by the caller.

``` python
class PDFExporter:
    def export(self, data):
        return f"PDF({data})"


class CSVExporter:
    def export(self, data):
        return f"CSV({data})"


def generate_report(exporter, data):
    return exporter.export(data)
```

`generate_report()` does not need to know the concrete exporter class.
It needs an object with a compatible `export()` method.

### 11.2 Polymorphism through inheritance

``` python
class Shape:
    def area(self):
        raise NotImplementedError


class Rectangle(Shape):
    def __init__(self, width, height):
        self.width = width
        self.height = height

    def area(self):
        return self.width * self.height


class Circle(Shape):
    def __init__(self, radius):
        self.radius = radius

    def area(self):
        return 3.141592653589793 * self.radius ** 2


def total_area(shapes):
    return sum(shape.area() for shape in shapes)
```

The caller invokes the same operation on different concrete types.

### 11.3 Operator polymorphism

Python operators can behave differently according to operand types.

``` python
print(2 + 3)
print("Py" + "thon")
print([1, 2] + [3, 4])
```

The `+` operator is supported by different types through their
data-model methods.

### 11.4 Prefer behavior over type branching

Often, this:

``` python
if isinstance(exporter, PDFExporter):
    ...
elif isinstance(exporter, CSVExporter):
    ...
```

can be replaced by a shared operation:

``` python
exporter.export(data)
```

Type checks are still appropriate when behavior truly depends on type,
but excessive branching can make a design rigid.

------------------------------------------------------------------------

## 12. Composition and aggregation

Composition builds complex objects from smaller collaborating objects.

### 12.1 Composition

A car has an engine. The car delegates engine-related work to an engine
object.

``` python
class Engine:
    def start(self):
        return "Engine started"


class Car:
    def __init__(self, engine):
        self.engine = engine

    def start(self):
        return self.engine.start()
```

The `Car` uses an `Engine` rather than inheriting from it.

### 12.2 Aggregation

Aggregation is a weaker whole-part relationship in which component
objects can exist independently of the container.

``` python
class Department:
    def __init__(self, employees):
        self.employees = list(employees)
```

Employees may exist independently of the department object.

In Python, composition and aggregation are primarily modeling concepts;
the language does not enforce a strict ownership system.

### 12.3 Inheritance versus composition

| Question            | Inheritance                      | Composition                                   |
|---------------------|----------------------------------|-----------------------------------------------|
| Relationship        | Is-a                             | Has-a / uses-a                                |
| Reuse mechanism     | Inherited behavior               | Delegation to contained objects               |
| Coupling            | Often tighter                    | Often looser                                  |
| Runtime flexibility | Usually fixed by class hierarchy | Components can often be replaced              |
| Best fit            | True substitutable subtype       | Collaboration and assembled behavior          |
| Common risk         | Fragile base-class dependencies  | Too many tiny objects or excessive delegation |

### 12.4 Dependency injection

Passing dependencies into an object rather than constructing them
internally makes components easier to replace and test.

``` python
class OrderService:
    def __init__(self, repository, payment_gateway):
        self.repository = repository
        self.payment_gateway = payment_gateway

    def place_order(self, order):
        self.payment_gateway.charge(order.total)
        self.repository.save(order)
```

Tests can inject fake or in-memory collaborators. Production code can
inject real implementations.

------------------------------------------------------------------------

## 13. Special methods and Python’s data model

Special methods (often called dunder methods) let user-defined objects
participate in Python syntax and built-in operations.

Examples include:

- `__init__`
- `__repr__`
- `__str__`
- `__len__`
- `__iter__`
- `__next__`
- `__contains__`
- `__getitem__`
- `__setitem__`
- `__eq__`
- `__lt__`
- `__hash__`
- `__add__`
- `__enter__`
- `__exit__`

Special methods are generally looked up on the type, not by ordinary
instance attribute lookup. Implement them on the class.

### 13.1 `__repr__()` and `__str__()`

- `__repr__()` aims to provide an unambiguous developer-facing
  representation.
- `__str__()` aims to provide a readable user-facing representation.

``` python
class Book:
    def __init__(self, title, author):
        self.title = title
        self.author = author

    def __repr__(self):
        return f"Book(title={self.title!r}, author={self.author!r})"

    def __str__(self):
        return f"{self.title} by {self.author}"
```

Use `!r` in `__repr__()` to display values using their representations.

### 13.2 `__len__()` and truth value

``` python
class Cart:
    def __init__(self, items=None):
        self.items = list(items) if items is not None else []

    def __len__(self):
        return len(self.items)
```

If an object defines `__len__()` and returns zero, it is normally false
in a Boolean context unless `__bool__()` overrides that behavior.

### 13.3 `__bool__()`

``` python
class Response:
    def __init__(self, status_code):
        self.status_code = status_code

    def __bool__(self):
        return 200 <= self.status_code < 300
```

`bool(response)` uses `__bool__()` when present. Otherwise, Python may
use `__len__()`.

### 13.4 Container behavior

``` python
class Playlist:
    def __init__(self, tracks=None):
        self._tracks = list(tracks) if tracks is not None else []

    def __len__(self):
        return len(self._tracks)

    def __iter__(self):
        return iter(self._tracks)

    def __contains__(self, track):
        return track in self._tracks

    def __getitem__(self, index):
        return self._tracks[index]
```

The class can now support `len()`, iteration, membership tests, and
indexing.

### 13.5 Arithmetic operator methods

``` python
class Money:
    def __init__(self, amount):
        self.amount = amount

    def __add__(self, other):
        if not isinstance(other, Money):
            return NotImplemented
        return Money(self.amount + other.amount)
```

Returning `NotImplemented` tells Python that this implementation does
not support the operand combination, allowing reflected operations or a
final `TypeError` as appropriate.

For real financial modeling, use `decimal.Decimal` and define currency
compatibility, rounding, and precision rules.

### 13.6 Context manager methods

An object can implement `__enter__()` and `__exit__()` to support
`with`.

``` python
class ManagedSession:
    def __enter__(self):
        print("Open session")
        return self

    def __exit__(self, exc_type, exc_value, traceback):
        print("Close session")
        return False
```

Returning `False` means an exception from the `with` body is not
suppressed.

------------------------------------------------------------------------

## 14. Equality, identity and hashing

These concepts are related but distinct.

### 14.1 Identity: `is`

Identity asks whether two references point to the same object.

``` python
a = []
b = a
c = []

print(a is b)  # True
print(a is c)  # False
```

Use `is` for identity checks, especially comparisons with singletons
such as `None`.

``` python
if value is None:
    ...
```

Do not use `is` to compare ordinary strings or numbers for value
equality.

### 14.2 Equality: `==`

Equality asks whether two objects are considered equivalent.

``` python
a = [1, 2]
b = [1, 2]

print(a == b)  # True
print(a is b)  # False
```

Custom classes can define value equality with `__eq__()`.

### 14.3 Implementing equality

``` python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __eq__(self, other):
        if not isinstance(other, Point):
            return NotImplemented
        return self.x == other.x and self.y == other.y
```

The exact equality contract should be deliberate. Consider whether
subclasses should compare equal to base-class instances.

### 14.4 Hashing

Hashable objects can be used as dictionary keys and set members. An
object’s hash value must remain stable while it is stored in a
hash-based collection.

The essential contract is:

> If two objects compare equal, they must have equal hash values.

The reverse is not guaranteed: unequal objects may have the same hash.

### 14.5 Equality and hash compatibility

If a class defines custom value equality but does not define a
compatible hash, Python generally makes its instances unhashable by
setting `__hash__` to `None`.

Do not define a hash based on mutable fields if those fields can change
while the object is a dictionary key or set member.

### 14.6 Identity versus equality table

| Operation | Question answered                       | Typical use                   |
|-----------|-----------------------------------------|-------------------------------|
| `a is b`  | Are these the same object?              | Singleton and identity checks |
| `a == b`  | Are these values equivalent?            | Value comparison              |
| `hash(a)` | What hash value represents this object? | Dictionary and set lookup     |

------------------------------------------------------------------------

## 15. Data classes

The `dataclasses` module reduces boilerplate for classes that primarily
store data.

``` python
from dataclasses import dataclass


@dataclass
class Product:
    name: str
    price: float
    in_stock: bool = True


product = Product("Keyboard", 2500.0)
print(product)
```

By default, `@dataclass` can generate methods such as `__init__()`,
`__repr__()`, and `__eq__()`.

### 15.1 Type annotations are not automatic runtime validation

``` python
@dataclass
class Product:
    name: str
    price: float


product = Product("Keyboard", "not a number")
```

Python does not automatically reject the string merely because the
annotation says `float`. Add explicit validation or use an appropriate
validation framework when runtime guarantees are required.

### 15.2 Important dataclass options

| Option    | Default | Effect                            |
|-----------|--------:|-----------------------------------|
| `init`    |  `True` | Generate `__init__()`             |
| `repr`    |  `True` | Generate `__repr__()`             |
| `eq`      |  `True` | Generate `__eq__()`               |
| `order`   | `False` | Generate ordering methods         |
| `frozen`  | `False` | Prevent ordinary field assignment |
| `slots`   | `False` | Use slots for declared fields     |
| `kw_only` | `False` | Make fields keyword-only          |

### 15.3 Mutable defaults with `default_factory`

Incorrect:

``` python
from dataclasses import dataclass


@dataclass
class Team:
    members: list = []
```

This is rejected by dataclasses for common mutable defaults. Use
`field(default_factory=...)`.

``` python
from dataclasses import dataclass, field


@dataclass
class Team:
    members: list[str] = field(default_factory=list)
```

Each instance receives a new list.

### 15.4 Post-initialization validation

``` python
from dataclasses import dataclass


@dataclass
class Percentage:
    value: float

    def __post_init__(self):
        if not 0 <= self.value <= 100:
            raise ValueError("percentage must be between 0 and 100")
```

`__post_init__()` runs after the generated initializer.

### 15.5 Frozen data classes

``` python
from dataclasses import dataclass


@dataclass(frozen=True)
class Coordinate:
    latitude: float
    longitude: float
```

A frozen dataclass prevents normal reassignment of its fields. This is
shallow immutability: if a field refers to a mutable list, the list’s
contents may still change.

### 15.6 `slots=True`

``` python
from dataclasses import dataclass


@dataclass(slots=True)
class Measurement:
    value: float
    unit: str
```

Slots can reduce per-instance memory overhead and restrict arbitrary
attribute creation. They also affect inheritance and some introspection
or serialization patterns. Measure before using them as an optimization.

### 15.7 `asdict()` and `replace()`

``` python
from dataclasses import asdict, dataclass, replace


@dataclass
class User:
    name: str
    active: bool


user = User("Asha", True)

print(asdict(user))
updated = replace(user, active=False)
```

`asdict()` recursively converts dataclass instances and nested
containers into ordinary structures. `replace()` creates a new instance
with selected fields changed.

------------------------------------------------------------------------

## 16. Designing immutable objects

An immutable object cannot be changed after construction through its
public interface.

Benefits include:

- Easier reasoning about state.
- Safer sharing between components.
- More predictable hashing when all fields are hashable.
- Reduced accidental mutation.
- Better suitability for value objects.

### 16.1 Immutable built-in values

Examples include `int`, `float`, `str`, and `tuple` (provided its
contents are also immutable for deep immutability).

### 16.2 Frozen dataclass is shallowly immutable

``` python
from dataclasses import dataclass


@dataclass(frozen=True)
class Report:
    title: str
    tags: list[str]


report = Report("Annual Report", ["finance"])
report.tags.append("review")  # The list itself remains mutable
```

The field cannot be rebound normally, but its referenced list can be
mutated.

Prefer immutable field types when deep immutability is required:

``` python
@dataclass(frozen=True)
class Report:
    title: str
    tags: tuple[str, ...]
```

### 16.3 Value objects versus entities

A **value object** is defined by its values. Two objects with the same
relevant values are equivalent.

An **entity** has identity that persists even when some attributes
change.

| Concept    | Value object              | Entity                        |
|------------|---------------------------|-------------------------------|
| Identity   | Defined by value equality | Has distinct identity         |
| Mutability | Often immutable           | Often mutable                 |
| Equality   | Compare meaningful fields | Often compare stable identity |
| Example    | Money amount and currency | Customer or order             |
| Lifecycle  | Often replaced as a whole | May evolve over time          |

This distinction is useful in domain-driven design.

------------------------------------------------------------------------

## 17. Abstract base classes

The `abc` module supports abstract base classes (ABCs). An abstract
class can define required methods that concrete subclasses must
implement.

``` python
from abc import ABC, abstractmethod


class PaymentGateway(ABC):
    @abstractmethod
    def charge(self, amount):
        pass


class TestGateway(PaymentGateway):
    def charge(self, amount):
        return {"status": "approved", "amount": amount}
```

A class with unimplemented abstract methods cannot normally be
instantiated.

### 17.1 Abstract properties

``` python
from abc import ABC, abstractmethod


class Shape(ABC):
    @property
    @abstractmethod
    def area(self):
        pass
```

Concrete subclasses must provide the required property implementation.

### 17.2 ABCs versus informal duck typing

ABCs provide explicit runtime inheritance-based contracts. Duck typing
relies on the operations an object supports. Both are valid; choose
according to whether explicit nominal registration and runtime checks
are useful.

------------------------------------------------------------------------

## 18. Structural typing and protocols

A protocol describes an expected set of operations without requiring a
class to inherit from a particular base class.

``` python
from typing import Protocol


class Writer(Protocol):
    def write(self, text: str) -> int:
        ...


def save_report(writer: Writer, report: str) -> None:
    writer.write(report)
```

Any object with a compatible `write()` method can satisfy the protocol
structurally for static type checking.

### 18.1 ABC versus Protocol

| Aspect                  | Abstract base class                               | Protocol                                                   |
|-------------------------|---------------------------------------------------|------------------------------------------------------------|
| Main model              | Nominal inheritance                               | Structural compatibility                                   |
| Must inherit explicitly | Usually yes                                       | No                                                         |
| Runtime enforcement     | Abstract methods prevent incomplete instantiation | Primarily static; runtime checking is optional and limited |
| Best use                | Shared base behavior and explicit hierarchy       | Interfaces across unrelated implementations                |

### 18.2 Runtime-checkable protocols

``` python
from typing import Protocol, runtime_checkable


@runtime_checkable
class Closable(Protocol):
    def close(self) -> None:
        ...


class Resource:
    def close(self):
        print("Closed")


resource = Resource()
print(isinstance(resource, Closable))
```

A runtime-checkable protocol supports limited structural `isinstance()`
checks. It does not perform full static signature or type compatibility
validation at runtime.

------------------------------------------------------------------------

## 19. Object relationships and UML-style modeling

Object-oriented design often describes relationships between classes.

### 19.1 Association

An association means objects know about or use one another.

Example: a `Teacher` teaches a `Course`.

### 19.2 Aggregation

Aggregation represents a whole-part relationship where parts can exist
independently.

Example: a `Department` groups `Employee` objects.

### 19.3 Composition

Composition represents strong ownership or lifecycle coordination.

Example: an `Order` contains `OrderLine` objects created and managed as
part of that order.

Python does not enforce these UML relationship semantics. They
communicate design intent.

### 19.4 Relationship summary

| Relationship | Meaning                             | Example               |
|--------------|-------------------------------------|-----------------------|
| Association  | Uses or knows about                 | Teacher — Course      |
| Aggregation  | Has independently existing parts    | Department — Employee |
| Composition  | Owns parts as part of its lifecycle | Order — OrderLine     |
| Inheritance  | Is a specialized kind of            | Dog — Animal          |
| Dependency   | Temporarily relies on               | ReportService — Clock |

### 19.5 Textual class diagram

``` text
+------------------+          +------------------+
|      Order       | 1      * |    OrderLine     |
+------------------+----------+------------------+
| order_id         |          | product_id       |
| status           |          | quantity         |
+------------------+          | unit_price       |
| add_line()       |          +------------------+
| total()          |
+------------------+
```

An order contains multiple order lines. The model should define whether
order lines are created, removed, and persisted only through the order
or can exist independently.

------------------------------------------------------------------------

## 20. Domain modeling: entities, value objects and services

Domain modeling represents business concepts and their rules in code.

### 20.1 Entity

An entity has a stable identity.

``` python
class Customer:
    def __init__(self, customer_id, name):
        self.customer_id = customer_id
        self.name = name

    def rename(self, new_name):
        new_name = new_name.strip()
        if not new_name:
            raise ValueError("name cannot be empty")
        self.name = new_name
```

Two customers with the same name are not necessarily the same customer.
Their identity is represented by `customer_id`.

### 20.2 Value object

A value object is defined by its values and is often immutable.

``` python
from dataclasses import dataclass
from decimal import Decimal


@dataclass(frozen=True)
class Money:
    amount: Decimal
    currency: str
```

A production `Money` model should validate currency codes, normalize
decimal values, and define arithmetic rules that prevent mixing
incompatible currencies.

### 20.3 Domain service

A domain service contains domain behavior that does not naturally belong
to one entity or value object.

``` python
class ShippingCostService:
    def calculate(self, weight_kg, distance_km):
        if weight_kg < 0 or distance_km < 0:
            raise ValueError("weight and distance cannot be negative")
        return weight_kg * distance_km * 0.05
```

Do not create a service class for every function. Use one when the
operation is a meaningful domain responsibility involving multiple
concepts or a policy that does not belong to a single entity.

### 20.4 Anemic versus behavior-rich models

An anemic model stores data while business rules live elsewhere. A
behavior-rich model keeps important invariants and state transitions
near the data they govern.

Neither pattern should be applied dogmatically. Simple records may
appropriately be data-only. Complex entities with meaningful rules often
benefit from encapsulated behavior.

------------------------------------------------------------------------

## 21. Object copying and reference semantics

Variables in Python hold references to objects. Assignment does not
automatically copy an object.

### 21.1 Aliasing

``` python
first = [1, 2, 3]
second = first

second.append(4)

print(first)  # [1, 2, 3, 4]
```

Both variables refer to the same list.

### 21.2 Shallow copy

A shallow copy creates a new outer container but retains references to
nested objects.

``` python
import copy

original = [[1, 2], [3, 4]]
shallow = copy.copy(original)

shallow.append([5, 6])
shallow[0].append(99)

print(original)
```

Appending a new inner list affects only the copied outer list, but
mutating an existing shared inner list is visible through both.

### 21.3 Deep copy

A deep copy recursively copies nested objects where possible.

``` python
deep = copy.deepcopy(original)
```

Deep copying can be expensive and may not be appropriate for objects
representing external resources, files, locks, sockets, or shared
identity. Some objects customize copy behavior.

### 21.4 Copying comparison

| Operation            | New outer object? |       Nested objects copied? |
|----------------------|------------------:|-----------------------------:|
| Assignment (`b = a`) |                No |                           No |
| Shallow copy         |               Yes |    No, references are shared |
| Deep copy            |               Yes | Recursively, where supported |

------------------------------------------------------------------------

## 22. Class and instance introspection

Python objects can be inspected dynamically.

``` python
class Person:
    species = "Human"

    def __init__(self, name):
        self.name = name


person = Person("Asha")

print(type(person))
print(isinstance(person, Person))
print(person.__dict__)
print(Person.__dict__.keys())
```

Useful tools:

- `type(obj)` — returns the object’s type.
- `isinstance(obj, Class)` — checks an instance against a class or tuple
  of classes.
- `issubclass(Sub, Base)` — checks class inheritance.
- `vars(obj)` — returns an object’s `__dict__` when available.
- `getattr(obj, name)` — reads an attribute dynamically.
- `setattr(obj, name, value)` — assigns an attribute dynamically.
- `hasattr(obj, name)` — checks whether attribute access succeeds.
- `dir(obj)` — returns a list of attribute names useful for inspection.

Introspection is powerful, but excessive dynamic attribute manipulation
can make code difficult to understand and type-check.

------------------------------------------------------------------------

## 23. OOP design principles

### 23.1 Single Responsibility Principle (SRP)

A class should have one cohesive responsibility and one primary reason
to change.

A class that validates orders, sends emails, writes files, and renders
reports probably has too many responsibilities.

### 23.2 Open/Closed Principle (OCP)

Software components should be open to extension while minimizing changes
to stable existing code.

Polymorphic interfaces and composition can help add new implementations
without modifying every caller.

### 23.3 Liskov Substitution Principle (LSP)

Subtypes should preserve the behavioral expectations of their base
abstractions.

### 23.4 Interface Segregation Principle (ISP)

Prefer small, focused interfaces over one large interface that forces
clients to depend on operations they do not use.

Protocols can express these small interfaces in Python.

### 23.5 Dependency Inversion Principle (DIP)

High-level policy should depend on abstractions rather than tightly
coupled low-level implementation details.

Constructor injection is a practical technique:

``` python
class ReportService:
    def __init__(self, repository):
        self.repository = repository
```

### 23.6 SOLID summary

| Principle | Main idea                                                | Warning sign                                                   |
|-----------|----------------------------------------------------------|----------------------------------------------------------------|
| SRP       | Cohesive responsibility                                  | One class changes for unrelated reasons                        |
| OCP       | Extend behavior without repeatedly modifying stable code | Every new variant requires editing many branches               |
| LSP       | Subtypes preserve base contracts                         | Subclass breaks expected behavior                              |
| ISP       | Small client-focused interfaces                          | Implementations need irrelevant methods                        |
| DIP       | Depend on abstractions                                   | High-level logic constructs concrete infrastructure internally |

SOLID is a set of design heuristics, not a checklist that requires every
small script to contain interfaces and factories.

------------------------------------------------------------------------

## 24. Common OOP mistakes and anti-patterns

| Mistake                                        | Why it is harmful                                    | Better approach                                           |
|------------------------------------------------|------------------------------------------------------|-----------------------------------------------------------|
| Mutable class attributes for per-instance data | Instances unexpectedly share state                   | Initialize mutable data in `__init__()`                   |
| Mutable default arguments                      | Calls may share the same object                      | Use `None` or `default_factory`                           |
| Excessive inheritance                          | Creates rigid, coupled hierarchies                   | Prefer composition when appropriate                       |
| God object                                     | One class owns too many responsibilities             | Split cohesive responsibilities                           |
| Getter/setter for every field                  | Adds ceremony without protecting invariants          | Use direct attributes or meaningful properties            |
| Using `is` for value equality                  | Identity is not value equality                       | Use `==`                                                  |
| Treating `_name` as truly private              | Underscore is only a convention                      | Document and protect the public API                       |
| Overusing double underscore                    | Makes introspection and subclassing harder           | Use one underscore unless collision avoidance is needed   |
| Overusing static methods                       | Hides ordinary module-level functions inside classes | Use module functions when appropriate                     |
| Empty abstraction layers                       | Adds complexity without flexibility                  | Introduce abstractions when a real boundary exists        |
| Inheritance only for code reuse                | May violate substitutability                         | Use composition or helper functions                       |
| Exposing mutable internal collections          | Callers can break invariants                         | Return copies or immutable views when needed              |
| Huge constructors                              | Too many responsibilities and dependencies           | Use cohesive collaborators or named configuration objects |

### 24.1 Avoid the getter/setter reflex

Python does not require Java-style getters and setters for every field.

Simple data:

``` python
class User:
    def __init__(self, name):
        self.name = name
```

Validated data:

``` python
class User:
    def __init__(self, name):
        self.name = name

    @property
    def name(self):
        return self._name

    @name.setter
    def name(self, value):
        value = value.strip()
        if not value:
            raise ValueError("name cannot be empty")
        self._name = value
```

Use the second form because it enforces a meaningful invariant, not
simply because a field exists.

------------------------------------------------------------------------

## 25. Testing object-oriented code

Test public behavior and invariants rather than depending heavily on
internal implementation details.

### 25.1 Unit-test an object

``` python
def test_account_deposit():
    account = BankAccount(100)
    account.deposit(50)

    assert account.get_balance() == 150
```

### 25.2 Test invalid transitions

``` python
import pytest


def test_withdrawal_cannot_exceed_balance():
    account = BankAccount(100)

    with pytest.raises(ValueError, match="insufficient funds"):
        account.withdraw(200)
```

### 25.3 Test collaborators with fakes

``` python
class FakeRepository:
    def __init__(self):
        self.saved = []

    def save(self, order):
        self.saved.append(order)


def test_order_service_saves_order():
    repository = FakeRepository()
    service = OrderService(repository, payment_gateway=FakePaymentGateway())

    service.place_order(make_test_order())

    assert len(repository.saved) == 1
```

Dependency injection makes collaborators replaceable and reduces the
need for tests to access private internals.

### 25.4 Test invariants

For each domain object, identify what must always remain true.

Examples:

- An account balance cannot become negative under the chosen business
  rules.
- An order cannot be submitted without lines.
- A percentage remains within its permitted range.
- A product identifier is non-empty.
- A completed order cannot transition back to a draft state unless
  explicitly allowed.

------------------------------------------------------------------------

## 26. Practical labs

Implement each lab as a small project. Include tests and document the
public interface.

### Lab 1 — Student model

Create a `Student` class with:

- Name, student ID, and marks.
- Validation for names and marks.
- A computed average property.
- A method that assigns a grade.
- A useful `__repr__()`.

### Lab 2 — Bank account

Build a bank account model with:

- Encapsulated balance.
- Deposit and withdrawal methods.
- Transaction validation.
- Read-only balance property.
- Custom exceptions for domain failures.
- Tests for valid and invalid transitions.

### Lab 3 — Employee and manager hierarchy

Create an `Employee` base class and specialized subclasses.

Requirements:

- Shared employee identity.
- Salary calculation.
- Method overriding.
- Correct use of `super()`.
- Tests that verify substitutability.

### Lab 4 — Shape polymorphism

Create `Circle`, `Rectangle`, and `Triangle` classes.

Requirements:

- A common area interface.
- Validation of dimensions.
- A function that calculates total area without checking concrete types.
- Optional perimeter behavior.

### Lab 5 — Composition-based car

Model a car using separate `Engine`, `Transmission`, and `Battery`
components.

Requirements:

- Inject components into the car.
- Delegate operations.
- Replace a component with a fake in tests.
- Explain why inheritance would be a poor fit.

### Lab 6 — Data class models

Create data classes for `Address`, `Customer`, and `OrderLine`.

Requirements:

- Correct type annotations.
- `default_factory` for mutable fields.
- Validation in `__post_init__()`.
- Appropriate frozen value objects.
- Serialization to ordinary dictionaries.

### Lab 7 — Custom container

Implement a `Playlist` class with:

- `__len__()`
- `__iter__()`
- `__contains__()`
- `__getitem__()`
- `__repr__()`

Test each supported Python operation.

### Lab 8 — Equality and hashing

Create an immutable `Coordinate` value object.

Requirements:

- Value equality.
- Compatible hashing.
- Use as a dictionary key and set member.
- Tests for equal and unequal coordinates.

### Lab 9 — Payment gateway abstraction

Define a payment interface using an ABC or Protocol.

Implement:

- A fake gateway.
- A production-shaped gateway stub.
- A service that depends on the abstraction.
- Tests that inject the fake.

### Lab 10 — Domain model: order management

Build:

- `Customer` entity.
- `Product` entity.
- `Money` value object.
- `OrderLine` value object or child entity.
- `Order` aggregate.
- Order state transitions.
- Validation and domain exceptions.

Document identity, ownership, and lifecycle rules.

### Lab 11 — Refactor a procedural program

Take a procedural inventory program and refactor it into cohesive
components.

Do not simply move every function into a class. Explain which classes
represent domain concepts and which operations remain module-level
functions.

### Lab 12 — Mini project: library management system

Build a small library system with:

- `Book` and `Member` entities.
- `Loan` model.
- Borrow and return operations.
- Due-date and availability rules.
- Custom domain exceptions.
- Repository abstraction.
- In-memory implementation for tests.
- Data class value objects where appropriate.
- Unit tests for valid and invalid workflows.

------------------------------------------------------------------------

## 27. Conceptual review questions

1.  What is object-oriented programming?
2.  What is the difference between a class and an object?
3.  What are state and behavior?
4.  What happens when a class is called?
5.  What is the role of `__new__()`?
6.  What is the role of `__init__()`?
7.  Why is `self` explicit?
8.  What is the difference between instance and class attributes?
9.  What is class attribute shadowing?
10. Why are mutable class attributes dangerous for per-instance state?
11. What is the difference between instance, class, and static methods?
12. When is an alternative constructor useful?
13. What does encapsulation mean in Python?
14. What is the difference between `_name` and `__name`?
15. What is name mangling?
16. What is a property?
17. When should a property be preferred over a method?
18. What is abstraction?
19. What is inheritance?
20. What is method overriding?
21. What is the purpose of `super()`?
22. What is method resolution order?
23. What is the diamond inheritance problem?
24. What does polymorphism mean?
25. What is duck typing?
26. What is composition?
27. How does aggregation differ from composition?
28. When is composition preferable to inheritance?
29. What are special methods?
30. What is the difference between `__repr__()` and `__str__()`?
31. What is the difference between identity and equality?
32. What contract must `__eq__()` and `__hash__()` satisfy?
33. What does `@dataclass` generate?
34. Why are type annotations not runtime validation?
35. Why should mutable dataclass defaults use `default_factory`?
36. What is shallow immutability?
37. What is a value object?
38. What is an entity?
39. What is an abstract base class?
40. What is a structural protocol?
41. What is dependency injection?
42. What do the SOLID principles describe?
43. Why should tests focus on public behavior and invariants?
44. When is a class unnecessary?

------------------------------------------------------------------------

## 28. Predict the output

Predict the output or exception before running each snippet.

### Question 1 — Instance versus class attribute

``` python
class Example:
    value = 10


a = Example()
b = Example()

a.value = 20

print(a.value)
print(b.value)
print(Example.value)
```

### Question 2 — Shared mutable class attribute

``` python
class Group:
    members = []


first = Group()
second = Group()

first.members.append("Asha")

print(second.members)
```

Explain why the second instance sees the change.

### Question 3 — Method binding

``` python
class Greeter:
    def greet(self, name):
        return f"Hello, {name}"


g = Greeter()

print(g.greet("Ravi"))
print(Greeter.greet(g, "Ravi"))
```

### Question 4 — Class method binding

``` python
class Parent:
    @classmethod
    def identify(cls):
        return cls.__name__


class Child(Parent):
    pass


print(Parent.identify())
print(Child.identify())
```

### Question 5 — Identity and equality

``` python
a = [1, 2]
b = [1, 2]

print(a == b)
print(a is b)
```

### Question 6 — Property

``` python
class Circle:
    def __init__(self, radius):
        self.radius = radius

    @property
    def diameter(self):
        return self.radius * 2


circle = Circle(5)
print(circle.diameter)
```

### Question 7 — Dataclass equality

``` python
from dataclasses import dataclass


@dataclass
class Point:
    x: int
    y: int


print(Point(2, 3) == Point(2, 3))
```

### Question 8 — Frozen versus nested mutability

``` python
from dataclasses import dataclass


@dataclass(frozen=True)
class Settings:
    values: list[int]


settings = Settings([1, 2])
settings.values.append(3)

print(settings.values)
```

Explain why this mutation is possible.

------------------------------------------------------------------------

## 29. Debugging exercises

Identify the defect and correct each example.

### Exercise 1 — Shared class list

``` python
class Cart:
    items = []

    def add(self, item):
        self.items.append(item)
```

Make each cart maintain independent items.

### Exercise 2 — Mutable default argument

``` python
class Student:
    def __init__(self, subjects=[]):
        self.subjects = subjects
```

Correct the constructor and decide whether to copy the caller’s list.

### Exercise 3 — Missing `self`

``` python
class Calculator:
    def add(a, b):
        return a + b
```

Correct the method signature and explain how Python binds instance
methods.

### Exercise 4 — Invalid setter

``` python
class Product:
    @property
    def price(self):
        return self._price

    @price.setter
    def price(self, value):
        self._price = value
```

Add validation so a negative price cannot be assigned.

### Exercise 5 — Incorrect use of `is`

``` python
if username is "admin":
    grant_access()
```

Correct the comparison and explain the identity/equality distinction.

### Exercise 6 — Inheritance misuse

A `Car` class inherits from `Engine` only to reuse `start()`.

Refactor the design using composition and delegation.

### Exercise 7 — Broken subclass contract

A base `Storage` class promises `save()` and `load()`. A subclass
implements `save()` but raises `NotImplementedError` from `load()` even
though callers expect both operations.

Redesign the hierarchy or split the interface so substitutability is
preserved.

### Exercise 8 — Unhashable mutable model

``` python
class User:
    def __init__(self, user_id):
        self.user_id = user_id

    def __eq__(self, other):
        return self.user_id == other.user_id
```

Explain why instances may be unhashable and design a safe equality/hash
policy.

### Exercise 9 — Overloaded class

A single `ReportManager` reads files, validates data, calculates
metrics, renders PDFs, emails results, and stores audit records.

Refactor responsibilities and show how the components collaborate.

### Exercise 10 — Dataclass mutable default

``` python
from dataclasses import dataclass


@dataclass
class Project:
    tasks: list[str] = []
```

Correct the model with `field(default_factory=list)` and add a test
proving instances do not share task lists.

------------------------------------------------------------------------

## 30. Programming challenges

1.  Implement a validated `Money` value object with currency-aware
    arithmetic.
2.  Build an immutable `Coordinate` type with equality and hashing.
3.  Create a domain entity with stable identity and controlled state
    transitions.
4.  Implement a class hierarchy that follows the Liskov Substitution
    Principle.
5.  Build a plugin system using protocols and dependency injection.
6.  Create a context manager class for a managed resource.
7.  Implement a custom collection supporting iteration, indexing,
    membership, and length.
8.  Build an order aggregate that owns order lines and calculates
    totals.
9.  Refactor a procedural payment workflow into cohesive objects without
    creating unnecessary classes.
10. Implement a repository abstraction with in-memory and file-backed
    implementations.
11. Create a notification system with email, SMS, and in-app
    implementations using polymorphism.
12. Build a class hierarchy that demonstrates cooperative multiple
    inheritance and MRO.
13. Design a data model using dataclasses, frozen value objects, and
    validation.
14. Write tests that verify domain invariants and state transitions.
15. Build a complete library management application with entities, value
    objects, services, repositories, and a test suite.

------------------------------------------------------------------------

## 31. Chapter checkpoint

- [ ] Explain OOP, classes, objects, state, and behavior.
- [ ] Create classes and instantiate objects.
- [ ] Distinguish class and instance attributes.
- [ ] Avoid shared mutable class attributes.
- [ ] Explain `self`, `__new__()`, and `__init__()`.
- [ ] Use instance, class, and static methods correctly.
- [ ] Apply encapsulation and naming conventions.
- [ ] Use properties for validation and computed attributes.
- [ ] Explain abstraction and inheritance.
- [ ] Use `super()` and understand MRO.
- [ ] Explain polymorphism and duck typing.
- [ ] Choose composition over inheritance when appropriate.
- [ ] Implement useful special methods.
- [ ] Distinguish identity, equality, and hashing.
- [ ] Use dataclasses and `default_factory`.
- [ ] Understand frozen dataclasses and shallow immutability.
- [ ] Design entities and value objects.
- [ ] Use ABCs and protocols appropriately.
- [ ] Apply dependency injection.
- [ ] Recognize SOLID principles and OOP anti-patterns.
- [ ] Test public behavior and domain invariants.
- [ ] Build a small domain model with clear responsibilities.

------------------------------------------------------------------------

## 32. Summary

Object-oriented programming organizes software around objects that
combine state and behavior. Classes define types, while instances hold
individual state. Python’s explicit `self`, class attributes, instance
attributes, descriptors, and special methods provide a flexible object
model.

Encapsulation protects invariants through meaningful operations and
properties. Abstraction defines what a component promises to do.
Inheritance specializes behavior, while polymorphism allows different
implementations to be used through a common interface. Composition
assembles behavior from collaborators and is often more flexible than
deep inheritance hierarchies.

Python’s data model lets objects participate naturally in language
operations through special methods. Equality, identity, and hashing must
be designed consistently. Dataclasses reduce boilerplate for
data-centric models, while frozen dataclasses and immutable field types
can support value-object design.

Professional OOP is not about maximizing the number of classes or
applying every design pattern. It is about modeling real
responsibilities, controlling state transitions, keeping dependencies
understandable, and making components easy to test and evolve. Use
functions for simple transformations, classes for meaningful state and
behavior, and abstractions when they provide a real boundary.

------------------------------------------------------------------------

## 33. Further reading

Use official documentation as the primary reference:

- Python Tutorial — Classes:
  https://docs.python.org/3/tutorial/classes.html
- Python Data Model: https://docs.python.org/3/reference/datamodel.html
- Python Standard Library — `dataclasses`:
  https://docs.python.org/3/library/dataclasses.html
- Python Standard Library — `abc`:
  https://docs.python.org/3/library/abc.html
- Python Standard Library — `typing`:
  https://docs.python.org/3/library/typing.html
- Python Standard Library — `copy`:
  https://docs.python.org/3/library/copy.html
- Python Standard Library — `inspect`:
  https://docs.python.org/3/library/inspect.html
- Python Standard Library — `collections.abc`:
  https://docs.python.org/3/library/collections.abc.html
- Python typing — Protocols:
  https://docs.python.org/3/library/typing.html#typing.Protocol
- PEP 557 — Data Classes: https://peps.python.org/pep-0557/
- PEP 544 — Protocols: https://peps.python.org/pep-0544/
- PEP 8 — Style Guide for Python Code: https://peps.python.org/pep-0008/

------------------------------------------------------------------------

**End of Chapter 13**
