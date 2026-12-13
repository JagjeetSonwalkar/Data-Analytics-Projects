# 🛒 Superstore Sales — Exploratory Data Analysis

EDA on 4 years of order data (Jan 2016 – Dec 2019; 9,994 rows × 21 columns) to understand sales, profit, customers, regions and where money is lost.

## Objectives
Clean the data, profile it automatically, analyse sales and profit by category, segment and region, find loss-making orders, study discount vs profit and detect outliers.

## Data Cleaning
| Issue | Action |
|---|---|
| 11 missing Postal Codes (Burlington) | Column dropped rather than filled with misleading values |
| 8 duplicate order rows | Removed |
| Returns table: 801 rows, 504 exact duplicates | Reduced to 297 unique returned orders |
| 3 `NorthEast` labels for New York City | Flagged for standardisation to `East` |

## Key Findings
- **Technology** has the highest category sales, then Furniture and Office Supplies.
- **Phones** and **Chairs** each exceed ~$325K in sales.
- **Consumer** is the largest segment (~$1.16M).
- Regions: West ~$725K, East ~$679K, Central ~$501K, South ~$392K.
- ~**1,871 negative-profit orders**; profit ranges about −$6,600 to +$8,400.
- Discounts reach 60–80% and need further study against profit.
- Sales and profit are long-tailed, so outliers matter.

## Notebooks & Outputs
| File | Purpose |
|---|---|
| `01_data_cleaning_and_eda.ipynb` | Cleaning, statistics, visualisation |
| `02_automated_profiling.ipynb` | ydata-profiling reports |
| `reports/Superstore_EDA_Report.pdf` | Written report |
| `reports/ydata_profiling_output/` | HTML profile of orders, people, returns |

## Visuals
Sales by category / sub-category / segment / region · Sales vs Profit · Discount vs Profit · distributions · correlation heatmap · outlier plots.

## Next Steps
Quantify profit lost to discounting, test regional differences statistically, build a Power BI dashboard.

## Tools
Python · pandas · NumPy · Matplotlib · Seaborn · ydata-profiling · Jupyter · Excel
