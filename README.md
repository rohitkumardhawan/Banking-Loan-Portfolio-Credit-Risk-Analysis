# 🏦 Banking Loan Portfolio & Credit Risk Analysis

## 📌 Project Overview

This project presents an end-to-end **Banking Loan Portfolio and Credit Risk Analysis** developed using **Microsoft Power BI and Excel**.

The dashboard analyzes a large Indian banking loan portfolio to evaluate **loan exposure, default risk, borrower profiles, portfolio concentration, interest rate spreads, and loan product performance**.

The objective of this project is to transform raw banking data into meaningful financial insights that can support **credit risk monitoring, portfolio management, and strategic lending decisions**.

---

## 🎯 Business Objectives

The analysis focuses on answering key financial and credit risk questions:

- What is the total loan portfolio exposure?
- What percentage of loans are defaulted?
- Which loan products have the highest default risk?
- Which customers can be classified as high-risk borrowers?
- How does credit score affect loan default rates?
- Which regions have the highest loan exposure?
- How does borrower income relate to loan amount?
- Which loan products generate the highest interest rate spread?
- How is the portfolio distributed across loan maturity periods?
- Which borrower segments contribute the most to the loan portfolio?

---

## 📊 Dataset Overview

The analysis is based on a structured banking dataset containing:

| Dataset | Records | Description |
|---|---:|---|
| Loan Portfolio Master | 18,500 | Loan amount, interest rate, term, status and customer loan records |
| Customer Demographics | 15,000 | Customer income, age, employment, credit score and geographic information |
| Loan Product Catalog | 6 | Loan product rates, minimum credit score and maximum loan terms |

### Key Data Fields

- Loan ID
- Customer ID
- Loan Type
- Loan Amount
- Interest Rate
- Loan Term
- Loan Status
- Annual Income
- Employment Type
- Credit Score
- Geographic Region
- Base Interest Rate

---

## 🛠️ Tools & Technologies

- **Power BI** – Dashboard development and financial visualization
- **Power Query** – Data cleaning and transformation
- **DAX** – Financial KPIs, risk metrics and calculated measures
- **Microsoft Excel** – Source data management
- **Data Modeling** – Creating relationships between loan, customer and product tables

---

## 📈 Key Financial KPIs

The dashboard tracks important portfolio and credit risk indicators:

- 💰 **Total Loan Portfolio:** ₹3,389.77 Cr
- 📑 **Total Loans:** 18.5K
- 🏦 **Active Loan Amount:** ₹2,875.93 Cr
- ⚠️ **Default Rate:** 6.41%
- 📉 **Average Interest Rate:** 12.19%
- 🚨 **Defaulted Loans:** 1K+
- 💸 **Total Defaulted Loan Amount:** ₹202.49 Cr
- 👥 **High Risk Customers:** 297
- 📊 **Average Credit Score:** 724.51
- 📈 **Interest Rate Spread:** 1.10%

---

## 📊 Dashboard Pages

### 1️⃣ Executive Loan Portfolio Dashboard

Provides a high-level overview of the overall banking loan portfolio.

**Key Analysis:**

- Total loan portfolio value
- Active loan exposure
- Overall default rate
- Monthly loan disbursement trends
- Loan portfolio by product
- Loan amount distribution
- Geographic loan exposure
- Loan maturity analysis
- Loan status breakdown
- Borrower gender distribution

![Executive Loan Portfolio Dashboard](https://github.com/rohitkumardhawan/Banking-Loan-Portfolio-Credit-Risk-Analysis/blob/cc9afd3db13c4c539e6ecf2165795abae6fbc641/Executive%20Loan%20Portfolio%20Dashboard.png))

---

### 2️⃣ Credit Risk & Default Analysis

Focused on identifying default patterns and high-risk borrower segments.

**Key Analysis:**

- Default rate by loan type
- Default rate trend over time
- Default amount by region
- Default rate by income group
- Default risk by employment type
- Credit score risk segmentation
- Default loan amount buckets
- Top default customers
- Gender-wise default analysis

![Credit Risk Dashboard](https://github.com/rohitkumardhawan/Banking-Loan-Portfolio-Credit-Risk-Analysis/blob/cc9afd3db13c4c539e6ecf2165795abae6fbc641/Credit%20Risk%20%26%20Default%20Analysis.png)

---

### 3️⃣ Loan Product Profitability Analysis

Analyzes loan products from a portfolio performance and pricing perspective.

**Key Analysis:**

- Actual interest rate vs base rate
- Interest rate spread by loan product
- Portfolio value by loan product
- Loan volume by product
- Average loan size
- Product-level default rates

![Loan Product Profitability Dashboard](https://github.com/rohitkumardhawan/Banking-Loan-Portfolio-Credit-Risk-Analysis/blob/cc9afd3db13c4c539e6ecf2165795abae6fbc641/Loan%20Product%20Profitability%20Analysis.png)

---

### 4️⃣ Customer & Borrower Analysis

Analyzes borrower financial profiles and portfolio concentration.

**Key Analysis:**

- Customer income segmentation
- Average loan amount by income group
- Credit score tier distribution
- Loan exposure by employment type
- Credit score analysis by age group
- Customer distribution by age
- Loan amount exposure by age group
- Loan-to-income analysis
- Risky loan exposure

![Customer Borrower Analysis](https://github.com/rohitkumardhawan/Banking-Loan-Portfolio-Credit-Risk-Analysis/blob/cc9afd3db13c4c539e6ecf2165795abae6fbc641/CUSTOMER%20FINANCIAL%20PROFILE.png)

---

## 🧮 Key DAX Measures & Calculations

The Power BI model includes calculated measures for:

- Total Loan Amount
- Active Loan Amount
- Default Rate
- Defaulted Loan Amount
- Average Interest Rate
- Average Base Interest Rate
- Interest Rate Spread
- Average Loan Amount
- Average Credit Score
- Loan-to-Income Ratio
- High Risk Customer Count
- High Risk Active Exposure
- Product-Level Default Rate

These measures were developed using **DAX and filter context techniques** to create dynamic financial analysis.

---

## 💡 Key Insights

### 🔴 Credit Risk

- The overall loan portfolio default rate is approximately **6.41%**.
- Micro-Business Credit shows the highest product-level default rate.
- Customers in high-risk credit score bands demonstrate significantly higher default rates.
- A concentrated group of high-risk active customers represents material loan exposure.

### 💰 Portfolio Analysis

- Housing Asset Loans represent the largest portion of the total loan portfolio.
- The portfolio has a total exposure of approximately **₹3,389.77 Cr**.
- Active loans account for the majority of the total loan portfolio.
- Loan exposure varies significantly across geographic regions.

### 📈 Product Profitability

- Interest rate spreads differ across loan products.
- Micro-Business Credit carries a higher average interest rate compared with other products.
- Housing Asset Loans contribute the largest portfolio value.
- Product profitability must be evaluated together with product-level default risk.

### 👥 Customer Analysis

- The majority of customers fall within the middle-income segments.
- Credit score distribution shows a large concentration of customers in good and prime credit tiers.
- Salaried corporate borrowers represent significant loan exposure.
- Loan amount and borrower income demonstrate varying risk and exposure patterns.

---

## 🔍 Data Modeling

The Power BI data model connects three primary tables:

```text
Customer_Demographics
        │
        │ CustomerID
        ▼
Loan_Portfolio_Master
        │
        │ LoanTypeID
        ▼
Loan_Product_Catalog

```
## 📂 Project Structure

```text
Banking-Loan-Portfolio-Credit-Risk-Analysis/
│
├── README.md
│
├── Banking_Loan_Portfolio_&_Credit_Risk_Analysis.pbix
│
├── Indian_Banking_Loan_Portfolio.xlsx
│
└── screenshots/
    ├── executive-loan-dashboard.png
    ├── credit-risk-dashboard.png
    ├── loan-product-profitability.png
    └── customer-analysis-dashboard.png

```
## ▶️ How to Run the Project

Follow the steps below to open and explore the Power BI dashboard locally.

### 1. Clone the Repository

```bash
git clone https://github.com/rohitkumardhawan/Banking-Loan-Portfolio-Credit-Risk-Analysis.git
```

### 2. Open the Project Folder

After cloning the repository, open the downloaded project folder on your system.

### 3. Install Power BI Desktop

Make sure **Microsoft Power BI Desktop** is installed on your computer.

### 4. Open the Power BI Dashboard

Open the following `.pbix` file:

```text
Banking_Loan_Portfolio_&_Credit_Risk_Analysis.pbix
```

### 5. Refresh the Data

If required, update the Excel data source path and connect it to:

```text
Indian_Banking_Loan_Portfolio.xlsx
```

Then refresh the dashboard using:

```text
Home → Refresh
```

### 6. Explore the Dashboard

Navigate through the four interactive dashboard pages and use the available slicers to analyze the banking loan portfolio.

Available filters include:

- 📅 Date Range
- 💼 Employment Type
- 🏦 Loan Type
- 📍 Region

> **Note:** Microsoft Power BI Desktop is required to open and interact with the `.pbix` dashboard file.

## 🚀 Project Outcome

This project demonstrates practical skills in:

- 📊 **Financial Data Analysis**
- 🏦 **Banking Portfolio Analysis**
- ⚠️ **Credit Risk Analysis**
- 📈 **Power BI Dashboard Development**
- 🧮 **DAX Measures & Calculations**
- 🔗 **Data Modeling**
- 🔄 **Power Query & Data Transformation**
- 💰 **Financial KPI Development**
- 💡 **Business Insight Generation**
- 📉 **Interactive Data Visualization**

The dashboard transforms complex banking loan data into an **interactive financial reporting and analytics solution** designed to support **loan portfolio monitoring, credit risk assessment, and data-driven financial decision-making**.

---

## 👤 Author

### Rohit Kumar Dhawan

**Aspiring Financial Analyst | Power BI | SQL | Advanced Excel | Financial Analysis**

---

## ⭐ Support

If you found this project useful or interesting, consider giving the repository a ⭐.

**Feedback and suggestions are always welcome.**
