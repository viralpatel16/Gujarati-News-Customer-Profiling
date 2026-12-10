# Gujarati News Customer Profiling – Media

**Customer Data Profiling | Exploratory Data Analysis | Customer Segmentation**

A data analytics internship project focused on analyzing customer demographics, purchasing behaviour, transaction values, and customer spending patterns for a hypothetical Gujarati digital news platform.

---

## 1. Project Overview

This project focuses on Customer Data Profiling and Exploratory Data Analysis (EDA) for a hypothetical Gujarati digital news platform.

The objective is to understand customer characteristics, analyze purchasing behaviour, identify spending patterns, segment customers based on their spending, and generate meaningful business insights.

The project follows an end-to-end data analytics workflow, starting from synthetic dataset generation and data cleaning to exploratory analysis, statistical testing, and business recommendations.

**Project Details**

| Particular | Details |
|---|---|
| Project Name | Gujarati News Customer Profiling – Media |
| Internship | Data Analytics Internship |
| Organization | MaMo TechnoLabs LLP |
| Domain | Media – Digital News Platform |
| Analysis Period | 1 December 2025 – 30 November 2026 |
| Dataset Type | Synthetic Data |
| Total Records | 75,000 |
| Analysis Tool | Python and Jupyter Notebook |

## 2. Project Objectives

- Analyze customer demographics, including age, gender, city, language, and customer status.
- Understand customer purchase frequency and repeat purchase behaviour.
- Evaluate transaction values and customer spending patterns.
- Identify high-value, medium-value, and low-value customers.
- Perform statistical analysis and hypothesis testing.
- Generate actionable business insights and recommendations.

## 3. Tools and Technologies

| Tool / Library | Purpose |
|---|---|
| Python | Data analysis and processing |
| Jupyter Notebook | Interactive analysis |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SciPy | Statistical testing |

## 4. Dataset Overview

The project uses four synthetic datasets representing different aspects of a digital news platform.

| Dataset | Records | Columns |
|---|---:|---:|
| Customers | 15,000 | 10 |
| Subscriptions | 10,000 | 10 |
| Transactions | 25,000 | 8 |
| Platform Usage | 25,000 | 7 |
| **Total** | **75,000** | — |

The datasets include customer profiles, subscription information, transaction records, and platform usage information.

**Note:** All datasets are synthetic and created for educational and analytical purposes. They do not represent actual customer records.

## 5. Project Structure

```text
Gujarati-News-Customer-Profiling/
│
├── Notebooks/
│   ├── 01_Data_Generation_and_Cleaning.ipynb
│   ├── 02_Customer_Demographic_Analysis.ipynb
│   ├── 03_Purchase_Frequency_Analysis.ipynb
│   ├── 04_Purchase_Value_Analysis.ipynb
│   ├── 05_Initial Customer Segmentation.ipynb
│   └── 06_Statistical_Analysis.ipynb
│
├── Datasets/
│   ├── customers.csv
│   ├── subscriptions.csv
│   ├── transactions.csv
│   └── platform_usage.csv
│
├── Cleaned_Datasets/
│   ├── Cleaned_Customer.csv
│   ├── Cleaned_subscriptions.csv
│   ├── Cleaned_transactions.csv
│   └── Cleaned_Platform_usage.csv
│
├── customer_analysis.csv
│
└── Final EDA Summary Report (PDF)
```

## 6. Analysis Workflow

The project is divided into six Jupyter notebooks.

| Notebook | Analysis | Description |
|---|---|---|
| 01 | Dataset Generation, Cleaning & Validation | Generated datasets, handled data quality issues, and validated records. |
| 02 | Customer Demographic Analysis | Analyzed customer age, gender, location, language, and status. |
| 03 | Purchase Frequency Analysis | Examined purchase frequency and identified one-time and repeat customers. |
| 04 | Purchase Value Analysis | Analyzed transaction values, customer spending, and spending categories. |
| 05 | Initial Customer Segmentation | Segmented customers into Low, Medium, and High Value groups. |
| 06 | Statistical Analysis & Hypothesis Testing | Compared average spending between Male and Female customers using a statistical test. |

## 7. Key Findings and Business Insights

### 7.1 Customer Demographic Analysis

- Total customers analyzed: 15,000.
- Average customer age: 37.33 years.
- Male customers: 59.59%.
- Gujarati preferred language: 84.52%.
- Ahmedabad had the highest customer representation at 25.39%.
- Active customers: 80.19%.

**Insight:** The synthetic customer base is predominantly Gujarati-speaking, with Ahmedabad contributing the highest number of customers.

### 7.2 Purchase Frequency Analysis

- Customers with successful purchases: 11,915.
- Repeat customers: 7,022 (58.93%).
- One-time customers: 4,893 (41.07%).
- Average purchases per purchasing customer: 2.
- Maximum purchases by one customer: 8.

**Insight:** Repeat customers represent a larger share of purchasing customers, while a significant one-time customer group provides an opportunity for retention campaigns.

### 7.3 Purchase Value Analysis

- Total successful purchase value: ₹36,61,725.
- Successful transactions: 23,835.
- Average transaction value: ₹153.63.
- Median transaction value: ₹20.
- Subscription transactions contributed approximately 95.31% of total purchase value.

**Insight:** Subscription transactions represent the largest contribution to total purchase value in the generated dataset.

### 7.4 Initial Customer Segmentation

Customers were divided into three spending segments using the 33rd and 67th percentile thresholds.

| Segment | Customers | Percentage |
|---|---:|---:|
| High Value | 4,946 | 32.97% |
| Medium Value | 4,485 | 29.90% |
| Low Value | 5,569 | 37.13% |
| **Total** | **15,000** | **100%** |

High Value customers contributed approximately 89.37% of total customer spending.

**Insight:** High Value customers account for the majority of total spending, making customer retention an important business priority.

### 7.5 Statistical Analysis and Hypothesis Testing

A Welch's Independent Samples t-test was performed to compare average spending between Male and Female customers.

| Metric | Result |
|---|---:|
| Male Average Spending | ₹246.59 |
| Female Average Spending | ₹244.01 |
| T-statistic | 0.4021 |
| P-value | 0.6876 |
| Significance Level | 0.05 |

**Conclusion:** Since the p-value is greater than 0.05, there is insufficient statistical evidence of a significant difference in average spending between Male and Female customers.

## 8. Business Recommendations

Based on the analysis, the following recommendations can be considered:

1. **Customer Retention:** Focus on retaining High Value customers through engagement and loyalty initiatives.
2. **Repeat Purchases:** Develop follow-up campaigns to encourage one-time customers to make additional purchases.
3. **Customer Conversion:** Encourage Low Value customers to explore premium content and subscription services.
4. **Subscription Monitoring:** Monitor subscription renewals and customer activity.
5. **Targeted Campaigns:** Use language and location-based campaigns to improve customer engagement.
6. **Performance Monitoring:** Track customer retention, repeat purchases, average revenue per customer, and subscription renewals.

## 9. Limitations

- The project uses synthetic datasets rather than real-world customer information.
- The findings represent the generated dataset and should not be interpreted as actual market behaviour.
- Statistical conclusions are limited to the available synthetic data and selected analysis groups.
- Business recommendations are proposed insights and would require validation using real business data.

## 10. Final Outcome

This project demonstrates an end-to-end data analytics workflow involving:

- Dataset generation and preparation.
- Data cleaning and validation.
- Exploratory Data Analysis.
- Customer demographic analysis.
- Purchase frequency and purchase value analysis.
- Customer segmentation.
- Statistical analysis and hypothesis testing.
- Business insights and recommendations.

The project helped develop practical experience in Python-based data analysis, data visualization, statistical methods, and business-oriented analytical thinking.

---

**Developed as part of the Data Analytics Internship at MaMo TechnoLabs LLP.**

**Author:** Viral Patel
