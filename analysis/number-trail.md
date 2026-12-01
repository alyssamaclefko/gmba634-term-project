# Number trail

Every number in my findings has a row here. Years and dates do not need a row.

| Page | Number or range | Dataset | Filter | Pivot rows / columns / values | Where in your tool (sheet and cell, or Tableau worksheet) |
|---|---|---|---|---|---|
| datasets/barge-rates.md | 11.85 | Grain barge shipping rates by week (BTS) | none | rows measure1, columns year, values Average of value1 | sheet barge-rates-pivot, cell H5 |
| datasets/barge-rates.md | 36.05 | Grain barge shipping rates by week (BTS) | none | rows measure1, columns year, values Average of value1 | sheet barge-rates-pivot, cell H11 |
| datasets/kev-ransomware-vendors.md | 7 | Known exploited software vulnerabilities (CISA) | knownRansomwareCampaignUse = Known | rows vendorProject, columns Year, values Count of cveID | sheet Sheet2, cell F5 (Microsoft, 2025) |
| datasets/kev-ransomware-vendors.md | 3 | Known exploited software vulnerabilities (CISA) | knownRansomwareCampaignUse = Known | rows vendorProject, columns Year, values Count of cveID | sheet Sheet2, cell F6 (Fortinet, 2025) |
| datasets/kev-ransomware-vendors.md | 2 | Known exploited software vulnerabilities (CISA) | knownRansomwareCampaignUse = Known | rows vendorProject, columns Year, values Count of cveID | sheet Sheet2, cell F7, F8, F9, F19, F30 (SonicWall, Oracle, Ivanti, Mitel, SAP, 2025) |
| datasets/hospital-star-ratings.md | 4.16 | Hospital quality ratings (CMS) | Hospital overall rating is not Not Available (rows deleted) | rows Hospital Ownership, values Average of Hospital overall rating and Count of Facility Name | pivot sheet, cell B11 (row Veterans Health Administration, column Average of Hospital overall rating); saved in analysis/hospital-star-ratings-pivot.csv |
| datasets/hospital-star-ratings.md | 112 | Hospital quality ratings (CMS) | Hospital overall rating is not Not Available (rows deleted) | rows Hospital Ownership, values Average of Hospital overall rating and Count of Facility Name | pivot sheet, cell C11 (row Veterans Health Administration, column Count of Facility Name); saved in analysis/hospital-star-ratings-pivot.csv |
