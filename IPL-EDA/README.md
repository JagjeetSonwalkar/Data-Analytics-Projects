# 🏏 IPL EDA — What Decides an IPL Match?

Exploratory analysis of every IPL match from 2008 to 2026 (1,212 matches, 288,226 balls). Six clear questions, each answered with numbers, charts and uncertainty ranges.

**Report:** [outputs/IPL_EDA_Report.pdf](outputs/IPL_EDA_Report.pdf) · **Dashboard:** [PowerBI_dashboard/ipl.pbix](PowerBI_dashboard/ipl.pbix)

## Findings

| Question | Answer |
|---|---|
| Does winning the toss help? | Barely: toss winners won 51.7% (95% CI 48.8–54.5%). Those who chose to **field** won 55.0%; those who chose to **bat** won 45.1% |
| How has scoring changed? | Avg first-innings score 161 (2008) → 189 (2026); sixes per match 10.7 → 18.4, mostly since 2023 |
| Which phase decides matches? | Death overs: winners score 11.2 runs/over vs 9.4 for losers; middle overs nearly as important |
| Do venues matter? | Only 5 of 16 venues differ clearly from average. Chinnaswamy and Mohali favour batters; Chennai and Lucknow favour bowlers |
| Is chasing better now? | Chasing wins ~55% and has not changed (54.6% for 2008–16, 54.8% for 2017–26) |
| Top players | Most runs: V Kohli (9,040). Most wickets: YS Chahal (228) |

## Charts
![Toss decision](images/q1_toss_by_decision.png)
![Scoring by season](images/q2_scoring_by_season.png)
![Match phases](images/q3_phases.png)
![Venues](images/q4_venues.png)
![Chasing](images/q5_chasing_by_season.png)

## Method
- **Cleaning:** unified team names via an alias table, filled missing values with meaning (e.g. "none" for no wicket), removed duplicates, dropped unused columns, engineered features (phase, chase result, toss result).
- **Rules:** super overs excluded from scoring; venues need ≥20 matches; players need ≥500 balls; small samples reported with 95% margin of error.

## Data
Kaggle: [IPL dataset 2008–2025](https://www.kaggle.com/datasets/maratheabhishek/ipl-dataset-2008-to-2025). Raw and cleaned CSVs are included in `data/`. 2026 is a partial season (43 matches).

## Structure
```
IPL-EDA/
├── data/                raw CSVs + cleaned_data/
├── src/                 cleaning_the_data.ipynb · ipl_story.ipynb
├── images/              chart PNGs
├── outputs/             IPL_EDA_Report.pdf
└── PowerBI_dashboard/   ipl.pbix
```

## Run
```bash
pip install pandas numpy matplotlib seaborn jupyter
```
Run `src/cleaning_the_data.ipynb`, then `src/ipl_story.ipynb`, top to bottom.

## Limits
~60–75 matches per season means single seasons are noisy; venue effects mix pitch, weather, dew and home advantage; results show patterns, not causes.

## Tools
Python · pandas · NumPy · Matplotlib · Seaborn · Jupyter · Power BI
