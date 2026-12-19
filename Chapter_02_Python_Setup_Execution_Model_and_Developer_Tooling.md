# Chapter 02 — Python Setup, Execution Model and Developer Tooling

------------------------------------------------------------------------

## Chapter learning objectives

By the end of this chapter, you will be able to:

1.  Distinguish Python language, Python implementations, interpreters,
    and installations.
2.  Install and verify Python on macOS, Windows, and Linux.
3.  Understand PATH, executable discovery, launchers, and interpreter
    selection.
4.  Run Python code through the REPL, scripts, modules, and command-line
    options.
5.  Explain the high-level CPython source-to-bytecode execution
    pipeline.
6.  Inspect code objects, bytecode, interpreter metadata, and
    compilation behavior.
7.  Understand source files, `.pyc` files, `__pycache__`, and cache
    invalidation at a high level.
8.  Explain the module import system and `sys.path`.
9.  Understand the roles of `site`, `sysconfig`, environment variables,
    and startup customization.
10. Create and manage isolated virtual environments.
11. Use `pip` responsibly and understand package installation locations.
12. Pin, inspect, upgrade, and uninstall dependencies.
13. Understand requirements files, constraints, and reproducible
    environment practices.
14. Configure VS Code or another IDE to use the intended interpreter.
15. Use the debugger, logging, tracebacks, and diagnostic commands.
16. Apply formatting, linting, type checking, testing, and coverage
    tools.
17. Profile code to identify performance bottlenecks.
18. Build a clean, repeatable Python project workflow.

------------------------------------------------------------------------

# Part I — Python Installations and Interpreter Selection

## 1. Language, implementation, interpreter and environment

These terms are related, but they describe different things.

### 1.1 Python language

Python is a programming language with a defined syntax and semantics.
The language specifies how constructs such as expressions, functions,
classes, exceptions, and imports behave.

### 1.2 Python implementation

An implementation is software that executes Python programs.

Common implementations include:

- **CPython** — the standard and most widely deployed implementation,
  written primarily in C.
- **PyPy** — an implementation with a just-in-time compilation system.
- **Jython** — targets the Java platform.
- **IronPython** — targets the .NET platform.

Most mainstream tutorials, packages, and development environments assume
CPython unless stated otherwise.

### 1.3 Interpreter

An interpreter executable runs Python code. Examples include:

``` bash
python
python3
```

The command name alone does not prove which interpreter will run. It
depends on PATH, launchers, shell configuration, and the active
environment.

### 1.4 Python environment

A Python environment is the interpreter and associated package
installation context used by a project. A virtual environment isolates
project packages from other environments.

### 1.5 Why these distinctions matter

A computer may have:

- An operating-system-managed Python.
- A separately installed CPython.
- A Homebrew Python installation.
- A Python installation managed by `pyenv`.
- Multiple virtual environments.
- An IDE configured to use a different interpreter from the terminal.

Many “module not found” and version mismatch errors are
interpreter-selection problems rather than defects in the Python code.

------------------------------------------------------------------------

## 2. Check the current Python installation

Start by checking the interpreter version.

macOS/Linux:

``` bash
python3 --version
python --version
```

Windows:

``` powershell
py --version
python --version
```

The `python` command may not exist, or it may refer to a different
installation. Do not assume `python` and `python3` are interchangeable.

### 2.1 Inspect the interpreter from Python

Run:

``` bash
python3 -c "import sys; print(sys.version)"
python3 -c "import sys; print(sys.executable)"
python3 -c "import sys; print(sys.implementation)"
```

Important attributes:

| Attribute            | Meaning                                     |
|----------------------|---------------------------------------------|
| `sys.version`        | Human-readable version/build information    |
| `sys.version_info`   | Structured version tuple                    |
| `sys.executable`     | Executable path for the running interpreter |
| `sys.implementation` | Implementation details                      |
| `sys.platform`       | Platform identifier                         |
| `sys.prefix`         | Prefix of the active environment            |
| `sys.base_prefix`    | Prefix of the base Python installation      |

A useful diagnostic script:

``` python
import platform
import sys

print("Version:", sys.version)
print("Version tuple:", sys.version_info)
print("Executable:", sys.executable)
print("Implementation:", sys.implementation.name)
print("Platform:", sys.platform)
print("Machine:", platform.machine())
print("OS:", platform.platform())
print("Environment prefix:", sys.prefix)
print("Base prefix:", sys.base_prefix)
```

### 2.2 Check whether a virtual environment is active

A common test is:

``` python
import sys

in_virtual_environment = sys.prefix != sys.base_prefix
print(in_virtual_environment)
```

This is a useful indicator for standard `venv` environments. More
specialized Python environments may have additional behavior, so inspect
the executable and environment configuration too.

------------------------------------------------------------------------

## 3. PATH and executable discovery

The operating system searches directories listed in the `PATH`
environment variable when you type a command.

### 3.1 macOS and Linux

``` bash
echo "$PATH"
which python3
command -v python3
type -a python3
```

- `command -v` asks the shell how a command resolves.
- `type -a` can show aliases, functions, and multiple executable
  candidates.
- `which` is common, but shell built-ins provide more reliable
  command-resolution information.

### 3.2 Windows PowerShell

``` powershell
$env:Path
Get-Command python
Get-Command py
where.exe python
```

### 3.3 Why PATH order matters

If multiple directories contain a command with the same name, the first
matching executable found according to command-resolution rules is
typically selected.

A stale or unexpected PATH entry can cause:

- An old Python version to run.
- A global interpreter to run instead of a virtual environment.
- A package installation to target a different interpreter.
- IDE and terminal behavior to differ.

### 3.4 Prefer interpreter-qualified package commands

Instead of relying on an unqualified `pip` command, use:

``` bash
python -m pip --version
python -m pip install requests
```

This asks the selected `python` interpreter to execute its associated
`pip` module.

On systems where the interpreter command is `python3`, use:

``` bash
python3 -m pip --version
```

This reduces the chance of installing a package into the wrong
environment.

------------------------------------------------------------------------

## 4. Installing Python

Use an official or trusted distribution method appropriate to the
operating system and project.

### 4.1 macOS

Check for Python 3:

``` bash
python3 --version
```

If using Homebrew:

``` bash
brew update
brew install python
```

Verify:

``` bash
python3 --version
python3 -m pip --version
python3 -c "import sys; print(sys.executable)"
```

The official Python macOS installer is also available from:

https://www.python.org/downloads/macos/

On Apple Silicon and Intel Macs, installation paths can differ. Avoid
hardcoding an interpreter path in project documentation when a portable
command or environment activation is sufficient.

### 4.2 Windows

Download Python from:

https://www.python.org/downloads/windows/

The Python launcher is commonly available as `py`.

Verify:

``` powershell
py --version
py -0p
py -m pip --version
```

`py -0p` lists Python installations known to the launcher on supported
installations.

If PATH configuration is needed, use the installer options or Windows
environment-variable settings deliberately. Avoid adding multiple
conflicting Python directories without understanding their order.

### 4.3 Linux

On Debian/Ubuntu-based distributions:

``` bash
sudo apt update
sudo apt install python3 python3-pip python3-venv
```

Verify:

``` bash
python3 --version
python3 -m pip --version
python3 -m venv --help
```

Other distributions use different package managers.

Do not remove or replace the distribution-managed Python installation
casually. Operating-system tools may depend on it. Prefer virtual
environments for project dependencies.

### 4.4 Installation verification checklist

- [ ] Python starts successfully.
- [ ] The version is supported by the project.
- [ ] `sys.executable` points to the expected interpreter.
- [ ] `pip` is associated with that interpreter.
- [ ] A virtual environment can be created.
- [ ] A test script runs from the intended terminal.
- [ ] The IDE can select the same interpreter.

------------------------------------------------------------------------

## 5. Choosing a Python version

A project should specify the Python versions it supports.

Consider:

- Dependency compatibility.
- Production runtime availability.
- Security support.
- Language features required.
- Deployment platform constraints.
- CI and developer workstation consistency.

Inspect the version programmatically:

``` python
import sys

if sys.version_info < (3, 10):
    raise RuntimeError("This project requires Python 3.10 or newer")
```

A project-level version declaration is useful, but it does not install
Python automatically. Version managers, CI configuration, container
images, or platform configuration must provide the interpreter.

Do not use an old tutorial’s version requirement blindly. Check the
current official release and support information.

------------------------------------------------------------------------

# Part II — Ways to Execute Python

## 6. Interactive execution: the REPL

REPL stands for Read–Eval–Print Loop.

Start an interactive session:

``` bash
python
```

or:

``` bash
python3
```

Then enter statements:

``` python
>>> 2 + 3
5
>>> name = "Python"
>>> print(name)
Python
```

The REPL is useful for:

- Testing a small expression.
- Inspecting types and objects.
- Trying library APIs.
- Exploring exceptions.
- Learning language behavior.

### 6.1 REPL state

Names created during a session remain available until they are deleted
or the session ends.

``` python
>>> total = 100
>>> total + 25
125
```

A new REPL session starts with a new interactive namespace, apart from
startup configuration and imported modules.

### 6.2 Exit the REPL

Use:

``` python
exit()
```

Keyboard shortcuts differ by platform and terminal. On Unix-like
systems, end-of-file is commonly Ctrl-D; on Windows, Ctrl-Z followed by
Enter is commonly used.

### 6.3 REPL limitations

The REPL is not a substitute for a structured project. Large programs
should be stored in files, version-controlled, tested, and run in a
repeatable environment.

------------------------------------------------------------------------

## 7. Running a Python script

Create `hello.py`:

``` python
print("Hello from a Python script")
```

Run:

``` bash
python hello.py
```

or:

``` bash
python3 hello.py
```

On Windows:

``` powershell
py hello.py
```

The command launches a Python process, executes the file as the main
program, and exits when execution finishes or an unhandled exception
terminates it.

### 7.1 The `__name__` variable

When a file is run as the top-level program, its `__name__` is set to
`"__main__"`.

``` python
def main():
    print("Program started")


if __name__ == "__main__":
    main()
```

When the file is imported as a module, `__name__` is normally the
module’s import name instead.

This pattern separates reusable definitions from script-specific startup
behavior.

### 7.2 Command-line arguments

The `sys.argv` list contains the command-line arguments supplied to a
script.

``` python
import sys

print("Script:", sys.argv[0])
print("Arguments:", sys.argv[1:])
```

Run:

``` bash
python greet.py Ada
```

For more sophisticated command-line interfaces, use the `argparse`
module.

------------------------------------------------------------------------

## 8. Running modules with `-m`

Python can execute a module as a script using `-m`.

Examples:

``` bash
python -m http.server
python -m pip --version
python -m venv .venv
```

This is often preferable to guessing a module’s file path because Python
resolves the module using its import system.

### 8.1 Script path versus module execution

| Invocation                 | Meaning                                       |
|----------------------------|-----------------------------------------------|
| `python file.py`           | Execute the specified file as the main script |
| `python -m package.module` | Locate and execute a module as `__main__`     |
| `python -c "code"`         | Execute a command string                      |
| `python -`                 | Read program source from standard input       |

The import path and `sys.path[0]` behavior can differ between these
modes. This matters in packages and when running tests.

### 8.2 Execute a command string

``` bash
python -c "print(10 * 5)"
```

Useful for diagnostics and small one-off tasks. Avoid using complicated
multi-line application logic in shell command strings.

### 8.3 Run code from standard input

``` bash
python -
```

Python reads code from standard input until end-of-file.

This is useful in shell pipelines, although scripts are easier to
maintain for repeatable tasks.

------------------------------------------------------------------------

## 9. Important interpreter command-line options

Python offers useful command-line options.

| Option              | Purpose                                         | Example                   |
|---------------------|-------------------------------------------------|---------------------------|
| `-V` or `--version` | Print version                                   | `python -V`               |
| `-c`                | Execute command string                          | `python -c "print(1)"`    |
| `-m`                | Run a module                                    | `python -m pip --version` |
| `-i`                | Enter interactive mode after running a script   | `python -i app.py`        |
| `-O`                | Enable basic optimization and remove assertions | `python -O app.py`        |
| `-B`                | Do not write `.pyc` files                       | `python -B app.py`        |
| `-u`                | Unbuffer standard streams                       | `python -u app.py`        |
| `-E`                | Ignore `PYTHON*` environment variables          | `python -E app.py`        |
| `-I`                | Run in isolated mode                            | `python -I app.py`        |
| `-S`                | Do not automatically import `site`              | `python -S app.py`        |
| `-X`                | Set implementation-specific options             | `python -X dev app.py`    |

Options can have significant effects. Read the official command-line
documentation before using them in production.

### 9.1 Development mode

``` bash
python -X dev app.py
```

Development mode enables additional runtime checks and warnings intended
to help detect problems during development. Exact behavior can vary by
Python version.

### 9.2 Optimization and assertions

``` bash
python -O app.py
```

Optimization can remove `assert` statements. Therefore, assertions must
not be used for input validation, authorization, or other checks that
must always execute.

------------------------------------------------------------------------

# Part III — CPython Execution Model

## 10. High-level source-to-execution pipeline

In CPython, Python source is parsed and compiled into code objects
containing bytecode. The CPython evaluation machinery executes that
bytecode.

A simplified model:

<box border radius="lg" padding={3} gap={2} align="center">
<box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="100%" align="center">
**Source code**

    <text color="secondary" size="xs">.py text</text>

</box> <icon name="arrow-down" color="secondary"/>
<box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="100%" align="center">
**Lexing and parsing**

    <text color="secondary" size="xs">Tokens and syntax structure</text>

</box> <icon name="arrow-down" color="secondary"/>
<box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="100%" align="center">
**Compilation**

    <text color="secondary" size="xs">Code objects and bytecode</text>

</box> <icon name="arrow-down" color="secondary"/>
<box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="100%" align="center">
**CPython evaluation**

    <text color="secondary" size="xs">Bytecode execution by the runtime</text>

</box> <icon name="arrow-down" color="secondary"/>
<box background="rgba(34,197,94,0.10)" radius="md" padding={3} width="100%" align="center">
**Observable behavior**

    <text color="secondary" size="xs">Output, state changes, I/O, exceptions</text>

</box> </box>

This is a conceptual view, not a complete description of every internal
implementation stage. CPython internals evolve between releases.

### 10.1 Lexing and parsing

The source text is analyzed according to Python’s lexical and
grammatical rules.

- Lexical analysis identifies tokens such as names, operators, literals,
  and keywords.
- Parsing checks whether the token sequence follows the grammar and
  builds an internal syntax representation.

Invalid syntax is rejected before the program can execute normally.

### 10.2 Compilation

The compiler transforms the parsed representation into code objects.

A code object contains information such as:

- Bytecode instructions.
- Constants.
- Referenced names.
- Local-variable metadata.
- Source location information.
- Other execution metadata.

### 10.3 Evaluation

The CPython runtime executes code objects. Function calls create
execution frames with the state needed to evaluate function code.

The exact internal frame and evaluation implementation is
version-dependent. Treat bytecode and frame internals as implementation
details, not stable application interfaces.

------------------------------------------------------------------------

## 11. Inspecting bytecode with `dis`

The `dis` module disassembles Python code objects into bytecode
instructions.

``` python
import dis


def add(left, right):
    return left + right


dis.dis(add)
```

The output shows instructions used by the current interpreter version.

### 11.1 Bytecode is version-specific

Do not memorize a particular bytecode listing as a permanent language
rule.

- Instructions can change between Python versions.
- Adaptive specialization can affect runtime behavior and displayed
  details.
- Different Python implementations may use different execution
  mechanisms.
- Bytecode is not a stable interchange format for application code.

Use `dis` to understand and investigate, not to write code that depends
on internal opcodes.

### 11.2 Inspect a code object

``` python
def calculate(value):
    multiplier = 2
    return value * multiplier


code = calculate.__code__

print(code.co_name)
print(code.co_varnames)
print(code.co_names)
print(code.co_consts)
print(code.co_argcount)
```

These attributes expose useful code-object metadata. Some code-object
details are implementation- or version-sensitive.

------------------------------------------------------------------------

## 12. The `compile()`, `eval()` and `exec()` functions

Python provides built-in functions for compiling and executing code
dynamically.

### 12.1 `compile()`

``` python
source = "result = 10 + 20"
code = compile(source, "<example>", "exec")

namespace = {}
exec(code, namespace)

print(namespace["result"])
```

The third argument specifies the compilation mode:

- `"exec"` — a sequence of statements.
- `"eval"` — a single expression.
- `"single"` — a single interactive statement.

### 12.2 `eval()`

`eval()` evaluates an expression:

``` python
result = eval("10 + 20")
print(result)
```

### 12.3 `exec()`

`exec()` executes a suite of statements:

``` python
namespace = {}

exec("x = 10\ny = 20\nresult = x + y", namespace)

print(namespace["result"])
```

### 12.4 Security warning

Never pass untrusted input directly to `eval()` or `exec()`.

Dynamic execution can run arbitrary Python code with the permissions of
the current process. Restricting globals or built-ins is not a
general-purpose secure sandbox.

For user-defined formulas, configuration, or filters, design a
constrained parser or use a safe, purpose-built expression language.

------------------------------------------------------------------------

## 13. Bytecode cache and `__pycache__`

When appropriate, CPython can cache compiled bytecode in `.pyc` files,
commonly inside a directory named `__pycache__`.

Example project:

``` text
project/
├── main.py
├── helpers.py
└── __pycache__/
    └── helpers.cpython-3xx.pyc
```

The exact filename includes interpreter-related information and varies
by version and implementation.

### 13.1 Why cache bytecode?

The cache can avoid repeating some compilation work when importing
modules.

It does not mean Python programs are distributed as portable `.pyc`
files by default. Source code remains the normal development format.

### 13.2 Cache validation

Python uses cache metadata and invalidation rules to determine whether
cached bytecode is usable. Timestamp-based and hash-based cache modes
exist.

Do not manually edit `.pyc` files.

### 13.3 Control bytecode writing

Run without writing bytecode cache files:

``` bash
python -B app.py
```

Or set the relevant environment variable before launching Python:

``` bash
PYTHONDONTWRITEBYTECODE=1 python app.py
```

The setting affects cache writing, not the fundamental fact that CPython
compiles source for execution.

------------------------------------------------------------------------

# Part IV — Modules, Imports and Startup

## 14. What is a module?

A module is a unit of Python code that can be imported.

A module is commonly represented by a `.py` file:

``` text
project/
├── main.py
└── calculator.py
```

`calculator.py`:

``` python
def add(left, right):
    return left + right
```

`main.py`:

``` python
import calculator

print(calculator.add(10, 20))
```

Run from the project directory:

``` bash
python main.py
```

### 14.1 Import forms

``` python
import math
import math as mathematics
from math import sqrt
from math import sqrt as square_root
```

Prefer explicit imports. Wildcard imports can make it difficult to
determine where names came from:

``` python
# Usually avoid in application modules:
# from math import *
```

### 14.2 A module executes during import

When a module is imported for the first time in a process, its top-level
code is executed to initialize the module.

``` python
print("module initialization")
```

If this statement is at the top level, it runs when the module is
imported.

Keep import-time side effects small. Avoid starting servers, opening
long-lived connections, or performing expensive work merely because a
module is imported.

### 14.3 Module caching

Imported modules are normally cached in `sys.modules`.

``` python
import sys
import math

print("math" in sys.modules)
```

Subsequent imports generally reuse the cached module object rather than
executing its top-level code again.

------------------------------------------------------------------------

## 15. The module search path: `sys.path`

Python searches locations in `sys.path` to locate importable modules and
packages.

``` python
import sys

for path in sys.path:
    print(path)
```

The contents depend on execution mode, environment, installation, and
startup configuration.

### 15.1 Inspect import resolution

``` python
import importlib.util

spec = importlib.util.find_spec("json")
print(spec)
```

This can help identify where an importable module is found.

### 15.2 Why imports fail

Common causes:

- The package is not installed in the active interpreter.
- The wrong virtual environment is active.
- The module name is misspelled.
- A local file shadows a standard-library or third-party module.
- The project is launched from an unexpected directory.
- The package layout or import path is incorrect.

### 15.3 Avoid shadowing standard-library modules

Do not name a project file:

``` text
random.py
json.py
typing.py
logging.py
```

These names can shadow standard-library modules and create confusing
import errors.

Use descriptive project-specific names.

------------------------------------------------------------------------

## 16. Packages and `__init__.py`

A package organizes related modules.

Example:

``` text
shop/
├── __init__.py
├── pricing.py
└── inventory.py
```

Import:

``` python
from shop.pricing import calculate_total
```

A traditional regular package includes `__init__.py`. Python also
supports namespace packages, which can span multiple directories and do
not require `__init__.py` in every package directory.

### 16.1 Package initialization

Code in `__init__.py` runs when the package is imported. Keep package
initialization predictable and avoid unnecessary side effects.

### 16.2 Absolute and relative imports

Absolute import:

``` python
from shop.pricing import calculate_total
```

Relative import inside a package:

``` python
from .pricing import calculate_total
```

Relative imports depend on package context. A file run directly as a
standalone script may not have the package context required for relative
imports.

For package applications, module execution with
`python -m package.module` is often appropriate.

------------------------------------------------------------------------

## 17. Startup behavior and environment variables

Python startup can be influenced by command-line options, environment
variables, and site initialization.

Useful environment variables include:

| Variable                  | Purpose                                            |
|---------------------------|----------------------------------------------------|
| `PATH`                    | Operating-system command discovery                 |
| `PYTHONPATH`              | Adds locations to the module search path           |
| `PYTHONHOME`              | Influences Python prefix discovery                 |
| `PYTHONUTF8`              | Controls UTF-8 mode behavior                       |
| `PYTHONDONTWRITEBYTECODE` | Prevents writing `.pyc` files                      |
| `PYTHONUNBUFFERED`        | Requests unbuffered standard streams               |
| `VIRTUAL_ENV`             | Common activation marker for a virtual environment |

The exact behavior and supported variables are documented by Python.

### 17.1 Use `PYTHONPATH` carefully

`PYTHONPATH` can add import locations:

macOS/Linux:

``` bash
export PYTHONPATH="$PWD/src"
```

PowerShell:

``` powershell
$env:PYTHONPATH = "$PWD\src"
```

This can be useful in controlled development or deployment environments,
but globally setting it can cause accidental import conflicts.

Prefer packaging and correct project execution practices over permanent
global path modifications.

### 17.2 The `site` module

During normal startup, Python typically imports `site`, which helps
configure site-specific paths and processes site customization.

Inspect:

``` bash
python -m site
```

The `-S` option disables automatic `site` import for diagnostic or
specialized use. It is not a normal setting for everyday application
execution.

------------------------------------------------------------------------

# Part V — Virtual Environments and Package Management

## 18. Why virtual environments are necessary

Suppose two projects require incompatible versions of the same
dependency.

- Project A requires library version 1.
- Project B requires library version 2.

Installing both versions into one shared package directory can create
conflicts.

A virtual environment gives each project an isolated package
installation context.

### 18.1 Create a virtual environment

From the project root:

``` bash
python -m venv .venv
```

If the intended interpreter is `python3`:

``` bash
python3 -m venv .venv
```

### 18.2 Activate on macOS/Linux

``` bash
source .venv/bin/activate
```

### 18.3 Activate in Windows PowerShell

``` powershell
.venv\Scripts\Activate.ps1
```

In Windows Command Prompt:

``` bat
.venv\Scripts\activate.bat
```

PowerShell execution-policy settings may prevent activation scripts from
running. Follow your organization’s security policy; an alternative is
to invoke the environment’s interpreter directly.

### 18.4 Use the environment without activation

macOS/Linux:

``` bash
.venv/bin/python --version
.venv/bin/python -m pip --version
```

Windows:

``` powershell
.venv\Scripts\python.exe --version
.venv\Scripts\python.exe -m pip --version
```

Activation mainly adjusts shell environment variables and command
lookup. It is not required if the environment’s interpreter is invoked
directly.

### 18.5 Deactivate

``` bash
deactivate
```

This restores the shell’s previous command environment.

### 18.6 Verify the environment

``` bash
python -c "import sys; print(sys.executable)"
python -c "import sys; print(sys.prefix); print(sys.base_prefix)"
```

The executable should point inside `.venv` when the environment is
active.

### 18.7 Do not commit the virtual environment

A `.venv` directory is machine- and environment-specific. It is normally
recreated from project configuration rather than committed to version
control.

Add it to `.gitignore`:

``` gitignore
.venv/
__pycache__/
*.py[cod]
```

------------------------------------------------------------------------

## 19. Understanding `pip`

`pip` is the standard package installer commonly used for Python
packages from the Python Package Index (PyPI) and other configured
indexes.

Check its version and location:

``` bash
python -m pip --version
```

The output identifies the `pip` version and installation location.

### 19.1 Install a package

``` bash
python -m pip install requests
```

### 19.2 Install a specific version

``` bash
python -m pip install "requests==2.32.3"
```

The version shown is an example pin, not a recommendation that every
project should use that exact release.

### 19.3 Upgrade a package

``` bash
python -m pip install --upgrade requests
```

### 19.4 Uninstall a package

``` bash
python -m pip uninstall requests
```

### 19.5 Inspect installed packages

``` bash
python -m pip list
python -m pip show requests
python -m pip check
```

`pip check` checks whether installed distributions have compatible
declared dependencies.

### 19.6 Search package information

Use PyPI’s website or package documentation to evaluate a package. Do
not install a package solely because its name looks familiar.

Check:

- Maintainer and project identity.
- Documentation.
- Release history.
- Supported Python versions.
- License.
- Security and maintenance status.
- Dependency tree.
- Whether it is the intended package rather than a similarly named
  project.

------------------------------------------------------------------------

## 20. Requirements files and dependency declarations

A requirements file records packages to install.

Example `requirements.txt`:

``` text
requests==2.32.3
```

Install:

``` bash
python -m pip install -r requirements.txt
```

### 20.1 Version specifiers

Common examples:

``` text
package==1.2.3
package>=1.2
package>=1.2,<2.0
package~=1.4
```

These express different compatibility policies. A range is not the same
as an exact reproducible lock.

### 20.2 Freeze the current environment

``` bash
python -m pip freeze
```

Save output:

``` bash
python -m pip freeze > requirements.txt
```

This records installed distributions and versions, but it may include
transitive dependencies and environment-specific packages. A frozen
output is not automatically a well-designed dependency policy.

### 20.3 Direct versus transitive dependencies

- A **direct dependency** is one your project intentionally uses.
- A **transitive dependency** is installed because another package
  depends on it.

For maintainability, distinguish the dependencies your project relies on
directly from the complete resolved environment.

### 20.4 Constraints files

A constraints file limits versions selected by the installer without
necessarily declaring that every listed package is a direct requirement.

Example `constraints.txt`:

``` text
urllib3<3
```

Install requirements with constraints:

``` bash
python -m pip install -r requirements.txt -c constraints.txt
```

Use constraints to apply consistent version limits across environments
or projects.

### 20.5 Reproducibility

A reproducible environment requires more than a package list. Consider:

- Python implementation and version.
- Operating system and architecture.
- Direct dependency declarations.
- Resolved dependency versions.
- Package index and artifact availability.
- Native system libraries.
- Build tools.
- Environment variables and configuration.
- Installation procedure.

For complex production applications, use a dependency and lock-file
workflow appropriate to the project, and test it in clean environments.

------------------------------------------------------------------------

## 21. Editable installs and project packaging preview

When developing a package, an editable installation allows Python to
import the package from the working source tree.

A modern project may contain:

``` text
my-project/
├── pyproject.toml
└── src/
    └── my_package/
        └── __init__.py
```

Install in editable mode:

``` bash
python -m pip install -e .
```

This is useful during development because source edits are reflected
without reinstalling the package in many common workflows.

Packaging metadata and build configuration will be studied in a
dedicated chapter. Editable installation behavior depends on the build
backend.

------------------------------------------------------------------------

# Part VI — Developer Tooling

## 22. Choosing an editor or IDE

A development environment should make it easy to:

- Navigate source files.
- Select the correct interpreter.
- Run scripts and tests.
- Inspect errors.
- Set breakpoints.
- Manage virtual environments.
- Format and lint code.
- Use source control.

Common options include:

- Visual Studio Code.
- PyCharm.
- IDLE.
- Vim or Neovim with suitable plugins.
- Other editors configured for Python.

The editor does not determine the Python language version by itself. It
must be configured to use the intended interpreter.

------------------------------------------------------------------------

## 23. Visual Studio Code setup

A typical VS Code workflow:

1.  Install VS Code.
2.  Install Microsoft’s Python extension.
3.  Open the project directory.
4.  Create or select the project’s virtual environment.
5.  Open the Command Palette.
6.  Choose **Python: Select Interpreter**.
7.  Select the interpreter inside `.venv`.
8.  Open a `.py` file and run it.
9.  Configure debugging and testing as needed.

### 23.1 Verify the selected interpreter

Use the integrated terminal:

``` bash
python -c "import sys; print(sys.executable)"
```

Compare it with the interpreter selected in VS Code.

If the paths differ, the terminal may not have activated the same
environment or the editor may be using a different interpreter.

### 23.2 Workspace settings

Project-specific editor settings can be stored in a `.vscode` directory.
Avoid committing machine-specific absolute paths unless the team has a
deliberate reason.

### 23.3 Editor is not the runtime

The editor launches or connects to a Python interpreter. Runtime errors
are produced by Python and the executed program, not by the editor’s
syntax highlighting.

------------------------------------------------------------------------

## 24. Debugging with `pdb`

Python’s built-in debugger is `pdb`.

Insert:

``` python
breakpoint()
```

Example:

``` python
def calculate_total(price, quantity):
    breakpoint()
    return price * quantity


print(calculate_total(100, 3))
```

When execution reaches the breakpoint, the debugger pauses.

### 24.1 Common `pdb` commands

| Command         | Meaning                                     |
|-----------------|---------------------------------------------|
| `n`             | Execute the next line                       |
| `s`             | Step into a function                        |
| `r`             | Continue until the current function returns |
| `c`             | Continue execution                          |
| `p expression`  | Print an expression                         |
| `pp expression` | Pretty-print an expression                  |
| `l`             | List nearby source                          |
| `w`             | Show the stack                              |
| `b`             | Set a breakpoint                            |
| `cl`            | Clear a breakpoint                          |
| `q`             | Quit the debugger                           |

The exact command context matters. Use `help` or `help command` inside
`pdb` for details.

### 24.2 Conditional breakpoints

A conditional breakpoint pauses only when a condition is true.

In `pdb`, a breakpoint can be created with a condition using its
breakpoint commands. Graphical IDE debuggers also support conditional
breakpoints.

### 24.3 Debugging principles

- Reproduce the failure consistently.
- Inspect actual values and types.
- Step through the relevant path.
- Avoid changing several things at once.
- Add a regression test after fixing the defect.

------------------------------------------------------------------------

## 25. Logging instead of excessive print statements

The `logging` module supports severity levels and configurable output.

``` python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s: %(message)s",
)

logger = logging.getLogger(__name__)

logger.debug("Detailed diagnostic information")
logger.info("Application started")
logger.warning("Unexpected but recoverable condition")
logger.error("Operation failed")
```

Common levels:

| Level      | Purpose                                         |
|------------|-------------------------------------------------|
| `DEBUG`    | Detailed diagnostic information                 |
| `INFO`     | Normal application events                       |
| `WARNING`  | Unexpected or potentially problematic condition |
| `ERROR`    | Operation failed                                |
| `CRITICAL` | Severe failure requiring immediate attention    |

Use parameterized logging:

``` python
logger.info("Processed %d records", record_count)
```

Avoid logging secrets, passwords, authentication tokens, or sensitive
personal data.

------------------------------------------------------------------------

## 26. Formatting with Black

A formatter applies consistent source-code formatting.

Black is a widely used opinionated Python formatter.

Install in a development environment:

``` bash
python -m pip install black
```

Format a file:

``` bash
python -m black app.py
```

Check without modifying:

``` bash
python -m black --check .
```

Formatting reduces style debates and improves consistency. It does not
prove that code is correct.

------------------------------------------------------------------------

## 27. Linting with Ruff

Ruff is a fast Python linter and can also provide formatting
functionality.

Install:

``` bash
python -m pip install ruff
```

Lint:

``` bash
python -m ruff check .
```

Apply safe fixes where appropriate:

``` bash
python -m ruff check --fix .
```

Format:

``` bash
python -m ruff format .
```

A team should choose and configure a consistent toolchain. Avoid running
multiple formatters with conflicting rules.

------------------------------------------------------------------------

## 28. Static type checking

Python supports optional type annotations.

``` python
def calculate_total(price: float, quantity: int) -> float:
    return price * quantity
```

Type annotations do not normally enforce types at runtime by themselves.
Static type checkers analyze code and report potential inconsistencies.

Mypy is one such tool.

Install:

``` bash
python -m pip install mypy
```

Run:

``` bash
python -m mypy .
```

A type checker is most useful when the project has a deliberate
annotation strategy and configuration.

------------------------------------------------------------------------

## 29. Testing with `unittest` and `pytest`

Tests verify expected behavior.

### 29.1 Standard-library `unittest`

Create `test_calculator.py`:

``` python
import unittest


def add(left, right):
    return left + right


class TestAdd(unittest.TestCase):
    def test_positive_numbers(self):
        self.assertEqual(add(2, 3), 5)

    def test_negative_numbers(self):
        self.assertEqual(add(-2, -3), -5)


if __name__ == "__main__":
    unittest.main()
```

Run:

``` bash
python -m unittest
```

### 29.2 pytest

Install:

``` bash
python -m pip install pytest
```

Example:

``` python
def add(left, right):
    return left + right


def test_add():
    assert add(2, 3) == 5
```

Run:

``` bash
python -m pytest
```

### 29.3 Test categories

- Unit tests — verify a small unit in isolation.
- Integration tests — verify interactions between components.
- End-to-end tests — verify a complete workflow.
- Regression tests — ensure a previously fixed defect does not return.

Testing strategy and test design will be covered in more depth later.

------------------------------------------------------------------------

## 30. Code coverage

Coverage tools estimate which parts of a program were executed during
tests.

Install coverage.py:

``` bash
python -m pip install coverage
```

Run tests with coverage:

``` bash
python -m coverage run -m pytest
python -m coverage report
python -m coverage html
```

Coverage is a diagnostic metric, not proof of correctness. A line can
execute without its behavior being adequately tested.

------------------------------------------------------------------------

## 31. Profiling and performance measurement

Do not optimize based only on intuition. Measure the program.

### 31.1 `timeit`

Use `timeit` for small code fragments:

``` bash
python -m timeit "sum(range(1000))"
```

Or in Python:

``` python
import timeit

elapsed = timeit.timeit(
    "sum(range(1000))",
    number=10_000,
)

print(elapsed)
```

### 31.2 `cProfile`

Profile a script:

``` bash
python -m cProfile -s cumulative app.py
```

This reports function-call profiling statistics.

### 31.3 `tracemalloc`

Trace Python memory allocations:

``` python
import tracemalloc

tracemalloc.start()

data = [number * number for number in range(100_000)]

current, peak = tracemalloc.get_traced_memory()

print("Current:", current)
print("Peak:", peak)

tracemalloc.stop()
```

`tracemalloc` does not represent every native allocation or the complete
resident memory of the process.

### 31.4 Measurement discipline

- Use representative input sizes.
- Run multiple measurements.
- Distinguish startup cost from steady-state cost.
- Profile before optimizing.
- Re-run tests after optimization.
- Compare readability and maintenance cost as well as speed.

------------------------------------------------------------------------

# Part VII — Project Structure and Reproducible Workflow

## 32. A practical project layout

A small application can begin with:

``` text
inventory-app/
├── README.md
├── pyproject.toml
├── .gitignore
├── src/
│   └── inventory_app/
│       ├── __init__.py
│       └── main.py
└── tests/
    └── test_main.py
```

A `src` layout helps separate importable package code from the
repository root. Packaging configuration determines how it is installed
and discovered.

### 32.1 `.gitignore`

Example:

``` gitignore
.venv/
__pycache__/
*.py[cod]
.pytest_cache/
.mypy_cache/
.ruff_cache/
.coverage
htmlcov/
dist/
build/
*.egg-info/
```

Adjust it to the tools and artifacts used by the project.

### 32.2 README contents

A useful README explains:

- Project purpose.
- Supported Python versions.
- Setup instructions.
- Environment creation.
- Dependency installation.
- How to run the application.
- How to run tests.
- Configuration requirements.
- Known limitations.

------------------------------------------------------------------------

## 33. Example development workflow

A repeatable local workflow might look like this.

### Step 1 — Create a project

``` bash
mkdir inventory-app
cd inventory-app
```

### Step 2 — Create a virtual environment

``` bash
python3 -m venv .venv
```

### Step 3 — Activate it

macOS/Linux:

``` bash
source .venv/bin/activate
```

Windows PowerShell:

``` powershell
.venv\Scripts\Activate.ps1
```

### Step 4 — Upgrade installer tooling when appropriate

``` bash
python -m pip install --upgrade pip
```

### Step 5 — Install development tools

``` bash
python -m pip install pytest ruff mypy
```

### Step 6 — Write code and tests

Keep application code and tests in their intended directories.

### Step 7 — Run quality checks

``` bash
python -m ruff check .
python -m ruff format --check .
python -m mypy .
python -m pytest
```

Tool configuration may be needed before all checks pass.

### Step 8 — Record dependencies

Use a deliberate project dependency and lock strategy. For a simple
learning project, a requirements file may be enough; production projects
should use a workflow that records both direct requirements and a
reproducible resolution.

### Step 9 — Verify from a clean environment

Create a fresh environment and repeat installation and tests. This
detects undeclared dependencies that were present only on the original
machine.

------------------------------------------------------------------------

## 34. Security and supply-chain hygiene

Python packages are executable code. Installing a package can run build
or installation-related code depending on the packaging mechanism and
environment.

Good practices:

- Install from trusted indexes.
- Verify package identity before installation.
- Review maintainership and release history.
- Avoid unnecessary dependencies.
- Keep dependencies updated according to a tested policy.
- Use hashes or trusted lock mechanisms where appropriate.
- Do not install packages globally with elevated privileges without a
  clear reason.
- Avoid running untrusted code with production credentials.
- Protect private package index credentials.
- Scan dependencies using approved security tooling.
- Test upgrades before deploying them.

A package name alone does not establish trustworthiness.

------------------------------------------------------------------------

## 35. Common setup and tooling problems

| Symptom                                | Likely cause                                                | Diagnostic or correction                                             |
|----------------------------------------|-------------------------------------------------------------|----------------------------------------------------------------------|
| `python` not found                     | Python is not on PATH or command differs                    | Try `python3` or Windows `py`; inspect command resolution            |
| Wrong Python version                   | Another interpreter is selected                             | Inspect `sys.executable` and version                                 |
| `pip` installs to unexpected location  | `pip` belongs to another interpreter                        | Use `python -m pip`                                                  |
| `ModuleNotFoundError`                  | Package absent from active environment or import path issue | Check interpreter, package installation, and module name             |
| Works in terminal but not IDE          | IDE uses another interpreter                                | Select the intended environment in IDE                               |
| Virtual environment activation fails   | Shell policy or activation command mismatch                 | Use correct shell command or invoke environment interpreter directly |
| Local module shadows standard library  | Conflicting filename                                        | Rename the local file and clear stale caches if needed               |
| Import works only from one directory   | Project layout or launch mode issue                         | Use package structure and correct `python -m` invocation             |
| Permission error during installation   | Wrong environment or restricted location                    | Use a virtual environment; follow system policy                      |
| Package has no compatible distribution | Python/platform version or package support mismatch         | Check package metadata and supported wheels                          |
| Different results across machines      | Environment drift                                           | Pin dependencies and test a clean setup                              |
| Bytecode file appears in project       | Normal import cache generation                              | Ignore `__pycache__` in version control                              |

------------------------------------------------------------------------

## 36. Practical labs

Complete the labs in a dedicated project directory. Record the exact
commands used and verify the interpreter path at each stage.

### Lab 1 — Python installation audit

Write a script that reports:

- Python version.
- Implementation name.
- Executable path.
- Platform.
- Architecture.
- Prefix and base prefix.

Run it from the system interpreter and a virtual environment. Compare
the output.

### Lab 2 — PATH investigation

On your operating system:

- Display PATH.
- Locate Python executables.
- List all visible Python command candidates.
- Explain which executable is selected.
- Demonstrate how changing PATH order can change command resolution in a
  controlled shell session.

### Lab 3 — REPL versus script

Perform the same calculation in the REPL and a `.py` file.

Explain the differences in state, repeatability, and execution
lifecycle.

### Lab 4 — Command-line arguments

Create a script that accepts a name and a number from `sys.argv`.

Requirements:

- Print the script name.
- Print the supplied arguments.
- Handle missing arguments.
- Explain why `argparse` is preferable for a larger CLI.

### Lab 5 — `-c`, `-m` and `-i`

Run small examples using all three options.

Document what each option does and identify one practical use case.

### Lab 6 — Inspect bytecode

Create a function with arithmetic and a conditional.

Use `dis.dis()` to inspect it. Record the Python version and explain why
the exact bytecode should not be treated as stable across versions.

### Lab 7 — Code object inspection

Inspect:

- `co_name`
- `co_varnames`
- `co_names`
- `co_consts`
- `co_argcount`

Explain what each field reveals for a small function.

### Lab 8 — Import investigation

Create two modules in a project.

Requirements:

- Import one from the other.
- Inspect `sys.path`.
- Inspect `sys.modules`.
- Use `importlib.util.find_spec()`.
- Demonstrate and then fix a module-shadowing problem.

### Lab 9 — Virtual environment lifecycle

Create a `.venv`, activate it, inspect `sys.executable`, install one
package, run a script, deactivate, and verify the global environment is
unchanged.

### Lab 10 — Package management

Practice:

- `pip install`
- `pip show`
- `pip list`
- `pip freeze`
- `pip check`
- `pip uninstall`

Use a disposable virtual environment.

### Lab 11 — VS Code interpreter configuration

Open a project in VS Code, select its virtual environment, run a script,
and verify that the integrated terminal and editor use the intended
interpreter.

### Lab 12 — Debugging with `pdb`

Create a function with a deliberate logic error. Use `breakpoint()` and
the `pdb` commands to inspect values and locate the defect.

### Lab 13 — Logging

Replace diagnostic `print()` calls in a small application with the
`logging` module. Configure levels and a consistent message format.

### Lab 14 — Quality toolchain

Install Ruff, pytest, and mypy in a development environment.

Run linting, formatting checks, tests, and type checking. Fix the
reported issues and document which problems each tool can and cannot
detect.

### Lab 15 — Profiling

Create a program with two implementations of the same task. Use `timeit`
or `cProfile` to compare them. Explain the limits of the measurement.

### Lab 16 — Reproducible project

Create a small package with:

- `src` layout.
- Virtual environment.
- Dependency declarations.
- README.
- `.gitignore`.
- Tests.
- Formatting and linting configuration.

Recreate it from scratch in a fresh environment.

------------------------------------------------------------------------

## 37. Conceptual review questions

1.  What is the difference between the Python language and a Python
    implementation?
2.  What is CPython?
3.  What does `sys.executable` report?
4.  Why can a machine have multiple Python installations?
5.  What is PATH?
6.  Why does PATH order matter?
7.  Why is `python -m pip` often safer than `pip`?
8.  What is the difference between an interpreter and a virtual
    environment?
9.  What is a REPL?
10. What are the advantages and limitations of interactive execution?
11. What happens when a Python script is executed?
12. What does `__name__ == "__main__"` mean?
13. What is the purpose of `sys.argv`?
14. What does `python -m` do?
15. What is the difference between `python file.py` and
    `python -m package.module`?
16. What does the `-c` option do?
17. What is bytecode?
18. What is a code object?
19. What is the role of the CPython evaluation machinery?
20. Why is bytecode version-specific?
21. What does `dis` do?
22. What do `compile()`, `eval()`, and `exec()` do?
23. Why is evaluating untrusted input with `eval()` dangerous?
24. What is `__pycache__`?
25. Why should `.pyc` files generally not be edited manually?
26. What is a Python module?
27. What happens when a module is imported for the first time?
28. What is `sys.modules`?
29. What does `sys.path` contain?
30. What can cause `ModuleNotFoundError`?
31. What is a package?
32. What is the purpose of `__init__.py`?
33. What is a namespace package?
34. What is the difference between absolute and relative imports?
35. What is the purpose of the `site` module?
36. What does `PYTHONPATH` do?
37. Why should global `PYTHONPATH` changes be used carefully?
38. Why are virtual environments useful?
39. What does activation change?
40. Is activation required to use a virtual environment?
41. Why should `.venv` normally be excluded from version control?
42. What is pip?
43. What is the difference between a direct and transitive dependency?
44. What does `pip freeze` report?
45. Why is a frozen requirements file not necessarily a complete
    reproducibility strategy?
46. What is a constraints file?
47. What is an editable installation?
48. Why must an IDE select the correct interpreter?
49. What is a breakpoint?
50. What is the difference between debugging and logging?
51. What are the common logging levels?
52. What is the difference between formatting and linting?
53. What does a static type checker do?
54. What is the difference between unit and integration tests?
55. What does code coverage measure?
56. Why is high coverage not proof of correctness?
57. What does `cProfile` measure?
58. What does `tracemalloc` measure, and what does it not measure?
59. Why should performance be measured before optimization?
60. What is dependency supply-chain hygiene?

------------------------------------------------------------------------

## 38. Predict the output or behavior

For each question, predict the result and explain the reason. Where the
result depends on the environment, state the relevant assumption.

### Question 1 — Interpreter identity

``` python
import sys

print(sys.implementation.name)
print(sys.executable)
print(sys.version_info.major)
```

Which line is portable in meaning, and which value is machine-specific?

### Question 2 — Main module

``` python
print(__name__)
```

What is printed when the file is run directly? What is the usual value
when it is imported as a module named `sample`?

### Question 3 — Module cache

``` python
import sys
import math

print("math" in sys.modules)
```

Explain why this is normally true after the import.

### Question 4 — Bytecode inspection

``` python
import dis

def add(a, b):
    return a + b

dis.dis(add)
```

Will the exact instruction listing necessarily be identical across
Python versions? Explain.

### Question 5 — Environment prefixes

``` python
import sys

print(sys.prefix == sys.base_prefix)
```

What does `True` commonly indicate for a standard CPython installation?
What does `False` commonly indicate?

### Question 6 — Import shadowing

A project contains a file named `random.py`, and another module executes
`import random`.

Explain why the import may load the project file rather than the
standard-library module.

### Question 7 — Package command association

Compare:

``` bash
pip --version
python -m pip --version
```

Why might the reported installation locations differ?

### Question 8 — Assertions and optimization

``` python
assert 2 + 2 == 5
print("continued")
```

What happens during normal execution? What changes when the script is
run with `python -O`?

------------------------------------------------------------------------

## 39. Debugging exercises

For each exercise, identify the underlying environment or tooling issue
and demonstrate a reliable correction.

### Exercise 1 — Wrong interpreter

A developer installs a package successfully, but the program raises
`ModuleNotFoundError`.

The terminal reports one Python executable while the IDE reports
another.

Diagnose the mismatch and make both tools use the project environment.

### Exercise 2 — Wrong pip

``` bash
pip install requests
python app.py
```

The package is not importable.

Show how to verify which `pip` and Python were used, then install
through the intended interpreter.

### Exercise 3 — Missing virtual environment module

``` bash
python -m venv .venv
```

The command fails because the environment support is unavailable in the
current installation.

Identify the operating-system-specific package or installation issue and
correct it without replacing system Python.

### Exercise 4 — Broken PATH assumption

A shell runs an unexpected Python version.

Use command-resolution tools to identify all candidates and explain how
to correct the selected interpreter.

### Exercise 5 — Module shadowing

A project defines `json.py`, and importing `json` behaves unexpectedly.

Rename the conflicting file, inspect `sys.modules`, and explain why a
fresh process may be needed.

### Exercise 6 — Incorrect direct execution of package module

A module uses a relative import but fails when executed as a file path.

Reorganize the invocation and run it using `python -m` from the correct
package context.

### Exercise 7 — Missing dependency declaration

A program works on the author’s machine but fails in a fresh virtual
environment.

Identify the undeclared dependency and update the project’s dependency
setup.

### Exercise 8 — Accidental global installation

A developer installs project packages into the system interpreter.

Move the project to a virtual environment and verify package locations.

### Exercise 9 — Inconsistent formatting

Two contributors repeatedly produce different formatting.

Configure one formatter and a check command that can run locally and in
CI.

### Exercise 10 — Tests pass only from one directory

A test suite works when run from the repository root but fails when
invoked elsewhere.

Inspect the project layout, import configuration, and test command. Make
the test workflow reproducible.

------------------------------------------------------------------------

## 40. Programming and tooling challenges

1.  Build a Python environment audit script that reports interpreter,
    implementation, version, executable, platform, prefixes, and
    selected environment variables.
2.  Create a command-line utility that accepts arguments using
    `argparse`.
3.  Create a multi-module project and demonstrate module initialization
    and import caching.
4.  Build a package with regular package imports and a separate
    experiment using a namespace package.
5.  Write a script that reports where a requested module would be
    imported from using `importlib.util.find_spec()`.
6.  Build a disposable environment manager script that creates a virtual
    environment and installs a requirements file.
7.  Create a dependency audit report using `pip list`, `pip show`, and
    `pip check`.
8.  Configure Ruff and pytest for a small package.
9.  Add type annotations and configure mypy for the package.
10. Write unit and integration tests and generate a coverage report.
11. Profile a data-processing script with `cProfile` and identify its
    most expensive functions.
12. Use `tracemalloc` to compare two implementations’ tracked allocation
    peaks.
13. Create a project README that allows another developer to recreate
    the environment.
14. Build a simple CI workflow that installs dependencies, runs linting,
    type checks, and tests.
15. Recreate the entire project in a clean environment without relying
    on globally installed packages.

------------------------------------------------------------------------

## 41. Chapter checkpoint

- [ ] Distinguish Python language, implementation, interpreter, and
  environment.
- [ ] Identify the active Python executable.
- [ ] Understand PATH and command resolution.
- [ ] Install Python using an appropriate operating-system method.
- [ ] Verify Python version and implementation.
- [ ] Run code in the REPL and from script files.
- [ ] Use `python -c`, `python -m`, and command-line arguments.
- [ ] Explain the `__main__` pattern.
- [ ] Describe CPython’s source-to-bytecode execution pipeline.
- [ ] Inspect bytecode with `dis`.
- [ ] Understand code objects and the limits of bytecode stability.
- [ ] Explain `.pyc` files and `__pycache__`.
- [ ] Understand modules, packages, imports, and `sys.path`.
- [ ] Diagnose module shadowing and import errors.
- [ ] Create, activate, verify, and deactivate virtual environments.
- [ ] Use `python -m pip` to manage packages.
- [ ] Distinguish direct and transitive dependencies.
- [ ] Understand requirements and constraints files.
- [ ] Configure an IDE to use the correct interpreter.
- [ ] Debug with `pdb` and use structured logging.
- [ ] Run formatting, linting, type checking, and tests.
- [ ] Measure coverage, runtime, and memory with appropriate tools.
- [ ] Create a reproducible project layout and setup procedure.
- [ ] Apply basic package security and supply-chain hygiene.

------------------------------------------------------------------------

## 42. Summary

A reliable Python development environment begins with understanding the
distinction between the language, its implementation, the interpreter
executable, and the environment in which packages are installed. PATH
and interpreter selection determine which Python runs. Always verify the
active executable, especially when multiple installations or IDEs are
involved.

Python can execute code interactively, from scripts, from modules, or
from command strings. In CPython, source code is parsed and compiled
into code objects containing bytecode, which the runtime evaluates.
Bytecode and many interpreter internals are version-specific and should
be inspected for learning rather than treated as stable application
interfaces.

The import system locates modules through configured search paths and
caches imported modules. Correct project layout and execution mode
prevent many import problems. Virtual environments isolate dependencies,
while `pip` manages package installation. Reliable dependency management
requires deliberate declarations, tested versions, and clean-environment
verification.

Professional tooling includes editors, debuggers, logging, formatters,
linters, static type checkers, test frameworks, coverage tools, and
profilers. Each tool addresses a different quality concern. None
replaces thoughtful design and testing.

The practical objective is reproducibility: another developer or CI
runner should be able to create the intended environment, install
declared dependencies, run the application, and execute its checks using
documented steps.

------------------------------------------------------------------------

## 43. Further reading

Use official documentation as the authoritative reference. Tool behavior
and command-line options can change between releases.

### Python installation and execution

- Python downloads: https://www.python.org/downloads/
- Python Tutorial: https://docs.python.org/3/tutorial/
- Using Python on Unix platforms:
  https://docs.python.org/3/using/unix.html
- Using Python on Windows: https://docs.python.org/3/using/windows.html
- Command-line and environment:
  https://docs.python.org/3/using/cmdline.html
- Python runtime services: https://docs.python.org/3/library/sys.html

### Compilation and imports

- Python execution model:
  https://docs.python.org/3/reference/executionmodel.html
- `dis` module: https://docs.python.org/3/library/dis.html
- `compile`, `eval`, and `exec`:
  https://docs.python.org/3/library/functions.html
- Import system: https://docs.python.org/3/reference/import.html
- `importlib`: https://docs.python.org/3/library/importlib.html
- `site`: https://docs.python.org/3/library/site.html
- `sysconfig`: https://docs.python.org/3/library/sysconfig.html

### Environments and packages

- `venv`: https://docs.python.org/3/library/venv.html
- Python Packaging User Guide: https://packaging.python.org/
- pip documentation: https://pip.pypa.io/en/stable/
- PyPI: https://pypi.org/
- `pyproject.toml` specification:
  https://packaging.python.org/en/latest/specifications/pyproject-toml/

### Developer tools

- VS Code Python documentation:
  https://code.visualstudio.com/docs/languages/python
- Python `pdb`: https://docs.python.org/3/library/pdb.html
- Python logging: https://docs.python.org/3/library/logging.html
- Black: https://black.readthedocs.io/
- Ruff: https://docs.astral.sh/ruff/
- mypy: https://mypy.readthedocs.io/
- pytest: https://docs.pytest.org/
- coverage.py: https://coverage.readthedocs.io/
- Python profiling: https://docs.python.org/3/library/profile.html
- `timeit`: https://docs.python.org/3/library/timeit.html
- `tracemalloc`: https://docs.python.org/3/library/tracemalloc.html

------------------------------------------------------------------------

**End of Chapter 02**
