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

| Variable Name | Data Type | Unit | Description |
|---|---|---|---|
| [Exact column name] | Text / Date / Decimal / Whole Number | Applicable unit | Explanation of what the variable represents. |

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
- Other calculated price indicators, if applicable

*Note: Include only variables that actually exist in your datasets.*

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
