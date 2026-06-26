# 📊 Business Sales Performance Analytics
### Future Interns – Data Science & Analytics Task 1 (2026)

---

## 🔍 Project Overview

Analyzed the Superstore Sales Dataset to identify revenue trends, evaluate
category and regional performance, and highlight areas of profitability and
loss. The final deliverable includes a Python analysis notebook, an
interactive Power BI dashboard, and a client-ready PDF report with
actionable business recommendations.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| Python (pandas, matplotlib, seaborn) | Data cleaning & analysis |
| Jupyter Notebook (VS Code) | Interactive analysis environment |
| Power BI Desktop | Interactive dashboard |
| UV | Python package & environment manager |
| GitHub | Version control & project hosting |

---

## 📁 Project Structure

sales-performance-analytics/

│

├── data/

│   ├── raw/

│   │   └── superstore_raw.csv           # Original dataset

│   └── cleaned/

│       └── superstore_cleaned.csv       # After cleaning

│

├── notebooks/

│   └── analysis.ipynb                   # Full Python analysis

│

├── dashboard/

│   ├── sales_dashboard.pbix             # Power BI dashboard file

│   └── dashboard_screenshot.png         # Dashboard preview

│

├── images/

│   ├── 01_monthly_sales_trend.png

│   ├── 02_category_sales_profit.png

│   ├── 03_top10_products.png

│   ├── 04_regional_performance.png

│   └── 05_subcategory_profit.png

│

├── report/

│   └── Sales_Analysis_Report.pdf        # Final report

│

└── README.md

---

## 📌 Business Questions Answered

1. Which product categories generate the most revenue and profit?
2. How do sales trend across months and years?
3. Which regions are most profitable?
4. Which sub-categories are losing money?
5. What are the top 10 products by sales?

---

## 📊 Key Findings

- 💻 **Technology** leads with ~37% of total revenue and the highest profit margin
- 📅 **Q4 seasonal spike** observed every year — drives ~35% of annual revenue
- 🌍 **West region** contributes the highest sales share (31.6%)
- 🔴 **Tables & Bookcases** consistently run at a loss across all regions
- 🏆 **South region** achieves the best profit margin despite lower sales volume

---

## ✅ Recommendations

1. **Reprice or discontinue** Tables and Bookcases sub-categories
2. **Increase Q3 marketing** to amplify the natural Q4 revenue peak
3. **Replicate South region's** pricing discipline across other regions
4. **Expand Technology** product range for highest ROI

---

## 📸 Dashboard Preview

![Dashboard](dashboard/dashboard_screenshot.png)

---

## 🚀 How to Run the Notebook

1. Clone this repository
```bash
   git clone https://github.com/AnirbanMitra11/sales-performance-analytics.git
   cd sales-performance-analytics
```

2. Set up environment with UV
```bash
   uv venv
   .venv\Scripts\activate
   uv add pandas matplotlib seaborn openpyxl jupyter
```

3. Open the notebook
```bash
   jupyter notebook notebooks/analysis.ipynb
```

4. Run all cells top to bottom

---

## 📂 Dataset

- **Source:** [Superstore Sales Dataset – Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
- **Records:** 9,994 rows, 21 columns
- **Period:** January 2014 – December 2017

---

## 👤 Author

**Anirban Mitra**
Computer Science Engineering (Data Science)
Dr. B.C. Roy Engineering College
Future Interns – Data Science & Analytics Internship (2026) 