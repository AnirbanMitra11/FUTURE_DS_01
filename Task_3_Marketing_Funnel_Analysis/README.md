# 📈 Marketing Funnel & Conversion Performance Analysis
### Future Interns – Data Science & Analytics Task 3 (2026)

---

## 🔍 Project Overview

Analyzed the Bank Marketing Campaign Dataset to understand how customers 
move through a marketing funnel — from initial contact to final conversion. 
Identified key segments, contact strategies, and campaign timings that 
drive the highest conversion rates. The final deliverable includes a Python 
analysis notebook, an interactive Power BI dashboard, and a client-ready 
PDF report with actionable campaign optimization recommendations.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| Python (pandas, matplotlib, seaborn) | Data cleaning & funnel analysis |
| Jupyter Notebook (VS Code) | Interactive analysis environment |
| Power BI Desktop | Funnel & conversion dashboard |
| UV | Python package & environment manager |
| GitHub | Version control & project hosting |

---

## 📁 Project Structure

Task_3_Marketing_Funnel_Analysis/
│
├── data/
│   ├── raw/
│   │   └── bank-additional-full.csv        # Original dataset
│   └── cleaned/
│       └── bank_cleaned.csv                # After cleaning
│
├── notebooks/
│   └── analysis.ipynb                      # Full Python analysis
│
├── dashboard/
│   ├── funnel_dashboard.pbix               # Power BI file
│   └── dashboard_screenshot.png            # Dashboard preview
│
├── images/
│   ├── 01_conversion_overview.png
│   ├── 02_conversion_by_job.png
│   ├── 03_conversion_by_month.png
│   ├── 04_conversion_contact_education.png
│   ├── 05_conversion_by_calls.png
│   └── 06_conversion_by_age.png
│
├── report/
│   └── Marketing_Funnel_Report.pdf         # Final report
│
└── README.md

---

## 📌 Business Questions Answered

1. What is the overall conversion rate?
2. Which job type and age group converts best?
3. Which campaign month has the highest conversion?
4. Does contact method affect conversion rate?
5. How does number of calls impact conversion?
6. Does education level influence conversion?

---

## 📊 Key Metrics

| Metric | Value |
|--------|-------|
| Total Contacts | 41,188 |
| Total Converted | 4,640 |
| Overall Conversion Rate | **11.27%** |
| Best Converting Job | Student |
| Best Converting Month | March |
| Best Contact Method | Cellular |
| Best Age Group | 65+ |
| Avg Calls (Converted) | 2.1 |
| Avg Calls (Not Converted) | 2.6 |

---

## 🔑 Key Findings

- 📉 Only **11.27%** of contacted customers convert — 1 in 9
- 🎓 **Students** have the highest conversion rate among all job types
- 📅 **March** is the best performing month for campaign conversion
- 📱 **Cellular** contact significantly outperforms telephone outreach
- 👴 Customers aged **65+** convert at the highest rate among age groups
- 📞 Fewer calls = better results — converted customers needed avg **2.1 calls**
- 🎓 University-educated customers convert at higher rates than basic education

---

## ✅ Recommendations

1. **Target students and retirees** with dedicated campaign segments
2. **Switch to cellular-first** outreach strategy
3. **Concentrate major campaigns in March** for maximum ROI
4. **Cap contact attempts at 2 calls** per lead to improve efficiency

---

## 📸 Dashboard Preview

![Dashboard](dashboard/dashboard_screenshot.png)

---

## 🚀 How to Run the Notebook

1. Clone the repository
```bash
   git clone https://github.com/YOUR_USERNAME/FUTURE_DS_01.git
   cd FUTURE_DS_01/Task_3_Marketing_Funnel_Analysis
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

- **Source:** [Bank Marketing Campaign Dataset – UCI ML Repository](https://archive.ics.uci.edu/dataset/222/bank+marketing)
- **Records:** 41,188 rows, 21 columns
- **Domain:** Bank telemarketing campaign

---

## 👤 Author

**Anirban Mitra**
Computer Science Engineering (Data Science)
Dr. B.C. Roy Engineering College
Future Interns – Data Science & Analytics Internship (2026)