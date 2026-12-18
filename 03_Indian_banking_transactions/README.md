# Indian Banking Transaction & Fraud Analysis | Power BI

## Project Overview

This project focuses on analyzing Indian banking transactions using Microsoft Power BI. It explores transaction behaviour, payment methods, customer financial profiles, loan patterns and fraudulent transaction indicators.

The objective is to transform raw banking transaction data into meaningful insights through interactive dashboards and data visualization.

## Project Objectives

- Analyze overall banking transaction performance.
- Understand debit and credit transaction patterns.
- Identify popular payment methods and banking channels.
- Analyze customer account types and financial profiles.
- Explore loan distribution and EMI patterns.
- Examine fraudulent transaction patterns and risk indicators.

## Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX
- Data Visualization
- Data Cleaning
- Data Modelling

## Dataset Information

The dataset contains 20 columns related to Indian banking transactions.

Key attributes include:

- Transaction ID
- Customer ID
- Transaction Date and Time
- Account Type
- Transaction Type
- Transaction Amount
- Transaction Direction
- Account Balance
- Merchant Category
- State
- Credit Score
- Loan Information
- EMI Amount
- Transaction Status
- Banking Channel
- KYC Status
- Fraud Indicator

## Data Cleaning & Preparation

Data preparation was performed using Power Query.

Key activities:

- Checked and assigned appropriate data types.
- Reviewed missing values and data quality.
- Checked duplicate transaction identifiers.
- Prepared transaction data for analysis.
- Created a separate Date Table.
- Established a relationship between the Date Table and transaction data.

## Dashboard Pages

### 1. Banking Overview

Provides an overall view of banking transaction performance.

Key KPIs:
- Total Transactions
- Total Transaction Amount
- Total Customers
- Fraud Rate

Visualizations:
- Monthly Transaction Amount Trend
- Debit vs Credit Analysis
- Transaction Status Distribution
- Transactions by Payment Method
- Transaction Amount by State

### 2. Payment Analysis

Explores customer payment behaviour and transaction channels.

Visualizations:
- Transaction Volume by Payment Method
- Transaction Amount by Payment Method
- Transactions by Banking Channel
- Transaction Activity by Hour
- Transaction Status by Payment Method
- Debit vs Credit by Payment Method

### 3. Customer Analysis

Examines customer financial profiles and banking behaviour.

Visualizations:
- Customer Distribution by Account Type
- Customer Distribution by State
- Customer Distribution by Credit Score
- Customers by Loan Type
- Customer KYC Status
- EMI Analysis
- Average Account Balance by Account Type

### 4. Fraud & Risk Analysis

Analyzes fraud-labelled transactions and potential risk patterns.

Visualizations:
- Fraud vs Legitimate Transactions
- Fraud Transactions by State
- Fraud Transactions by Payment Method
- Fraud Transactions by Hour
- Average Transaction Amount by Fraud Status
- Fraud by Account Type
- Fraud by Transaction Status
- Fraud Rate by Payment Method

## DAX Measures

Some important measures created:

- Total Transactions
- Total Transaction Amount
- Average Transaction Amount
- Total Customers
- Total Debit
- Total Credit
- Successful Transactions
- Failed Transactions
- Fraud Transactions
- Legitimate Transactions
- Fraud Rate
- Average Account Balance
- Average Credit Score
- Total EMI Amount
- Loan Customers
- Loan Customer Percentage

## Interactive Features

- Date Range Slicer
- State Slicer
- Payment Method Slicer
- Account Type Slicer
- Transaction Status Slicer
- Synchronized Filters
- Interactive Visuals
- Page Navigation

## Business Value

This dashboard helps explore:

- Banking transaction trends.
- Customer payment preferences.
- Debit and credit movement.
- Customer financial profiles.
- Loan and EMI distribution.
- Fraud-labelled transaction patterns.

## Important Note

The fraud analysis uses the existing `is_fraud` label provided in the dataset. This project focuses on descriptive analysis and visualization; it does not represent a machine-learning fraud detection model.

## Project Structure



## Author

**Shivraj Gore**

Aspiring Data Analyst

Skills: Excel | SQL | Python | Power BI | Data Cleaning | Data Visualization

GitHub: [meranaamshivraj](https://github.com/meranaamshivraj)

LinkedIn: [Shivraj Gore](https://linkedin.com/in/shivraj-gore-0459873b2)
