# AdventureWorksLT Sales Report using Power BI

## Project Overview

This project demonstrates the use of Microsoft Power BI Desktop to connect, transform, model, and visualize data from the AdventureWorksLT database.
The report includes data shaping, table merging, calculated columns, measures, and interactive visualizations to provide meaningful business insights.


# Objectives

* Connect to the AdventureWorksLT SQL database.
* Load customer and sales data using SQL queries.
* Clean and transform the data using Power Query.
* Create calculated columns and measures.
* Merge external data from Wikipedia.
* Build interactive dashboards using various Power BI visuals.
* Save the report as **AdventureWorksLT Sales 5.pbix**.

# Tools Used

* Microsoft Power BI Desktop
* Microsoft SQL Server
* AdventureWorksLT Database
* Power Query Editor
* Wikipedia (State Codes)

# Data Source

The following datasets were imported:

* Customers (Query 1)
* Sales (Query 2)
* Sales by States
* States with Codes (Imported from Wikipedia)


# Data Preparation

## Customer Table

* Renamed Query 1 to **Customers**.
* Removed the **NameStyle** and **SalesPerson** columns.
* Hid the **CustomerID** column from the Report view.
* Assigned appropriate Data Categories:

  * AddressLine1 → Address
  * City → City
  * StateProvince → State or Province
  * CountryRegion → Country/Region
  * PostalCode → Postal Code
* Created a new **FullAddress** column by concatenating:

  * AddressLine1
  * City
  * StateProvince
  * CountryRegion
  * PostalCode


## Sales Table

* Renamed Query 2 to **Sales**.
* Removed the **RevisionNumber** and **SalesOrderNumber** columns.
* Hid the following fields:

  * CustomerID
  * SalesOrderID
  * SalesOrderDetailID
* Created a calculated column:

**LineTotal = OrderQty × ListPrice**

Formatted as **US Dollar ($)** currency.

Created a measure:

**TargetSales = LineTotal × 1.02**

This represents a sales target with a 2% increase over actual sales.


# Data Integration

Imported the **States** table and retrieved state information from Wikipedia.

Performed the following transformations:

* Removed the last 26 rows.
* Removed the first 3 rows.
* Promoted the first row as headers.
* Kept only:

  * United States of America
  * US USA 840
* Renamed the table to **States with Codes**.
* Renamed columns:

  * United States of America → State Name
  * US USA 840 → State Code
* Merged **States with Codes** with **Sales by States**.
* Expanded only the **State Code** column.
* Renamed the merged column to **State Code**.
* Hid the **States with Codes** table from the Report view.


# Visualizations Created

## 1. Target Sales

**Visual:** Gauge Chart

* Value: LineTotal
* Target Value: TargetSales
* Maximum Value: 1,460,000

Purpose:
Monitor actual sales against the target sales value.


## 2. Top Selling Companies

**Visual:** Pie Chart

* Legend: CompanyName
* Values: LineTotal

Title:
**Top Selling Companies**

Title Alignment: Center


## 3. Sales by Main Category

**Visual:** Stacked Bar Chart

* Axis: MainCategory
* Values: OrderQty

Added a Constant Line:

* Value: 500
* Color: Red

Title Alignment: Center


## 4. Sales by Main Category

**Visual:** Donut Chart

* Legend: MainCategory
* Values: LineTotal

Title Alignment: Center


## 5. Top Selling Bikes

**Visual:** Stacked Column Chart

* Axis: Product
* Values: LineTotal
* Legend: MainCategory

Applied Filters:

* LineTotal greater than **US$32,000**
* MainCategory = **Bikes**

Added a Constant Line:

* Value: 35,000
* Color: Red

Title:
**Top Selling Bikes**

Title Alignment: Center


## 6. World Sales by City

**Visual:** Map

* Location: City
* Bubble Size: LineTotal

Title:
**World Sales by City**


## 7. Sales by State

**Visual:** Map

* Location: State Code
* Bubble Size: SalesYTD

Title:
**Sales by State**


# Dashboard Features

* SQL Query-based data loading
* Power Query transformations
* Calculated columns and DAX measures
* External data integration from Wikipedia
* Table merging and data modeling
* Interactive charts and maps
* Conditional filtering and constant reference lines
* Professional dashboard formatting

# Output

**Report Name:**

Data Visualization.pbix

---

# Conclusion

This Power BI project demonstrates a complete business intelligence workflow, including data extraction, transformation, modeling, integration of external datasets, and dashboard development. The report provides actionable insights into customer sales, product performance, geographic distribution, and sales targets, enabling informed business decision-making.
