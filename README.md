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
| Pivot Tables | Aggregation of high prices, low prices, average prices, dates, companies,  |
| Pivot Chart | Orders dataset loaded into the Data Model, line, column, bar and combo charts linked from Pivots |
| Slicers | Interactive filtering by area, company and product |
| Timeline | Interactive filtering by year, month and days |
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
| week_start | date | Starting date of the week report |
| week_end | date | End date of the week report |
| week_label | text | Duration of the week report |
| area | text | Cities in respect of fuel retailer brands in NCR |
| product | text | Product Identifiers/Fuel types
| company | text | Retail Companies of Liquid Fuels in NCR
| low_price | decimal | Lowest liquid fuel price in fuel types and brands |
| high_price | decimal | Highest liquid fuel price in fuel types and brands |
| average | decimal | Average liquid fuel price in fuel types and brands |

## Dashboard Structure

| Visual | Chart | What it Shows |
| ---------- | ---------- | ---------- |
| Average Weekly Trend of LF Prices | Line Graph | Trend of average weekly prices of liquid fuels throughout the year 2026 |
| Absolute Volatility | Column Clustered Chart | The rise and fall of liquid fuel prices
| Relative Volatility | Column Clustered Chart | Measures how prices swing up and down relative to a product. |
| Price Dispersion | Heatmap | Price criteria based on increasing and decreasing values |
| Price Comparison Per City | Bar Chart | Average Liquid Fuel Price comparison per city |
| Price Dispersion per Fuel | Bar Chart | Liquid Fuel Price dispersion per fuel |

## Key Insights/Findings

Finding 1 — Diesel and Diesel Plus experienced the highest relative price volatility.
- Diesel recorded a coefficient of variation (CV) of approximately 24.44%.
- Diesel Plus followed at 23.00%.
- These were the two most volatile fuel products relative to their respective average prices.

Finding 2 — Kerosene maintained the highest average weekly price.
- Kerosene recorded an average weekly price of approximately ₱116.50/L.
- Diesel Plus averaged ₱90.79/L.
- Diesel averaged ₱84.74/L.

Finding 3 — Fuel prices experienced a substantial upward movement in March and April 2026.
- The overall weekly average increased from approximately ₱61.37/L on March 9 to ₱120.65/L on April 13.
- This represents an increase of approximately 96.6%.
- The overall average subsequently declined to approximately ₱75.85/L by June 29.

Finding 4 — Premium gasoline products demonstrated lower relative volatility.
- RON 97: 13.59% CV.
- RON 100: 13.66% CV.
- RON 95: 14.76% CV.
- RON 91: 15.50% CV.

Finding 5 — Valenzuela City recorded the highest overall average fuel price among the cities compared.
- Valenzuela City: approximately ₱88.23/L.
- Pasay City: approximately ₱87.45/L.
- Marikina City: approximately ₱86.79/L.
- Quezon City recorded approximately ₱81.75/L.
- Pasig City recorded approximately ₱81.92/L.

Finding 7 — RON 97 demonstrated the widest geographical price spread.
- Highest average: Valenzuela City, approximately ₱98.56/L.
- Lowest average: Pasig City, approximately ₱82.51/L.
- Price spread: approximately ₱16.05/L.

Finding 8 — RON 100 demonstrated the narrowest geographical price spread.
- Highest average: Marikina City, approximately ₱90.41/L.
- Lowest average: Pasig City, approximately ₱85.98/L.
- Price spread: approximately ₱4.43/L.

This showed that diesel products showed relative fluctuations that caused uncertainty for many businesses that involved logistics. Additionally, the price surge in March to April was caused by the war in the Middle East, causing a surge and heightening of prices, shortages of oils for importation. Furthermore, fuel prices were not uniform across the region, encountering different procurement costs for businesses. Premium gasoline as RON 97 showed great price spread amongst other products showing variation among regions.

## Repository Structure

<img width="421" height="457" alt="image" src="https://github.com/user-attachments/assets/aebc7a7b-b0a1-4e54-a27f-2d4e7e89effd" />

## How to Use the Dashboard

1. Download `NCR_Volatility_Geographic_Price_Dispersion_Dashboard' from the DASHBOARD folder.
2. Open it in desktop Excel.
3. Use the slicers and timeline on the right to filter every chart then left on the second page.
4. Click Next Dashboard - 01 when going to the next page then the opposite.

## Data Source

Department of Energy
(https://doe.gov.ph/data-and-prices/liquid-fuels/retail-pump-prices/ncr-pump-prices)

The data was not collected by me and is used for analysis practice.
[All Rights Reserved. In Accordance with the Republic Act. 10173, Data Privacy Act of 2012.]

## Author

**Benito Manuel Tan**
BS Business Administration (Business Economics), Batangas State University

LinkedIn: [https://www.linkedin.com/in/benito-manuel-tan-6a3890367/?isSelfProfile=true]

Gmail: [benitomanuelq.tan@gmail.com]


