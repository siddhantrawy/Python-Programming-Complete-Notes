# Chapter 10 — Modules, Packages, Imports and Project Structure

------------------------------------------------------------------------

## Chapter learning objectives

After completing this chapter, you will be able to:

1.  Explain why Python programs are divided into modules and packages.
2.  Create and use your own modules.
3.  Understand how the import system locates, loads, caches, and
    initializes modules.
4.  Distinguish a module’s name, filename, namespace, and import
    identity.
5.  Use `import`, `from ... import ...`, aliases, and wildcard imports
    appropriately.
6.  Explain `sys.path`, `sys.modules`, import finders, loaders, and
    module specifications.
7.  Design packages with clear public interfaces and controlled
    initialization.
8.  Use absolute and explicit relative imports correctly.
9.  Understand `__name__`, `__main__`, and executable modules.
10. Run modules and packages using `python -m`.
11. Avoid circular imports and import-time side effects.
12. Structure applications and reusable libraries.
13. Understand `src` layouts, tests, configuration, and resource files.
14. Distinguish a Python module, package, distribution package, and
    import package.
15. Understand the basics of `pyproject.toml`, wheels, source
    distributions, and editable installs.
16. Diagnose common import errors and build maintainable project
    structures.

------------------------------------------------------------------------

## 1. Why modules and packages exist

A small Python script can contain a few statements in one file. As a
program grows, keeping every function, class, constant, and
configuration value in one file becomes difficult.

Python provides modules and packages to organize code into reusable
units.

### 1.1 What is a module?

A **module** is a unit of Python code that can be imported. Most
commonly, a module is a `.py` file.

For example:

``` text
project/
    main.py
    calculations.py
```

`calculations.py`:

``` python
def add(a, b):
    return a + b


def multiply(a, b):
    return a * b
```

`main.py`:

``` python
import calculations

print(calculations.add(10, 20))
print(calculations.multiply(5, 4))
```

When `main.py` imports `calculations`, it can access the names defined
in that module through the module object.

### 1.2 What is a package?

A **package** organizes related modules under a package namespace. A
regular package commonly uses a directory containing an `__init__.py`
file.

``` text
project/
    main.py
    geometry/
        __init__.py
        circle.py
        rectangle.py
```

The modules can be imported using qualified names such as
`geometry.circle`.

### 1.3 Module versus package

| Concept              | Meaning                                                                                                | Example                        |
|----------------------|--------------------------------------------------------------------------------------------------------|--------------------------------|
| Module               | Importable unit, commonly a `.py` file                                                                 | `calculations.py`              |
| Regular package      | Package directory with `__init__.py`                                                                   | `geometry/`                    |
| Namespace package    | Package namespace that may span multiple directories and has no `__init__.py` at its namespace portion | `acme/`                        |
| Submodule            | Module contained within a package                                                                      | `geometry.circle`              |
| Subpackage           | Package nested inside another package                                                                  | `company.billing`              |
| Distribution package | Installable project distributed to users                                                               | A wheel or source distribution |
| Import package       | Name used in Python import statements                                                                  | `PIL`, `requests`, `numpy`     |

A distribution name and an import name do not have to be identical. For
example, a distribution may install a package that is imported under a
different name.

### 1.4 Benefits of modular design

- **Separation of concerns:** each module owns a focused responsibility.
- **Reusability:** multiple parts of a program can import shared
  functionality.
- **Encapsulation:** implementation details can remain inside a module.
- **Testability:** components can be tested independently.
- **Collaboration:** teams can work on separate modules with defined
  interfaces.
- **Maintainability:** changes remain localized when boundaries are well
  designed.
- **Dependency control:** imports make relationships between components
  visible.

------------------------------------------------------------------------

## 2. Creating and importing modules

### 2.1 Create a module

Create a file named `math_tools.py`:

``` python
PI = 3.141592653589793


def square(number):
    return number ** 2


def circle_area(radius):
    if radius < 0:
        raise ValueError("radius cannot be negative")

    return PI * radius ** 2
```

A second file can import it:

``` python
import math_tools

print(math_tools.square(5))
print(math_tools.circle_area(3))
print(math_tools.PI)
```

The dot notation accesses names through the module object.

### 2.2 Import a module with an alias

``` python
import math_tools as mt

print(mt.square(8))
```

Aliases are useful when a module has a long name or when a widely
accepted short alias exists.

Common conventions include:

``` python
import numpy as np
import pandas as pd
```

Follow established conventions rather than inventing inconsistent
aliases.

### 2.3 Import selected names

``` python
from math_tools import square, circle_area

print(square(5))
print(circle_area(2))
```

Selected imports bind the imported names directly in the current
namespace. This can make code concise, but it may also make the origin
of a name less obvious.

### 2.4 Import selected names with aliases

``` python
from math_tools import circle_area as area

print(area(4))
```

### 2.5 Import all public names

``` python
from math_tools import *
```

Wildcard imports make it difficult to determine where names came from
and may overwrite existing names. They are generally discouraged in
application code.

A module can define `__all__` to identify names intended for wildcard
import:

``` python
# math_tools.py

__all__ = ["square", "circle_area"]

PI = 3.141592653589793


def square(number):
    return number ** 2


def circle_area(radius):
    return PI * radius ** 2


def _internal_helper():
    return "internal"
```

`__all__` does not make names private or prevent explicit imports. It
controls the names imported by `from module import *` and can also
communicate the intended public interface.

### 2.6 Import styles compared

| Syntax                                | Name bound in caller  | Access style          |
|---------------------------------------|-----------------------|-----------------------|
| `import math_tools`                   | `math_tools`          | `math_tools.square()` |
| `import math_tools as mt`             | `mt`                  | `mt.square()`         |
| `from math_tools import square`       | `square`              | `square()`            |
| `from math_tools import square as sq` | `sq`                  | `sq()`                |
| `from math_tools import *`            | Selected public names | Direct names          |

### 2.7 Import statements execute at runtime

An import statement is executable code. When a module is imported for
the first time in a process, Python normally executes its module-level
statements to initialize it.

``` python
# report.py
print("report module is being initialized")

def generate():
    return "Report generated"
```

``` python
# main.py
import report
import report

print(report.generate())
```

In the normal case, the initialization message is printed once because
the imported module is cached in `sys.modules`.

------------------------------------------------------------------------

## 3. Module namespaces and attributes

A module has its own namespace: a mapping from names to objects.

``` python
# settings.py
APP_NAME = "Inventory"
DEBUG = False


def describe():
    return f"{APP_NAME}, debug={DEBUG}"
```

``` python
import settings

print(settings.APP_NAME)
print(settings.DEBUG)
print(settings.describe())
```

The names are accessed through the module object.

### 3.1 Inspect a module

``` python
import settings

print(settings.__name__)
print(settings.__file__)
print(settings.__package__)
print(settings.__dict__.keys())
```

Not every module has a normal filesystem `__file__`; built-in and some
dynamically loaded modules may not.

### 3.2 Module attributes

| Attribute     | Typical meaning                                                         |
|---------------|-------------------------------------------------------------------------|
| `__name__`    | Module’s import name, or `"__main__"` when run as the top-level program |
| `__file__`    | Origin path for many file-based modules                                 |
| `__package__` | Package context used for relative imports                               |
| `__doc__`     | Module docstring                                                        |
| `__spec__`    | Module specification used by the import system                          |
| `__loader__`  | Loader associated with the module, when available                       |
| `__path__`    | Search locations for a package                                          |

These attributes are useful for introspection and debugging. Some are
absent or have special values depending on how the module was loaded.

### 3.3 Module-level constants and naming conventions

Python does not enforce private module members. A leading underscore is
a convention indicating that a name is intended for internal use.

``` python
# conversion.py

_METERS_PER_KILOMETER = 1000


def kilometers_to_meters(value):
    return value * _METERS_PER_KILOMETER
```

The function is the intended public interface; the constant is an
implementation detail.

------------------------------------------------------------------------

## 4. How Python’s import system works

Understanding the import process helps diagnose confusing import errors.

At a high level, an import performs several tasks:

1.  Check whether the requested module is already present in
    `sys.modules`.
2.  If it is not cached, ask the import machinery to locate a module
    specification.
3.  Use a loader to create and execute the module.
4.  Register the module in the import cache as part of the loading
    process.
5.  Bind the requested module or name in the importing namespace.

The exact machinery supports built-in modules, filesystem modules, zip
imports, namespace packages, and custom importers.

### 4.1 `sys.modules`: the module cache

`sys.modules` is a dictionary mapping module names to module objects.

``` python
import sys
import math

print("math" in sys.modules)
print(sys.modules["math"])
```

When a module is imported again under the same name in the same
interpreter process, Python normally reuses the cached module object
rather than executing its code again.

### 4.2 Why modules are registered before execution completes

A module is placed in `sys.modules` during loading before its execution
has fully completed. This is important for handling recursive imports
and circular dependencies. It also means another import path may
encounter a partially initialized module.

That behavior explains errors such as:

``` text
ImportError: cannot import name ... from partially initialized module ...
```

Do not interpret the import cache as a simple list of modules that have
all completed initialization.

### 4.3 `sys.path`: where Python searches

`sys.path` is a list of locations used by the standard path-based import
machinery to search for modules and packages.

``` python
import sys

for location in sys.path:
    print(location)
```

Depending on how Python was started, the search path can include:

- The script directory or current working directory context.
- Entries supplied through `PYTHONPATH`.
- Standard-library locations.
- Site-packages directories where third-party distributions are
  installed.
- Additional locations configured by the environment or startup
  customization.

The exact order and entries depend on the interpreter, invocation mode,
environment, and installation.

### 4.4 The current working directory is not the same as the script directory

The current working directory is the process’s working location. The
script directory is the directory containing a script file.

They may be different.

``` python
from pathlib import Path
import os

print("Working directory:", Path.cwd())
print("Script file:", __file__)
print("Script directory:", Path(__file__).resolve().parent)
print("Process cwd:", os.getcwd())
```

The `__file__` name is not defined in every execution environment, such
as some interactive sessions.

Do not assume that imports should always be fixed by changing the
working directory. Prefer a correct package layout and a consistent
execution method.

### 4.5 Import finders, loaders, and module specifications

Python’s import system is extensible.

| Component                           | Responsibility                                      |
|-------------------------------------|-----------------------------------------------------|
| Finder                              | Determines whether it can locate a requested module |
| Module specification (`ModuleSpec`) | Describes how and where a module can be loaded      |
| Loader                              | Creates and/or executes the module                  |
| Import cache                        | Reuses module objects by import name                |
| `sys.meta_path`                     | Ordered collection of meta path finders             |
| `sys.path_hooks`                    | Hooks that can create path-entry finders            |

Inspect the meta path finders:

``` python
import sys

for finder in sys.meta_path:
    print(finder)
```

Most application developers do not need to implement a custom finder or
loader. The concepts are useful when diagnosing advanced import behavior
and plugin systems.

### 4.6 `importlib`

The `importlib` package exposes programmatic import functionality.

``` python
import importlib

module = importlib.import_module("math")
print(module.sqrt(81))
```

Prefer ordinary import statements for static dependencies. Use
`importlib` when the module name is genuinely dynamic, such as a plugin
selected from configuration.

### 4.7 Reloading a module

``` python
import importlib
import settings

importlib.reload(settings)
```

Reloading re-executes a module’s code in its existing module object. It
does not automatically update every name that was previously imported
directly from that module.

For example:

``` python
from settings import APP_NAME
import importlib
import settings

importlib.reload(settings)

# APP_NAME may still refer to the value bound before reload.
```

Reloading is mainly useful in interactive development. It is not a
general substitute for restarting an application, because references,
instances, and dependent modules may retain old objects.

------------------------------------------------------------------------

## 5. Import search path and import resolution

### 5.1 Basic path-based lookup

For a typical filesystem import, Python searches configured locations
for a matching module or package.

For example:

``` text
project/
    main.py
    helpers.py
```

When `main.py` imports `helpers`, the import system must find
`helpers.py` or a supported package/module representation in the search
locations.

### 5.2 `PYTHONPATH`

`PYTHONPATH` is an environment variable that can add locations to
Python’s module search path.

It can be useful for controlled development environments, but globally
setting it to arbitrary project folders can make imports depend on
machine-specific configuration.

Prefer installing the project into its environment or running it as a
package.

### 5.3 Inspecting a module’s origin

``` python
import importlib.util

spec = importlib.util.find_spec("json")

print(spec)
print(spec.origin if spec else "Not found")
```

`find_spec()` can help identify what Python would locate for a module
name. For dotted names, parent packages may be imported as part of
locating the target.

### 5.4 Module shadowing

A local file can accidentally have the same name as a standard-library
or third-party module.

Bad example:

``` text
project/
    json.py
    main.py
```

Then:

``` python
import json
```

may import the local `json.py` instead of the standard-library `json`
module, depending on the search path.

Other risky filenames include:

- `random.py`
- `email.py`
- `typing.py`
- `logging.py`
- `inspect.py`
- `collections.py`
- `statistics.py`

Use descriptive project-specific names. If a module has already been
imported under the conflicting name, renaming the file alone may not be
enough in a running interpreter; restart the process and remove stale
bytecode files if necessary.

------------------------------------------------------------------------

## 6. Regular packages and `__init__.py`

A regular package commonly has an `__init__.py` file.

Example:

``` text
shop/
    __init__.py
    products.py
    customers.py
    orders.py
```

The package can be imported:

``` python
import shop
import shop.products

print(shop.products)
```

### 6.1 What does `__init__.py` do?

When a regular package is imported, its `__init__.py` code executes to
initialize the package namespace.

It can:

- Contain package-level documentation.
- Define package constants.
- Import selected public objects.
- Establish a deliberate public API.
- Perform lightweight package initialization.

Keep initialization small and predictable. Avoid opening connections,
starting threads, reading large datasets, or performing other expensive
actions merely because someone imported the package.

### 6.2 Exposing a package API

Directory:

``` text
geometry/
    __init__.py
    circle.py
    rectangle.py
```

`geometry/circle.py`:

``` python
import math


def area(radius):
    if radius < 0:
        raise ValueError("radius cannot be negative")
    return math.pi * radius ** 2
```

`geometry/rectangle.py`:

``` python
def area(width, height):
    if width < 0 or height < 0:
        raise ValueError("dimensions cannot be negative")
    return width * height
```

`geometry/__init__.py`:

``` python
from .circle import area as circle_area
from .rectangle import area as rectangle_area

__all__ = ["circle_area", "rectangle_area"]
```

Caller:

``` python
from geometry import circle_area, rectangle_area

print(circle_area(3))
print(rectangle_area(4, 5))
```

This creates a convenient public interface. Be careful not to create
import cycles by making `__init__.py` import many modules that also
import from the package root.

### 6.3 Package initialization order

When importing a submodule such as `geometry.circle`, Python initializes
the parent package first, then loads the requested submodule.

This is another reason to keep `__init__.py` lightweight and avoid
complex dependency chains during import.

------------------------------------------------------------------------

## 7. Namespace packages

A namespace package allows a package namespace to be contributed by
multiple directories or locations. A namespace package portion does not
require an `__init__.py` file.

Example layout:

``` text
workspace/
    distribution_a/
        acme/
            analytics/
                __init__.py
                reports.py
    distribution_b/
        acme/
            storage/
                __init__.py
                database.py
```

If both distribution locations are available on the import path, the
top-level `acme` namespace can combine their contributions.

Imports may look like:

``` python
from acme.analytics import reports
from acme.storage import database
```

### 7.1 Regular package versus namespace package

| Feature                     | Regular package                | Namespace package                                    |
|-----------------------------|--------------------------------|------------------------------------------------------|
| `__init__.py`               | Normally present               | Absent at the namespace portion                      |
| Package code initialization | Executes `__init__.py`         | No namespace `__init__.py` execution                 |
| Search locations            | Commonly one package directory | May combine multiple portions                        |
| Typical use                 | Most application packages      | Extensible ecosystems split across distributions     |
| Complexity                  | Usually simpler                | Requires careful distribution and import-path design |

Do not omit `__init__.py` accidentally. Choose a namespace package only
when a multi-distribution namespace is a deliberate architectural
requirement.

------------------------------------------------------------------------

## 8. Absolute and relative imports

### 8.1 Absolute imports

An absolute import names a module from the top-level import namespace.

``` python
from shop.products import Product
import shop.orders
```

Absolute imports are explicit and easy to understand when package names
are stable.

### 8.2 Relative imports

Relative imports use leading dots to refer to the current package
hierarchy.

``` python
from .products import Product
from ..common.logging_tools import get_logger
```

The number of dots indicates the package level:

| Syntax                            | Meaning                                          |
|-----------------------------------|--------------------------------------------------|
| `from . import module`            | A sibling module in the current package          |
| `from .module import name`        | A name from a sibling module                     |
| `from .. import module`           | A module one package level above                 |
| `from ..subpackage import module` | A module in a sibling subpackage one level above |
| `from ...common import helper`    | A module two package levels above                |

Relative imports require package context. Running a package file
directly by path can remove that context and cause errors such as:

``` text
ImportError: attempted relative import with no known parent package
```

### 8.3 Absolute versus relative imports

| Aspect      | Absolute import                        | Relative import                                   |
|-------------|----------------------------------------|---------------------------------------------------|
| Example     | `from shop.products import Product`    | `from .products import Product`                   |
| Readability | Shows full package path                | Shows local package relationship                  |
| Refactoring | May need updates if package is renamed | Often survives internal package moves more easily |
| Context     | Top-level import namespace             | Requires package context                          |
| Best use    | Clear cross-package dependencies       | Internal imports among package siblings           |

Both styles are valid. Be consistent within a project and follow the
conventions of the codebase.

### 8.4 Avoid ambiguous import assumptions

A bare import such as:

``` python
import helpers
```

does not mean “import the sibling file next to this module” in every
context. It means resolve the top-level name `helpers` using the import
system.

Within a package, use explicit package imports:

``` python
from . import helpers
```

or:

``` python
from myapp import helpers
```

------------------------------------------------------------------------

## 9. The `__name__ == "__main__"` pattern

Every module has a `__name__` attribute.

- When imported under its normal module name, `__name__` is that import
  name.
- When executed as the top-level program, `__name__` is `"__main__"`.

This enables a file to be both importable and directly executable.

``` python
def main():
    print("Application started")


if __name__ == "__main__":
    main()
```

### 9.1 Why use the main guard?

Without the guard, top-level code runs when another module imports the
file. The guard prevents application startup logic from running during
ordinary imports.

Good module-level code generally includes definitions, constants, and
lightweight declarations. Put command-line execution and application
startup inside `main()`.

### 9.2 Importing versus running

Suppose `tool.py` contains:

``` python
print("Module name:", __name__)


def main():
    print("Running tool")


if __name__ == "__main__":
    main()
```

When run as a script:

``` bash
python tool.py
```

the module name is `__main__` and `main()` runs.

When imported:

``` python
import tool
```

the module name is `tool` and the guarded call does not run.

### 9.3 The special `__main__` module

The interpreter creates a top-level module named `__main__` for the code
being executed. This is distinct from the ordinary import name the same
file might have if imported later.

Be cautious about importing a script into itself under its regular
module name: that can create two module objects with separate global
namespaces.

------------------------------------------------------------------------

## 10. Executing modules and packages with `python -m`

The `-m` option locates a module using the import system and executes it
as a script.

``` bash
python -m package.module
```

This is often preferable to running a package file directly by
filesystem path because Python establishes package context.

### 10.1 Example package

``` text
project/
    myapp/
        __init__.py
        __main__.py
        cli.py
        operations.py
```

`myapp/operations.py`:

``` python
def greet(name):
    return f"Hello, {name}!"
```

`myapp/cli.py`:

``` python
from .operations import greet


def main():
    print(greet("Python learner"))
```

`myapp/__main__.py`:

``` python
from .cli import main

if __name__ == "__main__":
    main()
```

Run from the project root:

``` bash
python -m myapp
```

Python executes `myapp.__main__` in the `__main__` context.

### 10.2 `python file.py` versus `python -m package.module`

| Command                    | Execution model                                     | Package context                          |
|----------------------------|-----------------------------------------------------|------------------------------------------|
| `python script.py`         | Executes the specified file as the top-level script | Usually no package context for that file |
| `python -m package.module` | Locates a module and executes it as `__main__`      | Package context is established           |
| `python -m package`        | Executes `package.__main__`                         | Package context is established           |
| `python -c "..."`          | Executes command text                               | No normal script file package context    |
| Interactive `python`       | Executes statements in the interactive main module  | Depends on current interpreter setup     |

Use `python -m` for package entry points and package modules that use
relative imports.

------------------------------------------------------------------------

## 11. Circular imports

A **circular import** occurs when modules depend on each other through
an import cycle.

Example:

`users.py`:

``` python
from permissions import can_edit


def update_user(user):
    if can_edit(user):
        return "updated"
```

`permissions.py`:

``` python
from users import update_user


def can_edit(user):
    return user.get("role") == "admin"
```

The dependency graph is:

``` text
users  ─────► permissions
  ▲              │
  └──────────────┘
```

During initialization, one module may attempt to access a name from the
other before that name has been defined.

### 11.1 Common symptoms

- `ImportError` mentioning a partially initialized module.
- Attribute errors because an expected name is not yet available.
- Behavior that changes depending on which module is imported first.
- Difficult-to-understand initialization order.

### 11.2 Better solutions

**Solution 1: Extract shared behavior**

``` text
app/
    users.py
    permissions.py
    policy.py
```

Put shared definitions in a third module that both modules can import.

**Solution 2: Reverse the dependency**

A low-level module should not import a high-level module merely to call
back into it. Pass a function or object as a dependency.

**Solution 3: Import locally when justified**

A function-local import can defer a dependency until the function is
called:

``` python
def perform_optional_operation():
    from optional_component import run
    return run()
```

This can be appropriate for optional dependencies or a carefully
understood runtime dependency. It should not be used to hide a
fundamentally poor architecture.

**Solution 4: Define interfaces**

Use protocols, abstract interfaces, or dependency injection to reduce
concrete module-to-module coupling.

### 11.3 Dependency direction

A maintainable design generally keeps dependencies flowing toward
stable, lower-level abstractions. Avoid cycles between core domain
logic, infrastructure, and user-interface layers.

------------------------------------------------------------------------

## 12. Import-time side effects and module design

Code at module top level executes during import. This is known as
import-time execution.

Avoid doing expensive or externally visible work at import time.

Problematic example:

``` python
# database.py
connection = open_database_connection()
load_entire_dataset()
start_background_worker()
```

Any import of `database` may now trigger these operations.

Prefer explicit initialization:

``` python
def create_connection(config):
    return open_database_connection(config)


def load_dataset(path):
    ...
```

Then the application entry point controls when these operations occur.

### 12.1 Good module-level contents

- Function and class definitions.
- Immutable constants.
- Lightweight type aliases.
- Small, deterministic lookup tables.
- Import statements for stable dependencies.
- A module docstring.

### 12.2 Risky module-level behavior

- Network requests.
- Database connections.
- Starting threads or processes.
- Reading large files.
- Changing the working directory.
- Modifying environment variables.
- Printing startup messages.
- Running application workflows.

Importing a module should normally define capabilities, not start the
whole application.

------------------------------------------------------------------------

## 13. Designing a maintainable project structure

A good project structure makes responsibilities and dependencies easy to
identify.

### 13.1 Small script project

For a small one-off utility:

``` text
text_report/
    main.py
    analyzer.py
    formatter.py
```

This is often sufficient. Do not add unnecessary layers to a small
script.

### 13.2 Growing application

``` text
inventory_app/
    README.md
    pyproject.toml
    src/
        inventory_app/
            __init__.py
            __main__.py
            cli.py
            config.py
            models.py
            services/
                __init__.py
                inventory_service.py
                reporting_service.py
            repositories/
                __init__.py
                product_repository.py
            utils/
                __init__.py
                validation.py
    tests/
        test_inventory_service.py
        test_validation.py
```

Possible responsibilities:

| Path             | Responsibility                                                  |
|------------------|-----------------------------------------------------------------|
| `cli.py`         | Parse command-line arguments and coordinate application startup |
| `config.py`      | Load and validate configuration                                 |
| `models.py`      | Domain data structures                                          |
| `services/`      | Application or domain workflows                                 |
| `repositories/`  | Persistence and data-access boundaries                          |
| `utils/`         | Small reusable helpers with clear responsibilities              |
| `tests/`         | Automated tests                                                 |
| `pyproject.toml` | Project metadata and tool configuration                         |
| `README.md`      | Installation, usage, and development instructions               |

This is an example, not a mandatory architecture. Use only the layers
that solve real organizational problems.

### 13.3 Avoid the giant `utils.py` problem

A single `utils.py` file often becomes a collection of unrelated
functions. Prefer modules named after coherent responsibilities:

``` text
utils/
    date_formatting.py
    file_paths.py
    text_normalization.py
```

If a helper belongs to one domain, keep it near that domain rather than
placing everything in a generic utility module.

### 13.4 Avoid overly deep package trees

Deep nesting increases import verbosity and makes navigation harder.

Prefer a small number of meaningful package levels. Create a subpackage
when it represents a cohesive group of related modules, not simply
because a directory can be created.

------------------------------------------------------------------------

## 14. The `src` layout and test layout

A `src` layout places import packages under a dedicated source
directory.

``` text
project/
    pyproject.toml
    src/
        my_library/
            __init__.py
            core.py
    tests/
        test_core.py
```

### 14.1 Why use `src`?

The `src` layout helps prevent tests from accidentally importing the
source tree merely because the repository root is on the import path. It
encourages testing the package as installed in the environment.

### 14.2 Flat layout versus `src` layout

| Aspect                         | Flat layout                       | `src` layout                               |
|--------------------------------|-----------------------------------|--------------------------------------------|
| Package location               | Often directly under project root | Under `src/`                               |
| Initial simplicity             | Very simple                       | Slightly more setup                        |
| Accidental source-tree imports | Easier to encounter               | Reduced when configured correctly          |
| Packaging discipline           | Can be less explicit              | Encourages installation before testing     |
| Typical use                    | Small scripts and simple projects | Reusable libraries and larger applications |

Neither layout is universally correct. For a distributable library,
`src` is a strong default.

### 14.3 Test imports

Tests should import the package through its intended public import name.

``` python
from my_library.core import calculate_total


def test_calculate_total():
    assert calculate_total([10, 20]) == 30
```

Avoid manipulating `sys.path` inside every test file to make imports
work. Configure the project and test environment correctly.

------------------------------------------------------------------------

## 15. Project metadata and `pyproject.toml`

`pyproject.toml` is the modern configuration file used by Python
packaging tools and many development tools.

A minimal illustrative project configuration:

``` toml
[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.build_meta"

[project]
name = "my-library"
version = "0.1.0"
description = "A small example Python library"
readme = "README.md"
requires-python = ">=3.10"
```

This example uses setuptools as the build backend. Other backends are
available.

### 15.1 Common project metadata

| Field                   | Purpose                        |
|-------------------------|--------------------------------|
| `name`                  | Distribution name              |
| `version`               | Distribution version           |
| `description`           | Short project description      |
| `readme`                | Long description source        |
| `requires-python`       | Supported Python version range |
| `dependencies`          | Runtime dependencies           |
| `optional-dependencies` | Optional dependency groups     |
| `license`               | License metadata               |
| `authors`               | Author metadata                |

Example optional dependency group:

``` toml
[project.optional-dependencies]
test = ["pytest>=8"]
dev = ["ruff", "mypy", "build"]
```

Install the project with the selected extra:

``` bash
python -m pip install -e ".[test]"
```

### 15.2 Build-system configuration

The `[build-system]` table tells build frontends which build
requirements and backend to use.

``` toml
[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.build_meta"
```

The backend is responsible for building distribution artifacts. A
frontend such as `build` invokes it.

### 15.3 Tool configuration

Many tools also read configuration from `pyproject.toml`.

For example:

``` toml
[tool.pytest.ini_options]
testpaths = ["tests"]

[tool.ruff]
line-length = 88
```

Tool-specific sections are separate from the standardized project
metadata.

------------------------------------------------------------------------

## 16. Installing and distributing Python projects

A project can be used directly from a working tree, installed into an
environment, or distributed as an artifact.

### 16.1 Install a project in editable mode

From the project root:

``` bash
python -m pip install -e .
```

Editable installation makes the project importable while allowing
development against the source tree. The exact mechanism depends on the
build backend.

Editable installs are useful during development, but they do not replace
building and testing a normal distribution artifact before release.

### 16.2 Wheel

A **wheel** is a built distribution format. Its file extension is
`.whl`.

Characteristics:

- Designed for installation.
- Does not normally require running the project’s build process on the
  target machine.
- Can be pure Python or platform-specific.
- Contains metadata and installable files.

### 16.3 Source distribution

A **source distribution** commonly has the `.tar.gz` extension and
contains source files and build metadata needed to build the project.

### 16.4 Wheel versus source distribution

| Feature                              | Wheel (`.whl`)                     | Source distribution (`.tar.gz`)    |
|--------------------------------------|------------------------------------|------------------------------------|
| Type                                 | Built distribution                 | Source distribution                |
| Installation                         | Usually direct installation        | May require a build step           |
| Build backend needed at installation | Not usually for a compatible wheel | Commonly required to build a wheel |
| Platform specificity                 | May be platform-specific           | Source-oriented                    |
| Main purpose                         | Efficient installation             | Source delivery and build          |

### 16.5 Build artifacts

With the `build` package installed:

``` bash
python -m pip install build
python -m build
```

The command generally creates artifacts in a `dist/` directory.

Example:

``` text
project/
    dist/
        my_library-0.1.0-py3-none-any.whl
        my_library-0.1.0.tar.gz
```

The exact wheel tag and artifacts depend on the project and build
backend.

### 16.6 Inspect and install a built wheel

``` bash
python -m pip install dist/my_library-0.1.0-py3-none-any.whl
```

Test the installed distribution in a clean environment. This catches
packaging errors that may be hidden when importing directly from the
repository.

------------------------------------------------------------------------

## 17. Virtual environments and dependency isolation

A virtual environment provides an isolated Python environment for a
project.

Create one:

``` bash
python -m venv .venv
```

Activate it on macOS or Linux:

``` bash
source .venv/bin/activate
```

Activate it in Windows PowerShell:

``` powershell
.venv\Scripts\Activate.ps1
```

Install dependencies:

``` bash
python -m pip install requests pytest
```

Check the interpreter:

``` bash
python -c "import sys; print(sys.executable)"
```

Deactivate:

``` bash
deactivate
```

### 17.1 Why use virtual environments?

- Avoid dependency conflicts between projects.
- Keep project installations isolated.
- Make development more reproducible.
- Prevent accidental installation into the system interpreter.
- Test supported dependency combinations.

### 17.2 `python -m pip`

Prefer:

``` bash
python -m pip install package_name
```

This invokes pip through the selected Python interpreter, reducing the
chance of installing into a different interpreter than the one running
the application.

------------------------------------------------------------------------

## 18. Importing resources and package data

A package may need non-Python files such as templates, SQL files,
schemas, or text resources.

Avoid assuming the current working directory is the project root.

For installed packages, use `importlib.resources`:

``` text
myapp/
    __init__.py
    templates/
        welcome.txt
```

``` python
from importlib.resources import files

template = files("myapp").joinpath("templates/welcome.txt")
content = template.read_text(encoding="utf-8")

print(content)
```

`importlib.resources` is designed to access resources associated with
packages, including cases where resources are not represented as
ordinary filesystem paths.

For files that are part of the package, configure the build backend to
include them in the distribution. A file present in the source checkout
is not automatically guaranteed to be included in a built wheel.

------------------------------------------------------------------------

## 19. Plugin architectures and dynamic imports

Some applications load optional functionality based on configuration or
installed plugins.

Dynamic imports can be appropriate when the module name is not known
until runtime.

``` python
import importlib


def load_backend(module_name):
    return importlib.import_module(module_name)


backend = load_backend("json")
print(backend.dumps({"status": "ok"}))
```

### 19.1 Validate plugin names

Do not blindly import arbitrary module names supplied by untrusted
users. Dynamic import can execute module-level code.

Prefer an allowlist:

``` python
import importlib

ALLOWED_BACKENDS = {
    "json": "json",
    "csv": "csv",
}


def load_backend(name):
    try:
        module_name = ALLOWED_BACKENDS[name]
    except KeyError:
        raise ValueError(f"Unsupported backend: {name}") from None

    return importlib.import_module(module_name)
```

For a real plugin system, define an interface or protocol, validate
plugin metadata, control installation sources, and handle initialization
errors explicitly.

------------------------------------------------------------------------

## 20. Common import and project errors

### 20.1 `ModuleNotFoundError`

Typical causes:

- The module is not installed.
- The package directory is not on the import path.
- The import name is incorrect.
- The wrong Python interpreter or virtual environment is being used.
- The package was not included in the built distribution.

Diagnostic steps:

``` python
import sys

print(sys.executable)
print(sys.path)
```

Then check the environment:

``` bash
python -m pip show package_name
```

### 20.2 `ImportError`

`ImportError` can occur when a module is found but the requested name
cannot be imported, or when a module’s initialization fails in an
import-related way.

Check:

- Whether the name exists.
- Whether it is spelled correctly.
- Whether a circular import is present.
- Whether a local module is shadowing the intended module.
- Whether the package version provides that API.

### 20.3 `'module' object is not callable`

Example:

``` python
import statistics

# statistics(10)  # TypeError
```

The module object is not the function. Access a function inside it:

``` python
print(statistics.mean([10, 20, 30]))
```

### 20.4 Importing the wrong file

If a project contains `random.py`, then `import random` may resolve to
that local file rather than the standard library module.

Rename the conflicting file, remove stale `__pycache__` entries if
appropriate, and restart the interpreter.

### 20.5 Relative import with no known parent package

This often happens when a package module is executed directly by path.

Instead of:

``` bash
python myapp/cli.py
```

run from the project root:

``` bash
python -m myapp.cli
```

provided the package is structured and importable correctly.

### 20.6 `ModuleNotFoundError` despite a file existing

A file’s existence does not guarantee that its containing directory is
on `sys.path`, or that the import name matches its location. Verify the
interpreter, working directory, package layout, and execution method.

------------------------------------------------------------------------

## 21. Practical project architecture

Consider a small inventory application. Separate the domain rules from
the command-line interface and persistence.

``` text
inventory_project/
    README.md
    pyproject.toml
    src/
        inventory_app/
            __init__.py
            __main__.py
            cli.py
            models.py
            services/
                __init__.py
                inventory.py
            repositories/
                __init__.py
                json_repository.py
    tests/
        test_inventory.py
```

### 21.1 `models.py`

``` python
from dataclasses import dataclass


@dataclass
class Product:
    sku: str
    name: str
    quantity: int
```

### 21.2 `services/inventory.py`

``` python
from inventory_app.models import Product


def add_stock(product: Product, amount: int) -> Product:
    if amount <= 0:
        raise ValueError("amount must be positive")

    product.quantity += amount
    return product


def remove_stock(product: Product, amount: int) -> Product:
    if amount <= 0:
        raise ValueError("amount must be positive")

    if amount > product.quantity:
        raise ValueError("insufficient stock")

    product.quantity -= amount
    return product
```

### 21.3 `repositories/json_repository.py`

``` python
import json
from pathlib import Path


def save_records(path: Path, records: list[dict]) -> None:
    path.parent.mkdir(parents=True, exist_ok=True)

    with path.open("w", encoding="utf-8") as file:
        json.dump(records, file, indent=2)


def load_records(path: Path) -> list[dict]:
    with path.open("r", encoding="utf-8") as file:
        return json.load(file)
```

### 21.4 `cli.py`

``` python
from inventory_app.models import Product
from inventory_app.services.inventory import add_stock


def main() -> None:
    product = Product("P-100", "Keyboard", 10)
    add_stock(product, 5)
    print(product)


if __name__ == "__main__":
    main()
```

### 21.5 `__main__.py`

``` python
from inventory_app.cli import main

main()
```

Run:

``` bash
python -m inventory_app
```

This example illustrates separation of concerns. A production
application would also need persistence validation, error handling,
logging, and tests for its repository boundary.

------------------------------------------------------------------------

## 22. Practical labs

Complete each lab by creating actual files and running the program from
the documented project root. Do not solve every lab by placing all code
in one script.

### Lab 1 — Create a reusable math module

Create `math_tools.py` with functions for:

- Addition and subtraction.
- Multiplication and division.
- Factorial.
- Checking prime numbers.

Create `main.py` and import the module using both module import and
selected-name import styles.

### Lab 2 — Explore module namespaces

Create a module containing constants, public functions, and
underscore-prefixed helpers.

Inspect:

- `__name__`
- `__file__`
- `__doc__`
- `__package__`
- `__dict__`

Explain which names should be considered part of the module’s public
interface.

### Lab 3 — Import cache experiment

Write a module that prints a message at module level and defines a
function.

Import it twice in one process. Inspect `sys.modules` and explain why
the module-level message normally appears once.

Then use `importlib.reload()` and observe what happens.

### Lab 4 — Build a regular package

Create:

``` text
geometry/
    __init__.py
    circle.py
    rectangle.py
    triangle.py
```

Implement area functions and expose a deliberate public API from
`__init__.py`.

### Lab 5 — Absolute and relative imports

Create a package with two sibling modules and one subpackage.

Use both absolute and relative imports. Run the package using
`python -m`. Explain why direct file execution can break relative
imports.

### Lab 6 — Main guard experiment

Create a module with:

- A function definition.
- A top-level print statement.
- A `main()` function.
- An `if __name__ == "__main__"` guard.

Run it directly and import it from another module. Record the
differences.

### Lab 7 — Diagnose circular imports

Create two modules that import each other and reproduce a partially
initialized module error.

Refactor the code by moving shared behavior into a third module or
injecting dependencies through function arguments.

### Lab 8 — Module shadowing investigation

Create a local file with a name that conflicts with a standard-library
module in a temporary project.

Inspect which module is imported and its `__file__` value. Rename the
file and verify the corrected import in a fresh interpreter.

### Lab 9 — Build a command-line package

Create a package with `__main__.py` and `cli.py`.

Requirements:

- Accept a name from command-line arguments.
- Call a service function.
- Display a result.
- Keep the CLI separate from the business logic.
- Run using `python -m package_name`.

### Lab 10 — Build a `src`-layout library

Create a project with:

``` text
project/
    pyproject.toml
    src/
        text_tools/
            __init__.py
            normalize.py
    tests/
        test_normalize.py
```

Install it in editable mode and run tests. Verify that the import works
from outside the source directory.

### Lab 11 — Package a resource file

Add a template file to a package. Read it using `importlib.resources`.

Build a wheel and verify that the resource is included and can be
accessed after installation.

### Lab 12 — Build and inspect distributions

Configure project metadata in `pyproject.toml`.

Build a wheel and source distribution. Inspect the `dist/` directory,
install the wheel in a clean virtual environment, and import the
installed package.

------------------------------------------------------------------------

## 23. Conceptual review questions

1.  What is a Python module?
2.  What is a package?
3.  How does a regular package differ from a namespace package?
4.  What is the difference between a distribution package and an import
    package?
5.  What is the difference between `import module` and
    `from module import name`?
6.  Why are wildcard imports generally discouraged?
7.  What is the purpose of `__all__`?
8.  What is a module namespace?
9.  What does `sys.modules` contain?
10. What is the purpose of `sys.path`?
11. How does the current working directory differ from the script
    directory?
12. What are finders, loaders, and module specifications?
13. Why can importing a module execute code?
14. Why is a module cached?
15. What does `importlib.reload()` do, and what does it not update
    automatically?
16. What is module shadowing?
17. What does `__init__.py` do?
18. When should a namespace package be used?
19. What is the difference between absolute and relative imports?
20. Why can relative imports fail when a file is run directly?
21. What is the purpose of `if __name__ == "__main__"`?
22. What does `python -m package` execute?
23. What causes circular imports?
24. Why should import-time side effects be minimized?
25. What is the purpose of a `src` layout?
26. What is the role of `pyproject.toml`?
27. What is the difference between a wheel and a source distribution?
28. Why should a project use a virtual environment?
29. How can `importlib.resources` access package data?
30. Why should dynamic imports be restricted when names come from
    untrusted input?

------------------------------------------------------------------------

## 24. Predict the output

Predict the output or exception before executing each example.

### Question 1 — Module alias

``` python
import math as mathematics

print(mathematics.sqrt(81))
```

### Question 2 — Main guard

``` python
print("Before guard")

if __name__ == "__main__":
    print("Main execution")
```

Predict the output when run directly and explain what changes when
imported.

### Question 3 — Module cache

Assume `sample.py` contains:

``` python
print("Initializing sample")
```

What is printed by:

``` python
import sample
import sample
```

in one interpreter process?

### Question 4 — Name binding

``` python
value = 10

from math import sqrt as root

print(root(49))
print(value)
```

### Question 5 — Shadowing

A project contains a file named `random.py`. What may happen when
another file in that project executes:

``` python
import random
print(random.__file__)
```

### Question 6 — Package execution

A package contains `__main__.py` with:

``` python
print("Package entry point")
```

What happens when the package is run using:

``` bash
python -m package_name
```

### Question 7 — Relative import

A module inside a package contains:

``` python
from .helpers import clean
```

Why may this fail when the file is executed directly by path?

### Question 8 — Reloading

``` python
from settings import APP_NAME
import settings
import importlib

importlib.reload(settings)
print(APP_NAME)
```

Why might `APP_NAME` still refer to the previously imported object?

------------------------------------------------------------------------

## 25. Debugging exercises

Identify the cause and correct each example.

### Exercise 1 — Wrong import name

``` python
import math_tools

print(add(2, 3))
```

Assume `add` is defined in `math_tools.py`.

### Exercise 2 — Wildcard import collision

``` python
from module_a import *
from module_b import *

print(format_value("hello"))
```

Both modules define `format_value`. Refactor the imports to make the
origin explicit.

### Exercise 3 — Shadowing a standard library module

A project has this structure:

``` text
project/
    json.py
    app.py
```

`app.py` imports `json` and expects `json.loads()`.

Explain the failure and fix the naming conflict.

### Exercise 4 — Direct execution of a package module

``` text
project/
    app/
        __init__.py
        helpers.py
        cli.py
```

`cli.py` contains:

``` python
from .helpers import run
```

The command `python app/cli.py` fails. Explain why and provide the
package execution command.

### Exercise 5 — Circular dependency

Two modules import each other’s functions at module level. Refactor the
dependency graph to remove the cycle.

### Exercise 6 — Import-time side effect

``` python
# service.py
connection = connect_to_database()
```

Explain why importing `service` can unexpectedly access the database.
Refactor it so initialization is explicit.

### Exercise 7 — Wrong interpreter

A package is installed, but the script reports `ModuleNotFoundError`.

Print `sys.executable`, inspect the environment, and use `python -m pip`
with the same interpreter to diagnose the issue.

### Exercise 8 — Missing package resource

A template exists in the source checkout but is missing after wheel
installation. Explain why source-tree presence does not guarantee
inclusion in a distribution. Configure package data and use
`importlib.resources`.

------------------------------------------------------------------------

## 26. Programming challenges

1.  Design a package for a calculator with separate arithmetic,
    validation, and CLI modules.
2.  Create a package exposing a stable public API while keeping helper
    functions internal by convention.
3.  Build a plugin loader using `importlib` and a strict allowlist.
4.  Create a command-line package runnable with `python -m`.
5.  Refactor a single-file application into modules with one
    responsibility each.
6.  Build a `src`-layout library with tests and type hints.
7.  Build and inspect both a wheel and source distribution.
8.  Write a diagnostic script that reports an imported module’s name,
    origin, package, and loader.
9.  Demonstrate and resolve a circular import without relying on
    arbitrary import-order changes.
10. Create a package that includes and reads text templates using
    `importlib.resources`.
11. Design a namespace package split across two independently
    installable distributions.
12. Create an application architecture in which domain logic does not
    import the CLI or database implementation.
13. Add optional dependencies through project metadata and handle their
    absence gracefully.
14. Write a README with environment setup, installation, execution, and
    testing instructions.
15. Create a clean-environment release checklist for a reusable Python
    library.

------------------------------------------------------------------------

## 27. Chapter checkpoint

- [ ] Explain modules, packages, submodules, and distributions.
- [ ] Create and import a custom module.
- [ ] Use aliases and selected-name imports.
- [ ] Avoid unnecessary wildcard imports.
- [ ] Explain module namespaces and common module attributes.
- [ ] Inspect `sys.modules` and `sys.path`.
- [ ] Explain import finders, loaders, and specifications.
- [ ] Diagnose module shadowing.
- [ ] Create a regular package with `__init__.py`.
- [ ] Understand namespace packages.
- [ ] Use absolute and relative imports correctly.
- [ ] Explain `__name__` and the main guard.
- [ ] Run modules and packages using `python -m`.
- [ ] Diagnose and refactor circular imports.
- [ ] Minimize import-time side effects.
- [ ] Design a maintainable project structure.
- [ ] Understand flat and `src` layouts.
- [ ] Configure basic project metadata in `pyproject.toml`.
- [ ] Use virtual environments and `python -m pip`.
- [ ] Explain wheels and source distributions.
- [ ] Access package resources using `importlib.resources`.
- [ ] Build and test an installable project.

------------------------------------------------------------------------

## 28. Summary

Modules provide reusable namespaces for Python code. Packages organize
related modules and create a hierarchy of import names. Python’s import
system locates modules through finders and loaders, caches loaded module
objects in `sys.modules`, and uses search locations such as `sys.path`
to resolve many filesystem imports.

A regular package commonly contains `__init__.py`, while namespace
packages can combine portions from multiple locations without an
`__init__.py` at the namespace level. Absolute imports name dependencies
from the top-level import namespace; relative imports express
relationships within a package and require package context.

The `__name__ == "__main__"` guard separates importable definitions from
executable startup behavior. The `python -m` command is the preferred
way to execute many package modules because it preserves package
context.

Good architecture keeps modules cohesive, imports predictable,
dependencies directed, and initialization explicit. Avoid circular
imports, module shadowing, wildcard imports, and expensive import-time
side effects.

For reusable projects, understand the `src` layout, virtual
environments, `pyproject.toml`, package resources, and distribution
artifacts. A successful import from a development checkout is not
sufficient proof that a package is correctly built; test the installed
wheel in a clean environment.

The goal is a project whose structure communicates its design and whose
modules can be imported, tested, reused, and distributed reliably.

------------------------------------------------------------------------

## 29. Further reading

Use official documentation as the primary reference:

- Python Tutorial — Modules:
  https://docs.python.org/3/tutorial/modules.html
- Python Language Reference — The import system:
  https://docs.python.org/3/reference/import.html
- Python Standard Library — `importlib`:
  https://docs.python.org/3/library/importlib.html
- Python Standard Library — `importlib.resources`:
  https://docs.python.org/3/library/importlib.resources.html
- Python Standard Library — `sys`:
  https://docs.python.org/3/library/sys.html
- Python Packaging User Guide: https://packaging.python.org/
- Python Packaging User Guide — `pyproject.toml`:
  https://packaging.python.org/en/latest/guides/writing-pyproject-toml/
- Python Packaging User Guide — Packaging Python Projects:
  https://packaging.python.org/en/latest/tutorials/packaging-projects/
- Python Packaging User Guide — src layout vs flat layout:
  https://packaging.python.org/en/latest/discussions/src-layout-vs-flat-layout/
- Python Standard Library — `venv`:
  https://docs.python.org/3/library/venv.html
- Python Standard Library — `unittest`:
  https://docs.python.org/3/library/unittest.html

------------------------------------------------------------------------

**End of Chapter 10**
