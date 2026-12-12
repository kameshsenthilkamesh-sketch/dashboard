# 📊 Sales & Revenue Analysis Dashboard

An interactive dashboard to analyze sales and revenue data, track KPIs and find business insights.

## Features
- Import data from **CSV or Excel** (upload in the sidebar) or use the bundled sample dataset
- KPI cards: **Total Sales, Total Profit, Orders, Average Order Value**
- Charts: monthly **revenue trend**, **top 10 products**, sales by **category**, sales & profit by **region**, product profitability
- **Filters / slicers** for Year, Region and Category
- Built-in data cleaning (duplicate and missing-value removal, date parsing)

## Tools Used
Python, Pandas, Plotly, Streamlit

## Dataset
`data/sales_data.csv` is a **synthetic sample dataset** (3,000 orders, 2024-2026) created by `data/generate_data.py`.
Columns: Order ID, Order Date, Region, Category, Product, Quantity, Discount, Sales, Profit.
You can replace it with any real dataset (e.g. Superstore from Kaggle) that uses the same column names.

## How to Run
```bash
git clone https://github.com/YOUR-USERNAME/sales-revenue-analysis-dashboard.git
cd sales-revenue-analysis-dashboard
pip install -r requirements.txt
streamlit run dashboard/app.py
```

## Screenshots
![Dashboard](screenshots/dashboard.png)

## Key Insights
- Technology is the top category (about 63% of total sales), followed by Furniture.
- Laptop, Smartphone and Sofa are the top 3 products by revenue.
- Higher discounts reduce profit margins.
- Revenue is fairly steady across quarters, with Q2 slightly highest.

*(Check these against your own dashboard and edit if needed.)*

## Learning Outcome
Practiced data visualization, KPI tracking and business insight generation.
