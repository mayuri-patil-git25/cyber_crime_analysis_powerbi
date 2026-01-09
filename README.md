# Cyber Crime Data Analysis Dashboard (Power BI)


---


## Project Overview
This project focuses on analyzing cyber crime data to identify trends, patterns, and key insights that can support cyber awareness, governance, and decision-making.  
The dashboard was developed using **Power BI** based on structured and cleaned datasets.


---


## Objectives
- Analyze cyber crime trends across different categories
- Identify high-impact crime types and affected areas
- Support data-driven decision-making for cyber safety initiatives
- Present insights in a clear and interactive visual format


--- 


## Tools & Technologies
- **Power BI** – Data visualization & dashboard creation
- **Power Query** – Data cleaning and transformation
- **Excel / CSV** – Data preprocessing
- **Basic Data Analysis Concepts**


---


## Project Workflow & Methodology


### 1️⃣ Data Collection
- Data was collected from **secondary sources** related to cyber crime reporting.
- The dataset represents **registered cyber crime cases in Maharashtra for the year 2023**.
- Data includes both **realistic and illustrative values** created for analytical and learning purposes.
- Key Columns Used: State, City, Date, Crime_Type, Device_Type, Victim_Gender, Reporting_Source, Case_Status


### 2️⃣ Data Preprocessing (Power Query)
Data cleaning and transformation were performed using **Power Query** in Power BI.

Key preprocessing steps included:
- Removed duplicate records to ensure data accuracy
- Handled null values by:
  - Removing rows where critical fields were missing  
  - Replacing nulls with appropriate default values where required
- Changed data types:
  - Converted date fields to **Date** format
  - Ensured numeric fields were properly formatted
- Standardized text columns:
  - Cleaned city names and crime categories
  - Ensured consistent capitalization and naming conventions
- Created a new calculated column:
  - **Report_Number** → a unique identifier assigned to each record for tracking and analysis


### 3️⃣ Data Visualization (Power BI)
An interactive dashboard was developed using **Power BI** to present insights clearly and effectively.

#### Visuals Used in the Dashboard:
- **KPI Card**
  - Total Registered Cyber Crime Cases 
- **Slicer Filters**
  - Device Type
  - Reporting Source
  - City
- **Line Chart**
  - Month-wise Cyber Crime Case Distribution 
- **Pie Chart**
  - Gender-wise Distribution of Victims
- **Column Chart**
  - Top 5 Cities Based on Number of Cases Registered
- **Waterfall Chart**
  - Distribution of Crime Types
- **Map Visualization**
  - City-wise Cyber Crime Case Distribution across Maharashtra


### The Dashboard Enables:
- Trend analysis over time
- Geographic comparison of cyber crime cases
- Easy filtering for focused insights
























