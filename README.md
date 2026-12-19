## Cafe Sales Data Cleaning & Power BI Dashboard


### Project Overview

This end-to-end data analysis project transforms a raw, noisy retail dataset (Dirty Cafe Sales, 10,000 rows) into an actionable business dashboard.
Note: Completed as a hands-on guided learning project to practice real-world data cleaning with Python and business storytelling with Power BI.

### Tech Stack

• Python (Pandas, NumPy): Data cleaning, type standardization, cross-imputation, and quality checks.
• Excel (.xlsx): Clean data export preserving strict schema types.
• Power BI: Interactive dashboard design, KPI tracking, and visual storytelling.

### Data Cleaning Strategy (cleaning_cafe_sales.ipynb)

Rather than dropping incomplete rows blindly—which would distort total revenue—each column was treated based on business logic and data type integrity:
1. Standardization & Duplicates: Converted 'ERROR' and 'UNKNOWN' placeholders into true NaN values, enforced numeric/datetime formats (errors='coerce'), and checked for duplicate transactions.
2. Exact Cross-Imputation:
	• Mapped known items to their unit prices (Item → Price Per Unit) and computed missing prices using Total Spent / Quantity.
	• Deduced missing items from unambiguous prices (Coffee, Tea, Salad, Cookie), intentionally leaving $3.0 (Cake vs. Juice) and $4.0 (Sandwich vs. Smoothie) unassigned to avoid false assumptions.
	• Completed the mathematical equation Total Spent = Quantity × Price Per Unit.
3. Handling Remaining Gaps:
	• Filled unrecoverable categorical fields (Item ~5%, Payment Method ~31%, Location ~40%) with 'Unknown' to preserve full transaction volume.
	• Kept missing dates (~5%) as NaT to maintain valid time-series formatting.
	• Dropped only the <0.3% (~23 rows) where two numeric values were missing simultaneously, leaving 9,974 clean records.

### Key Business Insights (Power BI Dashboard)

• Total Performance: $89.04K in total revenue across 9,974 valid orders.
• Top Revenue Driver: Salad leads overall revenue generation due to its higher unit price ($5.00).
• Seasonality: Sales remain steady throughout the year, peaking in June ($7,353) after a slight dip in February ($6,644).
• Customer Habits: In-store and takeaway orders are evenly balanced, as are known payment methods (Digital Wallet, Credit Card, Cash).

### Dashboard Preview
![Dashboard_preview.png](Dashboard_preview.png)
 
### Repository Structure

• cleaning_cafe_sales.ipynb — Clean, commented Python data-cleaning notebook.
• dirty_cafe_sales_clean.xlsx — Processed dataset ready for BI tools.
• dashboard_cafe_sales.pbix — Interactive Power BI report file.
