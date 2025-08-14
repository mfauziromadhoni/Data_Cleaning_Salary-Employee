# Data Cleaning Project with Power Query

## Overview
This project documents a data cleaning process performed in Microsoft Excel using **Power Query**.  
The main objective was to transform a raw dataset of job listings into a clean, structured format suitable for detailed analysis and visualization.

The cleaning process addressed common data quality issues such as:
- Inconsistent formatting  
- Missing values  
- Irrelevant information  

As a result, the final dataset became accurate, consistent, and reliable for analytical purposes.

---

## Methodology
The cleaning was carried out using a structured workflow in the **Power Query Editor**.

### 1. Data Ingestion
- Imported raw data from a CSV file into Power Query.  
- Used **Data > Get Data > Launch Power Query Editor**.  
- Loaded the file through **New Source > File > CSV**.

### 2. Column Selection & Initial Assessment
- Reviewed dataset structure and content.  
- Identified key columns for analysis (e.g., job title, salary estimate, location, size).  
- Removed duplicate records to ensure data integrity.

### 3. Salary Data Transformation
- **Numeric Extraction**: Isolated salary values from text using **Transform > Extract > Text Before Delimiter**.  
- **Min/Max Calculation**: Created separate columns for minimum and maximum salaries using **Add Column > Column From Examples**.  
- **Data Type Standardization**: Converted salary columns to currency format and adjusted values by multiplying by 1,000.

### 4. Job Role Categorization
- Created a custom column called `Roll Type` using **Add Column > Custom Column**.  
- Applied conditional logic to categorize roles into:
  - Data Scientist  
  - Data Analyst  
  - Data Engineer  
  - Machine Learning Engineer  
  - Other

### 5. Location Data Cleansing
- **Filtering**: Removed irrelevant or missing entries (e.g., `-1`, `Unknown`) from the size column.  
- **Column Splitting**: Split the location column into `City` and `State` using a comma delimiter.  
- **Value Replacement**: Corrected inconsistent state names or abbreviations.  
- **Text Formatting**: Trimmed extra spaces from text fields.  
- **Data Merging**: Joined with an external table containing full state names for better readability.

---

## Final Output
The result is a **clean and well-structured dataset** ready for:
- Business intelligence dashboards  
- Data visualization  
- Statistical analysis  

This cleaning process ensures the dataset is consistent, accurate, and optimized for decision-making.
