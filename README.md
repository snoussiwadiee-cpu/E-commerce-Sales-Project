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



- Revenue peaks in **November 2011**, which fits the pre-Christmas rush for a gift retailer.
- Top country: united kingdom
- Best-selling product: RABBIT NIGHT LIGHT
- Top customers account for 17450 of revenue.

## Repository structure

```
├── README.md
├── requirements.txt        Python dependencies
├── screenshots/            Dashboard previews used in this README
├── dashboard/              Power BI file (DashBoard.pbix)
├── data/                   Raw and cleaned data
├── notebooks/              Data cleaning and exploration
├── conception demo/        Design / conception of the project
├── report/                 Written project report
└── docs/                   Additional documentation
```

## Tools

- **Power BI Desktop**: report design, measures (DAX) and slicers
- **Python** (see `requirements.txt`): data cleaning and exploration in notebooks
- **Dataset:** [Online Retail dataset](https://archive.ics.uci.edu/dataset/352/online+retail) (UCI Machine Learning Repository)

## Data preparation

The raw Online Retail dataset (about 540K transactions) was cleaned before analysis:

1. **Removed rows with a missing `CustomerID`**, since they can't be linked to a customer
2. **Removed cancelled invoices** (invoice numbers starting with "C")
3. **Removed invalid rows** with a quantity or unit price of 0 or less
4. **Removed duplicate rows**
5. **Fixed data types**, for example converting `InvoiceDate` to a date/time
6. **Created new columns**:
   - `Revenue` = `Quantity × UnitPrice`
   - `Month` (format `YYYY-MM`) for the monthly charts
7. **Saved the result as `cleanData`**, the table used by the dashboard

The full process is in the [`notebooks/`](notebooks/) folder.

## Measures

| Measure | Description |
|---|---|
| Total Revenue | Sum of quantity × unit price |
| Orders | Number of distinct invoices |
| Customers | Number of distinct customers |
| Average Order Value | Total Revenue ÷ Orders |

## How to open the dashboard

1. Download the `.pbix` file from the [`dashboard/`](dashboard/) folder
2. Open it with [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows only)

## How to reproduce the analysis

1. Download the dataset from the [UCI repository](https://archive.ics.uci.edu/dataset/352/online+retail) and place it in the `data/` folder (the raw zip is not stored in this repo because of its size)
2. Install the dependencies:
   ```
   pip install -r requirements.txt
   ```
3. Run the notebooks in `notebooks/` in order

## Author

snoussi wadie, second year Computer Science student
[GitHub](https://github.com/snoussiwadiee-cpu)

nahdi hamza, second year Computer Science student
[GitHub](https://github.com/Hamza-hq17)
