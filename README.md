## 📊 Retail Sales Dashboard (Power BI)

An interactive Power BI dashboard that analyzes retail sales performance(2022-2024) across time, regions, products, and customers, and compares actual sales against targets.

## 🎯 Purpose

To give business users one place to track sales, profit, and orders, spot trends, and see how actual performance compares with budget, so they can make faster, data-driven decisions.

## 📁 Data Sources

| Source | Format | Content |
|---|---|---|
| Sales | Excel (.xlsx) | Orders, sales, profit, quantity, customers, products |
| Order Returns | CSV | Returned items |
| Targets | PDF | Sales targets / budget |

## 🛠️ Tools & Techniques

- **Power BI Desktop**: report design and interactivity
- **Power Query**: data cleaning and transformation from Excel, CSV, and PDF sources
- **Data Modeling**: star schema with a Date Table and relationships between fact and dimension tables
- **DAX**: custom measures stored in a dedicated Measure Table, including:
  - Time intelligence: YTD, QTD, MTD, Last Year YTD, Last Month, Last Quarter
  - Running Total Sales, Sub-Category % of Sales
  - Total Orders, Total Customers, Profit, Actual vs Target
- **Field Parameters**: dynamic switching of metrics
- **Navigation & UX**: action buttons and slicers for page navigation and filtering


## 📑 Dashboard Pages

1. **Title Page**: landing page with navigation
2. **Sales Overview**: key KPIs, sales by category/region/segment
3. **Trend Analysis**: monthly and quarterly trends, year-over-year comparison
4. **Actual vs Budget**: target tracking with gauge, map, and table
5. **Detailed Sales**: waterfall, KPI, and drill-down by product and customer
6. **Decomposition Tree**: breakdown of sales drivers
7. **AI Visualization**: AI-assisted visuals

## 🚀 Growth & Impact (2022–2024)

| Period | Sales Change | Growth |
|---|---|---|
| 2022 → 2023 | +$1.78M | **+5.3%** |
| 2023 → 2024 | +$8.59M | **+24.3%** |
| 2022 → 2024 | +$10.38M | **+30.9%** |

- Sales grew **30.9%** over three years, with 2024 being the strongest year (**+24.3% YoY**).
- Actual sales reached **~159% of target**, exceeding it by **$41.8M**.
- **~19% of orders were returned** (1,284 of 6,694), which is the biggest area for improvement.
- **North region contributes only 15.9%** of sales versus 31.6% for South, so it has the most room to grow.

   ## 📈 Visuals Used

Cards, KPI, Gauge, Line / Column / Bar charts, Treemap, Donut, Ribbon, Waterfall, Azure Map, Decomposition Tree, Funnel, Sparkline Table, Slicers.

**Dashboard Impact:** All of this is visible in one interactive report with slicers by year, month, region, category and segment. Management can see where sales are strong or weak without building manual Excel reports.

## 🚀 How to Use

1. Download `Retail_Sales_Dashboard_-_Mubarak_Sharif.pbix`
2. Open it in **Power BI Desktop**
3. Use the slicers and navigation buttons to explore the pages


 ## 🖼️ Screenshots

> Add your dashboard screenshots here  
> <img width="1312" height="757" alt="Sales overview" src="https://github.com/user-attachments/assets/8443c934-9373-4a29-861c-cb75e7f27f75" />


## 👤 Author

**Mubarak Sharif**  
Data Analyst | Power BI • SQL • Excel • Python  
🔗 [LinkedIn](www.linkedin.com/in/mubarak-sharif) • 💻 [GitHub](https://github.com/Mubarak-Sharif)
