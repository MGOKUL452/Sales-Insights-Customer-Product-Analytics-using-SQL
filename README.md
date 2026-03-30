# SQL Data Warehouse Analytics Project

## Overview
This project is a SQL-based data warehouse analytics workflow designed to explore sales data, analyze customer and product performance, and generate final business reports. It includes database initialization, data exploration, trend analysis, ranking, segmentation, cumulative analysis, and final reporting tables.

## Project Name
**Sales Insights: Customer & Product Analytics using SQL**

## Project Description
Built a SQL-based data warehouse to analyze sales, customers, and products. Performed trend, ranking, segmentation, and performance analysis, generating final customer and product reports for business insights.

## Objectives
- Build and initialize a clean analytics database
- Explore database structure, dimensions, and measures
- Perform time-based, ranking, and segmentation analysis
- Compare performance across products and customers
- Create final reporting tables for business decision-making

## Tech Stack
- SQL Server
- T-SQL
- SSMS / Azure Data Studio
- GitHub

## Repository Structure
```text
sql-project/
├── 00_init_database.sql
├── 01_database_exploration.sql
├── 02_dimensions_exploration.sql
├── 03_date_range_exploration.sql
├── 04_measures_exploration.sql
├── 05_magnitude_analysis.sql
├── 06_ranking_analysis.sql
├── 07_change_over_time_analysis.sql
├── 08_cumulative_analysis.sql
├── 09_performance_analysis.sql
├── 10_data_segmentation.sql
├── 11_part_to_whole_analysis.sql
├── 12_report_customers.sql
├── 13_report_products.sql
├── README.md
└── screenshots/
```

## File Summary
### `00_init_database.sql`
Creates and initializes the analytics database.

### `01_database_exploration.sql`
Explores database tables and structure.

### `02_dimensions_exploration.sql`
Analyzes dimension-based data such as customers and products.

### `03_date_range_exploration.sql`
Checks date range and time-based data coverage.

### `04_measures_exploration.sql`
Calculates business measures such as sales, quantity, and order counts.

### `05_magnitude_analysis.sql`
Performs aggregation and magnitude-based analysis.

### `06_ranking_analysis.sql`
Ranks customers, products, or categories based on performance.

### `07_change_over_time_analysis.sql`
Analyzes changes in sales over time.

### `08_cumulative_analysis.sql`
Calculates running totals and cumulative metrics.

### `09_performance_analysis.sql`
Compares performance across different periods or groups.

### `10_data_segmentation.sql`
Segments data into meaningful business groups.

### `11_part_to_whole_analysis.sql`
Shows contribution of each segment to the overall total.

### `12_report_customers.sql`
Generates the final customer report.

### `13_report_products.sql`
Generates the final product report.

## Final Reports
### Customer Report
Contains customer-level KPIs such as:
- Total orders
- Total sales
- Total quantity purchased
- Customer lifespan
- Recency
- Average order value
- Average monthly spend
- Customer segment

### Product Report
Contains product-level KPIs such as:
- Total orders
- Total sales
- Total quantity sold
- Total customers
- Product lifespan
- Recency
- Average order revenue
- Average monthly revenue
- Product segment

## How to Run the Project
1. Open SQL Server Management Studio.
2. Run `00_init_database.sql` first.
3. Execute the remaining scripts in order from `01` to `11`.
4. Run `12_report_customers.sql` and `13_report_products.sql` at the end.
5. Save screenshots of key outputs for your GitHub repository.

## Key Business Questions Answered
- Which products generate the highest revenue?
- Which customers contribute the most sales?
- How do sales trends change over time?
- Which categories dominate total revenue?
- How can customers and products be segmented for business insight?

## Suggested Screenshots
Add screenshots of:
- Database creation result
- Sample exploration query output
- Ranking analysis output
- Customer report output
- Product report output

## Conclusion
This project demonstrates a complete SQL analytics pipeline from database setup to final reporting. It shows the ability to explore data, analyze business performance, and build reusable customer and product reports for decision-making.

## GitHub Short Description
SQL data warehouse project for sales analysis, customer segmentation, product analysis, trend analysis, and final reporting.
