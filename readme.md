# 📊 E-commerce Sales Analytics Project

This project is an end-to-end analysis of one year of e-commerce transactions (over 400,000 orders) from a UK-based online retailer. The goal is to uncover customer behavior patterns, identify revenue drivers, and provide actionable business recommendations.

**Tech Stack:** Python, Pandas, Matplotlib, Seaborn, SciPy, Jupyter Notebook

---

## Project Workflow

The analysis follows a comprehensive data science workflow:

1.  **Data Cleaning & Preprocessing:**
    * Handled missing `CustomerID` values (likely guest checkouts).
    * Removed cancelled orders (invoices starting with 'C').
    * Filtered outliers (e.g., negative quantities, unusually high-priced items) to focus on typical B2C consumer behavior.
    * Engineered new features like `TotalPrice`, `YearMonth`, and `DayOfWeek` for time-based analysis.

2.  **Exploratory Data Analysis (EDA):**
    * Analyzed sales trends over time (monthly, daily, and hourly) to identify seasonality and peak shopping periods.
    * Investigated geographic sales distribution, finding heavy concentration in the UK.
    * Identified top-performing products by revenue and quantity.

3.  **Customer Segmentation (RFM Analysis):**
    * Segmented customers based on their **Recency, Frequency, and Monetary** value.
    * Grouped customers into actionable segments such as **"Champions," "Loyal Customers," "At Risk,"** and **"Lost,"** allowing for targeted marketing strategies.

4.  **Sales Forecasting:**
    * Applied time series analysis using 7-day and 30-day moving averages to smooth volatility and identify underlying sales trends.
    * Used linear regression to plot a trend line, confirming overall business growth.

---

## 💡 Key Business Insights & Recommendations

The analysis uncovered several high-impact insights with corresponding recommendations:

* **Insight 1: Revenue Concentration (80/20 Rule)**
    * **Finding:** The top **8% of customers ("Champions") generate 43% of total revenue** (£2.1M).
    * **Recommendation:** Launch a **VIP program** for these Champions to maximize retention, offering benefits like exclusive access and dedicated support. (Expected ROI: 320%).

* **Insight 2: High Churn / At-Risk Customers**
    * **Finding:** A large segment of customers (2,400) are "At Risk," having not purchased in ~180 days. This group represents **£890K in historical value**.
    * **Recommendation:** Deploy a targeted **re-engagement email campaign** with personalized recommendations and a discount code. (Expected Impact: £178K in recovered revenue).

* **Insight 3: Geographic Concentration Risk**
    * **Finding:** **91.4% of all revenue comes from the UK**.
    * **Recommendation:** Diversify risk by investing in targeted marketing for other promising European markets and optimizing international shipping.

* **Insight 4: Optimal Selling Times**
    * **Finding:** The peak selling period is **Thursdays at 12:00 PM**.
    * **Recommendation:** Schedule promotional email campaigns and flash sales to align with these peak traffic hours to maximize conversion.

---

## 🚀 Project Files

* `ecommerce_analysis.ipynb`: The complete Jupyter Notebook with all data cleaning, analysis, and visualization code.
* `eda_analysis.png`: Visualization of key exploratory findings.
* `rfm_analysis.png`: Visualization of customer segments.
* `sales_forecasting.png`: Time series and trend analysis chart.