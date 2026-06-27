# 📉 Customer Retention & Churn Analysis
### Future Interns – Data Science & Analytics Task 2 (2026)

---

## 🔍 Project Overview

Analyzed the Telco Customer Churn Dataset to identify why customers leave,
which segments are at highest risk, and what actions can improve retention.
The final deliverable includes a Python analysis notebook, an interactive
Power BI dashboard, and a client-ready PDF report with targeted
retention recommendations.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| Python (pandas, matplotlib, seaborn) | Data cleaning & churn analysis |
| Jupyter Notebook (VS Code) | Interactive analysis environment |
| Power BI Desktop | Retention & churn dashboard |
| UV | Python package & environment manager |
| GitHub | Version control & project hosting |

---

## 📁 Project Structure

Task_2_Customer_Churn_Analysis/

│

├── data/

│   ├── raw/

│   │   └── WA_Fn-UseC_-Telco-Customer-Churn.csv   # Original dataset

│   └── cleaned/

│       └── telco_cleaned.csv                        # After cleaning

│

├── notebooks/

│   └── analysis.ipynb                               # Full Python analysis

│

├── dashboard/

│   ├── churn_dashboard.pbix                         # Power BI file

│   └── dashboard_screenshot.png                     # Dashboard preview

│

├── images/

│   ├── 01_churn_overview.png

│   ├── 02_churn_by_contract.png

│   ├── 03_churn_by_tenure.png

│   ├── 04_churn_by_service_payment.png

│   ├── 05_monthly_charges_churn.png

│   └── 06_churn_demographics.png

│

├── report/

│   └── Churn_Analysis_Report.pdf                    # Final report

│

└── README.md

---

## 📌 Business Questions Answered

1. What is the overall churn rate?
2. Which contract types have the highest churn?
3. How does customer tenure relate to churn risk?
4. Do monthly charges influence churn behavior?
5. Which payment methods correlate with higher churn?
6. Do demographics (age, gender) affect churn rates?

---

## 📊 Key Metrics

| Metric | Value |
|--------|-------|
| Total Customers | 7,032 |
| Churned Customers | 1,869 |
| Overall Churn Rate | **26.58%** |
| Avg Tenure (Churned) | 18.0 months |
| Avg Tenure (Retained) | 37.7 months |
| Avg Monthly Charge (Churned) | $74.44 |
| Avg Monthly Charge (Retained) | $61.31 |
| Highest Churn Contract | Month-to-month |
| Highest Churn Payment | Electronic check |

---

## 🔑 Key Findings

- 📛 **26.58% churn rate** — more than 1 in 4 customers is leaving
- 📄 **Month-to-month** customers churn at nearly 3x the rate of annual contract holders
- ⏱️ **First 12 months** are the highest churn risk window for new customers
- 💸 Churned customers pay **$13.13/month more** than retained customers on average
- 💳 **Electronic check** users have the highest churn rate among payment methods
- 👴 **Senior citizens** churn at a significantly higher rate than non-seniors
- ⚖️ **Gender** has no meaningful impact on churn rate

---

## ✅ Recommendations

1. **Promote long-term contracts** with 10–15% discount incentives
2. **Launch an early retention program** for customers in their first 12 months
3. **Reduce electronic check friction** by incentivizing auto-pay alternatives
4. **Create a senior citizen support plan** with simplified options and proactive outreach

---

## 📸 Dashboard Preview

![Dashboard](dashboard/dashboard_screenshot.png)

---

## 🚀 How to Run the Notebook

1. Clone the repository
```bash
   git clone https://github.com/YOUR_USERNAME/FUTURE_DS_01.git
   cd FUTURE_DS_01/Task_2_Customer_Churn_Analysis
```

2. Activate the environment
```bash
   # From FUTURE_DS_01 root
   .venv\Scripts\activate
```

3. Open the notebook
```bash
   jupyter notebook notebooks/analysis.ipynb
```

4. Run all cells top to bottom

---

## 📂 Dataset

- **Source:** [Telco Customer Churn Dataset – Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- **Records:** 7,032 rows (after cleaning), 21 columns
- **Domain:** Telecom subscription business

---

## 👤 Author

**Anirban Mitra**
Computer Science Engineering (Data Science)
Dr. B.C. Roy Engineering College
Future Interns – Data Science & Analytics Internship (2026)