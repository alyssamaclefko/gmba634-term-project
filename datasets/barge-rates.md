# Which river location will have the lowest cost to ship through next season?

## Who decides what
The grain shipper will decide where to ship from based on the lowest cost.

## Data
- Publisher: US DOT Bureau of Transportation Statistics (BTS)
- Link: https://data.bts.gov/d/y5ut-ibwt
- Date accessed: November 30, 2026
- License or terms: Public Domain U.S. Government (https://www.usa.gov/government-works)
- Repo rule: LINK ONLY

## What one row means
One row is one location per week and the cost per ton for shipping that week.

## What I did in my tool (Excel or Tableau)
- Columns I kept: measure1 (the river location), year, value1 (the weekly barge rate in dollars per ton), units, id
- Filters: none
- Pivot: rows measure1, columns year, values Average of value1
- Rows after my filters: 2,884
- Check pivot: I expected 2,884 and found 2,884
- Pivot file: analysis/barge-rates-pivot.csv

## What the numbers show
```
Average of value1   Column Labels
Row Labels        2019   2020   2021   2022   2023   2024   2025   2026   Grand Total
Cairo-Memphis     9.80   8.05   10.90  21.92  12.89  11.18  11.85  15.29  12.69
Cincinnati        15.85  14.00  18.44  38.94  21.77  20.03  20.75  27.78  22.12
Lower Illinois    20.06  17.24  20.33  37.97  22.95  21.96  25.50  31.33  24.89
Lower Ohio        15.11  13.31  17.53  37.03  20.70  19.05  19.73  26.41  21.04
Mid-Mississippi   23.79  20.80  23.90  44.76  25.88  26.18  30.08  37.11  29.60
St. Louis         13.42  10.74  14.38  29.92  17.22  15.62  17.37  21.90  17.55
Twin Cities       26.90  27.51  29.06  50.86  31.98  32.19  36.05  46.29  35.52
Grand Total       16.40  15.04  18.50  36.47  21.28  20.21  22.22  28.77  22.44
```

## My finding
In 2025, Cairo-Memphis had the lowest average downbound grain barge rate of $11.85 per ton while Twin Cities had the highest at $36.05 per ton in the same time period

## What this data cannot show
The data does not address the missing data from both weeks with blanks as well as incomplete years. If this is not looked at correctly, a location with limited weeks or an incomplete year could skew the data.

## What I checked
D4 tested my two finding numbers, 11.85 and 36.05, and both passed. Before, my pivot showed Sum of value1, and I changed it to Average. I first took 15.29 from the 2026 column and corrected it to 11.85 from the 2025 column. I expected 2,884 rows in my check pivot and found 2,884.

## Number trail
See analysis/number-trail.md
