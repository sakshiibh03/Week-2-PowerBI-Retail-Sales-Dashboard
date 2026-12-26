# Week-2-PowerBI-Retail-Sales-Dashboard
Interactive retail sales dashboard and project documentation using Power BI
# Retail Sales Analysis Dashboard Using Power BI

## Project Overview

This project was completed as part of the **WeIntern Data Analytics Internship – Week 2**.

The objective was to analyse retail sales data and develop an interactive Power BI dashboard to understand business performance, sales trends, category performance, regional performance, and profitability.

The project brings together three stages of data analysis:

- Data cleaning and statistical analysis using Microsoft Excel.
- Data querying and business analysis using PostgreSQL.
- Data visualization and business storytelling using Power BI.

## Tools Used

- Microsoft Power BI Desktop
- Microsoft Excel
- PostgreSQL
- pgAdmin 4

## Dataset Information

- **Dataset:** Superstore Retail Sales Dataset
- **Total Records:** 700
- **Original Columns:** 21
- **Data Source:** Cleaned dataset prepared during the Excel analysis phase.

The same cleaned dataset was used for SQL and Power BI analysis to maintain consistency.

## Dashboard Overview

An interactive, single-page dashboard was developed in Power BI to present important retail sales metrics and business insights.

### Key Performance Indicators

The dashboard includes five KPI cards:

| KPI | Result |
|---|---:|
| Total Sales | 180.91K |
| Total Profit | 15.19K |
| Total Quantity Sold | 2,559 |
| Total Transactions | 647 |
| Average Transaction Sales | 279.61 |

### Visualizations Created

The dashboard includes five visualizations:

1. **Category-wise Sales:** Compares sales performance across product categories.
2. **Region-wise Sales:** Displays sales performance across different regions.
3. **Category-wise Sales Contribution:** Shows each category's contribution to total sales.
4. **Monthly Sales Trend:** Highlights sales patterns across months.
5. **Product-wise Sales and Profit:** Compares individual product sales and profitability.

### Interactive Slicers

Three slicers were added to allow users to filter the dashboard:

- Category
- Region
- Order Date

## Key Business Findings

1. **Technology recorded the highest category-wise sales**, generating 71,188.40.
2. **East was the highest-performing region**, with sales of 57,294.30.
3. **November recorded the highest combined monthly sales** in the displayed monthly trend, at approximately 42K.
4. **Furniture showed a profitability concern**, generating 489.25 in profit despite sales of 60,224.00.
5. **High sales did not always indicate high profitability.** The Lexmark MX611dhe Monochrome Laser Printer recorded sales of 8,159.95 but a loss of 1,359.99.

## Business Recommendations

### 1. Improve Furniture Profitability

- Review product pricing and discount strategies.
- Examine procurement and operating costs.
- Identify products generating low or negative profit.
- Monitor profit margins before increasing promotional activities.

### 2. Improve Regional Sales Performance

- Study the factors behind the strong performance of the East region.
- Investigate the comparatively lower sales in the South region.
- Understand customer preferences and product demand.
- Test targeted offers and product strategies to improve regional performance.

## Repository Structure

```text
Week-2-PowerBI-Retail-Sales-Dashboard/
│
├── PowerBI Dashboard/
│   ├── Retail_Sales_Analysis_Dashboard.pbix
│   └── dashboard Screenshot.png
│
├── Project Documentation/
│   └── Final Project Documentation.pdf
│
└── README.md
```

## Project Deliverables

| Deliverable | Description |
|---|---|
| Power BI Dashboard (.pbix) | Editable Power BI report containing the dashboard and visualizations |
| Dashboard Screenshot (.png) | Image preview of the completed dashboard |
| Project Documentation (.pdf) | Five-page documentation covering Excel, SQL, Power BI, findings, and business recommendations |

## Conclusion

This project provided practical experience in the complete data analysis workflow, from data preparation and statistical analysis to SQL querying, dashboard development, and business storytelling.

The Power BI dashboard transforms retail sales data into an interactive visual report that helps identify business performance patterns, profitability concerns, and areas requiring improvement.

---

**Organization:** WeIntern Pvt. Ltd.  
**Internship:** Data Analytics Internship  
**Project:** Week 2 – Retail Sales Analysis  
**Completed by:** Sakshi Bhandari
