# 🐍 Python Guide 1: Core Syntax, Data Structures & Comprehensions
================================================================================

# 🐍 Python Guide 1: Core Syntax, Data Structures & Comprehensions

Foundational Python ergonomics for Data Engineers: primitive types, walrus operator, string methods, core
collections, and comprehensions.

## 1. Variables, Data Types & Type Casting
### 1.1 Primitive Types
Every pipeline variable starts as one of Python's built-in scalar types: `int`, `float`, `complex`, `bool`, `str`, or `None`. Python infers the type dynamically at assignment, and `type(x).__name__` returns its class name for debugging or logging. Watch out for `None`, which is a singleton of `NoneType` representing a missing value rather than `0` or `""`.

```python
# Integers, floats, complex numbers, booleans, strings, and None
x = 42
pi = 3.14159
c = 2 + 3j
flag = True
name = "Data Pipeline"
empty = None

print(f"x: {type(x).__name__}, pi: {type(pi).__name__}, flag: {type(flag).__name__}, empty: {type(empty).__name__}")
```

```text
[Cell Execution Output]
x: int, pi: float, flag: bool, empty: NoneType
```

---

### 1.2 Type Inspection
Before running math or string operations on dynamic inputs, you need to verify the value's runtime type so pipelines fail fast instead of throwing cryptic errors downstream. Use `isinstance(val, (int, float))` over `type(val) is float` in production code because `isinstance()` handles inheritance and accepts a tuple of allowed types. One classic gotcha is that `bool` is a subclass of `int`, so `isinstance(True, int)` returns `True`.

```python
val = 3.14
print("type is float:", type(val) is float)
print("isinstance check (int or float):", isinstance(val, (int, float)))
```

```text
[Cell Execution Output]
type is float: True
isinstance check (int or float): True
```

---

### 1.3 Type Casting
Raw CSV fields, JSON payloads, and API parameters frequently arrive as strings that must be converted before arithmetic or database loading. Calling `int()`, `float()`, or `str()` creates a new value of the target type explicitly since Python refuses implicit coercion between strings and numbers. Be aware that `int("12.5")` or `int("bad")` raises a `ValueError`, so validate or wrap untrusted inputs in `try/except`.

```python
raw_num = "128"
as_int = int(raw_num)
as_float = float(raw_num)
as_str = str(as_int)

print(f"int: {as_int}, float: {as_float}, str: '{as_str}'")
```

```text
[Cell Execution Output]
int: 128, float: 128.0, str: '128'
```

---

### 1.4 Truthy vs Falsy Values
In Python, any object can be evaluated as a boolean inside an `if` check without writing `len(x) > 0` or `x != ""`. Empty containers (`""`, `[]`, `{}`, `set()`), zero (`0`, `0.0`), `None`, and `False` evaluate to `False`, while non-empty containers and non-zero numbers evaluate to `True`. This trips developers up when checking numeric fields—`if count:` skips valid `0` values, so use `if count is not None:` whenever zero is meaningful.

```python
falsy_items = [0, 0.0, "", [], {}, set(), None, False]
truthy_items = [1, -5, "hello", [],[0], {"k": "v"}, True]

print("All falsy items evaluate to False:", not any(bool(x) for x in falsy_items))
print( [bool(x) for x in truthy_items])
print("All truthy items evaluate to True:", all(bool(x) for x in truthy_items))
```

```text
[Cell Execution Output]
All falsy items evaluate to False: True
[True, True, True, False, True, True, True]
All truthy items evaluate to True: False
```

---

## 2. Operators & Expressions
### 2.1 Arithmetic Operators
Data pipelines constantly compute batch sizes, pagination offsets, and retry backoffs alongside normal division. True division (`/`) always returns a `float`, whereas floor division (`//`) drops the remainder toward negative infinity and modulo (`%`) gives the remainder. Exponentiation (`**`) handles powers directly without importing `math.pow`.

```python
a, b = 17, 5 
print(f"Division (a / b): {a / b:.2f}")
print(f"Floor Div (a // b): {a // b}")
print(f"Modulo (a % b): {a % b}")
print(f"Exponent (b ** 3): {b ** 3}")
```

```text
[Cell Execution Output]
Division (a / b): 3.40
Floor Div (a // b): 3
Modulo (a % b): 2
Exponent (b ** 3): 125
```

---

### 2.2 Comparison & Logical Operators
Conditional routing and data validation rules combine comparisons (`<`, `==`) with short-circuit boolean operators (`and`, `or`, `not`). Python evaluates `and` and `or` lazily from left to right, stopping as soon as the outcome is guaranteed—which prevents crashes like `user is not None and user.active`. Note that these operators are for scalar Python values; Pandas/NumPy arrays require bitwise `&`, `|`, and `~` instead.

```python
# x, y = 10, 20   #Basic
# print("Comparison x < y:", x < y)
# print("Equality x == y:", x == y)
# print("Logical and (x > 5 and y < 30):", x > 5 and y < 30)
# print("Logical not:", not (x == y))
```

---

### 2.3 Identity (`is`) vs Equality (`==`) & Membership (`in`)
Bugs happen when developers confuse value equality with memory identity, especially with mutable objects like lists or dicts. `==` compares the contents of two objects, while `is` checks whether both variables point to the exact same object in memory—so reserve `is` strictly for singletons like `None`. The `in` operator checks membership cleanly across lists, dicts (keys), sets, and substrings.

```python
# list1 = [1, 2, 3]
# list2 = [1, 2, 3]
# list3 = list1

# # print("list1 == list2 (same values):", list1 == list2)#NI
# # print("list1 is list2 (same object in memory):", list1 is list2)#NI
# # print("list1 is list3 (same reference):", list1 is list3) #NI
# print("2 in list1 (membership check):", 2 in list1)
```

---

### 2.4 Ternary Conditional Operator
Simple value assignments based on a condition often bloat into four-line `if/else` blocks that clutter transformation code. The inline ternary expression (`value_if_true if cond else value_if_false`) picks between two branches in one readable expression and only evaluates the chosen branch. Avoid nesting ternaries—once you have more than two branches, a regular `if/elif/else` block is far easier to maintain.

```python
# score = 82 #basic
# result = "Pass" if score >= 70 else "Fail"#NI
# print(f"Score {score} -> Result: {result}")#NI
```

---

### 2.5 Walrus Operator (`:=`)
Without the walrus operator, you have to compute a value like `len(pipeline_name)` on one line and check it on the next, or call an expensive function twice inside a condition. `:=` assigns the result to a variable and returns that same value inside the `if` or `while` expression (Python 3.8+). Always wrap the assignment in parentheses when combining it with comparison operators like `>` so operator precedence binds properly.

```python
pipeline_name = "bronze_to_silver_etl"
if (length := len(pipeline_name)) > 15:
    print(f"Name '{pipeline_name}' is long ({length} chars)")
```

```text
[Cell Execution Output]
Name 'bronze_to_silver_etl' is long (20 chars)
```

---

## 3. Strings & String Methods
### 3.1 String Slicing & Indexing
Extracting fixed-width prefixes, file suffixes, or reversed tokens from identifiers avoids heavyweight regex calls. Python's slice syntax `text[start:stop:step]` returns a new substring because strings are immutable, with `stop` excluded and negative indices counting from the end. Using a step of `-1` (`[::-1]`) reverses the string, while out-of-bounds slices quietly return `""` instead of raising an `IndexError`.

```python
text = "DATA_ENGINEERING"  
# print("First 4 chars [0:4]:", text[0:4])
# print("Last 4 chars [-4:]:", text[-4:])
print("Every 2nd char [::2]:", text[::2])
print("Reversed string [::-1]:", text[::-1])
```

```text
[Cell Execution Output]
Every 2nd char [::2]: DT_NIERN
Reversed string [::-1]: GNIREENIGNE_ATAD
```

---

### 3.2 Common String Methods
Messy ingestion strings almost always arrive with stray whitespace, inconsistent casing, and varying delimiters. Chaining `.strip()`, `.upper()`, `.replace()`, `.split()`, and `"_".join()` normalizes text into clean keys without mutating the original string. Notice the `[w for w in words if w]` guard before joining—calling `.split(" ")` on consecutive spaces creates empty `""` entries that would leave double underscores.

```python
raw = "   Tech News & ARR Platform   "
clean = raw.strip()
print("Cleaned:", clean)
print("Upper:", clean.upper())
print("Replaced:", clean.replace("Tech", "Modern Tech"))

words = clean.split(" ")
rejoined = "_".join([w for w in words if w])
print("Rejoined with '_':", rejoined)
```

```text
[Cell Execution Output]
Cleaned: Tech News & ARR Platform
Upper: TECH NEWS & ARR PLATFORM
Replaced: Modern Tech News & ARR Platform
Rejoined with '_': Tech_News_&_ARR_Platform
```

---

### 3.3 Formatted Strings (f-strings)
Logs, currency reports, and SQL templates need predictable alignment and rounding without clunky `.format()` or `%` placeholders. f-strings evaluate expressions inline and apply format specs after the colon—such as `:>15` for right-padding, `,.2f` for thousand-separated decimals, and `#x` for hex output. Because they evaluate at runtime, never interpolate untrusted user input into SQL queries with f-strings (use parameterized queries instead).

```python
revenue = 1450000.758
company = "Databricks"

print(f"Company: {company:>15}")
print(f"Revenue (rounded 2 decimals): ${revenue:,.2f}")
print(f"Hex format for 255: {255:#x}")
```

```text
[Cell Execution Output]
Company:      Databricks
Revenue (rounded 2 decimals): $1,450,000.76
Hex format for 255: 0xff
```

---

### 3.4 Regular Expressions (`re`)
Unstructured application logs mix timestamps, IPs, and key-value status codes that simple `.split()` calls cannot reliably pull apart. `re.search()` scans a string for the first match and returns a Match object where `.group(0)` is the full match and `.group(1)` is the first capture group inside `(...)`. Gotcha: `re.search()` returns `None` when nothing matches, so calling `.group()` blindly crashes with `AttributeError` in production logs.

```python
import re

log = "2026-09-24 [ERROR] failed at host 192.168.1.42 with code=404 one"
date = re.search(r"\d{4}-\d{2}-\d{2}", log).group(0)
ip = re.search(r"\d+\.\d+\.\d+\.\d+", log).group(0)
code = re.search(r"code=(\d+)", log).group(1)

print(f"Date: {date} | IP: {ip} | Code: {code}")
```

```text
[Cell Execution Output]
Date: 2026-09-24 | IP: 192.168.1.42 | Code: 404
```

---

## 4. Core Data Structures
### 4.1 Lists (Mutable Sequence)
Lists hold ordered, changeable collections when you need to accumulate records, reorder items, or pop elements by position. `.append()` adds one item, `.extend()` unpacks another iterable into the list, `.insert()` shifts elements right, and `.pop(idx)` removes and returns the element at `idx`. Calling `sorted(items)` returns a new sorted list and leaves the original intact, whereas `items.sort()` mutates in place and returns `None`.

```python
# basic
# items = [10, 20, 30]
# items.append(40)
# items.extend([50, 60])
# items.insert(1, 15)
# removed = items.pop(2)  # removes element at index 2 (20)

# print(f"List: {items}, Removed: {removed}")
# print(f"Sorted desc: {sorted(items, reverse=True)}")
```

```text
[Cell Execution Output]
List: [10, 15, 30, 40, 50, 60], Removed: 20
Sorted desc: [60, 50, 40, 30, 15, 10]
```

---

### 4.2 Tuples & Unpacking (Immutable Sequence)
Tuples store fixed record shapes (like coordinates or composite keys) that should not be accidentally mutated after creation. Unpacking assigns elements directly to named variables, and the starred target (`*middle`) absorbs any remaining items into a list regardless of length. Because tuples are immutable and hashable (when their items are hashable), you can safely use them as dictionary keys or set elements.

```python
point = (10, 20, 30)
x, y, z = point
first, *middle, last = (1, 2, 3, 4, 5)

print(f"Unpacked point: x={x}, y={y}, z={z}")
print(f"Head={first}, Middle={middle}, Tail={last}")
```

```text
[Cell Execution Output]
Unpacked point: x=10, y=20, z=30
Head=1, Middle=[2, 3, 4], Tail=5
```

---

### 4.3 NamedTuples
Raw tuples force readers to remember magic index numbers like `rec[2]` for revenue, which hurts readability and invites off-by-one bugs. `collections.namedtuple` generates a lightweight immutable tuple subclass where fields are accessible by name (`rec.company`, `rec.arr_M`) with minimal memory overhead. It works great for read-only row records; if you need default values or mutable fields, prefer a `@dataclass`.

```python
from collections import namedtuple

Record = namedtuple("Record", ["id", "company", "arr_M"])
rec = Record(id=1, company="Stripe", arr_M=1400.0)

print(f"NamedTuple: {rec.company} -> ARR: ${rec.arr_M}M (id={rec.id})")
```

```text
[Cell Execution Output]
NamedTuple: Stripe -> ARR: $1400.0M (id=1)
```

---

### 4.4 Dictionaries (Key-Value Maps)
Dictionaries provide O(1) average-time lookup for metadata maps, JSON payloads, and configuration overrides. Using `.get(key, default)` avoids `KeyError` crashes when optional fields are missing, and the Python 3.9+ union operator (`|`) merges two dicts into a new dict without mutating either input. When keys collide during `dict1 | extras`, values from the right-hand dictionary win.

```python
dict1 = {"name": "Snowflake", "industry": "Cloud", "arr": 2000}
dict1["founded"] = 2012

# Safe retrieval with fallback default
print("Industry:", dict1.get("industry"))
print("Valuation (with fallback):", dict1.get("valuation", "N/A"))

# Dictionary merge operator (|)
extras = {"valuation": 55000, "stage": "Public"}
merged = dict1 | extras
print("Merged dictionary:", merged)
```

```text
[Cell Execution Output]
Industry: Cloud
Valuation (with fallback): N/A
Merged dictionary: {'name': 'Snowflake', 'industry': 'Cloud', 'arr': 2000, 'founded': 2012, 'valuation': 55000, 'stage': 'Public'}
```

---

### 4.5 Sets & Set Operations
Comparing schema columns, primary keys, or tag lists with nested loops scales poorly at O(n^2). Sets store unique hashable elements and let you compute union (`|`), intersection (`&`), difference (`-`), and symmetric difference (`^`) in near-linear time. Sets are unordered and cannot hold unhashable items like lists; use `frozenset` when you need an immutable set that can act as a dict key.

```python
# set_a = {1, 2, 3, 4, 5}
# set_b = {4, 5, 6, 7, 8}

# print("Union (A | B):", set_a | set_b)
# print("Intersection (A & B):", set_a & set_b)
# print("Difference (A - B):", set_a - set_b)
# print("Symmetric Difference (A ^ B):", set_a ^ set_b)

# immutable_set = frozenset([10, 20, 30])
# print("FrozenSet:", immutable_set)
```

---

## 5. Comprehensions
### 5.1 List Comprehension
Replacing simple `for` loops plus `.append()` boilerplate with a list comprehension makes filtering and mapping transformations concise and faster in CPython. The syntax `[expr for item in iterable if cond]` builds a brand-new list eagerly in memory. Keep comprehensions to one or two simple clauses—if logic needs multiple conditions or side effects, fall back to a normal loop.

```python
nums = range(1, 11)
even_squares = [x**2 for x in nums if x % 2 == 0]
print("Even squares:", even_squares)
```

```text
[Cell Execution Output]
Even squares: [4, 16, 36, 64, 100]
```

---

### 5.2 Nested List Comprehension
Batched APIs and matrix outputs often arrive as lists of lists that must be flattened into a single stream of records. In a nested comprehension, the loops execute left-to-right in the exact same order as nested `for` statements: outer loop (`for row in matrix`) first, inner loop (`for val in row`) second. Getting that order backwards is the most common bug when reading or writing nested comprehensions.

```python
matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
flattened = [val for row in matrix for val in row]
print("Flattened matrix:", flattened)
```

```text
[Cell Execution Output]
Flattened matrix: [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

---

### 5.3 Dict & Set Comprehensions
When you need a lookup map or deduplicated set derived from an iterable, building a list first wastes an extra pass and extra memory. `{k: v for ...}` constructs a dictionary directly, while `{x for ...}` constructs a set that automatically drops duplicates. Watch for colliding keys in dict comprehensions—the last matching iteration silently overwrites earlier values.

```python
# Dict comprehension
id_map = {f"ID_{i}": i * 100 for i in range(1, 5)}
print("Dict comprehension:", id_map)

# Set comprehension
words = ["apple", "banana", "avocado", "cherry", "apricot"]
a_words = {w for w in words if w.startswith("a")}
print("Set comprehension (A-words):", a_words)
```

```text
[Cell Execution Output]
Dict comprehension: {'ID_1': 100, 'ID_2': 200, 'ID_3': 300, 'ID_4': 400}
Set comprehension (A-words): {'apricot', 'apple', 'avocado'}
```

---

### 5.4 Generator Expression
Eager list comprehensions allocate the entire result in RAM at once, which can trigger out-of-memory kills when scanning millions of records. Swapping square brackets for parentheses creates a lazy generator that computes one value at a time on `next()` and occupies only ~200 bytes regardless of input size. The trade-off is that generators are single-pass and do not support indexing or `len()`—once exhausted, iterating again yields nothing.

```python
import sys

# Generator (lazy) vs List (eager)
gen_exp = (x**2 for x in range(1_000_000))
list_exp = [x**2 for x in range(10_000)]

print(f"Memory: Generator (1M elements) = {sys.getsizeof(gen_exp)} bytes")
print(f"Memory: List (10K elements) = {sys.getsizeof(list_exp)} bytes")
print("First 3 elements from generator:", [next(gen_exp) for _ in range(3)])
```

```text
[Cell Execution Output]
Memory: Generator (1M elements) = 200 bytes
Memory: List (10K elements) = 85176 bytes
First 3 elements from generator: [0, 1, 4]
```

---
