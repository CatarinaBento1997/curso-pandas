# Python & pandas – Learning Repository

Exercises and projects from my Python and pandas learning path, applying to real datasets the data transformation logic I already use in Power BI / Power Query.

---

## 📚 Week 1 – Python exercises

Python fundamentals, in the notebook `exercicios.ipynb`.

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

# ☕ Project 1 – Coffee Shop Sales Report in pandas

Sales analysis of a coffee shop chain with 3 stores in New York, built in **pandas**.

---

## 🎯 Objective

Answer key business questions (revenue by store, by category, over time, and top products) using pandas, and validate that every aggregation reconciles with the total revenue.

---

## 📦 Dataset

**Coffee Shop Sales**: public dataset from Maven Analytics ([link to the dataset](https://mavenanalytics.io/data-playground/coffee-shop-sales)).

| | |
|---|---|
| Period | January – June 2023 |
| Transactions | 149,116 |
| Stores | 3 (Hell's Kitchen, Astoria, Lower Manhattan) |
| Product categories | 9 |

---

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
| Bakery | 82,315.64 | |

### Monthly trend

Revenue drops from January (81,677.74) to February (76,145.19), then **grows every month** up to 166,485.88 in June, **more than double** January's revenue.

### Top products

| Product | Revenue |
|---|---|
| Sustainably Grown Organic Lg | 21,151.75 |
| Dark chocolate Lg | 21,006.00 |
| Latte Rg | 19,112.25 |

---

## 🔀 Drinks / Food grouping

To group the 9 categories into two higher-level groups, I created an **auxiliary mapping table** and joined it to the transactions with `merge`, validated with `validate="many_to_one"` to guarantee that each category maps to exactly one group.

| Group | Categories |
|---|---|
| **Drinks** | Coffee, Tea, Drinking Chocolate, Loose Tea, Branded |
| **Food** | Bakery, Flavours, Coffee beans, Packaged Chocolate |

> This grouping is my own business choice. For example, *Branded* is merchandising and was placed in Drinks for simplicity. Totals per group depend on this criterion.

---

## ✅ Validation

- Revenue totals **by store, by category and by group** all reconcile with the total revenue (**698,812.33**)
- The `merge` did **not change the number of rows** (149,116 before and after)
- `validate="many_to_one"` in the `merge` ensures the mapping table has no duplicate categories

---

## ▶️ How to reproduce

The dataset is not included in the repository.

1. Download it from the [Maven Analytics link](https://mavenanalytics.io/data-playground/coffee-shop-sales)
2. Save it as `data/coffeeshoptransactions.csv`
3. Run the notebook `e10_workingwithcoffeesales.ipynb`
4. The 3 output CSV files are saved in `data/output/`

---

## 🛠️ Tech stack

Python · pandas · Jupyter Notebook

## 📁 Repository structure

| Path | Content |
|---|---|
| `exercicios.ipynb` | Week 1 Python exercises |
| `e10_workingwithcoffeesales.ipynb` | Coffee Shop sales analysis |
| `data/` | Input dataset (not versioned, see *How to reproduce*) |
| `data/output/` | Output CSV files |
