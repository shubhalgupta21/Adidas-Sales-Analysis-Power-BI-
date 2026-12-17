
# Adidas Sales Analysis (Power BI)



An interactive Power BI report exploring Adidas sales in the United States across regions, states, products, retailers and sales channels, covering 2020 and 2021.

![Dashboard](<img width="2107" height="1187" alt="dashboard Adidas PowerBI" src="https://github.com/user-attachments/assets/dc419c74-deb9-4e9b-a580-266ed5ecb94d" />
[README for Adidas PowerBI.md](https://github.com/user-attachments/files/36449099/README.for.Adidas.PowerBI.md)

*Screenshot filtered to **In-store** sales only. The figures elsewhere in this README cover all sales methods.*

## Objective

To understand where sales come from, which products and channels perform best, and how sales vary by location and over time.

## Dataset

- **Rows:** 9,648 sales records
- **Period:** January 2020 to December 2021
- **Coverage:** 5 regions, 50 states, 6 products, 6 retailers, 3 sales methods

| Column | Description |
|---|---|
| Retailer, Retailer ID | Store selling the product |
| Invoice Date | Date of sale |
| Region, State, City | Location of sale |
| Product | Product category (men's and women's apparel and footwear) |
| Price per Unit, Units Sold | Unit price and quantity |
| Total Sales | Sales value |
| Operating Profit, Operating Margin | Profitability |
| Sales Method | In-store, Outlet or Online |

## Tools and features

- Power BI Desktop
- Power Query for loading data and setting data types
- Slicers, bookmarks, buttons and date hierarchy
- Conditional formatting

## Report contents

**Main dashboard**
- KPI cards, gauge and Sales Method slicer
- Sales trend by region (area chart)
- Sales by state (map)
- Sales by product (funnel)
- Sales and units by region (donut chart)

**Exploration pages**
- **Comparisons:** bar, 100% stacked column, line and clustered column, ribbon and waterfall charts
- **Composition:** donut, pie, treemap and funnel
- **Relationships:** scatter chart
- **Geography:** map, filled map and shape map
- **Detail:** table, conditional formatting and matrix
- **AI visuals:** decomposition tree, key influencers and smart narrative

  
## Key figures

| Metric | Value |
|---|---|
| Total Sales | $899.9M |
| Operating Profit | $332.1M |
| Units Sold | 2.48M |
| Overall operating margin | 36.9% |

## Insights

- **West** is the top region with $269.9M, about 30% of total sales.
- **Men's Street Footwear** is the best-selling product ($208.8M).
- **In-store** is the largest sales method ($356.6M), followed by Outlet ($295.6M) and Online ($247.7M).
- **West Gear** ($243.0M) and **Foot Locker** ($220.1M) are the leading retailers.
- **New York** ($64.2M), **California** ($60.2M) and **Florida** ($59.3M) are the top states.
- **2020 and 2021 are not directly comparable.** Recorded sales were $182.1M and $717.8M, but the data has 1,302 records from 9 states in 2020 and 8,346 records from 46 states in 2021. Amazon appears only in 2021. The difference reflects wider data coverage at least in part, so it should not be read as business growth on its own.

## DAX measures

The report currently uses Power BI's automatic aggregations. These are the equivalent DAX measures, to be added to `Table1`:

```dax
Total Sales Amount = SUM(Table1[Total Sales])

Total Units Sold = SUM(Table1[Units Sold])

Total Operating Profit = SUM(Table1[Operating Profit])

Average Price per Unit = AVERAGE(Table1[Price per Unit])

Operating Margin % = DIVIDE([Total Operating Profit], [Total Sales Amount])
```

## Report contents

**Main dashboard**
- KPI cards, gauge and Sales Method slicer
- Sales trend by region (area chart)
- Sales by state (map)
- Sales by product (funnel)
- Sales and units by region (donut chart)

**Exploration pages**
- **Comparisons:** bar, 100% stacked column, line and clustered column, ribbon and waterfall charts
- **Composition:** donut, pie, treemap and funnel
- **Relationships:** scatter chart
- **Geography:** map, filled map and shape map
- **Detail:** table, conditional formatting and matrix
- **AI visuals:** decomposition tree, key influencers and smart narrative





