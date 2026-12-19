# Chapter 11 — Files, Directories, Serialization and Data Formats

------------------------------------------------------------------------

## Chapter learning objectives

After completing this chapter, you will be able to:

1.  Explain files, directories, paths, file descriptors, and file
    objects.
2.  Open, read, write, append, and safely close files.
3.  Choose correct file modes and understand text versus binary I/O.
4.  Use context managers and understand why `with` is essential for
    reliable resource management.
5.  Work with paths portably using `pathlib`.
6.  Create, inspect, traverse, copy, move, and delete directories and
    files.
7.  Understand character encodings, Unicode, newline handling, and
    decoding errors.
8.  Process large files efficiently using iteration and chunked reads.
9.  Read and write binary data.
10. Distinguish serialization from deserialization.
11. Use JSON for interoperable structured data.
12. Process CSV files correctly, including quoted fields and newline
    handling.
13. Understand the risks of `pickle` and other executable serialization
    formats.
14. Work with common formats such as TOML, INI, XML, and YAML at an
    appropriate level.
15. Use temporary files, atomic replacement, and safe file-writing
    patterns.
16. Handle filesystem errors and validate untrusted paths.
17. Build reliable file-processing utilities and test them.

------------------------------------------------------------------------

## 1. Files, directories and filesystem concepts

A **file** is a named unit of data stored by a filesystem. A
**directory** is a container that organizes filesystem entries,
including files and other directories.

Python provides high-level APIs for filesystem operations while relying
on the operating system to perform the underlying work.

### 1.1 File versus file object

These terms are related but different:

| Term            | Meaning                                                                       |
|-----------------|-------------------------------------------------------------------------------|
| File            | Persistent filesystem object containing data                                  |
| Path            | A name or location used to identify a filesystem object                       |
| File object     | Python object used to access an opened stream                                 |
| File descriptor | Low-level operating-system handle for an open file                            |
| Directory       | Filesystem container for entries                                              |
| File mode       | Rules governing how a file is opened                                          |
| Encoding        | Mapping between text characters and bytes                                     |
| Serialization   | Converting an in-memory object into a storable or transferable representation |

A path does not mean the file is currently open. A file object
represents an active stream opened using a path or another source.

### 1.2 Absolute and relative paths

An absolute path identifies a location from the filesystem root or
volume context.

Examples:

``` text
macOS/Linux: /Users/learner/project/data.txt
Windows:     C:\Users\Learner\project\data.txt
```

A relative path is interpreted relative to a base location, commonly the
process’s current working directory.

``` text
data/input.txt
../shared/config.json
```

Do not assume that a relative path is relative to the Python source
file. It is normally resolved relative to the process working directory
unless your code explicitly chooses another base.

### 1.3 Current working directory

``` python
import os
from pathlib import Path

print(os.getcwd())
print(Path.cwd())
```

Change the process working directory only when the application genuinely
needs to do so:

``` python
os.chdir("/tmp")
```

Changing the working directory affects relative-path resolution for the
entire process. In libraries, avoid changing it because it surprises
callers and can break unrelated code.

### 1.4 Filesystem paths are not ordinary strings

A path may contain separators, drive information, special components,
and platform-specific rules. Prefer `pathlib.Path` or `os.path` instead
of manually concatenating path strings.

Bad:

``` python
path = folder + "/" + filename
```

Better:

``` python
from pathlib import Path

path = Path(folder) / filename
```

------------------------------------------------------------------------

## 2. Opening files with `open()`

The built-in `open()` function opens a file and returns a file object.

``` python
file = open("notes.txt", "r", encoding="utf-8")
content = file.read()
file.close()
```

This works, but if an exception occurs before `close()`, the file may
remain open longer than intended. Prefer a context manager.

### 2.1 The `with` statement

``` python
with open("notes.txt", "r", encoding="utf-8") as file:
    content = file.read()

print(content)
```

When the `with` block exits, Python closes the file even if an exception
occurs inside the block.

### 2.2 Why context managers matter

An open file consumes an operating-system resource. Context managers
provide deterministic cleanup.

The file object implements the context management protocol through
`__enter__()` and `__exit__()`.

The conceptual pattern is:

``` python
manager = open("notes.txt", encoding="utf-8")
file = manager.__enter__()

try:
    content = file.read()
finally:
    manager.__exit__(None, None, None)
```

This is only a conceptual illustration. Use the actual `with` statement
rather than manually invoking these methods.

### 2.3 File modes

| Mode | Meaning                   | File must exist? | Existing content            |
|------|---------------------------|-----------------:|-----------------------------|
| `r`  | Read text                 |              Yes | Preserved                   |
| `w`  | Write text                |               No | Truncated if it exists      |
| `a`  | Append text               |               No | Preserved; writes go to end |
| `x`  | Create text exclusively   |               No | Fails if it exists          |
| `rb` | Read binary               |              Yes | Preserved                   |
| `wb` | Write binary              |               No | Truncated if it exists      |
| `ab` | Append binary             |               No | Preserved                   |
| `xb` | Create binary exclusively |               No | Fails if it exists          |
| `r+` | Read and write            |              Yes | Preserved                   |
| `w+` | Read and write            |               No | Truncated                   |
| `a+` | Read and append           |               No | Preserved; writes append    |

The default mode is `r`, and the default text encoding is
platform-dependent. For portable text files, specify `encoding="utf-8"`
explicitly.

### 2.4 Text mode versus binary mode

Text mode decodes bytes into strings and may perform newline
translation.

``` python
with open("message.txt", "r", encoding="utf-8") as file:
    text = file.read()
```

Binary mode returns bytes and does not decode text:

``` python
with open("image.png", "rb") as file:
    data = file.read()

print(type(data))  # <class 'bytes'>
```

Use binary mode for images, audio, archives, executables, and any data
format whose content must be handled as raw bytes.

### 2.5 File object properties

``` python
with open("notes.txt", "r", encoding="utf-8") as file:
    print(file.name)
    print(file.mode)
    print(file.closed)
```

After leaving the `with` block, the file object is closed.

------------------------------------------------------------------------

## 3. Reading text files

### 3.1 `read()`

Reads data from the current stream position.

``` python
with open("story.txt", "r", encoding="utf-8") as file:
    content = file.read()

print(content)
```

An optional size argument limits the number of characters read in text
mode:

``` python
with open("story.txt", encoding="utf-8") as file:
    first_part = file.read(100)
```

For large files, avoid reading the entire file into memory unless that
is intentional.

### 3.2 `readline()`

Reads one line, including its line terminator when present.

``` python
with open("story.txt", encoding="utf-8") as file:
    first_line = file.readline()
    second_line = file.readline()
```

At end-of-file, `readline()` returns an empty string.

### 3.3 `readlines()`

Reads all remaining lines into a list.

``` python
with open("story.txt", encoding="utf-8") as file:
    lines = file.readlines()
```

This is convenient for small files but consumes memory proportional to
the file size.

### 3.4 Iterate over a file

A file object is an iterator over its lines.

``` python
with open("large_log.txt", encoding="utf-8") as file:
    for line in file:
        process(line)
```

This is generally the preferred pattern for line-oriented files because
it reads incrementally.

### 3.5 Removing line endings

`strip()` removes whitespace from both ends, which may remove meaningful
spaces. If only the line terminator should be removed, use
`rstrip("\r\n")`.

``` python
with open("names.txt", encoding="utf-8") as file:
    for line in file:
        name = line.rstrip("\r\n")
        print(repr(name))
```

### 3.6 Reading with an explicit newline policy

The `newline` parameter controls text newline handling.

``` python
with open("data.txt", "r", encoding="utf-8", newline="") as file:
    text = file.read()
```

In ordinary text mode, universal newline handling recognizes common line
endings. Passing `newline=""` enables universal newline recognition
while returning line endings untranslated. This is especially useful
with the `csv` module.

------------------------------------------------------------------------

## 4. Writing and appending text files

### 4.1 Write with `write()`

``` python
with open("output.txt", "w", encoding="utf-8") as file:
    file.write("Hello, Python!\n")
    file.write("File handling is useful.\n")
```

`write()` returns the number of characters written in text mode. It does
not automatically add a newline.

### 4.2 Write multiple lines with `writelines()`

``` python
lines = [
    "First line\n",
    "Second line\n",
    "Third line\n",
]

with open("output.txt", "w", encoding="utf-8") as file:
    file.writelines(lines)
```

`writelines()` does not add line separators. Include them in the strings
when needed.

### 4.3 Append without deleting existing content

``` python
with open("application.log", "a", encoding="utf-8") as file:
    file.write("Application started\n")
```

Append mode is useful for logs and incremental records. For concurrent
multi-process logging, use a proper logging strategy rather than
assuming that arbitrary writes from many processes are safely
coordinated.

### 4.4 Exclusive creation

``` python
with open("unique_report.txt", "x", encoding="utf-8") as file:
    file.write("New report\n")
```

If the path already exists, Python raises `FileExistsError`. This is
useful when overwriting an existing file would be dangerous.

### 4.5 Read and write with update modes

Update modes such as `r+` allow both reading and writing. They require
careful handling of the file cursor.

``` python
with open("record.txt", "r+", encoding="utf-8") as file:
    existing = file.read()
    file.seek(0)
    file.write("Updated content")
```

When switching between reading and writing, explicitly manage the stream
position. In text streams, positions are not necessarily simple byte
offsets.

------------------------------------------------------------------------

## 5. File cursor, `tell()` and `seek()`

A file stream maintains a current position, often called the file
cursor.

### 5.1 `tell()`

Returns an opaque position indicator for the current stream position.

``` python
with open("story.txt", "r", encoding="utf-8") as file:
    print(file.tell())
    file.read(5)
    print(file.tell())
```

In text mode, the returned value should be treated as a position cookie,
not necessarily as a byte count.

### 5.2 `seek()`

Moves the stream position to a supported location.

``` python
with open("story.txt", "r", encoding="utf-8") as file:
    file.read(10)
    file.seek(0)
    print(file.read(5))
```

For binary streams, seeking relative to the beginning, current position,
or end is more straightforward:

``` python
with open("image.png", "rb") as file:
    file.seek(0, 2)  # Seek to end
    size = file.tell()
    print(size)
```

The `whence` values are:

| Value | Meaning             |
|------:|---------------------|
|   `0` | Beginning of stream |
|   `1` | Current position    |
|   `2` | End of stream       |

Text streams support more restricted seeking behavior. Do not assume
arbitrary byte offsets can be used safely in decoded text.

------------------------------------------------------------------------

## 6. Character encodings and text correctness

Text files store bytes. An encoding defines how those bytes represent
Unicode text.

### 6.1 Always choose an encoding deliberately

``` python
with open("report.txt", "w", encoding="utf-8") as file:
    file.write("नमस्ते — Python")
```

UTF-8 is a widely used encoding for interoperable text files.

### 6.2 Decoding errors

When bytes are not valid under the selected encoding, decoding can fail.

``` python
with open("unknown.txt", "r", encoding="utf-8") as file:
    text = file.read()
```

Possible `UnicodeDecodeError` indicates that the byte sequence could not
be decoded according to the specified encoding.

Do not randomly switch encodings until the file appears readable.
Determine the source format or encoding contract whenever possible.

### 6.3 Error handling policies

The `errors` parameter controls encoding and decoding error handling.

| Policy             | Behavior                                                                        |
|--------------------|---------------------------------------------------------------------------------|
| `strict`           | Raise an error; default behavior                                                |
| `ignore`           | Skip invalid data                                                               |
| `replace`          | Replace invalid sequences with a replacement character                          |
| `backslashreplace` | Represent problematic data using escape sequences during encoding               |
| `surrogateescape`  | Preserve undecodable bytes through surrogate code points in supported workflows |

Example:

``` python
with open("legacy.txt", "r", encoding="utf-8", errors="replace") as file:
    text = file.read()
```

Use lossy policies such as `ignore` or `replace` only when losing or
altering invalid data is acceptable.

### 6.4 Newline conventions

Common line endings:

| Convention | Representation | Common association                    |
|------------|----------------|---------------------------------------|
| LF         | `\n`           | Unix-like systems                     |
| CRLF       | `\r\n`         | Windows                               |
| CR         | `\r`           | Older systems and some legacy formats |

Python’s text mode normally performs universal newline handling when
reading. When writing, the `newline` parameter can control translation.

### 6.5 Byte order mark

A UTF-8 file may begin with a byte order mark (BOM). When reading files
that may include a UTF-8 BOM, `utf-8-sig` can consume it:

``` python
with open("export.csv", "r", encoding="utf-8-sig", newline="") as file:
    content = file.read()
```

Do not add or remove a BOM without considering the receiving
application’s requirements.

------------------------------------------------------------------------

## 7. Working with paths using `pathlib`

`pathlib` provides an object-oriented interface for filesystem paths.

``` python
from pathlib import Path

path = Path("data") / "reports" / "summary.txt"
print(path)
```

The `/` operator joins path components in a platform-aware way.

### 7.1 Path components

``` python
path = Path("/Users/learner/project/report.csv")

print(path.name)
print(path.stem)
print(path.suffix)
print(path.parent)
print(path.parts)
```

| Property | Example result           |
|----------|--------------------------|
| `name`   | `report.csv`             |
| `stem`   | `report`                 |
| `suffix` | `.csv`                   |
| `parent` | `/Users/learner/project` |
| `parts`  | Tuple of path components |

### 7.2 Resolve and absolute paths

``` python
path = Path("data/report.txt")

print(path.absolute())
print(path.resolve())
```

`resolve()` resolves the path as far as possible and normally removes
`..` components; it can also resolve symbolic links. Its exact behavior
can depend on whether the target exists and on platform semantics.

### 7.3 Existence and type checks

``` python
path = Path("data/report.txt")

print(path.exists())
print(path.is_file())
print(path.is_dir())
```

These checks are useful, but filesystem state can change between
checking and using a path. This is a time-of-check/time-of-use race. For
critical operations, attempt the operation and handle its specific
exceptions.

### 7.4 Create directories

``` python
Path("output/reports").mkdir(parents=True, exist_ok=True)
```

- `parents=True` creates missing parent directories.
- `exist_ok=True` avoids an error if the directory already exists.

### 7.5 List directory entries

``` python
folder = Path("data")

for entry in folder.iterdir():
    print(entry.name, "directory" if entry.is_dir() else "file")
```

`iterdir()` is not recursive.

### 7.6 Glob patterns

``` python
for path in Path("logs").glob("*.log"):
    print(path)
```

Recursive pattern:

``` python
for path in Path("project").rglob("*.py"):
    print(path)
```

Glob patterns are useful for matching filenames, but do not treat them
as a security boundary.

### 7.7 Rename and replace

``` python
source = Path("old_name.txt")
destination = Path("new_name.txt")

source.rename(destination)
```

`replace()` replaces the destination where supported:

``` python
source.replace(destination)
```

Understand overwrite behavior and platform differences before using
these operations on important files.

### 7.8 Delete files and directories

``` python
Path("temporary.txt").unlink()
Path("empty_folder").rmdir()
```

`rmdir()` removes an empty directory only. For recursive directory
deletion, `shutil.rmtree()` exists, but it is destructive and must be
used with carefully validated paths.

------------------------------------------------------------------------

## 8. Filesystem operations with `os` and `shutil`

`pathlib` is usually the clearest path interface. The `os` and `shutil`
modules provide additional filesystem operations.

### 8.1 `os` operations

``` python
import os

print(os.getcwd())
print(os.listdir("."))
```

Create a directory:

``` python
os.makedirs("output/reports", exist_ok=True)
```

Rename a path:

``` python
os.rename("old.txt", "new.txt")
```

### 8.2 Copy files with `shutil`

``` python
import shutil

shutil.copy2("source.txt", "backup/source.txt")
```

`copy2()` attempts to preserve metadata such as modification times.
`copy()` copies file contents and permission mode where supported.

### 8.3 Copy directories

``` python
shutil.copytree("source_folder", "backup_folder")
```

By default, the destination must not already exist. The `dirs_exist_ok`
option can allow copying into an existing directory.

### 8.4 Move files

``` python
shutil.move("report.txt", "archive/report.txt")
```

Depending on source and destination filesystems, a move may be
implemented as a rename or as copy-and-delete.

### 8.5 Disk usage

``` python
usage = shutil.disk_usage(".")
print("Total:", usage.total)
print("Used:", usage.used)
print("Free:", usage.free)
```

### 8.6 Walk a directory tree

``` python
import os

for root, directories, files in os.walk("project"):
    print("Directory:", root)
    for filename in files:
        print("  ", filename)
```

For new code, `Path.rglob()` is often simpler for basic recursive
matching. `os.walk()` is useful when you need to modify traversal, prune
directories, or process directory and file lists separately.

------------------------------------------------------------------------

## 9. Handling filesystem exceptions

Filesystem operations can fail for many reasons.

| Exception            | Typical cause                                                            |
|----------------------|--------------------------------------------------------------------------|
| `FileNotFoundError`  | Required path does not exist                                             |
| `FileExistsError`    | Exclusive creation or directory creation conflicts with an existing path |
| `PermissionError`    | Insufficient permissions                                                 |
| `IsADirectoryError`  | A file operation was attempted on a directory                            |
| `NotADirectoryError` | A path component expected to be a directory is not                       |
| `IsADirectoryError`  | Attempted to open a directory as a regular file                          |
| `OSError`            | General operating-system-level failure                                   |

Example:

``` python
from pathlib import Path

path = Path("input.txt")

try:
    content = path.read_text(encoding="utf-8")
except FileNotFoundError:
    print("Input file does not exist")
except PermissionError:
    print("Permission denied")
except OSError as error:
    print(f"Filesystem error: {error}")
```

Catch the narrowest useful exception. Avoid catching `Exception` around
an entire file-processing workflow unless you can handle all possible
failures meaningfully.

------------------------------------------------------------------------

## 10. Processing large files efficiently

Reading an entire large file can consume excessive memory.

### 10.1 Line-by-line processing

``` python
def count_nonempty_lines(path: Path) -> int:
    count = 0

    with path.open("r", encoding="utf-8") as file:
        for line in file:
            if line.strip():
                count += 1

    return count
```

### 10.2 Chunked binary reads

``` python
def copy_in_chunks(source: Path, destination: Path, chunk_size: int = 1024 * 1024) -> None:
    with source.open("rb") as input_file, destination.open("wb") as output_file:
        while chunk := input_file.read(chunk_size):
            output_file.write(chunk)
```

This limits memory usage to approximately the chunk size plus buffering
overhead.

### 10.3 Streaming and generators

``` python
def read_records(path: Path):
    with path.open("r", encoding="utf-8") as file:
        for line in file:
            yield line.rstrip("\r\n")
```

Important: a generator that owns a file keeps the file open while
iteration is active. Ensure the generator is fully consumed or otherwise
closed. For complex resource ownership, expose a context-managed reader
or keep the file context in the caller.

### 10.4 Memory mapping

The `mmap` module maps file contents into a process address space and
can be useful for certain large-file workloads.

``` python
import mmap

with open("data.bin", "r+b") as file:
    with mmap.mmap(file.fileno(), length=0, access=mmap.ACCESS_READ) as mapped:
        print(mapped[:16])
```

Memory mapping is not automatically faster or safer for every workload.
It introduces constraints around file size, mapping lifetime, and
concurrent modification.

------------------------------------------------------------------------

## 11. Binary file handling

Binary files contain bytes rather than decoded text.

### 11.1 `bytes` and `bytearray`

- `bytes` is immutable.
- `bytearray` is mutable.

``` python
data = b"Python"
mutable = bytearray(data)

mutable[0] = ord("J")
print(mutable)  # bytearray(b'Jython')
```

### 11.2 Copy a binary file

``` python
from pathlib import Path
import shutil

shutil.copyfile(Path("source.bin"), Path("copy.bin"))
```

### 11.3 Read binary data in chunks

``` python
with open("archive.zip", "rb") as file:
    while chunk := file.read(8192):
        process(chunk)
```

### 11.4 Structuring binary records with `struct`

The `struct` module converts between Python values and fixed-layout
binary data.

``` python
import struct

packed = struct.pack(">Ih", 300, -12)
print(packed)

number, offset = struct.unpack(">Ih", packed)
print(number, offset)
```

The format prefix `>` specifies big-endian byte order and standard
sizes. Use an explicit byte order for portable binary protocols.

| Prefix | Byte order                                    |
|--------|-----------------------------------------------|
| `<`    | Little-endian                                 |
| `>`    | Big-endian                                    |
| `!`    | Network byte order (big-endian)               |
| `=`    | Native byte order, standard sizes             |
| `@`    | Native byte order, native sizes and alignment |

For interoperable file formats and network protocols, do not rely on
native alignment unless the format explicitly requires it.

------------------------------------------------------------------------

## 12. Serialization and deserialization

**Serialization** converts an object or data structure into a
representation that can be stored or transmitted. **Deserialization**
reconstructs data from that representation.

Examples:

``` text
Python object  ──serialize──► JSON text / bytes
JSON text      ─deserialize─► Python object
```

### 12.1 Why serialize data?

- Persist application state.
- Exchange data between services.
- Store configuration and records.
- Cache computed results.
- Send structured data across a network.
- Create backups and export files.

### 12.2 Data format selection

| Format | Human-readable |           Interoperability | Typical use                             |
|--------|---------------:|---------------------------:|-----------------------------------------|
| JSON   |            Yes |                       High | APIs, configuration, structured records |
| CSV    |            Yes |      High for tabular data | Spreadsheets and data exchange          |
| TOML   |            Yes |                       Good | Application configuration               |
| INI    |            Yes |                     Varies | Simple configuration                    |
| XML    |            Yes |    High in some ecosystems | Document and enterprise data exchange   |
| YAML   |            Yes | Broad but parser-dependent | Configuration and structured documents  |
| Pickle |     No, binary |            Python-specific | Trusted Python object persistence       |

Choose a format based on the data model, interoperability requirements,
security, and long-term compatibility.

------------------------------------------------------------------------

## 13. JSON serialization

JSON (JavaScript Object Notation) is a text-based format for structured
data. Python’s `json` module converts between JSON and supported Python
types.

### 13.1 Python-to-JSON mapping

| Python type                | JSON representation |
|----------------------------|---------------------|
| `dict` with supported keys | Object              |
| `list`, `tuple`            | Array               |
| `str`                      | String              |
| `int`, finite `float`      | Number              |
| `True`, `False`            | `true`, `false`     |
| `None`                     | `null`              |

JSON object keys are strings. Some Python values need conversion or
custom handling.

### 13.2 `json.dumps()`

Serializes a Python object to a JSON string.

``` python
import json

user = {
    "id": 101,
    "name": "Asha",
    "active": True,
    "skills": ["Python", "SQL"],
}

json_text = json.dumps(user, indent=2, ensure_ascii=False)
print(json_text)
```

`ensure_ascii=False` allows non-ASCII characters to appear directly in
the resulting string. The string still needs to be encoded when written
to a file.

### 13.3 `json.dump()`

Writes serialized JSON directly to a file-like object.

``` python
import json

with open("user.json", "w", encoding="utf-8") as file:
    json.dump(user, file, indent=2, ensure_ascii=False)
```

### 13.4 `json.loads()` and `json.load()`

``` python
restored = json.loads(json_text)

with open("user.json", "r", encoding="utf-8") as file:
    restored_from_file = json.load(file)
```

- `loads()` accepts a JSON string.
- `load()` reads JSON from a file-like object.

### 13.5 JSON formatting options

``` python
json.dumps(
    user,
    indent=4,
    sort_keys=True,
    ensure_ascii=False,
)
```

Useful options:

| Option         | Purpose                                              |
|----------------|------------------------------------------------------|
| `indent`       | Pretty-print nested structures                       |
| `sort_keys`    | Sort object keys in output                           |
| `ensure_ascii` | Escape non-ASCII characters when true                |
| `separators`   | Customize item and key separators                    |
| `default`      | Provide conversion for otherwise unsupported objects |
| `allow_nan`    | Control non-standard NaN and infinity output         |

For strict JSON interoperability, avoid non-standard NaN and infinity
values; use `allow_nan=False` to reject them.

### 13.6 JSON does not preserve every Python type

JSON does not natively represent:

- `datetime` objects.
- `set` objects.
- `bytes`.
- Arbitrary class instances.
- Object identity and shared references.
- Cyclic object graphs.

Define an explicit schema and conversion policy rather than assuming
`json` can serialize arbitrary Python objects.

### 13.7 Custom JSON encoding

``` python
import json
from datetime import datetime, timezone


def encode_special(value):
    if isinstance(value, datetime):
        return value.isoformat()
    raise TypeError(f"Unsupported type: {type(value).__name__}")


now = datetime.now(timezone.utc)
text = json.dumps({"created_at": now}, default=encode_special)
```

A corresponding decoding policy is needed if the application must
reconstruct a `datetime` rather than retain a string.

### 13.8 JSON validation and errors

Invalid JSON raises `json.JSONDecodeError`.

``` python
try:
    value = json.loads('{"name": "Asha",}')
except json.JSONDecodeError as error:
    print(error.msg, error.lineno, error.colno)
```

Valid JSON is not necessarily valid application data. Validate required
fields, types, ranges, and business rules after parsing.

### 13.9 JSON security

JSON parsing does not execute arbitrary Python code in the way pickle
deserialization can. However, untrusted JSON can still be very large,
deeply nested, or semantically malicious. Apply input-size limits and
schema validation at trust boundaries.

------------------------------------------------------------------------

## 14. CSV files

CSV (Comma-Separated Values) represents tabular data as rows and fields.
Real CSV files can contain quoted delimiters, escaped quotes, and
embedded newlines. Use Python’s `csv` module instead of splitting lines
manually.

### 14.1 Writing CSV with `csv.writer`

``` python
import csv

rows = [
    ["id", "name", "score"],
    [1, "Asha", 92],
    [2, "Ravi", 85],
]

with open("students.csv", "w", encoding="utf-8", newline="") as file:
    writer = csv.writer(file)
    writer.writerows(rows)
```

Use `newline=""` when opening CSV files so the `csv` module can manage
newline handling correctly.

### 14.2 Reading CSV with `csv.reader`

``` python
import csv

with open("students.csv", "r", encoding="utf-8", newline="") as file:
    reader = csv.reader(file)

    for row in reader:
        print(row)
```

Each row is returned as a list of strings. Convert values to numeric or
other domain types explicitly.

### 14.3 Dictionary-based CSV writing

``` python
import csv

records = [
    {"id": 1, "name": "Asha", "score": 92},
    {"id": 2, "name": "Ravi", "score": 85},
]

fieldnames = ["id", "name", "score"]

with open("students.csv", "w", encoding="utf-8", newline="") as file:
    writer = csv.DictWriter(file, fieldnames=fieldnames)
    writer.writeheader()
    writer.writerows(records)
```

### 14.4 Dictionary-based CSV reading

``` python
with open("students.csv", "r", encoding="utf-8", newline="") as file:
    reader = csv.DictReader(file)

    for record in reader:
        print(record["name"], record["score"])
```

Values are strings by default. Validate and convert them:

``` python
score = int(record["score"])
```

### 14.5 CSV dialects

CSV variants differ in delimiter, quoting, escape rules, and line
terminators.

``` python
reader = csv.reader(file, delimiter=";", quotechar='"')
```

The `csv` module supports dialects and dialect registration. Do not
assume every file named `.csv` uses commas.

### 14.6 Why `split(",")` is wrong

A field may contain a comma inside quotes:

``` csv
id,name,city
1,"Asha Sharma","New Delhi, India"
```

Splitting the line on commas would incorrectly split the city field. Use
`csv.reader()` or `csv.DictReader()`.

------------------------------------------------------------------------

## 15. Pickle and Python object serialization

The `pickle` module serializes many Python object graphs into a
Python-specific binary format.

### 15.1 Basic pickle usage

``` python
import pickle

data = {
    "name": "Asha",
    "scores": [90, 85, 95],
}

with open("data.pkl", "wb") as file:
    pickle.dump(data, file)

with open("data.pkl", "rb") as file:
    restored = pickle.load(file)
```

### 15.2 Critical security warning

**Never unpickle data from an untrusted or unauthenticated source.**

Pickle deserialization can execute arbitrary code. A malicious pickle
may run code during loading. Treat pickle files as executable content,
not as harmless data.

Do not use pickle as a general interchange format for files received
from users, external services, or unknown sources.

### 15.3 Pickle compatibility

Pickle protocol versions affect compatibility. Custom classes also
create compatibility concerns when module paths or class definitions
change.

For long-term, cross-language, or externally exchanged data, prefer
documented formats such as JSON, CSV, or a schema-based binary format.

### 15.4 When pickle is appropriate

Pickle may be suitable for trusted, internal Python workflows where:

- The source is controlled and authenticated.
- The Python environment and class definitions are managed.
- The data does not need cross-language interoperability.
- The security implications are understood.

------------------------------------------------------------------------

## 16. TOML, INI, XML and YAML

Different configuration and document formats serve different needs.

### 16.1 TOML

TOML is designed to be readable and suitable for configuration. Python
3.11+ includes `tomllib` for reading TOML.

``` toml
[application]
name = "Inventory"
debug = false

[database]
host = "localhost"
port = 5432
```

Read it:

``` python
import tomllib

with open("config.toml", "rb") as file:
    config = tomllib.load(file)

print(config["database"]["port"])
```

`tomllib` is a reader, not a writer. A third-party library is needed to
write TOML.

### 16.2 INI with `configparser`

``` ini
[database]
host = localhost
port = 5432
```

``` python
import configparser

config = configparser.ConfigParser()
config.read("config.ini", encoding="utf-8")

host = config["database"]["host"]
port = config.getint("database", "port")
```

INI values are generally read as strings unless typed getter methods are
used.

### 16.3 XML

XML represents hierarchical, tagged data and is common in enterprise
integrations and document formats.

``` xml
<user>
    <id>101</id>
    <name>Asha</name>
</user>
```

Python’s `xml.etree.ElementTree` can parse XML:

``` python
import xml.etree.ElementTree as ET

root = ET.fromstring("<user><id>101</id><name>Asha</name></user>")

print(root.findtext("name"))
```

For untrusted XML, consider parser security and entity-expansion risks.
Use hardened XML parsing practices and trusted libraries appropriate to
the threat model.

### 16.4 YAML

YAML is widely used for human-readable configuration. Python’s standard
library does not include a YAML parser. A common third-party library is
PyYAML.

For untrusted YAML, use a safe loader such as `yaml.safe_load()` rather
than a loader that can construct arbitrary Python objects.

``` python
import yaml

with open("config.yaml", encoding="utf-8") as file:
    config = yaml.safe_load(file)
```

Only run this example after installing and reviewing the chosen YAML
library.

### 16.5 Format selection

| Format | Strength                                     | Caution                                            |
|--------|----------------------------------------------|----------------------------------------------------|
| JSON   | Broad interoperability and simple data model | No comments; limited native types                  |
| CSV    | Simple tabular exchange                      | Weak type/schema information                       |
| TOML   | Clear configuration structure                | Writer support is external in the standard library |
| INI    | Simple settings                              | Limited nested data model and type handling        |
| XML    | Mature document and enterprise ecosystem     | Verbose; parser security matters                   |
| YAML   | Expressive human-readable configuration      | Parser differences and unsafe loader risks         |
| Pickle | Rich Python object persistence               | Unsafe for untrusted input; Python-specific        |

------------------------------------------------------------------------

## 17. Temporary files and directories

Temporary files are useful for intermediate output, testing, and safely
constructing replacement files.

Use the `tempfile` module rather than inventing temporary filenames.

### 17.1 Temporary file

``` python
import tempfile

with tempfile.TemporaryFile(mode="w+t", encoding="utf-8") as file:
    file.write("Temporary content")
    file.seek(0)
    print(file.read())
```

A `TemporaryFile` may not have a normal visible filesystem name on every
platform.

### 17.2 Named temporary file

``` python
import tempfile

with tempfile.NamedTemporaryFile(
    mode="w",
    encoding="utf-8",
    delete=True,
) as file:
    file.write("Temporary report")
    file.flush()
    print(file.name)
```

On some platforms, reopening a named temporary file while it is still
open has different behavior. Check platform semantics when sharing its
path with another process.

### 17.3 Temporary directory

``` python
import tempfile
from pathlib import Path

with tempfile.TemporaryDirectory() as directory:
    path = Path(directory) / "result.txt"
    path.write_text("temporary data", encoding="utf-8")
    print(path.read_text(encoding="utf-8"))
```

The directory and its contents are cleaned up when the context exits.

------------------------------------------------------------------------

## 18. Atomic writes and data integrity

Writing directly to an important destination can leave a partially
written file if the process fails. A safer pattern is to write a
temporary file in the same directory and then replace the destination.

### 18.1 Atomic replacement pattern

``` python
import json
import os
import tempfile
from pathlib import Path


def write_json_atomically(path: Path, data: object) -> None:
    path = Path(path)
    path.parent.mkdir(parents=True, exist_ok=True)

    temporary_name = None

    try:
        with tempfile.NamedTemporaryFile(
            mode="w",
            encoding="utf-8",
            dir=path.parent,
            prefix=f".{path.name}.",
            suffix=".tmp",
            delete=False,
        ) as file:
            temporary_name = file.name
            json.dump(data, file, ensure_ascii=False, indent=2)
            file.flush()
            os.fsync(file.fileno())

        os.replace(temporary_name, path)
        temporary_name = None

    finally:
        if temporary_name is not None:
            try:
                os.unlink(temporary_name)
            except FileNotFoundError:
                pass
```

Creating the temporary file in the destination directory helps ensure
that replacement occurs on the same filesystem. `os.replace()` replaces
the destination where supported.

### 18.2 Atomicity is not the same as durability

Atomic replacement helps prevent readers from seeing a partially written
destination during the replacement operation. It does not automatically
guarantee that data survives every power failure or storage-controller
failure.

For stronger durability requirements, consider syncing the containing
directory after replacement on platforms where that is supported, and
understand the guarantees of the filesystem and operating system.

### 18.3 Concurrent writers

Atomic replacement does not prevent two writers from overwriting each
other’s updates. If multiple processes can write the same logical data,
use locking, transactions, version checks, or a database.

------------------------------------------------------------------------

## 19. File security and safe path handling

Filesystem operations can be security-sensitive when paths or filenames
come from users.

### 19.1 Path traversal

A user may supply a path such as:

``` text
../../private/secrets.txt
```

If the application joins this value to an upload or download directory
without validation, it may access files outside the intended area.

### 19.2 Resolve and verify containment

A basic containment check:

``` python
from pathlib import Path


def safe_child_path(base_directory: Path, user_filename: str) -> Path:
    base = base_directory.resolve()
    candidate = (base / user_filename).resolve()

    if candidate != base and base not in candidate.parents:
        raise ValueError("Path escapes the permitted directory")

    return candidate
```

This is a useful baseline, not a complete defense against every race
condition or symbolic-link attack. For hostile concurrent environments,
use directory-handle-based APIs and platform-specific safe-open
techniques where necessary.

### 19.3 Do not trust filenames

- Reject or normalize unexpected path components.
- Apply allowlists for permitted file extensions where appropriate.
- Enforce file-size limits.
- Do not assume an extension proves the file’s content type.
- Avoid writing user uploads into executable or importable application
  directories.
- Use generated storage names when user-supplied names are not required.
- Apply access controls and least privilege.

### 19.4 Symlinks

A symbolic link points to another filesystem location. Resolving a path
may reveal a target outside the expected directory. Security-sensitive
code must consider symlink behavior and races between validation and
use.

### 19.5 File permissions

Permissions determine which users or processes can read, write, or
execute filesystem objects. Use the least privileges required and avoid
storing secrets in world-readable files.

------------------------------------------------------------------------

## 20. Logging and file output

For application logs, prefer Python’s `logging` module rather than
scattering `print()` statements or manually appending to a log file.

``` python
import logging

logging.basicConfig(
    filename="application.log",
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s: %(message)s",
    encoding="utf-8",
)

logger = logging.getLogger(__name__)

logger.info("Application started")
logger.warning("Configuration value is missing")
```

For larger applications, configure logging centrally. Consider log
rotation, retention, structured fields, concurrent writers, and
protection of sensitive data.

------------------------------------------------------------------------

## 21. Testing file operations

Tests should avoid modifying important user data. Use temporary
directories and files.

### 21.1 `tempfile` in a test

``` python
import tempfile
from pathlib import Path


def test_write_and_read():
    with tempfile.TemporaryDirectory() as directory:
        path = Path(directory) / "sample.txt"

        path.write_text("Hello", encoding="utf-8")

        assert path.read_text(encoding="utf-8") == "Hello"
```

### 21.2 Test edge cases

Test:

- Empty files.
- Missing files.
- Permission failures where practical.
- Invalid encodings.
- Large files.
- Newline variations.
- Existing destination files.
- Malformed JSON and CSV.
- Unexpected columns and missing fields.
- Invalid paths and path traversal attempts.
- Cleanup after exceptions.

### 21.3 Keep file I/O separate from data transformation

A maintainable design separates reading, parsing, transformation, and
writing.

``` python
def normalize_records(records):
    return [
        {**record, "name": record["name"].strip()}
        for record in records
    ]
```

The transformation can be tested without creating files. File-specific
tests then verify the boundaries.

------------------------------------------------------------------------

## 22. Common mistakes and best practices

| Mistake                                   | Why it is problematic                    | Better approach                                             |
|-------------------------------------------|------------------------------------------|-------------------------------------------------------------|
| Forgetting to close files                 | Leaks operating-system resources         | Use `with`                                                  |
| Omitting text encoding                    | Platform-dependent behavior              | Specify UTF-8 or the documented encoding                    |
| Using `w` accidentally                    | Existing data is truncated               | Use `x`, `a`, or a safe replacement workflow as appropriate |
| Reading huge files with `read()`          | High memory consumption                  | Iterate line by line or read chunks                         |
| Using `split(",")` for CSV                | Breaks quoted fields                     | Use the `csv` module                                        |
| Using text mode for arbitrary binary data | Decoding may corrupt or reject bytes     | Use binary mode                                             |
| Treating text `tell()` as byte offset     | Text positions may be opaque cookies     | Use supported seek patterns                                 |
| Building paths with string concatenation  | Platform and separator errors            | Use `pathlib`                                               |
| Assuming cwd is script directory          | Breaks when launched elsewhere           | Resolve paths from an explicit base                         |
| Unpickling untrusted data                 | Can execute arbitrary code               | Use a safe interchange format                               |
| Writing critical files directly           | Failure may leave partial output         | Write temp file and replace                                 |
| Trusting user-supplied paths              | Path traversal and symlink risks         | Validate containment and use safe filesystem APIs           |
| Catching every `OSError` silently         | Hides data loss and operational failures | Handle specific failures and report them                    |
| Assuming source files enter a wheel       | Package data may be omitted              | Configure and test distribution contents                    |

### 22.1 File-handling checklist

Before shipping file-processing code, verify:

1.  Is the path built portably?
2.  Is the base directory explicit?
3.  Is the correct text or binary mode used?
4.  Is the encoding explicit?
5.  Is the file managed with a context manager?
6.  Can the file be large, and if so, is processing streamed?
7.  Are malformed input and filesystem errors handled?
8.  Is the format parsed with a dedicated parser?
9.  Is untrusted input validated?
10. Can a failed write damage an existing file?
11. Are temporary files cleaned up?
12. Are path traversal and symlink risks addressed?
13. Are tests isolated in temporary directories?

------------------------------------------------------------------------

## 23. Practical labs

Complete these labs by creating actual files and directories. Test both
normal cases and failure cases.

### Lab 1 — Text file reader and writer

Build a utility that:

- Creates a text file.
- Writes several lines.
- Reads the full file.
- Reads it line by line.
- Appends another line.
- Handles a missing file.

Use UTF-8 and context managers.

### Lab 2 — Path inspector

Accept a path and report:

- Absolute and resolved path.
- Name, stem, suffix, and parent.
- Whether it exists.
- Whether it is a file or directory.
- File size when it is a regular file.

Handle invalid and missing paths.

### Lab 3 — Directory inventory

Recursively scan a directory and produce a report containing:

- Number of files.
- Number of directories.
- Total file bytes.
- Counts grouped by extension.
- Largest five files.

Do not follow symbolic links unless explicitly required.

### Lab 4 — Large log analyzer

Process a large log file line by line.

Calculate:

- Total lines.
- Error and warning counts.
- Most frequent error messages.
- First and last timestamps.

Do not load the entire file into memory.

### Lab 5 — Binary file copier

Implement a binary copy function using configurable chunk sizes. Compare
the output bytes and measure performance for multiple chunk sizes.

### Lab 6 — JSON persistence layer

Create a small repository that:

- Saves a list of records as JSON.
- Loads records from JSON.
- Validates required fields.
- Handles malformed JSON.
- Writes atomically.
- Preserves Unicode text.

### Lab 7 — CSV employee processor

Read an employee CSV file and:

- Validate the header.
- Convert salary to a numeric type.
- Reject invalid rows with useful diagnostics.
- Filter active employees.
- Write a clean output CSV.

Use `DictReader` and `DictWriter`.

### Lab 8 — Configuration loader

Support a TOML or INI configuration file.

Requirements:

- Define required keys and defaults.
- Convert values to expected types.
- Validate ranges and allowed values.
- Report missing or invalid configuration clearly.
- Keep secrets out of source control.

### Lab 9 — Temporary-file workflow

Generate a report in a temporary file, validate its contents, and then
replace the final destination. Ensure temporary files are cleaned up
when an exception occurs.

### Lab 10 — Secure upload path resolver

Implement a path resolver for user-provided filenames.

Test:

- Normal filenames.
- Nested paths.
- `..` traversal.
- Absolute paths.
- Symbolic links where supported.
- Empty names and unusual separators.

Document the limitations of a path-only validation approach.

### Lab 11 — File format converter

Build a converter that reads CSV records and writes JSON. Define how
empty values, numeric fields, dates, and missing columns are
represented.

### Lab 12 — Mini project: data backup utility

Build a command-line backup utility that:

- Accepts a source directory and destination.
- Recursively copies files.
- Preserves appropriate metadata.
- Skips temporary and cache files according to configurable rules.
- Produces a JSON manifest with relative paths, sizes, and modification
  times.
- Handles missing files and permission errors.
- Writes the manifest atomically.
- Includes tests using temporary directories.

------------------------------------------------------------------------

## 24. Conceptual review questions

1.  What is the difference between a filesystem file and a Python file
    object?
2.  What is the difference between an absolute and relative path?
3.  Why is the current working directory not necessarily the script
    directory?
4.  What does `open()` return?
5.  Why should files be opened with a context manager?
6.  What is the difference between `r`, `w`, `a`, and `x`?
7.  What is the difference between text and binary mode?
8.  Why should text encoding be specified explicitly?
9.  What is the difference between `read()`, `readline()`, and
    `readlines()`?
10. Why is iterating over a file useful for large files?
11. What do `tell()` and `seek()` do?
12. Why should text-mode positions not be assumed to be byte offsets?
13. What is universal newline handling?
14. What does `utf-8-sig` do?
15. Why is `pathlib` preferable to manual path concatenation?
16. What is the difference between `glob()` and `rglob()`?
17. What is the difference between `rename()` and `replace()`?
18. When should `shutil` be used?
19. What is the purpose of chunked binary I/O?
20. What does the `struct` module provide?
21. What is serialization?
22. What is the difference between `json.dump()` and `json.dumps()`?
23. Why does JSON not preserve arbitrary Python objects?
24. Why should the CSV module be used instead of splitting on commas?
25. What is the security risk of unpickling untrusted data?
26. When would TOML be appropriate?
27. Why should YAML be loaded with a safe loader?
28. What is the purpose of `tempfile`?
29. What does atomic replacement protect against?
30. Why does atomic replacement not solve concurrent lost updates?
31. What is path traversal?
32. Why can symbolic links complicate path validation?
33. Why should file transformations be separated from file I/O?
34. How should file-processing code be tested safely?

------------------------------------------------------------------------

## 25. Predict the output

Predict the output or exception before running each snippet.

### Question 1 — Write mode

``` python
from pathlib import Path

path = Path("sample.txt")
path.write_text("Old content", encoding="utf-8")

with path.open("w", encoding="utf-8") as file:
    file.write("New")

print(path.read_text(encoding="utf-8"))
```

### Question 2 — Append mode

``` python
with open("sample.txt", "w", encoding="utf-8") as file:
    file.write("A")

with open("sample.txt", "a", encoding="utf-8") as file:
    file.write("B")

print(open("sample.txt", encoding="utf-8").read())
```

### Question 3 — `readline()`

``` python
from io import StringIO

stream = StringIO("one\ntwo\n")

print(repr(stream.readline()))
print(repr(stream.readline()))
print(repr(stream.readline()))
```

### Question 4 — JSON round trip

``` python
import json

original = {"active": True, "items": [1, 2], "value": None}
encoded = json.dumps(original)
decoded = json.loads(encoded)

print(decoded == original)
print(type(decoded["items"]))
```

### Question 5 — CSV parsing

``` python
import csv
from io import StringIO

data = 'name,city\nAsha,"New Delhi, India"\n'
reader = csv.reader(StringIO(data))

for row in reader:
    print(row)
```

### Question 6 — Path components

``` python
from pathlib import PurePosixPath

path = PurePosixPath("/home/user/report.tar.gz")

print(path.name)
print(path.stem)
print(path.suffix)
```

### Question 7 — Bytes versus text

``` python
data = "café"

encoded = data.encode("utf-8")
decoded = encoded.decode("utf-8")

print(len(data))
print(len(encoded))
print(decoded == data)
```

### Question 8 — Pickle warning

Explain why the following operation must never be performed on a file
received from an unknown source:

``` python
import pickle

with open("received.pkl", "rb") as file:
    value = pickle.load(file)
```

------------------------------------------------------------------------

## 26. Debugging exercises

Identify the defect and correct each example.

### Exercise 1 — Missing context manager

``` python
file = open("data.txt", encoding="utf-8")
content = file.read()
process(content)
```

Refactor it so the file is reliably closed.

### Exercise 2 — Wrong mode

``` python
with open("image.png", "r", encoding="utf-8") as file:
    image_data = file.read()
```

Explain why this is inappropriate and correct it.

### Exercise 3 — Accidental truncation

``` python
with open("important.txt", "w", encoding="utf-8") as file:
    file.write("Updated")
```

The requirement is to add a line without deleting existing content.
Correct the mode.

### Exercise 4 — CSV split bug

``` python
line = '1,"Asha Sharma","New Delhi, India"'
fields = line.split(",")
```

Explain why the result is incorrect and replace it with `csv.reader`.

### Exercise 5 — Platform-specific path

``` python
path = folder + "\\" + filename
```

Replace this with a portable path construction.

### Exercise 6 — Encoding assumption

``` python
with open("report.txt") as file:
    content = file.read()
```

Make the encoding policy explicit and explain how to handle a documented
legacy encoding.

### Exercise 7 — Unsafe pickle

``` python
data = pickle.load(open(user_uploaded_file, "rb"))
```

Explain the security issue and propose an interoperable safer format.

### Exercise 8 — Path traversal

``` python
destination = upload_directory / user_filename
destination.write_bytes(uploaded_data)
```

Explain how a malicious filename could escape the upload directory. Add
containment validation and discuss symlink limitations.

### Exercise 9 — Partial output corruption

``` python
with open("config.json", "w", encoding="utf-8") as file:
    json.dump(configuration, file)
```

For a critical configuration file, redesign the write using a temporary
file and replacement.

### Exercise 10 — Whole-file memory usage

``` python
with open("huge.log", encoding="utf-8") as file:
    lines = file.readlines()

for line in lines:
    analyze(line)
```

Refactor to process one line at a time.

------------------------------------------------------------------------

## 27. Programming challenges

1.  Implement a robust text-file search utility with case-sensitive and
    case-insensitive modes.
2.  Build a recursive directory-size calculator with a documented
    symlink policy.
3.  Write a file deduplication tool using cryptographic hashes.
4.  Implement a chunked file copier with progress reporting.
5.  Build a CSV validator with configurable schemas and row-level error
    reports.
6.  Create a JSON repository with atomic writes and versioned records.
7.  Build a CSV-to-JSON converter that handles type conversion and
    missing values.
8.  Create a configuration system with defaults, environment overrides,
    and validation.
9.  Implement a backup manifest containing relative paths, sizes, and
    hashes.
10. Build a safe archive extraction utility that prevents path
    traversal.
11. Design a streaming log analyzer that handles very large input files.
12. Build a file watcher using an appropriate platform-independent
    strategy or a suitable library.
13. Implement a binary record reader and writer using `struct`.
14. Create a package-resource loader using `importlib.resources`.
15. Build a command-line data-import pipeline with logging, validation,
    error reporting, and tests.

------------------------------------------------------------------------

## 28. Chapter checkpoint

- [ ] Explain files, paths, directories, file objects, and descriptors.
- [ ] Use `open()` with the correct mode.
- [ ] Manage files using `with`.
- [ ] Read and write text safely.
- [ ] Append and create files exclusively.
- [ ] Use binary mode for byte-oriented content.
- [ ] Explain file cursor operations.
- [ ] Specify encodings and handle decoding errors.
- [ ] Understand newline conventions.
- [ ] Use `pathlib` for portable path handling.
- [ ] Create, list, traverse, copy, move, and delete filesystem entries.
- [ ] Handle filesystem exceptions.
- [ ] Process large files incrementally.
- [ ] Use `struct` for fixed-layout binary records.
- [ ] Explain serialization and deserialization.
- [ ] Serialize and deserialize JSON.
- [ ] Parse and write CSV correctly.
- [ ] Explain why untrusted pickle is unsafe.
- [ ] Read TOML and INI configuration.
- [ ] Understand XML and YAML security concerns.
- [ ] Use temporary files and directories.
- [ ] Apply atomic replacement for important writes.
- [ ] Validate untrusted paths and filenames.
- [ ] Test file operations in temporary directories.
- [ ] Build a reliable file-processing utility.

------------------------------------------------------------------------

## 29. Summary

Python’s file APIs provide a high-level interface to filesystem
resources. Use context managers to guarantee cleanup, select text or
binary mode deliberately, and specify text encodings explicitly. For
portable path handling, use `pathlib` rather than manual string
concatenation.

Small files can often be read in one operation, while large files should
be processed incrementally through line iteration or chunks. Use
dedicated parsers for structured formats: `json` for JSON, `csv` for
CSV, `tomllib` for TOML reading, and appropriate libraries for XML and
YAML.

Serialization is a data-contract decision. JSON and CSV are widely
interoperable but have limited type systems. Pickle can preserve Python
object structures, but unpickling untrusted data can execute arbitrary
code and must be avoided.

Reliable file-writing systems consider partial writes, atomic
replacement, concurrent writers, permissions, and recovery.
Security-sensitive code validates paths, controls file sizes, considers
symbolic links, and never trusts a filename or extension by itself.

The goal is not merely to make a file operation work once. It is to make
data processing portable, memory-efficient, secure, testable, and
resilient to malformed input and operational failures.

------------------------------------------------------------------------

## 30. Further reading

Use official documentation as the primary reference:

- Python Tutorial — Reading and Writing Files:
  https://docs.python.org/3/tutorial/inputoutput.html#reading-and-writing-files
- Python Standard Library — `io`:
  https://docs.python.org/3/library/io.html
- Python Standard Library — `pathlib`:
  https://docs.python.org/3/library/pathlib.html
- Python Standard Library — `os`:
  https://docs.python.org/3/library/os.html
- Python Standard Library — `shutil`:
  https://docs.python.org/3/library/shutil.html
- Python Standard Library — `tempfile`:
  https://docs.python.org/3/library/tempfile.html
- Python Standard Library — `json`:
  https://docs.python.org/3/library/json.html
- Python Standard Library — `csv`:
  https://docs.python.org/3/library/csv.html
- Python Standard Library — `pickle`:
  https://docs.python.org/3/library/pickle.html
- Python Standard Library — `struct`:
  https://docs.python.org/3/library/struct.html
- Python Standard Library — `tomllib`:
  https://docs.python.org/3/library/tomllib.html
- Python Standard Library — `configparser`:
  https://docs.python.org/3/library/configparser.html
- Python Standard Library — `xml.etree.ElementTree`:
  https://docs.python.org/3/library/xml.etree.elementtree.html
- Python Standard Library — `importlib.resources`:
  https://docs.python.org/3/library/importlib.resources.html
- Python Standard Library — `logging`:
  https://docs.python.org/3/library/logging.html

------------------------------------------------------------------------

**End of Chapter 11**
