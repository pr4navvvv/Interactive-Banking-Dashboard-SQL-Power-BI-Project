# 🏦 Banking Dashboard - End-to-End Data Analysis Project

This project focuses on building an interactive **Banking Dashboard** using Power BI. It involves the complete data analysis lifecycle — from data cleaning and transformation to exploratory data analysis (EDA) and visualization.

---

## 📌 Project Workflow

Data ➡️ MySQL ➡️ Data Cleaning & Preparation ➡️ EDA ➡️ Power BI Dashboard

---

## 📊 Dataset Information

- **Number of columns**: 24
- **Stored in**: MySQL

---

## 🔧 Steps Involved

### 1. Data Cleaning & Preparation

- Categorized `Income` into bands:
  - `Low`
  - `Mid`
  - `High`
- Standardized gender, nationality, and other categorical variables.
- Used conditional columns in Power BI to create income bands.
- Replaced branch codes (`'1'`, `'2'`, etc.) with readable branch names.
- Mapped gender codes:
  - `'1'` → `Male`
  - `'2'` → `Female`

---

### 2. Exploratory Data Analysis (EDA)

- Categorical analysis on:
  - Gender
  - Nationality
- Numerical analysis on:
  - Credit Card Balance
  - Bank Loans
  - Bank Deposits
  - Checking Account
  - Saving Account
  - Estimated Income
  - Superannuation Savings

---

### 3. Key Insights from EDA

- Strong positive correlation between:
  - `Bank Deposits`, `Checking Account`, `Saving Account`, and `Foreign Currency Account`.
- Customers with high balance in one account type tend to hold substantial funds in other accounts as well.

---

## 📈 Dashboard Pages (Power BI)

1. **Home**
2. **Loan Analysis**
3. **Deposit Analysis**
4. **Summary**

---

## 🚀 Tools & Technologies

- **Database**: MySQL
- **Visualization**: Power BI
- **Languages**: SQL, DAX (in Power BI)

---

## 🧠 Learnings

- Data wrangling using SQL
- Power BI conditional columns
- Deriving insights through EDA
- Building multi-page dashboards for presentation

---
### ✅ Page 1: Home  
> Overview of the banking data with summary statistics and key visuals.  

<img width="875" height="484" alt="image" src="https://github.com/user-attachments/assets/a7ac07ad-f1cb-4e12-b5a7-b7bb4c3348f7" />


---

### ✅ Page 2: Loan Analysis  
> Insights into loan distribution, types, and customer segments.  

<img width="865" height="489" alt="image" src="https://github.com/user-attachments/assets/d795ed5b-9813-4ba5-b6c1-5a7b7ed44b34" />

---

### ✅ Page 3: Deposit Analysis  
> Breakdown of account balances, deposit types, and correlation patterns.  

<img width="869" height="479" alt="image" src="https://github.com/user-attachments/assets/f466ba63-c3af-43ef-9834-17fc2020a322" />

---

### ✅ Page 4: Summary  
> Final insights from EDA, including correlations and demographic trends.  

<img width="871" height="484" alt="image" src="https://github.com/user-attachments/assets/5eed68f5-bfc2-4042-83cb-df68d78a87e6" />
