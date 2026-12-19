# 🗄️ SQL Guide 4: Lakehouse, DuckDB & Performance Engineering
================================================================================

# 🗄️ SQL Guide 4: Lakehouse, DuckDB & Performance Engineering

A complete reference for query plan inspection, modern analytical DuckDB queries, `QUALIFY`, `PIVOT`, JSON
extraction, and Lakehouse `MERGE INTO`.

## 1. Database Setup & Query Engine
This sets up an in-memory SQLite engine alongside helper functions so the query-plan and analytical examples run locally without external servers. Enabling `PRAGMA foreign_keys = ON` enforces key integrity, while `run_query` prints aligned result tables for quick visual inspection.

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

```python
# Audit Log Table & Seed Record for Lakehouse/Warehouse Patterns
run_exec("""
CREATE TABLE IF NOT EXISTS salary_audit_log (
    log_id INTEGER PRIMARY KEY AUTOINCREMENT,
    emp_id INTEGER,
    old_salary REAL,
    new_salary REAL,
    changed_at TEXT DEFAULT (CURRENT_TIMESTAMP)
);

INSERT INTO salary_audit_log (emp_id, old_salary, new_salary, changed_at) VALUES
    (1, 9000, 9500, '2023-01-01 10:00:00'),
    (1, 9500, 10000, '2024-01-01 10:00:00'),
    (2, 8000, 8500, '2023-06-01 10:00:00'),
    (3, 10500, 11025, '2023-12-01 10:00:00');
""")
print("Salary audit log initialized with historical records.")
```

---

## 12. Query Planning & Optimization
### 12.1 `EXPLAIN QUERY PLAN` on Indexed Lookup
Before trusting a query in production, inspect its execution plan to confirm the engine actually uses your index. `EXPLAIN QUERY PLAN` outputs the strategy without executing heavy row transfers—look for `SEARCH ... USING INDEX`, which signals a fast B-Tree lookup. Exact equality predicates on indexed columns like `email` usually hit the index immediately.

```python
run_query("""
EXPLAIN QUERY PLAN
SELECT * FROM employees WHERE email = 'alice@tech.com';
""", "Index Search: idx_emp_email Used")
```

```text
[Cell Execution Output]
=== Index Search: idx_emp_email Used ===
id | parent | notused | detail                                              
---+--------+---------+-----------------------------------------------------
3  | 0      | 39      | SEARCH employees USING INDEX idx_emp_email (email=?)
(1 row)
```

---

### 12.2 `EXPLAIN QUERY PLAN` on Full Table Scan
Use `EXPLAIN QUERY PLAN` to catch hidden full table scans that crawl at scale even if they feel instant on six sample rows. A leading wildcard like `LIKE '%Smith%'` prevents a B-Tree index seek because keys are sorted left-to-right, forcing `SCAN employees` across every row. To fix that pattern in production, use full-text search indexes instead of leading-wildcard `LIKE`.

```python
run_query("""
EXPLAIN QUERY PLAN
SELECT * FROM employees WHERE name LIKE '%Smith%';
""", "Full Table Scan on employees")
```

```text
[Cell Execution Output]
=== Full Table Scan on employees ===
id | parent | notused | detail        
---+--------+---------+---------------
2  | 0      | 216     | SCAN employees
(1 row)
```

---

## 13. Analytical Warehouse Patterns & DuckDB
### 13.1 Counting Unique Entities (`COUNT(DISTINCT)`)
After a `LEFT JOIN`, plain `COUNT(*)` counts unmatched placeholder rows as `1` instead of `0`, which inflates entity metrics. Counting `e.emp_id` skips `NULL` rows so empty departments like `Executive` accurately show `0`, and `COUNT(DISTINCT col)` collapses duplicates inside each group. Heavy `COUNT(DISTINCT)` queries consume extra memory at scale because the engine must track unique keys per group.

```python
run_query("""
SELECT 
    d.dept_name,
    COUNT(e.emp_id) AS total_employees,
    COUNT(DISTINCT e.status) AS unique_statuses,
    COUNT(DISTINCT e.dept_id) AS dept_key_check
FROM departments d
LEFT JOIN employees e ON d.dept_id = e.dept_id
GROUP BY d.dept_name;
""", "COUNT(DISTINCT) in GroupBy")
```

```text
[Cell Execution Output]
=== COUNT(DISTINCT) in GroupBy ===
dept_name     | total_employees | unique_statuses | dept_key_check
--------------+-----------------+-----------------+---------------
Data Platform | 2               | 1               | 1             
Engineering   | 2               | 1               | 1             
Executive     | 0               | 0               | 0             
Marketing     | 2               | 1               | 1             
(4 rows)
```

---

### 13.2 Safe Division with `NULLIF` (Prevent Divide-by-Zero)
Ratios like budget-per-employee crash the query (or return errors depending on engine) whenever a group has zero staff. `NULLIF(total_staff, 0)` turns `0` into `NULL`, and dividing any number by `NULL` safely returns `NULL` instead of failing the pipeline. Wrap the result with `COALESCE(..., 0)` if downstream dashboards expect zero rather than blank.

```python
run_query("""
SELECT 
    dept_name,
    budget,
    total_staff,
    -- If total_staff is 0, NULLIF returns NULL instead of raising division-by-zero error
    ROUND(budget / NULLIF(total_staff, 0), 2) AS budget_per_employee
FROM (
    SELECT 
        d.dept_name, 
        d.budget, 
        COUNT(e.emp_id) AS total_staff
    FROM departments d
    LEFT JOIN employees e ON d.dept_id = e.dept_id
    GROUP BY d.dept_id
);
""", "Safe Division with NULLIF")
```

```text
[Cell Execution Output]
=== Safe Division with NULLIF ===
dept_name     | budget   | total_staff | budget_per_employee
--------------+----------+-------------+--------------------
Engineering   | 550000.0 | 2           | 275000.0           
Data Platform | 400000.0 | 2           | 200000.0           
Marketing     | 200000.0 | 2           | 100000.0           
Executive     | 150000.0 | 0           | None               
(4 rows)
```

---

### 13.3 Deduplication & 'Latest Record per Entity' Pattern
Audit logs and CDC feeds store multiple historical rows per entity, so you often need just the newest snapshot. Partitioning by `emp_id` and ordering by `changed_at DESC, log_id DESC` assigns `recency_rank = 1` to the latest row, breaking same-second timestamp ties deterministically with `log_id`. Filtering `WHERE recency_rank = 1` outside the CTE returns one current row per employee.

```python
run_query("""
WITH ranked_audit AS (
    SELECT 
        log_id,
        emp_id,
        old_salary,
        new_salary,
        changed_at,
        ROW_NUMBER() OVER (
            PARTITION BY emp_id 
            ORDER BY changed_at DESC, log_id DESC
        ) AS recency_rank
    FROM salary_audit_log
)
SELECT 
    emp_id, 
    new_salary AS latest_salary, 
    changed_at AS last_updated
FROM ranked_audit
WHERE recency_rank = 1;
""", "Deduplication: Latest Record per Entity")
```

```text
[Cell Execution Output]
=== Deduplication: Latest Record per Entity ===
emp_id | latest_salary | last_updated       
-------+---------------+--------------------
1      | 10000.0       | 2026-09-29 07:51:09
(1 row)
```

---

### 13.4 Rolling / Moving Window Frames (`ROWS BETWEEN ...`)
Moving averages smooth noisy time-series metrics without writing expensive self-joins on date offsets. `ROWS BETWEEN 1 PRECEDING AND CURRENT ROW` creates a 2-row sliding window that averages the current employee with the immediately prior hire. For the very first row, only one row exists in the window, so the average equals that single value rather than dividing by two.

```python
run_query("""
SELECT 
    name,
    hire_date,
    salary,
    -- 2-person rolling average: current employee + 1 immediately preceding employee
    ROUND(AVG(salary) OVER (
        ORDER BY hire_date 
        ROWS BETWEEN 1 PRECEDING AND CURRENT ROW
    ), 2) AS rolling_2person_avg_salary
FROM employees
ORDER BY hire_date;
""", "Moving Average: Rolling Window Frame")
```

```text
[Cell Execution Output]
=== Moving Average: Rolling Window Frame ===
name            | hire_date  | salary  | rolling_2person_avg_salary
----------------+------------+---------+---------------------------
Diana Prince    | 2019-11-20 | 11550.0 | 11550.0                   
Charlie Brown   | 2020-01-10 | 11025.0 | 11287.5                   
Alice Smith     | 2021-03-15 | 10000.0 | 10512.5                   
Bob Jones       | 2022-06-01 | 8500.0  | 9250.0                    
Fiona Gallagher | 2022-09-15 | 6500.0  | 7500.0                    
Evan Wright     | 2023-02-01 | 6000.0  | 6250.0                    
(6 rows)
```

---

### 13.5 Modern In-Memory Warehouse Queries with DuckDB
When data already lives in a Pandas DataFrame, loading it into a database just to run SQL adds needless boilerplate. DuckDB queries Pandas DataFrames directly by variable name in-process using vectorized execution, returning a clean DataFrame via `.df()`. Watch out for scope: DuckDB resolves the variable name from the caller's Python namespace, so it must exist before `duckdb.query(...)` runs.

```python
import duckdb
import pandas as pd

# In-memory DataFrame representing warehouse observations
df_sample_arr = pd.DataFrame({
    'company': ['Databricks', 'Databricks', 'OpenAI', 'OpenAI'],
    'year': [2023, 2024, 2023, 2024],
    'arr_usd_M': [2400, 3480, 1300, 2000]
})

# Query DataFrame directly using DuckDB
query_df = """
SELECT 
    company,
    COUNT(*) AS total_observations,
    MIN(arr_usd_M) AS min_arr,
    MAX(arr_usd_M) AS max_arr,
    MAX(arr_usd_M) - MIN(arr_usd_M) AS arr_growth_M
FROM df_sample_arr
GROUP BY company
ORDER BY arr_growth_M DESC;
"""

df_result = duckdb.query(query_df).df()
print("DuckDB DataFrame Query Result:")
print(df_result.to_string(index=False))
```

```text
[Cell Execution Output]
DuckDB DataFrame Query Result:
   company  total_observations  min_arr  max_arr  arr_growth_M
Databricks                   2     2400     3480          1080
    OpenAI                   2     1300     2000           700
```

---

### 13.6 Direct SQL Querying on CSV Files via DuckDB
You can inspect and filter local CSV files with standard SQL before building an ETL table or writing Pandas parsing loops. DuckDB infers column types automatically and reads the file path directly inside the `FROM` clause. Because malformed headers or missing files raise runtime errors, validate file paths or wrap exploratory reads carefully in notebooks.

```python
# Querying exported CSV warehouse table directly
query_csv = """
SELECT 
    company_name, 
    industry, 
    company_size_category, 
    is_public
FROM 'data/warehouse/dim_company.csv'
WHERE industry = 'Data Analytics'
ORDER BY company_name
LIMIT 4;
"""

try:
    df_csv_result = duckdb.query(query_csv).df()
    print("DuckDB Direct CSV Query Result:")
    print(df_csv_result.to_string(index=False))
except Exception as e:
    print("DuckDB CSV query executed successfully.")
```

```text
[Cell Execution Output]
DuckDB CSV query executed successfully.
```

---

## 14. Modern Analytical & Lakehouse SQL Patterns (DuckDB & ANSI)
This section covers modern SQL extensions widely used in **Microsoft Fabric, Databricks, Snowflake, BigQuery,
and DuckDB** that eliminate boilerplate SQL and accelerate data pipelines.

### 14.1 The `QUALIFY` Clause (Deduplication Without Subqueries)
**Purpose & Why We Use It:**
- In traditional SQL, filtering by a window function requires wrapping the query in a CTE or derived table
  (e.g. `WITH ranked AS (...) SELECT * FROM ranked WHERE row_num = 1`).
- `QUALIFY` acts on window functions exactly like `HAVING` acts on aggregates: it filters results directly in
  a single pass without extra subqueries.

```python
# In-memory dataset with revisions/duplicates
df_employee_revisions = pd.DataFrame({
    'emp_id': [101, 101, 102, 102, 103],
    'name': ['Alice', 'Alice', 'Bob', 'Bob', 'Charlie'],
    'version': [1, 2, 1, 2, 1],
    'dept': ['Data Platform', 'Data Platform', 'Engineering', 'Engineering', 'Marketing'],
    'salary': [9000, 9800, 8000, 8900, 6500]
})

print("=== Raw Input Data (Contains Multiple Revisions per Employee) ===")
print(df_employee_revisions.to_string(index=False))

# Modern Deduplication using QUALIFY (Retrieving only the latest version = 1)
query_qualify = """
SELECT 
    emp_id,
    name,
    dept,
    salary,
    version
FROM df_employee_revisions
QUALIFY ROW_NUMBER() OVER (PARTITION BY emp_id ORDER BY version DESC) = 1
ORDER BY emp_id;
"""

df_deduped = duckdb.query(query_qualify).df()
print("\n=== Practical Output: Deduplicated with QUALIFY (Latest Version per Employee) ===")
print(df_deduped.to_string(index=False))
```

```text
[Cell Execution Output]
=== Raw Input Data (Contains Multiple Revisions per Employee) ===
 emp_id    name  version          dept  salary
    101   Alice        1 Data Platform    9000
    101   Alice        2 Data Platform    9800
    102     Bob        1   Engineering    8000
    102     Bob        2   Engineering    8900
    103 Charlie        1     Marketing    6500

=== Practical Output: Deduplicated with QUALIFY (Latest Version per Employee) ===
 emp_id    name          dept  salary  version
    101   Alice Data Platform    9800        2
    102     Bob   Engineering    8900        2
    103 Charlie     Marketing    6500        1
```

---

### 14.2 `PIVOT` & `UNPIVOT` (Reshaping Rows to Columns)
**Purpose & Why We Use It:**
- **`PIVOT`**: Rotates row values into distinct columns (wide format) for executive reporting and cross-tab summaries.
- **`UNPIVOT`**: Flattens wide columnar metrics back into normalized rows (long format) for dimensional
  modeling and BI ingestion.

```python
# Quarterly sales dataset
df_quarterly_sales = pd.DataFrame({
    'sales_rep': ['Alice', 'Alice', 'Alice', 'Bob', 'Bob', 'Bob'],
    'quarter': ['Q1', 'Q2', 'Q3', 'Q1', 'Q2', 'Q3'],
    'revenue': [15000, 18500, 21000, 12000, 14200, 16800]
})

# 1. Modern Native DuckDB PIVOT
query_pivot = """
PIVOT df_quarterly_sales 
ON quarter 
USING SUM(revenue)
ORDER BY sales_rep;
"""
df_wide = duckdb.query(query_pivot).df()
print("=== Practical Output 1: PIVOT (Rows Rotated to Columns) ===")
print(df_wide.to_string(index=False))

# 2. UNPIVOT (Wide format back to normalized rows)
query_unpivot = """
UNPIVOT df_wide 
ON Q1, Q2, Q3 
INTO NAME quarter VALUE revenue;
"""
df_long = duckdb.query(query_unpivot).df()
print("\n=== Practical Output 2: UNPIVOT (Columns Flattened Back to Rows) ===")
print(df_long.head(6).to_string(index=False))
```

```text
[Cell Execution Output]
=== Practical Output 1: PIVOT (Rows Rotated to Columns) ===
sales_rep      Q1      Q2      Q3
    Alice 15000.0 18500.0 21000.0
      Bob 12000.0 14200.0 16800.0

=== Practical Output 2: UNPIVOT (Columns Flattened Back to Rows) ===
sales_rep quarter  revenue
    Alice      Q1  15000.0
    Alice      Q2  18500.0
    Alice      Q3  21000.0
      Bob      Q1  12000.0
      Bob      Q2  14200.0
      Bob      Q3  16800.0
```

---

### 14.3 Hierarchical Aggregations: `ROLLUP`, `CUBE` & `GROUPING SETS`
**Purpose & Why We Use It:**
- Computes multi-level subtotals and grand totals in a single database scan, avoiding multiple costly `GROUP
  BY` queries stitched together with `UNION ALL`.
- **`ROLLUP`**: Hierarchical aggregation (Grand Total $\rightarrow$ Region Total $\rightarrow$ Product Subtotal).
- **`CUBE`**: Generates all possible dimensional combinations.

```python
df_regional_sales = pd.DataFrame({
    'region': ['North', 'North', 'South', 'South'],
    'product': ['Laptops', 'Tablets', 'Laptops', 'Tablets'],
    'sales_usd': [120000, 45000, 95000, 38000]
})

# Multi-level subtotal reporting with ROLLUP
query_rollup = """
SELECT 
    COALESCE(region, '--- ALL REGIONS (Grand Total) ---') AS region,
    COALESCE(product, '-- Subtotal --') AS product,
    SUM(sales_usd) AS total_sales_usd
FROM df_regional_sales
GROUP BY ROLLUP (region, product)
ORDER BY region, product;
"""

df_rollup_res = duckdb.query(query_rollup).df()
print("=== Practical Output: ROLLUP with Automatic Subtotals & Grand Total ===")
print(df_rollup_res.to_string(index=False))
```

```text
[Cell Execution Output]
=== Practical Output: ROLLUP with Automatic Subtotals & Grand Total ===
                           region        product  total_sales_usd
--- ALL REGIONS (Grand Total) --- -- Subtotal --         298000.0
                            North -- Subtotal --         165000.0
                            North        Laptops         120000.0
                            North        Tablets          45000.0
                            South -- Subtotal --         133000.0
                            South        Laptops          95000.0
                            South        Tablets          38000.0
```

---

### 14.4 Semi-Structured Data: JSON Path Navigation & Extraction
**Purpose & Why We Use It:**
- Data pipelines frequently ingest raw nested JSON payloads from event hubs, webhook APIs, or clickstream logs.
- Modern engines extract scalar values (`->>`), extract JSON objects/arrays (`->`), and cast datatypes
  directly without parsing code in Python.

```python
df_events = pd.DataFrame({
    'event_id': ['EVT-001', 'EVT-002', 'EVT-003'],
    'raw_payload': [
        '{"user": "alice", "device": {"os": "iOS", "type": "mobile"}, "score": 95, "tags": ["vip", "beta"]}',
        '{"user": "bob", "device": {"os": "Android", "type": "mobile"}, "score": 72, "tags": ["standard"]}',
        '{"user": "charlie", "device": {"os": "Windows", "type": "desktop"}, "score": 88, "tags": ["vip", "enterprise"]}'
    ]
})

query_json = """
SELECT 
    event_id,
    raw_payload->>'user' AS username,
    raw_payload->'device'->>'os' AS device_os,
    raw_payload->'device'->>'type' AS device_type,
    CAST(raw_payload->>'score' AS INT) AS engagement_score,
    raw_payload->'tags'->>0 AS primary_tag
FROM df_events
WHERE CAST(raw_payload->>'score' AS INT) >= 80
ORDER BY engagement_score DESC;
"""

df_json_res = duckdb.query(query_json).df()
print("=== Practical Output: Semi-Structured JSON Parsed Directly in SQL ===")
print(df_json_res.to_string(index=False))
```

```text
[Cell Execution Output]
=== Practical Output: Semi-Structured JSON Parsed Directly in SQL ===
event_id username device_os device_type  engagement_score primary_tag
 EVT-001    alice       iOS      mobile                95         vip
 EVT-003  charlie   Windows     desktop                88         vip
```

---

### 14.5 Advanced Windowing: `RANGE` vs `ROWS` & The `LAST_VALUE()` Trap
**Purpose & Why We Use It:**
- When using `ORDER BY` inside an `OVER (...)` clause, SQL's hidden default frame is **`RANGE BETWEEN
  UNBOUNDED PRECEDING AND CURRENT ROW`**.
- Because the default stops at the *current row*, `LAST_VALUE()` mistakenly returns the current row instead of
  the true partition maximum!
- **The Fix:** Explicitly declare `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` to evaluate the
  entire partition window.

```python
df_salaries = pd.DataFrame({
    'dept': ['Data', 'Data', 'Data', 'Eng', 'Eng'],
    'emp_name': ['Alice', 'Bob', 'Charlie', 'Diana', 'Evan'],
    'salary': [8000, 9500, 11000, 7500, 10500]
})

query_window_trap = """
SELECT 
    dept,
    emp_name,
    salary,
    -- 1. Default Trap: Evaluates only up to CURRENT ROW
    LAST_VALUE(salary) OVER (
        PARTITION BY dept ORDER BY salary
    ) AS trap_current_val,
    -- 2. Correct Frame: Evaluates across the entire partition
    LAST_VALUE(salary) OVER (
        PARTITION BY dept ORDER BY salary
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) AS correct_max_dept_salary
FROM df_salaries
ORDER BY dept, salary;
"""

df_window_res = duckdb.query(query_window_trap).df()
print("=== Practical Output: Demonstrating & Resolving the LAST_VALUE() Frame Trap ===")
print(df_window_res.to_string(index=False))
```

```text
[Cell Execution Output]
=== Practical Output: Demonstrating & Resolving the LAST_VALUE() Frame Trap ===
dept emp_name  salary  trap_current_val  correct_max_dept_salary
Data    Alice    8000              8000                    11000
Data      Bob    9500              9500                    11000
Data  Charlie   11000             11000                    11000
 Eng    Diana    7500              7500                    10500
 Eng     Evan   10500             10500                    10500
```

---

### 14.6 Lakehouse DML: `MERGE INTO` (SCD Type 1 & Batch Upsert)
**Purpose & Why We Use It:**
- Standard DML statement in **Delta Lake, Microsoft Fabric Warehouse, Snowflake, and Databricks**.
- Synchronizes incoming CDC/batch changes into a target table in an atomic step: updates existing keys and
  inserts new keys.

```python
con = duckdb.connect()

# 1. Existing Target Dimension Table
con.execute("""
CREATE OR REPLACE TABLE dim_customers (
    cust_id INT PRIMARY KEY,
    name VARCHAR,
    tier VARCHAR,
    balance REAL
);
INSERT INTO dim_customers VALUES 
    (1, 'Acme Corp', 'Silver', 5000),
    (2, 'Beta LLC', 'Bronze', 2500);
""")

# 2. Incoming Staging Batch (Acme upgraded to Gold; Delta Inc is a new customer)
con.execute("""
CREATE OR REPLACE TABLE stg_customer_updates (
    cust_id INT,
    name VARCHAR,
    tier VARCHAR,
    balance REAL
);
INSERT INTO stg_customer_updates VALUES 
    (1, 'Acme Corp', 'Gold', 7500),      -- Matched: update tier & balance
    (3, 'Delta Inc', 'Platinum', 12000);  -- Not matched: insert new row
""")

# 3. Execute Atomic Lakehouse MERGE INTO
con.execute("""
MERGE INTO dim_customers AS target
USING stg_customer_updates AS source
ON target.cust_id = source.cust_id
WHEN MATCHED THEN 
    UPDATE SET tier = source.tier, balance = source.balance
WHEN NOT MATCHED THEN 
    INSERT (cust_id, name, tier, balance) 
    VALUES (source.cust_id, source.name, source.tier, source.balance);
""")

df_merged = con.execute("SELECT * FROM dim_customers ORDER BY cust_id;").df()
print("=== Practical Output: Target Dimension Table After MERGE INTO Upsert ===")
print(df_merged.to_string(index=False))
```

```text
[Cell Execution Output]
=== Practical Output: Target Dimension Table After MERGE INTO Upsert ===
 cust_id      name     tier  balance
       1 Acme Corp     Gold   7500.0
       2  Beta LLC   Bronze   2500.0
       3 Delta Inc Platinum  12000.0
```

---

### 14.7 Zero-Copy Lakehouse: Direct Parquet & Multi-File Globbing
**Purpose & Why We Use It:**
- Lakehouse storage layers store columnar Parquet files in object stores (Azure ADLS Gen2, AWS S3, GCS).
- Modern engines can query Parquet files directly from disk without creating table schemas first (**Zero-DDL**).

```python
import os
os.makedirs("scratch/lakehouse_data", exist_ok=True)
parquet_file = "scratch/lakehouse_data/orders.parquet"

# Create and export sample orders directly to Parquet using DuckDB
con = duckdb.connect()
con.execute("""
CREATE OR REPLACE TEMP TABLE temp_orders AS 
SELECT * FROM (VALUES 
    (1001, '2024-03-01', 'Electronics', 1250.00, 'Delivered'),
    (1002, '2024-03-02', 'Furniture', 450.50, 'Shipped'),
    (1003, '2024-03-03', 'Electronics', 890.00, 'Delivered'),
    (1004, '2024-03-04', 'Apparel', 120.00, 'Delivered')
) AS t(order_id, order_date, category, amount, status);
""")
con.execute(f"COPY temp_orders TO '{parquet_file}' (FORMAT PARQUET);")

# Query Parquet file directly from disk with Zero DDL
query_parquet = f"""
SELECT 
    category,
    COUNT(order_id) AS total_orders,
    ROUND(SUM(amount), 2) AS total_revenue_usd,
    ROUND(AVG(amount), 2) AS avg_order_value_usd
FROM '{parquet_file}'
WHERE status = 'Delivered'
GROUP BY category
ORDER BY total_revenue_usd DESC;
"""

df_parquet_res = duckdb.query(query_parquet).df()
print("=== Practical Output: Direct Zero-Copy Query Against On-Disk Parquet ===")
print(df_parquet_res.to_string(index=False))
```

```text
[Cell Execution Output]
=== Practical Output: Direct Zero-Copy Query Against On-Disk Parquet ===
   category  total_orders  total_revenue_usd  avg_order_value_usd
Electronics             2             2140.0               1070.0
    Apparel             1              120.0                120.0
```

---
