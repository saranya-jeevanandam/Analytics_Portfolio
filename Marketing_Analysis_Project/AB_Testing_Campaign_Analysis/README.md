# A/B Testing Campaign Analysis

## Project Overview

This project evaluates the performance of a Test Campaign against a Control Campaign using marketing funnel analysis, KPI evaluation, and statistical hypothesis testing.

The goal is to determine whether the Test Campaign should replace the existing Control Campaign.

---

## Business Objective

Evaluate whether the Test Campaign delivers better business outcomes than the Control Campaign.

---

## Dataset

The dataset contains daily campaign performance metrics including:

- Spend
- Impressions
- Reach
- Website Clicks
- Searches
- View Content
- Add To Cart
- Purchases

---

## Analysis Workflow

### 1. Data Quality Checks

- Missing value analysis
- Duplicate checks
- Data validation

### 2. Exploratory Data Analysis

- Campaign performance comparison
- Traffic and engagement analysis

### 3. Funnel Analysis

Customer journey analysis:

Impressions → Clicks → Searches → View Content → Add To Cart → Purchase

### 4. KPI Analysis

Calculated:

- CTR
- Conversion Rate
- Search Rate
- View Content Rate
- Add To Cart Rate
- CPC
- CPA

### 5. Statistical Testing

Performed hypothesis testing to determine whether observed differences were statistically significant.

### 6. Business Recommendation

Provided final business recommendation based on performance and statistical evidence.

---

## Key Findings

- Test Campaign generated significantly higher CTR.
- Control Campaign delivered stronger mid-funnel performance.
- Control Campaign achieved lower CPA.
- No statistically significant increase in purchases was observed.

---

## Recommendation

Retain the Control Campaign and conduct a follow-up experiment before full deployment of the Test Campaign.

---

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- SciPy
- Jupyter Notebook
