# E-Commerce Sales, Revenue & Business Intelligence Analysis

**Author:** Shweta Soni  
**Project Status:** Work in Progress

## Project Overview

An end-to-end data analytics project focused on analyzing real-world e-commerce transactions to identify sales trends, customer behavior, revenue patterns, and business opportunities.

## Dataset

- Source: [UCI Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii)
- Total Records: 1,067,371
- Total Columns: 8
- Period: December 2009 – December 2011
- Currency: GBP

## Technologies

**Currently Used:** Python, Pandas, NumPy, Google Colab

**Planned:** SQL, Matplotlib, Seaborn, Excel, Power BI and DAX

## Project Progress

- [x] Dataset collection and integration
- [x] Initial data exploration
- [x] Missing value analysis
- [x] Duplicate record identification
- [x] Descriptive statistics
- [x] Quartiles and IQR analysis
- [x] Price outlier detection
- [ ] Outlier investigation and classification
- [ ] Final data cleaning
- [ ] Revenue and sales analysis
- [ ] Product performance analysis
- [ ] Customer segmentation
- [ ] SQL business analysis
- [ ] Interactive Power BI dashboard
- [ ] Business recommendations

## Preliminary Findings

- Identified 34,335 duplicate records requiring further investigation.
- Identified 68,105 potential price outliers using the IQR method, representing 6.38% of the dataset.
- Discovered five negative price outliers representing bad debt adjustments totaling £158,676.14 in absolute value.
- Identified non-product transactions, including bank charges, postage and Amazon fees.

## Business Approach

Rather than blindly removing outliers, this project investigates their business context to distinguish valid transactions, accounting adjustments and potential data quality issues.

## Project Objectives

- Analyze revenue and sales performance.
- Identify top-performing products and markets.
- Understand customer purchasing behavior.
- Analyze returns and cancellations.
- Develop an interactive business intelligence dashboard.

## Current Status

This project is actively under development. Additional analysis, SQL queries, visualizations and dashboard files will be added as the project progresses.
