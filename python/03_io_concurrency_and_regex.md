# 🐍 Python Guide 3: I/O, Concurrency & Advanced Regex
================================================================================

# 🐍 Python Guide 3: I/O, Concurrency & Advanced Regex

Context managers (`with open`, `@contextmanager`), ThreadPoolExecutor, asyncio, modern Pathlib/JSON
serialization, bitwise masks, and regex sanitization.

## 9. File I/O & Context Managers
### 9.1 Safe File Handling with `with`
Forgetting to close a file descriptor, socket, or stream leaks OS handles and can leave buffered writes truncated when an exception occurs. The `with` statement calls the object's `__exit__` hook automatically as soon as execution leaves the block—whether normally or on error. Note that `io.StringIO` behaves like an in-memory file, and calling `.getvalue()` *inside* the `with` block matters because closing a `StringIO` releases its buffer.

```python
# idontunderstand = "This is a placeholder for future code."
import io

# Using in-memory text stream
stream = io.StringIO()
with stream as f:
    f.write("company_id,arr_usd_M\n")
    f.write("COMP01,2500.0\n")
    content = stream.getvalue()

print("File Stream Content:\n" + content.strip())
```

```text
[Cell Execution Output]
File Stream Content:
company_id,arr_usd_M
COMP01,2500.0
```

---

### 9.2 Custom Context Manager Class (`__enter__` & `__exit__`)
When you need reusable setup and teardown behavior—like timing code blocks, opening DB transactions, or acquiring locks—duplicating `try/finally` everywhere is error-prone. Implementing `__enter__` (returns the resource bound by `as`) and `__exit__` (receives any exception tuple) plugs any class into Python's `with` protocol. Returning `False` from `__exit__` lets exceptions propagate normally; returning `True` silently swallows them.

```python
#no classes
# import time

# class Timer:
#     def __enter__(self):
#         self.start = time.perf_counter()
#         return self

#     def __exit__(self, exc_type, exc_val, exc_tb):
#         elapsed = (time.perf_counter() - self.start) * 1000
#         print(f"Elapsed time: {elapsed:.2f} ms")
#         return False

# with Timer():
#     total = sum(x**2 for x in range(10000))
```

```text
[Cell Execution Output]
Elapsed time: 2.31 ms
```

---

### 9.3 Context Manager via `@contextlib.contextmanager`
Writing a full class just to temporarily swap a config flag or environment variable adds boilerplate. Decorating a generator function with `@contextmanager` puts setup before `yield` and teardown inside a `finally:` block after `yield`. Wrapping `yield` in `try/finally` is mandatory—without it, an exception raised inside the `with` block skips the rollback and leaves global or shared state corrupted.

```python
#idkin
# from contextlib import contextmanager

# @contextmanager
# def temporary_override(store: dict, key: str, value: any):
#     old_value = store.get(key)
#     store[key] = value
#     try:
#         yield store
#     finally:
#         store[key] = old_value

# config = {"env": "production"}
# with temporary_override(config, "env", "test") as c:
#     print("Inside context:", c["env"])
# print("Outside context:", config["env"])
```

```text
[Cell Execution Output]
Inside context: test
Outside context: production
```

---

## 10. Concurrency Basics
### 10.1 ThreadPoolExecutor
Sequential API calls, S3 downloads, or health checks spend most of their wall-clock time waiting on network I/O rather than CPU. `ThreadPoolExecutor` dispatches tasks across a bounded pool of OS threads and `executor.map()` collects results in the exact order of the input iterable. Because of Python's GIL, threads accelerate I/O-bound work only—use `ProcessPoolExecutor` for CPU-heavy crunching.

```python
#idkin
# from concurrent.futures import ThreadPoolExecutor

# def ping_worker(worker_id: int) -> str:
#     return f"Worker #{worker_id}: OK"

# with ThreadPoolExecutor(max_workers=3) as executor:
#     results = list(executor.map(ping_worker, [1, 2, 3, 4]))

# print("ThreadPoolExecutor results:", results)
```

```text
[Cell Execution Output]
ThreadPoolExecutor results: ['Worker #1: OK', 'Worker #2: OK', 'Worker #3: OK', 'Worker #4: OK']
```

---

### 10.2 Asynchronous Execution (`asyncio`)
When coordinating hundreds or thousands of concurrent HTTP requests or pipeline polls, spawning one OS thread per task wastes memory and context-switch overhead. `asyncio` runs coroutines (`async def`) cooperatively on a single event loop, pausing at each `await` so other tasks run concurrently via `asyncio.gather()`. Never call blocking sync functions like `time.sleep()` or `requests.get()` inside an `async def`—they freeze the entire event loop.

```python
import asyncio

async def fetch_stage(stage_name: str, delay: float) -> str:
    await asyncio.sleep(delay)
    return f"Stage {stage_name} completed"

async def main():
    return await asyncio.gather(
        fetch_stage("Bronze", 0.01),
        fetch_stage("Silver", 0.02)
    )

print("Asyncio results:", asyncio.run(main()))
```

---

## 11. File & Path Handling (`pathlib` & `json`)
### 11.1 Object-Oriented Filesystem Paths (`pathlib.Path`)
String concatenation with `"/"` or `"\\"` breaks across Windows and Linux containers and litters code with nested `os.path.join()` calls. `pathlib.Path` wraps paths as immutable objects where `/` joins segments cross-platform, `.parent` navigates upward, `.suffix` returns the extension (including the dot), and `.is_dir()` checks filesystem state. Call `str(path)` only if a legacy third-party library rejects `PathLike` objects.

```python
from pathlib import Path

# Current working directory & building child paths using the / operator
root = Path.cwd()
data_dir = root / "data" / "processed"

print("Path object:", root)
print("Parent directory name:", root.parent.name)
print("Is directory:", root.is_dir())
print("Filename extension:", Path("tech_news_clean.csv").suffix)
print("Last 3 path parts:", list(data_dir.parts[-3:]))
```

```text
[Cell Execution Output]
Path object: c:\Users\sivak\OneDrive\Pictures\blank_backup\Fabric\yippi\notebooks
Parent directory name: yippi
Is directory: True
Filename extension: .csv
Last 3 path parts: ['notebooks', 'data', 'processed']
```

---

### 11.2 Serialization & Deserialization (`json`)
REST APIs, webhook payloads, and config files exchange structured state as JSON text rather than Python objects. `json.loads()` parses a JSON string into native Python dicts/lists (`json.load()` reads from a file handle), and `json.dumps()` serializes dicts back to formatted text with `indent=2`. Gotcha: `json.dumps()` fails with `TypeError` on `datetime`, `Decimal`, or `set` objects unless you supply a custom `default=` serializer.

```python
import json

# 1. Parsing JSON string to Python dictionary (json.loads)
raw_json = '{"OpenAI": {"founded": 2015, "industry": "AI/ML"}, "Databricks": {"founded": 2013, "industry": "Data"}}'
parsed_meta = json.loads(raw_json)
print("Parsed Keys:", list(parsed_meta.keys()))
print("Databricks Industry:", parsed_meta["Databricks"]["industry"])

# 2. Serializing dictionary to formatted JSON string (json.dumps)
json_str = json.dumps(parsed_meta["OpenAI"], indent=2)
print("Formatted JSON:\n" + json_str)
```

```text
[Cell Execution Output]
Parsed Keys: ['OpenAI', 'Databricks']
Databricks Industry: Data
Formatted JSON:
{
  "founded": 2015,
  "industry": "AI/ML"
}
```

---

## 12. Bitwise Operators vs Logical Operators
### 12.1 Bitwise (`&`, `|`, `~`) vs Boolean (`and`, `or`, `not`)
Filtering Pandas Series or NumPy arrays with Python's `and`/`or` crashes with `ValueError: The truth value of a Series is ambiguous` because boolean keywords expect a single truth value. Bitwise operators `&`, `|`, and `~` evaluate element-by-element across entire arrays (and bit-by-bit on integers) without short-circuiting. Because `&` and `|` have higher operator precedence than `<`, `>`, and `==`, forgetting parentheses like `val > 10 & val < 50` silently evaluates the wrong expression.

```python
#idkin
# # # Logical operators (and, or) evaluate overall truthiness and short-circuit.
# # Bitwise operators (&, |) compare bit-by-bit or element-by-element across arrays/Series.
# a, b = 5, 3  # 0b101 & 0b011 -> 0b001 (1)
# print(f"Bitwise AND (5 & 3): {a & b}")
# print(f"Bitwise OR  (5 | 3): {a | b}")

# # Critical in Data Engineering: & and | have HIGHER operator precedence than ==, <, >
# # Therefore, (val > 10) & (val < 50) MUST be wrapped in parentheses!
# val = 25
# is_valid = (val > 10) & (val < 50)
# print("Vectorized boolean condition with parentheses:", is_valid)
```

---

## 13. Advanced Regular Expressions (`re`)
### 13.1 Complex Delimiter Splitting & Text Substitution (`re.split`, `re.sub`)
Real-world financial feeds mix formatting conventions like `"$10M - $20M"` and `"$50M to $100M"`, or wrap numbers in currency symbols and commas that `float()` rejects. `re.split()` accepts an alternation pattern (`|`) with `re.IGNORECASE` to normalize delimiters into clean pairs, while `re.sub(r"[^\d.]", "", raw_str)` strips every character except digits and decimals. Watch out for strings with multiple dots (like `"1.2.3"`) or negative signs—`[^\d.]` removes `-`, flipping negative amounts positive unless you allow it explicitly.

```python
import re

# 1. Splitting ranges on multiple delimiter patterns (e.g., "$10M - $20M" or "$10M to $20M")
pattern = r"\s+-\s+|\s+to\s+"
text1 = "$10M - $20M"
text2 = "$50M to $100M"

print("Split range 1:", re.split(pattern, text1, flags=re.IGNORECASE))
print("Split range 2:", re.split(pattern, text2, flags=re.IGNORECASE))

# 2. Pattern substitution (re.sub) to sanitize currency string
raw_str = "  £ 244,094,488.50 USD  "
clean_digits = re.sub(r"[^\d.]", "", raw_str)
print(f"Sanitized '{raw_str.strip()}' -> Float: {float(clean_digits):,.2f}")
```

```text
[Cell Execution Output]
Split range 1: ['$10M', '$20M']
Split range 2: ['$50M', '$100M']
Sanitized '£ 244,094,488.50 USD' -> Float: 244,094,488.50
```

---
