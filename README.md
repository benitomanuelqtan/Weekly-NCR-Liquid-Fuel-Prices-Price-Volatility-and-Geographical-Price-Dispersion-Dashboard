# Weekly-NCR-Liquid-Fuel-Prices-Price-Volatility-and-Geographical-Price-Dispersion-Dashboard
*Disclaimer: This project is only intended to showcase the author's skills and practical usage of Data Analytical tools. Intended for demonstration and portfolio purposes only. Designed independently, with no affiliation or partnership with the  Philippine Government or the Department of Energy. Source of data respectfully belongs to the Department of Energy in accordance with Republic Act. 10173, the Data Privacy Act of 2012. Upholding the transparency and handling of data.*

A dashboard designed to analyze and assess the weekly price volatility and Geographical Price Dispersion across the National Capital Region of the Philippines.

[Dashboard Preview]
<img width="1181" height="743" alt="Screenshot 2026-12-01 113213" src="https://github.com/user-attachments/assets/b5a43737-84c6-4929-90f7-39593355ea12" />
<img width="1247" height="731" alt="Screenshot 2026-12-01 113239" src="https://github.com/user-attachments/assets/f5b477e4-6a86-4b86-ade4-a391573b89f6" />


## Table of Contents
1. Project Overview
2. Business Context
3. Business Objectives
4. Business Questions
5. Technologies and Approached on Methodology Used
6. Nature of Data/Understanding
7. Dashboard Structure
8. Key Performance Indicators
9. Key Insights/Findings
10. Recommendation
11. Repository Structure
12. How to Use
13. Data Source
14. Author

# Project Overview
This independent project uses the current 2026 weekly report datasets originated from the Department of Energy to help consumers, business managers and policymakers have informed decision making based on the weekly reports on the volatility and geographical dispersion of liquid fuel prices across NCR. The project covers data cleaning, summarization using Pivot Tables loaded from the Data Model, combined into a two-page interactive dashboard.

## Business Context
Retail fuel prices influence transportation expenses, logistics costs, and the operating budgets of businesses that rely on fuel. However, prices may vary across geographic locations and fuel products, while changes over time can create additional uncertainty in operating expenses.
This project examines weekly retail fuel price data across 12 cities in the National Capital Region (NCR) to understand two key market dimensions:

1. Geographic Price Disparities – Differences in average retail fuel prices across NCR cities and fuel products.
2. Fuel Price Volatility – Changes in weekly retail fuel prices and the extent of absolute and relative price fluctuations across fuel products.

The analysis aims to transform publicly available fuel price monitoring data into meaningful insights that can support market monitoring, cost analysis, and business decision-making.

## Business Objectives
- Identify geographic differences in average retail fuel prices across NCR cities.
- Compare price spreads between the highest- and lowest-priced cities for each fuel product.-
- Measure and compare fuel price volatility using Standard Deviation and Coefficient of Variation (CV).
- Examine weekly fuel price movements and week-on-week percentage changes.
- Present findings through interactive Excel dashboards to support data-driven market assessment.

## Business Questions
- Which NCR cities record the highest and lowest average prices for each fuel product?
- Which fuel products exhibit the widest geographic price disparities?
- Which fuel products demonstrate the greatest absolute and relative price volatility?
- How do retail fuel prices change throughout the reporting period?
- What geographic and temporal pricing patterns can be observed in the NCR retail fuel market?

## Tools and Approach on Methodology Used
| Tools/Feature | Purpose |
| ---------- | ---------- |
| Microsoft Excel | Main Analysis and Dashboard Platform |
| Power Query | Used for the data inspection, analysis, removing duplicate, standardization of data fields and cleaning |
| Pivot Tables | Aggregation of Sales, Profits, Order Priority Count, Profit Margin and discount data |
| Pivot Chart | Orders dataset loaded into the Data Model, line, column, bar and combo charts linked from Pivots |
| Slicers | Interactive filtering by region, year, month, category etc. |
| Dashboard Design | Custom layout determined by the author using Canva |
| Python | Used for the auditing on output, data match, sales, profits in aggregate output |

## Nature of Data
- Source of Data: Department of Energy
- Source Author's Note: Subjected to Data Privacy Act of 2012
- Coverage: Weekly, January to November 2026
-  License: Department of Energy
- Supplied Raw File: 45 PDF weekly files, tabulated.

| Column | 	Type |	Description |
| ---------- | ---------- | ---------- |



## Dashboard Structure

| Visual | Chart | What it Shows |
| ---------- | ---------- | ---------- |
| Volatility Dashboard |
| Average Weekly Trend of LF Prices | Line Graph | Trend of average weekly prices of liquid fuels throughout the year 2026 |
| Absolute Volatility | Column Clustered Chart | The rise and fall of liquid fuel prices
| Relative Volatility | Column Clustered Chart | Measures how prices swing up and down relative to a product. |
| Geographical Price Dispersion Dashboard |
| Price Dispersion | Heatmap | Price criteria based on increasing and decreasing values |



