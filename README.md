# Mobile Sales Analytics Dashboard

An interactive Power BI dashboard designed to analyze mobile phone sales performance, product trends, regional revenue, pricing patterns, and inventory operations.

## Project Overview

This project explores mobile sales data to identify business trends and generate insights into product performance, customer preferences, regional sales distribution, and inventory efficiency.

The dashboard provides interactive visualizations to support data-driven business analysis and decision-making.

## Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX
- Data Cleaning and Transformation
- Data Visualization

## Dataset

- **Dataset:** Mobile_Sales_Data
- **Source:** [Mobile Sales Data – Kaggle](https://www.kaggle.com/datasets/abhishekawasthi151/mobile-sales-data)

The dataset includes sales transactions, mobile brands, prices, quantities sold, product specifications, regions, and inventory dates.

## Data Preparation

The following data preparation activities were documented in the project:

- Removed missing or blank values from critical fields.
- Standardized brand, processor, and region labels.
- Handled invalid financial values and date formats.
- Removed duplicate transaction records.
- Created calculated metrics such as Total Revenue and Days to Sell.
- Extracted year, month, and quarter for time-based analysis.
- Created price categories for product segmentation.

## Dashboard Features

### 1. Executive Summary
- Total revenue
- Average selling price
- Quantity sold
- Product count
- Revenue by region
- Monthly revenue trends

### 2. Product Strategy
- Brand-wise sales performance
- RAM and ROM distribution
- Processor-wise sales analysis
- Product specification comparisons

### 3. Inventory Operations
- Average days to sell
- Inventory ageing analysis
- Quantity sold by days-to-sell categories
- Brand-wise inventory performance
- Regional inventory comparisons

## Key Business Insights

- Compare brand contributions to total revenue.
- Identify popular RAM, ROM, and processor configurations.
- Examine regional differences in sales performance.
- Analyze budget and premium price segments.
- Identify products with longer inventory holding periods.
- Explore monthly and yearly sales trends.

## Repository Structure

```text
Mobile-Sales-Analytics-Dashboard/
├── README.md
├── dashboard/
│   └── mobile_sales_dashboard_final.pbix
├── report/
│   └── Mobile_Sales_Analytics_Report.pdf
└── screenshots/
    ├── executive-summary.png
    ├── product-analysis.png
    └── inventory-analysis.png
```

## How to Use

1. Clone or download this repository.
2. Open the `.pbix` file using Microsoft Power BI Desktop.
3. If prompted, configure the dataset source.
4. Refresh the data if the original dataset is available.
5. Explore the dashboard using its interactive filters and visualizations.

## Project Information

**Course:** INT374 – Data Analytics with Power BI  
**Project:** Mobile Analytics Dashboard  
**University:** Lovely Professional University
