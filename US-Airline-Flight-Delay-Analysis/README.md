# ✈️ US Airline Flight Delay Analysis (2015)

End-to-end analytics on **5.8M+ US domestic flights**: MySQL for storage and analysis, Power BI + DAX for the dashboard.

![Dashboard](Dashboard/Dashboard%20SS.png)

## Business Questions
- Which airlines have the highest delay rates?
- Which months and days of the week are worst?
- What causes delays most?
- How do airlines and airports compare on cancellations?

## Key Findings
| Metric | Value |
|---|---|
| Delay rate | 17.59% |
| Cancellation rate | 1.54% |
| On-time performance | 80.87% |
| Worst airline | Spirit Air Lines |
| Worst / best day | Thursday / Saturday |
| Worst month (avg delay) | June |

## Workflow
```
Raw CSV → MySQL → Cleaning → SQL analysis → Pre-aggregation → Power BI → DAX → Dashboard
```

## What I Did
- **Data engineering:** designed a normalized MySQL schema (`flights`, `airlines`, `airports`); loaded ~5.8M rows and solved real import issues.
- **SQL:** JOINs, CTEs, window functions, `RANK()`, conditional aggregation, `CASE WHEN`; delay-rate, cancellation-rate and root-cause queries.
- **Power BI:** pre-aggregated tables for speed; DAX measures (see `PowerBI/DAX_Measures.txt`); KPIs for total, delayed, cancelled and on-time flights, delay rate by airline/month/weekday and average delay by cause.

## Structure
```
US-Airline-Flight-Delay-Analysis/
├── Data Source/      airlines.csv · airports.csv  (flights file is too large for GitHub)
├── SQL/              Airline Flight SQL File.sql
├── PowerBI/          .pbix + DAX_Measures.txt
├── Dashboard/        Dashboard SS.png
└── documentation/    Airline_Flight_Delay_Case_Study.md
```
> The 2015 flights dataset is on Kaggle ("2015 Flight Delays and Cancellations"). <!-- TODO: confirm and add link -->

## Tools
MySQL · SQL · Power BI · DAX · Power Query
