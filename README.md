# DMart Sales Analysis | Excel Dashboard

An interactive sales analysis project built in Microsoft Excel to explore retail sales performance across regions, product categories, payment modes, cities, and time.

> **Project status:** Dataset reviewed. The dashboard screenshot is available, but the final Excel workbook containing the Raw Data, Pivot Tables, and Dashboard sheets has not yet been provided for verification. Details about formulas, pivot configurations, and workbook-specific implementation are therefore intentionally not claimed here.

## Project Overview

This project analyzes DMart sales transaction data and presents key performance indicators (KPIs) and visual summaries in an Excel dashboard. The dashboard is designed to help users explore sales and profitability patterns through region and year filters.

## Objectives

- Summarize overall sales, profit, discounts, units sold, and order volume.
- Compare sales across payment modes and product categories.
- Explore regional sales distribution.
- Review monthly sales trends.
- Identify the three cities with the highest profit in the dashboard view.
- Present the analysis in a consolidated, filterable dashboard.

## Dataset Description

The supplied source file is `Dmart_dataset.xlsx`.

The dataset contains **15,345 records** and **12 columns**:

| Column | Description |
|---|---|
| `order_id` | Order identifier |
| `region` | Sales region |
| `category` | Product category |
| `sales` | Sales amount |
| `discount` | Discount value or rate as represented in the source data |
| `quantity` | Quantity sold |
| `order_date` | Order date |
| `delivery_date` | Delivery date |
| `customer_type` | Customer type |
| `payment_mode` | Payment method |
| `profit` | Profit amount |
| `city` | City associated with the order |

The dataset covers order dates from **January 2023 to December 2024**. The reviewed source file had no blank cells or fully duplicated rows.

## Tools and Techniques

### Confirmed from the supplied project description and dashboard

- Microsoft Excel
- Sales dataset analysis
- KPI presentation
- Interactive region and year filters
- Dashboard charts for category, payment mode, region, monthly trend, and city profitability

### Workbook techniques to document after workbook verification

The project is described as containing Raw Data, Pivot Tables, and Dashboard sheets. The exact PivotTable fields, calculated fields, formulas, data-cleaning steps, and chart configurations should be added here only after checking the final workbook.

## Dashboard Highlights

The supplied dashboard screenshot shows:

- **KPI cards:** Total Sales, Total Profit, Average Discount, Units Sold, and Total Orders.
- **Sales by payment mode:** Card, Cash, and UPI.
- **Sales by category:** Clothing, Electronics, Grocery, Home Care, and Personal Care.
- **Region-wise sales:** A regional sales distribution chart.
- **Monthly sales trend:** Month-by-month sales across the year.
- **Top 3 cities by profit:** Pune, Bangalore, and Chennai in the displayed view.
- **Filters:** Region and year selections.

Dashboard values may change with filter selections. The KPI values visible in the screenshot have not been reconciled against the source dataset because the final Excel workbook was not available for inspection.

## Repository Structure

After adding the final workbook and dashboard image, organize the repository like this:

```text
DMART-SALES-ANALYSIS/
│
├── README.md
├── Dmart_dataset.xlsx
├── DMART_SALES_ANALYSIS.xlsx
└── images/
    └── dashboard.webp
```

Rename the final workbook to `DMART_SALES_ANALYSIS.xlsx` if desired, or update the filename above to match the file you upload.

## How to Use the Project

1. Clone or download this repository.
2. Open `Dmart_dataset.xlsx` to view the source data.
3. Open the final Excel analysis workbook.
4. Navigate to the **Raw Data** sheet to view the imported dataset.
5. Navigate to **Pivot Tables** to view the analysis summaries.
6. Open **Dashboard** to explore the visualizations.
7. Use the Region and Years filters to interact with the dashboard, where supported by the workbook.

## Dashboard Preview

Add the dashboard screenshot to `images/dashboard.webp`, then the image will appear here:

```markdown
![DMart Sales Analysis Dashboard](images/dashboard.webp)
```

## Key Learning Areas

This project provides practical exposure to working with retail transaction data, summarizing sales performance, comparing business dimensions, and communicating findings through an Excel dashboard.

## Author

**Mitali Lanjekar**

GitHub: [lanjekarmitali28-hue](https://github.com/lanjekarmitali28-hue)

---

*Note: This README is based on the supplied dataset, project description, and dashboard screenshot. Update the workbook filename and add verified PivotTable/formula details after the final Excel workbook is included.*
