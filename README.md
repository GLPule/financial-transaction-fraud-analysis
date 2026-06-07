# Financial Transaction & Fraud Analysis (Excel Project)

## Overview

This project analyzes financial transaction data to identify patterns, anomalies and potential indicators of fraudulent activity. The analysis focuses on transaction behavior, fraud distribution and risk indicators using Excel based data exploration and visualization techniques.

The goal of this project is to simulate how a data analyst in a financial institution would investigate transaction data to uncover suspicious patterns and support fraud detection.

---

## Objectives

* Analyze transaction behavior across different transaction types
* Identify where fraud is most likely to occur
* Detect patterns associated with fraudulent activity
* Develop simple risk indicators based on transaction data
* Present insights through a clean and professional dashboard

---

## Dataset Description

The dataset represents simulated financial transactions over a 30-day period.

### Key Fields:

* **step** – Time unit (1 step = 1 hour)
* **type** – Transaction type (CASH-IN, CASH-OUT, TRANSFER, PAYMENT, DEBIT)
* **amount** – Transaction value
* **nameOrig** – Sender account
* **oldbalanceOrg / newbalanceOrig** – Sender balance before and after transaction
* **nameDest** – Recipient account
* **oldbalanceDest / newbalanceDest** – Recipient balance before and after transaction
* **isFraud** – Indicates fraudulent transactions
* **isFlaggedFraud** – Flags large suspicious transactions

---

## Data Preparation

Additional columns were created to enhance analysis and identify transaction behavior:

* **Origin Balance Check** – Validates sender balance consistency
* **Destination Balance Check** – Validates recipient balance consistency
* **Transaction Risk Level** – Categorizes transactions based on proportion of balance used
* **Transaction Size Category** – Classifies transactions as Small, Medium or Large
* **Account Emptied Flag** – Identifies transactions that fully deplete an account
* **Transaction Status** – Classifies transactions (Successful, Failed, Settlement Failure, Balance Anomaly)

---
##  Dashboard Preview
![Dashboard](screenshots/Dashboard1.JPG)
![Dashboard](screenshots/Dashboard2.JPG)
![Dashboard](screenshots/Dashboard3.JPG)
![Dashboard](screenshots/Dashboard4.JPG)

## Dashboard Features

The Excel dashboard includes:

### KPI Metrics

* Total Transaction Amount Based On The Type
* Total Transactions Amount
* Fraud Cases
* Fraud Rate (%)

### Transaction Overview

* Transaction Value by Type

### Fraud Analysis

* Fraud Count by Transaction Type And Their Size

### Risk Indicators

* Transactions by Risk Level
* Fraud vs Transaction Size

### Anomaly Analysis

* Transaction Status Breakdown

---

## Key Insights

* Fraud is highly concentrated in **CASH_OUT** and **TRANSFER** transactions
* Large-value transactions show a higher likelihood of fraud
* Fraudulent activity often involves **rapid movement of funds followed by withdrawal**
* A significant number of fraud cases involve **accounts being fully or nearly emptied**
* Transaction anomalies (balance inconsistencies) highlight potential system or processing issues

---

## Approach

The analysis follows an exploratory approach:

1. Data cleaning and preparation in Excel
2. Creation of derived features (risk, balance checks, transaction status)
3. Pivot table analysis for pattern detection
4. Dashboard development for visualization
5. Insight generation based on observed trends

---

## Tools Used

* Microsoft Excel

  * Pivot Tables
  * Data Cleaning
  * Calculated Columns
  * Dashboard Design

---

## Future Improvements

* Implement analysis using Python (Pandas) for large scale data processing
* Build machine learning models for fraud prediction
* Improve fraud detection using time based transaction patterns
* Develop interactive dashboards using Power BI or Tableau

---

## Conclusion

This project demonstrates how transaction data can be analyzed to uncover fraud patterns and risk indicators using Excel. It highlights the importance of understanding transaction behavior, identifying anomalies and using data-driven insights to support fraud detection in financial systems.

---

### N:B Dataset not included due to size limits.
Download here: https://drive.google.com/drive/folders/10UCSnFceusOCHiM04c5ip2-kLnhbTIJN?usp=sharing

