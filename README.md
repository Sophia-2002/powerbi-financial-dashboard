# Financial Performance Dashboard (Power BI)

An interactive Power BI dashboard analysing sales and profitability across countries, products and customer segments, using Microsoft's Financial Sample dataset (Sep 2013 – Dec 2014, 700 transactions).

![Dashboard](dashboard.png)

## Business Questions
1. How is the business performing overall (sales, profit, margin, volume)?
2. Which countries and products drive revenue and profitability?
3. How do sales trend over time, and where are the seasonal peaks?

## Key Figures
| Metric | Value |
|---|---|
| Total Sales | 118.73M |
| Total Profit | 16.89M |
| Profit Margin | 14.23% |
| Units Sold | 1.13M |

## Key Insights
- **Country:** The United States and Canada generate the highest sales (about 25M each). Mexico is the lowest of the five markets.
- **Product:** Amarilla has the highest profit margin (about 16%), and Velo has the lowest (about 12.5%). A product's revenue rank and its margin rank are not the same.
- **Seasonality:** Sales peak in **October and December 2014** and drop sharply in November.
- **Segment risk:** In 2013 the **Enterprise** segment ran at a **negative profit margin (about -4.8%)**, which is worth investigating for pricing or discounting.
- **Analytical caution:** A simple year-over-year comparison showed +309% growth. This number is misleading because 2013 contains only four months of data (Sep–Dec). To get a fair picture, I compared the same months instead (for example, Oct 2014 vs Oct 2013).

## What I Built
**Data preparation (Power Query)**
- Cleaned and typed the columns, and removed fields that were not needed.
- Created a `DimProduct` dimension table using Reference and Remove Duplicates.

**Data model (star schema)**
- Built a `DimDate` calendar table with DAX (`CALENDAR`, `ADDCOLUMNS`) and marked it as the date table.
- Set up one-to-many relationships from `DimDate` and `DimProduct` to the `financials` fact table.
- Hid the duplicate date fields in the fact table so that all date analysis goes through `DimDate`.

**DAX measures**
```DAX
Total Sales      = SUM(financials[Sales])
Total Profit     = SUM(financials[Profit])
Profit Margin    = DIVIDE([Total Profit], [Total Sales])
Government Sales = CALCULATE([Total Sales], financials[Segment] = "Government")
Sales YTD        = TOTALYTD([Total Sales], DimDate[Date])
Sales LY         = CALCULATE([Total Sales], SAMEPERIODLASTYEAR(DimDate[Date]))
Sales YoY %      = DIVIDE([Total Sales] - [Sales LY], [Sales LY])
```

**Report design**
- KPI cards, a monthly trend line, and ranked bar charts.
- Dropdown slicers for Year, Product and Segment, with cross-filtering between visuals.
- A grid-aligned 16:9 layout with consistent spacing.

## Tools
Power BI Desktop · Power Query · DAX · Data modelling (star schema)

## Files
- `financial_sample.pbix`: the Power BI report
- `dashboard.png`: a screenshot of the dashboard

## Data Source
[Microsoft Power BI Financial Sample](https://learn.microsoft.com/en-us/power-bi/create-reports/sample-financial-download)
