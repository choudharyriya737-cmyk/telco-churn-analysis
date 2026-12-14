
# Telco Customer Churn Analysis

## Business problem
A telecom company is losing customers. Which customers leave, why, and how much revenue is at risk?

## Dataset
IBM Telco Customer Churn sample data: 7,043 customers, 21 columns.

## Tools
Python (Pandas), SQLite, Power BI, DAX, Power Query

## Data cleaning
- TotalCharges was stored as text; 11 blank values (customers with 0 months tenure) were set to 0
- Checked for duplicates and missing values (none found)
- Kept "No internet service" separate from "No"

## Key insights
- 26.5% of customers (1,869 of 7,043) churned, putting about $139K (30.5%) of monthly revenue at risk
- Month-to-month contracts churn at 42.7% versus 2.8% on two-year contracts
- Customers in their first 6 months churn at 52.9%, falling to 14.0% after 2 years
- Month-to-month Fiber optic customers account for about $100K of the $139K monthly revenue lost
- No tech support (41.6%), no online security (41.8%) and electronic check payment (45.3%) are linked to higher churn

## Recommendations
- Offer incentives to move month-to-month Fiber customers to annual plans
- Add onboarding and check-ins in the first 6 months
- Bundle a free tech support or security trial
- Encourage autopay over electronic check

## Limitations
This is a single snapshot, so the findings show associations, not proven causes.

## Dashboard
![Overview](page1-overview.png)
![Drivers](page2-drivers.png)
![Recommendations](page3-recommendations.png)
