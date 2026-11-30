# Aviation Service Difficulty Report Analysis
**Excel | SQLite | Power BI Desktop**

## Executive Summary
 

## Business Problem
This analysis looks at the main causes by JASC code of Unscheduled Landing and Aborted Takeoffs. 

## Methodology
- Gather Data
  - SDR data was downloaded from FAA's Download Service Difficulty Reports (SDR) by Year website:
    - https://www.faa.gov/av-info/download_SDR
  - FAA SDRS Look Up Tables Zipfile was downloaded from:
    - https://sdrs.faa.gov/
  - Air Operator Codes and Associated Names tables for Part 91, Part 121, Part 125, Part 129, Part 133, Part 135, and Part 137 were downloaded from:
    - https://www.faa.gov/av-info/air-operator-far-search
  - Part 145 Codes and Associated Names for U.S. Service Stations table was downloaded from:
    - https://www.faa.gov/av-info/facility-dashboard
- Excel:
  - Added together all the Part tables to create one Manufacturer Look Up table
  - Removed apostraphies 
- SQL:
  - Appended 2021 through 2025 SDR tables, keeping only 28 desired columns of 76 total columns
  - Amended any Null Operator Designator values to 'Unknown'
  - Added column for Operator Name to decipher Operator Code
  - Used Right Join to create a Distinct Manufacturer Table based on the Aircraft Make and Part Make in the SDR2021to2025 Table and amended any Null values to 'No SDR Name Given'
- Power BI:
  - Imported SDR2021To2025, DistinctManufacturerLookUp, JASC_LookUp, NatureofCondictionLookUp, PrecautionCodeLookUp, ReceivingRegionCodeLookUp, and SubmitterTypeLookUp tables to create the following Model:
  - ![Aviation_SDR_Analysis](SDR%20Analysis%20Model.png)
  - Created reports to display Total Number of SDRs per year, Breakdown of Precautionary Procedures per year, Per year pages for Aborted Takeoff breakdown per JASC Code and associated Trends page, Per year pages for Unscheduled Takeoffs breakdown per JASC Code and associated trends page.

## Skills
- SQL: Add Columns, Aggregate Values
- Power BI: Visualization, Conditional Formatting, DAX

## Results & Recommendations
Based on the results of the queries, seen below, the top 5 states EV charging infrastructure should be focused on is California, District of Columbia, Hawaii, Washington, and Oregon as they have the highest range of EV and PHEV adoption from 2.43% to 4.52%.

![Column Chart: % EV and PHEV Adoption over 1%](Percent%20EV%20and%20PHEV%20Adoption%20over%201%25.png)
![Table: EV and PHEV Adoption](Table%20EV%20and%20PHEV%20Adoption%20by%20State.png)

## Next Steps
One limitation is that this recommendation is based on one year's worth of data. A better approach would be to gather multiple years' worth of data to see the trends over time for each state. This will give a better indication of adoption growth trends across all states and not just only those states with greater amount of vehicles at the current time. 

## Original Problem Set
6. Aircraft Maintenance Reliability Analysis

Maintenance analytics · Engineering reliability

Examine reported aircraft component malfunctions and defects across manufacturers, models, and systems.
- Business questions: Which components generate the most difficulty reports? Which aircraft systems show increasing reports?
- SQL: Multi-table joins, JASC component classification, frequency trends, window functions.
- Power BI: Aircraft system reliability indicators, manufacturer comparisons, defect trends.
- Data: FAA Service Difficulty Reports — Downloadable historical malfunction and defect records.
