# Customer Segmentation & Retention Analysis

## 📌 Project Overview

Customer retention is one of the most important drivers of long-term business growth. While acquiring new customers is expensive, retaining existing customers significantly increases profitability.

This project analyzes one year of online retail transaction data to understand customer purchasing behavior, identify high-value customer segments, evaluate retention patterns, and provide actionable business recommendations using customer analytics, RFM segmentation, and cohort analysis.

An interactive Power BI dashboard was developed to help business stakeholders monitor customer performance and make data-driven marketing decisions.

---

## 🎯 Business Problem

An online retail company wants to answer the following questions:

- Who are the most valuable customers?
- Which customers are at risk of leaving?
- How often do customers return to purchase?
- How long do customers stay active?
- Which customer segments contribute the most revenue?
- How can marketing campaigns improve customer retention and lifetime value?

---

## 🎯 Project Objectives

- Analyze customer purchasing behavior
- Measure customer lifetime and purchase frequency
- Segment customers using the RFM framework
- Perform cohort-based retention analysis
- Build an interactive Power BI dashboard
- Generate actionable business recommendations

---

# 📂 Dataset

**Source:** Online Retail Dataset (UCI Machine Learning Repository / Kaggle)

**Analysis Period:**

December 2010 – December 2011

The dataset contains:

- Customer transactions
- Invoice details
- Product information
- Quantity purchased
- Unit price
- Country
- Customer ID

---

# 🧹 Data Cleaning

The following preprocessing steps were performed:

- Removed cancelled transactions
- Removed negative quantities
- Removed missing Customer IDs
- Calculated Revenue

```
Revenue = Quantity × Unit Price
```

Created customer-level summary tables for analytics.

---

# 📊 Project Workflow

```
Raw Transaction Data
        │
        ▼
Data Cleaning
        │
        ▼
Exploratory Data Analysis (EDA)
        │
        ▼
Customer Analytics
        │
        ▼
RFM Segmentation
        │
        ▼
Cohort Analysis
        │
        ▼
Power BI Dashboard
        │
        ▼
Business Recommendations
```

---

# 📈 Dashboard Pages

## 1️⃣ Executive Dashboard

Provides a high-level overview of business performance.

### KPIs

- Total Revenue
- Total Customers
- Total Orders
- Average Order Value

### Visuals

- Monthly Revenue Trend
- Monthly Orders Trend
- Top Countries by Revenue
- Top Customers by Revenue

---

## 2️⃣ Customer Analytics

Analyzes purchasing behavior at the customer level.

### KPIs

- Average Customer Lifetime
- Average Revenue per Customer
- Average Orders per Customer
- Average Order Value per Customer

### Visuals

- Purchase Frequency Distribution
- Revenue Distribution
- Customer Lifetime Distribution
- Average Revenue by Purchase Frequency

---

## 3️⃣ RFM Customer Segmentation

Customers are classified using:

- Recency
- Frequency
- Monetary Value

### Customer Segments

- Champions
- Loyal Customers
- Potential Loyalists
- New Customers
- Need Attention
- At Risk
- Lost Customers

### Visuals

- Customer Segment Distribution
- Revenue Contribution by Segment
- Average Revenue per Customer Type
- Revenue Share by Segment

---

## 4️⃣ Retention & Cohort Analysis

Measures customer retention over time.

### KPIs

- Repeat Purchase Rate
- Repeat Customers
- Average Customer Lifetime
- Average Days Between Orders

### Visuals

- Cohort Heatmap
- Repeat Purchase Trend
- Cohort Longevity Trend

---

# 📌 Key Insights

## Executive Summary

- Generated over **€8.9 Million** in revenue during the analysis period.
- Revenue peaked during the holiday season (October–November).
- Average customer placed **4.3 orders**.
- Average customer lifetime was approximately **130 days**.
- Customers returned after approximately **72 days** between purchases.

## Customer Segmentation

- Champions generated the highest average revenue.
- Loyal Customers formed the second largest high-value segment.
- Lost Customers represented the largest customer group, indicating strong opportunities for re-engagement.
- Need Attention customers can be converted into loyal customers with targeted campaigns.

## Retention

- Overall repeat purchase rate was approximately **65.6%**.
- Cohort analysis showed customer retention gradually declines over time, which is typical in retail businesses.
- Customers acquired during holiday periods demonstrated stronger repeat purchase behavior.

---

# 💡 Business Recommendations

## 🎯 Retain High-Value Customers

- Launch VIP loyalty programs
- Offer exclusive discounts
- Provide early access to new products

---

## 🎯 Recover Lost Customers

- Run personalized win-back campaigns
- Offer limited-time promotions
- Send abandoned customer email sequences

---

## 🎯 Increase Customer Lifetime Value

- Cross-sell related products
- Upsell premium products
- Recommend personalized products

---

## 🎯 Improve Repeat Purchases

- Automate post-purchase follow-ups
- Introduce loyalty rewards
- Send reorder reminders

---

## 🎯 Monitor Customer Health

Track customer movement between RFM segments regularly to identify customers at risk before they become inactive.

---

# 🛠️ Tools & Technologies

- Python
- Pandas
- NumPy
- Jupyter Notebook
- Power BI
- DAX
- Excel

---

# 📚 Skills Demonstrated

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Customer Analytics
- RFM Segmentation
- Cohort Analysis
- Customer Retention Analysis
- Power BI Dashboard Development
- DAX Measures
- Business Intelligence
- Data Storytelling

---

# 📁 Repository Structure

```
Customer_Segmentation_Retention_Analysis/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_Business_Understanding.ipynb
│   ├── 02_Exploratory_Data_Analysis.ipynb
│   ├── 03_Customer_Analytics.ipynb
│   ├── 04_RFM_Segmentation.ipynb
│   ├── 05_Cohort_Analysis.ipynb
│   └── 06_Business_Recommendations.ipynb
│
├── dashboards/
│   └── Customer_Segmentation_Retention_Analysis.pbix
│
├── images/
│   ├── Executive_Dashboard.png
│   ├── Customer_Analytics.png
│   ├── RFM_Segmentation.png
│   └── Retention_Cohort_Analysis.png
│
├── README.md
└── requirements.txt
```

---

# 🚀 Future Improvements

- Customer Churn Prediction using Machine Learning
- Customer Lifetime Value (CLV) Prediction
- Product Recommendation System
- Automated Power BI Refresh
- Interactive Drill-through Reports

---

## 👤 Author

**Saranya Jeevanandam**

**Data Analytics | Business Intelligence | Python | SQL | Power BI**

---

⭐ If you found this project helpful, consider giving it a star.