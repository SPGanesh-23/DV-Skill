# Automobile Data Visualization: Performance and Pricing Trade-Offs (Week 12)

A visual analysis of the cleaned Automobile Dataset that explores how horsepower, engine size, weight and fuel efficiency relate to vehicle price, and how manufacturers position their products in the market.

---

## 1. Introduction

Automobile manufacturers must balance engine performance, vehicle weight, fuel efficiency and production cost when setting a selling price. Vehicles with higher horsepower and larger engines may perform better but often use more fuel and cost more. Data visualization makes these relationships easy to see and helps analysts understand brand positioning.

## 2. Problem Statement

Manufacturers need to understand the relationship between performance, fuel efficiency, size and pricing to make good product-positioning decisions. This project analyzes technical specifications, compares prices across vehicle categories and identifies competitive market opportunities using statistical visualizations.

## 3. Objectives

1. Analyze relationships between horsepower, engine size, curb weight and fuel efficiency.
2. Compare vehicle prices across body styles.
3. Examine pricing differences between petrol and diesel vehicles.
4. Understand the relationship between engine characteristics and price.
5. Analyze brand-level market positioning.
6. Identify budget, mid-range and premium segments.
7. Prepare a competitive market positioning report.

## 4. Dataset

| Property | Value |
|---|---|
| Input file | `automobile_cleaned.csv` (output of Week 11) |
| Vehicles | 205 |
| Manufacturers | 22 |
| Columns | 28 (including `power_to_weight_ratio` and `combined_mpg`) |
| Fuel types | 185 gas, 20 diesel |
| Body styles | sedan (96), hatchback (70), wagon (25), hardtop (8), convertible (6) |

**Notes on the data**
- The dataset has **no SUV** body style, so wagon and hardtop are compared instead.
- The fuel type `gas` means petrol.
- `curb-weight` appears to be in pounds in this dataset.

## 5. Tools and Libraries

- Python 3
- Pandas and NumPy (data handling)
- Matplotlib and Seaborn (visualization)

## 6. Tasks and Visualizations

| Task | Visualization | Columns | Purpose |
|---|---|---|---|
| 1. Load data | None | All | Load `automobile_cleaned.csv` and verify the engineered features |
| 2. Horsepower vs. price | Scatter plot | horsepower, price, fuel-type | Test whether power relates to price and find premium or unusual vehicles |
| 3. Engine size vs. city MPG | Scatter plot | engine-size, city-mpg, fuel-type | Examine the performance-efficiency trade-off |
| 4. Price by body style | Box plot | body-style, price | Compare medians, spread and outliers |
| 5. Fuel and engine type pricing | Grouped bar chart | fuel-type, engine-type, price | Compare average prices across fuel and engine categories |
| 6. Correlation heatmap | Seaborn heatmap | 12 numerical specifications | Find which features relate most to price |
| 7. Brand positioning | Horizontal bar chart | make, price, horsepower, engine-size, combined_mpg | Identify budget, mid-range and premium brands |
| 8. Performance vs. efficiency | Bubble scatter plot | horsepower, combined_mpg, curb-weight, fuel-type | Balance power, weight and fuel economy |
| 9. Market positioning report | Written report | All findings | Business recommendations |

## 7. Key Findings

| Area | Finding |
|---|---|
| Horsepower and price | Strong positive correlation (r = 0.81) |
| Engine size and city MPG | Negative correlation (r = -0.65); larger engines use more fuel |
| Strongest links with price | Engine size (0.87), curb weight (0.83), horsepower (0.81) |
| Fuel economy and price | Combined MPG correlates about -0.70 with price |
| Fuel type | Diesel averages 30.3 city MPG vs 24.7 for gas, with a higher average price (15,838 vs 13,008) |
| Body styles | Hatchbacks are cheapest (about 10,400); hardtops (about 22,200) and convertibles (about 21,900) are premium; hardtops vary the most |
| Lower-priced brands | Chevrolet, Dodge, Plymouth, Honda, Subaru |
| Higher-priced brands | Jaguar, Mercedes-Benz, Porsche, BMW |
| Performance trade-off | Horsepower vs combined MPG r = -0.79; curb weight vs combined MPG r = -0.78 |
| Market gap | No vehicle has at least 100 hp together with at least 30 combined MPG |

### Body-style summary

| Body style | Avg price | Avg combined MPG | Vehicles |
|---|---|---|---|
| hatchback | 10,400 | 29.2 | 70 |
| wagon | 12,372 | 26.4 | 25 |
| sedan | 14,344 | 28.1 | 96 |
| convertible | 21,891 | 23.2 | 6 |
| hardtop | 22,209 | 24.4 | 8 |

## 8. Methodology Notes

- **Brand segments** are based on observed average prices (grouped into terciles), not on assumed brand reputation.
- **Outliers** in the box plot use the 1.5 x IQR rule.
- **Balanced vehicles** (Task 8) are those with horsepower and combined MPG both at or above the dataset medians (95 hp and 27 MPG). There are 22 such vehicles, averaging about 10,887.
- **Correlation** is Pearson, so it measures linear association only.

## 9. Limitations

- Correlation shows association, not causation.
- Pearson correlation misses nonlinear patterns.
- Several groups are small (diesel, convertible, hardtop, and single-car makes such as Mercury), so those results are indicative rather than conclusive.
- Brand prices reflect only the models included in this dataset.

## 10. Project Structure

```
.
├── automobile_cleaned.csv                  # input from Week 11
├── Week12_Automobile_Visualization.ipynb   # notebook with all tasks (your file name may differ)
├── Task9_Market_Positioning_Report.md      # written market positioning report
└── README.md
```

## 11. How to Run

```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook
```

1. Place `automobile_cleaned.csv` in the same folder as the notebook.
2. Run the cells in order, from Task 1 to Task 8.
3. Read the written findings in `Task9_Market_Positioning_Report.md`.

## 12. Deliverables

- Visualizations for Tasks 2 to 8
- `Task9_Market_Positioning_Report.md`: competitive market positioning report with an introduction, dataset overview, findings, technical analysis, pricing and brand comparison, market opportunities, recommendations and conclusion
