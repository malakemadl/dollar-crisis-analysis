**3. Add the DAX measures (only if you rebuild the report)**
Copy the measures from 01_Project_Source_Code/Power_BI/DAX_Measures into a table named _Measures.

There is no API and no deployed web version; the deliverables are the files in this repository.

## Power BI dashboard (4 pages)
1. Overview - how far the dollar went and when the big jumps happened
2. Drivers - reserves, dollar inflows, external debt and foreign investment
3. Impact - inflation vs growth, GDP in dollars vs pounds
4. Parallel & Policy - parallel market gap and interest rate path

Open Dollar_Crisis_Analysis_Project.pbix with Power BI Desktop. The theme file and DAX measures are included.

## Key insights
- The pound lost value in steps linked to floats and devaluations, from 7.18 to 50.75 (about +607%).
- Inflation was higher than real GDP growth in every year from 2015 to 2025.
- GDP fell in dollars (476.8 to 365.3 bn, 2022 to 2025) but rose in pounds because of the exchange rate.
- The parallel market gap narrowed after the March 2024 float (55.5% to 2.4%, simulated series).
- Remittances are the main source of dollars; Suez Canal income fell about 62% from its peak.

## Limitations
- Monthly rates and the parallel market series are simulated.
- Data ends in June 2026.
- Results describe what happened together; they do not prove cause and effect.
