# Python & pandas – Learning Repository

Exercises and projects from my Python and pandas learning path, applying to real datasets the data transformation logic I already use in Power BI / Power Query.

Every exercise ends with a **validation step**: totals, row counts and shapes are always reconciled before and after each transformation.

---

## 🗺️ Contents

| # | Topic | Highlights |
|---|---|---|
| E01 | 🐍 Python fundamentals | loops, functions, dictionaries, filtering |
| E02 | 🪤 pandas pitfalls | copies vs originals, nulls, text cleaning, masks |
| E03 | 📋 DataFrames: first steps | inspecting, selecting, duplicates, `drop` |
| E04 | 🚢 DataFrames: first look at real data | profiling the Titanic dataset |
| E05 | 🎯 `loc`, `iloc` and filtering | masks with `&` and `\|`, `isin`, `between` |
| E06 | 🔃 Sorting and new columns | multi-column sort, calculated columns, `rename`, safe saving |
| E07 | 📊 Aggregations | `groupby`, named `agg`, reconciliation |
| E08 | 🔗 Joins | `left` vs `inner`, `indicator`, duplicate keys, `validate` |
| E09 | 🧱 Concatenation | splitting and recombining monthly files |
| E10 | ☕ **Project 1: Coffee Shop Sales Report** | `groupby`, `merge`, business grouping, reconciliation |
| E11 | 🕳️ Missing values | null profiling, column-by-column decisions, `interpolate()` |
| E12 | 🔤 Data types | dates, decimal commas, categories, silent vs visible errors |
| E13 | 🔄 Reshaping | `melt`, `pivot_table`, `margins`, `.equals()` |
| E14 | ⚡ `apply` vs vectorisation | performance comparison on 200,000 rows |
| E15 | 📈 Time series | `resample`, `rolling`, `pct_change`, `shift` |
| E16 | 🏠 **Project 2: Airbnb Lisbon EDA** | cleaning, `groupby`, correlation, reviews over time |
| E17 | 🗄️ SQLite + pandas | `to_sql`, `read_sql`, `SELECT` / `GROUP BY` / `HAVING` |
| E18 | 🔌 `sqlalchemy` without ORM | `create_engine`, `replace` vs `append`, parameterised queries |
| E19 | 🌐 First API request | `requests`, `status_code`, JSON structure |
| E20 | 🧹 API to clean DataFrame | `json_normalize`, error handling, `timeout` |

---

## 🐍 E01 – Python fundamentals

Python fundamentals, in the notebook `exercicios.ipynb`.

> This notebook corresponds to **E01** in the course numbering.

| # | Exercise |
|---|---|
| 1 | `for` loop over a list |
| 2 | Function that adds two numbers |
| 3 | Dictionary with name and age |
| 4 | Average of a list |
| 5 | Filter values above 100 |
| 6 | Count words in a sentence |
| 7 | Sum values in a list of dictionaries |
| 8 | Sum values per customer |
| 9 | Apply VAT to a list of prices |
| 10 | Filter rows in a list of dictionaries (equivalent to *Filter rows* in Power Query) |

---

## 🧩 E02–E06 – pandas foundations

| # | Topic | What I practised | Key takeaway |
|---|---|---|---|
| **E02** | 🪤 pandas pitfalls | Sorting a Series, filling nulls, cleaning text (`str.strip()`, `str.title()`), boolean masks, converting to `int` | Most operations **return a new object** and leave the original unchanged. A **mask** is a column of `True`/`False`; applying it returns only the matching rows. `astype(int)` fails while there are `NaN`s, so nulls must be handled first |
| **E03** | 📋 DataFrames: first steps | `head`, `tail`, `sample`, `shape`, `dtypes`, `info`, `describe`, selecting one or several columns, `duplicated`, `drop_duplicates`, `drop` | Selecting one column returns a **Series**; a list of columns returns a **DataFrame**. A small dataset (8 students) with a duplicated row and a typo (`Match` instead of `Math`) |
| **E04** | 🚢 First look at real data | Profiling the **Titanic** dataset (891 rows × 15 columns) with `info()` | Identified columns with nulls (`age`, `deck`, `embarked`, `embark_town`), columns with questionable types (e.g. `survived` and `alive` could be boolean), and redundant columns (`who`, `adult_male`, `alive`) |
| **E05** | 🎯 `loc`, `iloc` and filtering | Selecting by label (`loc`) and by position (`iloc`), combining conditions with `&` and `\|`, `isin`, `between`, `query` | `loc` **includes** the last label, `iloc` does not. Results: 53 passengers paid more than 100; 233 women survived; 216 were in 1st class or paid more than 100; 245 embarked in Cherbourg or Queenstown; 245 were aged 20–30 |
| **E06** | 🔃 Sorting and new columns | Sorting by two columns with different directions, calculated columns (`family_size`, `fare_level` with `np.where`), `rename`, `drop`, saving to a **new** CSV | The original file is never overwritten: the clean file (891 × 14) is saved separately, and the original (891 × 15) is re-read to confirm it is unchanged |

---

## 📊 E07 – Aggregations

Revenue analysis on the Coffee Shop dataset (149,116 transactions), preparing the ground for Project 1.

- `groupby` by one and two columns, turning the **multi-index into a regular table** with `reset_index()`
- **Named aggregations** in a single `agg` call: total, average, number of transactions and maximum per category
- Top 3 categories by revenue: Coffee (269,952.45), Tea (196,405.95), Bakery (82,315.64)

**Validation:**
- The sum of revenue by store equals the total revenue (**698,812.33**), compared with `np.isclose` to handle floating-point noise (`698812.3300000001`)
- The sum of transactions per category equals the number of rows (**149,116**)

---

## 🔗 E08 – Joins

Splitting the Coffee Shop table into a **fact table and two dimensions**, then joining them back, the same logic as a star schema.

| Table | Rows |
|---|---|
| `transactions_slim` (keys + transaction columns) | 149,116 |
| `stores` | 3 |
| `products` | 80 |

### What happens to the number of rows

| Scenario | Rows | Why |
|---|---|---|
| `left` join with complete dimensions | **149,116** | every transaction finds its store and product ✅ |
| `inner` join, with 5 products removed from the dimension | **135,539** | **13,577 transactions silently disappear** |
| `left` join, with 5 products removed | **149,116** | rows are kept, with `NaN` in the descriptive columns |
| `left` join with a **duplicated product** in the dimension | **152,067** | the duplicated key **multiplies** its 2,951 transactions |
| Same join with `validate="many_to_one"` | ❌ `MergeError` | the duplicate is caught before the join runs |

`indicator=True` adds a `_merge` column that shows which rows found a match (`both`) and which did not (`left_only`), and identified the 5 missing products: `32, 57, 59, 22, 77`.

---

## 🧱 E09 – Concatenation

Simulating a common real-world scenario: **the same data split across several files**.

1. Split the Coffee Shop transactions into **3 monthly files** (January to March 2023), first one by one and then with a `for` loop and f-strings (`transactions_2023_{month:02d}.csv`)
2. Read all files in a folder with `os.listdir` (sorted, since the order is not guaranteed), adding a `source_file` column for traceability
3. Combined them with `pd.concat`, comparing the index with and without `ignore_index=True`

**Validation:**

| File | Rows |
|---|---|
| January | 17,314 |
| February | 16,359 |
| March | 21,229 |
| **Combined** | **54,902** ✅ |

- The number of rows of the combined table equals the sum of the 3 files, checked with code
- `value_counts()` of `source_file` matches each file
- The columns are the original ones plus `source_file`

> **`concat` vs `merge`:** `concat` stacks tables with the same structure **vertically** (the same data split in several files); `merge` adds columns **horizontally** through a key (different data about the same entities, such as transactions and products).

---

# ☕ E10 – Project 1: Coffee Shop Sales Report in pandas

Sales analysis of a coffee shop chain with 3 stores in New York, built in **pandas**.

## 🎯 Objective

Answer key business questions (revenue by store, by category, over time, and top products) using pandas, and validate that every aggregation reconciles with the total revenue.

## 📦 Dataset

**Coffee Shop Sales**: public dataset from Maven Analytics ([link to the dataset](https://mavenanalytics.io/data-playground/coffee-shop-sales)).

| | |
|---|---|
| Period | January – June 2023 |
| Transactions | 149,116 |
| Stores | 3 (Hell's Kitchen, Astoria, Lower Manhattan) |
| Product categories | 9 |

## 📊 Key results

### Revenue by store

**Total revenue: 698,812.33**

| Store | Revenue |
|---|---|
| Hell's Kitchen | 236,511.17 |
| Astoria | 232,243.91 |
| Lower Manhattan | 230,057.25 |

The three stores perform very similarly: the gap between the first and the last is only about **2.8%**.

### Revenue by category

| Category | Revenue | Share |
|---|---|---|
| Coffee | 269,952.45 | ~39% |
| Tea | 196,405.95 | ~28% |
| Bakery | 82,315.64 | ~12% |

### Monthly trend

Revenue drops from January (81,677.74) to February (76,145.19), then **grows every month** up to 166,485.88 in June, **more than double** January's revenue.

### Top products

| Product | Revenue |
|---|---|
| Sustainably Grown Organic Lg | 21,151.75 |
| Dark chocolate Lg | 21,006.00 |
| Latte Rg | 19,112.25 |

## 🔀 Drinks / Food grouping

To group the 9 categories into two higher-level groups, I created an **auxiliary mapping table** and joined it to the transactions with `merge`, validated with `validate="many_to_one"` to guarantee that each category maps to exactly one group.

| Group | Categories |
|---|---|
| **Drinks** | Coffee, Tea, Drinking Chocolate, Loose Tea, Branded |
| **Food** | Bakery, Flavours, Coffee beans, Packaged Chocolate |

> This grouping is my own business choice. For example, *Branded* is merchandising and was placed in Drinks for simplicity. Totals per group depend on this criterion.

## ✅ Validation

- Revenue totals **by store, by category and by group** all reconcile with the total revenue (**698,812.33**)
- The `merge` did **not change the number of rows** (149,116 before and after)
- `validate="many_to_one"` in the `merge` ensures the mapping table has no duplicate categories

## ▶️ How to reproduce

The dataset is not included in the repository.

1. Download it from the [Maven Analytics link](https://mavenanalytics.io/data-playground/coffee-shop-sales)
2. Save it as `data/coffeeshoptransactions.csv`
3. Run the notebook `e10_workingwithcoffeesales.ipynb`
4. The 3 output CSV files are saved in `data/output/`

---

# 🕳️ E11 – Missing values

How to profile null values and decide, **column by column and based on what each column means**, whether to drop, fill or keep them.

## 📦 Data

| File | Shape | Content |
|---|---|---|
| `orders_dirty.csv` | 905 × 11 | Customer orders with quality issues |
| `daily_sales.csv` | 182 × 2 | Daily units sold (time series) |

## 🔍 Profiling

5 fully duplicated rows were removed (905 → **900 rows**). Null values per column:

| Column | Nulls | % |
|---|---|---|
| `email` | 54 | 6% |
| `city` | 27 | 3% |
| `quantity` | 36 | 4% |
| `discount_pct` | 360 | 40% |
| `satisfaction` | 198 | 22% |
| `coupon_code` | 828 | 92% |

## 🧭 Decisions

| Column | Decision | Reason |
|---|---|---|
| `email` | keep as is | Only used for marketing; customers may choose not to share it |
| `city` | fill with `"Unknown"` | Delivery city not known, but the order is valid |
| `quantity` | keep as is | Business-critical value; filling it with an average would invent data |
| `discount_pct` | fill with `0` | An empty cell means the order had no discount |
| `satisfaction` | keep as is | Not every customer answers the survey; an average would bias the results |
| `coupon_code` | fill with `"none"` | Most orders did not use a coupon |

**No rows were dropped**, to avoid losing valid orders.

## 📈 Time series: filling gaps

`daily_sales` had **9 missing days**. Since each day should be close to the previous and the next one, gaps were filled with `interpolate()` in a **new column** (`units_filled`), keeping the original intact.

Three methods compared on 2024-01-26 (neighbours: 219 and 199):

| Method | Value | Comment |
|---|---|---|
| `interpolate()` | 209.0 | ✅ follows the trend |
| `fillna(mean)` | 272.4 | far from the neighbours |
| `fillna(0)` | 0.0 | ❌ most misleading: looks like a day without sales |

## ✅ Validation

- Nulls and shape re-checked after each decision (still 900 rows)
- Output saved to `data/output/orders_clean_nulls.csv` and re-read to confirm the shape

---

# 🔤 E12 – Data types

How wrong data types create **silent errors** (wrong results without any warning) and **visible errors**, and how to fix them.

## 📅 Dates stored as text

| | Result |
|---|---|
| **Before**: `order_date.max()` on a text column | `'sem data'` (text is sorted alphabetically, so the "maximum" is not a date) |
| `pd.to_datetime(..., format="%d/%m/%Y")` | `ValueError`: day 31 is out of range for February |
| **After**: `pd.to_datetime(..., errors="coerce")` | real dates from **2024-01-01** to **2024-06-30**, plus **6 invalid dates** (`NaT`) |

The 6 invalid dates came from values such as `31/02/2024`, `32/01/2024`, `00/00/0000`, `n/d`, `99/99/9999` and `sem data`.

## 💶 Numbers with decimal commas

| | Result |
|---|---|
| **Before**: `amount.sum()` on a text column | no error, but all values **concatenated as text** (`'57,46119,81...'`) |
| **After**: `.str.replace(",", ".").astype(float)` | **48,063.23** |

## 🧮 Reconciliation: where did 257.77 go?

Revenue by month added up to **257.77 less** than the total. That is exactly the amount of the 6 orders with invalid dates: **`groupby` silently drops rows where the grouping key is null**. A reconciliation check is what made this visible.

## 🏷️ Categories

`status` converted to `category` (725 delivered, 107 returned, 68 cancelled). Memory usage dropped from **52,515 to 8,381 bytes** (around 6x less).

## 💾 Saving and reloading

CSV files **do not store data types**: when re-read, dates and categories come back as text. `parse_dates` restores the date column as `datetime64`.

---

# 🔄 E13 – Reshaping: `melt` and `pivot_table`

Going from a **wide** table (one column per month) to a **long** table and back, the pandas equivalent of *Unpivot* and *Pivot* in Power Query.

## 📦 Data

`sales_wide.csv`: **20 rows** (region × product) × 6 month columns (Jan–Jun). Total sales: **12,659**.

## Steps

| Step | Operation | Shape | Check |
|---|---|---|---|
| Wide → long | `melt(id_vars=["region", "product"])` | 20 × 8 → **120 × 4** | total still 12,659 ✅ |
| Aggregate | `groupby` by month and by region | | totals match the expected values ✅ |
| Long → wide | `pivot_table(..., aggfunc="sum")` | **20 × 6** | |
| Compare | `wide.equals(wide_again)` | | ❌ `False` at first |
| Fix | `sort_values` + `reset_index(drop=True)` | | ✅ `True` |
| Totals | `pivot_table(..., margins=True)` | **21 × 7** | grand total 12,659 ✅ |

**Results:**

| Month | Jan | Feb | Mar | Apr | May | Jun |
|---|---|---|---|---|---|---|
| Sales | 1,932 | 2,177 | 1,794 | 2,384 | 2,209 | 2,163 |

| Region | East | North | South | West |
|---|---|---|---|---|
| Sales | 2,884 | 2,827 | 3,352 | 3,596 |

> **Why was `.equals()` False at first?** `pivot_table` sorts rows and columns alphabetically, so the values were the same but in a different order. Sorting both tables the same way (and fixing the column order and the `columns.name`) made them identical.

---

# ⚡ E14 – `apply` vs vectorisation

The same business rule written in two ways, on **200,000 rows**, comparing speed and checking that both give the same result.

## 📏 Discount rule

| Condition | Discount |
|---|---|
| `business` customer and quantity ≥ 5 | 10% |
| `retail` customer and quantity ≥ 10 | 5% |
| all other cases | 0% |

## ⏱️ Comparison

| Approach | How | Time |
|---|---|---|
| `apply` | function with `if` / `return`, applied row by row (`axis=1`) | **472 ms** |
| Vectorised | boolean masks + `.loc[mask, col] = value` | **18.7 ms** |

**The vectorised version was about 25x faster**, and the difference grows with the size of the table.

## ✅ Validation

- `np.allclose(discount_apply, discount_vec)` → **True** (both approaches give the same result)
- Discount counts: 58,908 rows with 10%, 47,873 with 5%, 93,219 without discount
- Gross revenue: **49,644,682.71** · Net revenue (after discounts): **46,890,258.16**

| Category | Net revenue |
|---|---|
| Office | 11,771,346.93 |
| Tech | 11,749,899.68 |
| Writing | 11,704,976.06 |
| Paper | 11,664,035.49 |

## 💭 When to use each

- **Vectorised:** whenever the rule can be written as calculations or masks, especially on large tables.
- **`apply`:** complex logic that doesn't fit a mask (several steps, text processing, calling an external function), or small tables where the difference doesn't matter.
- **Several conditions at once:** `np.select` handles multiple conditions and values in a single vectorised step.

---

# 📈 E15 – Time series

Monthly aggregation, moving averages and period-over-period comparisons on a daily revenue series (synthetic data).

## 📦 Data

`daily_revenue.csv`: **1,096 daily rows** (2023-01-01 to 2025-12-31). Total revenue: **1,400,959.20**.

## Steps

| Step | Operation | Check |
|---|---|---|
| Prepare | `to_datetime` + `set_index`, `index.is_monotonic_increasing` | index is `datetime64`, dates in ascending order ✅ |
| Monthly | `resample("MS").sum()` | **36 months**; total still 1,400,959.20 ✅ |
| By hand | `daily.loc["2023-01"]` | 31 days, 21,445.93, equals the first month ✅ |
| Moving average | `rolling(3).mean()` | first 2 months are `NaN`; March 2023 = 22,887.52 ✅ |
| Month over month | `pct_change()` | 1 `NaN` |
| Year over year | `pct_change(12)` | 12 `NaN`s (no 2022 to compare) |
| Report | `assign` → one table with revenue, `rolling_3m`, `mom_pct`, `yoy_pct` | 36 × 4 |

## 📊 Key results

| | Value |
|---|---|
| Annual revenue 2023 / 2024 / 2025 | 388,672.52 / 468,128.18 / 544,158.50 |
| Annual growth 2024 / 2025 | **+20.4%** / **+16.2%** |
| Best month | July 2025 (55,881.81) |
| Worst month | February 2023 (20,954.74) |
| December vs November | about **+35% to +38%** every year |
| January vs December | about **−33%** (2024 and 2025) |

## 💡 Conclusions

1. **Growth is slowing:** revenue is always above the same month of the previous year, but the pace drops from +20.4% (2024) to +16.2% (2025).
2. **Seasonality:** revenue rises from March to July, falls from August to November, and jumps in December (likely Christmas).
3. **The December peak is not a new level:** January falls about 33% from December, so it is a seasonal peak, not a lasting increase.

> **Pitfall:** in this pandas version `resample("M")` raises a `ValueError`; use `"MS"` (month start) or `"ME"` (month end). Monthly labels with `"MS"` are the first day of the month.

---

# 🏠 E16 – Project 2: Airbnb Lisbon EDA

Exploratory analysis of the Airbnb market in the Lisbon area, from cleaning to conclusions.

## 🎯 Question

How do prices, ratings and supply vary across room types and municipalities, and how did reviews evolve over time?

## 📦 Dataset

**Inside Airbnb, Lisbon** ([insideairbnb.com/get-the-data](https://insideairbnb.com/get-the-data/)), scrape of September 2022.

| File | Rows |
|---|---|
| `listings.csv` | 19,651 listings (12 of 75 columns used) |
| `reviews.csv` | 1,074,244 reviews (only the date column used) |

## 📊 Key results

- **Price depends on room type:** median 115 for an entire home, 57 for a private room, 27 for a shared room.
- **Supply is concentrated:** the municipality of Lisbon has 13,629 of the 19,651 listings (~69%).
- **The mean misleads:** mean price 142.8 vs median 100, pulled up by extreme values (maximum 22,000).
- **Price and rating are not linearly related:** correlation of 0.02 across 17,717 rated listings.
- **Multi-listing hosts dominate:** 72.9% of listings belong to hosts with more than one listing.
- **Pandemic effect:** 401 reviews in April 2020 vs 19,837 in April 2019; the 2020 total was 67.4% below 2019.

## ⚠️ Limitations

Single snapshot (September 2022); prices are asking prices, not paid prices; reviews are not bookings; 2022 is incomplete (data ends 14 September).

## ▶️ How to reproduce

The data is not included in the repository (large files).

1. Download `listings.csv` and `reviews.csv` for Lisbon (September 2022) from Inside Airbnb
2. Save them in `data/airbnb/`
3. Run `e16_airbnb_lisboa.ipynb`

---

# ⏱️ A2 – Phase 2 checkpoint (timed test)

A 60-minute test without notes: clean a dirty sales dataset, build a `pivot_table` and compute monthly variation. Completed in **56 minutes**.

## What it covered

- Removed **9 duplicates** (920 → 911 rows) and profiled nulls in 4 columns, with one written decision per column
- Converted dates (**7 invalid dates**), decimal-comma prices and categories
- Built a region × product `pivot_table` with totals, reconciled with the total revenue (**X**)
- Monthly revenue and month-over-month variation, reconciled with the total: the difference (**X**) is exactly the revenue of the rows with invalid dates

## Lesson

Decisions about nulls change the results. Filling missing quantities with the mean changed the total revenue and which region came first, so the safer choice was to keep them as nulls and say so.

---

# 🗄️ E17–E18 – Databases with Python

Saving a table in a **SQLite** database, querying it with SQL written by me, and checking every result against pandas. Data is synthetic (online office supplies store).

## 📦 Data

| File | Rows | Content |
|---|---|---|
| `sales_db.csv` | 12,000 | orders from 2024 and 2025 |
| `sales_new.csv` | 500 | new orders from January 2026 |

## E17 – SQLite + pandas

- `to_sql` saved the DataFrame as a table, `read_sql` ran the queries (`COUNT`, `SUM`, `WHERE`, `GROUP BY`, `HAVING`, `strftime`)
- Total revenue **1,260,407.83** matches pandas; **456** orders from the North with revenue above 200
- Revenue by region: North 382,169.16 · South 354,468.47 · East 294,120.39 · West 229,649.81
- The `order_date` column is stored as `TEXT` (`YYYY-MM-DD`): SQLite has no date type
- The `.db` file is not versioned (`data/*.db` in `.gitignore`)

## E18 – `sqlalchemy` without ORM

| Step | Rows | Check |
|---|---|---|
| `replace` with `sales_db.csv` | 12,000 | ✅ |
| `append` with `sales_new.csv` | **12,500** | total revenue **1,311,195.52** = sum of both files ✅ |
| `append` run a second time | 13,000 | ❌ **500 duplicated** `order_id`s |
| `replace` + a single `append` | 12,500 | ✅ 0 duplicated ids |

Queries with **named parameters** (`:region`, `:min_revenue`) gave 476 (North above 200) and 900 (South above 100), both confirmed in pandas.

| Year | Orders | Revenue |
|---|---|---|
| 2024 | 5,943 | 640,868.00 |
| 2025 | 6,057 | 619,539.83 |
| 2026 (January only) | 500 | 50,787.69 |

> **`replace` vs `append`:** `replace` drops the table and recreates it, so it is safe to repeat. `append` accumulates, so a script that runs daily can duplicate data unless it checks what is already there (for example by `order_id`).

---

# 🌐 E19–E20 – Working with APIs

Requesting data from the public **GitHub API** (no key needed), exploring the JSON and turning it into a clean table.

## E19 – First API request

- `requests.get` to the `pandas-dev/pandas` repository: `status_code` **200**, response in JSON
- The response is a **dictionary with 86 keys**: simple values (`str`, `int`, `bool`), nested dictionaries (`owner`, `license`) and a list (`topics`)
- Nested values need one more key (`data["license"]["name"]`); lists need a position (`data["topics"][0]`)
- A repository that does not exist returns **404** with a JSON message (`Not Found`); `requests` only raises an error if `raise_for_status()` is called
- The organisation endpoint with `params={"per_page": 5}` returns a **list of dictionaries**, one per repository

## E20 – JSON to a clean DataFrame

| Step | Result |
|---|---|
| `get_repos(org)` with `try/except` for `HTTPError`, `Timeout`, `ConnectionError` and `RequestException` | returns `None` instead of crashing (tested on a missing organisation, `timeout=0.001` and an invalid domain) |
| `pd.json_normalize(repos)` | **16 × 109**: nested dictionaries become columns (`owner.login`); lists stay in one cell |
| Select and rename 11 columns | **16 × 11** |
| Nulls: `language` (5), `license_name` (8) | filled with "No language" / "No license" (an empty cell means *none*, not *unknown*) |
| Types | dates as `datetime64[us, UTC]`, `language` as `category`, counters as integers |
| Validation | same number of rows as the raw list; **sum of stars equals the sum over the original JSON** ✅; repository names are unique ✅ |
| Saving | CSV and SQLite table with `if_exists="replace"`, so running the notebook twice never duplicates rows |

> **Note:** the API returns the *current state* of the repositories (for example, the star count changed by one between two requests), so the data is a snapshot.

---

## 💡 Lessons learned

- **Joins can silently change the number of rows.** An `inner` join dropped 13,577 transactions without any warning, and a duplicated key in a dimension multiplied rows. `validate` and `indicator` make these problems visible.
- **Arrays don't follow the index.** `np.where` returns a plain array, so it must be calculated on the same DataFrame (and in the same order) it is assigned to. A pandas Series, on the other hand, is aligned by index.
- **Silent errors are the most dangerous ones.** `max()` on a text column returns a word instead of a date, and `sum()` on text concatenates the values instead of failing.
- **`groupby` drops null keys without warning.** Only a reconciliation with the total revealed the missing 257.77.
- **Filling nulls is a business decision, not a technical one.** The same `fillna(0)` is right for a discount and wrong for a time series.
- **CSV files don't keep data types.** Types must be set again when the file is re-read (for example with `parse_dates`).
- **Same values ≠ same table.** `.equals()` is sensitive to row and column order.
- **Vectorise first.** `apply` was 25x slower on 200,000 rows.
- **`append` is not idempotent.** Running the same load twice duplicated 500 rows; `replace` gives the same result every time.
- **Parameters, not f-strings.** Named parameters keep values separate from the SQL (no SQL injection) and let one query serve many cases.
- **An API error is not a Python error.** A 404 returns normal JSON, and `requests` only raises an exception if `raise_for_status()` is called.
- **Catch the specific errors first.** `RequestException` is the parent of `HTTPError`, `Timeout` and `ConnectionError`, so it goes last.
- **Reconcile after flattening.** A sum over the original JSON and a sum over the DataFrame prove that nothing was lost.

---

## 🛠️ Tech stack

Python · pandas · NumPy · Jupyter Notebook

## 📁 Repository structure

| Path | Content |
|---|---|
| `exercicios.ipynb` | E01 – Python fundamentals |
| `e02_armadilhas.ipynb` | E02 – pandas pitfalls |
| `e03_dataframes.ipynb` | E03 – DataFrames: first steps |
| `e04_dataframes.ipynb` | E04 – DataFrames: first look at real data |
| `e05_loc_iloc.ipynb` | E05 – `loc`, `iloc` and filtering |
| `e06_sort_select.ipynb` | E06 – Sorting and new columns |
| `e07_aggregations.ipynb` | E07 – Aggregations |
| `e08_join.ipynb` | E08 – Joins |
| `e09_concat.ipynb` | E09 – Concatenation |
| `e10_workingwithcoffeesales.ipynb` | E10 – Coffee Shop sales analysis |
| `e11_missing_values.ipynb` | E11 – Missing values |
| `e12_types.ipynb` | E12 – Data types |
| `e13_metl.ipynb` | E13 – Reshaping with `melt` and `pivot_table` |
| `e14_apply.ipynb` | E14 – `apply` vs vectorisation |
| `data/` | Input datasets (Coffee Shop dataset not versioned, see *How to reproduce*) |
| `data/monthly/` | Monthly files created in E09 |
| `data/output/` | Output CSV files |
| `e15_time_series.ipynb` | E15 – Time series |
| `e16_airbnb_lisboa.ipynb` | E16 – Airbnb Lisbon EDA |
| `data/airbnb/` | Inside Airbnb files (not versioned, see Project 2) |
| `a2_teste.ipynb` | Phase 2 checkpoint (timed test) |
| `e17_sql.ipynb` | E17 – SQLite + pandas |
| `e18_sqlalchemy.ipynb` | E18 – `sqlalchemy` without ORM |
| `e19_api.ipynb` | E19 – First API request |
| `e20_api_dataframe.ipynb` | E20 – API to clean DataFrame |
