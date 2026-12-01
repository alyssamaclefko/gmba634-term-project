# Which vendors should a security manager focus on when patching exploitable ransomware vulnerabilities?

## Who decides what
The security manager decides which vendors to address first.

## Data
- Publisher: US Cybersecurity and Infrastructure Security Agency (CISA)
- Link: https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- Date accessed: November 30, 2026
- License or terms: CC0 (universal public domain), per the cisagov/kev-data GitHub README
- Repo rule: LINK ONLY

## What one row means
Each row is a vulnerability in a vendor based on the date CISA added it.

## What I did in my tool (Excel or Tableau)
- Columns I kept: cveID (the CVE ID, a public code for one vulnerability), vendorProject (the software vendor), dateAdded (the date CISA added it to the catalog), knownRansomwareCampaignUse (whether ransomware use is known), Year (a new column I made from dateAdded)
- Filters: knownRansomwareCampaignUse = Known
- Pivot: rows vendorProject, columns Year, values Count of cveID
- Rows after my filters: 362
- Check pivot: I expected 362 and found 362
- Pivot file: analysis/kev-ransomware-vendors-pivot.csv

## What the numbers show
```
Filter: knownRansomwareCampaignUse = Known
Count of cveID      Column Labels
Row Labels          2021           2022  2023  2024  2025  2026  Grand Total
Microsoft           36             54    6     10    7     4     117
Fortinet            3              5     1     2     3           14
SonicWall           5              3           1     2     2     13
Oracle                             9     1           2     1     13
Ivanti              3                    2     5     2           12
Adobe               1              8           2                 11
QNAP                               9                             9
VMware              5              2           1     1           9
Atlassian           3              2     2     1                 8
Apache              5              1     2                       8
Cisco               1              2     1     1           2     7
Citrix              3              1     2           1           7
Palo Alto Networks                 2           3           1     6
Synacor                            6                             6
Mitel                              1     2           2           5
Red Hat             1              3                             4
Veeam                              2     1     1                 4
RARLAB                             2     1           1           4
GIGABYTE                           4                             4
JetBrains                                1     1           2     4
Progress            1                    2     1                 4
F5                  2              1     1                       4
Accellion           4                                            4
SimpleHelp                                           1     2     3
Veritas                                  3                       3
SAP                 1                                2           3
Kaseya              1              2                             3
Qlik                                     2           1           3
SmarterTools                                               3     3
Cleo                                           2                 2
SolarWinds          1                                      1     2
IBM                                1     1                       2
PaperCut                                 1                 1     2
ConnectWise                                    1           1     2
Sophos              1                                1           2
Zoho                1                    1                       2
Linux                                          2                 2
Check Point                                    1           1     2
D-Link                             2                             2
Fortra                                   1           1           2
CyberPersons                                   2                 2
Drupal              1              1                             2
Zyxel                                    1     1                 2
Broadcom                                                   1     1
Synology                                                   1     1
PTC                                                        1     1
Sitecore                           1                             1
WebPros                                                    1     1
Meta                                                 1           1
Array Networks                                 1                 1
WSO2                               1                             1
dotCMS                             1                             1
Laravel                                  1                       1
CrushFTP                                             1           1
Langflow                                             1           1
WatchGuard                                           1           1
WebRTC                             1                             1
BeyondTrust                                                1     1
Samba                                    1                       1
Mozilla                                        1                 1
Jenkins                                        1                 1
DotNetNuke (DNN)    1                                            1
Rejetto                                        1                 1
Dasan                              1                             1
Intel                                    1                       1
PHP Group                                      1                 1
TerraMaster                              1                       1
PHP                                1                             1
GitLab              1                                            1
Webmin                             1                             1
Telerik                                  1                       1
Nx                                                         1     1
Quest                              1                             1
BQE                 1                                            1
TanStack                                                   1     1
VMware Tanzu                       1                             1
ForgeRock           1                                            1
Netwrix                                  1                       1
SysAid                                   1                       1
ZK Framework                             1                       1
Exim                1                                            1
NextGen Healthcare                             1                 1
Grand Total         84             132   43    44    31    28    362
```

## My finding
In 2025, CISA's catalog of known exploited ransomware vulnerabilities identified that Microsoft had the most with 7, Fortinet with 3 and a tie between Ivanti, SonicWall, Mitel, SAP, and Oracle with 2 for each vendor

## What this data cannot show
The data cannot show the importance of each vulnerability and does not take into account the level of risk that each one has. This could mean a vendor with only one vulnerability is still the highest risk on the list.

## What I checked
D4 tested my finding numbers, 7, 3 and 2, and each passed. Before, my pivot had the fields swapped (Count of vendorProject with one row per CVE ID), and I moved vendorProject to Rows and cveID to Values. My first sentence failed the scope check because it did not say the counts were only known ransomware vulnerabilities in CISA's catalog, so I added that. My file had 1,810 rows. I expected 362 rows in my check pivot and found 362.

## Number trail
See analysis/number-trail.md
