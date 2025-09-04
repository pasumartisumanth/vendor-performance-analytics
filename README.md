# 📊 Vendor Performance Data Analytics – End-to-End

## 🔎 Project Overview
Effective vendor management is critical for profitability and efficiency in the retail and wholesale industry.  
This project performs **end-to-end exploratory data analysis (EDA), vendor performance evaluation, and actionable insights generation**.  

The analysis leverages **transactional sales and purchase data** to uncover underperforming vendors, identify cost optimization opportunities, and measure inventory turnover efficiency.  
Additionally, reports and dashboards are prepared using **Python, Jupyter Notebooks, and Power BI** to visualize key business metrics.

---

## 🎯 Business Problem
Retailers and wholesalers face challenges such as:
- High dependency on a few vendors
- Poor inventory turnover leading to blocked capital
- Pricing inefficiencies affecting profit margins
- Logistics costs impacting overall profitability  

The goals of this project are to:
- Identify underperforming brands/vendors requiring promotional or pricing adjustments  
- Determine top vendors contributing to sales and gross profit  
- Analyze the impact of **bulk purchasing** on unit costs  
- Assess **inventory turnover** to reduce holding costs and improve efficiency  
- Compare profitability models of **high-performing vs. low-performing vendors**

---

## 📑 Data Insights (from EDA & Reports)
- **Negative & Zero Values**:  
  - Gross Profit had a minimum of **-52,002.78**, showing losses due to selling below cost.  
  - Profit Margin had extreme negatives when revenue was 0.  
  - Some products had **zero sales**, highlighting obsolete inventory.  

- **Outliers & Cost Inefficiencies**:  
  - Freight costs ranged from **0.09 to 257,032.07**, indicating logistics inefficiencies.  
  - Stock turnover varied from **0 to 274.5**, showing some products sell instantly, while others remain unsold.  

- **Correlation Analysis**:  
  - Weak correlation between purchase price and profit → pricing alone doesn’t guarantee profit.  
  - Strong correlation (**0.999**) between purchase and sales quantity → good inventory tracking.  
  - Negative relation between high sales prices and margins → pricing pressure reduces profitability.  

---

## 📊 Key Findings
1. **Top Vendors Contribution**  
   - Top 10 vendors account for **65.7% of purchases**:contentReference[oaicite:2]{index=2}.  
   - Over-reliance introduces supply chain risk → diversification required.  

2. **Bulk Purchasing Impact**  
   - Large orders reduce unit cost by **72%** ($10.78 per unit vs. higher small order costs).  
   - Bulk pricing drives total sales and profitability.  

3. **Low Inventory Turnover**  
   - **$2.71M** unsold inventory capital detected:contentReference[oaicite:3]{index=3}.  
   - Requires better stock management & clearance strategies.  

4. **Profitability Variance**  
   - Top vendors have mean margin ~**31.17%**.  
   - Low-performing vendors have higher margins (~**41.55%**) but **struggle with volumes**, showing pricing/market issues.  
   - Hypothesis testing confirms significant differences → vendors follow different profitability models.  

---

## 📈 Dashboards (Power BI)
- **Total Purchases**: $307.34M  
- **Total Sales**: $441.41M  
- **Gross Profit**: $134.07M  
- **Profit Margin**: 38.7%  
- **Unsold Capital**: $2.71M  

Dashboards include:
- Top Vendors by Sales  
- Top Brands by Sales  
- Contribution % by Vendor  
- Low-Performing Vendors & Brands  

---

## 🚀 Tools & Technologies
- **Python**: Pandas, NumPy, Matplotlib, Seaborn (data cleaning & analysis)  
- **Jupyter Notebook**: Interactive data exploration  
- **Power BI**: Dashboard creation & KPI visualization  
- **CSV/PDF**: Data storage & business reporting  

---

## ✅ Recommendations
- Re-evaluate pricing for **low-sales, high-margin brands** to increase sales without losing profitability.  
- **Diversify vendor partnerships** to reduce dependency on top 10 suppliers.  
- Continue leveraging **bulk purchasing** for cost advantages.  
- Optimize **slow-moving inventory** through clearance sales and adjusted order quantities.  
- Improve marketing and distribution for **low-performing vendors** to boost sales volume.  

---

## 📌 Conclusion
By applying this **end-to-end vendor performance analysis**, the company can:  
- Achieve sustainable profitability  
- Optimize costs  
- Minimize inventory holding inefficiencies  
- Reduce supply chain dependency risks  

This project provides a **data-driven framework** for better vendor and inventory management.  
