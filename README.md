# Aviation Service Difficulty Report Analysis
**Excel | SQLite | Power BI Desktop**

## Executive Summary
 

## Business Problem
There are increased costs to flights that do not follow the planned schedule, in terms of time and money. Two disruptions to the schedule this analysis focuses on is unscheduled landing, which is typically the highest amount of SDRs submitted compared to other precautionary codes, and aborted takeoffs, which usually result in a return to base to determine the cause in order to avoid a worse incident. Within these two categories, what parts or systems contribute the most to unscheduled landings and aborted takeoffs, in the context of the SDR's JASC Codes? 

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
    <p align="center">
    <img src="Images/SDR%20Analysis%20Model.png" width="75%".
    </p>
  - Created report pages focused on:
    -  Total Number of SDRs per year
    -  Breakdown of Precautionary Procedures per year
    -  Per year pages for Aborted Takeoff SDRs breakdown per JASC Code and associated Trends page
    -  Per year pages for Unscheduled Takeoff SDRs breakdown per JASC Code and associated trends page.
  - Created DAX measure to have correct JASC Code description display in the tool tip for the trends pages.

## Skills
- Excel: Combined multiple set of data, Ensured correct cell type (as indicated by apostraphies)
- SQL: Append Tables, Add Columns, Right Join, Data Cleaning (Null values)
- Power BI: Modeling, Visualization, DAX, Filter on multiple connected visuals

## Results & Recommendations
   This analysis focuses on SDRs submitted between 2021 and 2025. As seen below, the number of SDR's submitted is in the 60,000 range and has increased since 2023. However, it is unknown if this is due to an increase in issues or better SDR reporting performance.
   
   <p align="center">
    <img src="Images/SDR%20Total%20Count%202021%20to%202025.png" width="75%".>
    </p>

   Of the categories seen below, unscheduled landings far exceed the other precautionary codes submitted in SDRs and thus is the first focus.
   
   <p align="center">
    <img src="Images/SDR%20Number%20of%20Precautionary%20Procedure%202021%20to%202025.png" width="75%".>
    </p>

The next SDR precautionary code focused on is aborted takeoffs, as this is typically the next highest precautionary code SDR submitted. Aborted takeoffs also warrant focus as takeoffs have a higher risk regarding the whole the flight evolution due to the limited recovery time/altitude of being so close to the ground. 
One limitation to be aware of for these SDR's is that if there were multiple parts or systems that contributed to the same aborted takeoff or unscheduled landing, there may be multiple SDRs submitted for the same event. 

Unscheduled Landing SDRs, had the following JASC Codes in the top three positions each year: 
- 7200 (Components for Fuel-Air mixture/components to transmit power to propeller shaft/bird strikes)
- 2120 (Induct and distribute air systems)
- 2910 (Main System for Hydraulic Fluids)
- 2100 (Miscellanious Parts not associated with air conditioning or pressurization codes/Parts furnishing means of treating air in fuselage)
- 3610 (Parts delivering large volumns of compressed air to conditioning and pressurization systems, not regulator or shutoff valves)

<p align="center">
    <img src="Images/2021%20Unscheduled%20Landings%20SDRs%20Filtered.png" width="50%".>
    <img src="Images/2022%20Unscheduled%20Landings%20SDRs%20Filtered.png" width="50%".>
    </p>
<p align="center">
    <img src="Images/2023%20Unscheduled%20Landings%20SDRs%20Filtered.png" width="50%".>
    <img src="Images/2024%20Unscheduled%20Landings%20SDRs%20Filtered.png" width="50%".>
    </p>
<p align="center">
    <img src="Images/2025%20Unscheduled%20Landings%20SDRs%20Filtered.png" width="500".>
    </p>

Of these 5 JASC Codes over the past 5 years, 7200, 2120, and 2910 have an increasing trend. JASC Code 2100 was around 10 SDRs submitted for 2021, 2024, and 2025 but spiked in 2022 and 2023 to the mid 60s. The cause of this spike could warrant further investigation. JASC code 3610 has a slight decreasing trend for the last 5 years. 

## Next Steps

## Original Problem Set
6. Aircraft Maintenance Reliability Analysis

Maintenance analytics · Engineering reliability

Examine reported aircraft component malfunctions and defects across manufacturers, models, and systems.
- Business questions: Which components generate the most difficulty reports? Which aircraft systems show increasing reports?
- SQL: Multi-table joins, JASC component classification, frequency trends, window functions.
- Power BI: Aircraft system reliability indicators, manufacturer comparisons, defect trends.
- Data: FAA Service Difficulty Reports — Downloadable historical malfunction and defect records.
