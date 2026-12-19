# 🐍 Python Guide 2: Control Flow, Functions & Exception Handling
================================================================================

# 🐍 Python Guide 2: Control Flow, Functions & Exception Handling

Control flow patterns (`enumerate`, `zip`, `match/case`), functional arguments (`*args`, `**kwargs`), scoping,
type hints, and robust domain exception handling.

## 6. Control Flow
### 6.1 `if / elif / else` Conditional
HTTP handlers and pipeline routers need to map numeric codes or state values into mutually exclusive action paths. Python evaluates `if` and `elif` branches top-to-bottom and runs only the first branch that matches, falling through to `else` when nothing matches. Chained comparisons like `400 <= status_code < 500` avoid repeating the variable name and read cleanly.

```python
# basic
# status_code = 404

# if status_code == 200:
#     msg = "Success"
# elif 400 <= status_code < 500:
#     msg = f"Client Error: {status_code}"
# else:
#     msg = f"Other Status: {status_code}"

# print("Status evaluated:", msg)
```

```text
[Cell Execution Output]
Status evaluated: Client Error: 404
```

---

### 6.2 `for` Loop with `enumerate` & `zip`
Tracking manual index counters (`i += 1`) or indexing multiple parallel lists by `i` is verbose and error-prone. `zip()` pairs corresponding elements across iterables into tuples, and `enumerate(..., start=1)` attaches a running index cleanly in one header. Gotcha: `zip()` silently stops at the shortest iterable—use `strict=True` (Python 3.10+) if mismatched lengths should raise an error.

```python
companies = ["Databricks", "Snowflake", "Stripe"]
tiers = ["Tier 1", "Tier 1", "Tier 2"]

for idx, (company, tier) in enumerate(zip(companies, tiers), start=1):
    print(f"#{idx}: {company} -> {tier}")
```

```text
[Cell Execution Output]
#1: Databricks -> Tier 1
#2: Snowflake -> Tier 1
#3: Stripe -> Tier 2
```

---

### 6.3 Loop `break`, `continue`, and `else`
Search loops normally force you to maintain a separate `found = False` flag just to detect when no item matched. Python's loop `else` clause solves this cleanly: it executes only if the loop finishes normally without hitting `break`. Developers often misread `else` as "if the loop never ran," so add a short comment when using it in team codebases.

```python
target = 7
numbers = [2, 4, 6, 8, 10]

for n in numbers:
    if n == target:
        print(f"Found {target}!")
        break
else:
    print(f"Target {target} not found in list (loop else executed).")
```

```text
[Cell Execution Output]
Target 7 not found in list (loop else executed).
```

---

### 6.4 `while` Loop
Use a `while` loop when the iteration count is unknown upfront—such as polling a job status, retrying a flaky API, or draining a queue. Each cycle re-evaluates the condition before entering the body, so you must update the loop state inside the block (here `counter -= 1`). Forgetting the state update or a safety exit condition creates an infinite loop that hangs the pipeline.

```python
counter = 3
while counter > 0:
    print(f"Countdown: {counter}")
    counter -= 1
print("Launch!")
```

```text
[Cell Execution Output]
Countdown: 3
Countdown: 2
Countdown: 1
Launch!
```

---

### 6.5 Structural Pattern Matching (`match / case`)
Deeply nested `if/elif` chains checking dict keys and value types get messy fast when routing JSON or webhook events. `match/case` (Python 3.10+) destructures dict shapes, validates field types like `str(t)` and `int(n)`, and supports inline guard clauses (`if n > 0`). The trailing `case _:` acts as a catch-all wildcard so unexpected payloads never fall through silently.

```python
def handle_event(event: dict) -> str:
    match event:
        case {"type": "read", "table": str(t)}:
            return f"Reading from table {t}"
        case {"type": "write", "table": str(t), "rows": int(n)} if n > 0:
            return f"Writing {n} rows to {t}"
        case _:
            return "Unhandled event format"

print(handle_event({"type": "read", "table": "fct_article"}))
print(handle_event({"type": "write", "table": "dim_company", "rows": 26}))
```

```text
[Cell Execution Output]
Reading from table fct_article
Writing 26 rows to dim_company
```

---

## 7. Functions, Scope & Type Hints
### 7.1 Arguments & Default Parameters
Default parameters keep helper functions ergonomic for common cases while still allowing callers to override specific settings by name. Callers can pass arguments positionally, by keyword in any order, or omit arguments that have defaults. Never use mutable objects like `[]` or `{}` as defaults—Python creates the default once at function definition time, so calls would share and mutate the same object.

```python
def create_connection(host: str = "localhost", port: int = 5432, timeout: int = 30) -> str:
    return f"Connecting to {host}:{port} with timeout={timeout}s"

print(create_connection())
print(create_connection(port=5433, host="db.internal"))
```

```text
[Cell Execution Output]
Connecting to localhost:5432 with timeout=30s
Connecting to db.internal:5433 with timeout=30s
```

---

### 7.2 Positional-Only (`/`) & Keyword-Only (`*`) Parameters
Public pipeline APIs break when callers pass internal options positionally and parameter order later changes, or pass IDs by keyword when renaming matters. Parameters before `/` must be passed by position only, and parameters after `*` must be passed by keyword only. This forces self-documenting calls like `retries=5` without adding runtime validation code.

```python
# # Arguments before '/' are positional-only; arguments after '*' are keyword-only #idkin
# def configure_job(job_id: str, /, priority: int, *, retries: int = 3) -> str:
#     return f"Job={job_id}, Priority={priority}, Retries={retries}"

# print(configure_job("JOB_001", 1, retries=5))
```

---

### 7.3 Arbitrary Arguments (`*args` and `**kwargs`)
Wrapper utilities, loggers, and metric collectors often need to accept an unknown number of values or metadata tags. `*values` packs extra positional arguments into a tuple, while `**tags` packs extra keyword arguments into a dictionary. They must appear after regular positional parameters (with `**kwargs` last), and any unexpected keyword typos will land silently inside `**tags`.

```python
def aggregate_stats(name: str, *values: float, **tags) -> dict:
    return {
        "metric": name,
        "count": len(values),
        "total": sum(values),
        "tags": tags
    }

print(aggregate_stats("api_latency", 12.5, 14.2, 11.0, env="prod", region="us-west"))
```

```text
[Cell Execution Output]
{'metric': 'api_latency', 'count': 3, 'total': 37.7, 'tags': {'env': 'prod', 'region': 'us-west'}}
```

---

### 7.4 Anonymous Functions (`lambda`)
When passing a tiny transformation into `sorted(..., key=...)`, `map()`, or `df.apply()`, defining a full `def` function adds unnecessary noise. A `lambda` creates a single-expression inline function that automatically returns the expression result without a `return` keyword. If the logic requires multiple statements or gets assigned to a variable permanently, PEP 8 recommends using a named `def` instead for clearer tracebacks.

```python
multiplier = lambda x, factor=2: x * factor
print("Lambda multiplier(7, 3):", multiplier(7, 3))
print("Lambda default multiplier(7):", multiplier(7))
```

```text
[Cell Execution Output]
Lambda multiplier(7, 3): 21
Lambda default multiplier(7): 14
```

---

### 7.5 Variable Scope (`global` & `nonlocal`)
Inner closure functions can read variables from an enclosing function, but assigning to them creates a brand-new local variable unless you declare the scope explicitly. `nonlocal` rebinds a variable in the nearest enclosing function scope (useful for stateful counters or rate-limiters without a class), while `global` targets module-level state. Use `nonlocal` sparingly and avoid `global` mutation in concurrent pipelines where shared state causes race conditions.

```python
def make_counter(start: int = 0):
    count = start
    def step():
        nonlocal count
        count += 1
        return count
    return step

counter = make_counter(10)
print(f"Step 1: {counter()}, Step 2: {counter()}, Step 3: {counter()}")
```

```text
[Cell Execution Output]
Step 1: 11, Step 2: 12, Step 3: 13
```

---

### 7.6 Type Annotations & Type Hints
Large data engineering codebases become fragile when callers have to guess whether a function accepts `None`, returns a list, or expects a float. Type hints (`Optional`, `List`, `Dict`, or modern `str | None` syntax in Python 3.10+) document contracts for IDEs and static checkers like `mypy` or `pyright`. Gotcha: Python does not enforce type hints at runtime—they are metadata only unless you pair them with a validator like Pydantic.

```python
# from typing import Optional, Union, List, Dict #idkin

# def parse_record(record_id: int, tags: List[str], score: Optional[float] = None) -> Dict[str, Union[int, List[str], float, None]]:
#     return {"id": record_id, "tags": tags, "score": score}

# print("Typed record:", parse_record(101, ["data", "etl"], 98.5))
```

```text
[Cell Execution Output]
Typed record: {'id': 101, 'tags': ['data', 'etl'], 'score': 98.5}
```

---

## 8. Error & Exception Handling
### 8.1 `try / except / else / finally`
Putting too much code inside a `try` block risks catching unrelated bugs and hiding real root causes. Python splits exception flow cleanly: `except` handles only the expected failure, `else` runs strictly when `try` succeeded with no error, and `finally` always runs for cleanup (even after a `return` statement). Always catch specific exceptions like `ZeroDivisionError` rather than a bare `except:` so you never swallow keyboard interrupts or syntax errors.

```python
def safe_divide(a: float, b: float) -> float:
    try:
        result = a / b
    except ZeroDivisionError as err:
        print(f"Error caught: {err}")
        return 0.0
    else:
        print("Division succeeded without error.")
        return result
    finally:
        print("Cleanup block (always executed).")

print("Result 10 / 2:", safe_divide(10, 2))
print("Result 10 / 0:", safe_divide(10, 0))
```

```text
[Cell Execution Output]
Division succeeded without error.
Cleanup block (always executed).
Result 10 / 2: 5.0
Error caught: division by zero
Cleanup block (always executed).
Result 10 / 0: 0.0
```

---

### 8.2 Custom Exceptions & `raise ... from`
Generic `ValueError` messages make it hard for orchestrators to distinguish data-quality failures from network errors or retryable faults. Subclassing `Exception` creates a semantic domain error, and `raise DataQualityError(...) from e` chains the original exception onto `err.__cause__`. This preserves the full root-cause traceback while letting callers catch your high-level error cleanly.

```python
# class DataQualityError(Exception): #No classes    
#     """Raised when data validation fails."""
#     pass

# def validate_positive(num: float):
#     try:
#         if num < 0:
#             raise ValueError(f"Value {num} is negative")
#     except ValueError as e:
#         raise DataQualityError("Validation failed during ingestion") from e

# try:
#     validate_positive(-45)
# except DataQualityError as err:
#     print(f"Caught Custom Exception: {err}")
#     print(f"Root cause: {err.__cause__}")
```

```text
[Cell Execution Output]
Caught Custom Exception: Validation failed during ingestion
Root cause: Value -45 is negative
```

---
