# DATABEL Customer Churn Analysis

A Power BI practice project that explores one question: **why are customers leaving?**

![Dashboard](images/dashboard.png)

## Overview
A one-page dashboard on customer churn and its context, with filters for Contract Type, State and Group.

## Dataset
- **Source:** online dataset, used for training purposes
- **Table:** `Databel - Data` (imported from CSV), 6,687 customers
- **Fields include:** customer ID, churn label, category and reason, account length, call and data usage, customer service calls, plans, state, gender, age, group, contract type, payment method, monthly and total charges

## Data Cleaning
Power Query steps:
1. Loaded the CSV file.
2. Promoted the first row to headers.
3. Set the column data types.
4. Renamed `Age` to `Age..`.

## Data Model
A single data table, `Databel - Data`, plus a `_measures` table that holds the measures. There are no relationships.

Calculated columns:
- `Charned customer`: 1 if `Churn Label` is "yes", otherwise 0
- `Age` and `Age (bins)`: age grouped into 5-year bands

## DAX Measures
```DAX
TotalCustomer      = COUNTA('Databel - Data'[Customer ID])
ChurnedCustomer    = SUM('Databel - Data'[Charned customer])
retained customers = [TotalCustomer] - [ChurnedCustomer]
Churn Rate         = [ChurnedCustomer] / [TotalCustomer]
Total Charge       = SUM('Databel - Data'[Total Charges])
Avg Monthy Charge  = AVERAGE('Databel - Data'[Monthly Charge])
```

## Dashboard
- KPI cards: total, churned and retained customers, churn rate, total charge, average monthly charge
- Churn rate by customer service calls
- Churned customers by churn category and churn reason
- Customers and churn by state (map)
- Customers and churn rate by age band

## Key Insights
- **26.9%** of customers churned (1,796 of 6,687).
- **Competitors** are the largest churn category (44.8% of churned customers), led by better offers and better devices.
- Churn rate is about **9%** with no service calls and above **87%** with three or more.
- **Month-to-month** contracts churn at 46.3%, compared with 11.3% for one-year and 2.8% for two-year contracts.
- Churn rate rises from the **65+** age bands. The oldest band is small (25 customers), so read it with care.

These are associations in the data and do not prove cause.

## Tools
Power BI Desktop, Power Query, DAX
