📊 Retail Sales Performance Dashboard (Power BI)

An interactive Power BI dashboard that analyzes retail sales performance across time, regions, products, and customers, and compares actual sales against targets.

🎯 Purpose

To give business users one place to track sales, profit, and orders, spot trends, and see how actual performance compares with budget, so they can make faster, data-driven decisions.

📁 Data Sources

| Source | Format | Content |
|---|---|---|
| Sales | Excel (.xlsx) | Orders, sales, profit, quantity, customers, products |
| Order Returns | CSV | Returned items |
| Targets | PDF | Sales targets / budget |

🛠️ Tools & Techniques

- Power BI Desktop: report design and interactivity
- Power Query: data cleaning and transformation from Excel, CSV, and PDF sources
- Data Modeling: star schema with a Date Table and relationships between fact and dimension tables
- DAX: custom measures stored in a dedicated Measure Table, including:
  - Time intelligence: YTD, QTD, MTD, Last Year YTD, Last Month, Last Quarter
  - Running Total Sales, Sub-Category % of Sales
  - Total Orders, Total Customers, Profit, Actual vs Target
- Field Parameters: dynamic switching of metrics/dimensions
- Navigation & UX: action buttons, slicers, bookmarks-style page navigation

📑 Dashboard Pages

1. Title Page: landing page with navigation
2. Sales Overview: key KPIs, sales by category/region/segment
3. Trend Analysis: monthly and quarterly trends, year-over-year comparison
4. Actual vs Budget: target tracking with gauge, map, and table
5. Detailed Sales: waterfall, KPI, and drill-down by product and customer
6. Decomposition Tree: root-cause style breakdown of sales
7. AI Visualization: AI-assisted visuals

 📈 Visuals Used

Cards, KPI, Gauge, Line / Column / Bar charts, Treemap, Donut, Ribbon, Waterfall, Azure Map, Decomposition Tree, Funnel, Sparkline Table, Slicers.

 🖼️ Screenshots

> Add your dashboard screenshots here  
> <img width="1312" height="757" alt="Sales overview" src="https://github.com/user-attachments/assets/8443c934-9373-4a29-861c-cb75e7f27f75" />


🚀 How to Use

1. Download `Retail_Sales_Dashboard.pbix`
2. Open it in **Power BI Desktop**
3. Use the slicers and navigation buttons to explore the pages

👤 Author
Mubarak Sharif
Data Analyst Learner — Power BI · Excel · DAX · SQL · Python
