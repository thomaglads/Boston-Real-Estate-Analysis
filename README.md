# Boston Real Estate Market Analysis

## Project Overview

This project analyzes property assessment data from the City of Boston to identify trends in property values across different neighborhoods. The goal was to take a large, raw dataset and transform it into a clear, interactive dashboard that provides actionable insights into the local real estate market.

The entire data analysis workflow was performed, from data acquisition and cleaning in Python to final visualization in Power BI.

## Interactive Dashboard

Below is a screenshot of the final Power BI dashboard, which summarizes the key findings of the analysis.

Final Power BI Dashboard
<img width="1342" height="751" alt="image" src="https://github.com/user-attachments/assets/3f5d50fd-034f-401e-99da-a6c40ad3ce5c" />

# Key Findings
* **Significant Value Disparity Across Neighborhoods:** The analysis reveals a stark contrast in average property values across Boston. The dashboard clearly visualizes which neighborhoods command the highest market values, offering a clear hierarchy of the local real estate landscape.

* **Identification of Key Market Drivers:** Using the interactive slicers, the report demonstrates that property type (LU_DESC) and age (YR_BUILT) are significant drivers of value. Users can dynamically filter the data to isolate specific market segments, such as modern condos versus older single-family homes.

* **High-Level Market Overview:** The Key Performance Indicator (KPI) cards provide an immediate, data-driven summary of the entire market, including the total assessed value, average living area, and the total number of properties analyzed.

## Data Source

The dataset used for this analysis is the publicly available Property Assessment data for the fiscal year 2025.

* **Source:** [Analyze Boston - City of Boston's Open Data Hub](https://data.boston.gov/)
* **Dataset:** `fy2025-property-assessment-data_12_30_2024.csv`

## Tools Used

* **Data Cleaning & Analysis:** Python (with Pandas and Matplotlib libraries)
* **Dashboarding:** Microsoft Power BI
