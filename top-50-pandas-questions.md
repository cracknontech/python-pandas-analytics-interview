# Top 50 Python & Pandas Interview Questions (CrackNonTech)

Practice live at [cracknontech.com/interview-questions/python-top-50](https://www.cracknontech.com/interview-questions/python-top-50).

---

### 1. Calculate Frequency of Items in Python (Dictionary & Counter)
**Difficulty:** Easy | **Topic:** Data Structures | Company Pattern: **Amazon**
> **Run & Practice Interactively:** [Calculate Frequency of Items in Python (Dictionary & Counter) on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-dict-frequency-counter)

Count the occurrence frequency of items in a raw list using basic dictionaries and collections.Counter.

**Problem:**
Given a list of customer search query tags, write a Python function that returns a dictionary mapping each unique tag to its count frequency. Do not use external third-party libraries.

**Sample Input (`tags list`):**

| input_list |
| --- |
| laptop,mouse,laptop,keyboard,mouse,laptop |

**Expected Output:**

| tag | count |
| --- | --- |
| laptop | 3 |
| mouse | 2 |
| keyboard | 1 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
from collections import Counter

def count_frequencies(items: list) -> dict:
    # Standard Python dictionary approach
    freq_map = {}
    for item in items:
        freq_map[item] = freq_map.get(item, 0) + 1
    return freq_map

# Alternative clean one-liner:
# return dict(Counter(items))
```

**Explanation:** `freq_map.get(item, 0) + 1` safely fetches the current count or defaults to 0 if the key is seen for the first time. `collections.Counter(items)` does this in C-speed internally.

**Alternative Approach:**
```python
from collections import Counter

def count_frequencies_counter(items: list) -> dict:
    return dict(Counter(items))
```

</details>

---
### 2. Clean and Filter Data with List Comprehensions in Python
**Difficulty:** Easy | **Topic:** Data Structures | Company Pattern: **Google**
> **Run & Practice Interactively:** [Clean and Filter Data with List Comprehensions in Python on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-list-comprehension-transform)

Transform and filter raw text data in a single pythonic, memory-efficient expression.

**Problem:**
Given a list of raw transaction descriptions, strip leading/trailing whitespace, uppercase the strings, and filter out any empty strings or strings starting with '#'.

**Sample Input (`raw_strings`):**

| input_list |
| --- |
|   salary credit , #internal_transfer ,BONUS,,    |

**Expected Output:**

| output_list |
| --- |
| SALARY CREDIT,BONUS |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def clean_descriptions(records: list[str]) -> list[str]:
    return [
        cleaned
        for text in records
        if (cleaned := text.strip().upper()) and not cleaned.startswith('#')
    ]
```

**Explanation:** Using a list comprehension combined with the walrus operator (`:=`) strips and uppercases the text once, filtering out falsy empty strings and hashtags.

</details>

---
### 3. Multi-Key Sorting with Lambda Functions in Python
**Difficulty:** Easy | **Topic:** Data Structures
> **Run & Practice Interactively:** [Multi-Key Sorting with Lambda Functions in Python on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-lambda-custom-sorting)

Sort a list of dictionaries by multiple priority keys (e.g. priority ASC, then revenue DESC).

**Problem:**
Given a list of client dicts with `name`, `tier` (1 to 3, where 1 is highest), and `revenue`, sort the clients primarily by `tier` ascending, and secondarily by `revenue` descending.

**Sample Input (`clients`):**

| clients |
| --- |
| [object Object],[object Object],[object Object] |

**Expected Output:**

| name | tier | revenue |
| --- | --- | --- |
| Gamma Inc | 1 | 95000 |
| Acme Corp | 1 | 50000 |
| Beta LLC | 2 | 80000 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def sort_clients(clients: list[dict]) -> list[dict]:
    # Tuple key: (tier ASC, -revenue DESC)
    return sorted(
        clients, 
        key=lambda c: (c['tier'], -c['revenue'])
    )
```

**Explanation:** Python's `sorted()` accepts a key function returning a tuple. Inverting numerical values (`-c['revenue']`) provides descending sort order alongside ascending tier.

</details>

---
### 4. Parse and Format Datetimes with Python datetime Module
**Difficulty:** Easy | **Topic:** Data Structures
> **Run & Practice Interactively:** [Parse and Format Datetimes with Python datetime Module on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-parse-iso-dates)

Convert raw ISO strings into datetime objects and calculate elapsed days.

**Problem:**
Given two date strings '2026-01-15T09:30:00Z' and '2026-02-10T18:00:00Z', parse them using Python's standard `datetime` module and calculate the full calendar days elapsed between them.

**Sample Input (`date_strings`):**

| date_strings |
| --- |
| [object Object] |

**Expected Output:**

| elapsed_days |
| --- |
| 26 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
from datetime import datetime

def days_between(dates: dict) -> int:
    start_str = dates['start_str']
    end_str = dates['end_str']
    # Python 3.11+ handles trailing 'Z' directly in fromisoformat
    dt1 = datetime.fromisoformat(start_str.replace('Z', '+00:00'))
    dt2 = datetime.fromisoformat(end_str.replace('Z', '+00:00'))
    delta = dt2 - dt1
    return delta.days
```

**Explanation:** `datetime.fromisoformat()` is modern and much faster than `strptime()`. Subtracting datetimes yields a `timedelta` object whose `.days` property gives calendar day differences.

</details>

---
### 5. Safe JSON Ingestion and Error Handling in Python
**Difficulty:** Easy | **Topic:** Data Structures
> **Run & Practice Interactively:** [Safe JSON Ingestion and Error Handling in Python on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-safe-json-parsing)

Ingest malformed API response lines safely without halting data ingestion pipelines.

**Problem:**
Write a function that accepts a list of raw JSON strings, parses valid payloads into dictionaries, logs/ignores invalid JSON lines gracefully, and returns all successfully extracted user IDs.

**Sample Input (`json_lines`):**

| raw_lines |
| --- |
| {"user_id": 101},MALFORMED_JSON_STRING,{"user_id": 102} |

**Expected Output:**

| valid_user_ids |
| --- |
| 101,102 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import json

def extract_valid_user_ids(raw_payloads: list[str]) -> list[int]:
    valid_ids = []
    for line in raw_payloads:
        try:
            data = json.loads(line)
            if 'user_id' in data:
                valid_ids.append(data['user_id'])
        except (json.JSONDecodeError, TypeError):
            # Continue gracefully on corrupt records
            continue
    return valid_ids
```

**Explanation:** A `try-except (json.JSONDecodeError, TypeError)` block intercepts syntax errors from malformed input lines without crashing the program.

</details>

---
### 6. Fast Deduplication and Set Operations in Python
**Difficulty:** Easy | **Topic:** Data Structures
> **Run & Practice Interactively:** [Fast Deduplication and Set Operations in Python on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-set-deduplication-intersection)

Find common users between two large campaign cohorts using O(1) set intersections.

**Problem:**
Given two lists of customer IDs representing visitors to Campaign A and Campaign B, find all customers who visited both campaigns. Explain the time complexity versus nested loops.

**Sample Input (`campaigns`):**

| campaigns |
| --- |
| [object Object] |

**Expected Output:**

| both_campaigns |
| --- |
| 103,104 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def find_common_customers(campaigns: dict) -> list[int]:
    list_a = campaigns['campaign_a']
    list_b = campaigns['campaign_b']
    # Set intersection is O(len(a) + len(b))
    return sorted(set(list_a).intersection(set(list_b)))
```

**Explanation:** Converting `list_a` to a set provides O(1) hash lookups. `set(list_a) & set(list_b)` runs in linear O(N + M) time compared to O(N * M) nested lists.

</details>

---
### 7. Memory-Efficient Data Streaming with Generators in Python
**Difficulty:** Medium | **Topic:** Data Structures | Company Pattern: **Amazon**
> **Run & Practice Interactively:** [Memory-Efficient Data Streaming with Generators in Python on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-generator-large-file-streaming)

Stream massive 50GB datasets line-by-line using Python yield generators to preserve RAM.

**Problem:**
Explain how to read a 20GB log file in Python on a machine with only 4GB of RAM without crashing. Write a generator function that yields parsed JSON logs one by one.

**Sample Input (`massive_file`):**

| file_size | available_ram |
| --- | --- |
| 20 GB | 4 GB |

**Expected Output:**

| memory_behavior |
| --- |
| Constant ~10MB RAM usage |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import json
from typing import Generator

def stream_json_logs(file_path: str) -> Generator[dict, None, None]:
    with open(file_path, 'r', encoding='utf-8') as f:
        for line in f:
            line = line.strip()
            if line:
                try:
                    yield json.loads(line)
                except json.JSONDecodeError:
                    continue
```

**Explanation:** The `yield` statement turns the function into a generator. File iterators read one line into memory at a time, maintaining constant O(1) memory usage regardless of file size.

</details>

---
### 8. Transpose Matrices Using zip(*) in Python
**Difficulty:** Easy | **Topic:** Data Structures
> **Run & Practice Interactively:** [Transpose Matrices Using zip(*) in Python on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-matrix-transpose-zip)

Pivot 2D nested lists from rows to columns using Python's unpacking zip idiom.

**Problem:**
Given a 2D matrix (list of lists), transpose rows into columns using a single pythonic statement with `zip()`.

**Sample Input (`matrix`):**

| row_data |
| --- |
| 1,2,3,4,5,6 |

**Expected Output:**

| transposed_matrix |
| --- |
| 1,4,2,5,3,6 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def transpose_matrix(matrix: list[list[int]]) -> list[list[int]]:
    # Unpacks rows as separate positional arguments to zip
    return [list(col) for col in zip(*matrix)]
```

**Explanation:** `zip(*matrix)` unpacks the rows so that `zip()` pairs the 1st elements of each row together, then the 2nd elements, transposing rows to columns.

</details>

---
### 9. Sanitize Text Strings with Regex in Python
**Difficulty:** Easy | **Topic:** Data Structures
> **Run & Practice Interactively:** [Sanitize Text Strings with Regex in Python on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-string-normalization-clean)

Strip special punctuation, collapse multiple spaces, and sanitize customer input strings.

**Problem:**
Given a noisy customer search string like '  iPhone  15, Pro Max!! (256GB) ', write a Python regex function to remove all non-alphanumeric characters (except spaces) and collapse multiple whitespace into a single space.

**Sample Input (`noisy_strings`):**

| input_str |
| --- |
|   iPhone  15, Pro Max!! (256GB)  |

**Expected Output:**

| sanitized_str |
| --- |
| iPhone 15 Pro Max 256GB |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import re

def sanitize_text(text: str) -> str:
    # Remove non-alphanumeric characters except spaces
    cleaned = re.sub(r'[^a-zA-Z0-9\s]', '', text)
    # Collapse multiple consecutive whitespaces into one
    return re.sub(r'\s+', ' ', cleaned).strip()
```

**Explanation:** `[^a-zA-Z0-9\s]` matches everything other than letters, numbers, and whitespace. `\s+` replaces consecutive spaces with a single space.

</details>

---
### 10. Find Duplicate Items in a List in O(N) Time in Python
**Difficulty:** Easy | **Topic:** Data Structures
> **Run & Practice Interactively:** [Find Duplicate Items in a List in O(N) Time in Python on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-find-duplicate-records-hash)

Identify all duplicate items appearing more than once in an array using a single hash set pass.

**Problem:**
Given a list of customer IDs, find all IDs that appear more than once. Return the duplicates in deterministic sorted order.

**Sample Input (`customer_ids`):**

| id_list |
| --- |
| 10,20,30,20,40,10,50 |

**Expected Output:**

| duplicate_ids |
| --- |
| 10,20 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
def find_duplicates(items: list[int]) -> list[int]:
    seen = set()
    duplicates = set()
    for item in items:
        if item in seen:
            duplicates.add(item)
        else:
            seen.add(item)
    return sorted(duplicates)
```

**Explanation:** Tracking visited items in a `seen` set allows detecting repeat items in O(1) time per item. Adding duplicates to a `duplicates` set prevents counting the same duplicate repeatedly.

</details>

---
### 11. loc vs iloc in Pandas: Label-Based vs Integer-Based Indexing
**Difficulty:** Easy | **Topic:** Pandas Indexing | Company Pattern: **Flipkart**
> **Run & Practice Interactively:** [loc vs iloc in Pandas: Label-Based vs Integer-Based Indexing on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-loc-vs-iloc-indexing)

Contrast label-based indexing (.loc) with integer positional indexing (.iloc) and boundary inclusion rules.

**Problem:**
Given a DataFrame with custom string index labels (e.g. ['c1', 'c2', 'c3']), demonstrate how to select rows 'c1' through 'c2' using `.loc`, and the first 2 rows using `.iloc`. Explain why .loc includes the endpoint whereas .iloc excludes it.

**Sample Input (`df`):**

| index | revenue | orders |
| --- | --- | --- |
| c1 | 12000 | 45 |
| c2 | 18500 | 72 |
| c3 | 9400 | 31 |

**Expected Output:**

| index | revenue |
| --- | --- |
| c1 | 12000 |
| c2 | 18500 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

# Label-based slice (.loc is INCLUSIVE of endpoint)
loc_subset = df.loc['c1':'c2', ['revenue']]

# Position-based slice (.iloc is EXCLUSIVE of endpoint like Python lists)
iloc_subset = df.iloc[0:2, [0]]
```

**Explanation:** `.loc` is label-based: slicing `'c1':'c2'` includes `'c2'`. `.iloc` is 0-indexed integer position-based: slicing `0:2` extracts indices 0 and 1, excluding 2.

</details>

---
### 12. Filter DataFrames with Multiple Conditions in Pandas
**Difficulty:** Easy | **Topic:** Pandas Indexing | Company Pattern: **Amazon**
> **Run & Practice Interactively:** [Filter DataFrames with Multiple Conditions in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-filter-multiple-conditions)

Apply compound boolean conditions using bitwise operators (&, |) and parentheses.

**Problem:**
Given an e-commerce `orders_df`, filter for orders where `category == 'Electronics'`, `status == 'Delivered'`, and `total_amount >= 5000`.

**Sample Input (`orders_df`):**

| order_id | category | status | total_amount |
| --- | --- | --- | --- |
| 101 | Electronics | Delivered | 6500 |
| 102 | Electronics | Cancelled | 8000 |
| 103 | Fashion | Delivered | 5500 |
| 104 | Electronics | Delivered | 3200 |

**Expected Output:**

| order_id | total_amount |
| --- | --- |
| 101 | 6500 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

# Bitwise & with mandatory parentheses around each condition
filtered_df = orders_df[
    (orders_df['category'] == 'Electronics') &
    (orders_df['status'] == 'Delivered') &
    (orders_df['total_amount'] >= 5000)
]
```

**Explanation:** Pandas overrides bitwise `&` (AND) and `|` (OR) for element-wise boolean series evaluation. Python's operator precedence rules require parentheses around each equality condition.

**Alternative Approach:**
```python
filtered_df = orders_df.query(
    "category == 'Electronics' and status == 'Delivered' and total_amount >= 5000"
)
```

</details>

---
### 13. Create DataFrames from Dictionaries and Records in Pandas
**Difficulty:** Easy | **Topic:** Pandas Indexing
> **Run & Practice Interactively:** [Create DataFrames from Dictionaries and Records in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-create-dataframe-from-records)

Instantiate structured DataFrames from list of dictionaries vs dictionary of lists.

**Problem:**
Given an API response returning a list of dictionaries with variable keys, create a clean DataFrame with typed columns, filling missing keys with `None`.

**Sample Input (`api_records`):**

| record_data |
| --- |
| [object Object],[object Object] |

**Expected Output:**

| id | name | score |
| --- | --- | --- |
| 1 | Aarav | 92 |
| 2 | Bhavna | NULL |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

api_records = [
    {"id": 1, "name": "Aarav", "score": 92},
    {"id": 2, "name": "Bhavna"}
]

# pd.DataFrame automatically aligns keys and fills missing keys with NaN
df = pd.DataFrame.from_records(api_records)
```

**Explanation:** `pd.DataFrame.from_records()` parses lists of dicts, creating unified schema columns and inserting `np.nan` for missing dictionary keys.

</details>

---
### 14. Flatten MultiIndex Groupby Results with reset_index() in Pandas
**Difficulty:** Easy | **Topic:** Pandas Indexing
> **Run & Practice Interactively:** [Flatten MultiIndex Groupby Results with reset_index() in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-reset-index-multiindex)

Flatten hierarchical groupby indices and multi-level columns back into standard flat 2D DataFrames.

**Problem:**
After running `df.groupby(['region', 'category'])['revenue'].sum()`, the resulting Series has a MultiIndex. Convert it back into a flat DataFrame with clean column headers.

**Sample Input (`df`):**

| region | category | revenue |
| --- | --- | --- |
| North | Electronics | 45000 |
| North | Fashion | 32000 |

**Expected Output:**

| region | category | total_revenue |
| --- | --- | --- |
| North | Electronics | 45000 |
| North | Fashion | 32000 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

# Method 1: as_index=False in groupby
flat_df = df.groupby(['region', 'category'], as_index=False)['revenue'].sum()

# Method 2: reset_index on existing MultiIndex object
# flat_df = grouped_series.reset_index(name='total_revenue')
```

**Explanation:** Using `as_index=False` in `groupby()` prevents the grouping columns from becoming the index. Alternatively, `.reset_index()` promotes index levels back to standard columns.

</details>

---
### 15. Sort DataFrames by Multiple Columns in Mixed Directions in Pandas
**Difficulty:** Easy | **Topic:** Pandas Indexing
> **Run & Practice Interactively:** [Sort DataFrames by Multiple Columns in Mixed Directions in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-sort-values-multiple-columns)

Sort a DataFrame across multiple columns with independent ascending/descending directions.

**Problem:**
Given an `employee_df`, sort by `department` alphabetically ascending, and within each department sort by `salary` descending. Place employees with missing salaries at the end.

**Sample Input (`employee_df`):**

| name | department | salary |
| --- | --- | --- |
| Aarav | Analytics | 85000 |
| Bhavna | Analytics | 95000 |
| Chirag | Engineering | 90000 |

**Expected Output:**

| name | department | salary |
| --- | --- | --- |
| Bhavna | Analytics | 95000 |
| Aarav | Analytics | 85000 |
| Chirag | Engineering | 90000 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

sorted_df = employee_df.sort_values(
    by=['department', 'salary'],
    ascending=[True, False],
    na_position='last'
)
```

**Explanation:** Passing a list of booleans to `ascending=[True, False]` assigns independent sort directions to each column in `by`. `na_position='last'` keeps nulls at the end.

</details>

---
### 16. Standardize Column Names and Clean Headers in Pandas
**Difficulty:** Easy | **Topic:** Pandas Indexing
> **Run & Practice Interactively:** [Standardize Column Names and Clean Headers in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-rename-columns-clean)

Programmatically normalize messy, unstandardized column headers into clean snake_case.

**Problem:**
Given a DataFrame with messy column headers like `[' Customer ID ', 'Order-Date!!', 'Total Amount ($)']`, normalize them all into clean lowercase `snake_case` without special characters.

**Sample Input (`messy_df`):**

|  Customer ID  | Order-Date!! | Total Amount ($) |
| --- | --- | --- |
| 101 | 2026-01-01 | 500 |

**Expected Output:**

| customer_id | order_date | total_amount |
| --- | --- | --- |
| 101 | 2026-01-01 | 500 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import re
import pandas as pd

def clean_columns(df: pd.DataFrame) -> pd.DataFrame:
    df.columns = [
        re.sub(r'[^a-z0-9_]', '', col.strip().lower().replace(' ', '_').replace('-', '_'))
        for col in df.columns
    ]
    return df
```

**Explanation:** List comprehension on `df.columns` strips whitespace, lowercases text, replaces spaces with underscores, and strips illegal characters.

</details>

---
### 17. Isolate Numerical and Categorical Columns with select_dtypes in Pandas
**Difficulty:** Easy | **Topic:** Pandas Indexing
> **Run & Practice Interactively:** [Isolate Numerical and Categorical Columns with select_dtypes in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-select-dtypes-numeric)

Filter DataFrame columns by data type for automated feature preprocessing.

**Problem:**
Given a mixed DataFrame of numerical, object, and datetime columns, select all numerical columns (int, float) for statistical scaling.

**Sample Input (`df`):**

| id | age | salary | signup_date | country |
| --- | --- | --- | --- | --- |
| 1 | 25 | 65000.5 | 2026-01-01 | India |

**Expected Output:**

| id | age | salary |
| --- | --- | --- |
| 1 | 25 | 65000.5 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

# Select all integer and floating point columns
numeric_df = df.select_dtypes(include=['number'])

# Exclude object/string columns
# non_text_df = df.select_dtypes(exclude=['object'])
```

**Explanation:** `df.select_dtypes(include=['number'])` dynamically inspects column dtypes and returns a subset matching numeric numpy types.

</details>

---
### 18. Optimize DataFrame Memory by Downcasting and Category Dtypes in Pandas
**Difficulty:** Medium | **Topic:** Pandas Indexing | Company Pattern: **Amazon**
> **Run & Practice Interactively:** [Optimize DataFrame Memory by Downcasting and Category Dtypes in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-memory-usage-downcast)

Reduce DataFrame memory consumption by 70%+ by downcasting int64/float64 and converting low-cardinality strings to category.

**Problem:**
A DataFrame consumes 4GB of RAM. Demonstrate how to inspect memory usage with `df.info(memory_usage='deep')`, downcast 64-bit numbers to 32/16-bit, and convert repeated string columns into `category` dtypes.

**Sample Input (`large_df`):**

| user_id | gender | age | rating |
| --- | --- | --- | --- |
| 1001 | Male | 28 | 4.5 |
| 1002 | Female | 34 | 4.8 |

**Expected Output:**

| memory_reduction |
| --- |
| 75% RAM reduction |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

def optimize_memory(df: pd.DataFrame) -> pd.DataFrame:
    for col in df.columns:
        col_type = df[col].dtype
        
        # Downcast floats
        if col_type == 'float64':
            df[col] = pd.to_numeric(df[col], downcast='float')
        # Downcast integers
        elif col_type == 'int64':
            df[col] = pd.to_numeric(df[col], downcast='integer')
        # Convert low-cardinality strings to category
        elif col_type == 'object' and df[col].nunique() / len(df) < 0.5:
            df[col] = df[col].astype('category')
            
    return df
```

**Explanation:** 64-bit ints and floats consume 8 bytes per cell. Downcasting to int16 or float32 cuts size by 50-75%. Converting low-cardinality strings to categories replaces raw string pointers with small integer lookup codes.

</details>

---
### 19. Vectorization vs apply() vs iterrows(): Performance Benchmarks in Pandas
**Difficulty:** Medium | **Topic:** Pandas Indexing | Company Pattern: **Google**
> **Run & Practice Interactively:** [Vectorization vs apply() vs iterrows(): Performance Benchmarks in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-iterate-apply-vs-vectorization)

Understand why numpy vectorization is 100x-1000x faster than iterrows() and apply().

**Problem:**
Given a DataFrame with 1 million rows containing `quantity` and `unit_price`, compute `total_revenue = quantity * unit_price`. Compare the performance of `iterrows()`, `.apply(axis=1)`, and direct vectorization.

**Sample Input (`df`):**

| rows | quantity | unit_price |
| --- | --- | --- |
| 1,000,000 rows | 5 | 20 |

**Expected Output:**

| method | runtime |
| --- | --- |
| df['q'] * df['p'] (Vectorized) | 3 ms (Fastest) |
| df.apply(axis=1) | 1,200 ms |
| for row in df.iterrows() | 28,000 ms (Slowest) |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd
import numpy as np

# Method 1: Vectorized (C-Level SIMD Execution) - FASTEST
df['total_revenue'] = df['quantity'] * df['unit_price']

# Method 2: numpy.where for conditional vectorization
df['discounted_rev'] = np.where(df['quantity'] > 10, df['total_revenue'] * 0.9, df['total_revenue'])
```

**Explanation:** Direct vectorization operates on contiguous C memory buffers using SIMD instructions, bypassing the Python GIL and object allocation overhead. `iterrows()` creates a Python Series object on every single row.

</details>

---
### 20. Dynamic String Filtering with DataFrame.query() in Pandas
**Difficulty:** Medium | **Topic:** Pandas Indexing
> **Run & Practice Interactively:** [Dynamic String Filtering with DataFrame.query() in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-query-method-evaluation)

Filter DataFrames using clean SQL-like query strings and external Python variables with `@variable` syntax.

**Problem:**
Use `df.query()` to filter rows where `status == 'Active'`, `age > 25`, and `salary` exceeds a dynamic Python variable `min_salary = 75000`.

**Sample Input (`df`):**

| name | status | age | salary |
| --- | --- | --- | --- |
| Sachin | Active | 27 | 85000 |
| Rahul | Active | 23 | 80000 |
| Pooja | Inactive | 30 | 95000 |

**Expected Output:**

| name | salary |
| --- | --- |
| Sachin | 85000 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

min_salary = 75000

# Using @ to reference local Python variables inside the query expression
filtered = df.query("status == 'Active' and age > 25 and salary > @min_salary")[['name', 'salary']]
```

**Explanation:** `.query()` evaluates boolean expressions using numexpr. Prepending `@` to a variable name references the local Python environment variable cleanly.

</details>

---
### 21. Detect and Quantify Missing Values with isna().sum() in Pandas
**Difficulty:** Easy | **Topic:** Data Cleaning | Company Pattern: **PwC**
> **Run & Practice Interactively:** [Detect and Quantify Missing Values with isna().sum() in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-detect-missing-values-isna)

Audit null and missing data percentages across all DataFrame columns.

**Problem:**
Given a dataset, write a function that returns a summary DataFrame listing each column, its total count of missing values, and the percentage of missing values rounded to 2 decimal places.

**Sample Input (`df`):**

| customer_id | name | email | phone |
| --- | --- | --- | --- |
| 1 | Aarav | aarav@example.com | 9820011111 |
| 2 | Bhavna | NULL | 9820022222 |
| 3 | Chirag | chirag@example.com | 9820033333 |
| 4 | Divya | divya@example.com | 9820044444 |
| 5 | Esha | NULL | 9820055555 |
| 6 | Farhan | farhan@example.com | 9820066666 |
| 7 | Gauri | gauri@example.com | 9820077777 |
| 8 | Harsh | NULL | 9820088888 |
| 9 | Isha | isha@example.com | 9820099999 |
| 10 | Jatin | jatin@example.com | NULL |
| 11 | Kavya | kavya@example.com | 9820011112 |
| 12 | Lakshay | NULL | 9820011113 |
| _... (8 more rows)_ | | |

**Expected Output:**

| column | missing_count | missing_pct |
| --- | --- | --- |
| email | 4 | 20 |
| phone | 1 | 5 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

def missing_value_summary(df: pd.DataFrame) -> pd.DataFrame:
    missing_counts = df.isna().sum()
    missing_pct = (missing_counts / len(df) * 100).round(2)

    summary_df = pd.DataFrame({
        'missing_count': missing_counts,
        'missing_pct': missing_pct
    }).reset_index().rename(columns={'index': 'column'})

    return summary_df[summary_df['missing_count'] > 0].sort_values(
        by='missing_count', ascending=False
    )
```

**Explanation:** `df.isna().sum()` sums boolean True (1) values per column. Dividing by `len(df)` gives the proportional missing rate.

</details>

---
### 22. Impute Missing Values with Group Median in Pandas
**Difficulty:** Medium | **Topic:** Data Cleaning | Company Pattern: **Amazon**
> **Run & Practice Interactively:** [Impute Missing Values with Group Median in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-fillna-impute-median-strategy)

Impute missing numeric values using the median of their specific subgroup to avoid outlier bias.

**Problem:**
Given an employee DataFrame with `department` and `salary`, impute missing salaries using the median salary of each employee's specific department.

**Sample Input (`df`):**

| name | department | salary |
| --- | --- | --- |
| Aarav | IT | 90000 |
| Bhavna | IT | NULL |
| Chirag | HR | 60000 |
| Divya | HR | NULL |

**Expected Output:**

| name | department | salary |
| --- | --- | --- |
| Aarav | IT | 90000 |
| Bhavna | IT | 90000 |
| Chirag | HR | 60000 |
| Divya | HR | 60000 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

# Group-wise median imputation with transform
df['salary'] = df['salary'].fillna(
    df.groupby('department')['salary'].transform('median')
)

result_df = df
```

**Explanation:** `groupby('department')['salary'].transform('median')` computes group medians and expands the result back to the original index shape, allowing direct fillna.

</details>

---
### 23. Deduplicate DataFrames by Subset Columns in Pandas
**Difficulty:** Easy | **Topic:** Data Cleaning | Company Pattern: **Flipkart**
> **Run & Practice Interactively:** [Deduplicate DataFrames by Subset Columns in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-drop-duplicates-subset)

Remove duplicate records based on specific composite key subsets and specify which occurrence to keep.

**Problem:**
Given an event log with `user_id`, `event_name`, and `timestamp`, remove duplicate user actions on the same event, keeping only the most recent occurrence (`keep='last'`).

**Sample Input (`df`):**

| user_id | event_name | timestamp |
| --- | --- | --- |
| 101 | add_to_cart | 2026-02-01 10:00:00 |
| 101 | add_to_cart | 2026-02-01 10:05:00 |
| 102 | add_to_cart | 2026-02-01 11:00:00 |

**Expected Output:**

| user_id | event_name | timestamp |
| --- | --- | --- |
| 101 | add_to_cart | 2026-02-01 10:05:00 |
| 102 | add_to_cart | 2026-02-01 11:00:00 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

# Sort by timestamp ascending first, then keep='last'
deduped_df = df.sort_values('timestamp').drop_duplicates(
    subset=['user_id', 'event_name'],
    keep='last'
).reset_index(drop=True)
```

**Explanation:** `drop_duplicates(subset=[...], keep='last')` inspects the specified columns and retains only the last row among duplicates.

</details>

---
### 24. Convert Formatted Currency Strings to Floats in Pandas
**Difficulty:** Easy | **Topic:** Data Cleaning
> **Run & Practice Interactively:** [Convert Formatted Currency Strings to Floats in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-clean-currency-strings)

Strip currency symbols, commas, and whitespace from price strings and cast to numeric floats.

**Problem:**
Given a column with messy strings like `['$1,250.50', ' ₹ 4,999.00 ', ' $800 ' ]`, clean the column and convert it into a pure `float64` Series.

**Sample Input (`df`):**

| raw_price |
| --- |
| $1,250.50 |
|  ₹ 4,999.00  |

**Expected Output:**

| clean_price |
| --- |
| 1250.5 |
| 4999 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

# Vectorized regex replacement and float casting
df['clean_price'] = (
    df['raw_price']
    .str.replace(r'[^0-9.]', '', regex=True)
    .astype(float)
)

result_df = df[['clean_price']]
```

**Explanation:** `.str.replace(r'[^0-9.]', '', regex=True)` removes everything except digits and decimal points in a single vectorized pass, followed by `.astype(float)`.

</details>

---
### 25. Parse Ambiguous Date Formats with pd.to_datetime in Pandas
**Difficulty:** Medium | **Topic:** Data Cleaning
> **Run & Practice Interactively:** [Parse Ambiguous Date Formats with pd.to_datetime in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-convert-column-to-datetime)

Handle inconsistent date string formats and parse invalid dates safely using errors='coerce'.

**Problem:**
Given a noisy date column with mixed formats and corrupt text like `'2026-01-15'`, `'15/02/2026'`, and `'UNKNOWN'`, parse them into datetime and isolate corrupt records.

**Sample Input (`df`):**

| raw_date |
| --- |
| 2026-01-15 |
| UNKNOWN_DATE |

**Expected Output:**

| parsed_date |
| --- |
| 2026-01-15 00:00:00 |
| NULL |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

# errors='coerce' turns corrupt/unparseable strings into NaT (Not-A-Time)
df['parsed_date'] = pd.to_datetime(df['raw_date'], errors='coerce')

# Isolate corrupt records
corrupt_rows = df[df['parsed_date'].isna()]

result_df = df[['parsed_date']]
```

**Explanation:** `pd.to_datetime(..., errors='coerce')` gracefully converts invalid dates into `pd.NaT` instead of raising exceptions, allowing easy filtering of corrupted rows.

</details>

---
### 26. Categorical Remapping with .map() and .replace() in Pandas
**Difficulty:** Easy | **Topic:** Data Cleaning
> **Run & Practice Interactively:** [Categorical Remapping with .map() and .replace() in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-replace-values-mapping)

Remap categorical codes into full labels using dictionary mappings.

**Problem:**
Given a column `payment_code` with values `['UPI', 'CC', 'DC', 'COD']`, map them to full names `{'UPI': 'Unified Payments', 'CC': 'Credit Card', 'DC': 'Debit Card', 'COD': 'Cash on Delivery'}`.

**Sample Input (`df`):**

| payment_code |
| --- |
| UPI |
| CC |

**Expected Output:**

| payment_name |
| --- |
| Unified Payments |
| Credit Card |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

mapping = {
    'UPI': 'Unified Payments',
    'CC': 'Credit Card',
    'DC': 'Debit Card',
    'COD': 'Cash on Delivery'
}

# .replace() preserves values not found in dictionary
df['payment_name'] = df['payment_code'].replace(mapping)

# .map() turns values not found in dictionary into NaN

result_df = df[['payment_name']]
```

**Explanation:** `.replace(dict)` replaces matching keys while keeping unmapped keys intact. `.map(dict)` maps keys but converts unmapped keys into `NaN`.

</details>

---
### 27. Handle Infinite Values and Division by Zero in Pandas
**Difficulty:** Easy | **Topic:** Data Cleaning
> **Run & Practice Interactively:** [Handle Infinite Values and Division by Zero in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-handle-infinite-values)

Detect and neutralize `np.inf` resulting from zero division before running downstream models.

**Problem:**
When dividing revenue by ad spend where spend is 0, Pandas produces `inf`. Detect all infinite values in the DataFrame and replace them with `NaN`.

**Sample Input (`df`):**

| revenue | ad_spend |
| --- | --- |
| 1000 | 0 |
| 5000 | 1000 |

**Expected Output:**

| roas |
| --- |
| NULL |
| 5 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import numpy as np
import pandas as pd

df['roas'] = df['revenue'] / df['ad_spend']

# Replace inf and -inf with NaN
df['roas'] = df['roas'].replace([np.inf, -np.inf], np.nan)

result_df = df[['roas']]
```

**Explanation:** `np.inf` values are replaced with `np.nan` using `.replace([np.inf, -np.inf], np.nan)`, making them compatible with standard `fillna()` or `dropna()`.

</details>

---
### 28. Winsorize and Cap Outliers with df.clip() in Pandas
**Difficulty:** Medium | **Topic:** Data Cleaning
> **Run & Practice Interactively:** [Winsorize and Cap Outliers with df.clip() in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-clip-outliers-bounds)

Cap extreme outliers at 1st and 99th percentiles using .clip() without dropping rows.

**Problem:**
Given a `delivery_time_min` column with extreme outliers (e.g. 5,000 minutes due to sensor errors), winsorize the data by capping values at the 99th percentile upper bound and 1st percentile lower bound.

**Sample Input (`df`):**

| time_min |
| --- |
| 12 |
| 15 |
| 18 |
| 20 |
| 22 |
| 25 |
| 28 |
| 30 |
| 35 |
| 40 |
| 5000 |

**Expected Output:**

| capped_time_min |
| --- |
| 12.3 |
| 15 |
| 18 |
| 20 |
| 22 |
| 25 |
| 28 |
| 30 |
| 35 |
| 40 |
| 4504 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

lower_bound = df['time_min'].quantile(0.01)
upper_bound = df['time_min'].quantile(0.99)

# Winsorize / Cap between bounds
df['capped_time_min'] = df['time_min'].clip(lower=lower_bound, upper=upper_bound).round(2)

result_df = df[['capped_time_min']]
```

**Explanation:** `.clip(lower, upper)` trims values outside the thresholds to the exact boundary limits, maintaining sample size without dropping rows.

</details>

---
### 29. Extract Structured Features with .str.extract() in Pandas
**Difficulty:** Medium | **Topic:** Data Cleaning
> **Run & Practice Interactively:** [Extract Structured Features with .str.extract() in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-extract-regex-patterns)

Extract dimensions and SKUs from unstructured product titles using named regex capture groups.

**Problem:**
Given a column of product titles like `'Samsung Galaxy S24 - 256GB - Phantom Black'`, extract `storage_gb` (e.g. 256) and `color` into separate columns using regex capture groups.

**Sample Input (`df`):**

| title |
| --- |
| Samsung Galaxy S24 - 256GB - Phantom Black |
| Apple iPhone 15 - 128GB - Blue |

**Expected Output:**

| storage_gb | color |
| --- | --- |
| 256 | Phantom Black |
| 128 | Blue |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

# Named regex capture groups (?P<name>pattern)
pattern = r'(?P<storage_gb>\d+)GB\s*-\s*(?P<color>[\w\s]+)$'

extracted_df = df['title'].str.extract(pattern)
```

**Explanation:** `.str.extract(r'(?P<col1>...)(?P<col2>...)')` evaluates regex capture groups and returns a DataFrame with column headers matching the group names.

</details>

---
### 30. Normalize Inconsistent Boolean Flags in Pandas
**Difficulty:** Easy | **Topic:** Data Cleaning
> **Run & Practice Interactively:** [Normalize Inconsistent Boolean Flags in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-clean-boolean-flags)

Convert mixed representations ('Y', 'Yes', 'True', '1', 'N', 'No', '0') into standard Python booleans.

**Problem:**
Given a column with dirty boolean values like `['yes', 'Y', '1', 'no', 'N', '0', None]`, normalize them into pure `True`, `False`, and `pd.NA` boolean dtypes.

**Sample Input (`df`):**

| subscribed |
| --- |
| YES |
| 0 |
| N |

**Expected Output:**

| clean_subscribed |
| --- |
| true |
| false |
| false |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

bool_map = {
    'yes': True, 'y': True, '1': True, 'true': True,
    'no': False, 'n': False, '0': False, 'false': False
}

df['clean_subscribed'] = (
    df['subscribed']
    .astype(str)
    .str.strip()
    .str.lower()
    .map(bool_map)
    .astype('boolean') # Nullable boolean dtype
)

result_df = df[['clean_subscribed']]
```

**Explanation:** Cleaning the string, mapping against a canonical dictionary, and casting to `'boolean'` supports 3-valued logic (True, False, pd.NA).

</details>

---
### 31. Multiple Named Aggregations with groupby().agg() in Pandas
**Difficulty:** Easy | **Topic:** GroupBy & Pivots | Company Pattern: **Amazon**
> **Run & Practice Interactively:** [Multiple Named Aggregations with groupby().agg() in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-groupby-multiple-aggregations)

Compute mean, sum, count, and unique customers in a single groupby pass with clean column names.

**Problem:**
Given an `orders_df` (department, order_id, customer_id, revenue), write a query to compute: total revenue (`total_rev`), average revenue (`avg_rev`), total orders (`order_count`), and unique customers (`unique_buyers`) per department.

**Sample Input (`df`):**

| department | order_id | customer_id | revenue |
| --- | --- | --- | --- |
| IT | 101 | 1 | 5000 |
| IT | 102 | 2 | 7000 |
| Sales | 103 | 1 | 3000 |

**Expected Output:**

| department | total_rev | avg_rev | order_count | unique_buyers |
| --- | --- | --- | --- | --- |
| IT | 12000 | 6000 | 2 | 2 |
| Sales | 3000 | 3000 | 1 | 1 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

summary_df = df.groupby('department', as_index=False).agg(
    total_rev=('revenue', 'sum'),
    avg_rev=('revenue', 'mean'),
    order_count=('order_id', 'count'),
    unique_buyers=('customer_id', 'nunique')
)
```

**Explanation:** Named aggregation syntax `new_col_name=('source_col', 'agg_func')` creates flat, descriptive column headers directly without ugly multi-level tuples.

</details>

---
### 32. Build Matrix Dashboards with pivot_table in Pandas
**Difficulty:** Medium | **Topic:** GroupBy & Pivots | Company Pattern: **Flipkart**
> **Run & Practice Interactively:** [Build Matrix Dashboards with pivot_table in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-pivot-table-sales-margin)

Pivot transactional data into cross-tabulated revenue matrices with row and column totals using margins=True.

**Problem:**
Given sales records with `region`, `category`, and `sales`, create a pivot table showing total sales across regions (rows) and categories (columns), including Grand Total margins.

**Sample Input (`df`):**

| region | category | sales |
| --- | --- | --- |
| North | Electronics | 1000 |
| North | Fashion | 500 |
| South | Electronics | 1200 |

**Expected Output:**

| region | Electronics | Fashion | All |
| --- | --- | --- | --- |
| North | 1000 | 500 | 1500 |
| South | 1200 | 0 | 1200 |
| All | 2200 | 500 | 2700 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

pivot_df = pd.pivot_table(
    df,
    values='sales',
    index='region',
    columns='category',
    aggfunc='sum',
    fill_value=0,
    margins=True,
    margins_name='All'
).reset_index()
```

**Explanation:** `pd.pivot_table` reshapes the data. `fill_value=0` replaces missing combinations with 0. `margins=True` calculates row and column grand totals.

</details>

---
### 33. Reshape Data from Wide to Long Format with melt() in Pandas
**Difficulty:** Medium | **Topic:** GroupBy & Pivots | Company Pattern: **Google**
> **Run & Practice Interactively:** [Reshape Data from Wide to Long Format with melt() in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-melt-wide-to-long-format)

Unpivot wide spreadsheet tables where month columns exist into tidy long format.

**Problem:**
Given a wide financial budget DataFrame with columns `['department', '2026-01', '2026-02']`, unpivot it into a tidy long DataFrame with columns `['department', 'month', 'budget']`.

**Sample Input (`wide_df`):**

| department | 2026-01 | 2026-02 |
| --- | --- | --- |
| Marketing | 50000 | 60000 |
| Engineering | 120000 | 130000 |

**Expected Output:**

| department | month | budget |
| --- | --- | --- |
| Marketing | 2026-01 | 50000 |
| Marketing | 2026-02 | 60000 |
| Engineering | 2026-01 | 120000 |
| Engineering | 2026-02 | 130000 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

long_df = pd.melt(
    wide_df,
    id_vars=['department'],
    value_vars=['2026-01', '2026-02'],
    var_name='month',
    value_name='budget'
)
```

**Explanation:** `pd.melt()` transforms wide columns into row pairs. `id_vars` specifies columns to retain as identifiers, `var_name` names the unpivoted headers, and `value_name` stores cell values.

</details>

---
### 34. Implement SQL HAVING Logic Using groupby().filter() in Pandas
**Difficulty:** Medium | **Topic:** GroupBy & Pivots
> **Run & Practice Interactively:** [Implement SQL HAVING Logic Using groupby().filter() in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-groupby-filter-having)

Filter out entire groups based on aggregate criteria, retaining raw row records.

**Problem:**
Given an `orders` DataFrame, keep only the rows belonging to customers whose average order value across all their purchases exceeds $500.

**Sample Input (`df`):**

| order_id | customer_id | amount |
| --- | --- | --- |
| 1 | 101 | 800 |
| 2 | 101 | 400 |
| 3 | 102 | 100 |
| 4 | 102 | 200 |

**Expected Output:**

| order_id | customer_id | amount |
| --- | --- | --- |
| 1 | 101 | 800 |
| 2 | 101 | 400 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

# .filter() discards entire groups where the boolean lambda evaluates to False
filtered_df = df.groupby('customer_id').filter(
    lambda group: group['amount'].mean() > 500
)
```

**Explanation:** Unlike `.agg()`, which collapses groups into summary rows, `groupby().filter()` evaluates a predicate on each group and returns the original raw rows of passing groups.

</details>

---
### 35. Contingency Tables with pd.crosstab() in Pandas
**Difficulty:** Easy | **Topic:** GroupBy & Pivots
> **Run & Practice Interactively:** [Contingency Tables with pd.crosstab() in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-crosstab-frequency-matrix)

Compute frequency distributions between two categorical columns with percentage normalization.

**Problem:**
Given customer survey records with `device_type` and `churn_status`, compute a normalized percentage cross-tabulation table showing churn rates by device.

**Sample Input (`df`):**

| device_type | churn_status |
| --- | --- |
| iOS | Retained |
| iOS | Churned |
| Android | Retained |

**Expected Output:**

| device_type | Churned | Retained |
| --- | --- | --- |
| Android | 0 | 1 |
| iOS | 0.5 | 0.5 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

# normalize='index' computes percentages across rows (row totals = 1.0)
ctab = pd.crosstab(
    df['device_type'],
    df['churn_status'],
    normalize='index'
).reset_index()
```

**Explanation:** `pd.crosstab()` calculates contingency frequency tables. `normalize='index'` computes conditional relative frequencies along each row.

</details>

---
### 36. Feature Normalization and Percentage of Group Total with transform()
**Difficulty:** Medium | **Topic:** GroupBy & Pivots | Company Pattern: **Amazon**
> **Run & Practice Interactively:** [Feature Normalization and Percentage of Group Total with transform() on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-groupby-transform-normalization)

Compute each item's percentage contribution to its category total using groupby().transform().

**Problem:**
Given `products` (product_name, category, sales), add a new column `category_sales_share` representing each product's sales divided by the total sales of its category.

**Sample Input (`df`):**

| product_name | category | sales |
| --- | --- | --- |
| iPhone | Phones | 8000 |
| Pixel | Phones | 2000 |
| MacBook | Laptops | 15000 |

**Expected Output:**

| product_name | category | sales | category_sales_share |
| --- | --- | --- | --- |
| iPhone | Phones | 8000 | 0.8 |
| Pixel | Phones | 2000 | 0.2 |
| MacBook | Laptops | 15000 | 1 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

# transform('sum') returns a Series aligned with the original DataFrame index
category_totals = df.groupby('category')['sales'].transform('sum')

df['category_sales_share'] = (df['sales'] / category_totals).round(2)

result_df = df
```

**Explanation:** `transform('sum')` evaluates the group sum but retains the original DataFrame row count and index alignment, avoiding clumsy merge operations.

</details>

---
### 37. Reshape Hierarchical Series with unstack() in Pandas
**Difficulty:** Medium | **Topic:** GroupBy & Pivots
> **Run & Practice Interactively:** [Reshape Hierarchical Series with unstack() in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-unstack-hierarchical-index)

Pivot inner index levels of a MultiIndex Series into columns with unstack().

**Problem:**
Given a multi-index Series resulting from `df.groupby(['year', 'quarter'])['sales'].sum()`, pivot 'quarter' into column headers using `.unstack()`.

**Sample Input (`df`):**

| year | quarter | sales |
| --- | --- | --- |
| 2025 | Q1 | 100 |
| 2025 | Q2 | 150 |
| 2026 | Q1 | 120 |

**Expected Output:**

| year | Q1 | Q2 |
| --- | --- | --- |
| 2025 | 100 | 150 |
| 2026 | 120 | NULL |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

grouped_series = df.groupby(['year', 'quarter'])['sales'].sum()

# unstack() moves the innermost index level to columns
pivoted = grouped_series.unstack(level=-1).reset_index()
```

**Explanation:** `.unstack()` pivots index levels into columns. `level=-1` targets the innermost index ('quarter').

</details>

---
### 38. Flatten Nested List Columns with df.explode() in Pandas
**Difficulty:** Easy | **Topic:** GroupBy & Pivots
> **Run & Practice Interactively:** [Flatten Nested List Columns with df.explode() in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-explode-nested-lists)

Transform cells containing Python lists into individual normalized rows.

**Problem:**
Given an order table where `product_ids` contains a list of items `[101, 102, 103]`, unnest the list so that each product appears on its own row with duplicate order details.

**Sample Input (`df`):**

| order_id | product_ids |
| --- | --- |
| 1 | 101,102 |
| 2 | 103 |

**Expected Output:**

| order_id | product_ids |
| --- | --- |
| 1 | 101 |
| 1 | 102 |
| 2 | 103 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

# explode unrolls lists into rows, replicating all other column data
exploded_df = df.explode('product_ids').reset_index(drop=True)
```

**Explanation:** `.explode('column')` takes elements of an iterable column and creates a separate row for each item while replicating the remaining columns.

</details>

---
### 39. Compute Group-Wise Running Totals with cumsum() in Pandas
**Difficulty:** Medium | **Topic:** GroupBy & Pivots | Company Pattern: **PwC**
> **Run & Practice Interactively:** [Compute Group-Wise Running Totals with cumsum() in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-cumulative-sum-by-group)

Calculate running cumulative sums partitioned by customer ID and sorted by transaction date.

**Problem:**
Given `transactions` (customer_id, txn_date, amount), calculate a running cumulative spend `cumulative_spend` for each customer over time.

**Sample Input (`df`):**

| customer_id | txn_date | amount |
| --- | --- | --- |
| 1 | 2026-01-01 | 100 |
| 1 | 2026-01-05 | 200 |
| 2 | 2026-01-02 | 500 |

**Expected Output:**

| customer_id | txn_date | amount | cumulative_spend |
| --- | --- | --- | --- |
| 1 | 2026-01-01 | 100 | 100 |
| 1 | 2026-01-05 | 200 | 300 |
| 2 | 2026-01-02 | 500 | 500 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

# Sort chronologically first
df = df.sort_values(['customer_id', 'txn_date'])

# Groupby cumsum
df['cumulative_spend'] = df.groupby('customer_id')['amount'].cumsum()

result_df = df
```

**Explanation:** After sorting by `['customer_id', 'txn_date']`, `groupby('customer_id')['amount'].cumsum()` computes progressive cumulative sums per partition.

</details>

---
### 40. Select Top N Records Per Group with nlargest() in Pandas
**Difficulty:** Medium | **Topic:** GroupBy & Pivots | Company Pattern: **Amazon**
> **Run & Practice Interactively:** [Select Top N Records Per Group with nlargest() in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-top-n-per-group-nlargest)

Extract the top N rows per partition using groupby().apply(nlargest) or rank.

**Problem:**
Given an e-commerce catalog, select the top 2 highest-priced products for each `department`.

**Sample Input (`df`):**

| product_id | department | price |
| --- | --- | --- |
| 1 | Tech | 1200 |
| 2 | Tech | 800 |
| 3 | Tech | 400 |
| 4 | Books | 35 |

**Expected Output:**

| department | product_id | price |
| --- | --- | --- |
| Tech | 1 | 1200 |
| Tech | 2 | 800 |
| Books | 4 | 35 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

# Method 1: Using rank (Vectorized & Fast)
df['rank'] = df.groupby('department')['price'].rank(method='first', ascending=False)
top_2_df = df[df['rank'] <= 2].drop(columns='rank')[['department', 'product_id', 'price']]

# Method 2: Using nlargest
# top_2_df = df.groupby('department', group_keys=False).apply(lambda g: g.nlargest(2, 'price'))
```

**Explanation:** Ranking with `groupby('department')['price'].rank(method='first', ascending=False)` allows direct filtering `<= 2` in fast vectorized C-speed.

</details>

---
### 41. Table Joins with pd.merge() and Indicator Auditing in Pandas
**Difficulty:** Easy | **Topic:** Merging & Time Series | Company Pattern: **Amazon**
> **Run & Practice Interactively:** [Table Joins with pd.merge() and Indicator Auditing in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-merge-inner-left-join)

Perform inner, left, and outer joins with pd.merge() and audit matching origins using indicator=True.

**Problem:**
Given `users_df` and `orders_df`, perform a left join on `user_id`. Use `indicator=True` to find users who have never placed an order.

**Sample Input (`users & orders`):**

| user_id | name | order_id |
| --- | --- | --- |
| 1 | Aarav | 901 |
| 2 | Bhavna | NULL |

**Expected Output:**

| user_id | name | _merge |
| --- | --- | --- |
| 2 | Bhavna | left_only |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

# Left join with indicator column
merged = pd.merge(users_df, orders_df, on='user_id', how='left', indicator=True)

# Unmatched records have _merge == 'left_only'
unplaced_users = merged[merged['_merge'] == 'left_only'][['user_id', 'name', '_merge']]
```

**Explanation:** `indicator=True` adds a categorical column `_merge` containing `'both'`, `'left_only'`, or `'right_only'`, simplifying anti-join filtering.

</details>

---
### 42. Fuzzy Time Series Matching with merge_asof() in Pandas
**Difficulty:** Hard | **Topic:** Merging & Time Series | Company Pattern: **Google**
> **Run & Practice Interactively:** [Fuzzy Time Series Matching with merge_asof() in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-merge-asof-nearest-timestamp)

Match transactional records to the closest prior timestamp in an asynchronous market price stream.

**Problem:**
Given `trades` (trade_time, ticker, shares) and `quotes` (quote_time, ticker, bid_price), match each trade to the most recent quote available on or before the trade time using `pd.merge_asof()`.

**Sample Input (`trades & quotes`):**

| trade_time | ticker | shares | quote_time | bid_price |
| --- | --- | --- | --- | --- |
| 2026-01-01 09:30:05 | AAPL | 100 | 2026-01-01 09:30:00 | 150 |
| 2026-01-01 09:31:00 | AAPL | 50 | 2026-01-01 09:30:30 | 150.25 |
| 2026-01-01 09:30:10 | MSFT | 30 | 2026-01-01 09:30:05 | 300 |

**Expected Output:**

| trade_time | ticker | shares | quote_time | bid_price |
| --- | --- | --- | --- | --- |
| 2026-01-01 09:30:05 | AAPL | 100 | 2026-01-01 09:30:00 | 150 |
| 2026-01-01 09:30:10 | MSFT | 30 | 2026-01-01 09:30:05 | 300 |
| 2026-01-01 09:31:00 | AAPL | 50 | 2026-01-01 09:30:30 | 150.25 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

trades['trade_time'] = pd.to_datetime(trades['trade_time'])
quotes['quote_time'] = pd.to_datetime(quotes['quote_time'])

# Both DataFrames must be sorted by the merge key
trades = trades.sort_values('trade_time')
quotes = quotes.sort_values('quote_time')

matched = pd.merge_asof(
    trades,
    quotes,
    left_on='trade_time',
    right_on='quote_time',
    by='ticker',
    direction='backward'
)
```

**Explanation:** `pd.merge_asof()` performs an approximate timestamp match, selecting the nearest row where `quote_time <= trade_time` (`direction='backward'`).

</details>

---
### 43. Calculate Rolling 30-Day Moving Averages in Pandas
**Difficulty:** Medium | **Topic:** Merging & Time Series | Company Pattern: **Flipkart**
> **Run & Practice Interactively:** [Calculate Rolling 30-Day Moving Averages in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-rolling-30-day-moving-average)

Compute rolling 30-day moving average and standard deviation on daily sales data.

**Problem:**
Given a daily sales DataFrame with a DatetimeIndex and `revenue`, compute a 30-day rolling mean `rolling_mean_30d` and rolling standard deviation `rolling_std_30d`.

**Sample Input (`df`):**

| date | revenue |
| --- | --- |
| 2026-01-01 | 10000 |
| 2026-01-02 | 12000 |
| 2026-01-03 | 11000 |
| 2026-01-04 | 13000 |
| 2026-01-05 | 9500 |
| 2026-01-06 | 10500 |
| 2026-01-07 | 11500 |
| 2026-01-08 | 12500 |
| 2026-01-09 | 10800 |
| 2026-01-10 | 11200 |

**Expected Output:**

| date | revenue | rolling_mean_30d | rolling_std_30d |
| --- | --- | --- | --- |
| 2026-01-01 | 10000 | NULL | NULL |
| 2026-01-02 | 12000 | NULL | NULL |
| 2026-01-03 | 11000 | NULL | NULL |
| 2026-01-04 | 13000 | NULL | NULL |
| 2026-01-05 | 9500 | NULL | NULL |
| 2026-01-06 | 10500 | NULL | NULL |
| 2026-01-07 | 11500 | 11071.43 | 1205.15 |
| 2026-01-08 | 12500 | 11250 | 1224.74 |
| 2026-01-09 | 10800 | 11200 | 1155.42 |
| 2026-01-10 | 11200 | 11200 | 1089.34 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

df['date'] = pd.to_datetime(df['date'])
df = df.set_index('date').sort_index()

# Rolling 30-day window calculation
df['rolling_mean_30d'] = df['revenue'].rolling(window=30, min_periods=7).mean().round(2)
df['rolling_std_30d'] = df['revenue'].rolling(window=30, min_periods=7).std().round(2)

result_df = df.reset_index()
result_df['date'] = result_df['date'].dt.strftime('%Y-%m-%d')
```

**Explanation:** `.rolling(window=30, min_periods=7)` computes trailing statistics. `min_periods=7` allows generating outputs once at least 7 days of historical data exist instead of producing 29 NaNs.

</details>

---
### 44. Calculate Month-over-Month Growth with pct_change() in Pandas
**Difficulty:** Easy | **Topic:** Merging & Time Series | Company Pattern: **PwC**
> **Run & Practice Interactively:** [Calculate Month-over-Month Growth with pct_change() in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-calculate-mom-growth)

Compute percentage changes between consecutive periods using .pct_change().

**Problem:**
Given monthly revenue records, calculate Month-over-Month (MoM) revenue percentage change `mom_growth_pct` rounded to 2 decimal places.

**Sample Input (`df`):**

| month | revenue |
| --- | --- |
| 2026-01 | 100000 |
| 2026-02 | 125000 |
| 2026-03 | 118750 |

**Expected Output:**

| month | revenue | mom_growth_pct |
| --- | --- | --- |
| 2026-01 | 100000 | NULL |
| 2026-02 | 125000 | 25 |
| 2026-03 | 118750 | -5 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

df = df.sort_values('month')

# Calculate percentage growth and convert to readable percentage
df['mom_growth_pct'] = (df['revenue'].pct_change() * 100).round(2)

result_df = df
```

**Explanation:** `.pct_change()` computes `(current - previous) / previous` in a vectorized pass, leaving the first row as `NaN`.

</details>

---
### 45. Detect Outliers Using Interquartile Range (IQR) in Pandas
**Difficulty:** Medium | **Topic:** Merging & Time Series | Company Pattern: **Google**
> **Run & Practice Interactively:** [Detect Outliers Using Interquartile Range (IQR) in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-detect-outliers-iqr)

Filter statistical anomalies outside [Q1 - 1.5*IQR, Q3 + 1.5*IQR] using quantile calculations.

**Problem:**
Write a function that calculates the Interquartile Range (IQR) of a numeric column and returns all rows flagged as statistical outliers.

**Sample Input (`amounts`):**

| amount |
| --- |
| 10 |
| 12 |
| 14 |
| 15 |
| 16 |
| 18 |
| 20 |
| 150 |

**Expected Output:**

| outlier_amount |
| --- |
| 150 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

def find_iqr_outliers(df: pd.DataFrame) -> pd.DataFrame:
    column = 'amount'
    q1 = df[column].quantile(0.25)
    q3 = df[column].quantile(0.75)
    iqr = q3 - q1

    lower_fence = q1 - (1.5 * iqr)
    upper_fence = q3 + (1.5 * iqr)

    outliers = df[(df[column] < lower_fence) | (df[column] > upper_fence)]
    return outliers.rename(columns={column: f'outlier_{column}'})
```

**Explanation:** The Tukey IQR rule defines non-outliers as values within 1.5 times the IQR distance from Q1 and Q3. Values beyond these fences are flagged as statistical anomalies.

</details>

---
### 46. Ranking Methods in Pandas: min, max, first, dense
**Difficulty:** Medium | **Topic:** Merging & Time Series | Company Pattern: **Amazon**
> **Run & Practice Interactively:** [Ranking Methods in Pandas: min, max, first, dense on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-rank-dense-rank-methods)

Contrast the ranking behaviors of `method='dense'`, `'min'`, `'max'`, and `'first'` in Pandas.

**Problem:**
Given duplicate salary values, compute rankings using `method='dense'` and `method='min'`. Explain how each handles ties.

**Sample Input (`df`):**

| name | salary |
| --- | --- |
| Aarav | 100 |
| Bhavna | 90 |
| Chirag | 90 |
| Divya | 80 |

**Expected Output:**

| name | salary | rank_dense | rank_min |
| --- | --- | --- | --- |
| Aarav | 100 | 1 | 1 |
| Bhavna | 90 | 2 | 2 |
| Chirag | 90 | 2 | 2 |
| Divya | 80 | 3 | 4 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

df['rank_dense'] = df['salary'].rank(method='dense', ascending=False).astype(int)
df['rank_min'] = df['salary'].rank(method='min', ascending=False).astype(int)

result_df = df
```

**Explanation:** `method='dense'` behaves like SQL DENSE_RANK (ties get same rank, next rank is +1: 1, 2, 2, 3). `method='min'` behaves like SQL RANK (ties get same rank, but next rank is skipped: 1, 2, 2, 4).

</details>

---
### 47. Downsample and Aggregate Time Series with resample() in Pandas
**Difficulty:** Medium | **Topic:** Merging & Time Series
> **Run & Practice Interactively:** [Downsample and Aggregate Time Series with resample() in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-resample-monthly-frequency)

Aggregate minute or daily timestamps into monthly financial totals using .resample('ME').

**Problem:**
Given a high-frequency transaction log indexed by Datetime, downsample the data into calendar month-end buckets ('ME') and compute total monthly revenue and transaction count.

**Sample Input (`df`):**

| timestamp | amount |
| --- | --- |
| 2026-01-05 10:00:00 | 500 |
| 2026-01-20 14:00:00 | 750 |
| 2026-02-02 09:00:00 | 1200 |

**Expected Output:**

| timestamp | total_revenue | txn_count |
| --- | --- | --- |
| 2026-01-31 00:00:00 | 1250 | 2 |
| 2026-02-28 00:00:00 | 1200 | 1 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

# Set timestamp as DatetimeIndex
df['timestamp'] = pd.to_datetime(df['timestamp'])
df = df.set_index('timestamp')

# Resample to Month End ('ME' in pandas 2.2+)
monthly_df = df.resample('ME').agg(
    total_revenue=('amount', 'sum'),
    txn_count=('amount', 'count')
).reset_index()
```

**Explanation:** `.resample('ME')` creates time-based bins (like SQL `DATE_TRUNC`) on a DatetimeIndex and applies custom aggregations.

</details>

---
### 48. Implement SQL LAG and LEAD with .shift() in Pandas
**Difficulty:** Easy | **Topic:** Merging & Time Series | Company Pattern: **Flipkart**
> **Run & Practice Interactively:** [Implement SQL LAG and LEAD with .shift() in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-shift-lag-lead-deltas)

Shift column values forward or backward by N rows to calculate sequential differences.

**Problem:**
Given user page visits with timestamps, calculate the time elapsed since the previous visit for each user.

**Sample Input (`df`):**

| user_id | visit_time |
| --- | --- |
| 101 | 2026-03-01 10:00:00 |
| 101 | 2026-03-01 10:25:00 |
| 102 | 2026-03-01 11:00:00 |

**Expected Output:**

| user_id | visit_time | elapsed_min |
| --- | --- | --- |
| 101 | 2026-03-01 10:00:00 | NULL |
| 101 | 2026-03-01 10:25:00 | 25 |
| 102 | 2026-03-01 11:00:00 | NULL |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

df['visit_time'] = pd.to_datetime(df['visit_time'])
df = df.sort_values(['user_id', 'visit_time'])

# Shift 1 row down within user group (equivalent to SQL LAG)
df['prev_visit'] = df.groupby('user_id')['visit_time'].shift(1)

df['elapsed_min'] = (df['visit_time'] - df['prev_visit']).dt.total_seconds() / 60.0

result_df = df[['user_id', 'visit_time', 'elapsed_min']]
result_df['visit_time'] = result_df['visit_time'].dt.strftime('%Y-%m-%d %H:%M:%S')
```

**Explanation:** `shift(1)` moves values down by 1 row within each user partition (LAG). `shift(-1)` moves values up by 1 row (LEAD).

</details>

---
### 49. Calculate Monthly Churn and Retention Cohorts in Pandas
**Difficulty:** Hard | **Topic:** Merging & Time Series | Company Pattern: **Google**
> **Run & Practice Interactively:** [Calculate Monthly Churn and Retention Cohorts in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-compute-churn-rate-cohort)

Compute monthly user churn rates: (users active in month M who did not return in M+1) / total active users in month M.

**Problem:**
Given `active_users` (user_id, activity_month), write a function to calculate the churn rate percentage for each month.

**Sample Input (`activity`):**

| user_id | month |
| --- | --- |
| 1 | 2026-01 |
| 2 | 2026-01 |
| 1 | 2026-02 |

**Expected Output:**

| month | churn_rate_pct |
| --- | --- |
| 2026-01 | 50 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import pandas as pd

def calculate_monthly_churn(df: pd.DataFrame) -> pd.DataFrame:
    df['date'] = pd.to_datetime(df['month'])
    
    # Self-merge to check if user returned in next month (date + 1 month)
    df_next = df.copy()
    df_next['prev_month'] = df_next['date'] - pd.DateOffset(months=1)
    
    merged = pd.merge(
        df,
        df_next[['user_id', 'prev_month']],
        left_on=['user_id', 'date'],
        right_on=['user_id', 'prev_month'],
        how='left'
    )
    
    # Churned users have null prev_month in the next month's records
    churn_summary = merged.groupby('month').agg(
        total_users=('user_id', 'nunique'),
        retained_users=('prev_month', 'count')
    ).reset_index()
    
    churn_summary['churn_rate_pct'] = (
        (churn_summary['total_users'] - churn_summary['retained_users']) 
        / churn_summary['total_users'] * 100
    ).round(2)
    
    return churn_summary
```

**Explanation:** Offsetting dates by 1 month and performing a left join identifies which users failed to return in the subsequent period.

</details>

---
### 50. Multi-Condition Vectorization with np.select() in Pandas
**Difficulty:** Medium | **Topic:** Merging & Time Series | Company Pattern: **Amazon**
> **Run & Practice Interactively:** [Multi-Condition Vectorization with np.select() in Pandas on CrackNonTech](https://www.cracknontech.com/interview-questions/python-top-50/python-pandas-vectorized-custom-conditions)

Implement complex multi-branch conditional logic vectorially using np.select() instead of nested np.where().

**Problem:**
Given customer tenure in months and spend, categorize customers into: 'VIP' (spend > 100k), 'Loyal' (tenure > 24), 'New High Growth' (spend > 25k and tenure <= 6), and 'Standard' otherwise.

**Sample Input (`df`):**

| name | spend | tenure |
| --- | --- | --- |
| Aarav | 120000 | 12 |
| Bhavna | 15000 | 36 |
| Chirag | 30000 | 3 |
| Divya | 10000 | 10 |

**Expected Output:**

| name | segment |
| --- | --- |
| Aarav | VIP |
| Bhavna | Loyal |
| Chirag | New High Growth |
| Divya | Standard |

<details>
<summary>View Optimal Solution & Explanation</summary>

```python
import numpy as np
import pandas as pd

conditions = [
    df['spend'] > 100000,
    df['tenure'] > 24,
    (df['spend'] > 25000) & (df['tenure'] <= 6)
]

choices = ['VIP', 'Loyal', 'New High Growth']

# np.select evaluates conditions in order, defaulting to 'Standard'
df['segment'] = np.select(conditions, choices, default='Standard')

result_df = df[['name', 'segment']]
```

**Explanation:** `np.select(conditions, choices, default=...)` is the vectorized Python equivalent of SQL `CASE WHEN`. It executes at compiled C speed without nested loops.

</details>

---
