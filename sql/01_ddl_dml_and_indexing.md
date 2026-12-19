# 🗄️ SQL Guide 1: DDL, DML & Indexing Architecture
================================================================================

# 🗄️ SQL Guide 1: DDL, DML & Indexing Architecture

A complete reference for table design, constraints, generated columns, index mechanics, and DML upsert
patterns.

## 1. Database Setup & Query Runner
### 1.1 In-Memory SQLite Connection & Runner
You need a lightweight, zero-setup SQL sandbox to test schemas and queries without spinning up a server. `sqlite3.connect(":memory:")` runs everything in RAM and enables foreign-key checks explicitly because SQLite leaves them off by default. The `run_query` and `run_exec` helpers wrap cursor execution to print aligned ASCII tables or apply multi-statement DDL scripts cleanly.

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

```text
[Cell Execution Output]
Relational engine initialized and ready.
```

---

## 2. Data Definition Language (DDL)
### 2.1 `CREATE TABLE` with Constraints
Constraints block bad data at the database layer before it pollutes downstream pipelines. `PRIMARY KEY` enforces unique, non-null row identity, `UNIQUE` prevents duplicate department names, and `CHECK (budget >= 0)` rejects negative numbers on every insert or update. Any write that violates a constraint fails immediately instead of silently storing corrupted rows.

```python
run_exec("""
CREATE TABLE departments (
    dept_id INTEGER PRIMARY KEY,
    dept_name TEXT NOT NULL UNIQUE,
    budget REAL CHECK (budget >= 0)
);
""")
print("Table 'departments' created successfully.")
```

```text
[Cell Execution Output]
Table 'departments' created successfully.
```

---

### 2.2 `CREATE TABLE` with Foreign Keys & Generated Columns
Foreign keys prevent orphan rows by requiring every employee's `dept_id` to exist in `departments`, while `DEFAULT` fills missing values automatically. The `GENERATED ALWAYS AS (salary * 12) STORED` column computes annual salary once at write time and persists it on disk so reads avoid repeating the math. Because SQLite only enforces foreign keys when `PRAGMA foreign_keys = ON` is active, skipping that pragma silently disables the check.

```python
run_exec("""
CREATE TABLE employees (
    emp_id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    dept_id INTEGER REFERENCES departments(dept_id),
    salary REAL CHECK (salary > 0),
    hire_date TEXT DEFAULT (CURRENT_DATE),
    email TEXT UNIQUE,
    salary_annual REAL GENERATED ALWAYS AS (salary * 12) STORED
);
""")
print("Table 'employees' with generated column created.")
```

```text
[Cell Execution Output]
Table 'employees' with generated column created.
```

---

### 2.3 `ALTER TABLE`
Use `ALTER TABLE` to evolve a live table's schema without dropping data or recreating dependent objects. Adding a column with a `DEFAULT` backfills that value for existing rows when queried and applies it automatically to future inserts. SQLite's `ALTER TABLE` is intentionally minimal, so major changes like modifying constraints still require a table rebuild.

```python
run_exec("""
ALTER TABLE employees ADD COLUMN status TEXT DEFAULT 'Active';
""")
print("Column 'status' added via ALTER TABLE.")
```

```text
[Cell Execution Output]
Column 'status' added via ALTER TABLE.
```

---

### 2.4 `CREATE INDEX` (All Major Types)
**Core Concept & Why We Use Them:**
An index is an auxiliary B-Tree lookup structure that transforms slow $O(N)$ **Full Table Scans** into
lightning-fast $O(\log N)$ lookups.

| Index Type | SQL Pattern | Why & When to Use (Short Summary) |
| :--- | :--- | :--- |
| **1. Single-Column** | `ON table(col)` | Speeds up single-column lookups (`WHERE dept_id = 2`) & foreign-key joins. |
| **2. Unique** | `CREATE UNIQUE INDEX` | Enforces data integrity (blocks duplicates) + instant point lookups. |
| **3. Composite** | `ON table(col1, col2 DESC)` | Speeds up multi-column `WHERE` filters & avoids in-memory `ORDER BY` sorts. |
| **4. Partial / Filtered** | `ON table(col) WHERE cond` | Indexes only relevant rows (e.g. active records); saves RAM & write overhead. |
| **5. Expression-Based** | `ON table(LOWER(col))` | Speeds up function calls & case-insensitive searches without changing source data. |
| **6. Covering** | `ON table(col1, col2, col3)` | Stores all requested query columns in index leaf nodes to avoid table heap lookups. |

```python
# Create all major index types with short comments explaining 'why':
run_exec("""
-- 1. Single-Column Index: Speeds up single-column lookups & foreign-key joins
CREATE INDEX idx_emp_dept ON employees(dept_id);

-- 2. Unique Index: Enforces data integrity (no duplicates) + instant point search
CREATE UNIQUE INDEX idx_emp_email ON employees(email);

-- 3. Composite (Multi-Column) Index: Speeds up multi-column WHERE & eliminates ORDER BY sorting
CREATE INDEX idx_emp_dept_salary ON employees(dept_id, salary DESC);

-- 4. Partial (Filtered) Index: Indexes only active rows to minimize disk/memory & write overhead
CREATE INDEX idx_emp_active ON employees(hire_date) WHERE status = 'Active';

-- 5. Expression-Based Index: Speeds up case-insensitive or computed searches (e.g. LOWER(name))
CREATE INDEX idx_emp_lower_name ON employees(LOWER(name));

-- 6. Covering Index: Holds all query columns in the index to eliminate main table heap lookups
CREATE INDEX idx_emp_covering ON employees(dept_id, salary, name);
""")
print("All 6 index types created successfully.\n")

# PRACTICAL OUTPUT 1: Inspect all registered indexes in the database catalog
run_query("""
SELECT name, tbl_name, sql 
FROM sqlite_master 
WHERE type = 'index' AND tbl_name = 'employees';
""", "Practical Output 1: All Registered Index Types in Database Catalog")

# PRACTICAL OUTPUT 2: Metadata inspection (uniqueness, partial index flags)
run_query("""
PRAGMA index_list('employees');
""", "Practical Output 2: PRAGMA Index List Metadata (Unique & Partial Flags)")

# PRACTICAL OUTPUT 3: Query Plan for Composite Index
run_query("""
EXPLAIN QUERY PLAN
SELECT * FROM employees WHERE dept_id = 2 AND salary > 5000;
""", "Practical Output 3: Composite Index Plan (dept_id + salary)")

# PRACTICAL OUTPUT 4: Query Plan for Expression Index
run_query("""
EXPLAIN QUERY PLAN
SELECT * FROM employees WHERE LOWER(name) = 'alice smith';
""", "Practical Output 4: Expression-Based Index Plan (LOWER(name))")

# PRACTICAL OUTPUT 5: Query Plan for Covering Index (Index-Only Scan)
run_query("""
EXPLAIN QUERY PLAN
SELECT dept_id, salary, name FROM employees WHERE dept_id = 1;
""", "Practical Output 5: Covering Index Plan (Direct Index Scan)")
```

```text
[Cell Execution Output]
All 6 index types created successfully.

=== Practical Output 1: All Registered Index Types in Database Catalog ===
name                         | tbl_name  | sql                                                                        
-----------------------------+-----------+----------------------------------------------------------------------------
sqlite_autoindex_employees_1 | employees | None                                                                       
idx_emp_dept                 | employees | CREATE INDEX idx_emp_dept ON employees(dept_id)                            
idx_emp_email                | employees | CREATE UNIQUE INDEX idx_emp_email ON employees(email)                      
idx_emp_dept_salary          | employees | CREATE INDEX idx_emp_dept_salary ON employees(dept_id, salary DESC)        
idx_emp_active               | employees | CREATE INDEX idx_emp_active ON employees(hire_date) WHERE status = 'Active'
idx_emp_lower_name           | employees | CREATE INDEX idx_emp_lower_name ON employees(LOWER(name))                  
idx_emp_covering             | employees | CREATE INDEX idx_emp_covering ON employees(dept_id, salary, name)          
(7 rows)

=== Practical Output 2: PRAGMA Index List Metadata (Unique & Partial Flags) ===
```

---

## 3. Data Manipulation Language (DML) & Upsert
### 3.1 `INSERT INTO` (Multiple Rows)
Batching rows into a single multi-row `INSERT INTO ... VALUES (...), (...)` statement cuts round-trip and transaction overhead compared to one-by-one inserts. Parent rows in `departments` must be inserted before child rows in `employees` to satisfy the foreign-key constraint. Auto-increment `emp_id` and generated `salary_annual` columns are omitted because the engine populates them automatically.

```python
run_exec("""
INSERT INTO departments (dept_id, dept_name, budget) VALUES
    (1, 'Engineering', 500000),
    (2, 'Data Platform', 400000),
    (3, 'Marketing', 200000),
    (4, 'Executive', 150000);

INSERT INTO employees (name, dept_id, salary, hire_date, email) VALUES
    ('Alice Smith', 1, 9500, '2021-03-15', 'alice@tech.com'),
    ('Bob Jones', 1, 8500, '2022-06-01', 'bob@tech.com'),
    ('Charlie Brown', 2, 10500, '2020-01-10', 'charlie@tech.com'),
    ('Diana Prince', 2, 11000, '2019-11-20', 'diana@tech.com'),
    ('Evan Wright', 3, 6000, '2023-02-01', 'evan@tech.com'),
    ('Fiona Gallagher', 3, 6500, '2022-09-15', 'fiona@tech.com'),
    ('Temp Contractor', 3, 4000, '2024-01-01', 'temp@tech.com');
""")
print("Sample rows inserted.")
```

```text
[Cell Execution Output]
Sample rows inserted.
```

---

### 3.2 `UPDATE` Statement
`UPDATE` modifies existing rows in place, such as applying a targeted raise to one department. Always pair it with a selective `WHERE` clause; omitting `WHERE` silently overwrites every row in the table. Here, updating `salary` also automatically recomputes the stored `salary_annual` generated column.

```python
run_exec("""
UPDATE employees 
SET salary = salary * 1.05 
WHERE dept_id = 2; -- 5% raise for Data Platform
""")
print("Employees updated.")
```

```text
[Cell Execution Output]
Employees updated.
```

---

### 3.3 `DELETE` Statement
`DELETE` permanently removes rows matching the `WHERE` condition, such as cleaning up a temporary contractor record. Filtering on a unique column like `email` ensures you remove only the intended row rather than wiping the table. Watch out for foreign-key references: deleting a parent row fails unless child rows are removed first or `ON DELETE CASCADE` is configured.

```python
run_exec("""
DELETE FROM employees 
WHERE email = 'temp@tech.com';
""")
print("Temporary contractor deleted.")
```

```text
[Cell Execution Output]
Temporary contractor deleted.
```

---

### 3.4 Upsert (`INSERT ... ON CONFLICT`)
Data pipelines often re-run batches and need to insert new records while updating existing ones without crashing on duplicate keys. `ON CONFLICT(dept_id) DO UPDATE` catches the key collision atomically and swaps in the incoming value using the `excluded` pseudo-row. That avoids race conditions and extra round trips compared to checking existence before inserting.

```python
run_exec("""
INSERT INTO departments (dept_id, dept_name, budget)
VALUES (1, 'Engineering', 550000)
ON CONFLICT(dept_id) DO UPDATE SET budget = excluded.budget;
""")

run_query("SELECT dept_id, dept_name, budget FROM departments WHERE dept_id = 1;", "Upserted Department")
```

```text
[Cell Execution Output]
=== Upserted Department ===
dept_id | dept_name   | budget  
--------+-------------+---------
1       | Engineering | 550000.0
(1 row)
```

---
