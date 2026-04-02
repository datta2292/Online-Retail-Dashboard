# E-Commerce Sales Dashboard Analysis

![Tableau](https://img.shields.io/badge/Tableau-Dashboard-E97627?style=flat&logo=tableau&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-Data%20Prep-217346?style=flat&logo=microsoftexcel&logoColor=white)
![Dataset](https://img.shields.io/badge/Period-2009--2011-blue?style=flat)

## About This Project

This is a **learning project** built to practice Tableau dashboard creation and basic retail data analysis. The dataset covers online retail transactions split across two periods — 2009-2010 and 2010-2011. The goal was to explore sales trends, customer behaviour, and product performance using interactive Tableau dashboards.

---

## What I Did

### 1. Data Preparation (Excel)
- Loaded the raw online retail dataset from Excel
- Performed basic cleaning — handled missing values and removed inconsistent records
- Data was split into two sheets by year period: `Year 2009-2010` and `Year 2010-2011`

### 2. Calculated Fields Built in Tableau

| Field | Formula Logic |
|---|---|
| Sales | Quantity × Price |
| Basket Value | Total sales per invoice (LOD: FIXED Invoice) |
| Recency | Days since last purchase using DATEDIFF |
| Frequency | Count of unique invoices per customer (LOD: FIXED Customer ID) |
| Monetary | Total spend per customer (LOD: FIXED Customer ID) |
| Is Cancelled | Invoices starting with "5" flagged as cancelled |
| Returns | Negative quantity transactions |
| Cancellation Ratio | Cancelled invoices / Total invoices |

### 3. Dashboards Built
Two separate dashboards — one for each year period:

**Dashboard 1 (2009-2010) & Dashboard 2 (2010-2011)** both include:
- KPI cards (total sales, total customers, cancellation rate)
- Monthly sales trend (line chart)
- Sales by country (bar chart)
- Top & bottom selling products (dynamic parameter-controlled)
- Returns analysis
- Customer RFM scatter/bubble chart
- Sales by hour of day
- Basket value distribution (histogram)
- Cancellation analysis

---

## Key Features

- **RFM Analysis** — segmented customers by Recency, Frequency, and Monetary value using Tableau LOD expressions
- **Dynamic Top/Bottom Parameter** — users can adjust how many top or bottom products to display
- **Cancellation Detection** — identified cancelled orders by invoice prefix pattern
- **Returns Tracking** — separated negative quantity entries as return transactions
- **Year-on-Year Split** — two dashboards allow side-by-side comparison of both periods

---

## Dataset

| Property | Detail |
|---|---|
| Source | Online Retail II (UCI Machine Learning Repository) |
| Full Dataset | [Download on Kaggle](https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci) |
| Period | December 2009 – December 2011 |
| Split | Year 2009-2010 sheet / Year 2010-2011 sheet |
| Columns | Invoice, StockCode, Description, Quantity, InvoiceDate, Price, Customer ID, Country |

> The full dataset is 168MB and not included in this repo. A sample of 500 rows is provided in `data/sample_online_retail.csv` for reference. Download the full dataset from the Kaggle link above before opening the Tableau workbook.

---

## Tools Used

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data cleaning and preparation |
| Tableau Desktop | Calculated fields, charts, and dashboards |

---

## Repository Structure

```
ecommerce-dashboard/
│
├── data/
│   └── sample_online_retail.csv      # Sample 500 rows for reference
│                                     # Full dataset (168MB): https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci
│
├── dashboard/
│   └── online_retail_DB_2009-2011.twb   # Tableau workbook
│
└── README.md
```

---

## How to Open

1. Download the full dataset from [Kaggle](https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci) and save it as `online_retail_II.xlsx`
2. Open `online_retail_DB_2009-2011.twb` in Tableau Desktop
3. If prompted, reconnect the data source and point it to your downloaded Excel file

---

## What I Learned

- Building calculated fields in Tableau (LOD expressions, DATEDIFF, IF conditions)
- Using parameters to make dashboards interactive
- How to identify and handle cancelled orders and returns in retail data
- Basics of RFM customer segmentation
- Structuring a Tableau workbook with multiple sheets and dashboards

---

## Connect

**Vadla Datta Sai**
Aspiring Data Analyst | Hyderabad, India
[LinkedIn](https://www.linkedin.com/in/datta-sai22)
