# Week 14 – Hotel Booking Exploratory Data Analysis

An exploratory data analysis (EDA) of hotel reservation data, comparing a **City Hotel** and a **Resort Hotel**. The notebook studies cancellations, seasonal demand, pricing (ADR), and booking lead times using Python, pandas, and visualization libraries.

> **Notebook:** `Week_14.ipynb`  
> **Dataset:** `hotel_cleaned.csv` (87,396 reservations: 63,371 non-canceled and 24,025 canceled)  
> **Course:** Big Data Analytics, Kamaraj College

---

## Table of Contents

1. [Objectives](#objectives)
2. [Tech Stack](#tech-stack)
3. [Dataset Overview](#dataset-overview)
4. [Project Structure](#project-structure)
5. [How to Run](#how-to-run)
6. [Preprocessing](#preprocessing)
7. [Task Breakdown and Key Findings](#task-breakdown-and-key-findings)
8. [Summary of Insights](#summary-of-insights)
9. [Notes and Limitations](#notes-and-limitations)
10. [Possible Extensions](#possible-extensions)

---

## Objectives

The notebook answers four questions about hotel demand and booking behavior:

| Task | Question |
|------|----------|
| 1 | How do cancellation rates differ across market segments and between hotel types? |
| 2 | How do monthly arrivals change over time, and which months are busiest or quietest? |
| 3 | How does the Average Daily Rate (ADR) fluctuate by month and by hotel type? |
| 4 | How does lead time differ between canceled and non-canceled bookings, and are there outliers? |

---

## Tech Stack

- **Python 3**
- **pandas**: data loading, grouping, aggregation, pivoting
- **NumPy**: numerical support
- **Matplotlib**: bar charts, line charts, box plots
- **Seaborn**: imported and available (the `ggplot` Matplotlib style is applied globally)
- **Google Colab**: the notebook reads the data from Google Drive

---

## Dataset Overview

The notebook uses a cleaned hotel bookings file, `hotel_cleaned.csv`. These are the columns it relies on:

| Column | Meaning |
|--------|---------|
| `hotel` | Hotel type: City Hotel or Resort Hotel |
| `is_canceled` | 1 if the reservation was canceled, 0 if not |
| `market_segment` | Booking channel (Online TA, Groups, Direct, Corporate, and others) |
| `arrival_date_year` | Year of arrival |
| `arrival_date_month` | Month name of arrival |
| `lead_time` | Days between booking and arrival |
| `adr` | Average Daily Rate, the average revenue per occupied room per day |

---

## Project Structure

```
.
├── Week_14.ipynb        # Analysis notebook
├── hotel_cleaned.csv    # Input data (not included here; see "How to Run")
└── README.md            # This file
```

---

## How to Run

### Option A: Google Colab (as written)

1. Upload `hotel_cleaned.csv` to `My Drive/Colab Notebooks/`.
2. Open `Week_14.ipynb` in Colab.
3. Mount Google Drive by running this in a cell before the data-loading cell:
   ```python
   from google.colab import drive
   drive.mount('/content/drive')
   ```
4. Run all cells in order (**Runtime → Run all**).

### Option B: Locally

1. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
2. Place `hotel_cleaned.csv` next to the notebook.
3. Change the data-loading line from the Drive path to a local one:
   ```python
   df = pd.read_csv("hotel_cleaned.csv")
   ```
4. Launch with `jupyter notebook` and run all cells in order.

> **Run order matters.** Later cells depend on variables created earlier, such as `month_order`, `actual_arrivals`, and `arrival_month_date`.

---

## Preprocessing

Before the tasks, the notebook builds a proper date column so months can be sorted chronologically instead of alphabetically:

1. `month_order` lists the months from January to December.
2. `month_map` converts month names to numbers (January = 1).
3. `month_number` is created by mapping `arrival_date_month` through `month_map`.
4. `arrival_month_date` is created with `pd.to_datetime(...)` from the year, the month number, and day = 1. This gives a real date such as `2015-07-01`, which makes time-series plots sort correctly.

---

## Task Breakdown and Key Findings

### Task 1: Comparative Cancellation Analysis

**Method:** Because `is_canceled` is 0/1, its mean multiplied by 100 gives the cancellation percentage for each group.

**Cancellation rate by market segment**

| Market Segment | Cancellation % |
|----------------|---------------|
| Undefined | 100.00 |
| Online TA | 35.35 |
| Groups | 27.01 |
| Aviation | 19.82 |
| Offline TA/TO | 14.85 |
| Direct | 14.72 |
| Complementary | 12.54 |
| Corporate | 12.11 |

**Cancellation rate by hotel type**

| Hotel | Cancellation % |
|-------|---------------|
| City Hotel | 30.04 |
| Resort Hotel | 23.48 |

**Findings**
- The City Hotel has a higher cancellation rate than the Resort Hotel, by about 6.6 percentage points.
- `Undefined` tops the list at 100%, but it is a catch-all category for unclassified bookings, so it is not a useful business signal. The most meaningful high-cancellation segment is **Online TA** (online travel agencies) at 35.35%.
- **Corporate** and **Complementary** bookings are the most reliable.

**Charts:** bar chart of cancellation % by market segment; bar chart of City vs Resort Hotel with value labels.

---

### Task 2: Monthly Arrival Trends

**Method:** Only non-canceled reservations (`is_canceled == 0`) are treated as actual arrivals. They are grouped by month and hotel, then pivoted so each hotel becomes its own line.

**Arrivals by calendar month (all years combined)**

| Month | Arrivals | Month | Arrivals |
|-------|---------:|-------|---------:|
| January | 3,655 | July | 6,859 |
| February | 4,683 | August | **7,634** |
| March | 5,683 | September | 5,048 |
| April | 5,499 | October | 5,292 |
| May | 5,913 | November | 3,941 |
| June | 5,411 | December | 3,753 |

**Findings**
- **Peak month:** August (7,634 arrivals).
- **Lowest month:** January (3,655 arrivals).
- Demand builds through spring, peaks in the summer (July and August), and falls in autumn and winter.

**Charts:** line chart of monthly arrivals over time per hotel; bar chart of total arrivals per calendar month.

---

### Task 3: Average Daily Rate (ADR) Analysis

**Method:** Mean ADR is calculated for non-canceled bookings, grouped by month and hotel, and then by calendar month and by hotel alone.

**Average ADR by calendar month**

| Month | ADR | Month | ADR |
|-------|----:|-------|----:|
| January | 67.17 | July | 133.43 |
| February | 72.84 | August | **147.12** |
| March | 77.79 | September | 110.09 |
| April | 99.42 | October | 87.36 |
| May | 106.75 | November | 70.56 |
| June | 116.39 | December | 78.14 |

**Average ADR by hotel type**

| Hotel | Average ADR |
|-------|------------:|
| City Hotel | 108.28 |
| Resort Hotel | 92.97 |

**Findings**
- Prices follow demand. ADR is highest in **August (147.12)**, the same month with the most arrivals, and lowest in **January (67.17)**, the month with the fewest. This is consistent with seasonal pricing.
- The City Hotel has a higher overall average ADR than the Resort Hotel.
- The month-by-month line chart shows the two hotels can have very different seasonal price patterns. For example, in the first months of data the Resort Hotel's ADR peaks in August 2015, while the City Hotel's peaks in September 2015.

**Charts:** line chart of monthly ADR per hotel; bar chart comparing average ADR by hotel.

---

### Task 4: Lead Time Distribution

**Method:** Lead time is compared between canceled and non-canceled reservations using summary statistics, a box plot, and the median. Outliers are detected with the **IQR (Interquartile Range) rule**.

**Lead time statistics (days)**

| Statistic | Not Canceled | Canceled |
|-----------|-------------:|---------:|
| Count | 63,371 | 24,025 |
| Mean | 70.10 | 105.72 |
| Median | 38 | 80 |
| 25th percentile | 7 | 32 |
| 75th percentile | 110 | 158 |
| Max | 737 | 629 |

**Findings**
- Canceled bookings have a much longer median lead time (**80 days**) than non-canceled ones (**38 days**). Bookings made far in advance are more likely to be canceled, plausibly because plans change over longer periods.

**Outlier detection (IQR rule)**

The IQR rule flags a value as an outlier if it is below `Q1 − 1.5 × IQR` or above `Q3 + 1.5 × IQR`.

| Quantity | Value |
|----------|------:|
| Q1 | 11 |
| Q3 | 125 |
| IQR | 114 |
| Lower bound | −160 |
| Upper bound | 296 |
| **Outliers found** | **2,396** |

- The lower bound is negative, and lead time cannot be below 0, so only the upper end produces outliers: bookings made more than **296 days** in advance.

**Charts:** side-by-side box plot of lead time for non-canceled vs canceled reservations.

---

## Summary of Insights

1. **City Hotels see more cancellations** than Resort Hotels (30.04% vs 23.48%).
2. **Online TA bookings** are the riskiest meaningful segment (35.35% canceled); **Corporate** is the safest (12.11%).
3. **August is the peak** for both arrivals and ADR; **January is the low** for both.
4. **Longer lead time is associated with a higher chance of cancellation** (median 80 vs 38 days).
5. About 2,400 bookings are far-in-advance outliers (over 296 days of lead time).

---

## Notes and Limitations

- **Correlation, not causation.** The analysis shows that long lead times go with more cancellations. It does not prove that long lead times cause them.
- **The `Undefined` segment** is 100% canceled, which likely reflects unclassified data rather than real customer behavior. Check how many rows it contains before drawing conclusions from it.
- **Months combined across years.** The calendar-month summaries (peak/low month, ADR by month) pool all years together. If the dataset covers years unevenly (it starts in July 2015), some months may be represented more often than others.
- **Arrivals exclude cancellations.** Task 2 and Task 3 use only non-canceled bookings, so ADR and arrival counts describe stays that actually happened.
- **Outliers are kept in the data.** Task 4 identifies lead-time outliers but does not remove them from later analysis.
- **Library warning.** The box-plot cell shows a Matplotlib deprecation warning: the `labels` parameter of `plt.boxplot()` was renamed `tick_labels` in Matplotlib 3.9. It is harmless now but should be updated for newer versions.
- **Hard-coded path.** The data path points to a Google Drive location and must be changed to run elsewhere.

---

## Possible Extensions

- Break down cancellations by hotel *and* market segment together.
- Test whether the lead-time difference between canceled and non-canceled bookings is statistically significant.
- Examine cancellations by deposit type, customer type, or country.
- Build a simple classification model (for example, logistic regression) to predict cancellation.
- Add an `ADR × arrivals` revenue proxy to see which months contribute the most revenue.
