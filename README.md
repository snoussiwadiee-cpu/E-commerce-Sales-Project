# 📊 E-commerce Sales Dashboard

An interactive Power BI dashboard analysing the sales of a UK-based online gift retailer (Online Retail dataset, December 2010 – December 2011).

It lets you explore revenue, orders and customers over time, by country, by product and by customer.

## Preview

### Overview
![Overview page](screenshots/overview.png)

### Details
![Details page](screenshots/details.png)

## Key figures

| Metric | Value |
|---|---|
| Total Revenue | 8.64M |
| Orders | 19K |
| Customers | 4K |
| Average Order Value | 466.35 |

## What the dashboard shows

**Overview page**
- 4 KPI cards: Total Revenue, Orders, Customers, Average Order Value
- Monthly revenue column chart, in chronological order

**Details page**
- Revenue by month (area chart)
- Revenue by country (filled map)
- Top 10 products by revenue
- Top 10 customers by revenue

**Filters (synced across both pages)**
- Date range
- Country
- Product

## Insights

> Fill these in with what you found in the data.

- Revenue peaks in **November 2011**, which fits the pre-Christmas rush for a gift retailer.
- Top country: **[fill in]**
- Best-selling product: **[fill in]**
- Top customers account for **[fill in]** of revenue.

## Tools

- **Power BI Desktop**: report design, measures (DAX) and slicers
- **Dataset:** [Online Retail dataset](https://archive.ics.uci.edu/dataset/352/online+retail) (UCI Machine Learning Repository)

## Data preparation

> Describe your cleaning steps here, for example:

- Removed rows with missing `CustomerID`
- Removed cancelled invoices and negative quantities
- Created a `Revenue` column (`Quantity × UnitPrice`) and a `Month` column
- Final cleaned table: `cleanData`

## Measures

| Measure | Description |
|---|---|
| Total Revenue | Sum of quantity × unit price |
| Orders | Number of distinct invoices |
| Customers | Number of distinct customers |
| Average Order Value | Total Revenue ÷ Orders |

## How to open it

1. Download `DashBoard.pbix`
2. Open it with [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows only)

## Repository structure

```
├── README.md
├── DashBoard.pbix
├── screenshots/
│   ├── overview.png
│   └── details.png
└── design/
    └── conception.png
```

## Author

**[Your name]**, first-year Computer Science student
[GitHub](https://github.com/your-username)
