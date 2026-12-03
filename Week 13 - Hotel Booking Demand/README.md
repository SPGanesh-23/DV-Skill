# Week 13 – Hotel Bookings: Data Cleaning, Feature Engineering & Reservation Analytics

A Google Colab / Jupyter notebook (`Week_13.ipynb`) that performs an end-to-end exploratory data analysis (EDA) on a hotel reservation dataset. It loads the raw bookings data, cleans it, engineers new features, analyses cancellation behaviour, and checks for outliers.

---

## Table of Contents

1. [Objective](#objective)
2. [Dataset](#dataset)
3. [Tech Stack](#tech-stack)
4. [Notebook Structure](#notebook-structure)
5. [Key Results](#key-results)
6. [How to Run](#how-to-run)
7. [Notes & Possible Improvements](#notes--possible-improvements)

---

## Objective

To understand **why and how often hotel reservations get cancelled**, by:

- preparing a reliable, clean dataset,
- creating features that describe each stay,
- comparing cancellation rates across hotel types and booking lead times, and
- deciding how to treat extreme values (outliers).

## Dataset

| Property | Value |
|---|---|
| File | `hotel_bookings.csv` |
| Original size | 119,390 rows × 32 columns |
| Size after cleaning | 87,396 rows × 34 columns (2 engineered columns added) |
| Hotel types | City Hotel, Resort Hotel |
| Target of interest | `is_canceled` (0 = not cancelled, 1 = cancelled) |

**Important columns used in the analysis**

| Column | Meaning |
|---|---|
| `hotel` | Hotel type (City / Resort) |
| `is_canceled` | Whether the reservation was cancelled |
| `lead_time` | Days between booking and arrival |
| `adr` | Average Daily Rate (average price per night) |
| `stays_in_weekend_nights`, `stays_in_week_nights` | Nights stayed on weekends / weekdays |
| `adults`, `children`, `babies` | Guest counts |
| `country`, `agent`, `company` | Booking origin / intermediary (contain missing values) |
| `is_repeated_guest` | Whether the guest has stayed before |

> The notebook reads the file from Google Drive: `/content/drive/MyDrive/Colab Notebooks/hotel_bookings.csv`. Update this path if you run it elsewhere.

## Tech Stack

- **Python 3**
- **pandas** – data loading, cleaning, aggregation
- **NumPy** – numerical operations
- **Matplotlib** and **Seaborn** – visualisation

## Notebook Structure

### Task 1 – Load the Dataset
- Imports libraries and loads the CSV.
- Inspects the data with `head()`, `tail()`, `info()`, `describe()`, `shape`, and `columns`.
- Counts cancelled vs. non-cancelled reservations and repeated vs. new guests.
- Plots a histogram of `lead_time`.

### Task 2 – Data Cleaning
1. **Missing values** – checked per column, then filled:
   - `country`, `agent`, `company` → `"Unknown"`
   - `children` → `0`
2. **Duplicates** – 31,994 duplicate rows found and removed.
3. **Invalid values** – checked for negative `adr`, negative `lead_time`, invalid `is_canceled` values, and zero-adult bookings. The one negative `adr` was replaced with the median of valid ADR values.

### Task 3 – Feature Engineering
| New column | Formula |
|---|---|
| `total_stay_duration` | `stays_in_weekend_nights + stays_in_week_nights` |
| `total_guests` | `adults + children + babies` |

### Task 4 – Reservation Analytics
- Total, cancelled, and non-cancelled reservation counts.
- Overall cancellation percentage.
- Cancellation percentage by hotel type, plus a comparison table (reservations, cancellations, average lead time, average ADR).
- Lead times grouped into bins (`0-30`, `31-90`, `91-180`, `181-365`, `Above 365`) and compared against cancellation rate.
- Bar charts for both comparisons.

### Task 5 – Outlier Detection
- Uses the **IQR method** (values outside `Q1 − 1.5×IQR` to `Q3 + 1.5×IQR`) on `lead_time` and `adr`.
- Visualises both with box plots.
- **Decision:** outliers are **retained**, since they may represent genuine bookings and removing them could discard useful information.

## Key Results

**Dataset overview**

| Metric | Value |
|---|---|
| Total reservations (after cleaning) | 87,396 |
| Cancelled | 24,025 |
| Not cancelled | 63,371 |
| Overall cancellation rate | **27.49%** |

**Cancellation rate by hotel type**

| Hotel | Cancellation rate |
|---|---|
| City Hotel | 30.04% |
| Resort Hotel | 23.48% |

**Cancellation rate by lead time**

| Lead time (days) | Cancellation rate |
|---|---|
| 0–30 | 16.42% |
| 31–90 | 32.01% |
| 91–180 | 34.98% |
| 181–365 | 39.68% |
| Above 365 | 40.88% |

**Outliers (IQR method)**

| Feature | Q1 | Q3 | Upper bound | Outliers |
|---|---|---|---|---|
| `lead_time` | 11 | 125 | 296 | 2,396 |
| `adr` | 72 | 134 | 227 | 2,490 |

**Takeaways**
- Roughly **1 in 4 reservations is cancelled**.
- **City Hotels** have a noticeably higher cancellation rate than Resort Hotels.
- **The earlier a guest books, the more likely they are to cancel** – the rate more than doubles from the shortest to the longest lead-time group.

## How to Run

### Option A – Google Colab (as written)
1. Upload `hotel_bookings.csv` to `Google Drive/Colab Notebooks/`.
2. Open `Week_13.ipynb` in Colab and mount Drive:
   ```python
   from google.colab import drive
   drive.mount('/content/drive')
   ```
3. Run all cells (**Runtime → Run all**).

### Option B – Locally
1. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
2. Place `hotel_bookings.csv` next to the notebook and change the load line to:
   ```python
   df = pd.read_csv("hotel_bookings.csv")
   ```
3. Launch Jupyter and run all cells:
   ```bash
   jupyter notebook Week_13.ipynb
   ```

## Notes & Possible Improvements

- `total_stay_duration` is computed twice in Task 3 (the second cell is redundant and can be removed).
- 385 reservations have **zero adults**; they were identified but not removed or corrected.
- Next steps could include: cancellation analysis by `country`, `deposit_type`, or `market_segment`; a correlation heatmap; and a simple classification model (e.g. logistic regression) to predict cancellations.
