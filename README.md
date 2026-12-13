# 📊 Data Analytics Projects

Six end-to-end analytics projects covering SQL, Power BI dashboards and Python EDA. Each folder has its own README with objectives, method, findings and tools.

## Projects

| Project | Business question | Key result | Tools |
|---|---|---|---|
| [US-Airline-Flight-Delay-Analysis](US-Airline-Flight-Delay-Analysis) | Which airlines, days and causes drive delays? | 5.8M flights; delay rate 17.59%, cancellation 1.54%; Spirit worst airline | MySQL, SQL, Power BI, DAX |
| [CabFlow_Analytics](CabFlow_Analytics) | Where does a ride-hailing business lose bookings? | 103,024 bookings; 62.09% success; 28.08% cancelled | Power BI, DAX, Excel |
| [IPL-EDA](IPL-EDA) | What decides an IPL match? | Toss alone is not decisive (51.7%); death overs separate winners | Python, pandas, seaborn |
| [EDA_on_Superstore_Sales_Data](EDA_on_Superstore_Sales_Data) | Where do sales and profit come from or leak? | 1,871 negative-profit orders; Technology leads sales | Python, ydata-profiling |
| [Healthcare_Management](Healthcare_Management) | How is a hospital performing? | 3-page KPI dashboard | Power BI, DAX, Power Query |
| [Insurance_Analysis](Insurance_Analysis) | How do premiums, coverage and claims compare? | Claims by status, age group, policy type | Power BI, DAX, Power Query |

## Tools & Techniques
- **BI:** Power BI Desktop, Power Query, DAX, data modelling, KPI cards, drill-through
- **SQL:** MySQL, normalized schema, JOINs, CTEs, window functions, `RANK()`, `CASE WHEN`, pre-aggregation
- **Python:** pandas, NumPy, Matplotlib, Seaborn, Jupyter, ydata-profiling
- **Analysis:** data cleaning, de-duplication, missing-value treatment, outlier detection, correlation, confidence intervals, KPI definition
- **Excel / CSV:** data preparation and source files

## Repository Layout
```
Data-Analytics-Projects/
├── US-Airline-Flight-Delay-Analysis/   SQL/ · PowerBI/ · Dashboard/ · documentation/
├── CabFlow_Analytics/                  PowerBI/ · Images/ · documentation/
├── IPL-EDA/                            src/ · data/ · images/ · outputs/ · PowerBI_dashboard/
├── EDA_on_Superstore_Sales_Data/       notebooks · Data/ · reports/
├── Healthcare_Management/              Data/ · PowerBI/
└── Insurance_Analysis/                 Data/ · PowerBI/
```

## How to Open
- `.pbix` files: Power BI Desktop (free, Windows).
- `.ipynb` notebooks: Jupyter or VS Code. Install `pandas numpy matplotlib seaborn`.
