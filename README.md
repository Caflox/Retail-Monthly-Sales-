# 🛍️ Retail Monthly Sales Analysis

## 📊 Overview
Exploratory Data Analysis (EDA) of monthly retail sales data.  
The project focuses on understanding sales performance, profit behavior, customer trends, and regional/category breakdowns.  
No machine learning is used — only data cleaning, transformation, descriptive statistics, and visualization.

---

## 🧱 Project Structure
Retail_Monthly_Sales/  
│  
├── data/  
│   ├── raw/  
│   │   └── retail_monthly_sales_dirty.csv  
│   └── processed/  
│       └── retail_monthly_sales_clean.csv  
│  
├── notebooks/  
│   ├── 01_data_import.ipynb  
│   ├── 02_cleaning.ipynb  
│   ├── 03_transform.ipynb  
│   ├── 04_analysis.ipynb  
│   ├── 05_viz.ipynb  
│   └── 06_report.ipynb  
│  
├── reports/  
│   ├── KPI_bundle.xlsx  
│   └── outliers_summary.csv  
│  
├── export/  
│   └── figures/  
│       ├── sales_profit.png  
│       ├── Sales_by_cat.png  
│       ├── Sales_by_reg&cat.png  
│       ├── Sales_VS_profit.png  
│       ├── Divided_Sales.png  
│       └── outliers.png  
│  
├── requirements.txt  
└── README.md  

---

## ⚙️ Installation
```bash
pip3 install pandas numpy matplotlib seaborn openpyxl jupyterlab
