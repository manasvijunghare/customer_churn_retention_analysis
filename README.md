# Customer Churn & Retention Analysis

## Project Overview
An end-to-end data analytics project focused on understanding customer churn, identifying customer behaviour patterns, and discovering opportunities to improve customer retention.

The project uses Python, MySQL, and Power BI to transform raw customer data into actionable business insights.

## Objectives
- Calculate the overall customer churn rate.
- Identify customer segments with high churn.
- Analyse the impact of contract types and payment methods.
- Understand how internet services and support services relate to churn.
- Build an interactive Power BI dashboard.
- Recommend data-driven customer retention strategies.

## Tools & Technologies
- **Python:** Data cleaning, exploratory data analysis (EDA), visualisation.
- **Pandas & NumPy:** Data manipulation and analysis.
- **Matplotlib & Seaborn:** Data visualisation.
- **MySQL:** SQL queries and business analysis.
- **Power BI:** Interactive dashboard and DAX measures.

## Dataset
IBM Telco Customer Churn dataset.

- Total records: 7,043 customers
- Features: 21 columns
- Target variable: `Churn`
- Data includes customer demographics, services, contract details, charges, tenure, and churn status.

## Key Business Insights

| Metric | Finding |
|---|---:|
| Total Customers | 7,043 |
| Churned Customers | 1,869 |
| Active Customers | 5,174 |
| Overall Churn Rate | 26.54% |

### Important Findings
1. **Contract Type:** Month-to-month customers have the highest churn rate (42.71%).
2. **Payment Method:** Customers using electronic checks have a churn rate of 45.29%.
3. **Internet Service:** Fiber optic customers have a churn rate of 41.89%.
4. **Technical Support:** Customers without tech support have a churn rate of 41.64%.
5. **Monthly Charges:** Churned customers pay an average of approximately $74.44 per month, compared with $61.27 for retained customers.
6. **Customer Age Group:** Senior citizens have a higher churn rate (41.68%) than non-senior customers (23.61%).

## Business Recommendations
- Encourage month-to-month customers to switch to longer-term contracts through suitable incentives.
- Investigate customer concerns related to electronic check payments.
- Review the fiber optic customer experience and service quality.
- Offer proactive technical support to customers who do not currently subscribe to it.
- Monitor high-charge, short-tenure customers and provide targeted retention offers.

## Power BI Dashboard

The interactive dashboard provides:
- Customer overview KPIs
- Churn distribution
- Churn analysis by contract type
- Payment method analysis
- Internet service analysis
- Tenure group analysis
- Interactive customer segment filters
![Customer Churn Dashboard](dashboard.png)
## Project Structure

```text
Customer_Churn_Retention_Analysis/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
│   └── 01_Data_Understanding.ipynb
├── sql/
├── powerbi/
│   └── Customer_Churn_Dashboard.pbix
├── reports/
│   ├── eda_business_insights.txt
│   └── business_insights.txt
└── images/
```

## Conclusion
This project demonstrates an end-to-end data analytics workflow, from data cleaning and exploratory analysis to SQL-based business investigation and interactive Power BI reporting.

The findings help identify customer groups associated with higher churn and suggest practical areas for improving retention.

