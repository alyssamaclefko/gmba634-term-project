# What hospital ownership should the hospital board study first to learn from highly rated hospitals?

## Who decides what
The advisor to the regional health system board identifies which hospital ownership to study.

## Data
- Publisher: Centers for Medicare & Medicaid Services (CMS)
- Link: https://data.cms.gov/provider-data/dataset/xubh-q36u
- Date accessed: November 30, 2026
- License or terms: Not confirmed. The dataset metadata has no license field, and no license text was found on the portal.
- Repo rule: LINK ONLY

## What one row means
Each row is the current rating of one hospital facility as of November 2026.

## What I did in my tool (Excel or Tableau)
- Columns I kept: Facility ID, Facility Name, State, Hospital Type, Hospital Ownership, Hospital overall rating (the CMS overall star rating, 1 to 5)
- Filters: I deleted the 2,269 rows where Hospital overall rating was Not Available, so only hospitals rated 1 to 5 stay
- Pivot: rows Hospital Ownership, columns none, values Average of Hospital overall rating and Count of Facility Name
- Rows after my filters: 3,166
- Check pivot: I expected 3,166 and found 3,166
- Pivot file: analysis/hospital-star-ratings-pivot.csv

## What the numbers show
```
Row Labels                                   Average of Hospital overall rating  Count of Facility Name
Government - Federal                         2.92                                12
Government - Hospital District or Authority  2.92                                229
Government - Local                           2.93                                177
Government - State                           2.87                                38
Physician                                    3.50                                18
Proprietary                                  2.79                                498
Tribal                                       4.33                                3
Veterans Health Administration               4.16                                112
Voluntary non-profit - Church                3.37                                216
Voluntary non-profit - Other                 3.30                                240
Voluntary non-profit - Private               3.31                                1623
Grand Total                                  3.21                                3166
```

## My finding
As of November 2026, the Veterans Health Administration (VA) hospitals combine a high average rating (4.16 stars) with a large sample (112 hospitals).

## What this data cannot show
This data cannot show the number of patients who provided feedback or the impact of hospitals not rated within each ownership group.

## What I checked
D4 tested my two finding numbers, 4.16 and 112, and both passed. Before, my pivot showed Sum of Hospital overall rating, and I changed it to Average. My first sentence had no date and used the banned word best-rated, so I added November 2026 and removed it. I also removed "consistently" and a claim about what the board would learn, because my pivot cannot show those. My file had 5,435 rows, I removed 2,269 with no rating, and I expected 3,166 rows in my check pivot and found 3,166.

## Number trail
See analysis/number-trail.md
