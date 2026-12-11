# Orders Report – Sales Performance Dashboard

An interactive sales performance dashboard developed using **Google Looker Studio** to explore order distribution, customer segments, regional performance, product categories, and sales trends across multiple years.

<img width="809" height="599" alt="Screenshot 2026-12-11 210739" src="https://github.com/user-attachments/assets/0de013eb-74f9-4e10-a55b-20bdd29684c6" />

## 1. Introduction

Sales transaction data provides valuable information for understanding business performance, customer distribution, and operational patterns.

This project focuses on exploring retail order data from 2014 to 2017 through an interactive dashboard built with Google Looker Studio.

The dashboard presents an overview of order records, customer distribution, geographical coverage, segment contributions, shipping methods, and order trends over time.

## 2. Problem Statement

The dashboard was designed to address several business questions:

- How are order records distributed across different regions?
- Which customer segments contribute the most to order activity?
- Which product categories have the highest order volume?
- Which cities generate the most order records?
- How do order trends change annually and monthly?
- How are orders distributed across different shipping methods?

## 3. Skills Demonstrated

- Data Exploration and Understanding
- Data Analysis
- Data Visualization
- Business Performance Monitoring
- Geographic Data Analysis
- Time-Series Trend Analysis
- Interactive Dashboard Development
- Business Insight Communication

## 4. Data Overview

The project uses a retail sales transaction dataset containing order, customer, product, shipping, and geographical information.

### Dataset Summary

| Attribute | Description |
|---|---:|
| Total Records | 9,994 |
| Unique Orders | 5,009 |
| Unique Customers | 793 |
| States | 49 |
| Cities | 531 |
| Customer Segments | 3 |
| Product Categories | 3 |
| Regions | 4 |
| Analysis Period | 2014–2017 |

### Dataset Variables

The dataset contains the following information:

- **Order Information:** Row ID, Order ID, Order Date, and Ship Date.
- **Customer Information:** Customer ID, Customer Name, and Segment.
- **Geographical Information:** Country, City, State, Postal Code, and Region.
- **Product Information:** Product ID, Category, Sub-Category, and Product Name.
- **Sales Information:** Sales, Quantity, Discount, and Profit.
- **Shipping Information:** Ship Mode.

## 5. Dashboard Overview

The dashboard, titled **Orders Report**, provides an interactive overview of retail order activity through KPI indicators, charts, filters, and detailed tables.

### 5.1 Key Performance Indicators

The dashboard includes four main indicators:

| KPI | Result |
|---|---:|
| Order Records | 9,994 |
| Customers | 793 |
| States | 49 |
| Customer Segments | 3 |

**Note:** The dashboard's 9,994 order metric represents the total number of dataset records. The dataset contains 5,009 distinct Order IDs.

### 5.2 Order Distribution Analysis

The dashboard includes donut charts to visualize the distribution of order records across:

- Region
- Customer Segment
- Product Category

These visualizations help compare the contribution of each business dimension to overall order activity.

### 5.3 Orders by City

A bar chart presents the cities with the highest order record counts.

The leading cities displayed in the dashboard include:

- New York City
- Los Angeles
- Philadelphia
- San Francisco
- Seattle

This visualization provides an overview of geographical order concentration.

### 5.4 Annual Order Trend

A line chart illustrates order record trends across the years 2014–2017.

This analysis helps identify changes in order activity over the four-year observation period.

### 5.5 Monthly Order Trend

A monthly trend chart presents order activity across the months of the year, allowing users to explore variations in monthly order volume.

### 5.6 Regional & Order Details

The dashboard also includes detailed tables displaying:

- Region, State, and Quantity
- Order ID, Order Date, and Quantity

These tables provide more granular information to complement the visual analysis.

## 6. Dashboard Interactivity

The dashboard includes interactive filters to support dynamic data exploration.

### Available Filters

| Filter | Purpose |
|---|---|
| Region | Explore order activity by geographical region |
| Segment | Filter orders by customer segment |
| Category | Analyze order activity by product category |
| Ship Mode | Examine orders based on shipping method |

Users can combine filters to explore different data segments and examine order patterns from multiple perspectives.

## 7. Key Business Insights

Based on the dashboard visualizations, several observations can be highlighted:

1. **Customer Distribution:** The dataset covers 793 unique customers across three customer segments.
2. **Geographical Coverage:** Order records span 49 states, providing a broad view of geographical distribution.
3. **City-Level Activity:** New York City records the highest order count among the cities displayed in the dashboard.
4. **Product Categories:** The dashboard compares order distribution across Furniture, Office Supplies, and Technology.
5. **Order Trends:** Annual and monthly visualizations provide an overview of changes in order activity over time.

These observations can support further investigation into customer distribution, geographical performance, and order trends.

## 8. Conclusion

This project demonstrates the use of Google Looker Studio to transform retail transaction data into an interactive business intelligence dashboard.

Through KPI visualization, geographical analysis, segment distribution, and time-based trend analysis, the dashboard provides an accessible overview of retail order activity.

The project strengthened practical skills in data exploration, business analysis, data visualization, and interactive dashboard development.

## 9. Project Contents

The repository contains the following project deliverables:

- `README.md` — Project documentation.
- `dashboard/` — Dashboard screenshot.
- `dataset/` — Dataset file and documentation.
---

**Project Category:** Data Analytics & Business Intelligence  
**Tools:** Google Looker Studio  
**Dataset:** Retail Sales Transaction Dataset  
**Analysis Period:** 2014–2017  
**Records:** 9,994

*Note: This project uses a retail sales dataset for educational and portfolio purposes. The analysis is descriptive and focuses on exploring order activity and business patterns.*
