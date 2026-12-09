# Retail Sales & Profit Margin Erosion Analysis

![Dashboard Preview](retail_dashboard.png.png)

## Project Overview
A retail business was generating strong top-line revenue across four product categories, yet net profit margins were shrinking. This project analyzes **3,000 retail orders** using Python, SQL, and Plotly to identify which product categories and discount tiers are eroding company profits.

## Repository Contents
* `retail_sales_clean.csv` — Cleaned order-level dataset with regional, category, discount, and profit metrics.
* `retail_profit_analysis.ipynb` — Google Colab notebook containing data cleaning, SQL profitability queries, and visualization code.
* `retail_dashboard.png` — Multi-panel executive dashboard featuring KPI cards, revenue vs. profit bars, and a discount break-even analysis.

## Tools & Methodology
* **Data Cleaning (Python & Pandas):** Standardized inconsistent regional labels (`north` vs. `North`) and engineered order-level profit metrics.
* **Profitability Aggregation (SQL / SQLite):** Used SQL `GROUP BY` queries to calculate gross revenue, net profit, and profit margin percentages by category.
* **Data Visualization (Plotly):** Built a dark-mode KPI and scatter-line dashboard to visualize the exact break-even threshold across discount levels.

## Key Analytical Findings
1. **High Revenue, Low Profit in Furniture:** Furniture generates substantial gross revenue, yet delivers the lowest overall net profit margin among all product lines.
2. **Discount Break-Even Threshold:** Discounts of **20% or higher** push Furniture orders below the break-even line into net financial loss, while Electronics and Office Supplies remain profitable up to 20% off.
3. **40% Discounts Destroy Margins:** Across every category, 40% promotional discounts result in negative profit per order.

## Business Recommendations
* **Cap Furniture Discounts at 15%:** Restrict promotional discounts on Furniture items to preserve positive unit economics.
* **Bundle High-Margin Items:** Instead of offering 40% sitewide discounts, bundle slow-moving Furniture with high-margin Office Supplies or Electronics.
* **Require Manager Approval:** Set automated checkout rules requiring supervisor sign-off for any discount above 20%.
