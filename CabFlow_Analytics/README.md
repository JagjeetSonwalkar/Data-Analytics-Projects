# 🚖 CabFlow Analytics — OLA Ride Bookings (July 2024)

A 5-page Power BI dashboard analysing **103,024 ride bookings**: performance, vehicle economics, revenue, cancellations and ratings.

## Headline Numbers
| Metric | Value |
|---|---|
| Bookings | 103,024 |
| Booking value | ₹35M |
| Successful rides | 63,967 (62.09%) |
| Cancelled by driver | 17.89% |
| Cancelled by customer | 10.19% |
| "Driver Not Found" | 9.83% |
| Overall cancellation rate | 28.08% |

## Insights
- Driver-side failures (cancellations + no driver found) exceed customer cancellations.
- Auto rides average ~10 km versus ~25 km for every other vehicle type, a distinct short-trip segment.
- Cash and UPI dominate payments over cards.
- Driver and customer ratings are flat at ~4.0 across all 7 vehicle types.

## Dashboard Pages
1. **Overall** — KPI cards, booking-status pie, ride-volume trend, date filter
2. **Vehicle Type** — booking value, success value, distance for 7 categories
3. **Revenue** — by payment method, top 5 customers, daily distance
4. **Cancellation** — rate plus customer vs driver reasons
5. **Ratings** — driver and customer ratings by vehicle type

![Overall](Images/templates/overall.PNG)
![Cancellations](Images/templates/cancellations.PNG)

## Process
1. **Prepare (Excel/CSV):** structure fields, verify date range 01–31 July 2024, check formats.
2. **Model (Power BI + DAX):** measures for booking value, success rate, cancellation rate, average distance; calculated fields to split customer- vs driver-initiated reasons.
3. **Visualise:** five pages with slicers and KPI cards.

## Files
```
CabFlow_Analytics/
├── PowerBI/OLA - Dashborads.pbix
├── Images/templates/            page previews
├── Images/Dashborad Screenshort/
└── documentation/OLA_Dashboard_Case_Study.md
```

## Tools
Excel/CSV · Power BI Desktop · DAX
