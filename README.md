# Telco Customer Churn Analysis

## 1. Project Overview

This project analyzes customer churn data from a telecommunications company. It explores which customer groups are more likely to leave and identifies areas the company could investigate to improve retention.

The analysis uses Python to examine customer tenure, contract type, payment method, subscribed services, monthly charges, and other customer details.

## 2. Business Problem

Customer churn can reduce a telecom company’s customer base and recurring revenue. Without understanding which customers are more likely to leave, the company may struggle to focus its retention efforts.

This project explores churn patterns in the customer data to help identify groups that may need further investigation.

## 3. Business Objectives

- Measure the overall customer churn rate.
- Compare churn across tenure and contract groups.
- Examine churn by payment method and subscribed services.
- Compare monthly charges for churned and retained customers.
- Identify customer segments for further investigation.
- Provide recommendations based on the analysis.

## 4. Dataset Description

The project uses the `Telco-Customer-Churn.csv` dataset.

The dataset contains **7,043 customer records** and **21 columns**. Each row represents one customer.

The columns describe:

- **Customer details:** `customerID`
- **Demographics and household:** `gender`, `SeniorCitizen`, `Partner`, `Dependents`
- **Subscribed services:** `PhoneService`, `MultipleLines`, `InternetService`, `OnlineSecurity`, `OnlineBackup`, `DeviceProtection`, `TechSupport`, `StreamingTV`, `StreamingMovies`
- **Account details:** `tenure`, `Contract`, `PaperlessBilling`, `PaymentMethod`, `MonthlyCharges`, `TotalCharges`
- **Churn outcome:** `Churn`

`customerID` identifies a customer; it is not a measure of customer behavior. In the raw CSV, `TotalCharges` is read as text and has 11 blank values, so it should be converted to a numeric type before calculations.

## 5. Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis |
| Pandas | Data cleaning and analysis |
| Matplotlib / Seaborn | Data visualization |
| Jupyter Notebook | Analysis and documentation |
| Git & GitHub | Version control and project documentation |

## 6. Analytical Methodology

The project follows a structured analytical workflow:

1. **Data Understanding**
   - Examine the dataset’s rows, columns, and data types.
   - Identify customer, service, account, and churn fields.

2. **Data Quality Checks**
   - Check for missing values and blank strings.
   - Check for duplicate customer records.
   - Convert charge and tenure columns to appropriate data types.

3. **Exploratory Data Analysis**
   - Calculate the overall churn rate.
   - Compare churn across customer segments.
   - Examine monthly charges by churn status.
   - Use group sizes and churn counts alongside churn rates.

4. **Business Insights**
   - Identify groups with higher churn.
   - Consider customer counts and monthly-charge exposure.
   - State findings as associations, not proof of cause.

5. **Recommendations**
   - Suggest customer groups and experiences for the business to investigate.

## 7. Key Business Questions

1. What percentage of customers have churned?
2. Is churn more common among customers with shorter tenure?
3. Which contract type has the highest churn rate?
4. Does month-to-month contracting appear associated with higher churn?
5. Which payment method has the highest churn rate?
6. How do monthly charges differ between churned and retained customers?
7. Do customers with OnlineSecurity or TechSupport have different churn rates?
8. Do partner or dependent status groups have different churn rates?
9. Which customer segment should the company investigate first?
10. Which metrics are useful for prioritization: churn count, churn rate, or monthly-charge exposure?

## 8. Preliminary Findings

Based on the analysis of the supplied dataset:

- **Overall churn:** 1,869 of 7,043 customers churned, giving an overall churn rate of **26.54%**.
- **Contract type:** Month-to-month customers had a **42.71%** churn rate. The rate was **11.27%** for one-year contracts and **2.83%** for two-year contracts.
- **Tenure:** Customers with 0–12 months of tenure had a **47.44%** churn rate. For 13–48 months, it was **23.64%**; for 49–72 months, **9.51%**.
- **Tenure detail:** For the specific 13–24 month range, 294 of 1,024 customers churned, a rate of **28.71%**.
- **Payment method:** Electronic-check customers had the highest churn rate at **45.29%**.
- **Monthly charges:** Average monthly charges were **$74.44** for churned customers and **$61.27** for retained customers.
- **Services:** Churn was higher among customers without OnlineSecurity or TechSupport than among customers with those services.
- **Initial segment to investigate:** Month-to-month customers with 0–12 months of tenure had a **51.35%** churn rate (1,024 churned customers out of 1,994).

The tenure ranges above are different groupings, so their rates should be interpreted separately. These findings describe patterns in the dataset and do not establish what caused customers to churn.

## 9. Business Recommendations

Potential areas for further investigation include:

- Review the early customer experience for month-to-month customers, especially during their first year.
- Investigate the billing and payment experience of electronic-check customers.
- Explore whether customers understand and value services such as OnlineSecurity and TechSupport.
- Use churn rate to compare groups, churn count to understand the number of affected customers, and monthly-charge exposure to add a revenue perspective.
- Test retention ideas with a suitable comparison group before applying them broadly.

## 10. Repository Structure
