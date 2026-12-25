#Customer Churn Analysis | Python Data Analytics

## Project Overview

This project explores customer churn patterns to identify the factors associated with customer retention and customer loss. The analysis focuses on contract types, payment methods, customer tenure, internet service categories, and senior-citizen demographics.

The objective is to convert customer data into meaningful insights and provide actionable recommendations that can help businesses improve customer retention.

## Business Objectives

- Identify customer segments with higher churn rates.
- Analyse the relationship between contract types and customer churn.
- Examine how payment methods influence churn patterns.
- Understand the impact of customer tenure on retention.
- Compare churn across internet service categories and customer demographics.
- Develop data-driven recommendations for improving retention.

## Key Findings

| Factor | Customer Churn Rate |
|---|---:|
| Month-to-month contracts | 42% |
| One-year contracts | 11% |
| Two-year contracts | 3% |
| Electronic check payments | 45% |
| Credit card payments | 15% |
| Customer tenure below 1 year | 50% |
| Customer tenure 1–3 years | 35% |
| Customer tenure above 3 years | 15% |
| Fiber Optic users | 30% |
| DSL users | 20% |
| Senior citizens | 41% |
| Non-senior citizens | 26% |

*Note: Percentages are taken from the project's existing analysis summary and have not yet been independently validated against the original dataset.*

## Business Insights

1. **Contract Type:** Month-to-month customers demonstrate substantially higher churn than customers with longer-term contracts.
2. **Payment Method:** Electronic-check users show the highest reported churn rate.
3. **Customer Tenure:** Customers in their first year are more likely to leave, highlighting the importance of early customer engagement.
4. **Internet Service:** Fiber Optic customers show higher churn than DSL customers in the reported analysis.
5. **Customer Demographics:** Senior citizens have a higher reported churn rate than non-senior customers.

## Business Recommendations

- Improve onboarding and customer engagement during the first year.
- Explore retention incentives for month-to-month customers.
- Investigate payment-related customer complaints and friction.
- Examine service quality and customer satisfaction among Fiber Optic users.
- Provide accessible and responsive customer support.

## Visualizations

The analysis summary describes the use of bar charts and line graphs to explore:

- Churn by contract type.
- Churn by payment method.
- Customer tenure versus churn.
- Churn by internet service.
- Churn by customer demographics.

Add the exported charts from the original notebook to the repository to make these findings reproducible.

## Tools & Technologies

- Python
- [Add verified Python libraries from your source code]
- [Add verified visualization libraries]
- Jupyter Notebook (if used)

## Project Structure

```text
customer-churn-analysis/
│
├── data/
│   └── README.md
│
├── notebooks/
│   └── customer_churn_analysis.ipynb
│
├── outputs/
│   └── figures/
│
├── reports/
│   └── Customer_Churn_Analysis_GitHub_Project_Report.docx
│
├── README.md
└── requirements.txt
```

## Limitations

- The current documented findings are descriptive and do not establish causation.
- Statistical significance has not been established.
- Reported percentages require validation against the original dataset.
- Predictive machine learning models are not claimed as part of this analysis.

## Conclusion

This project demonstrates how exploratory data analysis can help identify customer segments associated with higher churn. By examining customer behaviour across multiple categories, businesses can prioritize retention strategies and make more informed decisions.

---

**Project Category:** Data Analytics | Exploratory Data Analysis | Customer Retention

**Author:** Akshay Shrivas
