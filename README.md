# Aviation Service Difficulty Report Analysis
**Excel | SQLite | Power BI Desktop

## Executive Summary
In this scenario, a fictional transportation research group is trying to understand the growth of EVs per state. This report will be used by a government transportation board to plan future charging infrastructure projects. In order to maximize use of the new infrastructure, the focus will be on the top states that already have a larger EV adoptions, specifically full Electric Vehicles (EV) and Plug-In Hybrid Vehicles (PHEV), as a percentage of total vehicle types. Based on the analysis, the top 5 states that would be good candidates for increase EV charging infrastructure is California, District of Columbia, Hawaii, Washington, and Oregon. Increased infrastructure could lead to greater adoption by these states that have already shown interest. As this data set only covers one-year, next steps would be to gather multiple year data to see if there is a growth trend over time for other states that may not currently have high levels but could grow.  
## Business Problem
Studies have shown that one obstacle to mass EV adoptions is the lack of charging station infrastructure. With a limited fund budget, the government transportation board want to maximize the usage of any infrastructure project to both remove this roadblock for EV adoption and best use taxpayers' funds. They want to know which 5 states any projects should be focused in. 
## Methodology
- SQL query clean the dataset by changing fields with numbers to integer from text and removed commas.
- SQL query to calculate the percentage of EV, PHEV, and percentage of both compared to the total vehicles.
- Power BI report to visually show top percentage of EV and PHEV adoptions by state. 
## Skills
- SQL: Add Columns, Aggregate Values
- Power BI: Visualization, Conditional Formatting, DAX
## Results & Recommendations
Based on the results of the queries, seen below, the top 5 states EV charging infrastructure should be focused on is California, District of Columbia, Hawaii, Washington, and Oregon as they have the highest range of EV and PHEV adoption from 2.43% to 4.52%.

![Column Chart: % EV and PHEV Adoption over 1%](Percent%20EV%20and%20PHEV%20Adoption%20over%201%25.png)
![Table: EV and PHEV Adoption](Table%20EV%20and%20PHEV%20Adoption%20by%20State.png)

## Next Steps
One limitation is that this recommendation is based on one year's worth of data. A better approach would be to gather multiple years' worth of data to see the trends over time for each state. This will give a better indication of adoption growth trends across all states and not just only those states with greater amount of vehicles at the current time. 

# Aviation Service Difficulty Report Analysis
Analysis on FAA Service Difficulty Reports (SDR)

## Process
- Excel
-- Removed apostrophes from Receiving District Office column as needed

## Original Problem Set
6. Aircraft Maintenance Reliability Analysis

Maintenance analytics · Engineering reliability

Examine reported aircraft component malfunctions and defects across manufacturers, models, and systems.
- Business questions: Which components generate the most difficulty reports? Which aircraft systems show increasing reports?
- SQL: Multi-table joins, JASC component classification, frequency trends, window functions.
- Power BI: Aircraft system reliability indicators, manufacturer comparisons, defect trends.
- Data: FAA Service Difficulty Reports — Downloadable historical malfunction and defect records.
