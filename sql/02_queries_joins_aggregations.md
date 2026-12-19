# 🗄️ SQL Guide 2: DQL Queries, Aggregations & Joins
================================================================================

# 🗄️ SQL Guide 2: DQL Queries, Aggregations & Joins

A complete reference for data querying, filtering, math/date functions, multi-table joins, set operations, and
grouping semantics.

## 1. Database Setup & Query Engine
This sets up a standalone in-memory SQLite engine so every query in this guide runs independently in RAM. Enabling `PRAGMA foreign_keys = ON` enforces referential integrity, while `run_query` and `run_exec` print aligned tabular results or run multi-statement scripts.

```python
import sqlite3

conn = sqlite3.connect(":memory:")
conn.execute("PRAGMA foreign_keys = ON;")

def run_query(sql: str, title: str = None):
    if title:
        print(f"=== {title} ===")
    cur = conn.cursor()
    cur.execute(sql)
    rows = cur.fetchall()
    cols = [d[0] for d in cur.description] if cur.description else []
    if not cols:
        print("(Query executed successfully, no rows returned)\n")
        return
    col_w = [max(len(str(c)), max((len(str(r[i])) for r in rows), default=0)) for i, c in enumerate(cols)]
    print(" | ".join(str(c).ljust(col_w[i]) for i, c in enumerate(cols)))
    print("-+-".join("-" * col_w[i] for i in range(len(cols))))
    for r in rows:
        print(" | ".join(str(r[i]).ljust(col_w[i]) for i in range(len(cols))))
    print(f"({len(rows)} row{'s' if len(rows) != 1 else ''})\n")

def run_exec(sql: str):
    conn.executescript(sql)
    conn.commit()

print("Relational engine initialized and ready.")
```

---

```python
# Baseline Schema & Seed Dataset for Independent Execution
run_exec("""
CREATE TABLE departments (
    dept_id INTEGER PRIMARY KEY,
    dept_name TEXT NOT NULL UNIQUE,
    budget REAL CHECK (budget >= 0)
);

CREATE TABLE employees (
    emp_id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    dept_id INTEGER REFERENCES departments(dept_id),
    salary REAL CHECK (salary > 0),
    hire_date TEXT DEFAULT (CURRENT_DATE),
    email TEXT UNIQUE,
    salary_annual REAL GENERATED ALWAYS AS (salary * 12) STORED,
    status TEXT DEFAULT 'Active'
);

CREATE INDEX idx_emp_dept ON employees(dept_id);
CREATE UNIQUE INDEX idx_emp_email ON employees(email);
CREATE INDEX idx_emp_dept_salary ON employees(dept_id, salary DESC);
CREATE INDEX idx_emp_high_earners ON employees(salary) WHERE salary >= 10000;
CREATE INDEX idx_emp_lower_email ON employees(LOWER(email));
CREATE INDEX idx_emp_covering ON employees(dept_id, salary, name);

INSERT INTO departments (dept_id, dept_name, budget) VALUES
    (1, 'Engineering', 550000),
    (2, 'Data Platform', 400000),
    (3, 'Marketing', 200000),
    (4, 'Executive', 150000);

INSERT INTO employees (name, dept_id, salary, hire_date, email) VALUES
    ('Alice Smith', 1, 9500, '2021-03-15', 'alice@tech.com'),
    ('Bob Jones', 1, 8500, '2022-06-01', 'bob@tech.com'),
    ('Charlie Brown', 2, 11025, '2020-01-10', 'charlie@tech.com'),
    ('Diana Prince', 2, 11550, '2019-11-20', 'diana@tech.com'),
    ('Evan Wright', 3, 6000, '2023-02-01', 'evan@tech.com'),
    ('Fiona Gallagher', 3, 6500, '2022-09-15', 'fiona@tech.com');
""")
print("Baseline relational schema and seed records ready.")
```

---

## 4. Data Query Language (DQL) - Basic Select & Filtering
### 4.1 Basic `SELECT`, Aliases & `DISTINCT`
Use `SELECT` to project only the columns you need instead of `SELECT *`, and `AS` to give columns clearer names for downstream reports. Adding `DISTINCT` deduplicates the entire projected row combination, returning each unique `(department_code, status)` pair once. On large tables, `DISTINCT` triggers a sort or hash pass, so avoid it when rows are already unique.

```python
run_query("""
SELECT DISTINCT 
    dept_id AS department_code,
    status
FROM employees;
""", "Distinct Departments & Status")
```

```text
[Cell Execution Output]
=== Distinct Departments & Status ===
department_code | status
----------------+-------
1               | Active
2               | Active
3               | Active
(3 rows)
```

---

### 4.2 Filtering with `WHERE`, `BETWEEN` & `IN`
`WHERE` trims rows early before sorting or aggregation, keeping queries fast and results focused. `BETWEEN` checks an inclusive range (both endpoints count), and `IN` matches against a discrete list without stacking `OR` clauses. Always test boundary values carefully with `BETWEEN` on timestamps so you do not accidentally include midnight of the next day.

```python
run_query("""
SELECT emp_id, name, salary, hire_date
FROM employees
WHERE salary BETWEEN 7000 AND 12000
  AND dept_id IN (1, 2);
""", "High Earners in Dept 1 & 2")
```

```text
[Cell Execution Output]
=== High Earners in Dept 1 & 2 ===
emp_id | name          | salary  | hire_date 
-------+---------------+---------+-----------
2      | Bob Jones     | 8500.0  | 2022-06-01
1      | Alice Smith   | 9500.0  | 2021-03-15
3      | Charlie Brown | 11025.0 | 2020-01-10
4      | Diana Prince  | 11550.0 | 2019-11-20
(4 rows)
```

---

### 4.3 Pattern Matching (`LIKE` & `%`)
Use `LIKE` when you need substring or prefix matching rather than exact equality. The `%` wildcard matches zero or more characters and `_` matches exactly one character. Prefix patterns like `'A%'` can use a B-Tree index, whereas leading wildcards like `'%tech.com'` force a full table scan.

```python
run_query("""
SELECT name, email
FROM employees
WHERE name LIKE 'A%' OR email LIKE '%tech.com';
""", "Pattern Match (Starts with A or ends with tech.com)")
```

```text
[Cell Execution Output]
=== Pattern Match (Starts with A or ends with tech.com) ===
name            | email           
----------------+-----------------
Alice Smith     | alice@tech.com  
Bob Jones       | bob@tech.com    
Charlie Brown   | charlie@tech.com
Diana Prince    | diana@tech.com  
Evan Wright     | evan@tech.com   
Fiona Gallagher | fiona@tech.com  
(6 rows)
```

---

### 4.4 Handling Nulls (`IS NULL`, `COALESCE`)
Missing values in SQL are `NULL`, which represents "unknown" rather than an empty string, so `= NULL` never matches—you must use `IS NULL` or `IS NOT NULL`. `COALESCE` returns its first non-null argument, giving you a clean fallback value for reporting and string concatenation. Without `COALESCE`, a single `NULL` in an expression can turn the entire result into `NULL`.

```python
run_query("""
SELECT 
    name,
    COALESCE(email, 'no-email@company.com') AS clean_email
FROM employees
WHERE email IS NOT NULL;
""", "Safe Null Handling with COALESCE")
```

```text
[Cell Execution Output]
=== Safe Null Handling with COALESCE ===
name            | clean_email     
----------------+-----------------
Alice Smith     | alice@tech.com  
Bob Jones       | bob@tech.com    
Charlie Brown   | charlie@tech.com
Diana Prince    | diana@tech.com  
Evan Wright     | evan@tech.com   
Fiona Gallagher | fiona@tech.com  
(6 rows)
```

---

### 4.5 Sorting & Pagination (`ORDER BY`, `LIMIT`, `OFFSET`)
`ORDER BY` sorts rows deterministically—adding a secondary key like `hire_date ASC` breaks ties cleanly when salaries match. `LIMIT` caps the returned rows while `OFFSET` skips earlier rows for page-by-page results. Large `OFFSET` values get slow because the engine still scans and discards skipped rows, so prefer keyset pagination in production APIs.

```python
run_query("""
SELECT name, salary, hire_date
FROM employees
ORDER BY salary DESC, hire_date ASC
LIMIT 3 OFFSET 0;
""", "Top 3 Highest Paid Employees")
```

```text
[Cell Execution Output]
=== Top 3 Highest Paid Employees ===
name          | salary  | hire_date 
--------------+---------+-----------
Diana Prince  | 11550.0 | 2019-11-20
Charlie Brown | 11025.0 | 2020-01-10
Alice Smith   | 9500.0  | 2021-03-15
(3 rows)
```

---

## 5. Operators, String, Math & Date Functions
### 5.1 String Functions & Concatenation (`||`)
String helpers clean and format text directly inside SQL so apps and BI tools do not have to post-process every row. `UPPER` normalizes casing, `LENGTH` counts characters, and `||` concatenates fields (in SQLite/Postgres; SQL Server uses `+` or `CONCAT`). If any operand in `||` is `NULL`, the whole concatenated string becomes `NULL` unless wrapped with `COALESCE`.

```python
run_query("""
SELECT 
    name,
    UPPER(name) AS name_upper,
    LENGTH(name) AS char_count,
    name || ' <' || email || '>' AS formatted_contact
FROM employees
LIMIT 3;
""", "String Transformations")
```

```text
[Cell Execution Output]
=== String Transformations ===
name          | name_upper    | char_count | formatted_contact               
--------------+---------------+------------+---------------------------------
Alice Smith   | ALICE SMITH   | 11         | Alice Smith <alice@tech.com>    
Bob Jones     | BOB JONES     | 9          | Bob Jones <bob@tech.com>        
Charlie Brown | CHARLIE BROWN | 13         | Charlie Brown <charlie@tech.com>
(3 rows)
```

---

### 5.2 Math Functions & Expressions
Use inline arithmetic and `ROUND` to compute derived metrics like thousands or bonus-adjusted pay in a single query pass. Dividing by `1000.0` (a float literal) rather than `1000` avoids silent integer truncation in SQLite and several other engines. Keeping rounding at the final display step prevents cumulative rounding drift.

```python
run_query("""
SELECT 
    name,
    salary,
    ROUND(salary / 1000.0, 1) AS salary_k,
    ROUND(salary * 1.10, 2) AS with_10pct_bonus
FROM employees
LIMIT 3;
""", "Math & Rounding Functions")
```

```text
[Cell Execution Output]
=== Math & Rounding Functions ===
name          | salary  | salary_k | with_10pct_bonus
--------------+---------+----------+-----------------
Bob Jones     | 8500.0  | 8.5      | 9350.0          
Alice Smith   | 9500.0  | 9.5      | 10450.0         
Charlie Brown | 11025.0 | 11.0     | 12127.5         
(3 rows)
```

---

### 5.3 Date & Time Functions
Date expressions let you extract parts like hire year and calculate tenure directly from stored ISO date strings. SQLite lacks a native `DATE` type and uses `strftime('%Y', ...)` to extract formatted pieces as text, so you must `CAST` them to `INT` before subtracting. Subtracting years alone ignores month and day, so use full date deltas when exact anniversary tenure matters.

```python
run_query("""
SELECT 
    name,
    hire_date,
    strftime('%Y', hire_date) AS hire_year,
    CAST(strftime('%Y', 'now') AS INT) - CAST(strftime('%Y', hire_date) AS INT) AS tenure_years
FROM employees
LIMIT 3;
""", "Date Calculations")
```

```text
[Cell Execution Output]
=== Date Calculations ===
name          | hire_date  | hire_year | tenure_years
--------------+------------+-----------+-------------
Alice Smith   | 2021-03-15 | 2021      | 5           
Bob Jones     | 2022-06-01 | 2022      | 4           
Charlie Brown | 2020-01-10 | 2020      | 6           
(3 rows)
```

---

### 5.4 Conditional Expressions (`CASE WHEN`)
`CASE WHEN` lets you bucket numeric values into labels or apply row-level if/else rules inside SQL. The engine evaluates `WHEN` branches strictly from top to bottom and stops at the first match, so order thresholds from highest to lowest. Always include an `ELSE` branch unless you intentionally want unmatched rows to return `NULL`.

```python
run_query("""
SELECT 
    name,
    salary,
    CASE 
        WHEN salary >= 11000 THEN 'Tier 1 (Senior/Staff)'
        WHEN salary >= 8500  THEN 'Tier 2 (Mid-Level)'
        ELSE 'Tier 3 (Associate)'
    END AS compensation_tier
FROM employees;
""", "CASE Expression Tiering")
```

```text
[Cell Execution Output]
=== CASE Expression Tiering ===
name            | salary  | compensation_tier    
----------------+---------+----------------------
Bob Jones       | 8500.0  | Tier 2 (Mid-Level)   
Alice Smith     | 9500.0  | Tier 2 (Mid-Level)   
Charlie Brown   | 11025.0 | Tier 1 (Senior/Staff)
Diana Prince    | 11550.0 | Tier 1 (Senior/Staff)
Evan Wright     | 6000.0  | Tier 3 (Associate)   
Fiona Gallagher | 6500.0  | Tier 3 (Associate)   
(6 rows)
```

---

## 6. Aggregate Functions & Grouping
### 6.1 Basic Aggregates
Aggregate functions collapse many rows into single summary metrics like headcount, payroll, and salary spread. `COUNT(*)` counts every row including those with nulls, whereas `COUNT(col)` and `AVG(col)` skip `NULL` values. When no `GROUP BY` is present, the entire table acts as one group and returns a single summary row.

```python
run_query("""
SELECT 
    COUNT(*) AS total_employees,
    MIN(salary) AS min_salary,
    MAX(salary) AS max_salary,
    ROUND(AVG(salary), 2) AS avg_salary,
    ROUND(SUM(salary), 2) AS total_payroll
FROM employees;
""", "Company-wide Salary Aggregations")
```

```text
[Cell Execution Output]
=== Company-wide Salary Aggregations ===
total_employees | min_salary | max_salary | avg_salary | total_payroll
----------------+------------+------------+------------+--------------
6               | 6000.0     | 11550.0    | 8845.83    | 53075.0      
(1 row)
```

---

### 6.2 `GROUP BY` Clause
`GROUP BY` splits rows into buckets sharing the same key so aggregates calculate per department instead of company-wide. Every non-aggregated column in `SELECT` should appear in `GROUP BY` to avoid ambiguous row picks (strictly enforced in Postgres/SQL Server, relaxed in SQLite). Empty departments with no matching rows in `employees` will not appear unless you start from `departments` with a `LEFT JOIN`.

```python
run_query("""
SELECT 
    dept_id,
    COUNT(*) AS employee_count,
    ROUND(AVG(salary), 2) AS avg_dept_salary,
    ROUND(SUM(salary), 2) AS dept_payroll
FROM employees
GROUP BY dept_id;
""", "Metrics Grouped by Department")
```

```text
[Cell Execution Output]
=== Metrics Grouped by Department ===
dept_id | employee_count | avg_dept_salary | dept_payroll
--------+----------------+-----------------+-------------
1       | 2              | 9000.0          | 18000.0     
2       | 2              | 11287.5         | 22575.0     
3       | 2              | 6250.0          | 12500.0     
(3 rows)
```

---

### 6.3 `HAVING` vs `WHERE` Clause
`WHERE` filters raw rows *before* grouping, while `HAVING` filters the finished groups *after* aggregation. Use `WHERE` for row-level predicates like `status = 'Active'` so the engine processes fewer rows up front, and save `HAVING` for aggregate checks like `COUNT(*) >= 2`. Putting an aggregate function inside `WHERE` raises a syntax error because groups do not exist yet.

```python
run_query("""
SELECT 
    dept_id,
    COUNT(*) AS employee_count,
    ROUND(AVG(salary), 2) AS avg_salary
FROM employees
WHERE status = 'Active'                  -- Filter rows before grouping
GROUP BY dept_id
HAVING COUNT(*) >= 2 AND AVG(salary) > 7000;  -- Filter groups after aggregation
""", "HAVING Filter on Grouped Results")
```

```text
[Cell Execution Output]
=== HAVING Filter on Grouped Results ===
dept_id | employee_count | avg_salary
--------+----------------+-----------
1       | 2              | 9000.0    
2       | 2              | 11287.5   
(2 rows)
```

---

## 7. Joins & Set Operations
### 7.1 `INNER JOIN`
`INNER JOIN` pairs rows across normalized tables when their join keys match, letting you attach readable names like `dept_name` to employee records. Any employee without a valid `dept_id` or department without employees is dropped from the result. If the join key is not unique on the right side, rows multiply unexpectedly (fan-out), so always verify key cardinality.

```python
run_query("""
SELECT 
    e.name AS employee_name,
    d.dept_name,
    e.salary
FROM employees e
INNER JOIN departments d ON e.dept_id = d.dept_id;
""", "INNER JOIN: Employees with Department Names")
```

```text
[Cell Execution Output]
=== INNER JOIN: Employees with Department Names ===
employee_name   | dept_name     | salary 
----------------+---------------+--------
Bob Jones       | Engineering   | 8500.0 
Alice Smith     | Engineering   | 9500.0 
Charlie Brown   | Data Platform | 11025.0
Diana Prince    | Data Platform | 11550.0
Evan Wright     | Marketing     | 6000.0 
Fiona Gallagher | Marketing     | 6500.0 
(6 rows)
```

---

### 7.2 `LEFT OUTER JOIN`
Use `LEFT JOIN` when you must keep every row from the left table—like listing all departments including `Executive`, which has zero staff. Unmatched rows from the left return `NULL` for all right-table columns. Watch out for filtering right-table columns in `WHERE`: checking `WHERE e.status = 'Active'` silently turns your `LEFT JOIN` back into an `INNER JOIN`.

```python
run_query("""
SELECT 
    d.dept_name,
    d.budget,
    e.name AS employee_name
FROM departments d
LEFT JOIN employees e ON d.dept_id = e.dept_id
ORDER BY d.dept_name;
""", "LEFT JOIN: Showing Departments With & Without Staff")
```

```text
[Cell Execution Output]
=== LEFT JOIN: Showing Departments With & Without Staff ===
dept_name     | budget   | employee_name  
--------------+----------+----------------
Data Platform | 400000.0 | Charlie Brown  
Data Platform | 400000.0 | Diana Prince   
Engineering   | 550000.0 | Bob Jones      
Engineering   | 550000.0 | Alice Smith    
Executive     | 150000.0 | None           
Marketing     | 200000.0 | Evan Wright    
Marketing     | 200000.0 | Fiona Gallagher
(7 rows)
```

---

### 7.3 `CROSS JOIN`
`CROSS JOIN` builds a Cartesian product by pairing every row in the first table with every row in the second—handy for scaffolding calendars, planning matrices, or combination grids. It takes no `ON` condition, so output size grows as `rows_A * rows_B`. On large tables, an accidental `CROSS JOIN` can blow up memory and query runtime quickly.

```python
run_query("""
SELECT d.dept_name, q.quarter
FROM departments d
CROSS JOIN (SELECT 'Q1' AS quarter UNION SELECT 'Q2') q
LIMIT 6;
""", "CROSS JOIN: Department Planning Matrix")
```

```text
[Cell Execution Output]
=== CROSS JOIN: Department Planning Matrix ===
dept_name     | quarter
--------------+--------
Data Platform | Q1     
Data Platform | Q2     
Engineering   | Q1     
Engineering   | Q2     
Executive     | Q1     
Executive     | Q2     
(6 rows)
```

---

### 7.4 Set Operations (`UNION`, `INTERSECT`, `EXCEPT`)
Set operators combine or compare two `SELECT` outputs vertically—here `EXCEPT` finds departments that have zero employees without needing a `LEFT JOIN ... IS NULL`. Both queries must return the same number of columns with compatible types, and column names come from the first `SELECT`. `UNION`, `INTERSECT`, and `EXCEPT` deduplicate results automatically; use `UNION ALL` when you want duplicates kept and faster execution.

```python
run_query("""
-- Dept IDs that exist in departments EXCEPT those present in employees
SELECT dept_id FROM departments
EXCEPT
SELECT DISTINCT dept_id FROM employees;
""", "EXCEPT: Departments with 0 employees")
```

```text
[Cell Execution Output]
=== EXCEPT: Departments with 0 employees ===
dept_id
-------
4      
(1 row)
```

---
