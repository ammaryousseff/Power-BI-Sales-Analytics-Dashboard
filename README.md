# Power BI Sales Analytics Dashboard

An interactive Power BI dashboard project built on the AdventureWorks sales dataset to analyze sales performance, customer behavior, and order trends through a clean star schema model and rich visual storytelling.

## Project Overview

This report transforms 10 OLTP tables into a clean Star Schema with 1 fact table and 6 dimension tables. The model was prepared through data cleaning and transformation in Power Query and supports flexible analysis across more than 100K rows of sales data.

The final report includes dynamic slicers, custom DAX measures, and multiple report pages designed for business users to explore sales, customers, territories, products, and shipping performance from different angles.

## What Was Done

- Transformed 10 OLTP tables into a Star Schema using Power Query.
- Built 1 fact table and 6 dimension tables for a scalable analytical model.
- Cleaned and transformed over 100K rows of sales data.
- Created dynamic slicers for date, product, territory, and ship method.
- Developed custom DAX measures to support multi-dimensional analysis.
- Designed interactive report pages for sales performance, deep analysis, and customer analysis.

## Key Report Pages

- Sales Performance Overview: high-level KPIs, order trends, territory analysis, and top-selling products.
- Deep Analysis: detailed trend analysis, year-based metrics, and deeper breakdowns by time and geography.
- Customers Analysis: customer activity, revenue contribution, top customers, and territory distribution.

## Data Model

- Fact_SalesOrders
- Dim_Date
- Dim_Customer
- Dim_Product
- Dim_ShipMethod
- Dim_Territory
- Dim_SalesPerson

## Tools and Techniques

- Power BI
- Power Query
- DAX
- Star Schema modeling
- Interactive slicers and drillable visuals

## Screenshots

### Sales Performance Overview

![Sales Performance Overview](1.png)

### Deep Analysis

![Deep Analysis](2.png)

### Customers Analysis

![Customers Analysis](3.png)

### Data Model

![Data Model](4.png)

## Repository Contents

- AdventureWorks Sales.pbix - main Power BI report file.
- 1.png, 2.png, 3.png, 4.png - report and model screenshots.
- README.md - project summary and documentation.