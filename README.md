# 🛒 Supermarket Sales Dashboard

An interactive **Excel dashboard** analyzing supermarket sales performance across branches, cities, product lines, and payment methods — built entirely with Excel pivot tables, slicers, and dynamic charts.

![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Data Analysis](https://img.shields.io/badge/Data%20Analysis-000000?style=for-the-badge&logo=googleanalytics&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge)

---

## 📸 Dashboard Preview

![Supermarket Sales Dashboard](dashboard_1.png)

*Offline Manual Dashboard — built in Excel, fully interactive with slicers for Branch, City, Gender, Customer Type, and Payment Method.*

---

## 📊 Overview

This dashboard analyzes **1,000 transactions** from a supermarket chain operating across 3 branches and 3 cities, giving a full picture of sales performance, customer behavior, and payment trends at a glance.

### Key Metrics (KPIs)
| Metric | Value |
|---|---|
| 💰 Total Sales | ₹323.0K |
| 📦 Total Quantity Sold | 5.5K units |
| 🧾 Total Tax Collected | ₹1,537,936.9% *(see note below)* |
| 📈 Gross Income | ₹15.4K |
| 🔁 Total Transactions | 1.0K |
| 💳 Average Transaction Value | ₹323.0 |

> ⚠️ **Note:** The "Total Tax" card currently displays as a percentage (1537936.9%) instead of a currency value — this looks like a formatting issue in the KPI card formula (likely summing/formatting the `gross margin percentage` field instead of `Tax 5%`). Worth fixing before sharing the workbook publicly — happy to help correct that formula if you want.

---

## ✨ Features

- 📍 **Sales by Branch** — compares performance across Branch A, B, and C
- 🌆 **Sales by City** — breaks down revenue by Mandalay, Naypyitaw, and Yangon
- 🛍️ **Sales by Product Line** — trend across categories like Electronics, Fashion, Food & Beverages, Health & Beauty, Home & Lifestyle, and Sports & Travel
- 💳 **Payment Method Distribution** — donut chart comparing Cash, Credit Card, and E-wallet usage
- 🎛️ **Interactive Slicers** — filter the entire dashboard live by Branch, City, Gender, Customer Type, and Payment Method
- 🎨 **Dark-themed, modern dashboard design** built natively in Excel — no add-ins required

---

## 🗂️ Dataset

The dashboard is powered by a cleaned dataset of **1,000 supermarket transactions** with the following fields:

`Invoice ID` · `Branch` · `City` · `Customer Type` · `Gender` · `Product Line` · `Unit Price` · `Quantity` · `Tax 5%` · `Total` · `Date` · `Time` · `Payment` · `COGS` · `Gross Margin %` · `Gross Income` · `Rating`

---

## 🛠️ Tech & Techniques Used

- **Excel Pivot Tables & Pivot Charts** — for aggregating sales, tax, and quantity data
- **Slicers** — for real-time, click-to-filter interactivity
- **Excel formulas** — for KPI calculations (SUM, AVERAGE, COUNT, etc.)
- **Custom dashboard theming** — dark background, teal/gold accent palette, card-style KPI tiles
- **Data cleaning** — raw transactional data structured into an analysis-ready table

---

## 📂 Repository Structure

```
├── supermarket_sales_dashboard.xlsx   # Full workbook: raw data, backend calculations & dashboard
├── dashboard_1.png                    # Dashboard preview image (for README/portfolio)
└── README.md                          # Project documentation
```

**Inside the workbook:**
- `CleanedData` — the underlying 1,000-row transaction dataset
- `Dash_Backend` — helper calculations powering the dashboard visuals
- `Dash_Settings` — dashboard configuration & styling settings
- `Offline_Dashboard` — the final interactive dashboard sheet

---

## 🚀 How to Use

1. Download `supermarket_sales_dashboard.xlsx`
2. Open in Microsoft Excel (2016 or later recommended for full slicer support)
3. Go to the **Offline_Dashboard** sheet
4. Use the slicers on the right (Branch, City, Gender, Customer Type, Payment) to filter the entire dashboard interactively

---

## 📈 Key Insights

- **Branch C (Yangon)** leads in total sales at ₹110.6K, notably ahead of Branch A and B at ₹106.2K each
- **Food and Beverages** is the top-performing product line at ₹56.1K, while **Home and Lifestyle** trails at ₹49.2K
- **Cash**, **E-wallet**, and **Credit Card** usage are fairly evenly split — no single payment method dominates customer preference

---

## 👨‍💻 Author

**Amit Dhaygude**
Freelance Data Analyst | Power BI · Excel · Python
📧 amitdhaygude22@gmail.com
🌐 [amitdhaygude.netlify.app](https://amitdhaygude.netlify.app)
💼 [LinkedIn](https://www.linkedin.com/in/amit-dhaygude-982505410/)

⭐ *If you found this dashboard useful, consider giving the repo a star!*
