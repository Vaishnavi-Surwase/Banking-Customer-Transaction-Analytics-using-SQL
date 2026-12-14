# Banking-Customer-Transaction-Analytics-using-SQL

## Project Overview

Banking Customer & Transaction Analytics is a SQL-based data analytics project developed using MySQL. The project focuses on analysing synthetic banking data to understand customer distribution, account ownership, transaction trends, transaction performance and branch operations.

The objective is to use SQL queries to explore banking data, identify patterns and generate meaningful business observations.

## Project Information

| Project Details | Description |
|---|---|
| Project Name | Banking Customer & Transaction Analytics |
| Project Type | Data Analytics |
| Database | Banking_Analytics |
| Database Tool | MySQL Workbench |
| SQL Version | MySQL 8.0.44 |
| Dataset | 6,110 Synthetic Records |
| Business Questions | 20 |

## Database Structure

The project database contains four relational tables connected through primary and foreign keys.

| Table Name | Number of Records | Description |
|---|---:|---|
| Customers | 500 | Customer information |
| Branches | 10 | Banking branch information |
| Accounts | 600 | Customer account details |
| Transactions | 5,000 | Banking transaction records |
| **Total** | **6,110** | **Records** |

### Table Details

**1. Customers**
- customer_id (Primary Key)
- customer_name
- age
- gender
- city
- registration_date

**2. Branches**
- branch_id (Primary Key)
- branch_name
- city
- state
- branch_code

**3. Accounts**
- account_id (Primary Key)
- customer_id (Foreign Key)
- branch_id (Foreign Key)
- account_type
- account_balance
- opening_date
- account_status

**4. Transactions**
- transaction_id (Primary Key)
- account_id (Foreign Key)
- transaction_type
- amount
- transaction_date
- status
- transaction_channel

## SQL Concepts Used

The project demonstrates the following SQL concepts:

- SELECT, WHERE and ORDER BY
- COUNT(), SUM(), AVG() and ROUND()
- GROUP BY and HAVING
- INNER JOIN and LEFT JOIN
- CASE WHEN statements
- Subqueries
- Common Table Expressions (CTEs)
- RANK() and DENSE_RANK()
- Window Functions
- Date Functions

## Business Analysis

The project includes 20 SQL business questions covering the following areas:

**1. Transaction Analysis**
- Transaction volume by transaction type.
- Transaction status distribution.
- Transaction value and average transaction amount.
- Monthly transaction activity.

**2. Customer Analysis**
- Customer distribution across cities.
- Top 10 customers by successful transaction value.
- Customers holding multiple accounts.
- Customers with above-average successful transaction values.

**3. Account Analysis**
- Account type distribution.
- Average and total account balance by account type.
- Accounts with the highest transaction activity.
- Accounts without successful transactions.

**4. Branch Performance Analysis**
- Branch-wise account distribution.
- Successful transaction value by branch.
- Branch ranking using RANK().

**5. Banking Channel Analysis**
- Transaction volume by banking channel.
- Transaction success and failure percentages.
- Channel ranking using DENSE_RANK().

## Dataset Information

The project uses synthetic data generated for analysis and practice.

Transaction records include:

- **Transaction Types:** Deposit, Withdrawal and Transfer.
- **Transaction Statuses:** Success, Failed and Pending.
- **Transaction Channels:** ATM, Mobile Banking, Internet Banking and Branch.
- **Transaction Period:** 12 months.

## Key Project Outcomes

- Created a relational database containing four connected tables.
- Generated and analysed 6,110 synthetic banking records.
- Performed data validation and checked primary and foreign key relationships.
- Developed 20 SQL business analysis queries.
- Analysed customer, account, branch and transaction performance.
- Used SQL aggregation, joins, subqueries and window functions to answer business questions.

## Tools & Technologies

- MySQL 8.0.44
- MySQL Workbench
- SQL
- Python
- CSV

## Data Disclaimer

This project uses synthetic banking data generated for educational and portfolio purposes. It does not contain real customer information or actual banking transactions.

All business observations are based on the results obtained from the SQL queries. Transaction value represents the sum of transaction amounts and should not be interpreted as bank revenue, profit or account balance.
