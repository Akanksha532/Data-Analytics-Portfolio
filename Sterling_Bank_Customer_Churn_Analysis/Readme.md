# Sterling Bank Customer Churn Analysis

## Project Overview
This project focuses on analyzing customer churn and retention for Sterling Bank using Power BI. The primary objective is to understand customer exit patterns, analyze behaviors across different demographic and operational segments, and present actionable insights through interactive dashboards to support strategic decision-making.

---

## Key Metrics & Summary Findings
* **Overall Churn Rate:** 20.37% (~2,000 customers exited)
* **Overall Retention Rate:** 79.63% (~8,000 customers retained)
* **Peak Churn Period:** January recorded the highest churn rate at 21.4%.
* **Lowest Churn Period:** February recorded the lowest churn rate at 17.9%.
* **Demographics:** Female customers accounted for approximately 60% of total churn. Retained customers concentrated around ages 28–40, whereas churned customers were predominantly between ages 35–60.
* **Tenure:** The majority of churned customers had a tenure of 4–5 years.
* **Geography:** France recorded higher female churners, while Germany saw higher male churners.

---

## Data Cleaning & Preparation
Data cleaning and transformations were executed in **Power Query Editor** prior to modeling:
1. **Deduplication:** Checked and removed duplicate records.
2. **Missing Value Handling:** Handled missing values by removing incomplete records.
3. **Data Validation:** Verified data types, consistency, and field suitability for DAX calculations.

---

## Data Modeling & DAX Measures

### Key Measures
| Measure | Description / Purpose |
| :--- | :--- |
| `TotalCustomers` | Calculates the total number of customers. |
| `TotalExitedCustomers` | Calculates the number of exited customers (`Exited = 1`). |
| `RetainedCustomer` | Calculates the number of retained customers (`Exited = 0`). |
| `ChurnRate` | Calculates the percentage of customers who exited. |
| `RetentionRate` | Calculates the percentage of customers retained. |
| `Average_Tenure_ExitedCustomers` | Calculates the average tenure of exited customers. |
| `Average_Tenure_RetainedCustomers` | Calculates the average tenure of retained customers. |

### DAX Formulas
```dax
TotalCustomers = 
COUNT(Bank_Churn[CustomerId])

TotalExitedCustomers = 
CALCULATE(
    COUNT(Bank_Churn[CustomerId]),
    Bank_Churn[Exited] = 1
)

RetainedCustomer = 
CALCULATE(
    COUNT(Bank_Churn[CustomerId]),
    Bank_Churn[Exited] = 0
)

ChurnRate = 
DIVIDE([TotalExitedCustomers], [TotalCustomers]) * 100

RetentionRate = 
(1 - [ChurnRate] / 100) * 100

Average_Tenure_ExitedCustomers = 
CALCULATE(
    AVERAGE(Bank_Churn[Tenure]),
    Bank_Churn[Exited] = 1
)

Average_Tenure_RetainedCustomers = 
CALCULATE(
    AVERAGE(Bank_Churn[Tenure]),
    Bank_Churn[Exited] = 0
)

````

-----

## Dashboard Structure

The Power BI report is organized into four interactive pages:

1.  **Customer Churn Overview:** High-level KPI cards, monthly churn trends, geography/membership breakdown, and gender distribution.
2.  **Geography and Credit Card Analysis:** Exited customers by credit card category, regional segmentation, and gender slicers.
3.  **Customer Demographics and Churn Analysis:** Matrix views by geography/gender, age distribution curves, tenure comparisons, and top 10 exited high-salary customers.
4.  **Customer Retention Analysis:** Retention trends, geographic and demographic combo charts, card ownership exits, and retention rates.

-----

## Business Recommendations

  * **Gender-Targeted Engagement:** Investigate specific causes driving higher churn among female customers (\~60%) and design targeted retention campaigns.
  * **Critical Tenure Window:** Focus retention initiatives on customers approaching the 4–5 year tenure mark.
  * **Regional Strategies:** Tailor strategies in France and Germany based on gender patterns (higher female churn in France vs. higher male churn in Germany).
  * **High-Value Relationship Management:** Assign personalized relationship management for high-salary customers at risk of leaving.

<!-- end list -->




