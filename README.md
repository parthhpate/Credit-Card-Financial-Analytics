# Credit Card Financial Analytics Dashboard
## Project Overview
This project focuses on analyzing credit card transactions and customer behavior using Power BI and PostgreSQL.
The objective is to identify revenue trends, understand customer segments, analyze transaction patterns, and generate meaningful financial insights through interactive dashboards.
---
The project consists of two dashboard reports:
1. Credit Card Transaction Report
2. Credit Card Customer Report
---
## Tools & Technologies
- Power BI – Dashboard development and data visualization
- PostgreSQL – Database creation and data management
- SQL – Database operations and data import
- CSV / Excel – Dataset management
---
## Dashboard Preview
### 1. Credit Card Transaction Report
This dashboard provides insights into credit card transaction performance and financial metrics.
![Credit Card Transaction Report](Screenshots/Credit_Card_Transaction_Report.webp)
---
**Key Performance Indicators:**
- Total Revenue: 57M
- Total Interest: 8M
- Transaction Amount: 46M
- Transaction Count: 667K
---
**Key Analysis:**
- Revenue by card category
- Quarterly revenue and transaction trends
- Revenue by chip type (Swipe, Chip, Online)
- Revenue by expenditure type
- Revenue by education level
- Revenue by customer job category
- Comparison of Blue, Silver, Gold and Platinum card categories
---
### 2. Credit Card Customer Report
This dashboard focuses on customer demographics, income distribution and financial behavior.
![Credit Card Customer Report](Screenshots/Credit_Card_Customer_Report.webp)
**Key Performance Indicators:**
- Total Revenue: 57M
- Total Interest: 7.98M
- Total Income: 588M
- Customer Satisfaction Score: 3.19
**Key Analysis:**
- Weekly revenue trends
- Revenue by age group and gender
- Revenue by income group
- Revenue by marital status
- Revenue by education level
- Revenue by customer job
- Revenue by top 5 states
- Revenue by dependent count
---
## SQL Implementation
PostgreSQL was used for database creation, table management and importing CSV datasets.
The SQL script includes:
1. Creation of the `ccdb` database.
2. Creation of the `cc_detail` transaction table.
3. Creation of the `cust_detail` customer table.
4. Importing transaction data using the COPY command.
5. Importing customer data using the COPY command.
6. Importing additional Week-53 data.
7. Handling date-format issues using PostgreSQL DateStyle.
---
**Database Tables:**
- `cc_detail` – Contains credit card transaction details, card category, annual fees, credit limits, transaction amounts, transaction counts and interest earned.
- `cust_detail` – Contains customer demographics, education, marital status, job, income and satisfaction score.
---
## Repository Structure
```text
Credit-Card-Financial-Analytics/
│
├── Dashboard/
│   └── Credit_Card_Financial_Dashboard.pbix
│
├── SQL/
│   └── Credit_Card_Data_Analysis.sql
│
├── Screenshots/
│   ├── Credit_Card_Transaction_Report.webp
│   └── Credit_Card_Customer_Report.webp
│
├── Dataset/
│   ├── credit_card.csv
│   └── customer.csv
│
└── README.md
```
---
## Key Learnings
- Developing interactive dashboards using Power BI.
- Creating and managing databases using PostgreSQL.
- Importing datasets using SQL commands.
- Understanding financial KPIs and business metrics.
- Analyzing customer demographics and transaction patterns.
- Creating meaningful visualizations for business decision-making.
- Presenting complex data through interactive reports.
## Project Objective
The main objective of this project is to transform raw credit card transaction and customer data into meaningful business insights.
The dashboards help understand financial performance, customer segments, spending behavior and transaction trends, supporting better data-driven decision-making.
## Author
Parth Pate
---
**Skills:** Power BI | SQL | PostgreSQL | Data Analytics
