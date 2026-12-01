# Automobile Dataset: Data Cleaning and Feature Engineering (Week 11)

A Pandas workflow that cleans the Automobile Dataset, fixes non-standard missing values and data types, engineers performance-related features, and exports an analysis-ready file for Week 12 visualization.

---

## 1. Introduction

The Automobile Dataset holds technical specifications, engine characteristics, fuel consumption and pricing information for different car models. Real-world automotive data is often messy: numeric columns can be stored as text and missing values can appear as a `?` symbol instead of a true blank. These problems must be fixed before any reliable statistical analysis.

## 2. Problem Statement

Several technical columns (`horsepower`, `peak-rpm`, `bore`, `stroke`, `price`) are stored as strings because of `?` markers. This blocks numerical calculations and comparisons.

**Goal:** clean the dataset, convert specifications to proper numeric types, and create new performance features.

## 3. Objectives

1. Understand the structure of the dataset.
2. Identify missing values and invalid character markers.
3. Replace `?` with proper null values (`NaN`).
4. Impute missing numerical values using category-wise medians.
5. Convert technical columns to suitable numeric data types.
6. Create `power_to_weight_ratio` and `combined_mpg`.
7. Summarize vehicles by body style and engine location.

## 4. Dataset Overview

| Property | Value |
|---|---|
| File | `Automobile_data.csv` |
| Rows (vehicles) | 205 |
| Columns (original) | 26 |
| Columns (after cleaning) | 28 |
| Duplicate rows | 0 |

**Categorical columns:** make, fuel-type, body-style, drive-wheels, engine-location
**Technical numerical columns:** engine-size, horsepower, peak-rpm, curb-weight, city-mpg, highway-mpg, price

## 5. Tools and Libraries

- Python 3
- Pandas (data manipulation)
- NumPy (missing-value handling)
- Matplotlib and Seaborn (basic visual inspection)

## 6. Methodology

| Task | What was done |
|---|---|
| 1. Load data | Imported libraries, loaded the CSV, displayed first/last 5 rows, shape and column names |
| 2. Structure | Used `df.info()` and `df.describe()`, identified categorical and numerical columns |
| 3. Missing markers | Counted `?` per column, replaced all with `np.nan`, built a missing-value summary |
| 4. Imputation | Filled gaps with the **median of the same make**; fell back to the overall column median |
| 5. Type conversion | `pd.to_numeric(errors="coerce")`, then final casts (see below) |
| 6. Power-to-weight | `horsepower / curb-weight * 1000` |
| 7. Combined MPG | `(city-mpg + highway-mpg) / 2` |
| 8. Body-style summary | Grouped averages of horsepower, engine size, curb weight, price, combined MPG |
| 9. Engine-location summary | Grouped averages of horsepower, engine size, curb weight, price |
| 10. Validation and export | Checked nulls, dtypes, duplicates and new features, then exported the CSV |

### Why the order differs slightly

Type conversion (Task 5, part 1) runs **before** imputation (Task 4). A median cannot be computed on text values, so the columns are converted to numbers first. The final integer cast for `horsepower` is applied **after** imputation, because integer columns cannot hold `NaN`.

### Why median instead of mean

The median is less affected by extreme values. A few very expensive or powerful cars would pull a mean upward and distort the filled values.

## 7. Missing-Value Summary (before cleaning)

| Column | Missing | Percent |
|---|---|---|
| normalized-losses | 41 | 20.00% |
| bore | 4 | 1.95% |
| stroke | 4 | 1.95% |
| price | 4 | 1.95% |
| num-of-doors | 2 | 0.98% |
| horsepower | 2 | 0.98% |
| peak-rpm | 2 | 0.98% |

## 8. Final Data Types

| Column | Type |
|---|---|
| horsepower | int |
| peak-rpm | float |
| price | float |
| bore | float |
| stroke | float |

## 9. Engineered Features

| Feature | Formula | Notes |
|---|---|---|
| `power_to_weight_ratio` | `horsepower / curb-weight * 1000` | Mean about 40.1 (range 19.9 to 85.6) |
| `combined_mpg` | `(city-mpg + highway-mpg) / 2` | Mean about 28.0 (range 15 to 51.5). Simple average, **not** the official EPA combined figure |

## 10. Results

### Summary by body style

| Body style | Avg HP | Avg engine size | Avg curb weight | Avg price | Avg combined MPG | Vehicles |
|---|---|---|---|---|---|---|
| convertible | 131.7 | 157.2 | 2801.7 | 21,890.5 | 23.2 | 6 |
| hardtop | 142.2 | 176.2 | 2810.6 | 22,208.5 | 24.4 | 8 |
| hatchback | 101.2 | 114.4 | 2348.2 | 10,399.5 | 29.2 | 70 |
| sedan | 103.1 | 130.8 | 2610.6 | 14,344.3 | 28.1 | 96 |
| wagon | 97.6 | 123.8 | 2784.2 | 12,372.0 | 26.4 | 25 |

**Observations**
- Convertibles and hardtops are the most powerful and most expensive, and the least fuel-efficient.
- Hatchbacks are the cheapest and the most fuel-efficient.

### Summary by engine location

| Engine location | Avg HP | Avg engine size | Avg curb weight | Avg price | Vehicles |
|---|---|---|---|---|---|
| front | 102.6 | 125.9 | 2552.4 | 12,969.0 | 202 |
| rear | 207.0 | 194.0 | 2770.7 | 34,528.0 | 3 |

**Observations**
- Rear-engine cars have about twice the horsepower and nearly three times the average price of front-engine cars.
- Only 3 rear-engine vehicles exist in the dataset, so this comparison is not statistically strong.

## 11. Final Validation

| Check | Result |
|---|---|
| Missing values in the five imputed columns | 0 |
| Duplicate records | 0 |
| New features valid (no infinite or negative values) | Yes |
| Remaining nulls | `normalized-losses` (41), `num-of-doors` (2) |

## 12. Assumptions and Limitations

- `normalized-losses` and `num-of-doors` were **not** imputed, because the assignment only lists horsepower, peak-rpm, bore, stroke and price. They can be handled later (for example, mode for `num-of-doors`, make median for `normalized-losses`, or dropping `normalized-losses` given its 20% missing rate).
- In this dataset `curb-weight` appears to be in pounds, so the ratio is effectively horsepower per 1,000 lb. The assignment's formula was followed exactly.
- Imputation groups by `make`. Makes with very few vehicles rely on the overall-median fallback.
- The rear-engine group is very small (3 vehicles).

## 13. Project Structure

```
.
├── Automobile_data.csv        # raw input dataset
├── automobile_cleaning.py     # full cleaning pipeline (all 10 tasks)
├── automobile_cleaned.csv     # Week 11 deliverable
└── README.md
```

## 14. How to Run

```bash
pip install pandas numpy matplotlib seaborn
python automobile_cleaning.py
```

Place `Automobile_data.csv` in the same folder as the script. The cleaned dataset is written to `automobile_cleaned.csv`.

## 15. Deliverable

**`automobile_cleaned.csv`**: a cleaned and transformed dataset with properly typed technical columns and the engineered features `power_to_weight_ratio` and `combined_mpg`, ready for visualization and analysis in Week 12.
