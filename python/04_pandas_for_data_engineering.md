# 🐍 Python Guide 4: Pandas for Data Engineering
================================================================================

# 🐍 Python Guide 4: Pandas for Data Engineering

High-performance DataFrame wrangling for ingestion pipelines: deduplication, nullable types, `.str`
vectorization, temporal features, and relational joins.

## 14. Core Pandas Data Engineering Syntax
### 14.1 Ingestion, Concat & Dictionary Conversion (`pd.DataFrame.from_dict`, `pd.concat`)
API metadata often arrives as nested dictionaries keyed by entity name, while batch ingestion yields multiple partial DataFrames that must be stacked into one table. `pd.DataFrame.from_dict(..., orient='index')` turns top-level dict keys into row indices, so chaining `.reset_index().rename(...)` promotes them back into a proper column. Always pass `ignore_index=True` to `pd.concat()` so duplicate row indices (`0, 1, 0`) do not cause subtle misalignment during joins or `.loc` lookups.

```python
import pandas as pd
import numpy as np

# 1. Loading dictionary metadata into DataFrame (orient='index')
metadata = {
    "OpenAI": {"industry": "AI/ML", "founded": 2015},
    "Databricks": {"industry": "Data Analytics", "founded": 2013}
}
df_meta = pd.DataFrame.from_dict(metadata, orient='index').reset_index().rename(columns={'index': 'company_name'})

# 2. Concatenating multiple data sources without index conflicts
df_chunk1 = pd.DataFrame({'article_id': ['ART1', 'ART2'], 'revenue': ['$100M', '$250M']})
df_chunk2 = pd.DataFrame({'article_id': ['ART3'], 'revenue': ['$500M']})
df_articles = pd.concat([df_chunk1, df_chunk2], ignore_index=True)

print("Metadata DataFrame:\n", df_meta)
print("\nConcatenated Articles:\n", df_articles)
```

```text
[Cell Execution Output]
Metadata DataFrame:
   company_name        industry  founded
0       OpenAI           AI/ML     2015
1   Databricks  Data Analytics     2013

Concatenated Articles:
   article_id revenue
0       ART1   $100M
1       ART2   $250M
2       ART3   $500M
```

---

### 14.2 Deduplication & Missing Value Handling (`drop_duplicates`, `fillna`, `notnull`)
Retries and CDC replays frequently produce duplicate primary keys and sparse nulls that inflate aggregations if left unchecked. `drop_duplicates(subset=['article_id'])` keeps the first occurrence per key, `.fillna()` imputes safe defaults for categorical columns, and `.notnull()` filters out rows missing required metrics. Chaining `.reset_index(drop=True)` after dropping rows keeps row indices contiguous without inserting an unwanted `index` column.

```python
df_raw = pd.DataFrame({
    'article_id': ['ART1', 'ART1', 'ART2', 'ART3'],
    'author': ['John Smith', 'John Smith', None, 'Alice'],
    'revenue_M': [100.0, 100.0, np.nan, 300.0]
})

# Deduplicate on article_id
df_clean = df_raw.drop_duplicates(subset=['article_id']).reset_index(drop=True)

# Impute missing author with default fallback
df_clean['author'] = df_clean['author'].fillna('Unknown')

# Filter for valid revenue observations only
df_valid_arr = df_clean[df_clean['revenue_M'].notnull()].reset_index(drop=True)
print("Deduplicated & Filtered Records:\n", df_valid_arr)
```

```text
[Cell Execution Output]
Deduplicated & Filtered Records:
   article_id      author  revenue_M
0       ART1  John Smith      100.0
1       ART3       Alice      300.0
```

---

### 14.3 Type Coercion & Nullable Types (`Int64`, `boolean`, `to_numeric`)
Standard NumPy `int64` and `bool` columns cannot store missing values, so a single `NaN` silently promotes integers to `float64` (turning ID `100` into `100.0`). `pd.to_numeric(..., errors='coerce')` converts bad strings to `NaN` instead of crashing, and casting to capitalized Pandas nullable types (`Int64`, `boolean`) preserves real `<NA>` markers without losing exact integer/boolean semantics. Remember to check with `pd.isna()` because `<NA>` raises `TypeError` in plain Python `if val:` comparisons.

```python
s_raw_numbers = pd.Series(["100", "250", None, "bad_data"])
# Coerce errors to NaN and cast to nullable integer Int64
s_int = pd.to_numeric(s_raw_numbers, errors='coerce').astype('Int64')

s_bool = pd.Series([True, False, None]).astype('boolean')

print("Nullable Int64 Series (preserves <NA>):\n", s_int)
print("\nNullable Boolean Series:\n", s_bool)
```

```text
[Cell Execution Output]
Nullable Int64 Series (preserves <NA>):
 0     100
1     250
2    <NA>
3    <NA>
dtype: Int64

Nullable Boolean Series:
 0     True
1    False
2     <NA>
dtype: boolean
```

---

### 14.4 Vectorized String Operations (`.str`) & Taxonomy Mapping (`.replace`, `.map`)
Row-by-row Python loops over text columns are slow and verbose when normalizing messy entity aliases or category labels. The `.str` accessor applies vectorized methods like `.strip()` across the entire Series, and `.replace(mapping)` swaps matching dictionary keys while leaving unmapped values intact (unlike `.map()`, which turns unmapped values into `NaN`). Always run `.str.strip()` before `.replace()` so trailing spaces like `' AWS '` do not miss the alias key `'AWS'`.

```python
df_messy = pd.DataFrame({
    'company': [' AWS ', 'DeepMind', 'Open AI', 'Unknown Inc'],
    'category': ['Artificial Intelligence', 'Machine Learning', 'Cloud', 'Analytics']
})

company_mapping = {'AWS': 'Amazon Web Services', 'DeepMind': 'Google DeepMind', 'Open AI': 'OpenAI'}
category_mapping = {'Artificial Intelligence': 'AI_ML', 'Machine Learning': 'AI_ML', 'Cloud': 'Cloud_Computing', 'Analytics': 'Data_Analytics'}

# 1. Clean whitespace and replace entity aliases
df_messy['company_clean'] = df_messy['company'].str.strip().replace(company_mapping)

# 2. Map category taxonomy
df_messy['category_clean'] = df_messy['category'].replace(category_mapping)
print(df_messy[['company_clean', 'category_clean']])
```

```text
[Cell Execution Output]
company_clean   category_clean
0  Amazon Web Services            AI_ML
1      Google DeepMind            AI_ML
2               OpenAI  Cloud_Computing
3          Unknown Inc   Data_Analytics
```

---

### 14.5 DateTime Parsing & Temporal Dimensions (`pd.to_datetime`, `.dt`)
Upstream feeds routinely mix ISO, US, and European date strings in the same column, causing strict parsers to crash mid-pipeline. `pd.to_datetime(..., format='mixed', utc=True, errors='coerce')` normalizes varied formats into a single UTC `datetime64` Series while turning unparseable junk into `NaT`. Once parsed, the `.dt` accessor extracts calendar dimensions (`year`, `quarter`, `month`) vectorized, and casting them to `Int64` preserves nulls instead of turning them into floats.

```python
raw_dates = pd.Series(['21-Feb-20', '02/23/2023', '17-02-2022', '2024-11-05'])
dt = pd.to_datetime(raw_dates, format='mixed', dayfirst=False, utc=True, errors='coerce')

df_time = pd.DataFrame({
    'raw_date': raw_dates,
    'date_clean': dt.dt.strftime('%d-%m-%Y'),
    'year': dt.dt.year.astype('Int64'),
    'quarter': dt.dt.quarter.astype('Int64'),
    'month': dt.dt.month.astype('Int64'),
    'year_month': dt.dt.strftime('%Y-%m')
})
print(df_time)
```

```text
[Cell Execution Output]
raw_date  date_clean  year  quarter  month year_month
0   21-Feb-20  21-02-2020  2020        1      2    2020-02
1  02/23/2023  23-02-2023  2023        1      2    2023-02
2  17-02-2022  17-02-2022  2022        1      2    2022-02
3  2024-11-05  05-11-2024  2024        4     11    2024-11
```

---

### 14.6 Row-Wise Multi-Column Apply (`df.apply(axis=1)`)
Some business rules—like currency conversion using a per-row FX lookup—depend on values from multiple columns simultaneously. `df.apply(func, axis=1)` passes each row as a Series to your function, and `fx_rates.get(r['currency'], 1.0)` provides a safe fallback for unmapped currencies. Because `axis=1` loops in Python, reserve it for small/medium DataFrames or complex rules; for millions of rows, prefer vectorized `.map()` multiplication.

```python
df_financials = pd.DataFrame({
    'amount': [100.0, 200.0, 30000.0],
    'currency': ['GBP', 'EUR', 'JPY']
})
fx_rates = {'USD': 1.0, 'GBP': 1.27, 'EUR': 1.10, 'JPY': 1 / 150}

# Apply row-by-row across axis=1
df_financials['usd_amount'] = df_financials.apply(
    lambda r: r['amount'] * fx_rates.get(r['currency'], 1.0),
    axis=1
)
df_financials['usd_amount_M'] = (df_financials['usd_amount'] / 1e6).round(2)
print(df_financials)
```

```text
[Cell Execution Output]
amount currency  usd_amount  usd_amount_M
0    100.0      GBP       127.0           0.0
1    200.0      EUR       220.0           0.0
2  30000.0      JPY       200.0           0.0
```

---

### 14.7 Relational Merging (`pd.merge`)
Enriching fact records with dimension metadata requires joining on differently named keys without accidentally dropping unmatched facts. Using `how='left'` with `left_on` and `right_on` keeps every row from `df_arts` and populates `NaN` for missing companies (like `Cohere`), then `.drop(columns=['company_name'])` removes the duplicate join key. Watch for many-to-many explosions if `df_comps` has duplicate keys—validate uniqueness with `validate='many_to_one'` in production.

```python
df_arts = pd.DataFrame({
    'article_id': ['A1', 'A2', 'A3'],
    'company_name_clean': ['OpenAI', 'Databricks', 'Cohere'],
    'pub_year': [2024, 2023, 2022]
})
df_comps = pd.DataFrame({
    'company_name': ['OpenAI', 'Databricks'],
    'industry': ['AI/ML', 'Data Analytics'],
    'founded_year': [2015, 2013]
})

# Left join preserving all articles
merged = pd.merge(
    df_arts,
    df_comps,
    left_on='company_name_clean',
    right_on='company_name',
    how='left'
).drop(columns=['company_name'])

merged['company_age'] = (merged['pub_year'] - merged['founded_year']).astype('Int64')
print(merged)
```

```text
[Cell Execution Output]
article_id company_name_clean  pub_year        industry  founded_year  \
0         A1             OpenAI      2024           AI/ML        2015.0   
1         A2         Databricks      2023  Data Analytics        2013.0   
2         A3             Cohere      2022             NaN           NaN   

   company_age  
0            9  
1           10  
2         <NA>
```

---

### 14.8 GroupBy & Named Aggregations (`groupby().agg(...)`)
Standard `.groupby().agg({'arr_M': ['count', 'mean']})` produces awkward MultiIndex column headers that break downstream SQL writes and JSON exports. Named aggregation syntax (`col_alias=('source_col', 'func')`) computes multiple summaries in one pass and outputs flat, explicit column names. Always call `.reset_index()` if you need the grouping key (`company`) back as a regular column instead of the DataFrame index.

```python
df_arr = pd.DataFrame({
    'company': ['OpenAI', 'OpenAI', 'Databricks', 'Databricks'],
    'quarter': ['Q1', 'Q2', 'Q1', 'Q2'],
    'arr_M': [1000, 1300, 800, 950]
})

summary = df_arr.groupby('company').agg(
    obs_count=('arr_M', 'count'),
    latest_arr=('arr_M', 'last'),
    avg_arr=('arr_M', 'mean'),
    peak_arr=('arr_M', 'max')
).reset_index()
print(summary)
```

```text
[Cell Execution Output]
company  obs_count  latest_arr  avg_arr  peak_arr
0  Databricks          2         950    875.0       950
1      OpenAI          2        1300   1150.0      1300
```

---

### 14.9 Multi-Condition Boolean Masking
Extracting filtered cohorts based on multiple business rules quickly becomes unreadable and bug-prone when written as chained slices. Assigning a composed boolean mask with vectorized `&` (AND) and `|` (OR) isolates the rule cleanly, keeps memory overhead low, and guarantees parentheses enforce the intended precedence (`(A | B) & C & D`). Calling `.reset_index(drop=True)` on the filtered output prevents sparse index gaps in downstream code.

```python
df_market = pd.DataFrame({
    'company': ['OpenAI', 'Databricks', 'Legacy Corp', 'Startup Alpha'],
    'category': ['AI_ML', 'Data_Analytics', 'Legacy', 'AI_ML'],
    'year': [2023, 2024, 2021, 2023],
    'arr_usd_M': [1300, 950, 40, 25]
})

# Business rule: Category is AI_ML or Data_Analytics, Year between 2022 and 2024, ARR > 50M
ai_mask = (
    ((df_market['category'] == 'AI_ML') | (df_market['category'] == 'Data_Analytics')) &
    (df_market['year'] >= 2022) &
    (df_market['arr_usd_M'] > 50)
)

filtered_market = df_market[ai_mask].reset_index(drop=True)
print("Filtered AI & Data Scale Companies:\n", filtered_market)
```

```text
[Cell Execution Output]
Filtered AI & Data Scale Companies:
       company        category  year  arr_usd_M
0      OpenAI           AI_ML  2023       1300
1  Databricks  Data_Analytics  2024        950
```

---
