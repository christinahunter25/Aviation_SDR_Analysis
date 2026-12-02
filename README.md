# Aviation Service Difficulty Report Analysis
**Excel | SQLite | Power BI Desktop**

## Executive Summary
   Flight schedule disruptions contribute to increased operational costs and possible aircraft downtime. This analysis of the Federal Aviation Administration (FAA) Service Difficulty Reports (SDRs) from 2021 through 2025 identifies aircraft systems and components most frequently associated with unscheduled landings and aborted takeoffs across all aviation covered by the FAA. Analysis was conducted by first filtering each category by most common Joint Aircraft System/Component (JASC) Code and reviewing the most common associated parts for these SDRs for further investigation. For unscheduled landings, the filters, ducts, engines, and hydraulic lines were identified as potential priorities. For aborted takeoffs, the warning lights (mostly exterior doors), warning messages (mostly exterior doors), engines, and brakes were identified as potential priorities. While SDR volume does not necessarily represent unique events or actual failure rates, these findings provide a foundation for prioritizing reliability improvements. Recommended next steps include conducting component-level failure analysis, evaluating trends by aircraft manufacturer or operator, and incorporating operational data to calculate normalized failure rates. These efforts could support targeted manufacturing and maintenance improvements, reduce operational disruptions, and enhance aircraft reliability and safety. 

## Business Problem
There are increased costs to flights that do not follow the planned schedule, in terms of time and money. The two categories this analysis focuses on is unscheduled landing SDRs, which is typically the highest amount of SDRs submitted compared to other precautionary codes, and aborted takeoff SDRs, which usually result in a return to base to determine the cause in order to avoid a worse incident. Within these two categories, the analysis seeks to identify which aircraft components and systems, as classified by JASC codes, are most frequently associated with unscheduled landings and aborted takeoffs.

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
   This analysis focuses on SDRs submitted between 2021 and 2025. As seen below, the number of SDR's submitted is in the 60,000 range and has increased since 2023. However, it is unknown if this is due to an increase in component issues or better SDR reporting performance.
   
   <p align="center">
    <img src="Images/SDR%20Total%20Count%202021%20to%202025.png" width="75%".>
    </p>
    
### Unscheduled Landing SDRs

   The first focus for analysis was unscheduled landings as this category far exceed the other precautionary action codes submitted in SDRs   .
   
   <p align="center">
    <img src="Images/SDR%20Number%20of%20Precautionary%20Procedure%202021%20to%202025.png" width="75%".>
    </p>

   An important limitation of this analysis is the potential for multiple SDR submissions associated with a single event. If multiple components or systems contributed to the same aborted takeoff or unscheduled landing, separate SDRs may have been submitted for each affected component or system. Consequently, the total number of SDRs does not necessarily represent the number of unique events.

   Unscheduled Landing SDRs had the following JASC Codes in the top three positions each year: 
- 7200 (Components for fuel-air mixture/components to transmit power to propeller shaft/bird strikes) [Multiple Years]
- 2120 (Induct and distribute air systems) [Multiple Years]
- 2910 (Main system for hydraulic fluids) [Multiple Years]
- 2100 (Miscellanious parts not associated with air conditioning or pressurization codes/Parts furnishing means of treating air in fuselage)
- 3610 (Parts delivering large volumns of compressed air to conditioning and pressurization systems, not regulator or shutoff valves)

<p align="center">
    <img src="Images/2021%20Unscheduled%20Landings%20SDRs%20Filtered.png" width="40%".>
    <img src="Images/2022%20Unscheduled%20Landings%20SDRs%20Filtered.png" width="40%".>
    </p>
<p align="center">
    <img src="Images/2023%20Unscheduled%20Landings%20SDRs%20Filtered.png" width="40%".>
    <img src="Images/2024%20Unscheduled%20Landings%20SDRs%20Filtered.png" width="40%".>
    </p>
<p align="center">
    <img src="Images/2025%20Unscheduled%20Landings%20SDRs%20Filtered.png" width="400".>
    </p>

   Overall, the number of SDRs associated with unscheduled landings exhibits an upward trend. Of the five most frequently reported JASC codes, three (7200, 2120, and 2910) demonstrate increasing trends in report volume. JASC Code 2100 remained relatively consistent at approximately 10 SDRs in 2021, 2024, and 2025, but experienced a significant spike in 2022 and 2023, reaching approximately 65 reports annually. The underlying factors contributing to this spike may warrant further investigation. In contrast, JASC Code 3610 exhibits a slight downward trend over the five-year analysis period.

 <p align="center">
    <img src="Images/Unscheduled%20Landings%20SDR%20Trends%202021-2025.png" width="75%".>
    </p>

   JASC Codes 7200, 2120, and 2910 have both multi years in the top three as well as an increasing trend in SDR reporting. Breaking down the parts associated with these three codes for unscheduled landing show the most attention for correction or improvement should be given to the following parts:
   - Filter
   - Duct
   - Engine
   - Hydraulic Line

 <p align="center">
    <img src="Images/Part%20Names%20Unscheduled%20Landings.png" width="75%".>
    </p>

### Aborted Takeoff SDRs

   The next precautionary action code selected for analysis is aborted takeoffs, as this category consistently ranks among the most frequently reported precautionary actions in SDR submittions. Aborted takeoffs warrant particular attention due to the elevated operational risks associated with the takeoff phase of flight, during which limited time and altitude may constrain recovery options in the event of a system or component malfunction.

Aborted Takeoff SDRs had the following JASC Codes in the top three positions each year:
- 5270 (System to indicated if exterior doors are closed and latched) [Multiple Years]
- 7200 (Components for guel-air mixture/components to transmit power to propeller shaft/bird strikes) [Multiple Years]
- 3240 (Brake system miscellaneous parts, not brake assembly/master cylinder/power valve/anti-skid system) [Multiple Years]
- 2421 (Engine driven components that generated Alternate Current (AC))
- 2700 (Components allowing manual control of flight attitude characteristics)
- 6700 (General report of rotorcraft control systems)
- 7830 (Componenets at turbo-jet engine exhaust tailpipes to direct engine thrust forward for deceleration)

<p align="center">
    <img src="Images/2021%20Aborted%20Takeoff%20SDRs%20Filtered.png" width="40%".>
    <img src="Images/2022%20Aborted%20Takeoff%20SDRs%20Filtered.png" width="40%".>
    </p>
<p align="center">
    <img src="Images/2023%20Aborted%20Takeoff%20SDRs%20Filtered.png" width="40%".>
    <img src="Images/2024%20Aborted%20Takeoff%20SDRs%20Filtered.png" width="40%".>
    </p>
<p align="center">
    <img src="Images/2025%20Aborted%20Takeoff%20SDRs%20Filtered.png" width="400".>
    </p>

Overall, the number of SDRs associated with Aborted Takoffs exhibits an very slight upward trend. Of the seven most frequently reported JASC codes, three (5270, 7200, and 2910) demonstrate increasing trends in report volume. JASC Codes 3240, 2421, 6700 exhibits a slight upward trend. JASC Code 2700 remained relatively consistent at approximately 4-7 SDRs in 2021, 2024, and 2025, but experienced a spike in 2022 and 2023, reaching 17-18 reports annually. The underlying factors contributing to this spike may warrant further investigation. In contrast, JASC Code 7830 exhibits a slight downward trend over the five-year analysis period.

<p align="center">
    <img src="Images/Aborted%20Takeoff%20SDR%20Trends%202021-2025.png" width="75%".>
    </p>

JASC Codes 5270, 7200, and 3240 have both multi years in the top three as well as an increasing trend in SDR reporting. Breaking down the parts associated with these three codes for unscheduled landing show the most attention for correction or improvement should be given to the following parts:
   - Warning Light
   - Warning Message
   - Engine
   - Brake

 <p align="center">
    <img src="Images/Part%20Names%20Aborted%20Takeoffs.png" width="75%".>
    </p>

Of the two categories, the only common JASC Code is 7200. This is possibly due to this category being the catch all if the issue doesn't fit a more precise code and due logging of bird strikes, which cannot be controlled for in the manufacturing process. 

## Next Steps
   In order to help reduce the number of unscheduled landings and aborted takeoff from a manufacturing/maintenance perspective, the following parts should be the focus of improvements:
   
   - Unschedules Landings
     - Filter
     - Duct
     - Engine
     - Hydraulic Line
   
   - Aborted Takeoffs
     - Warning Light (Mostly associated with Aircraft Exterior Doors)
     - Warning Message (Mostly associated with Aircraft Exterior Doors)
     - Engine
     - Brake

   Each of these parts are components of larger systems and thus each part could be a focused analysis on its own. Alternatively, there are lots of parts within an engine that could cause the failure. In this case there is a need for more descriptive data on the part within the engine that failed in order to see if there is a common cause. This level of detail is not categorized in the FAA SDR report. Some more information can be gleamed from the description but this entry is non-standard and thus harder to ensure completeness of data.  

   As this analysis covered all aviation under FAA, a narrower approach could be to filter the reports by Airline Operators or Aircraft Manufacturers for more specific recommended actions for the associated operator or manufacturer. If internal data of an operator or manufacturer was available, trend analysis of number of issues to the relative overall successful flights may give more guidance of the most pressing issues affecting thier specific aircraft.

   From the initial analysis, an additional area that could be further investigated is the spike in SDRs for JASC Code 2100 for Unscheduled Landing SDRs and JASC Code 2700 for Aborted Takeoff SDRs for 2022 and 2023. This is interesting as there was no uptick in SDR reporting for those two years (those were the years of the lowest number of overall SDR reports). 
