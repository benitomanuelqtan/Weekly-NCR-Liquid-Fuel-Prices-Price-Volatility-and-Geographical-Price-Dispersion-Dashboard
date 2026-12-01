# Data Dictionary
## DOE NCR Fuel Price Analysis

### 1. Overview

This document describes the variables, field definitions, data types, and measurement units used in the datasets for the DOE NCR Fuel Price Analysis Dashboard.

The data dictionary serves as a reference for understanding the structure and meaning of the dataset, ensuring consistency in data interpretation and analysis.

### 2. Dataset Information

| Dataset | Description |
|---|---|
| `doe_ncr_fuel_prices_original.csv` | Original dataset collected from the Department of Energy (DOE) fuel price monitoring reports. |
| `doe_ncr_fuel_prices_used.csv` | Processed dataset used for analysis and dashboard development. |

### 3. Scope of Analysis

The analysis covers the following fuel products:

- RON 91
- RON 95
- Diesel

The geographical scope is the National Capital Region (NCR), Philippines.

The dataset includes fuel price information from different retail companies and locations, subject to the coverage of the source reports.

### 4. Variable Definitions

Document each column appearing in your CSV files using the following format:

| Variable | 	Type |	Description |
| ---------- | ---------- | ---------- |
| week_start | date | Starting date of the week report |
| week_end | date | End date of the week report |
| week_label | text | Duration of the week report |
| area | text | Cities in respect of fuel retailer brands in NCR |
| product | text | Product Identifiers/Fuel types
| company | text | Retail Companies of Liquid Fuels in NCR
| low_price | decimal | Lowest liquid fuel price in fuel types and brands |
| high_price | decimal | Highest liquid fuel price in fuel types and brands |
| average | decimal | Average liquid fuel price in fuel types and brands |


### 5. Data Classification

The variables may be classified into the following categories:

**A. Identification Variables**
- Retail company
- City or municipality
- Fuel product

**B. Time Variables**
- Price monitoring date
- Week or reporting period

**C. Numerical Variables**
- Fuel price
- Price increase
- Price decrease
- Price Average

### 6. Data Preparation and Transformation

The processed dataset may contain modifications made during preparation for dashboard development, such as:

- Removal of repeated headers and unnecessary rows.
- Standardization of company and fuel product labels.
- Organization of price records by reporting period.
- Conversion of numerical values into appropriate data types.
- Preparation of variables for PivotTables and dashboard visualizations.

Only document transformations actually performed.

### 7. Measurement and Interpretation

All fuel prices should be interpreted in Philippine pesos per liter (₱/L), where applicable.

Price changes and geographical price differences should be interpreted according to the reporting periods and locations represented in the dataset.

### 8. Data Source

Department of Energy (DOE), Philippines.

Source: DOE Fuel Price Monitoring Reports.

The original source reports should be consulted when validating or interpreting the dataset.

---

*End of Data Dictionary*
