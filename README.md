# Maven Market — Retail Sales \& Profitability Analysis

## Project Overview

This project analyzes Maven Market's retail sales and profitability data using **Microsoft Power BI**. The objective is to evaluate performance across products, brands, stores, and regions; identify high- and low-performing areas; and communicate findings to management through an interactive three-page report.

**Analysis period:** January 1, 1997 – December 31, 1998

## Business Objectives

* Evaluate overall estimated sales, cost, gross profit, and gross profit margin.
* Identify the strongest and weakest products and brands.
* Compare store-level and regional performance.
* Examine monthly sales and gross profit trends.
* Review returned units in relation to units sold.
* Identify areas where management may need further investigation.

## Tools \& Technologies

* **Power BI Desktop** — data modelling, DAX calculations, visualizations, and report development.
* **Power Query** — data inspection, cleaning, type changes, and query append operations.
* **DAX** — business measures, profitability calculations, and dynamic ranking logic.
* **Git \& GitHub** — version control and project documentation.

## AI-Assisted Workflow

This project was developed using an AI-assisted learning and analytical workflow, with ChatGPT serving as a support tool throughout the development process.

AI assistance was used for:

Understanding business requirements and translating them into analytical questions.

Learning and troubleshooting Power Query transformations.

Understanding, developing, and reviewing DAX calculations.

Reviewing analytical logic and checking assumptions.

Identifying potential data-quality issues and analytical limitations.

Improving business insights, recommendations, and project documentation.

**My Role and Responsibility**

AI was used as an assistant, not as a replacement for analytical work. I performed the data preparation, developed the Power BI data model and dashboard, tested calculations, evaluated findings, and made the final analytical decisions.

The objective was to use AI to improve learning, problem-solving, and analytical productivity while developing the ability to independently understand and explain the work.

## Data Preparation \& Modelling

The analysis uses the Maven Market sample retail dataset, supplied as multiple CSV tables.

Key preparation steps included:

* Imported and inspected the source tables.
* Reviewed columns, data types, missing values, and conversion issues.
* Corrected data types and preserved uncertain missing values rather than assigning unsupported meanings.
* Appended the 1998 transactions to the 1997 transactions table.
* Created relationships between transactions, products, stores, regions, calendar, and returns.
* Audited the prepared data model before building the report.

## Key Measures

|Measure|Business calculation|
|-|-|
|Estimated Sales at Retail Price|Transaction quantity × product retail price|
|Estimated Cost|Transaction quantity × product cost|
|Estimated Gross Profit|Estimated Sales − Estimated Cost|
|Estimated Gross Profit Margin|Estimated Gross Profit ÷ Estimated Sales|
|Total Units Sold|Sum of transaction quantity|
|Total Returned Units|Sum of returned quantity|
|Return-to-Sales Unit Ratio|Total Returned Units ÷ Total Units Sold|

**Interpretation note:** Sales and gross profit are estimates based on listed product retail prices and product costs. They are not confirmed realized revenue or net profit.

## Dashboard Pages

### 1\. Executive Overview

* Seven KPI cards: estimated sales, estimated cost, estimated gross profit, gross profit margin, units sold, returned units, and return-to-sales unit ratio.
* Monthly estimated sales and gross profit trend.
* Date slicer covering the full analysis period.
* The date slicer is synchronized with the Performance Analysis page; the date selection is controlled from the Executive Overview page.

!\[Executive Overview](Screenshots/01\_Executive\_Overview.png)

### 2\. Performance Analysis

* Regional comparison of estimated sales and gross profit.
* Store performance matrix.
* Brand performance matrix.
* Product performance matrix.
* Expandable matrix hierarchies to reveal additional details such as store city and product brand.
* Conditional formatting to highlight the top 10 and lowest 10 performers independently for each metric.

**Conditional formatting:**

* Green indicates a top-10 rank for the selected metric.
* Red indicates a lowest-10 rank for the selected metric.
* Rankings respond to the selected date range.
* Dense ranking means ties can result in more than 10 highlighted entries.

!\[Performance Analysis](Screenshots/02\_Performance\_Analysis.png)

### 3\. Business Insights, Recommendations \& Limitations

This page summarizes the main findings, management suggestions, additional information needed for further investigation, and limitations of the available dataset.

!\[Business Insights](Screenshots/03\_Business\_Insights.png)

## Key Findings

### Overall Performance

|Metric|Full-period result|
|-|-:|
|Estimated Sales at Retail Price|1,764,546.44|
|Estimated Cost|711,727.66|
|Estimated Gross Profit|1,052,818.78|
|Estimated Gross Profit Margin|59.67%|
|Total Units Sold|833,489|
|Return-to-Sales Unit Ratio|0.99%|

### Product Performance

* Hermanos Green Paper recorded the highest estimated sales (2,489.70) and estimated gross profit (1,670.55).
* Tell Tale Fresh Lima Beans recorded the highest units sold (698).
* Landslide Sesame Oil achieved the highest gross profit margin (70.69%).
* Big Time Grape Popsicles recorded the lowest product gross profit margin (49.02%).

### Brand Performance

* Hermanos led brands in estimated sales (56,659.48), estimated gross profit (33,167.27), and units sold (24,682).
* ADJ recorded the highest gross profit margin (68.84%).
* King ranked lowest across sales, gross profit, units sold, and gross profit margin.

### Store Performance

* Store 13 (Salem, Oregon) led in estimated sales (170,398.94), estimated gross profit (101,714.65), and units sold (80,762).
* Store 5 (Guadalajara, Mexico) had the lowest sales and gross profit, but the highest store-level gross profit margin (59.87%).

### Regional Performance

* North West led in estimated sales (847,826.72), estimated gross profit (505,783.29), and units sold (400,442).
* Canada West recorded the highest regional gross profit margin (59.76%).
* Central West had the lowest sales, gross profit, and units sold.
* Mexico South recorded the lowest regional gross profit margin (59.59%).

## Management Suggestions

* Investigate low-performing stores and regions by examining demand, stock availability, logistics, and operating costs.
* Study high-performing stores and regions to identify practices that could be tested elsewhere.
* Review product assortment, brand performance, pricing, and promotional effectiveness.
* Monitor sales, gross profit, margin, units sold, and returns together when evaluating performance.

These are areas for management to investigate, not proven solutions or established causes of performance differences.

## Further Investigation Required

The current dataset identifies performance differences but does not explain their causes. Additional data that could support deeper investigation includes:

* **Transport and logistics:** transportation costs, delivery delays, and stock replenishment.
* **Customer analysis:** purchasing behaviour, retention, satisfaction, and complaints.
* **Discounts and schemes:** discount history, promotional campaigns, and scheme effectiveness.
* **Employee information:** staffing levels, productivity, training, and employee costs.
* **Store operations:** operating expenses, inventory availability, and store footfall.
* **Product quality:** customer ratings, reviews, defects, and return reasons.

## Project Limitations

* **Estimated sales:** calculated using listed retail prices; actual discounts and realized revenue are not established by this calculation.
* **Estimated gross profit:** excludes operating expenses such as rent, salaries, transport, and marketing.
* **Returns:** return records are not linked to their original sales transactions. The return-to-sales unit ratio compares returns recorded in a selected period with units sold in that period; it does not identify whether those returned units came from those same sales.
* **Missing information:** customer satisfaction, logistics, promotional, employee, and detailed store-operational data are not available in the supplied dataset.
* **Historical data:** the analysis covers January 1997 to December 1998 and should not be treated as a representation of current retail market conditions.
* **Descriptive analysis:** the project identifies patterns and performance differences but does not establish their underlying causes.

## Repository Structure
```text
maven-market-retail-sales-profitability-analysis/
│
├── Dashboard/
│   └── Maven_Market_Retail_Sales_Profitability_Analysis.pbix
│
├── Screenshots/
│   ├── 01_Executive_Overview.png
│   ├── 02_Performance_Analysis.png
│   └── 03_Business_Insights.png
│
└── README.md
```
## Conclusion
This project demonstrates the application of Power BI, Power Query, and DAX to prepare, model, analyze, and communicate retail business performance.

Through an AI-assisted analytical workflow, I used ChatGPT as a learning and problem-solving partner while taking responsibility for data preparation, dashboard development, calculation validation, interpretation of results, and final analytical decisions.

The project strengthened my understanding of business analysis, data modelling, DAX, data visualization, and responsible AI-assisted problem-solving.

It also reinforced an important analytical principle: identifying performance patterns is only the first step; understanding their underlying causes requires further investigation and relevant business data.
