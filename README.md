# ApexPlanet Task 4 – Data Storytelling & Statistical Validation

## Project Overview

This project is part of the **ApexPlanet Data Analytics Internship – Task 4: Data Storytelling & Statistical Validation**.

The objective of this task was to transform the analysis completed in the previous tasks into a clear business story, present the findings through a professional presentation, and apply statistical validation to support key business insights.

The project combines **data analysis, business storytelling, customer segmentation, statistical hypothesis testing, and business recommendations**.

---

## Task Objective

The objective of Task 4 was to:

- Craft a clear and compelling data story from the analysis completed in Tasks 1–3.
- Develop a professional final presentation focused on business impact.
- Formulate and test a business hypothesis using an appropriate statistical method.
- Interpret the statistical results and translate them into actionable business recommendations.
- Present the final insights in a stakeholder-friendly format.

---

## Dataset Overview

The analysis is based on a sales transaction dataset containing:

- **1,000 sales records**
- **12 variables**
- **5,435 units sold**
- **992 distinct orders**
- **947 unique customers**

### Key Variables

- Order_ID
- Order_Date
- Customer_ID
- Customer_Name
- Age
- Gender
- City
- Product
- Category
- Quantity
- Unit_Price
- Total_Sales

---

## Data Quality Summary

The dataset was reviewed and validated before analysis.

| Data Quality Check | Result |
|---|---:|
| Total Records | 1,000 |
| Missing Age Values | 21 |
| Missing City Values | 14 |
| Repeated Order IDs | 9 |
| Completely Duplicate Rows | 0 |
| Invalid Numeric Values | 0 |

Repeated Order IDs were investigated and were not treated as duplicate transactions because the underlying transaction information differed.

---

## Executive KPI Snapshot

| KPI | Value |
|---|---:|
| Total Sales | ₹139.40M |
| Total Orders | 992 |
| Average Order Value | ₹140.52K |
| Total Customers | 947 |
| Total Quantity Sold | 5,435 |

These KPIs establish the overall scale of the business before deeper category, customer, geographic and temporal analysis.

---

## Key Business Insights

### 1. Category Performance

**Electronics** is the leading category.

- Electronics Sales: **₹50.78M**
- Electronics Orders: **354**

The analysis indicates that Electronics has materially higher transaction activity than the other categories.

### 2. Product Performance

- **Mobile:** 1,088 units sold
- **Laptop:** ₹25.44M sales

Product-level analysis provides an additional perspective on category performance.

### 3. Geographic Performance

**Patna** recorded the highest city-level sales:

- **₹19.29M**

This indicates an opportunity to use city-level performance when planning campaigns, distribution and market development.

### 4. Monthly Performance

**March 2025** recorded the highest monthly sales:

- **₹13.06M**

This can support further investigation into campaign timing, seasonality and demand patterns.

---

## Customer Segmentation

Customers were segmented based on their total sales contribution.

### Segmentation Criteria

| Customer Segment | Threshold |
|---|---:|
| High Value | ≥ ₹500K |
| Medium Value | ₹100K – ₹499,999 |
| Standard Value | < ₹100K |

### Segment Results

| Segment | Customers | Sales |
|---|---:|---:|
| High Value | 9 | ₹54.28M |
| Medium Value | 167 | ₹57.49M |
| Standard Value | 771 | ₹76.48M |

The segmentation highlights differentiated opportunities for customer retention, upselling, cross-selling and frequency growth.

---

# Hypothesis Testing

## Business Question

**Are sales transactions equally distributed across the five product categories?**

### Null Hypothesis (H₀)

Sales transactions are equally distributed across the five product categories.

### Alternative Hypothesis (H₁)

Sales transactions are not equally distributed across the five product categories.

---

## Statistical Test

A **Chi-Square Goodness-of-Fit Test** was selected to compare the observed category transaction frequencies with the expected frequencies under an equal-distribution assumption.

### Test Parameters

- Significance Level (α): **0.05**
- Number of Categories: **5**
- Total Transactions: **1,000**
- Expected Transactions per Category: **200**

---

## Observed vs Expected Transactions

| Category | Observed | Expected |
|---|---:|---:|
| Electronics | 354 | 200 |
| Education | 178 | 200 |
| Grocery | 153 | 200 |
| Furniture | 159 | 200 |
| Fashion | 156 | 200 |

---

## Statistical Result

- **Chi-Square Statistic (χ²): 150.13**
- **Degrees of Freedom: 4**
- **Critical Value: 9.49**
- **p-value: < 0.001**
- **Significance Level: 0.05**

### Decision

**Reject H₀**

Because the calculated chi-square statistic is substantially greater than the critical value and the p-value is below 0.05, the result is statistically significant.

### Conclusion

There is sufficient statistical evidence to conclude that the distribution of sales transactions across the five product categories is significantly different from an equal distribution.

The statistical test validates the uneven category distribution identified during the exploratory analysis. It does not establish that category membership causes higher or lower sales.

---

## Business Recommendations

### 1. Retain High Value Customers

Use personalized engagement, loyalty benefits, priority service and retention campaigns to protect valuable customer relationships.

### 2. Grow Medium Value Customers

Use cross-selling, product bundles, personalized offers and repeat-purchase campaigns to increase customer value.

### 3. Develop the Standard Value Customer Base

Use targeted promotions and product recommendations to increase purchase frequency and order value.

### 4. Optimize Category & Location Strategy

Align inventory, promotions and market-development activities with stronger-performing categories and cities.

### 5. Investigate Category-Level Drivers

Electronics shows significantly higher transaction activity than the equal-distribution benchmark. Further analysis can investigate product mix, customer preferences, pricing, promotions and other potential drivers.

---

## From Data to Decision

The overall Task 4 story connects:

**₹139.40M Sales**

↓

**Electronics as Leading Category**

↓

**Customer Value Segmentation**

↓

**Statistical Validation**

↓

**χ² = 150.13, p < 0.001**

↓

**Targeted Business Action**

The analysis demonstrates how raw transaction data can be transformed into statistically supported business insights and actionable recommendations.

---

## Tools & Technologies

- Microsoft Excel
- Power BI
- SQL
- Python
- Pandas
- GitHub
- Data Visualization
- Exploratory Data Analysis
- Statistical Hypothesis Testing
- Chi-Square Goodness-of-Fit

---

## Project Deliverables

This repository contains the following Task 4 deliverables:

### Final Presentation

`ApexPlanet_Task_4_Final_Presentation.pdf`

Professional stakeholder presentation covering:

- Data story
- Executive KPIs
- Category and product performance
- Geographic and monthly insights
- Customer segmentation
- Hypothesis testing
- Statistical results
- Business recommendations

### Hypothesis Testing Summary

`ApexPlanet_Task_4_Hypothesis_Testing_Summary.docx`

Detailed statistical documentation covering:

- Business question
- H₀ and H₁
- Statistical methodology
- Observed and expected frequencies
- Chi-square calculation
- Degrees of freedom
- Critical value
- p-value
- Statistical decision
- Business interpretation
- Recommendations
- Limitations

---

## Project Outcome

This project demonstrates the complete transition from **data → insight → statistical evidence → business decision**.

The analysis shows that category transaction activity is significantly uneven and that customer segments require differentiated strategies.

The final recommendations focus on:

- Protecting high-value revenue
- Growing medium-value customers
- Developing the broader customer base
- Optimizing category and geographic strategy
- Using statistical evidence to strengthen business decisions

---
