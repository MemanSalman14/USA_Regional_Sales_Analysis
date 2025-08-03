# USA Regional Sales Analysis

## Overview
This project presents an exploratory data analysis (EDA) of Acme Co.’s USA sales data from 2014–2018. The goal is to uncover actionable insights into revenue, profit drivers, seasonal trends, and regional performance to inform strategic decisions and Power BI dashboard design.

## Contents
- `EDA_Regional_Sales_Analysis.ipynb`: Main Jupyter notebook with all analysis, visualizations, and insights.
- `Regional Sales Dataset.xlsx`: Source Excel workbook containing raw sales, customer, product, region, and budget data.
- `Sales_data(EDA Exported).csv`: Cleaned and feature-engineered dataset exported from the notebook.
- `SALES REPORT.pbix`: Power BI dashboard for interactive exploration of key metrics.
- `Background/`: Visual assets for dashboard backgrounds.

## Key Analysis Steps
1. **Data Profiling & Cleaning:** Schema validation, missing value handling, and type corrections.
2. **Data Wrangling:** Merging sales, customer, product, region, and budget tables for unified analysis.
3. **Feature Engineering:** Calculating profit, margin, and extracting time-based features.
4. **Exploratory Analysis:** 
   - Monthly and seasonal sales trends
   - Top products by revenue and margin
   - Channel mix and order value distribution
   - Regional and state-level performance
   - Customer segmentation and correlation analysis
5. **Export:** Final cleaned dataset for dashboard/reporting.

## Insights & Recommendations
- **Monthly Revenue:** Stable cycles with May–June peaks and January troughs; investigate 2017 anomaly.
- **Channel Mix:** Wholesale dominates; opportunity to expand exports.
- **Top Products:** Focus on mid-tier growth and margin optimization.
- **Regional Performance:** California leads; Northeast offers growth potential.
- **Customer Segmentation:** High revenue concentration among top customers; target retention and upsell.

## How to Use
1. Open `EDA_Regional_Sales_Analysis.ipynb` in Jupyter or Google Colab.
2. Update file paths as needed for your environment.
3. Run all cells to reproduce analysis and visualizations.
4. Use `Sales_data(EDA Exported).csv` for further BI/reporting.
5. Explore `SALES REPORT.pbix` in Power BI for interactive dashboards.

## Requirements
- Python (Jupyter/Colab)
- pandas, numpy, matplotlib, seaborn, plotly
- Power BI (for `.pbix` dashboard)




