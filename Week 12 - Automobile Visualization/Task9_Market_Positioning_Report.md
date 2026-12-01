# Competitive Market Positioning Report

**Week 12: Automobile Data Visualization, Performance and Pricing Trade-Offs**
**Dataset:** Automobile Dataset (preprocessed in Week 11, `automobile_cleaned.csv`)

---

## 1. Introduction

Automobile manufacturers must balance engine performance, vehicle weight, fuel efficiency and production cost when setting a vehicle's selling price. Vehicles with higher horsepower and larger engines may perform better but often consume more fuel and cost more.

This report uses the visualizations and statistical findings from Tasks 2 to 8 to understand how these factors relate to one another and how manufacturers position their products in the market. It closes with business recommendations on product positioning.

## 2. Dataset Overview

| Property | Value |
|---|---|
| Vehicles | 205 |
| Manufacturers | 22 |
| Columns | 28 (including the engineered `power_to_weight_ratio` and `combined_mpg`) |
| Fuel types | 185 gas, 20 diesel |
| Body styles | sedan (96), hatchback (70), wagon (25), hardtop (8), convertible (6) |

**Notes**
- The dataset has no SUV body style, so wagon and hardtop are included in the body-style comparison.
- "Gas" in the dataset means petrol.
- In Week 11, missing technical values were filled with make-wise medians. `normalized-losses` and `num-of-doors` were left unfilled and are not used here.

## 3. Key Visualization Findings

| Analysis | Visualization | Key finding |
|---|---|---|
| Horsepower vs. price | Scatter plot | Strong positive relationship (r = 0.81) |
| Engine size vs. city MPG | Scatter plot | Moderate to strong negative relationship (r = -0.65) |
| Price by body style | Box plot | Hatchbacks cheapest; hardtops and convertibles most expensive; hardtops vary the most |
| Fuel and engine type pricing | Grouped bar chart | Diesel averages higher than gas; `ohcv` and `dohc` gas engines are the priciest groups |
| Specification correlations | Heatmap | Engine size, curb weight and horsepower relate most strongly to price |
| Brand positioning | Bar chart | Clear price gap between a budget group and the luxury/performance makes |
| Performance vs. efficiency | Bubble plot | Horsepower and weight both reduce fuel economy |

## 4. Technical Performance Analysis

### Horsepower and price
Higher horsepower is strongly associated with higher price (r = 0.81). Porsche (up to 288 hp) and Jaguar (262 hp) sit at the performance extreme. Some brands charge more than their horsepower alone would suggest: Mercedes-Benz and BMW hold the highest prices (above 40,000) at only about 182 to 184 hp, which points to brand and luxury value.

### Engine size and fuel efficiency
Larger engines return lower city MPG (r = -0.65). Diesel vehicles average **30.3** city MPG against **24.7** for gas, even though diesel engines are slightly larger on average (135.7 vs 126.0).

| Fuel type | Avg price | Avg horsepower | Avg engine size | Avg city MPG |
|---|---|---|---|---|
| diesel | 15,838 | 84.4 | 135.7 | 30.3 |
| gas | 13,008 | 106.3 | 126.0 | 24.7 |

Diesel has only 20 vehicles, so this comparison is indicative rather than conclusive.

### Technical specifications and price
Correlation of each specification with price (Pearson):

| Specification | Correlation with price |
|---|---|
| Engine size | 0.87 |
| Curb weight | 0.83 |
| Horsepower | 0.81 |
| Width | 0.76 |
| Length | 0.68 |
| Wheel base | 0.58 |
| Power-to-weight ratio | 0.54 |
| Height | 0.12 |
| City MPG | -0.69 |
| Combined MPG | -0.70 |
| Highway MPG | -0.70 |

### Performance trade-offs
Horsepower and combined MPG correlate at **-0.79**, and curb weight and combined MPG at **-0.78**. Power and weight both cost fuel economy. Horsepower is also closely tied to engine size (0.81) and curb weight (0.75), so these characteristics rise together.

## 5. Pricing and Brand Comparison

### Body styles

| Body style | Avg price | Avg combined MPG | Vehicles |
|---|---|---|---|
| hatchback | 10,400 | 29.2 | 70 |
| wagon | 12,372 | 26.4 | 25 |
| sedan | 14,344 | 28.1 | 96 |
| convertible | 21,891 | 23.2 | 6 |
| hardtop | 22,209 | 24.4 | 8 |

Hatchbacks are the budget segment, sedans and wagons the mid-range, and hardtops and convertibles the premium segment. Hardtops show the greatest price variation, with an interquartile range of about 23,600. Sedans contain the highest outliers (BMW and Mercedes-Benz).

### Manufacturers

| Group | Makes (average price) |
|---|---|
| Lower-priced | Chevrolet (6,007), Dodge (7,875), Plymouth (7,963), Honda (8,185), Subaru (8,541) |
| Mid-priced | Toyota (9,886), Volkswagen (10,078), Nissan (10,416), Mazda (10,653), Saab (15,223), Peugeot (15,489), Volvo (18,063), Audi (17,819) |
| Higher-priced | BMW (26,119), Porsche (31,776), Mercedes-Benz (33,647), Jaguar (34,600) |

Segments here come from the observed prices, not from assumed brand reputation. There is a clear price gap between Mazda (about 10,653) and Saab (about 15,223). Mercury (1 car) and Chevrolet (3 cars) have very small samples, so treat their averages with caution.

## 6. Market Opportunities

1. **Performance-efficiency gap.** No vehicle in the dataset combines at least 100 horsepower with at least 30 combined MPG. A car in that space would have no direct competitor here.
2. **Balanced mid-range vehicles.** 22 vehicles have horsepower and combined MPG at or above the dataset medians (95 hp and 27 MPG). They average about 10,887, and Toyota offers the most (8 vehicles), followed by Peugeot (3).
3. **Affordable performance.** Nissan, Toyota, Mitsubishi, Dodge and Plymouth already offer 145 to 200 hp below 20,000, mostly in hatchbacks. This is a competitive value segment.
4. **Premium body styles.** Convertibles and hardtops command the highest prices but make up only 14 of 205 vehicles, so the segment is small but high-priced.
5. **Diesel.** Diesel gives better fuel economy and a slightly higher average price, yet it appears in only 20 vehicles.

## 7. Business Recommendations

- **Budget brands:** compete on fuel efficiency and low weight. Hatchbacks show this works, with the lowest prices and the highest MPG.
- **Mid-range brands:** target the balanced group (about 95 hp or more with about 27 MPG or more) at roughly 11,000, where Toyota already leads.
- **Premium brands:** price on brand and luxury value as well as horsepower, as Mercedes-Benz and BMW do. Engine power alone does not explain their prices.
- **All brands:** invest in lighter and more efficient engines, since both weight and power reduce fuel economy.
- **Product planners:** consider a model that pairs solid performance with good fuel economy at a mid-range price, since the data shows an unfilled gap.

## 8. Conclusion

Price in this dataset is driven mainly by engine size, curb weight and horsepower, and all three trade off against fuel efficiency. Manufacturers fall into clear budget, mid-range and premium groups, and body style strongly affects price. The most promising opportunity is a vehicle that delivers solid performance with good fuel economy at a mid-range price.

**Limitations.** Correlation shows association, not causation, and Pearson correlation captures only linear relationships. Several groups are small (diesel, convertible, hardtop, rear-engine, and single-car makes), so these findings suggest direction rather than prove it. Also, `curb-weight` appears to be in pounds in this dataset.
