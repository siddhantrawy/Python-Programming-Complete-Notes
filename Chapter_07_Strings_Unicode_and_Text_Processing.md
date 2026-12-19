# Chapter 07 — Strings, Unicode and Text Processing

> **Course:** Professional Python Programming  
> **Level:** Beginner to Advanced  
> **Python version:** Python 3.10+  
> **Focus:** String fundamentals, Unicode, encoding, indexing, slicing,
> text methods, formatting, parsing, validation, regular expressions,
> and practical text-processing systems

------------------------------------------------------------------------

## Chapter learning objectives

After completing this chapter, you will be able to:

1.  Explain what strings are and how Python represents text.
2.  Create strings using common quote styles, escape sequences, and raw
    literals.
3.  Understand string immutability and its consequences.
4.  Access characters with indexing and extract substrings with slicing.
5.  Use built-in string operations for searching, replacing, splitting,
    joining, trimming, and classification.
6.  Distinguish bytes, Unicode code points, and user-perceived
    characters.
7.  Explain Unicode, UTF-8, UTF-16, UTF-32, and ASCII.
8.  Normalize Unicode text and understand equivalent representations.
9.  Format strings using f-strings and format specifications.
10. Parse and validate structured text safely.
11. Use regular expressions for pattern-based text processing.
12. Read and write text files with explicit encodings.
13. Recognize text-processing security risks.
14. Build reusable, tested text-processing utilities.

------------------------------------------------------------------------

## 1. Introduction: what is a string?

A **string** is an immutable sequence of Unicode code points. Python’s
built-in string type is `str`.

``` python
name = "Ada Lovelace"

print(name)
print(type(name))  # <class 'str'>
```

Strings represent names, user input, source code, configuration values,
web content, API responses, logs, file paths, and natural-language text.

Professional text processing requires more than knowing string methods.
You must distinguish text from bytes, code points from visible
characters, and encoding from Unicode itself.

## 2. Creating strings

### 2.1 Single and double quotes

``` python
language = 'Python'
message = "Welcome to Python"

quote = 'She said, "Hello!"'
sentence = "It's a beautiful day"
```

Single-quoted and double-quoted literals have the same meaning. Choose
the delimiter that minimizes escaping.

### 2.2 Triple-quoted strings

Triple single quotes or triple double quotes allow multiline string
literals.

``` python
description = """Python is a programming language.
It supports multiple programming paradigms.
It has a large standard library."""
```

Triple-quoted strings are often used for docstrings, but they are
ordinary strings.

### 2.3 Empty strings

``` python
empty = ""

print(len(empty))  # 0

if not empty:
    print("The string is empty")
```

An empty string is valid and falsy.

### 2.4 Concatenation and repetition

``` python
first = "Hello"
second = "Python"

combined = first + " " + second
line = "-" * 30

print(combined)
print(line)
```

Adjacent literals are concatenated at compile time:

``` python
message = (
    "Python is readable, "
    "powerful, and versatile."
)
```

For many fragments, prefer `str.join()` over repeated concatenation.

------------------------------------------------------------------------

## 3. Escape sequences and raw strings

An escape sequence begins with a backslash and represents a special
character or code point.

| Escape       | Meaning                     | Example                            |
|:-------------|:----------------------------|:-----------------------------------|
| `\n`         | Newline (line feed)         | `"first\nsecond"`                  |
| `\t`         | Horizontal tab              | `"name\tage"`                      |
| `\\`         | Literal backslash           | `"C:\\Users"`                      |
| `\'`         | Single quote                | `'It\'s Python'`                   |
| `\"`         | Double quote                | `"She said: \"Hi\""`               |
| `\r`         | Carriage return             | `"A\rB"`                           |
| `\b`         | Backspace                   | `"abc\b"`                          |
| `\f`         | Form feed                   | `"page1\fpage2"`                   |
| `\v`         | Vertical tab                | `"A\vB"`                           |
| `\ooo`       | Octal character value       | `"\101"`                           |
| `\xhh`       | Two-digit hexadecimal value | `"\x41"`                           |
| `\uhhhh`     | Four-digit Unicode escape   | `"\u03A9"`                         |
| `\Uhhhhhhhh` | Eight-digit Unicode escape  | `"\U0001F600"`                     |
| `\N{name}`   | Unicode character by name   | `"\N{GREEK CAPITAL LETTER OMEGA}"` |

Examples:

``` python
print("Python\nProgramming")
print("Name\tAge")
print("C:\\Users\\Public")
print("\u03A9")       # Ω
print("\U0001F600")   # 😀
```

### 3.1 Raw string literals

Prefix a literal with `r` or `R`:

``` python
path = r"C:\new_folder\test.txt"
pattern = r"\d+\.\d+"
```

Raw strings are useful for Windows-style paths and regular expressions.
They do not create a special runtime type; they change how the source
literal is parsed.

A raw string cannot end with an odd number of backslashes:

``` python
# Invalid:
# path = r"C:\folder\"

# Valid:
path = r"C:\folder" + "\\"
```

------------------------------------------------------------------------

## 4. String immutability

Python strings are **immutable**. Their contents cannot be changed in
place.

``` python
word = "Python"

# word[0] = "J"  # TypeError
```

To produce modified text, create a new string:

``` python
word = "Python"
word = "J" + word[1:]

print(word)  # Jython
```

String methods return new strings rather than modifying the original:

``` python
text = "  hello  "
cleaned = text.strip()

print(repr(text))     # '  hello  '
print(repr(cleaned))  # 'hello'
```

### 4.1 Why immutability matters

- A string cannot unexpectedly change through another reference.
- Strings can be dictionary keys and set elements.
- Sharing string objects is safer because their contents do not change.
- Transformations create new values.

### 4.2 Efficiently building large strings

Repeated concatenation may create many intermediate objects:

``` python
result = ""
for word in ["Python", "is", "powerful"]:
    result += word + " "
```

Prefer collecting fragments and joining once:

``` python
words = ["Python", "is", "powerful"]
result = " ".join(words)
```

------------------------------------------------------------------------

## 5. String length, indexing, and slicing

### 5.1 `len()`

`len()` returns the number of Unicode code points in a Python string.

``` python
text = "Python"
print(len(text))  # 6
```

This is not necessarily the number of characters a person perceives on
screen. Combining marks and emoji sequences make that distinction
important.

### 5.2 Positive indexing

Indexing starts at zero:

``` python
language = "Python"

print(language[0])  # P
print(language[1])  # y
print(language[5])  # n
```

For a string of length `n`, valid positive indices are `0` through
`n - 1`.

### 5.3 Negative indexing

Negative indices count from the end:

``` python
language = "Python"

print(language[-1])  # n
print(language[-2])  # o
print(language[-6])  # P
```

### 5.4 Index errors

An invalid index raises `IndexError`:

``` python
text = "Python"
# text[10]  # IndexError
```

### 5.5 Slicing

General syntax:

``` python
string[start:stop:step]
```

- `start`: first selected index; included.
- `stop`: boundary index; excluded.
- `step`: distance between selected positions.

``` python
text = "Programming"

print(text[0:4])   # Prog
print(text[4:8])   # ramm
print(text[:6])    # Progra
print(text[6:])    # mming
print(text[::2])   # Pormig
print(text[::-1])  # gnimmargorP
```

### 5.6 Negative steps and boundaries

``` python
text = "Python"

print(text[::-1])     # nohtyP
print(text[4:1:-1])   # oht
print(text[0:100])    # Python
print(text[100:])     # ''
```

Slices clip out-of-range boundaries instead of raising `IndexError`. A
negative step traverses backward.

Slicing creates a new string; it does not modify the original.

------------------------------------------------------------------------

## 6. Iterating over strings

Strings are iterable. A `for` loop produces code points one at a time.

``` python
for character in "Python":
    print(character)
```

Use `enumerate()` when both position and value are required:

``` python
for index, character in enumerate("Python", start=1):
    print(index, character)
```

### 6.1 Count English vowels

``` python
def count_vowels(text):
    vowels = "aeiou"
    count = 0

    for character in text.casefold():
        if character in vowels:
            count += 1

    return count
```

This counts the basic English vowels only; it is not a universal
linguistic vowel detector.

### 6.2 Character frequency

``` python
def character_frequency(text):
    frequency = {}

    for character in text:
        frequency[character] = frequency.get(character, 0) + 1

    return frequency


print(character_frequency("banana"))
```

The standard library offers `collections.Counter`:

``` python
from collections import Counter

print(Counter("banana"))
```

Remember: a loop over a string yields code points, not necessarily
user-perceived characters.

------------------------------------------------------------------------

## 7. Unicode fundamentals

### 7.1 What is Unicode?

Unicode is a universal character standard that assigns code points to
characters and symbols used by many writing systems. A code point is
conventionally written as `U+` followed by hexadecimal digits.

| Character | Description          | Code point |
|:----------|:---------------------|:-----------|
| `A`       | Latin capital A      | `U+0041`   |
| `a`       | Latin small a        | `U+0061`   |
| `₹`       | Indian rupee sign    | `U+20B9`   |
| `Ω`       | Greek capital omega  | `U+03A9`   |
| `中`      | CJK ideograph        | `U+4E2D`   |
| `न`       | Devanagari letter Na | `U+0928`   |
| `😀`      | Grinning face        | `U+1F600`  |

Use `ord()` to inspect a code point and `chr()` to create a character:

``` python
print(ord("A"))       # 65
print(hex(ord("A")))  # 0x41

print(chr(65))        # A
print(chr(0x20B9))    # ₹
```

`ord()` accepts a string containing exactly one code point. `chr()`
accepts an integer in the Unicode code-point range.

### 7.2 Unicode is not an encoding

- **Text:** a sequence of Unicode code points.
- **Encoding:** a rule for converting text into bytes.
- **Bytes:** binary data used for storage and transmission.

Unicode defines the character repertoire and code points. UTF-8, UTF-16,
and UTF-32 define ways to encode code points as bytes.

### 7.3 Python’s internal representation

Python’s language-level string model is Unicode. CPython uses a flexible
internal representation based on the largest code point in the string.
Do not assume Python stores every string internally as UTF-8. UTF-8 is
common for files and network data, not a promise about CPython’s
internal layout.

------------------------------------------------------------------------

## 8. Code points versus visible characters

The word “character” can refer to different units:

1.  **Byte:** an 8-bit unit in encoded data.
2.  **Code point:** a Unicode value represented in Python strings.
3.  **Grapheme cluster:** a sequence of code points perceived as one
    user-visible character.

These units are not always equal.

### 8.1 Combining marks

The visible letter `é` can be represented as:

- One precomposed code point: `U+00E9`.
- `e` (`U+0065`) followed by a combining acute accent (`U+0301`).

``` python
precomposed = "\u00E9"
decomposed = "e\u0301"

print(precomposed)       # é
print(decomposed)        # é
print(len(precomposed))  # 1
print(len(decomposed))   # 2
print(precomposed == decomposed)  # False
```

They look alike but have different code-point sequences.

### 8.2 Emoji sequences

Some emoji use multiple code points:

- A base emoji plus a skin-tone modifier.
- Regional indicator symbols forming a flag.
- Multiple emoji joined with zero-width joiners to form a family or
  profession sequence.

``` python
text = "👨‍👩‍👧‍👦"
print(len(text))
```

The result can be greater than one even though the sequence is perceived
as one symbol.

### 8.3 Why `len()` is not a visual character counter

`len(text)` counts code points. It does not count grapheme clusters.
Applications that need correct cursor movement, selection, or
user-perceived character counts need Unicode grapheme-cluster
segmentation. Python’s standard library does not provide a complete
high-level grapheme-cluster iterator; a third-party Unicode-aware
library may be appropriate.

------------------------------------------------------------------------

## 9. Unicode normalization

Unicode normalization provides standard transformations for canonically
or compatibly equivalent text. Python exposes it through
`unicodedata.normalize()`.

``` python
import unicodedata

text = "e\u0301"

nfc = unicodedata.normalize("NFC", text)
nfd = unicodedata.normalize("NFD", text)

print(repr(nfc))
print(repr(nfd))
```

### 9.1 Four normalization forms

| Form | Name                        | General behavior                                               |
|:-----|:----------------------------|:---------------------------------------------------------------|
| NFC  | Canonical Composition       | Canonical decomposition followed by composition where possible |
| NFD  | Canonical Decomposition     | Canonical decomposition                                        |
| NFKC | Compatibility Composition   | Compatibility decomposition followed by composition            |
| NFKD | Compatibility Decomposition | Compatibility decomposition                                    |

### 9.2 Canonical versus compatibility normalization

Canonical normalization handles canonically equivalent representations.
Compatibility normalization may also transform characters that are
related in appearance or use but have distinct compatibility forms, such
as certain width or presentation variants.

Do not apply NFKC blindly. It can collapse distinctions that matter in
identifiers, legal text, or domain-specific data.

### 9.3 Normalize before comparison when appropriate

``` python
import unicodedata

def normalized_equal(left, right):
    left = unicodedata.normalize("NFC", left)
    right = unicodedata.normalize("NFC", right)
    return left == right
```

Normalization does not solve every issue involving case, accents,
language-specific equivalence, or visually confusable characters.

------------------------------------------------------------------------

## 10. Text encoding and decoding

### 10.1 `str`, `bytes`, and `bytearray`

- `str`: immutable Unicode text.
- `bytes`: immutable sequence of byte values.
- `bytearray`: mutable sequence of byte values.

``` python
text = "Python"
data = b"Python"

print(type(text))  # <class 'str'>
print(type(data))  # <class 'bytes'>
```

A `bytes` object is not a string. It represents binary data.

### 10.2 Encoding: text to bytes

Use `.encode()`:

``` python
text = "Hello ₹"
encoded = text.encode("utf-8")

print(encoded)
print(type(encoded))  # <class 'bytes'>
```

### 10.3 Decoding: bytes to text

Use `.decode()`:

``` python
decoded = encoded.decode("utf-8")
print(decoded)  # Hello ₹
```

The codec used to decode must match the encoding used to produce the
bytes, unless the data format specifies otherwise.

### 10.4 UTF-8

UTF-8 is a variable-length Unicode encoding using one to four bytes per
Unicode scalar value.

| Code-point range     | UTF-8 length |
|:---------------------|-------------:|
| `U+0000`–`U+007F`    |       1 byte |
| `U+0080`–`U+07FF`    |      2 bytes |
| `U+0800`–`U+FFFF`    |      3 bytes |
| `U+10000`–`U+10FFFF` |      4 bytes |

Surrogate code points are not valid Unicode scalar values and are not
encoded as ordinary UTF-8 characters.

UTF-8 is widely used for web APIs, Linux systems, source files, and data
exchange.

### 10.5 UTF-16 and UTF-32

- UTF-16 represents code points using one or two 16-bit code units.
- UTF-32 uses one 32-bit code unit per code point.
- UTF-16 and UTF-32 byte streams have byte-order considerations. A
  byte-order mark (BOM) may indicate byte order in some formats.

``` python
text = "A😀"

for encoding in ("utf-8", "utf-16", "utf-32"):
    data = text.encode(encoding)
    print(encoding, data, len(data))
```

The UTF-16 and UTF-32 codecs shown may include a BOM.

### 10.6 ASCII

ASCII is a 7-bit encoding with 128 defined values. It covers basic
English letters, digits, punctuation, and control characters.

``` python
print("Python".encode("ascii"))
```

Characters outside ASCII cannot be encoded with strict ASCII:

``` python
# "₹".encode("ascii")  # UnicodeEncodeError
```

### 10.7 Encoding and decoding error policies

| Policy              | Behavior                                                 |
|:--------------------|:---------------------------------------------------------|
| `strict`            | Raise an exception; default                              |
| `ignore`            | Skip invalid or unencodable data                         |
| `replace`           | Replace problematic data with a replacement marker       |
| `backslashreplace`  | Represent problematic data using escape sequences        |
| `xmlcharrefreplace` | On encoding, use XML character references                |
| `namereplace`       | On encoding, use Unicode character names where supported |

``` python
text = "Price: ₹"

try:
    print(text.encode("ascii"))
except UnicodeEncodeError as error:
    print("Encoding failed:", error)

print(text.encode("ascii", errors="replace"))
print(text.encode("ascii", errors="backslashreplace"))
```

For data integrity, `strict` is usually preferable. `ignore` can
silently lose information.

### 10.8 Code-point length versus byte length

``` python
text = "A₹😀"

print(len(text))                 # Number of code points
print(len(text.encode("utf-8"))) # Number of UTF-8 bytes
```

These values measure different things.

------------------------------------------------------------------------

## 11. Case conversion and case-insensitive comparison

### 11.1 `lower()` and `upper()`

``` python
print("PYTHON".lower())  # python
print("python".upper())  # PYTHON
```

### 11.2 `title()` and `capitalize()`

``` python
print("python programming".title())
print("pYTHON PROGRAMMING".capitalize())
```

`title()` follows Python’s word-boundary behavior; it is not a complete
language-aware title-casing system. `capitalize()` uppercases the first
character and lowercases the rest.

### 11.3 `swapcase()`

``` python
print("PyThOn".swapcase())
```

### 11.4 `casefold()`

`casefold()` is designed for caseless matching and is more aggressive
than `lower()` for some Unicode characters.

``` python
first = "straße"
second = "STRASSE"

print(first.lower() == second.lower())
print(first.casefold() == second.casefold())
```

A common Unicode caseless comparison pattern is:

``` python
def case_insensitive_equal(left, right):
    return left.casefold() == right.casefold()
```

If normalization is also required, normalize both values consistently
according to the application’s policy.

------------------------------------------------------------------------

## 12. Searching within strings

| Operation  | Purpose                           | Result when absent  |
|:-----------|:----------------------------------|:--------------------|
| `in`       | Test substring membership         | `False`             |
| `find()`   | Find lowest matching index        | `-1`                |
| `rfind()`  | Find highest matching index       | `-1`                |
| `index()`  | Find lowest matching index        | Raises `ValueError` |
| `rindex()` | Find highest matching index       | Raises `ValueError` |
| `count()`  | Count non-overlapping occurrences | `0`                 |

Examples:

``` python
text = "Python programming"

print("Python" in text)
print(text.find("program"))
print(text.find("Java"))
print("banana".rfind("a"))
print("banana".count("ana"))
```

`find()` is suitable when absence is normal. `index()` is suitable when
absence should be treated as an error. `count()` counts non-overlapping
occurrences.

------------------------------------------------------------------------

## 13. Replacing and translating text

### 13.1 `replace()`

``` python
text = "I like Java"
updated = text.replace("Java", "Python")

print(updated)
```

Limit replacements:

``` python
print("one one one".replace("one", "two", 1))
```

### 13.2 `translate()` and `maketrans()`

Use translation tables for character-by-character substitutions:

``` python
table = str.maketrans({
    "a": "@",
    "e": "3",
    "i": "1"
})

print("machine learning".translate(table))
```

Delete characters by mapping them to `None`:

``` python
table = str.maketrans("", "", "aeiou")
print("education".translate(table))
```

------------------------------------------------------------------------

## 14. Splitting strings

### 14.1 `split()`

``` python
text = "Python is powerful"
words = text.split()

print(words)
```

Without an explicit separator, runs of whitespace are treated as
separators and leading/trailing whitespace is ignored.

### 14.2 Explicit delimiter

``` python
record = "Ada,25,Engineering"
fields = record.split(",")

print(fields)
print("a,,b".split(","))
```

When a separator is specified, consecutive separators can produce empty
fields.

### 14.3 `maxsplit`

``` python
text = "one:two:three:four"
print(text.split(":", 2))
```

### 14.4 `rsplit()`

Splits from the right:

``` python
filename = "archive.backup.tar.gz"
print(filename.rsplit(".", 1))
```

### 14.5 `splitlines()`

``` python
text = "first line\nsecond line\r\nthird line"
print(text.splitlines())
```

By default, recognized line boundaries are not included in the returned
strings.

------------------------------------------------------------------------

## 15. Joining strings

`str.join()` combines an iterable of strings, placing the receiver
between them.

``` python
words = ["Python", "is", "powerful"]

sentence = " ".join(words)
print(sentence)
```

More examples:

``` python
print(",".join(["red", "green", "blue"]))
print("\n".join(["first", "second", "third"]))
print("".join(["P", "y", "t", "h", "o", "n"]))
```

All elements must be strings:

``` python
values = [1, 2, 3]
text = ", ".join(str(value) for value in values)
print(text)
```

For combining many fragments, `join()` is generally preferred.

------------------------------------------------------------------------

## 16. Removing whitespace and trimming text

### 16.1 `strip()`, `lstrip()`, and `rstrip()`

``` python
text = "   Python   "

print(text.strip())
print(text.lstrip())
print(text.rstrip())
```

### 16.2 Removing specified characters

The argument to `strip()` is a set of characters, not a literal
substring:

``` python
text = "###Python###"
print(text.strip("#"))  # Python
```

It repeatedly removes any listed character from either end. It does not
remove an exact multi-character prefix as one indivisible unit.

### 16.3 Normalize input

``` python
username = input("Username: ").strip()
command = input("Command: ").strip().casefold()
```

Do not strip or normalize data blindly if exact whitespace or code-point
sequences are meaningful.

------------------------------------------------------------------------

## 17. String classification methods

| Method           | Returns `True` when                                                    |
|:-----------------|:-----------------------------------------------------------------------|
| `isalpha()`      | All characters are alphabetic and string is non-empty                  |
| `isalnum()`      | All characters are alphanumeric and string is non-empty                |
| `isdecimal()`    | All characters are decimal characters and string is non-empty          |
| `isdigit()`      | All characters are digit characters and string is non-empty            |
| `isnumeric()`    | All characters are numeric characters and string is non-empty          |
| `isspace()`      | All characters are whitespace and string is non-empty                  |
| `islower()`      | Cased characters are lowercase and at least one cased character exists |
| `isupper()`      | Cased characters are uppercase and at least one cased character exists |
| `istitle()`      | String follows Python’s title-case classification                      |
| `isascii()`      | All characters are ASCII; the empty string also returns `True`         |
| `isidentifier()` | String is a syntactically valid Python identifier                      |

Examples:

``` python
print("Python".isalpha())    # True
print("Python3".isalnum())   # True
print("123".isdecimal())     # True
print("   ".isspace())       # True
print("".isalpha())          # False
print("".isascii())          # True
```

### 17.1 `isdecimal()`, `isdigit()`, and `isnumeric()`

These methods are not interchangeable:

- `isdecimal()` is the narrowest.
- `isdigit()` includes decimal digits and some additional digit
  characters.
- `isnumeric()` is broader and includes some numeric characters such as
  fractions.

``` python
for sample in ["123", "²", "⅕"]:
    print(
        repr(sample),
        sample.isdecimal(),
        sample.isdigit(),
        sample.isnumeric()
    )
```

Choose the method that matches the input domain. For ordinary decimal
integer parsing, `int()` with exception handling is often more
appropriate.

------------------------------------------------------------------------

## 18. String formatting

### 18.1 f-strings

Formatted string literals are usually the clearest choice:

``` python
name = "Ada"
age = 25

message = f"My name is {name} and I am {age} years old."
print(message)
```

Expressions are allowed inside braces:

``` python
a = 10
b = 20

print(f"Total: {a + b}")
```

### 18.2 Format specifications

``` python
price = 1234.5678

print(f"{price:.2f}")       # 1234.57
print(f"{price:,.2f}")      # 1,234.57
print(f"{price:10.2f}")     # Width 10, right-aligned
print(f"{price:<12.2f}")    # Left-aligned
print(f"{price:^12.2f}")    # Center-aligned
```

| Format    | Purpose                                     |
|:----------|:--------------------------------------------|
| `.2f`     | Two digits after decimal point              |
| `,.2f`    | Thousands separators and two decimal places |
| `>10`     | Right-align in width 10                     |
| `<10`     | Left-align in width 10                      |
| `^10`     | Center-align in width 10                    |
| `04d`     | Integer padded with zeros to width 4        |
| `b`       | Binary representation                       |
| `o`       | Octal representation                        |
| `x` / `X` | Hexadecimal representation                  |
| `%`       | Percentage formatting                       |

``` python
number = 42

print(f"{number:04d}")  # 0042
print(f"{number:b}")    # 101010
print(f"{number:x}")    # 2a

ratio = 0.875
print(f"{ratio:.1%}")   # 87.5%
```

### 18.3 `str.format()`

``` python
name = "Ada"
score = 95

print("Student: {}, Score: {}".format(name, score))

message = "Name: {name}, Score: {score}".format(
    name="Ada",
    score=95
)
```

### 18.4 Percent-style formatting

``` python
name = "Ada"
score = 95

print("Name: %s, Score: %d" % (name, score))
```

This older style remains supported. Prefer f-strings for most new code.

### 18.5 Debugging expressions in f-strings

``` python
value = 42
print(f"{value=}")
```

### 18.6 Formatting is not sanitization

Formatting a value into text does not make it safe for SQL, HTML, shell
commands, or another interpreter. Use the destination system’s
parameterization or escaping mechanism.

------------------------------------------------------------------------

## 19. Multiline text and indentation

Triple-quoted strings preserve the newline and indentation characters
present in the literal.

``` python
message = """
Welcome
to Python
"""
```

Use `textwrap.dedent()` when indentation is included for source-code
readability:

``` python
import textwrap

message = textwrap.dedent("""
    Welcome to Python.
    Learn strings and text processing.
""").strip()

print(message)
```

------------------------------------------------------------------------

## 20. Parsing and validating text

Treat text from users, files, APIs, and external systems as untrusted
input.

### 20.1 Convert numeric text

``` python
raw_value = "125"

try:
    number = int(raw_value)
except ValueError:
    print("Invalid integer")
else:
    print(number)
```

For decimal input:

``` python
raw_value = "125.75"

try:
    amount = float(raw_value)
except ValueError:
    print("Invalid decimal")
else:
    print(amount)
```

Floating-point values cannot represent every decimal fraction exactly.
Financial decimal arithmetic may require `decimal.Decimal`.

### 20.2 Parse a simple delimited record

``` python
record = "Ada,25,Engineering"

name, age_text, department = record.split(",")
age = int(age_text)

print(name, age, department)
```

This assumes exactly three fields and a valid age. Production code must
handle malformed records.

### 20.3 Do not parse CSV with `split(",")`

CSV allows quoted fields containing commas, escaped quotes, and other
rules. Use the `csv` module:

``` python
import csv
from io import StringIO

source = 'Ada,25,"Engineering, Research"\n'
reader = csv.reader(StringIO(source))

for row in reader:
    print(row)
```

Use `csv.DictReader` when the first row contains column names.

### 20.4 Parse JSON with `json`

Do not parse JSON by splitting strings or using `eval()`:

``` python
import json

source = '{"name": "Ada", "age": 25}'
data = json.loads(source)

print(data["name"])
print(data["age"])
```

Invalid JSON raises `json.JSONDecodeError`.

### 20.5 Validate a Python identifier

``` python
import keyword

def is_valid_python_identifier(value):
    return value.isidentifier() and not keyword.iskeyword(value)
```

This checks Python identifier syntax, not username, email, or
database-key validity.

------------------------------------------------------------------------

## 21. Regular expressions

Regular expressions (regex) describe patterns used to search, match,
split, and replace text. Python provides the `re` module.

Regex is useful for pattern-based text processing. It should not replace
a dedicated parser for formats such as HTML, JSON, or CSV.

### 21.1 Import and raw patterns

``` python
import re

pattern = r"\d+"
```

Raw strings are commonly used because they prevent Python’s
string-literal parser from consuming backslashes before the regex engine
sees them.

### 21.2 Common regex tokens

| Pattern     | Meaning                                      |
|:------------|:---------------------------------------------|
| `.`         | Any character except newline by default      |
| `\d`        | Unicode decimal digit by default             |
| `\D`        | Not a decimal digit                          |
| `\w`        | Unicode word character by default            |
| `\W`        | Not a word character                         |
| `\s`        | Whitespace                                   |
| `\S`        | Not whitespace                               |
| `^`         | Start of string; or line with multiline mode |
| `$`         | End of string; or line with multiline mode   |
| `*`         | Zero or more repetitions                     |
| `+`         | One or more repetitions                      |
| `?`         | Zero or one repetition                       |
| `{m}`       | Exactly `m` repetitions                      |
| `{m,n}`     | Between `m` and `n` repetitions              |
| `[abc]`     | One character from the set                   |
| `[^abc]`    | One character not in the set                 |
| `( ... )`   | Capturing group                              |
| `(?: ... )` | Non-capturing group                          |
| `A|B`       | Alternative                                  |
| `\b`        | Word boundary                                |

`\w`, `\d`, and `\s` are Unicode-aware by default for Python string
patterns. Use `re.ASCII` when ASCII-only behavior is required.

### 21.3 `re.search()`

Finds the first match anywhere:

``` python
text = "Order ID: 12345"
match = re.search(r"\d+", text)

if match:
    print(match.group())  # 12345
```

### 21.4 `re.match()`

Checks at the beginning of the string:

``` python
match = re.match(r"Python", "Python programming")
print(match is not None)  # True
```

### 21.5 `re.fullmatch()`

Requires the complete string to match:

``` python
code = "A1234"

if re.fullmatch(r"[A-Z]\d{4}", code):
    print("Valid format")
```

Use `fullmatch()` for whole-field format validation.

### 21.6 `re.findall()` and `re.finditer()`

``` python
text = "Room 12, floor 3, block 45"

print(re.findall(r"\d+", text))
```

`findall()` returns all non-overlapping matches. `finditer()` returns an
iterator of match objects:

``` python
for match in re.finditer(r"\d+", text):
    print(match.group(), match.start(), match.end())
```

### 21.7 `re.sub()` and `re.split()`

``` python
text = "Phone: 9876543210"
masked = re.sub(r"\d(?=\d{4})", "*", text)
print(masked)

parts = re.split(r"[,;|]", "Python,Java;Rust|Go")
print(parts)
```

Test masking rules against the actual required format.

### 21.8 Capturing and named groups

``` python
text = "2026-12-19"

match = re.fullmatch(r"(\d{4})-(\d{2})-(\d{2})", text)

if match:
    year, month, day = match.groups()
    print(year, month, day)
```

Named groups improve readability:

``` python
pattern = (
    r"(?P<year>\d{4})-"
    r"(?P<month>\d{2})-"
    r"(?P<day>\d{2})"
)

match = re.fullmatch(pattern, "2026-12-19")

if match:
    print(match.group("year"))
    print(match.groupdict())
```

A regex can validate a date’s shape but not necessarily its calendar
validity. Use `datetime.date` for real date validation.

### 21.9 Greedy and non-greedy quantifiers

Quantifiers are greedy by default:

``` python
text = "<b>one</b><b>two</b>"

print(re.findall(r"<b>.*</b>", text))
print(re.findall(r"<b>.*?</b>", text))
```

The `*?` form is non-greedy. It matches the shortest portion that
permits the overall pattern to succeed.

### 21.10 Regex flags

| Flag                     | Purpose                                            |
|:-------------------------|:---------------------------------------------------|
| `re.IGNORECASE` / `re.I` | Case-insensitive matching                          |
| `re.MULTILINE` / `re.M`  | `^` and `$` work at line boundaries                |
| `re.DOTALL` / `re.S`     | `.` also matches newline                           |
| `re.ASCII` / `re.A`      | ASCII-only behavior for selected character classes |
| `re.VERBOSE` / `re.X`    | Whitespace and comments in patterns                |

``` python
pattern = re.compile(r"python", re.IGNORECASE)
print(pattern.search("I use PYTHON").group())
```

### 21.11 Compile and escape patterns

``` python
email_like_pattern = re.compile(r"[^@\s]+@[^@\s]+\.[^@\s]+")

for value in ["ada@example.com", "invalid"]:
    print(value, bool(email_like_pattern.fullmatch(value)))
```

This is a simple format filter, not complete email validation.

If user text must be treated literally inside a regex, use
`re.escape()`:

``` python
user_text = "price (USD)"
pattern = re.compile(re.escape(user_text))

print(bool(pattern.search("The price (USD) is shown.")))
```

Avoid ambiguous nested quantifiers that can cause catastrophic
backtracking on adversarial input. Use a proper parser for complex
structured languages.

------------------------------------------------------------------------

## 22. Reading and writing text files

Text files store bytes. Text I/O decodes bytes into `str` when reading
and encodes `str` into bytes when writing.

### 22.1 Read with an explicit encoding

``` python
with open("notes.txt", "r", encoding="utf-8") as file:
    content = file.read()

print(content)
```

The `with` statement ensures the file is closed when the block exits.

### 22.2 Write a text file

``` python
message = "Python text processing\n"

with open("output.txt", "w", encoding="utf-8") as file:
    file.write(message)
```

Mode `"w"` truncates an existing file. Use `"a"` to append.

### 22.3 Read line by line

``` python
with open("large_file.txt", "r", encoding="utf-8") as file:
    for line in file:
        print(line.rstrip("\n"))
```

Line-by-line iteration avoids loading the entire file into memory.

### 22.4 Newline handling

Python text I/O supports universal newline handling. When reading,
common newline conventions are translated according to the `newline`
argument. When writing with `newline=None`, platform-specific
translation is used.

For most text files, the default behavior is appropriate. When exact
newline preservation matters, understand `open()`’s `newline` parameter.

### 22.5 Handle decoding errors

``` python
try:
    with open("input.txt", "r", encoding="utf-8") as file:
        content = file.read()
except UnicodeDecodeError as error:
    print("The file is not valid UTF-8:", error)
```

Do not guess an encoding and silently discard invalid bytes. Use the
encoding documented by the data source whenever possible.

### 22.6 `pathlib`

``` python
from pathlib import Path

path = Path("notes.txt")

path.write_text("Hello Python\n", encoding="utf-8")
content = path.read_text(encoding="utf-8")

print(content)
```

------------------------------------------------------------------------

## 23. Text-processing design principles

1.  **Separate normalization from validation.** Normalization transforms
    representation; validation checks a rule.
2.  **Preserve original data when needed.** Keep exact submitted text
    separately if audit or display requirements demand it.
3.  **Define case policy.** Choose case-sensitive, Unicode
    case-insensitive, ASCII-only, or locale-specific comparison
    deliberately.
4.  **Define whitespace policy.** `strip()` does not solve every
    invisible-character problem.
5.  **Use standard parsers.** Prefer `csv`, `json`, `datetime`,
    `ipaddress`, and `urllib.parse` for their formats.
6.  **Avoid unsafe evaluation.** Never use `eval()` to parse untrusted
    text.
7.  **Build large output with `join()`.** Collect fragments before
    combining them.
8.  **Define the counting unit.** State whether a metric counts bytes,
    code points, grapheme clusters, or words.

------------------------------------------------------------------------

## 24. Security considerations

Text is often interpreted by another language or system. Treat untrusted
text as data, not executable instructions.

### 24.1 SQL injection

Do not insert untrusted values into SQL using string formatting:

``` python
# Unsafe:
# query = f"SELECT * FROM users WHERE name = '{user_input}'"
```

Use parameterized queries provided by the database driver.

### 24.2 HTML injection and cross-site scripting

Untrusted text inserted into HTML may be interpreted as markup or
script. Use context-appropriate output escaping or safe templating. HTML
escaping is not interchangeable with JavaScript, CSS, or URL encoding.

### 24.3 Shell injection

Do not concatenate untrusted input into shell commands. Prefer
`subprocess` with an argument list and avoid `shell=True` unless
carefully justified.

### 24.4 Unicode confusables

Some Unicode characters look similar but are distinct code points. Latin
`a` and Cyrillic `а`, for example, are different characters. This can
affect usernames, domains, identifiers, and security-sensitive
comparisons.

Normalization does not eliminate all confusables. Sensitive systems may
need explicit identifier policies and confusable detection.

### 24.5 Bidirectional text

Unicode includes bidirectional control characters for right-to-left
text. These can make displayed text appear in a different order from its
underlying sequence. Expose invisible control characters when auditing
suspicious identifiers or source-like text.

### 24.6 Log injection

Untrusted input may contain newline or control characters that forge or
disrupt log entries. Use structured logging and encode fields according
to the log format.

------------------------------------------------------------------------

# Practical Labs

Complete the labs in order. Implement each task yourself before
consulting the reference code. Test normal values, boundary cases, and
invalid inputs.

## Lab 1 — String inspection tool

**Requirements**

- Read a line of text.
- Display its length.
- Display first and last code points when present.
- Display reversed, uppercase, and lowercase forms.
- Handle an empty string.

``` python
text = input("Enter text: ")

print("Length:", len(text))

if text:
    print("First code point:", text[0])
    print("Last code point:", text[-1])
else:
    print("The string is empty.")

print("Reversed:", text[::-1])
print("Uppercase:", text.upper())
print("Lowercase:", text.lower())
```

**Challenge:** Explain why reversing by slicing may not preserve the
visual order of complex emoji sequences.

## Lab 2 — Character statistics

Count total code points, alphabetic code points, decimal digits,
whitespace, uppercase, lowercase, and other code points.

``` python
def character_statistics(text):
    stats = {
        "total": len(text),
        "alphabetic": 0,
        "decimal_digits": 0,
        "whitespace": 0,
        "uppercase": 0,
        "lowercase": 0,
        "other": 0,
    }

    for character in text:
        if character.isalpha():
            stats["alphabetic"] += 1
        elif character.isdecimal():
            stats["decimal_digits"] += 1
        elif character.isspace():
            stats["whitespace"] += 1
        else:
            stats["other"] += 1

        if character.isupper():
            stats["uppercase"] += 1
        if character.islower():
            stats["lowercase"] += 1

    return stats


print(character_statistics("Python 3.12 — नमस्ते"))
```

The `other` category is defined by the first classification chain.
Uppercase and lowercase counters are additional classifications, not
mutually exclusive categories.

## Lab 3 — Palindrome text checker

Requirements: ignore case, whitespace, and basic punctuation; preserve
letters and digits; document the normalization policy.

``` python
def normalize_for_palindrome(text):
    return "".join(
        character.casefold()
        for character in text
        if character.isalnum()
    )


def is_text_palindrome(text):
    normalized = normalize_for_palindrome(text)
    return normalized == normalized[::-1]


print(is_text_palindrome("Never odd or even"))
print(is_text_palindrome("A man, a plan, a canal: Panama"))
```

This is a code-point-based simplified palindrome check, not
grapheme-cluster-aware linguistic processing.

## Lab 4 — Word and character frequency analyzer

``` python
from collections import Counter
import re


def analyze_text(text):
    words = re.findall(r"\b\w+\b", text.casefold())
    word_frequency = Counter(words)
    character_frequency = Counter(text)

    return {
        "word_count": len(words),
        "word_frequency": word_frequency,
        "character_frequency": character_frequency,
        "top_words": word_frequency.most_common(5),
    }


result = analyze_text("Python is powerful. Python is readable.")

print("Word count:", result["word_count"])
print("Top words:", result["top_words"])
print("Character frequency:", result["character_frequency"])
```

The regex tokenization is not a complete natural-language tokenizer.

## Lab 5 — Text cleaning pipeline

Requirements: NFC normalization, collapse whitespace to one ordinary
space, case folding, preserve original input.

``` python
import re
import unicodedata


def clean_text(text):
    normalized = unicodedata.normalize("NFC", text)
    collapsed = re.sub(r"\s+", " ", normalized)
    return collapsed.strip().casefold()


raw = "  PYTHON   Programming \n"

print(clean_text(raw))
print(raw)
```

**Challenge:** Add options to preserve case and preserve line breaks.

## Lab 6 — Username validator

Define this deliberately simple policy:

- Length from 3 to 20 code points.
- First character must be a letter.
- Remaining characters may be letters, digits, or underscore.
- Whitespace is rejected.

``` python
def is_valid_username(username):
    if not 3 <= len(username) <= 20:
        return False

    if not username[0].isalpha():
        return False

    return all(
        character.isalnum() or character == "_"
        for character in username
    )


for value in ["ada", "Ada_25", "2ada", "ab", "ada lovelace"]:
    print(value, is_valid_username(value))
```

**Challenge:** Decide whether non-ASCII letters, normalization, and
confusable-character checks should be permitted.

## Lab 7 — Email-like format filter with regex

``` python
import re

pattern = re.compile(r"[^@\s]+@[^@\s]+\.[^@\s]+")


def looks_like_email(value):
    return pattern.fullmatch(value) is not None


for value in [
    "ada@example.com",
    "invalid",
    "ada @example.com",
    "ada@example",
]:
    print(value, looks_like_email(value))
```

This is a simple shape filter, not complete email validation or proof of
mailbox ownership.

## Lab 8 — Extract structured information from logs

Input example:

``` text
2026-12-19 10:30:45 ERROR user_id=42 message="Login failed"
```

Extract date, time, log level, user ID, and message:

``` python
import re

log_line = (
    '2026-12-19 10:30:45 ERROR '
    'user_id=42 message="Login failed"'
)

pattern = re.compile(
    r"(?P<date>\d{4}-\d{2}-\d{2}) "
    r"(?P<time>\d{2}:\d{2}:\d{2}) "
    r"(?P<level>[A-Z]+) "
    r"user_id=(?P<user_id>\d+) "
    r'message="(?P<message>[^"]*)"'
)

match = pattern.fullmatch(log_line)

if match:
    data = match.groupdict()
    data["user_id"] = int(data["user_id"])
    print(data)
else:
    print("Invalid log format")
```

**Challenge:** Validate date and time using `datetime`, not regex alone.

## Lab 9 — Unicode normalization experiment

``` python
import unicodedata

first = "\u00E9"
second = "e\u0301"

print("Original equality:", first == second)
print("Lengths:", len(first), len(second))

first_nfc = unicodedata.normalize("NFC", first)
second_nfc = unicodedata.normalize("NFC", second)

print("NFC equality:", first_nfc == second_nfc)
print("UTF-8 bytes:", first.encode("utf-8"), second.encode("utf-8"))
```

Explain why visually identical strings may compare unequal before
normalization.

## Lab 10 — Encoding and decoding laboratory

``` python
text = "Python नमस्ते 😀"

utf8_data = text.encode("utf-8")
utf16_data = text.encode("utf-16")

print("Original code points:", len(text))
print("UTF-8 bytes:", len(utf8_data))
print("UTF-16 bytes:", len(utf16_data))

print(utf8_data.decode("utf-8"))
print(utf16_data.decode("utf-16"))

try:
    print(utf8_data.decode("ascii"))
except UnicodeDecodeError as error:
    print("Decoding failed:", error)
```

Explain why the correct codec matters and why silently ignoring errors
can corrupt data.

## Lab 11 — File-based text analyzer

Requirements: count lines, code points, whitespace-separated words, and
common words; process line by line; handle missing files and decoding
errors.

``` python
from collections import Counter


def analyze_file(path):
    line_count = 0
    character_count = 0
    word_count = 0
    frequencies = Counter()

    with open(path, "r", encoding="utf-8") as file:
        for line in file:
            line_count += 1
            character_count += len(line)

            words = line.casefold().split()
            word_count += len(words)
            frequencies.update(words)

    return {
        "lines": line_count,
        "code_points": character_count,
        "words": word_count,
        "top_words": frequencies.most_common(10),
    }


try:
    print(analyze_file("sample.txt"))
except FileNotFoundError:
    print("File not found.")
except UnicodeDecodeError:
    print("The file is not valid UTF-8.")
```

This counts whitespace-separated tokens, not linguistically segmented
words.

## Lab 12 — CSV and JSON processing

``` python
import csv
import json
from io import StringIO

csv_text = 'Ada,25,"Engineering, Research"\n'
row = next(csv.reader(StringIO(csv_text)))
print(row)

json_text = '{"name": "Ada", "age": 25}'
data = json.loads(json_text)

if (
    isinstance(data, dict)
    and isinstance(data.get("name"), str)
    and isinstance(data.get("age"), int)
):
    print("Valid record:", data)
else:
    print("Invalid record")
```

**Challenge:** Write reusable validators and distinguish `bool` from
`int` when a strict integer field is required, because `bool` is a
subclass of `int`.

## Lab 13 — Mini project: multilingual text-processing toolkit

Build a command-line application with:

1.  Text inspection.
2.  Character and word frequency.
3.  Case conversion.
4.  Whitespace cleaning.
5.  Unicode normalization.
6.  Encoding and decoding demonstration.
7.  Regex extraction.
8.  Text-file analysis.
9.  Exit.

Requirements:

- Keep operations in separate functions.
- Use a menu loop and `match-case`.
- Preserve original input when transformations are requested.
- Define whether counts refer to bytes, code points, grapheme clusters,
  or words.
- Use explicit UTF-8 for file operations.
- Handle missing files and invalid input.
- Do not use `eval()`.
- Use standard parsers for CSV and JSON.
- Test empty strings, multilingual text, combining marks, and invalid
  encodings.

Suggested project structure:

``` text
text_toolkit/
├── main.py
├── text_analysis.py
├── normalization.py
├── encoding_tools.py
├── file_processing.py
├── validators.py
└── tests/
    ├── test_text_analysis.py
    ├── test_normalization.py
    └── test_encoding.py
```

------------------------------------------------------------------------

# Advanced Practice and Assessment

## A. Conceptual questions

1.  What is a Python string?
2.  Why are strings immutable?
3.  What is the difference between `str` and `bytes`?
4.  What does `len()` count?
5.  Explain positive and negative indexing.
6.  Explain `start`, `stop`, and `step` in slicing.
7.  Why do slices generally avoid `IndexError`?
8.  What is a raw string literal?
9.  Why can a raw string not end with an odd number of backslashes?
10. What is Unicode?
11. What is a Unicode code point?
12. What is the difference between Unicode and UTF-8?
13. What do `ord()` and `chr()` do?
14. Why can visually identical strings compare unequal?
15. Explain code points versus grapheme clusters.
16. Why is `len()` not a universal visible-character counter?
17. What are NFC and NFD?
18. Explain canonical versus compatibility normalization.
19. Why should NFKC not be applied blindly?
20. Explain encoding and decoding.
21. Compare UTF-8, UTF-16, and UTF-32.
22. Why can ASCII encoding fail for multilingual text?
23. Compare `lower()` and `casefold()`.
24. Compare `find()` and `index()`.
25. What does `join()` do?
26. Compare `split()` and `rsplit()`.
27. Compare `isdecimal()`, `isdigit()`, and `isnumeric()`.
28. What is an f-string?
29. Why is formatting not input sanitization?
30. Why should CSV be parsed with `csv`?
31. Compare `re.search()`, `re.match()`, and `re.fullmatch()`.
32. What is a capturing group?
33. What is greedy matching?
34. Why are raw strings useful for regex?
35. What is catastrophic regex backtracking?
36. Why should `eval()` not parse user input?
37. Why should text files use explicit encodings?
38. What are Unicode confusables?
39. Why is normalization not a complete security solution?
40. When should a parser be preferred over regex?

## B. Predict the output

**1.**

``` python
text = "Python"
print(text[-1])
print(text[1:4])
print(text[::-1])
```

**2.**

``` python
text = "banana"
print(text.count("ana"))
print(text.find("na"))
print(text.rfind("na"))
```

**3.**

``` python
text = "  Python  "
print(repr(text.strip()))
print(repr(text.lstrip()))
print(repr(text.rstrip()))
```

**4.**

``` python
print("123".isdecimal())
print("²".isdecimal())
print("²".isdigit())
print("²".isnumeric())
```

**5.**

``` python
first = "\u00E9"
second = "e\u0301"

print(first == second)
print(len(first), len(second))
```

**6.**

``` python
text = "A₹😀"
print(len(text))
print(len(text.encode("utf-8")))
```

**7.**

``` python
print("".join(["Py", "thon"]))
print("-".join(["A", "B", "C"]))
```

**8.**

``` python
name = "Ada"
score = 95.678

print(f"{name:<10}{score:>8.2f}")
```

## C. Find and fix the bug

1.  A program tries to assign to `text[0]`.
2.  A program assumes `len(text)` always equals visible character count.
3.  A program compares Unicode strings without considering normalization
    requirements.
4.  A program decodes UTF-8 bytes using ASCII.
5.  A program treats `find()` returning `-1` as a valid index.
6.  A program uses `strip("http://")` expecting it to remove that exact
    prefix.
7.  A program parses CSV using `line.split(",")`.
8.  A program uses `eval()` to parse JSON.
9.  A regex uses `match()` when the entire input must be validated.
10. A program repeatedly concatenates fragments to build a large string.
11. A program assumes `lower()` handles every Unicode caseless
    comparison.
12. A regex checks a date’s shape but never checks calendar validity.

## D. Programming challenges

1.  Reverse a string without slicing.
2.  Count vowels, consonants, digits, whitespace, and punctuation.
3.  Find the first non-repeating code point.
4.  Find the first repeating code point.
5.  Remove duplicate code points while preserving first-occurrence
    order.
6.  Determine whether two strings are anagrams under a defined
    normalization policy.
7.  Find the longest word in a sentence.
8.  Find the most frequent word while handling punctuation.
9.  Implement run-length encoding, such as `aaabbc` to `a3b2c1`.
10. Decode run-length encoded text with validation.
11. Compress repeated whitespace while preserving line boundaries.
12. Convert snake_case to camelCase.
13. Convert camelCase to snake_case, including acronym edge cases.
14. Mask all but the final four digits of an identifier.
15. Extract URLs and parse components with `urllib.parse`.
16. Validate ISO-formatted dates using `datetime`.
17. Compare strings using NFC normalization and case folding.
18. Detect suspicious control characters.
19. Build a word-frequency analyzer for a large UTF-8 file.
20. Parse structured logs with named regex groups.
21. Implement a basic safe template renderer with explicit placeholders.
22. Build a multilingual report with clearly defined counting units.
23. Compare UTF-8 byte lengths for a multilingual corpus.
24. Create tests for Unicode normalization edge cases.
25. Design a username policy addressing normalization and confusables.

------------------------------------------------------------------------

## Knowledge checkpoint

- [ ] Create strings using common literal forms.
- [ ] Explain escape sequences and raw strings.
- [ ] Explain string immutability.
- [ ] Use indexing and slicing.
- [ ] Iterate over strings and count frequencies.
- [ ] Distinguish code points from grapheme clusters.
- [ ] Explain Unicode and code points.
- [ ] Use `ord()` and `chr()`.
- [ ] Normalize with NFC, NFD, NFKC, and NFKD.
- [ ] Distinguish `str` from `bytes`.
- [ ] Encode and decode using explicit codecs.
- [ ] Explain UTF-8, UTF-16, UTF-32, and ASCII.
- [ ] Use case conversion and case folding appropriately.
- [ ] Search, replace, split, join, and trim text.
- [ ] Use classification methods correctly.
- [ ] Format output using f-strings and format specifications.
- [ ] Parse CSV and JSON with standard-library parsers.
- [ ] Use regex search, matching, groups, substitution, and splitting.
- [ ] Read and write files using explicit encodings.
- [ ] Recognize text-processing security risks.
- [ ] Complete the multilingual text-processing toolkit.

## Chapter summary

Python strings are immutable Unicode text sequences. Indexing and
slicing operate on code-point positions, and `len()` counts code points
rather than user-perceived grapheme clusters. Text that looks identical
can have different Unicode representations, so normalization may be
required before comparison or storage.

Encoding converts text (`str`) into bytes; decoding converts bytes back
into text. UTF-8 is a widely used variable-length encoding, but the
correct codec must come from the data format or protocol rather than
guesswork.

Python provides rich operations for case conversion, searching,
replacement, splitting, joining, trimming, classification, and
formatting. The `re` module supports pattern-based processing, while
dedicated modules such as `csv` and `json` should be used for their
respective formats.

Professional text processing requires explicit policies for encoding,
normalization, case, whitespace, validation, and security. Always
identify what is being counted—bytes, code points, grapheme clusters, or
words—and choose tools that match the data.

------------------------------------------------------------------------

## Further reading and official references

- Python Tutorial — Text Sequence Type (`str`):
  https://docs.python.org/3/library/stdtypes.html#text-sequence-type-str
- Python Standard Library — String methods:
  https://docs.python.org/3/library/stdtypes.html#string-methods
- Python Standard Library — `str.encode()`:
  https://docs.python.org/3/library/stdtypes.html#str.encode
- Python Standard Library — `unicodedata`:
  https://docs.python.org/3/library/unicodedata.html
- Python Standard Library — `codecs`:
  https://docs.python.org/3/library/codecs.html
- Python Standard Library — `re`:
  https://docs.python.org/3/library/re.html
- Python Standard Library — `csv`:
  https://docs.python.org/3/library/csv.html
- Python Standard Library — `json`:
  https://docs.python.org/3/library/json.html
- Python Standard Library — `textwrap`:
  https://docs.python.org/3/library/textwrap.html
- Unicode Consortium — The Unicode Standard:
  https://www.unicode.org/standard/standard.html
- Unicode Consortium — Unicode FAQ: https://www.unicode.org/faq/
